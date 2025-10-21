# Multi-Tenancy and Authentication Specification

## Overview

This document details the multi-tenancy architecture and authentication system for the n8n SaaS boilerplate, ensuring complete data isolation between customers while maintaining a single application instance.

## Multi-Tenancy Architecture

### Tenancy Model

The platform uses a **multi-tenant, single-database** architecture with **row-level tenant isolation**.

```
Single Application Instance
    ↓
Single Database
    ↓
Tenant-scoped Data (via tenant_id column)
```

### Benefits
- **Cost-effective**: Shared infrastructure reduces costs
- **Easy maintenance**: Single codebase and database
- **Scalable**: Horizontal scaling of application servers
- **Efficient**: Shared resources with strict isolation

### Data Isolation Strategy

All tenant-specific tables include a `tenant_id` column with enforced constraints:

```sql
-- Example: Workflow Executions Table
CREATE TABLE workflow_executions (
  id UUID PRIMARY KEY,
  tenant_id UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  -- other columns
);

-- Mandatory index for performance
CREATE INDEX idx_workflow_executions_tenant
ON workflow_executions(tenant_id);

-- Row-Level Security (RLS) - Optional but recommended
ALTER TABLE workflow_executions ENABLE ROW LEVEL SECURITY;

CREATE POLICY tenant_isolation_policy ON workflow_executions
  USING (tenant_id = current_setting('app.current_tenant_id')::UUID);
```

## Tenant Identification

### Method 1: Subdomain-based (Recommended)

Each tenant gets a unique subdomain:
- `acme.yourapp.com` → Acme Corp (tenant_id: xxx)
- `techco.yourapp.com` → TechCo (tenant_id: yyy)

**Implementation**:

```typescript
// Middleware to extract tenant from subdomain
export async function tenantIdentificationMiddleware(
  req: Request,
  res: Response,
  next: NextFunction
) {
  const hostname = req.hostname; // e.g., "acme.yourapp.com"
  const subdomain = hostname.split('.')[0];

  // Skip for www and root domain
  if (subdomain === 'www' || hostname === process.env.ROOT_DOMAIN) {
    return next();
  }

  // Look up tenant by subdomain
  const tenant = await db.tenants.findBySlug(subdomain);

  if (!tenant) {
    return res.status(404).json({ error: 'Tenant not found' });
  }

  // Attach tenant to request
  req.tenant = tenant;
  req.tenantId = tenant.id;

  next();
}
```

### Method 2: Custom Domain

Allow tenants to use their own domain:
- `app.acme.com` → Acme Corp

**Setup**:
1. Tenant adds DNS CNAME record pointing to your platform
2. Platform verifies DNS ownership
3. SSL certificate generated (Let's Encrypt/Cloudflare)
4. Domain mapped to tenant in database

```typescript
// Custom domain lookup
export async function customDomainMiddleware(
  req: Request,
  res: Response,
  next: NextFunction
) {
  const hostname = req.hostname;

  // Check if it's a custom domain
  const tenant = await db.tenants.findByCustomDomain(hostname);

  if (tenant) {
    req.tenant = tenant;
    req.tenantId = tenant.id;
  }

  next();
}
```

### Method 3: API Key (For API access)

```typescript
// API key format: {tenant_slug}_{random_key}
// Example: acme_sk_live_abc123xyz789

export async function apiKeyMiddleware(
  req: Request,
  res: Response,
  next: NextFunction
) {
  const apiKey = req.headers['x-api-key'] as string;

  if (!apiKey) {
    return res.status(401).json({ error: 'API key required' });
  }

  // Extract tenant slug from API key
  const [tenantSlug, ...keyParts] = apiKey.split('_');
  const key = keyParts.join('_');

  // Validate API key
  const apiKeyRecord = await db.apiKeys.findByKey(key);

  if (!apiKeyRecord || apiKeyRecord.tenant.slug !== tenantSlug) {
    return res.status(401).json({ error: 'Invalid API key' });
  }

  req.tenant = apiKeyRecord.tenant;
  req.tenantId = apiKeyRecord.tenantId;
  req.apiKey = apiKeyRecord;

  next();
}
```

## Authentication System

### User Model

```typescript
interface User {
  id: string;
  email: string;
  passwordHash: string;
  emailVerified: boolean;
  mfaEnabled: boolean;
  mfaSecret?: string;
  createdAt: Date;
  updatedAt: Date;
}

interface TenantMember {
  id: string;
  tenantId: string;
  userId: string;
  role: 'owner' | 'admin' | 'member' | 'viewer';
  invitedBy?: string;
  joinedAt: Date;
}
```

### Role-Based Access Control (RBAC)

```typescript
enum Permission {
  // Workflow permissions
  WORKFLOW_EXECUTE = 'workflow:execute',
  WORKFLOW_VIEW = 'workflow:view',

  // Team permissions
  TEAM_INVITE = 'team:invite',
  TEAM_REMOVE = 'team:remove',
  TEAM_MANAGE_ROLES = 'team:manage_roles',

  // Billing permissions
  BILLING_VIEW = 'billing:view',
  BILLING_MANAGE = 'billing:manage',

  // Settings permissions
  SETTINGS_VIEW = 'settings:view',
  SETTINGS_MANAGE = 'settings:manage',
}

const ROLE_PERMISSIONS = {
  owner: [
    Permission.WORKFLOW_EXECUTE,
    Permission.WORKFLOW_VIEW,
    Permission.TEAM_INVITE,
    Permission.TEAM_REMOVE,
    Permission.TEAM_MANAGE_ROLES,
    Permission.BILLING_VIEW,
    Permission.BILLING_MANAGE,
    Permission.SETTINGS_VIEW,
    Permission.SETTINGS_MANAGE,
  ],
  admin: [
    Permission.WORKFLOW_EXECUTE,
    Permission.WORKFLOW_VIEW,
    Permission.TEAM_INVITE,
    Permission.SETTINGS_VIEW,
    Permission.SETTINGS_MANAGE,
  ],
  member: [
    Permission.WORKFLOW_EXECUTE,
    Permission.WORKFLOW_VIEW,
  ],
  viewer: [
    Permission.WORKFLOW_VIEW,
  ],
};

// Permission check middleware
export function requirePermission(permission: Permission) {
  return async (req: Request, res: Response, next: NextFunction) => {
    const { userId, tenantId } = req.user;

    const membership = await db.tenantMembers.findByUserAndTenant(
      userId,
      tenantId
    );

    if (!membership) {
      return res.status(403).json({ error: 'Access denied' });
    }

    const userPermissions = ROLE_PERMISSIONS[membership.role];

    if (!userPermissions.includes(permission)) {
      return res.status(403).json({
        error: 'Insufficient permissions',
        required: permission,
      });
    }

    next();
  };
}
```

### Authentication Flow

#### 1. Registration

```typescript
// POST /api/auth/register
export async function register(req: Request, res: Response) {
  const { email, password, workspaceName } = req.body;

  // Validate input
  const validation = registerSchema.safeParse({ email, password, workspaceName });
  if (!validation.success) {
    return res.status(400).json({ errors: validation.error });
  }

  // Check if user exists
  const existingUser = await db.users.findByEmail(email);
  if (existingUser) {
    return res.status(400).json({ error: 'User already exists' });
  }

  // Create user
  const passwordHash = await bcrypt.hash(password, 10);
  const user = await db.users.create({
    email,
    passwordHash,
    emailVerified: false,
  });

  // Create tenant (workspace)
  const slug = slugify(workspaceName);
  const tenant = await db.tenants.create({
    name: workspaceName,
    slug: await getUniqueSlug(slug),
    ownerId: user.id,
    planId: 'free', // Start with free plan
  });

  // Add user as owner
  await db.tenantMembers.create({
    tenantId: tenant.id,
    userId: user.id,
    role: 'owner',
  });

  // Send verification email
  const verificationToken = await tokenService.createVerificationToken(user.id);
  await emailService.sendVerificationEmail(email, verificationToken);

  // Create session
  const accessToken = await tokenService.createAccessToken({
    userId: user.id,
    tenantId: tenant.id,
  });

  const refreshToken = await tokenService.createRefreshToken(user.id);

  res.json({
    user: { id: user.id, email: user.email },
    tenant: { id: tenant.id, name: tenant.name, slug: tenant.slug },
    accessToken,
    refreshToken,
  });
}
```

#### 2. Login

```typescript
// POST /api/auth/login
export async function login(req: Request, res: Response) {
  const { email, password, tenantSlug } = req.body;

  // Find user
  const user = await db.users.findByEmail(email);
  if (!user) {
    return res.status(401).json({ error: 'Invalid credentials' });
  }

  // Verify password
  const validPassword = await bcrypt.compare(password, user.passwordHash);
  if (!validPassword) {
    return res.status(401).json({ error: 'Invalid credentials' });
  }

  // Find tenant membership
  let tenantId: string;
  if (tenantSlug) {
    const tenant = await db.tenants.findBySlug(tenantSlug);
    if (!tenant) {
      return res.status(404).json({ error: 'Workspace not found' });
    }

    const membership = await db.tenantMembers.findByUserAndTenant(
      user.id,
      tenant.id
    );

    if (!membership) {
      return res.status(403).json({ error: 'Access denied' });
    }

    tenantId = tenant.id;
  } else {
    // Get user's default tenant
    const membership = await db.tenantMembers.findFirstByUser(user.id);
    tenantId = membership.tenantId;
  }

  // Check MFA
  if (user.mfaEnabled) {
    const mfaToken = await tokenService.createMFAToken(user.id);
    return res.json({
      requireMfa: true,
      mfaToken,
    });
  }

  // Create session
  const accessToken = await tokenService.createAccessToken({
    userId: user.id,
    tenantId,
  });

  const refreshToken = await tokenService.createRefreshToken(user.id);

  res.json({
    user: { id: user.id, email: user.email },
    accessToken,
    refreshToken,
  });
}
```

#### 3. JWT Token Structure

```typescript
interface AccessTokenPayload {
  userId: string;
  tenantId: string;
  type: 'access';
  iat: number;
  exp: number;
}

export class TokenService {
  createAccessToken(payload: {
    userId: string;
    tenantId: string;
  }): string {
    return jwt.sign(
      {
        userId: payload.userId,
        tenantId: payload.tenantId,
        type: 'access',
      },
      process.env.JWT_SECRET!,
      { expiresIn: '15m' }
    );
  }

  createRefreshToken(userId: string): string {
    return jwt.sign(
      { userId, type: 'refresh' },
      process.env.JWT_REFRESH_SECRET!,
      { expiresIn: '7d' }
    );
  }

  verifyAccessToken(token: string): AccessTokenPayload {
    return jwt.verify(token, process.env.JWT_SECRET!) as AccessTokenPayload;
  }
}
```

#### 4. Authentication Middleware

```typescript
export async function authenticate(
  req: Request,
  res: Response,
  next: NextFunction
) {
  // Extract token from Authorization header
  const authHeader = req.headers.authorization;
  if (!authHeader?.startsWith('Bearer ')) {
    return res.status(401).json({ error: 'No token provided' });
  }

  const token = authHeader.substring(7);

  try {
    // Verify token
    const payload = tokenService.verifyAccessToken(token);

    // Attach user info to request
    req.user = {
      userId: payload.userId,
      tenantId: payload.tenantId,
    };

    // Verify tenant still exists and user is still a member
    const membership = await db.tenantMembers.findByUserAndTenant(
      payload.userId,
      payload.tenantId
    );

    if (!membership) {
      return res.status(401).json({ error: 'Invalid session' });
    }

    req.membership = membership;

    next();
  } catch (error) {
    if (error.name === 'TokenExpiredError') {
      return res.status(401).json({ error: 'Token expired' });
    }
    return res.status(401).json({ error: 'Invalid token' });
  }
}
```

### OAuth Integration

```typescript
// Google OAuth example using Passport.js
import passport from 'passport';
import { Strategy as GoogleStrategy } from 'passport-google-oauth20';

passport.use(
  new GoogleStrategy(
    {
      clientID: process.env.GOOGLE_CLIENT_ID!,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET!,
      callbackURL: '/api/auth/google/callback',
    },
    async (accessToken, refreshToken, profile, done) => {
      try {
        // Find or create user
        let user = await db.users.findByEmail(profile.emails[0].value);

        if (!user) {
          // Create new user
          user = await db.users.create({
            email: profile.emails[0].value,
            emailVerified: true, // Email verified by Google
            oauthProvider: 'google',
            oauthId: profile.id,
          });

          // Create default workspace
          const tenant = await db.tenants.create({
            name: `${profile.displayName}'s Workspace`,
            slug: await getUniqueSlug(profile.displayName),
            ownerId: user.id,
          });

          await db.tenantMembers.create({
            tenantId: tenant.id,
            userId: user.id,
            role: 'owner',
          });
        }

        done(null, user);
      } catch (error) {
        done(error);
      }
    }
  )
);
```

## Team Management

### Invite Members

```typescript
// POST /api/teams/invite
export async function inviteTeamMember(req: Request, res: Response) {
  const { email, role } = req.body;
  const { tenantId, userId } = req.user;

  // Check permission
  const inviter = await db.tenantMembers.findByUserAndTenant(userId, tenantId);
  if (!['owner', 'admin'].includes(inviter.role)) {
    return res.status(403).json({ error: 'Insufficient permissions' });
  }

  // Check plan limits
  const tenant = await db.tenants.findById(tenantId);
  const plan = await db.subscriptionPlans.findById(tenant.planId);
  const currentMembers = await db.tenantMembers.countByTenant(tenantId);

  if (plan.limits.teamMembers !== -1 && currentMembers >= plan.limits.teamMembers) {
    return res.status(403).json({
      error: 'Team member limit reached',
      limit: plan.limits.teamMembers,
    });
  }

  // Check if user already exists
  const existingUser = await db.users.findByEmail(email);

  if (existingUser) {
    // Add to team
    const membership = await db.tenantMembers.create({
      tenantId,
      userId: existingUser.id,
      role,
      invitedBy: userId,
    });

    // Send notification
    await emailService.sendTeamInviteEmail(email, tenant.name);

    return res.json({ membership });
  }

  // Create invitation
  const invitation = await db.invitations.create({
    email,
    tenantId,
    role,
    invitedBy: userId,
    token: crypto.randomBytes(32).toString('hex'),
    expiresAt: new Date(Date.now() + 7 * 24 * 60 * 60 * 1000), // 7 days
  });

  // Send invitation email
  await emailService.sendInvitationEmail(email, invitation.token, tenant.name);

  res.json({ invitation });
}
```

### Accept Invitation

```typescript
// POST /api/teams/accept-invitation
export async function acceptInvitation(req: Request, res: Response) {
  const { token } = req.body;

  const invitation = await db.invitations.findByToken(token);

  if (!invitation || invitation.expiresAt < new Date()) {
    return res.status(400).json({ error: 'Invalid or expired invitation' });
  }

  // Create or find user
  let user = await db.users.findByEmail(invitation.email);

  if (!user) {
    // User needs to complete registration
    return res.json({
      requiresRegistration: true,
      email: invitation.email,
      token,
    });
  }

  // Add user to team
  await db.tenantMembers.create({
    tenantId: invitation.tenantId,
    userId: user.id,
    role: invitation.role,
  });

  // Delete invitation
  await db.invitations.delete(invitation.id);

  res.json({ success: true });
}
```

## Tenant Context Enforcement

### Query Scoping

Always scope database queries by tenant:

```typescript
// ❌ WRONG - No tenant scoping
const executions = await db.workflowExecutions.findAll();

// ✅ CORRECT - Scoped to tenant
const executions = await db.workflowExecutions.findByTenantId(req.tenantId);
```

### Query Helper

```typescript
export class TenantScopedRepository<T> {
  constructor(private tableName: string) {}

  async findByTenant(tenantId: string, filters?: any): Promise<T[]> {
    return db(this.tableName)
      .where({ tenant_id: tenantId, ...filters })
      .select('*');
  }

  async createForTenant(tenantId: string, data: Partial<T>): Promise<T> {
    return db(this.tableName).insert({
      ...data,
      tenant_id: tenantId,
    }).returning('*');
  }

  async updateForTenant(
    tenantId: string,
    id: string,
    data: Partial<T>
  ): Promise<T> {
    return db(this.tableName)
      .where({ id, tenant_id: tenantId })
      .update(data)
      .returning('*');
  }

  async deleteForTenant(tenantId: string, id: string): Promise<void> {
    await db(this.tableName)
      .where({ id, tenant_id: tenantId })
      .delete();
  }
}
```

## Security Considerations

### 1. Prevent Tenant Leakage

```typescript
// Validation middleware to ensure tenant_id is never in request body
export function preventTenantIdInBody(
  req: Request,
  res: Response,
  next: NextFunction
) {
  if (req.body.tenantId || req.body.tenant_id) {
    return res.status(400).json({
      error: 'tenant_id cannot be provided in request body',
    });
  }
  next();
}
```

### 2. Audit Logging

```typescript
// Log all tenant actions
export async function auditLog(params: {
  tenantId: string;
  userId: string;
  action: string;
  resource: string;
  resourceId: string;
  metadata?: any;
}) {
  await db.auditLogs.create({
    ...params,
    createdAt: new Date(),
  });
}
```

### 3. Rate Limiting Per Tenant

```typescript
export function rateLimitByTenant(maxRequests: number, windowMs: number) {
  return async (req: Request, res: Response, next: NextFunction) => {
    const { tenantId } = req.user;
    const key = `rate_limit:${tenantId}`;

    const current = await redis.incr(key);

    if (current === 1) {
      await redis.expire(key, Math.floor(windowMs / 1000));
    }

    if (current > maxRequests) {
      return res.status(429).json({
        error: 'Rate limit exceeded',
        retryAfter: await redis.ttl(key),
      });
    }

    next();
  };
}
```

## Migration from Single-Tenant

If migrating from single-tenant to multi-tenant:

```sql
-- Add tenant_id to existing tables
ALTER TABLE workflow_executions ADD COLUMN tenant_id UUID;

-- Create default tenant for existing data
INSERT INTO tenants (id, name, slug, owner_id)
VALUES (gen_random_uuid(), 'Default Workspace', 'default', <owner_user_id>);

-- Update existing data with default tenant
UPDATE workflow_executions
SET tenant_id = (SELECT id FROM tenants WHERE slug = 'default');

-- Make tenant_id required
ALTER TABLE workflow_executions ALTER COLUMN tenant_id SET NOT NULL;

-- Add foreign key constraint
ALTER TABLE workflow_executions
ADD CONSTRAINT fk_workflow_executions_tenant
FOREIGN KEY (tenant_id) REFERENCES tenants(id) ON DELETE CASCADE;
```

## Next Steps

1. Review [API Specification](./API_SPECIFICATION.md)
2. Configure [Payment Integration](./PAYMENT_INTEGRATION.md)
3. Set up authentication providers
4. Implement RBAC
5. Test tenant isolation
