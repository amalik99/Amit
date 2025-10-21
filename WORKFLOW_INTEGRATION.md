# n8n Workflow Integration Guide

## Overview

This guide explains how to integrate your n8n workflows into the SaaS boilerplate, hide n8n complexity from end users, and expose workflows through clean APIs and UI.

## Workflow Setup

### 1. Export Your n8n Workflow

Export your workflow from n8n as JSON:

```json
{
  "name": "Customer Onboarding",
  "nodes": [
    {
      "parameters": {
        "values": {
          "string": [
            {
              "name": "customerName",
              "value": "={{$json[\"name\"]}}"
            }
          ]
        }
      },
      "name": "Set Variables",
      "type": "n8n-nodes-base.set",
      "position": [250, 300]
    }
  ],
  "connections": { ... }
}
```

### 2. Import Workflow to Platform

Place your workflow JSON in the `workflows` directory:

```bash
workflows/
  ├── customer-onboarding.json
  ├── invoice-generator.json
  └── email-campaign.json
```

### 3. Register Workflow

Create a workflow configuration:

```typescript
// config/workflows.ts
export const WORKFLOWS = {
  'customer-onboarding': {
    id: 'customer-onboarding',
    name: 'Customer Onboarding',
    description: 'Automated customer onboarding flow',
    n8nWorkflowId: 'wf_n8n_123', // Set after importing to n8n
    inputSchema: {
      type: 'object',
      properties: {
        name: { type: 'string', required: true },
        email: { type: 'string', format: 'email', required: true },
        plan: { type: 'string', enum: ['free', 'pro', 'enterprise'] }
      }
    },
    outputSchema: {
      type: 'object',
      properties: {
        userId: { type: 'string' },
        status: { type: 'string' },
        welcomeEmailSent: { type: 'boolean' }
      }
    },
    rateLimit: {
      maxExecutions: 100,
      windowMs: 60000 // 1 minute
    }
  }
};
```

## Abstraction Layer

### Workflow Executor Service

```typescript
// services/workflow-executor.service.ts
import axios from 'axios';

export class WorkflowExecutor {
  private n8nBaseUrl: string;
  private n8nApiKey: string;

  constructor() {
    this.n8nBaseUrl = process.env.N8N_BASE_URL || 'http://localhost:5678';
    this.n8nApiKey = process.env.N8N_API_KEY!;
  }

  async execute(params: {
    tenantId: string;
    workflowId: string;
    input: Record<string, any>;
    context?: Record<string, any>;
  }): Promise<WorkflowExecution> {
    const { tenantId, workflowId, input, context } = params;

    // Validate input against schema
    const workflow = WORKFLOWS[workflowId];
    if (!workflow) {
      throw new Error(`Workflow ${workflowId} not found`);
    }

    this.validateInput(input, workflow.inputSchema);

    // Check rate limits
    await this.checkRateLimit(tenantId, workflowId, workflow.rateLimit);

    // Inject tenant context
    const enrichedInput = {
      ...input,
      _tenant: {
        id: tenantId,
        ...context
      }
    };

    // Execute workflow via n8n API
    const response = await axios.post(
      `${this.n8nBaseUrl}/api/v1/workflows/${workflow.n8nWorkflowId}/execute`,
      { data: enrichedInput },
      {
        headers: {
          'X-N8N-API-KEY': this.n8nApiKey
        }
      }
    );

    // Save execution record
    const execution = await db.workflowExecutions.create({
      tenantId,
      workflowId,
      n8nExecutionId: response.data.executionId,
      status: 'running',
      input: enrichedInput,
      createdAt: new Date()
    });

    // Record usage
    await usageMeteringService.recordUsage({
      tenantId,
      metricType: 'workflow_execution'
    });

    return execution;
  }

  async getExecutionResult(executionId: string): Promise<WorkflowExecution> {
    const execution = await db.workflowExecutions.findById(executionId);

    if (!execution) {
      throw new Error('Execution not found');
    }

    // Fetch latest status from n8n
    const n8nExecution = await axios.get(
      `${this.n8nBaseUrl}/api/v1/executions/${execution.n8nExecutionId}`,
      {
        headers: {
          'X-N8N-API-KEY': this.n8nApiKey
        }
      }
    );

    // Update local record
    const status = this.mapN8nStatus(n8nExecution.data.finished, n8nExecution.data.error);

    await db.workflowExecutions.update(executionId, {
      status,
      output: n8nExecution.data.data,
      errorMessage: n8nExecution.data.error,
      finishedAt: n8nExecution.data.stoppedAt
    });

    return db.workflowExecutions.findById(executionId);
  }

  private validateInput(input: any, schema: any): void {
    // Use Zod or Joi for validation
    const validator = z.object(schema);
    validator.parse(input);
  }

  private async checkRateLimit(
    tenantId: string,
    workflowId: string,
    limits: { maxExecutions: number; windowMs: number }
  ): Promise<void> {
    const key = `rate_limit:${tenantId}:${workflowId}`;
    const count = await redis.incr(key);

    if (count === 1) {
      await redis.pexpire(key, limits.windowMs);
    }

    if (count > limits.maxExecutions) {
      throw new RateLimitError('Workflow execution rate limit exceeded');
    }
  }

  private mapN8nStatus(finished: boolean, error?: any): string {
    if (error) return 'error';
    if (finished) return 'success';
    return 'running';
  }
}
```

## Chat Integration

### n8n AI Agent Chat Workflow

```json
{
  "name": "AI Chat Agent",
  "nodes": [
    {
      "parameters": {
        "model": "gpt-4",
        "messages": [
          {
            "role": "system",
            "content": "You are a helpful customer support assistant."
          },
          {
            "role": "user",
            "content": "={{$json[\"message\"]}}"
          }
        ]
      },
      "name": "OpenAI Chat",
      "type": "n8n-nodes-base.openAi",
      "position": [500, 300]
    }
  ]
}
```

### Chat Service

```typescript
// services/chat.service.ts
export class ChatService {
  async sendMessage(params: {
    tenantId: string;
    sessionId: string;
    message: string;
  }): Promise<ChatMessage> {
    const { tenantId, sessionId, message } = params;

    // Load conversation history
    const session = await db.chatSessions.findById(sessionId);
    const history = await db.chatMessages.findBySession(sessionId);

    // Execute chat workflow with context
    const execution = await workflowExecutor.execute({
      tenantId,
      workflowId: 'ai-chat-agent',
      input: {
        message,
        conversationHistory: history.map(m => ({
          role: m.role,
          content: m.content
        })),
        sessionMetadata: session.metadata
      }
    });

    // Wait for completion (for chat, we want immediate response)
    const result = await this.waitForCompletion(execution.id);

    // Save messages
    await db.chatMessages.create({
      sessionId,
      role: 'user',
      content: message,
      createdAt: new Date()
    });

    const assistantMessage = await db.chatMessages.create({
      sessionId,
      role: 'assistant',
      content: result.output.response,
      createdAt: new Date()
    });

    // Record usage
    await usageMeteringService.recordUsage({
      tenantId,
      metricType: 'chat_message'
    });

    return assistantMessage;
  }

  private async waitForCompletion(executionId: string): Promise<WorkflowExecution> {
    let attempts = 0;
    const maxAttempts = 30; // 30 seconds timeout

    while (attempts < maxAttempts) {
      const execution = await workflowExecutor.getExecutionResult(executionId);

      if (execution.status === 'success') {
        return execution;
      }

      if (execution.status === 'error') {
        throw new Error(execution.errorMessage || 'Workflow execution failed');
      }

      await new Promise(resolve => setTimeout(resolve, 1000));
      attempts++;
    }

    throw new Error('Execution timeout');
  }
}
```

## Webhook Integration

### Tenant-Specific Webhooks

```typescript
// services/webhook.service.ts
export class WebhookService {
  async handleIncomingWebhook(params: {
    tenantSlug: string;
    webhookId: string;
    payload: any;
  }): Promise<void> {
    const { tenantSlug, webhookId, payload } = params;

    // Find tenant
    const tenant = await db.tenants.findBySlug(tenantSlug);
    if (!tenant) {
      throw new Error('Tenant not found');
    }

    // Find webhook configuration
    const webhook = await db.webhooks.findById(webhookId);
    if (!webhook || webhook.tenantId !== tenant.id) {
      throw new Error('Webhook not found');
    }

    // Execute associated workflow
    const execution = await workflowExecutor.execute({
      tenantId: tenant.id,
      workflowId: webhook.workflowId,
      input: payload,
      context: {
        webhookId,
        source: 'webhook'
      }
    });

    // Log webhook delivery
    await db.webhookLogs.create({
      webhookId,
      tenantId: tenant.id,
      payload,
      executionId: execution.id,
      status: 'delivered',
      createdAt: new Date()
    });
  }

  async createWebhook(params: {
    tenantId: string;
    workflowId: string;
    events: string[];
  }): Promise<Webhook> {
    const { tenantId, workflowId, events } = params;

    const tenant = await db.tenants.findById(tenantId);
    const webhookId = `wh_${randomString(16)}`;

    const webhook = await db.webhooks.create({
      id: webhookId,
      tenantId,
      workflowId,
      events,
      url: `${process.env.API_URL}/webhooks/${tenant.slug}/${webhookId}`,
      enabled: true,
      createdAt: new Date()
    });

    return webhook;
  }
}
```

## Frontend Components

### Workflow Execution Component (React)

```typescript
// components/WorkflowExecutor.tsx
import { useState } from 'react';
import { useWorkflow } from '@/hooks/useWorkflow';

export function WorkflowExecutor({ workflowId }: { workflowId: string }) {
  const [input, setInput] = useState({});
  const { execute, loading, result, error } = useWorkflow();

  const handleExecute = async () => {
    const execution = await execute(workflowId, input);
    console.log('Execution started:', execution.executionId);
  };

  return (
    <div className="workflow-executor">
      <h2>Execute Workflow</h2>

      <form onSubmit={(e) => { e.preventDefault(); handleExecute(); }}>
        <input
          type="text"
          placeholder="Customer Name"
          onChange={(e) => setInput({ ...input, name: e.target.value })}
        />

        <input
          type="email"
          placeholder="Email"
          onChange={(e) => setInput({ ...input, email: e.target.value })}
        />

        <button type="submit" disabled={loading}>
          {loading ? 'Processing...' : 'Execute'}
        </button>
      </form>

      {result && (
        <div className="result">
          <h3>Result</h3>
          <pre>{JSON.stringify(result, null, 2)}</pre>
        </div>
      )}

      {error && (
        <div className="error">
          <p>Error: {error.message}</p>
        </div>
      )}
    </div>
  );
}
```

### Chat Widget Component

```typescript
// components/ChatWidget.tsx
import { useState, useRef, useEffect } from 'react';
import { useChat } from '@/hooks/useChat';

export function ChatWidget({ sessionId }: { sessionId: string }) {
  const [message, setMessage] = useState('');
  const { messages, sendMessage, loading } = useChat(sessionId);
  const messagesEndRef = useRef<HTMLDivElement>(null);

  useEffect(() => {
    messagesEndRef.current?.scrollIntoView({ behavior: 'smooth' });
  }, [messages]);

  const handleSend = async () => {
    if (!message.trim()) return;

    await sendMessage(message);
    setMessage('');
  };

  return (
    <div className="chat-widget">
      <div className="chat-messages">
        {messages.map((msg) => (
          <div key={msg.id} className={`message ${msg.role}`}>
            <div className="content">{msg.content}</div>
            <div className="timestamp">
              {new Date(msg.timestamp).toLocaleTimeString()}
            </div>
          </div>
        ))}
        <div ref={messagesEndRef} />
      </div>

      <div className="chat-input">
        <input
          type="text"
          value={message}
          onChange={(e) => setMessage(e.target.value)}
          onKeyPress={(e) => e.key === 'Enter' && handleSend()}
          placeholder="Type your message..."
          disabled={loading}
        />
        <button onClick={handleSend} disabled={loading}>
          Send
        </button>
      </div>
    </div>
  );
}
```

### Custom Hooks

```typescript
// hooks/useWorkflow.ts
import { useState } from 'react';
import { apiClient } from '@/lib/api-client';

export function useWorkflow() {
  const [loading, setLoading] = useState(false);
  const [result, setResult] = useState(null);
  const [error, setError] = useState(null);

  const execute = async (workflowId: string, input: any) => {
    setLoading(true);
    setError(null);

    try {
      const execution = await apiClient.post(
        `/workflows/${workflowId}/execute`,
        { input }
      );

      // Poll for result
      const result = await pollForResult(execution.executionId);
      setResult(result);

      return execution;
    } catch (err) {
      setError(err);
      throw err;
    } finally {
      setLoading(false);
    }
  };

  const pollForResult = async (executionId: string) => {
    let attempts = 0;
    const maxAttempts = 30;

    while (attempts < maxAttempts) {
      const execution = await apiClient.get(`/executions/${executionId}`);

      if (execution.status === 'success') {
        return execution;
      }

      if (execution.status === 'error') {
        throw new Error(execution.errorMessage);
      }

      await new Promise(resolve => setTimeout(resolve, 1000));
      attempts++;
    }

    throw new Error('Execution timeout');
  };

  return { execute, loading, result, error };
}

// hooks/useChat.ts
import { useState, useEffect } from 'react';
import { apiClient } from '@/lib/api-client';

export function useChat(sessionId: string) {
  const [messages, setMessages] = useState([]);
  const [loading, setLoading] = useState(false);

  useEffect(() => {
    loadMessages();
  }, [sessionId]);

  const loadMessages = async () => {
    const response = await apiClient.get(
      `/chat/sessions/${sessionId}/messages`
    );
    setMessages(response.messages);
  };

  const sendMessage = async (message: string) => {
    setLoading(true);

    try {
      // Optimistically add user message
      const userMessage = {
        id: `temp_${Date.now()}`,
        role: 'user',
        content: message,
        timestamp: new Date().toISOString()
      };
      setMessages([...messages, userMessage]);

      // Send to API
      const response = await apiClient.post(
        `/chat/sessions/${sessionId}/messages`,
        { message }
      );

      // Add assistant response
      setMessages((prev) => [...prev, response]);
    } catch (error) {
      console.error('Failed to send message:', error);
    } finally {
      setLoading(false);
    }
  };

  return { messages, sendMessage, loading };
}
```

## Scheduled Workflows

```typescript
// services/scheduler.service.ts
import cron from 'node-cron';

export class SchedulerService {
  private jobs: Map<string, cron.ScheduledTask> = new Map();

  async scheduleWorkflow(params: {
    tenantId: string;
    workflowId: string;
    schedule: string; // cron expression
    input: any;
  }): Promise<ScheduledJob> {
    const { tenantId, workflowId, schedule, input } = params;

    // Validate cron expression
    if (!cron.validate(schedule)) {
      throw new Error('Invalid cron expression');
    }

    // Save to database
    const scheduledJob = await db.scheduledJobs.create({
      tenantId,
      workflowId,
      schedule,
      input,
      enabled: true,
      createdAt: new Date()
    });

    // Schedule cron job
    const task = cron.schedule(schedule, async () => {
      await workflowExecutor.execute({
        tenantId,
        workflowId,
        input,
        context: { source: 'scheduled', jobId: scheduledJob.id }
      });
    });

    this.jobs.set(scheduledJob.id, task);

    return scheduledJob;
  }

  async cancelSchedule(jobId: string): Promise<void> {
    const task = this.jobs.get(jobId);
    if (task) {
      task.stop();
      this.jobs.delete(jobId);
    }

    await db.scheduledJobs.update(jobId, { enabled: false });
  }
}
```

## Error Handling

```typescript
// Handle workflow errors gracefully
export class WorkflowErrorHandler {
  async handleExecutionError(params: {
    executionId: string;
    error: Error;
  }): Promise<void> {
    const { executionId, error } = params;

    // Update execution record
    await db.workflowExecutions.update(executionId, {
      status: 'error',
      errorMessage: error.message,
      finishedAt: new Date()
    });

    // Send notification to user
    const execution = await db.workflowExecutions.findById(executionId);
    await notificationService.sendExecutionFailedNotification({
      tenantId: execution.tenantId,
      workflowId: execution.workflowId,
      error: error.message
    });

    // Log to monitoring
    logger.error('Workflow execution failed', {
      executionId,
      error: error.message,
      stack: error.stack
    });
  }
}
```

## Testing

```typescript
// tests/workflow-executor.test.ts
describe('WorkflowExecutor', () => {
  it('should execute workflow successfully', async () => {
    const execution = await workflowExecutor.execute({
      tenantId: 'test-tenant',
      workflowId: 'customer-onboarding',
      input: {
        name: 'Test User',
        email: 'test@example.com'
      }
    });

    expect(execution.status).toBe('running');
    expect(execution.executionId).toBeDefined();
  });

  it('should validate input schema', async () => {
    await expect(
      workflowExecutor.execute({
        tenantId: 'test-tenant',
        workflowId: 'customer-onboarding',
        input: { invalid: 'data' }
      })
    ).rejects.toThrow('Validation error');
  });
});
```

## Best Practices

1. **Always validate workflow inputs** - Use schemas to validate before execution
2. **Implement proper error handling** - Catch and log errors gracefully
3. **Monitor execution times** - Track slow workflows
4. **Use idempotent workflows** - Ensure workflows can be safely retried
5. **Tenant isolation** - Always inject tenant context
6. **Rate limiting** - Prevent abuse with proper limits
7. **Async processing** - Use queues for long-running workflows
8. **Caching** - Cache workflow definitions and schemas

## Next Steps

1. Import your n8n workflows
2. Configure workflow schemas
3. Test workflow execution
4. Build frontend UI
5. Deploy to production
