# Architecture Specification

## System Architecture Overview

The n8n SaaS Boilerplate follows a multi-layered architecture designed for scalability, security, and maintainability.

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                        FRONTEND LAYER                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Web App    │  │  Admin Panel │  │  Chat Widget │      │
│  │ (React/Next) │  │   Dashboard  │  │   Embeddable │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└─────────────────────────────────────────────────────────────┘
                            ↓ HTTPS
┌─────────────────────────────────────────────────────────────┐
│                      API GATEWAY LAYER                       │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  - Authentication (JWT/Session)                      │   │
│  │  - Rate Limiting                                     │   │
│  │  - Request Validation                                │   │
│  │  - CORS Handling                                     │   │
│  │  - Load Balancing                                    │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                    APPLICATION LAYER                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │    Auth     │  │   Billing   │  │  Workflow   │         │
│  │   Service   │  │   Service   │  │   Service   │         │
│  └─────────────┘  └─────────────┘  └─────────────┘         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │   Tenant    │  │    Usage    │  │   Webhook   │         │
│  │   Service   │  │   Metering  │  │   Service   │         │
│  └─────────────┘  └─────────────┘  └─────────────┘         │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                   N8N ABSTRACTION LAYER                      │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  Workflow Executor (Hides n8n complexity)            │   │
│  │  ┌────────────┐  ┌────────────┐  ┌────────────┐     │   │
│  │  │  Workflow  │  │   Chat     │  │  Webhook   │     │   │
│  │  │   Runner   │  │  Handler   │  │  Manager   │     │   │
│  │  └────────────┘  └────────────┘  └────────────┘     │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                        N8N ENGINE                            │
│  ┌──────────────────────────────────────────────────────┐   │
│  │  n8n Workflow Execution Engine                       │   │
│  │  (Isolated per tenant via credentials/workspace)     │   │
│  └──────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                       DATA LAYER                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │ PostgreSQL  │  │    Redis    │  │   Object    │         │
│  │  (Primary)  │  │   (Cache/   │  │  Storage    │         │
│  │             │  │    Queue)   │  │   (S3/R2)   │         │
│  └─────────────┘  └─────────────┘  └─────────────┘         │
└─────────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│                    EXTERNAL SERVICES                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐         │
│  │   Stripe/   │  │    Email    │  │   Analytics │         │
│  │   Paddle    │  │   Provider  │  │   Services  │         │
│  └─────────────┘  └─────────────┘  └─────────────┘         │
└─────────────────────────────────────────────────────────────┘
```

## Core Components

### 1. Frontend Layer

#### Web Application
- **Framework**: Next.js 14+ with App Router
- **State Management**: React Context + Zustand
- **UI Components**: ShadcN UI + Tailwind CSS
- **API Client**: React Query (TanStack Query)
- **Authentication**: NextAuth.js

**Features**:
- User dashboard
- Workflow execution interface
- Subscription management
- Usage analytics
- Custom branding/theming

#### Admin Panel
- User management
- Revenue analytics
- System monitoring
- Support ticketing
- Configuration management

#### Embeddable Chat Widget
- Standalone chat component
- iframe or SDK embed
- Customizable styling
- Real-time messaging
- File upload support

### 2. API Gateway Layer

**Technology**: Express.js or Fastify with middleware

**Responsibilities**:
- JWT token validation
- API key authentication
- Rate limiting (Redis-backed)
- Request/response logging
- Input validation (Zod/Joi)
- Tenant identification from request
- CORS policy enforcement

**Rate Limiting Strategy**:
```typescript
// Per tenant limits
{
  free: {
    requestsPerMinute: 10,
    workflowExecutionsPerDay: 100
  },
  pro: {
    requestsPerMinute: 60,
    workflowExecutionsPerDay: 1000
  },
  enterprise: {
    requestsPerMinute: 300,
    workflowExecutionsPerDay: -1 // unlimited
  }
}
```

### 3. Application Services Layer

#### Auth Service
- User registration/login
- Password reset
- Email verification
- OAuth integration (Google, GitHub)
- JWT token management
- MFA support

#### Tenant Service
- Workspace creation
- Team member management
- Tenant isolation enforcement
- Workspace settings
- Custom domain handling

#### Billing Service
- Subscription plan management
- Payment processing (Stripe/Paddle)
- Invoice generation
- Subscription lifecycle (upgrade/downgrade/cancel)
- Proration handling
- Dunning management

#### Workflow Service
- Workflow execution orchestration
- Input validation
- Output transformation
- Error handling and retries
- Execution history
- Workflow versioning

#### Usage Metering Service
- Track workflow executions
- Monitor API calls
- Calculate billable usage
- Generate usage reports
- Send usage alerts

#### Webhook Service
- Tenant-specific webhook URLs
- Webhook routing
- Payload validation
- Retry logic
- Webhook logs

### 4. n8n Abstraction Layer

**Purpose**: Hide n8n complexity and provide clean interfaces

#### Workflow Executor

```typescript
interface WorkflowExecutor {
  execute(params: {
    tenantId: string;
    workflowId: string;
    input: Record<string, any>;
    context?: Record<string, any>;
  }): Promise<WorkflowResult>;

  executeChat(params: {
    tenantId: string;
    chatId: string;
    message: string;
    sessionId: string;
  }): Promise<ChatResponse>;

  scheduleExecution(params: {
    tenantId: string;
    workflowId: string;
    schedule: string; // cron
    input: Record<string, any>;
  }): Promise<ScheduledJob>;
}
```

**Key Features**:
- Automatic credential injection per tenant
- Tenant data isolation
- Execution timeout management
- Resource limits enforcement
- Automatic error capture and logging

#### Chat Handler
- Manages n8n AI chat workflows
- Session persistence
- Conversation history
- Context management
- Streaming responses support

#### Webhook Manager
- Dynamic webhook URL generation
- Tenant-based routing
- Signature verification
- Payload transformation

### 5. Database Schema

#### Primary Database (PostgreSQL)

**Core Tables**:

```sql
-- Users Table
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255),
  email_verified BOOLEAN DEFAULT false,
  mfa_enabled BOOLEAN DEFAULT false,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Tenants (Workspaces)
CREATE TABLE tenants (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL,
  slug VARCHAR(100) UNIQUE NOT NULL,
  owner_id UUID REFERENCES users(id),
  plan_id UUID REFERENCES subscription_plans(id),
  custom_domain VARCHAR(255),
  settings JSONB,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Tenant Members
CREATE TABLE tenant_members (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE,
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  role VARCHAR(50) NOT NULL, -- owner, admin, member
  created_at TIMESTAMP DEFAULT NOW(),
  UNIQUE(tenant_id, user_id)
);

-- Subscription Plans
CREATE TABLE subscription_plans (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(100) NOT NULL,
  slug VARCHAR(50) UNIQUE NOT NULL,
  price_monthly DECIMAL(10,2),
  price_yearly DECIMAL(10,2),
  features JSONB,
  limits JSONB, -- execution limits, API limits, etc.
  created_at TIMESTAMP DEFAULT NOW()
);

-- Subscriptions
CREATE TABLE subscriptions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE,
  plan_id UUID REFERENCES subscription_plans(id),
  status VARCHAR(50), -- active, cancelled, past_due, etc.
  stripe_subscription_id VARCHAR(255),
  current_period_start TIMESTAMP,
  current_period_end TIMESTAMP,
  cancel_at_period_end BOOLEAN DEFAULT false,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Workflow Executions
CREATE TABLE workflow_executions (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE,
  workflow_id VARCHAR(255) NOT NULL,
  n8n_execution_id VARCHAR(255),
  status VARCHAR(50), -- running, success, error
  input JSONB,
  output JSONB,
  error_message TEXT,
  duration_ms INTEGER,
  created_at TIMESTAMP DEFAULT NOW(),
  finished_at TIMESTAMP
);

-- Usage Metrics
CREATE TABLE usage_metrics (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id UUID REFERENCES tenants(id) ON DELETE CASCADE,
  metric_type VARCHAR(50), -- workflow_execution, api_call, chat_message
  metric_value INTEGER DEFAULT 1,
  metadata JSONB,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_workflow_executions_tenant ON workflow_executions(tenant_id, created_at DESC);
CREATE INDEX idx_usage_metrics_tenant_date ON usage_metrics(tenant_id, created_at);
CREATE INDEX idx_subscriptions_tenant ON subscriptions(tenant_id);
```

#### Redis Cache/Queue

**Usage**:
- Session storage
- Rate limiting counters
- Job queues (BullMQ)
- Real-time data cache
- Pub/Sub for real-time features

### 6. n8n Configuration

#### Tenant Isolation Strategy

**Option 1: Single n8n Instance with Credential Isolation**
- Use n8n credential system
- Create separate credentials per tenant
- Inject tenant_id into workflow context
- Filter data by tenant_id in queries

**Option 2: Multi-Instance (More Isolated)**
- Separate n8n instance per tenant (expensive)
- Complete isolation
- Only for enterprise customers

**Recommended: Option 1 with strict controls**

#### n8n Environment Variables

```bash
# n8n Configuration
N8N_BASIC_AUTH_ACTIVE=false
N8N_DISABLE_UI=true  # Hide n8n UI from end users
N8N_API_KEY=<your-api-key>
N8N_ENCRYPTION_KEY=<encryption-key>

# Database
DB_TYPE=postgresdb
DB_POSTGRESDB_DATABASE=n8n
DB_POSTGRESDB_HOST=localhost
DB_POSTGRESDB_PORT=5432
DB_POSTGRESDB_USER=n8n
DB_POSTGRESDB_PASSWORD=<password>

# Execution
EXECUTIONS_MODE=queue
QUEUE_BULL_REDIS_HOST=localhost
QUEUE_BULL_REDIS_PORT=6379

# Webhook
N8N_WEBHOOK_URL=https://api.yourapp.com/webhooks
```

## Data Flow

### Workflow Execution Flow

```
1. User Request
   ↓
2. API Gateway (Auth + Rate Limit)
   ↓
3. Workflow Service validates request
   ↓
4. n8n Abstraction Layer
   - Inject tenant credentials
   - Add tenant context
   - Set resource limits
   ↓
5. n8n Engine executes workflow
   ↓
6. Results saved to database
   ↓
7. Usage recorded for billing
   ↓
8. Response returned to user
```

### Chat Message Flow

```
1. User sends message via Chat Widget
   ↓
2. API Gateway authenticates session
   ↓
3. Chat Handler loads conversation history
   ↓
4. n8n AI Agent workflow executed
   - With conversation context
   - Tenant-specific settings
   ↓
5. Response streamed back to user
   ↓
6. Conversation saved
   ↓
7. Usage metered
```

## Scalability Considerations

### Horizontal Scaling
- Stateless API servers (scale behind load balancer)
- n8n workers in queue mode (add more workers)
- Database read replicas
- Redis cluster for distributed cache

### Performance Optimization
- Cache frequently accessed data (plans, tenant settings)
- Database query optimization with indexes
- CDN for static assets
- Lazy loading in frontend
- Background job processing for non-urgent tasks

### Resource Limits
```typescript
const TENANT_LIMITS = {
  free: {
    maxExecutionTime: 30000, // 30s
    maxMemory: 256, // MB
    maxConcurrentExecutions: 1
  },
  pro: {
    maxExecutionTime: 120000, // 2min
    maxMemory: 512,
    maxConcurrentExecutions: 5
  },
  enterprise: {
    maxExecutionTime: 300000, // 5min
    maxMemory: 2048,
    maxConcurrentExecutions: 20
  }
};
```

## Security Architecture

### Tenant Isolation
- Database row-level security (RLS) via tenant_id
- Separate credentials per tenant in n8n
- API requests scoped to authenticated tenant
- Webhook URLs include tenant identifier

### Data Encryption
- TLS/HTTPS for all connections
- Database encryption at rest
- Encrypted environment variables
- Secure credential storage in n8n

### Authentication Flow
```
1. User login → JWT token issued (15min expiry)
2. Refresh token stored in httpOnly cookie (7 days)
3. Every request validates JWT
4. Tenant membership verified
5. Request scoped to tenant context
```

## Monitoring and Observability

### Logging
- Structured logging (JSON format)
- Log levels: ERROR, WARN, INFO, DEBUG
- Tenant ID included in all logs
- Centralized log aggregation (e.g., Loki, CloudWatch)

### Metrics
- Application metrics (Prometheus)
- Business metrics (revenue, users, executions)
- System metrics (CPU, memory, disk)
- Custom dashboards (Grafana)

### Alerting
- Failed workflow executions
- Payment failures
- High error rates
- Resource exhaustion
- Security events

## Deployment Architecture

### Docker Compose (Development/Small Scale)

```yaml
services:
  api:
    build: ./backend
    environment:
      - NODE_ENV=production
    ports:
      - "3000:3000"

  n8n:
    image: n8nio/n8n
    environment:
      - N8N_DISABLE_UI=true
    volumes:
      - n8n_data:/home/node/.n8n

  postgres:
    image: postgres:15
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
```

### Kubernetes (Production)

- Separate deployments for API, n8n workers, frontend
- Auto-scaling based on load
- Managed database (RDS, Cloud SQL)
- Managed Redis (ElastiCache, MemoryStore)
- Ingress controller for routing
- cert-manager for SSL certificates

## Technology Stack Summary

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js 14, React, Tailwind, ShadcN UI |
| API | Node.js, Express/Fastify, TypeScript |
| Database | PostgreSQL 15+ |
| Cache/Queue | Redis 7+ |
| Workflow Engine | n8n |
| Payments | Stripe/Paddle |
| Auth | JWT, OAuth 2.0 |
| Deployment | Docker, Kubernetes |
| Monitoring | Prometheus, Grafana |
| CDN | Cloudflare |

## Next Steps

1. Review [API Specification](./API_SPECIFICATION.md)
2. Understand [Multi-Tenancy](./MULTI_TENANCY.md)
3. Configure [Payment Integration](./PAYMENT_INTEGRATION.md)
4. Follow [Deployment Guide](./DEPLOYMENT.md)
