# Third-Party Integrations Documentation

> **TEMPLATE:** This is a starter template. Content will be populated by the documentation updater agent after commits.

**Maintained by:** Documentation agent (automated)

This document lists all external services, APIs, and SDKs integrated into the application.

---

## Active Integrations

<!-- Example format:
### Stripe (Payment Processing)
**Service:** Stripe Payment Gateway
**Purpose:** Process credit card payments and subscriptions
**SDK:** stripe npm package (v14.0.0)
**Implementation:** src/adapters/payment/StripePaymentGateway.ts
**Documentation:** https://stripe.com/docs/api

**Environment Variables:**
- STRIPE_SECRET_KEY - API secret key (required)
- STRIPE_WEBHOOK_SECRET - Webhook signature secret (required)

**API Endpoints Used:**
- POST /v1/charges - Create charge
- POST /v1/customers - Create customer

**Rate Limits:**
- 100 requests per second (production)

**Webhooks:**
- charge.succeeded → src/infrastructure/http/webhooks/StripeWebhookHandler.ts:15

**Error Handling:**
- Retries: 3 attempts with exponential backoff
- Circuit breaker: Opens after 5 consecutive failures

**Test Mode:**
- Use test API keys in development
- Test cards: https://stripe.com/docs/testing
-->

---

## Integration Categories

### Payment Processors

<!-- Payment service integrations -->

### Email Services

<!-- Email service integrations -->

### Analytics

<!-- Analytics integrations -->

### Storage

<!-- Cloud storage integrations (S3, etc.) -->

### Monitoring

<!-- Monitoring services (Sentry, DataDog, etc.) -->

---

## Credential Management

All API keys and secrets are:
- Stored in environment variables
- Managed by secrets manager in production
- Never committed to version control

---

## Testing Strategies

<!-- Document test mode and mocking strategy for each integration -->

---

## Monitoring & Alerts

**Health Checks:**
- Integration health check endpoints
- Monitored every 5 minutes

**Metrics Tracked:**
- Request success rate
- Average response time
- Error rate by integration
- Circuit breaker state

---

## Deprecated Integrations

<!-- Removed integrations documented here with removal date -->

---

## Changelog

| Date | Change | Integration | Author |
|------|--------|-------------|--------|
| | | | |