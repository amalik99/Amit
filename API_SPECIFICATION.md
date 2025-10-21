# API Specification

## Overview

This document provides the complete REST API specification for the n8n SaaS boilerplate. All endpoints are authenticated unless otherwise specified.

## Base URL

```
Production: https://api.yourapp.com
Development: http://localhost:3000
```

## Authentication

All API requests (except auth endpoints) require authentication via:

1. **JWT Bearer Token** (for user sessions)
2. **API Key** (for programmatic access)

### Bearer Token

```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

### API Key

```http
X-API-Key: acme_sk_live_abc123xyz789
```

## Response Format

### Success Response

```json
{
  "data": { ... },
  "meta": {
    "timestamp": "2024-01-15T10:30:00Z",
    "requestId": "req_abc123"
  }
}
```

### Error Response

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input",
    "details": [
      {
        "field": "email",
        "message": "Invalid email format"
      }
    ]
  },
  "meta": {
    "timestamp": "2024-01-15T10:30:00Z",
    "requestId": "req_abc123"
  }
}
```

### HTTP Status Codes

| Code | Description |
|------|-------------|
| 200 | Success |
| 201 | Created |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 429 | Too Many Requests |
| 500 | Internal Server Error |

## API Endpoints

### Authentication

#### Register

```http
POST /api/auth/register
Content-Type: application/json
```

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "SecurePassword123!",
  "workspaceName": "My Company"
}
```

**Response (201):**
```json
{
  "user": {
    "id": "usr_abc123",
    "email": "user@example.com"
  },
  "tenant": {
    "id": "tnt_xyz789",
    "name": "My Company",
    "slug": "my-company"
  },
  "accessToken": "eyJhbGciOiJIUzI1NiIs...",
  "refreshToken": "eyJhbGciOiJIUzI1NiIs..."
}
```

#### Login

```http
POST /api/auth/login
Content-Type: application/json
```

**Request Body:**
```json
{
  "email": "user@example.com",
  "password": "SecurePassword123!",
  "tenantSlug": "my-company"
}
```

**Response (200):**
```json
{
  "user": {
    "id": "usr_abc123",
    "email": "user@example.com"
  },
  "accessToken": "eyJhbGciOiJIUzI1NiIs...",
  "refreshToken": "eyJhbGciOiJIUzI1NiIs..."
}
```

#### Refresh Token

```http
POST /api/auth/refresh
Content-Type: application/json
```

**Request Body:**
```json
{
  "refreshToken": "eyJhbGciOiJIUzI1NiIs..."
}
```

**Response (200):**
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIs...",
  "refreshToken": "eyJhbGciOiJIUzI1NiIs..."
}
```

#### Logout

```http
POST /api/auth/logout
Authorization: Bearer {token}
```

**Response (200):**
```json
{
  "message": "Logged out successfully"
}
```

---

### Workflows

#### Execute Workflow

```http
POST /api/workflows/{workflowId}/execute
Authorization: Bearer {token}
Content-Type: application/json
```

**Request Body:**
```json
{
  "input": {
    "name": "John Doe",
    "email": "john@example.com",
    "data": {
      "customField": "value"
    }
  },
  "context": {
    "userId": "usr_abc123",
    "source": "web_app"
  }
}
```

**Response (200):**
```json
{
  "executionId": "exec_abc123",
  "status": "running",
  "startedAt": "2024-01-15T10:30:00Z"
}
```

#### Get Execution Result

```http
GET /api/executions/{executionId}
Authorization: Bearer {token}
```

**Response (200):**
```json
{
  "id": "exec_abc123",
  "workflowId": "wf_xyz789",
  "status": "success",
  "input": { ... },
  "output": {
    "result": "Processing completed",
    "data": { ... }
  },
  "startedAt": "2024-01-15T10:30:00Z",
  "finishedAt": "2024-01-15T10:30:15Z",
  "durationMs": 15000
}
```

#### List Executions

```http
GET /api/executions?workflowId={id}&status={status}&limit={limit}&offset={offset}
Authorization: Bearer {token}
```

**Query Parameters:**
- `workflowId` (optional): Filter by workflow ID
- `status` (optional): Filter by status (running, success, error)
- `limit` (optional, default: 20): Number of results
- `offset` (optional, default: 0): Pagination offset

**Response (200):**
```json
{
  "executions": [
    {
      "id": "exec_abc123",
      "workflowId": "wf_xyz789",
      "status": "success",
      "startedAt": "2024-01-15T10:30:00Z",
      "finishedAt": "2024-01-15T10:30:15Z",
      "durationMs": 15000
    }
  ],
  "pagination": {
    "total": 150,
    "limit": 20,
    "offset": 0,
    "hasMore": true
  }
}
```

#### Schedule Workflow

```http
POST /api/workflows/{workflowId}/schedule
Authorization: Bearer {token}
Content-Type: application/json
```

**Request Body:**
```json
{
  "schedule": "0 9 * * *",
  "timezone": "America/New_York",
  "input": {
    "data": "value"
  },
  "enabled": true
}
```

**Response (201):**
```json
{
  "scheduleId": "sched_abc123",
  "workflowId": "wf_xyz789",
  "schedule": "0 9 * * *",
  "nextRun": "2024-01-16T09:00:00Z",
  "enabled": true
}
```

---

### Chat

#### Send Message

```http
POST /api/chat/sessions/{sessionId}/messages
Authorization: Bearer {token}
Content-Type: application/json
```

**Request Body:**
```json
{
  "message": "What is the weather today?",
  "attachments": [
    {
      "type": "image",
      "url": "https://example.com/image.png"
    }
  ]
}
```

**Response (200):**
```json
{
  "messageId": "msg_abc123",
  "role": "assistant",
  "content": "The current weather is sunny with a temperature of 72°F.",
  "timestamp": "2024-01-15T10:30:00Z"
}
```

#### Create Chat Session

```http
POST /api/chat/sessions
Authorization: Bearer {token}
Content-Type: application/json
```

**Request Body:**
```json
{
  "chatAgentId": "agent_abc123",
  "metadata": {
    "userId": "usr_xyz789"
  }
}
```

**Response (201):**
```json
{
  "sessionId": "sess_abc123",
  "chatAgentId": "agent_abc123",
  "createdAt": "2024-01-15T10:30:00Z"
}
```

#### Get Chat History

```http
GET /api/chat/sessions/{sessionId}/messages
Authorization: Bearer {token}
```

**Response (200):**
```json
{
  "messages": [
    {
      "id": "msg_001",
      "role": "user",
      "content": "Hello",
      "timestamp": "2024-01-15T10:30:00Z"
    },
    {
      "id": "msg_002",
      "role": "assistant",
      "content": "Hi! How can I help you?",
      "timestamp": "2024-01-15T10:30:01Z"
    }
  ]
}
```

---

### Webhooks

#### Incoming Webhook

```http
POST /webhooks/{tenantSlug}/{webhookId}
Content-Type: application/json
```

**Request Body:**
```json
{
  "event": "user.created",
  "data": {
    "userId": "123",
    "email": "user@example.com"
  }
}
```

**Response (200):**
```json
{
  "received": true,
  "executionId": "exec_abc123"
}
```

#### List Webhooks

```http
GET /api/webhooks
Authorization: Bearer {token}
```

**Response (200):**
```json
{
  "webhooks": [
    {
      "id": "wh_abc123",
      "url": "https://api.yourapp.com/webhooks/my-company/wh_abc123",
      "workflowId": "wf_xyz789",
      "events": ["user.created", "user.updated"],
      "enabled": true,
      "createdAt": "2024-01-15T10:30:00Z"
    }
  ]
}
```

---

### Billing

#### Get Subscription

```http
GET /api/billing/subscription
Authorization: Bearer {token}
```

**Response (200):**
```json
{
  "subscription": {
    "id": "sub_abc123",
    "planId": "pro",
    "status": "active",
    "currentPeriodStart": "2024-01-01T00:00:00Z",
    "currentPeriodEnd": "2024-02-01T00:00:00Z",
    "cancelAtPeriodEnd": false
  },
  "plan": {
    "id": "pro",
    "name": "Pro",
    "price": 29,
    "interval": "month",
    "limits": {
      "workflowExecutions": 10000,
      "apiCalls": 100000
    }
  }
}
```

#### Get Usage

```http
GET /api/billing/usage
Authorization: Bearer {token}
```

**Response (200):**
```json
{
  "usage": {
    "workflowExecutions": 2450,
    "apiCalls": 15300,
    "chatMessages": 450
  },
  "limits": {
    "workflowExecutions": 10000,
    "apiCalls": 100000,
    "chatMessages": 5000
  },
  "periodStart": "2024-01-01T00:00:00Z",
  "periodEnd": "2024-02-01T00:00:00Z"
}
```

#### Create Checkout Session

```http
POST /api/billing/checkout
Authorization: Bearer {token}
Content-Type: application/json
```

**Request Body:**
```json
{
  "priceId": "price_xxxxxxxxxxxxx",
  "successUrl": "https://yourapp.com/success",
  "cancelUrl": "https://yourapp.com/cancel"
}
```

**Response (200):**
```json
{
  "sessionId": "cs_test_abc123",
  "url": "https://checkout.stripe.com/pay/cs_test_abc123"
}
```

#### Cancel Subscription

```http
POST /api/billing/subscription/cancel
Authorization: Bearer {token}
Content-Type: application/json
```

**Request Body:**
```json
{
  "cancelAtPeriodEnd": true,
  "reason": "Too expensive"
}
```

**Response (200):**
```json
{
  "subscription": {
    "id": "sub_abc123",
    "status": "active",
    "cancelAtPeriodEnd": true,
    "cancelAt": "2024-02-01T00:00:00Z"
  }
}
```

---

### Teams

#### Invite Member

```http
POST /api/teams/invite
Authorization: Bearer {token}
Content-Type: application/json
```

**Request Body:**
```json
{
  "email": "teammate@example.com",
  "role": "member"
}
```

**Response (201):**
```json
{
  "invitation": {
    "id": "inv_abc123",
    "email": "teammate@example.com",
    "role": "member",
    "expiresAt": "2024-01-22T10:30:00Z",
    "invitedBy": "usr_xyz789"
  }
}
```

#### List Team Members

```http
GET /api/teams/members
Authorization: Bearer {token}
```

**Response (200):**
```json
{
  "members": [
    {
      "id": "mem_abc123",
      "user": {
        "id": "usr_xyz789",
        "email": "owner@example.com",
        "name": "John Doe"
      },
      "role": "owner",
      "joinedAt": "2024-01-01T00:00:00Z"
    },
    {
      "id": "mem_def456",
      "user": {
        "id": "usr_abc123",
        "email": "member@example.com",
        "name": "Jane Smith"
      },
      "role": "member",
      "joinedAt": "2024-01-10T00:00:00Z"
    }
  ]
}
```

#### Remove Member

```http
DELETE /api/teams/members/{memberId}
Authorization: Bearer {token}
```

**Response (200):**
```json
{
  "message": "Member removed successfully"
}
```

---

### Analytics

#### Get Dashboard Stats

```http
GET /api/analytics/dashboard
Authorization: Bearer {token}
```

**Response (200):**
```json
{
  "stats": {
    "totalExecutions": 15000,
    "successfulExecutions": 14250,
    "failedExecutions": 750,
    "averageExecutionTime": 2500,
    "totalApiCalls": 50000
  },
  "trends": {
    "executionsLastWeek": 1200,
    "executionsThisWeek": 1500,
    "percentageChange": 25
  }
}
```

#### Get Execution Metrics

```http
GET /api/analytics/executions?startDate={date}&endDate={date}&groupBy={interval}
Authorization: Bearer {token}
```

**Query Parameters:**
- `startDate`: ISO 8601 date (e.g., 2024-01-01)
- `endDate`: ISO 8601 date
- `groupBy`: hour, day, week, month

**Response (200):**
```json
{
  "metrics": [
    {
      "date": "2024-01-15",
      "executions": 450,
      "successful": 425,
      "failed": 25,
      "averageDuration": 2300
    }
  ]
}
```

---

## SDK Examples

### JavaScript/TypeScript SDK

```typescript
import { N8nSaaSClient } from '@yourapp/sdk';

const client = new N8nSaaSClient({
  apiKey: 'acme_sk_live_abc123xyz789',
  // or use bearer token
  // bearerToken: 'eyJhbGciOiJIUzI1NiIs...'
});

// Execute workflow
const execution = await client.workflows.execute('wf_xyz789', {
  input: {
    name: 'John Doe',
    email: 'john@example.com'
  }
});

console.log('Execution ID:', execution.executionId);

// Wait for result
const result = await client.executions.get(execution.executionId);
console.log('Result:', result.output);

// Send chat message
const response = await client.chat.sendMessage('sess_abc123', {
  message: 'Hello!'
});

console.log('Assistant:', response.content);

// Get usage
const usage = await client.billing.getUsage();
console.log('Executions used:', usage.workflowExecutions);
```

### Python SDK

```python
from yourapp_sdk import N8nSaaSClient

client = N8nSaaSClient(api_key='acme_sk_live_abc123xyz789')

# Execute workflow
execution = client.workflows.execute('wf_xyz789', {
    'input': {
        'name': 'John Doe',
        'email': 'john@example.com'
    }
})

print(f'Execution ID: {execution.execution_id}')

# Get result
result = client.executions.get(execution.execution_id)
print(f'Result: {result.output}')

# Send chat message
response = client.chat.send_message('sess_abc123', 'Hello!')
print(f'Assistant: {response.content}')

# Get usage
usage = client.billing.get_usage()
print(f'Executions used: {usage.workflow_executions}')
```

## Rate Limits

| Plan | Requests/Minute | Burst |
|------|----------------|-------|
| Free | 10 | 20 |
| Pro | 60 | 100 |
| Enterprise | 300 | 500 |

**Rate Limit Headers:**
```http
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 45
X-RateLimit-Reset: 1705315800
```

## Webhooks (Outgoing)

Configure webhooks to receive events from the platform:

### Available Events

- `execution.started` - Workflow execution started
- `execution.completed` - Workflow execution completed
- `execution.failed` - Workflow execution failed
- `subscription.updated` - Subscription status changed
- `usage.threshold_reached` - Usage limit threshold reached

### Webhook Payload

```json
{
  "event": "execution.completed",
  "timestamp": "2024-01-15T10:30:00Z",
  "data": {
    "executionId": "exec_abc123",
    "workflowId": "wf_xyz789",
    "status": "success",
    "output": { ... }
  },
  "tenantId": "tnt_xyz789"
}
```

### Webhook Signature Verification

```typescript
import crypto from 'crypto';

function verifyWebhookSignature(
  payload: string,
  signature: string,
  secret: string
): boolean {
  const expectedSignature = crypto
    .createHmac('sha256', secret)
    .update(payload)
    .digest('hex');

  return crypto.timingSafeEqual(
    Buffer.from(signature),
    Buffer.from(expectedSignature)
  );
}

// Usage in Express
app.post('/webhook', (req, res) => {
  const signature = req.headers['x-webhook-signature'];
  const isValid = verifyWebhookSignature(
    JSON.stringify(req.body),
    signature,
    process.env.WEBHOOK_SECRET
  );

  if (!isValid) {
    return res.status(401).json({ error: 'Invalid signature' });
  }

  // Process webhook
  console.log('Event:', req.body.event);
  res.json({ received: true });
});
```

## Error Codes

| Code | Description |
|------|-------------|
| `VALIDATION_ERROR` | Request validation failed |
| `AUTHENTICATION_ERROR` | Invalid or missing credentials |
| `AUTHORIZATION_ERROR` | Insufficient permissions |
| `RESOURCE_NOT_FOUND` | Requested resource not found |
| `RATE_LIMIT_EXCEEDED` | Too many requests |
| `USAGE_LIMIT_EXCEEDED` | Plan usage limit exceeded |
| `SUBSCRIPTION_REQUIRED` | Feature requires active subscription |
| `INTERNAL_ERROR` | Server error |

## Next Steps

1. Review [Workflow Integration](./WORKFLOW_INTEGRATION.md)
2. Explore [Multi-Tenancy](./MULTI_TENANCY.md)
3. Set up [Payment Integration](./PAYMENT_INTEGRATION.md)
4. Check [Deployment Guide](./DEPLOYMENT.md)
