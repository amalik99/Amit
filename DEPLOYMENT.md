# Deployment Guide

## Overview

This guide covers deploying the n8n SaaS boilerplate to production environments.

## Prerequisites

- Node.js 18+ installed
- PostgreSQL 15+ database
- Redis 7+ instance
- n8n instance (can be self-hosted or cloud)
- Domain with DNS access
- SSL certificate (Let's Encrypt recommended)

## Environment Variables

Create a `.env` file based on `.env.example`:

```bash
# Application
NODE_ENV=production
PORT=3000
APP_URL=https://yourapp.com
API_URL=https://api.yourapp.com

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/n8n_saas
DB_POOL_MIN=2
DB_POOL_MAX=10

# Redis
REDIS_URL=redis://localhost:6379
REDIS_PASSWORD=your-redis-password

# n8n
N8N_BASE_URL=http://localhost:5678
N8N_API_KEY=your-n8n-api-key
N8N_WEBHOOK_URL=https://api.yourapp.com/webhooks

# JWT
JWT_SECRET=your-super-secret-jwt-key-change-in-production
JWT_REFRESH_SECRET=your-refresh-token-secret
JWT_EXPIRY=15m
JWT_REFRESH_EXPIRY=7d

# Stripe
STRIPE_SECRET_KEY=sk_live_xxx
STRIPE_PUBLISHABLE_KEY=pk_live_xxx
STRIPE_WEBHOOK_SECRET=whsec_xxx

# Email (SendGrid, Mailgun, etc.)
SMTP_HOST=smtp.sendgrid.net
SMTP_PORT=587
SMTP_USER=apikey
SMTP_PASSWORD=your-sendgrid-api-key
FROM_EMAIL=noreply@yourapp.com

# OAuth (optional)
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-secret
GITHUB_CLIENT_ID=your-github-client-id
GITHUB_CLIENT_SECRET=your-github-secret

# Monitoring
SENTRY_DSN=https://xxx@sentry.io/xxx
LOG_LEVEL=info

# Rate Limiting
RATE_LIMIT_WINDOW_MS=60000
RATE_LIMIT_MAX_REQUESTS=60
```

## Deployment Options

### Option 1: Docker Compose (Recommended for Single Server)

#### 1. Create `docker-compose.yml`

```yaml
version: '3.8'

services:
  api:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
    env_file:
      - .env
    depends_on:
      - postgres
      - redis
      - n8n
    restart: unless-stopped
    networks:
      - app-network

  n8n:
    image: n8nio/n8n:latest
    ports:
      - "5678:5678"
    environment:
      - N8N_BASIC_AUTH_ACTIVE=false
      - N8N_DISABLE_UI=true
      - N8N_API_KEY=${N8N_API_KEY}
      - DB_TYPE=postgresdb
      - DB_POSTGRESDB_DATABASE=n8n
      - DB_POSTGRESDB_HOST=postgres
      - DB_POSTGRESDB_PORT=5432
      - DB_POSTGRESDB_USER=${DB_USER}
      - DB_POSTGRESDB_PASSWORD=${DB_PASSWORD}
      - EXECUTIONS_MODE=queue
      - QUEUE_BULL_REDIS_HOST=redis
      - N8N_WEBHOOK_URL=${N8N_WEBHOOK_URL}
    volumes:
      - n8n_data:/home/node/.n8n
    depends_on:
      - postgres
      - redis
    restart: unless-stopped
    networks:
      - app-network

  postgres:
    image: postgres:15-alpine
    environment:
      - POSTGRES_DB=n8n_saas
      - POSTGRES_USER=${DB_USER}
      - POSTGRES_PASSWORD=${DB_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"
    restart: unless-stopped
    networks:
      - app-network

  redis:
    image: redis:7-alpine
    command: redis-server --requirepass ${REDIS_PASSWORD}
    ports:
      - "6379:6379"
    volumes:
      - redis_data:/data
    restart: unless-stopped
    networks:
      - app-network

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./ssl:/etc/nginx/ssl:ro
    depends_on:
      - api
    restart: unless-stopped
    networks:
      - app-network

volumes:
  postgres_data:
  redis_data:
  n8n_data:

networks:
  app-network:
    driver: bridge
```

#### 2. Create `Dockerfile`

```dockerfile
FROM node:18-alpine AS builder

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .
RUN npm run build

FROM node:18-alpine

WORKDIR /app

COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/package*.json ./

EXPOSE 3000

CMD ["node", "dist/index.js"]
```

#### 3. Deploy

```bash
# Build and start services
docker-compose up -d

# View logs
docker-compose logs -f

# Run database migrations
docker-compose exec api npm run db:migrate

# Import workflows
docker-compose exec api npm run workflow:import ./workflows/your-workflow.json
```

---

### Option 2: Kubernetes

#### 1. Create Kubernetes Manifests

**deployment.yaml**:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: n8n-saas-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: n8n-saas-api
  template:
    metadata:
      labels:
        app: n8n-saas-api
    spec:
      containers:
      - name: api
        image: yourregistry/n8n-saas-api:latest
        ports:
        - containerPort: 3000
        env:
        - name: NODE_ENV
          value: production
        - name: DATABASE_URL
          valueFrom:
            secretKeyRef:
              name: n8n-saas-secrets
              key: database-url
        - name: REDIS_URL
          valueFrom:
            secretKeyRef:
              name: n8n-saas-secrets
              key: redis-url
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /health
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 5
```

**service.yaml**:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: n8n-saas-api
spec:
  selector:
    app: n8n-saas-api
  ports:
  - protocol: TCP
    port: 80
    targetPort: 3000
  type: LoadBalancer
```

**ingress.yaml**:
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: n8n-saas-ingress
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
    nginx.ingress.kubernetes.io/rate-limit: "100"
spec:
  tls:
  - hosts:
    - api.yourapp.com
    secretName: api-tls
  rules:
  - host: api.yourapp.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: n8n-saas-api
            port:
              number: 80
```

#### 2. Deploy to Kubernetes

```bash
# Create namespace
kubectl create namespace n8n-saas

# Create secrets
kubectl create secret generic n8n-saas-secrets \
  --from-literal=database-url=$DATABASE_URL \
  --from-literal=redis-url=$REDIS_URL \
  --from-literal=jwt-secret=$JWT_SECRET \
  -n n8n-saas

# Apply manifests
kubectl apply -f deployment.yaml -n n8n-saas
kubectl apply -f service.yaml -n n8n-saas
kubectl apply -f ingress.yaml -n n8n-saas

# Check status
kubectl get pods -n n8n-saas
kubectl logs -f deployment/n8n-saas-api -n n8n-saas
```

---

### Option 3: Platform-as-a-Service

#### Railway

```bash
# Install Railway CLI
npm install -g @railway/cli

# Login
railway login

# Initialize project
railway init

# Add environment variables
railway variables set NODE_ENV=production
railway variables set DATABASE_URL=$DATABASE_URL

# Deploy
railway up
```

#### Render

1. Connect your GitHub repository
2. Create a new Web Service
3. Set build command: `npm run build`
4. Set start command: `npm start`
5. Add environment variables in dashboard
6. Deploy

#### Fly.io

```bash
# Install flyctl
curl -L https://fly.io/install.sh | sh

# Login
fly auth login

# Launch app
fly launch

# Deploy
fly deploy

# Set secrets
fly secrets set JWT_SECRET=your-secret
fly secrets set DATABASE_URL=your-database-url
```

---

## Database Setup

### PostgreSQL Migration

```bash
# Run migrations
npm run db:migrate

# Seed initial data
npm run db:seed
```

### Managed Database Providers

- **AWS RDS**: PostgreSQL managed service
- **Google Cloud SQL**: Fully managed PostgreSQL
- **DigitalOcean Managed Database**: Simple PostgreSQL hosting
- **Supabase**: PostgreSQL with additional features
- **Neon**: Serverless PostgreSQL

---

## SSL/TLS Certificate

### Let's Encrypt with Certbot

```bash
# Install certbot
sudo apt-get install certbot

# Get certificate
sudo certbot certonly --standalone -d api.yourapp.com

# Auto-renewal
sudo certbot renew --dry-run
```

### Cloudflare

1. Add your domain to Cloudflare
2. Enable "Full (Strict)" SSL mode
3. Use Cloudflare's origin certificates

---

## Nginx Configuration

```nginx
upstream api_backend {
  server localhost:3000;
}

server {
  listen 80;
  server_name api.yourapp.com;
  return 301 https://$server_name$request_uri;
}

server {
  listen 443 ssl http2;
  server_name api.yourapp.com;

  ssl_certificate /etc/letsencrypt/live/api.yourapp.com/fullchain.pem;
  ssl_certificate_key /etc/letsencrypt/live/api.yourapp.com/privkey.pem;

  # Security headers
  add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
  add_header X-Frame-Options "SAMEORIGIN" always;
  add_header X-Content-Type-Options "nosniff" always;

  # Rate limiting
  limit_req_zone $binary_remote_addr zone=api_limit:10m rate=10r/s;
  limit_req zone=api_limit burst=20 nodelay;

  location / {
    proxy_pass http://api_backend;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection 'upgrade';
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_cache_bypass $http_upgrade;
  }
}
```

---

## Monitoring and Logging

### Application Monitoring

```typescript
// Add to your application
import * as Sentry from '@sentry/node';

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV,
  tracesSampleRate: 1.0,
});
```

### Prometheus Metrics

```typescript
import promClient from 'prom-client';

const register = new promClient.Registry();

const httpRequestDuration = new promClient.Histogram({
  name: 'http_request_duration_seconds',
  help: 'Duration of HTTP requests in seconds',
  labelNames: ['method', 'route', 'status_code'],
});

register.registerMetric(httpRequestDuration);
```

### Log Aggregation

Use services like:
- **Datadog**: Full-stack monitoring
- **New Relic**: Application performance monitoring
- **Grafana Loki**: Log aggregation
- **AWS CloudWatch**: AWS-native monitoring

---

## Scaling

### Horizontal Scaling

```bash
# Scale API servers
docker-compose up -d --scale api=3

# Kubernetes
kubectl scale deployment n8n-saas-api --replicas=5 -n n8n-saas
```

### Database Scaling

- Enable read replicas
- Use connection pooling (PgBouncer)
- Implement caching with Redis

### n8n Worker Scaling

```bash
# Add more n8n workers
docker-compose up -d --scale n8n-worker=5
```

---

## Backup and Recovery

### Database Backups

```bash
# Automated PostgreSQL backup
pg_dump -h localhost -U user -d n8n_saas > backup_$(date +%Y%m%d).sql

# Restore
psql -h localhost -U user -d n8n_saas < backup_20240115.sql
```

### Automated Backup Script

```bash
#!/bin/bash
BACKUP_DIR="/backups"
DATE=$(date +%Y%m%d_%H%M%S)

# Database backup
pg_dump $DATABASE_URL > "$BACKUP_DIR/db_$DATE.sql"

# Compress
gzip "$BACKUP_DIR/db_$DATE.sql"

# Upload to S3
aws s3 cp "$BACKUP_DIR/db_$DATE.sql.gz" s3://your-bucket/backups/

# Delete local backup older than 7 days
find $BACKUP_DIR -name "*.sql.gz" -mtime +7 -delete
```

---

## Security Checklist

- [ ] Use HTTPS everywhere
- [ ] Set strong JWT secrets
- [ ] Enable CORS properly
- [ ] Implement rate limiting
- [ ] Use environment variables for secrets
- [ ] Enable database SSL
- [ ] Set up firewall rules
- [ ] Regular security updates
- [ ] Enable audit logging
- [ ] Implement CSP headers
- [ ] Use parameterized queries
- [ ] Validate all inputs
- [ ] Set up DDoS protection (Cloudflare)

---

## Performance Optimization

1. **Enable Caching**: Use Redis for frequently accessed data
2. **Database Indexing**: Index all foreign keys and frequently queried columns
3. **CDN**: Serve static assets from CDN
4. **Compression**: Enable gzip compression
5. **Connection Pooling**: Use database connection pools
6. **Lazy Loading**: Load data on-demand in frontend
7. **Image Optimization**: Compress and resize images

---

## Troubleshooting

### Check Service Health

```bash
# Docker
docker-compose ps
docker-compose logs api

# Kubernetes
kubectl get pods -n n8n-saas
kubectl logs -f pod/n8n-saas-api-xxx -n n8n-saas
```

### Database Connection Issues

```bash
# Test database connection
psql $DATABASE_URL

# Check connections
SELECT count(*) FROM pg_stat_activity;
```

### Redis Connection Issues

```bash
# Test Redis
redis-cli -h localhost -p 6379 ping
```

---

## CI/CD Pipeline

### GitHub Actions Example

```yaml
name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v3

    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'

    - name: Install dependencies
      run: npm ci

    - name: Run tests
      run: npm test

    - name: Build
      run: npm run build

    - name: Build Docker image
      run: docker build -t yourregistry/n8n-saas:${{ github.sha }} .

    - name: Push to registry
      run: docker push yourregistry/n8n-saas:${{ github.sha }}

    - name: Deploy to production
      run: |
        kubectl set image deployment/n8n-saas-api \
          api=yourregistry/n8n-saas:${{ github.sha }} \
          -n n8n-saas
```

---

## Post-Deployment

1. Verify all services are running
2. Test API endpoints
3. Check database migrations
4. Verify webhook URLs
5. Test payment integration
6. Monitor error logs
7. Set up alerts
8. Test backup restoration

---

## Support

For deployment issues:
- Check logs first
- Review environment variables
- Verify database connectivity
- Test Redis connection
- Check n8n API access

## Next Steps

- Set up monitoring dashboards
- Configure automated backups
- Implement CI/CD pipeline
- Performance testing
- Security audit
