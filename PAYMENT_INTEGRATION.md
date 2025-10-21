# Payment Integration Specification

## Overview

The n8n SaaS boilerplate supports multiple pricing models with Stripe and Paddle integration for payment processing. This document outlines the payment architecture, subscription management, and billing implementation.

## Supported Payment Providers

### Primary: Stripe
- Comprehensive subscription management
- Usage-based billing support
- Strong API and webhook system
- Global payment methods
- Built-in invoicing

### Alternative: Paddle
- Merchant of record (handles tax/VAT)
- Simpler compliance
- Global payment support
- Lower development overhead

## Pricing Models

### 1. Subscription-Based Pricing

```typescript
interface SubscriptionPlan {
  id: string;
  name: string;
  slug: string;
  description: string;
  pricing: {
    monthly: number;
    yearly: number;
    currency: string;
  };
  limits: {
    workflowExecutions: number; // per month
    apiCalls: number;
    chatMessages: number;
    teamMembers: number;
    storage: number; // MB
  };
  features: string[];
  stripePriceId: {
    monthly: string;
    yearly: string;
  };
}
```

**Example Plans**:

```typescript
const PLANS: SubscriptionPlan[] = [
  {
    id: 'free',
    name: 'Free',
    slug: 'free',
    description: 'Perfect for trying out',
    pricing: {
      monthly: 0,
      yearly: 0,
      currency: 'USD'
    },
    limits: {
      workflowExecutions: 100,
      apiCalls: 1000,
      chatMessages: 50,
      teamMembers: 1,
      storage: 100
    },
    features: [
      'Basic workflow execution',
      'Community support',
      'Email notifications'
    ],
    stripePriceId: {
      monthly: '',
      yearly: ''
    }
  },
  {
    id: 'pro',
    name: 'Pro',
    slug: 'pro',
    description: 'For growing businesses',
    pricing: {
      monthly: 29,
      yearly: 290, // ~17% discount
      currency: 'USD'
    },
    limits: {
      workflowExecutions: 10000,
      apiCalls: 100000,
      chatMessages: 5000,
      teamMembers: 5,
      storage: 5000
    },
    features: [
      'All Free features',
      'Priority support',
      'Advanced analytics',
      'Custom branding',
      'Webhooks',
      'API access'
    ],
    stripePriceId: {
      monthly: 'price_xxxxxxxxxxxxx',
      yearly: 'price_yyyyyyyyyyyyy'
    }
  },
  {
    id: 'enterprise',
    name: 'Enterprise',
    slug: 'enterprise',
    description: 'For large organizations',
    pricing: {
      monthly: 299,
      yearly: 2990,
      currency: 'USD'
    },
    limits: {
      workflowExecutions: -1, // unlimited
      apiCalls: -1,
      chatMessages: -1,
      teamMembers: -1,
      storage: 50000
    },
    features: [
      'All Pro features',
      'Dedicated support',
      'SLA guarantee',
      'SSO/SAML',
      'Custom integrations',
      'Dedicated instance option',
      'White-label solution'
    ],
    stripePriceId: {
      monthly: 'price_zzzzzzzzzzzzz',
      yearly: 'price_aaaaaaaaaaaaa'
    }
  }
];
```

### 2. Usage-Based Pricing

```typescript
interface UsagePricing {
  metric: string;
  tiers: Array<{
    upTo: number | null; // null = unlimited
    unitPrice: number;
    flatFee?: number;
  }>;
}

const USAGE_PRICING: UsagePricing[] = [
  {
    metric: 'workflow_executions',
    tiers: [
      { upTo: 1000, unitPrice: 0, flatFee: 0 }, // Free tier
      { upTo: 10000, unitPrice: 0.01 }, // $0.01 per execution
      { upTo: 100000, unitPrice: 0.008 }, // Volume discount
      { upTo: null, unitPrice: 0.005 } // Highest volume
    ]
  },
  {
    metric: 'api_calls',
    tiers: [
      { upTo: 10000, unitPrice: 0 },
      { upTo: 100000, unitPrice: 0.001 },
      { upTo: null, unitPrice: 0.0005 }
    ]
  }
];
```

### 3. Hybrid Model

Base subscription + usage overages

```typescript
interface HybridPlan extends SubscriptionPlan {
  overageRates: {
    workflowExecutions: number; // price per execution over limit
    apiCalls: number;
    chatMessages: number;
  };
}
```

## Stripe Integration

### Setup

```typescript
// backend/src/services/stripe.service.ts
import Stripe from 'stripe';

export class StripeService {
  private stripe: Stripe;

  constructor() {
    this.stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, {
      apiVersion: '2024-11-20.acacia',
    });
  }

  // Create customer
  async createCustomer(params: {
    email: string;
    name: string;
    tenantId: string;
  }): Promise<Stripe.Customer> {
    return this.stripe.customers.create({
      email: params.email,
      name: params.name,
      metadata: {
        tenantId: params.tenantId,
      },
    });
  }

  // Create subscription
  async createSubscription(params: {
    customerId: string;
    priceId: string;
    tenantId: string;
    trialDays?: number;
  }): Promise<Stripe.Subscription> {
    return this.stripe.subscriptions.create({
      customer: params.customerId,
      items: [{ price: params.priceId }],
      trial_period_days: params.trialDays,
      metadata: {
        tenantId: params.tenantId,
      },
      payment_behavior: 'default_incomplete',
      payment_settings: {
        save_default_payment_method: 'on_subscription',
      },
      expand: ['latest_invoice.payment_intent'],
    });
  }

  // Update subscription
  async updateSubscription(params: {
    subscriptionId: string;
    newPriceId: string;
    prorationBehavior?: 'create_prorations' | 'none' | 'always_invoice';
  }): Promise<Stripe.Subscription> {
    const subscription = await this.stripe.subscriptions.retrieve(
      params.subscriptionId
    );

    return this.stripe.subscriptions.update(params.subscriptionId, {
      items: [
        {
          id: subscription.items.data[0].id,
          price: params.newPriceId,
        },
      ],
      proration_behavior: params.prorationBehavior || 'create_prorations',
    });
  }

  // Cancel subscription
  async cancelSubscription(
    subscriptionId: string,
    cancelAtPeriodEnd: boolean = true
  ): Promise<Stripe.Subscription> {
    if (cancelAtPeriodEnd) {
      return this.stripe.subscriptions.update(subscriptionId, {
        cancel_at_period_end: true,
      });
    }
    return this.stripe.subscriptions.cancel(subscriptionId);
  }

  // Record usage (for usage-based billing)
  async recordUsage(params: {
    subscriptionItemId: string;
    quantity: number;
    timestamp?: number;
  }): Promise<Stripe.UsageRecord> {
    return this.stripe.subscriptionItems.createUsageRecord(
      params.subscriptionItemId,
      {
        quantity: params.quantity,
        timestamp: params.timestamp || Math.floor(Date.now() / 1000),
        action: 'increment',
      }
    );
  }

  // Create checkout session
  async createCheckoutSession(params: {
    customerId: string;
    priceId: string;
    successUrl: string;
    cancelUrl: string;
    tenantId: string;
  }): Promise<Stripe.Checkout.Session> {
    return this.stripe.checkout.sessions.create({
      customer: params.customerId,
      line_items: [
        {
          price: params.priceId,
          quantity: 1,
        },
      ],
      mode: 'subscription',
      success_url: params.successUrl,
      cancel_url: params.cancelUrl,
      metadata: {
        tenantId: params.tenantId,
      },
    });
  }

  // Create customer portal session
  async createPortalSession(params: {
    customerId: string;
    returnUrl: string;
  }): Promise<Stripe.BillingPortal.Session> {
    return this.stripe.billingPortal.sessions.create({
      customer: params.customerId,
      return_url: params.returnUrl,
    });
  }
}
```

### Webhook Handler

```typescript
// backend/src/controllers/stripe-webhook.controller.ts
import { Request, Response } from 'express';
import Stripe from 'stripe';

export class StripeWebhookController {
  private stripe: Stripe;

  constructor() {
    this.stripe = new Stripe(process.env.STRIPE_SECRET_KEY!);
  }

  async handleWebhook(req: Request, res: Response) {
    const sig = req.headers['stripe-signature'] as string;
    let event: Stripe.Event;

    try {
      event = this.stripe.webhooks.constructEvent(
        req.body,
        sig,
        process.env.STRIPE_WEBHOOK_SECRET!
      );
    } catch (err) {
      console.error('Webhook signature verification failed:', err);
      return res.status(400).send(`Webhook Error: ${err.message}`);
    }

    // Handle the event
    switch (event.type) {
      case 'customer.subscription.created':
        await this.handleSubscriptionCreated(event.data.object);
        break;

      case 'customer.subscription.updated':
        await this.handleSubscriptionUpdated(event.data.object);
        break;

      case 'customer.subscription.deleted':
        await this.handleSubscriptionDeleted(event.data.object);
        break;

      case 'invoice.payment_succeeded':
        await this.handlePaymentSucceeded(event.data.object);
        break;

      case 'invoice.payment_failed':
        await this.handlePaymentFailed(event.data.object);
        break;

      case 'customer.subscription.trial_will_end':
        await this.handleTrialWillEnd(event.data.object);
        break;

      default:
        console.log(`Unhandled event type: ${event.type}`);
    }

    res.json({ received: true });
  }

  private async handleSubscriptionCreated(subscription: Stripe.Subscription) {
    const tenantId = subscription.metadata.tenantId;

    await db.subscriptions.create({
      tenantId,
      stripeSubscriptionId: subscription.id,
      stripeCustomerId: subscription.customer as string,
      status: subscription.status,
      currentPeriodStart: new Date(subscription.current_period_start * 1000),
      currentPeriodEnd: new Date(subscription.current_period_end * 1000),
      planId: this.getPlanIdFromPriceId(subscription.items.data[0].price.id),
    });

    // Send welcome email
    await emailService.sendWelcomeEmail(tenantId);
  }

  private async handleSubscriptionUpdated(subscription: Stripe.Subscription) {
    await db.subscriptions.updateByStripeId(subscription.id, {
      status: subscription.status,
      currentPeriodStart: new Date(subscription.current_period_start * 1000),
      currentPeriodEnd: new Date(subscription.current_period_end * 1000),
      cancelAtPeriodEnd: subscription.cancel_at_period_end,
    });
  }

  private async handleSubscriptionDeleted(subscription: Stripe.Subscription) {
    await db.subscriptions.updateByStripeId(subscription.id, {
      status: 'cancelled',
    });

    // Downgrade to free plan
    const tenantId = subscription.metadata.tenantId;
    await tenantService.downgradeToFreePlan(tenantId);
  }

  private async handlePaymentSucceeded(invoice: Stripe.Invoice) {
    // Record successful payment
    await db.payments.create({
      tenantId: invoice.metadata?.tenantId,
      amount: invoice.amount_paid / 100,
      currency: invoice.currency,
      status: 'succeeded',
      invoiceId: invoice.id,
      paidAt: new Date(),
    });

    // Send invoice email
    await emailService.sendInvoice(invoice);
  }

  private async handlePaymentFailed(invoice: Stripe.Invoice) {
    const tenantId = invoice.metadata?.tenantId;

    // Record failed payment
    await db.payments.create({
      tenantId,
      amount: invoice.amount_due / 100,
      currency: invoice.currency,
      status: 'failed',
      invoiceId: invoice.id,
    });

    // Send payment failed email
    await emailService.sendPaymentFailedEmail(tenantId, invoice);

    // Implement dunning logic
    await billingService.handleFailedPayment(tenantId);
  }

  private async handleTrialWillEnd(subscription: Stripe.Subscription) {
    const tenantId = subscription.metadata.tenantId;
    await emailService.sendTrialEndingEmail(tenantId, subscription.trial_end!);
  }
}
```

## Usage Metering

### Track Usage

```typescript
// backend/src/services/usage-metering.service.ts
export class UsageMeteringService {
  async recordUsage(params: {
    tenantId: string;
    metricType: 'workflow_execution' | 'api_call' | 'chat_message';
    quantity?: number;
    metadata?: Record<string, any>;
  }): Promise<void> {
    // Save to database
    await db.usageMetrics.create({
      tenantId: params.tenantId,
      metricType: params.metricType,
      metricValue: params.quantity || 1,
      metadata: params.metadata,
      createdAt: new Date(),
    });

    // Check if usage limits exceeded
    const limits = await this.checkUsageLimits(params.tenantId);

    if (limits.exceeded) {
      // Send alert or block further usage
      await this.handleUsageExceeded(params.tenantId, limits);
    }

    // If using Stripe usage-based billing, report to Stripe
    const subscription = await db.subscriptions.findByTenantId(params.tenantId);
    if (subscription?.usageBasedBilling) {
      await stripeService.recordUsage({
        subscriptionItemId: subscription.stripeSubscriptionItemId,
        quantity: params.quantity || 1,
      });
    }
  }

  async getUsageForPeriod(
    tenantId: string,
    startDate: Date,
    endDate: Date
  ): Promise<UsageSummary> {
    const metrics = await db.usageMetrics.findByTenantAndDateRange(
      tenantId,
      startDate,
      endDate
    );

    return {
      workflowExecutions: metrics
        .filter((m) => m.metricType === 'workflow_execution')
        .reduce((sum, m) => sum + m.metricValue, 0),
      apiCalls: metrics
        .filter((m) => m.metricType === 'api_call')
        .reduce((sum, m) => sum + m.metricValue, 0),
      chatMessages: metrics
        .filter((m) => m.metricType === 'chat_message')
        .reduce((sum, m) => sum + m.metricValue, 0),
    };
  }

  async checkUsageLimits(tenantId: string): Promise<{
    exceeded: boolean;
    limits: any;
    current: any;
  }> {
    const tenant = await db.tenants.findById(tenantId);
    const plan = await db.subscriptionPlans.findById(tenant.planId);

    const currentPeriodStart = new Date();
    currentPeriodStart.setDate(1); // Start of current month

    const usage = await this.getUsageForPeriod(
      tenantId,
      currentPeriodStart,
      new Date()
    );

    const exceeded =
      (plan.limits.workflowExecutions !== -1 &&
       usage.workflowExecutions >= plan.limits.workflowExecutions) ||
      (plan.limits.apiCalls !== -1 &&
       usage.apiCalls >= plan.limits.apiCalls);

    return {
      exceeded,
      limits: plan.limits,
      current: usage,
    };
  }
}
```

## Subscription Management API

### API Endpoints

```typescript
// GET /api/billing/plans
// Get available subscription plans
router.get('/billing/plans', async (req, res) => {
  const plans = await db.subscriptionPlans.findAll();
  res.json({ plans });
});

// POST /api/billing/checkout
// Create checkout session
router.post('/billing/checkout', authenticate, async (req, res) => {
  const { priceId, billingInterval } = req.body;
  const { tenantId } = req.user;

  const tenant = await db.tenants.findById(tenantId);

  let customerId = tenant.stripeCustomerId;
  if (!customerId) {
    const customer = await stripeService.createCustomer({
      email: req.user.email,
      name: tenant.name,
      tenantId,
    });
    customerId = customer.id;
    await db.tenants.update(tenantId, { stripeCustomerId: customerId });
  }

  const session = await stripeService.createCheckoutSession({
    customerId,
    priceId,
    successUrl: `${process.env.APP_URL}/billing/success`,
    cancelUrl: `${process.env.APP_URL}/billing/cancel`,
    tenantId,
  });

  res.json({ sessionId: session.id, url: session.url });
});

// POST /api/billing/portal
// Create customer portal session
router.post('/billing/portal', authenticate, async (req, res) => {
  const { tenantId } = req.user;
  const tenant = await db.tenants.findById(tenantId);

  const session = await stripeService.createPortalSession({
    customerId: tenant.stripeCustomerId,
    returnUrl: `${process.env.APP_URL}/dashboard`,
  });

  res.json({ url: session.url });
});

// GET /api/billing/subscription
// Get current subscription
router.get('/billing/subscription', authenticate, async (req, res) => {
  const { tenantId } = req.user;
  const subscription = await db.subscriptions.findByTenantId(tenantId);

  if (subscription) {
    const plan = await db.subscriptionPlans.findById(subscription.planId);
    res.json({ subscription, plan });
  } else {
    res.json({ subscription: null });
  }
});

// GET /api/billing/usage
// Get usage for current period
router.get('/billing/usage', authenticate, async (req, res) => {
  const { tenantId } = req.user;
  const subscription = await db.subscriptions.findByTenantId(tenantId);

  const usage = await usageMeteringService.getUsageForPeriod(
    tenantId,
    subscription.currentPeriodStart,
    new Date()
  );

  const plan = await db.subscriptionPlans.findById(subscription.planId);

  res.json({
    usage,
    limits: plan.limits,
    periodStart: subscription.currentPeriodStart,
    periodEnd: subscription.currentPeriodEnd,
  });
});
```

## Dunning Management

Handle failed payments gracefully:

```typescript
export class DunningService {
  async handleFailedPayment(tenantId: string): Promise<void> {
    const failedPayments = await db.payments.countFailedPayments(tenantId);

    if (failedPayments === 1) {
      // First failure - send friendly reminder
      await emailService.sendPaymentReminderEmail(tenantId, 'soft');
    } else if (failedPayments === 2) {
      // Second failure - more urgent
      await emailService.sendPaymentReminderEmail(tenantId, 'urgent');
    } else if (failedPayments >= 3) {
      // Third failure - suspend account
      await tenantService.suspendAccount(tenantId);
      await emailService.sendAccountSuspendedEmail(tenantId);
    }
  }
}
```

## Frontend Integration

### Checkout Component (React)

```typescript
// frontend/components/Checkout.tsx
import { loadStripe } from '@stripe/stripe-js';

const stripePromise = loadStripe(process.env.NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY!);

export function Checkout({ priceId }: { priceId: string }) {
  const handleCheckout = async () => {
    const response = await fetch('/api/billing/checkout', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ priceId }),
    });

    const { sessionId } = await response.json();
    const stripe = await stripePromise;

    await stripe?.redirectToCheckout({ sessionId });
  };

  return (
    <button onClick={handleCheckout}>
      Subscribe Now
    </button>
  );
}
```

## Testing

### Test Mode

Use Stripe test mode for development:
- Test card: 4242 4242 4242 4242
- Any future expiry date
- Any 3-digit CVC

### Webhook Testing

```bash
# Install Stripe CLI
brew install stripe/stripe-cli/stripe

# Login
stripe login

# Forward webhooks to local server
stripe listen --forward-to localhost:3000/api/webhooks/stripe

# Trigger test events
stripe trigger payment_intent.succeeded
```

## Next Steps

1. Review [Multi-Tenancy Guide](./MULTI_TENANCY.md)
2. Check [API Specification](./API_SPECIFICATION.md)
3. Configure payment provider credentials
4. Set up webhook endpoints
5. Test checkout flow
