# n8n Workflow SaaS Boilerplate

A complete SaaS boilerplate that enables developers to sell their n8n workflows as standalone SaaS applications. This boilerplate abstracts away n8n complexity and provides a production-ready platform with authentication, payments, and multi-tenancy.

## Overview

Transform your n8n workflows into revenue-generating SaaS products without worrying about infrastructure, billing, or user management.

## Key Features

### Core Capabilities
- **Workflow Abstraction**: Hide n8n complexity behind clean, user-friendly interfaces
- **Multi-Tenancy**: Isolated workspaces for each customer with data separation
- **Authentication & Authorization**: Built-in user management with role-based access control
- **Payment Integration**: Stripe/Paddle integration with subscription management
- **Usage Metering**: Track workflow executions and API calls for billing
- **White-Label Ready**: Customize branding, domains, and styling

### n8n Integration
- **Workflow Execution**: Run n8n workflows via API without exposing n8n UI
- **Chat Interface**: Embed n8n AI chat agents in your frontend
- **Webhook Management**: Automatic webhook routing per tenant
- **Data Persistence**: Tenant-specific workflow data storage
- **Error Handling**: Graceful error management and retry logic

### Developer Experience
- **Quick Start**: Launch your SaaS in minutes with pre-configured templates
- **API-First**: RESTful API for workflow execution and management
- **SDK Support**: JavaScript/TypeScript SDK for frontend integration
- **Documentation**: Auto-generated API docs and integration guides
- **Monitoring**: Built-in analytics and logging

## Architecture

```
Frontend (React/Vue/Next.js)
    ↓
API Gateway (Authentication, Rate Limiting)
    ↓
Business Logic Layer
    ├── User Management
    ├── Subscription/Billing
    ├── Workflow Orchestration
    └── Tenant Isolation
    ↓
n8n Workflow Engine (Abstracted)
    ├── Workflow Execution
    ├── Webhook Handlers
    └── Data Processing
    ↓
Database (PostgreSQL)
    ├── User Data
    ├── Tenant Data
    └── Workflow Results
```

## Quick Start

```bash
# Clone the repository
git clone <repo-url>
cd n8n-saas-boilerplate

# Install dependencies
npm install

# Configure environment
cp .env.example .env

# Set up database
npm run db:setup

# Import your n8n workflow
npm run workflow:import ./your-workflow.json

# Start development server
npm run dev
```

## Documentation

- [Architecture Specification](./ARCHITECTURE.md)
- [API Documentation](./API_SPECIFICATION.md)
- [Payment Integration](./PAYMENT_INTEGRATION.md)
- [Multi-Tenancy Guide](./MULTI_TENANCY.md)
- [Deployment Guide](./DEPLOYMENT.md)
- [Workflow Integration](./WORKFLOW_INTEGRATION.md)

## Use Cases

### Perfect For:
- **AI Chat Applications**: Sell n8n AI agent conversations as SaaS
- **Automation Tools**: Package workflow automations for end users
- **Data Processing**: Offer ETL/data transformation services
- **Integration Platforms**: Provide pre-built integration workflows
- **API Services**: Monetize complex API orchestrations

## Tech Stack

### Backend
- Node.js / TypeScript
- Express.js or Fastify
- PostgreSQL (primary database)
- Redis (caching, queues)
- n8n (workflow engine)

### Frontend
- React / Next.js / Vue.js
- Tailwind CSS
- ShadcN UI components
- React Query / SWR

### Infrastructure
- Docker / Docker Compose
- Kubernetes (optional)
- Nginx / Traefik
- Monitoring: Prometheus + Grafana

### Payment
- Stripe / Paddle
- Webhook handling
- Subscription management

## Pricing Models Supported

1. **Subscription-Based**: Monthly/Annual plans
2. **Usage-Based**: Pay per workflow execution
3. **Hybrid**: Base subscription + usage overage
4. **Freemium**: Free tier with paid upgrades

## Features

### User Management
- Email/password authentication
- OAuth (Google, GitHub, etc.)
- Magic link login
- Multi-factor authentication
- Team/workspace management

### Billing & Payments
- Subscription plans
- Usage tracking and metering
- Invoice generation
- Payment method management
- Dunning and retry logic

### Workflow Features
- Workflow execution API
- Webhook endpoints per tenant
- Scheduled workflow runs
- Workflow versioning
- Input validation
- Output formatting

### Admin Dashboard
- User analytics
- Revenue metrics
- Usage statistics
- Workflow monitoring
- Customer support tools

## Deployment Options

- **Docker Compose**: Single server deployment
- **Kubernetes**: Scalable cluster deployment
- **Cloud Platforms**: AWS, GCP, Azure, DigitalOcean
- **Platform-as-a-Service**: Railway, Render, Fly.io

## Security

- Tenant data isolation
- Encrypted data at rest
- HTTPS/TLS enforcement
- API rate limiting
- CORS configuration
- SQL injection protection
- XSS prevention
- CSRF tokens

## License

MIT License - Feel free to use for commercial projects

## Support

- Documentation: [docs link]
- GitHub Issues: [issues link]
- Community Discord: [discord link]
- Email: support@example.com

## Roadmap

- [ ] Workflow marketplace
- [ ] Advanced analytics
- [ ] A/B testing for workflows
- [ ] Mobile SDKs
- [ ] GraphQL API option
- [ ] Self-service workflow builder UI
- [ ] Workflow templates library
- [ ] SSO/SAML support

## Contributing

Contributions welcome! Please read [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines.

## Credits

Built with n8n - the workflow automation platform for technical people.
