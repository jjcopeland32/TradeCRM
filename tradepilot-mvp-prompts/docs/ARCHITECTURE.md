# ARCHITECTURE

## Overview
TradePilot is a multi-tenant Next.js 15 application with server actions/tRPC for backend logic, Prisma for data, and integrations for SMS (Twilio), payments (Stripe), and accounting (QBO).

- **App Router** organizes routes and server actions.
- **Prisma** models: User, Organization, Membership, Lead, Communication, Quote, Invoice, Payment, Job, Task, ReportSnapshot, Audit.
- **Integrations** are encapsulated behind service modules with graceful stubs if env is missing.
- **RBAC** enforced at server boundary; UI reads from the same policy helpers to hide controls.
- **Webhooks** terminate on serverless functions (Vercel) with signature verification.

## Data Flow (Lead → Cash)
1. Missed call hits `/api/twilio/inbound` → SMS reply with intake link.
2. Customer submits form `/lead/new` → Lead created; comms logged.
3. Estimator drafts Quote → sends PDF link via email/SMS.
4. Customer accepts & signs → Invoice generated.
5. Stripe Checkout → Webhook → Payment recorded; DSO updated.
6. (If connected) QBO receives Customer/Invoice/Payment.

## Resilience
- All integration calls log intent and response; retries on transient failures.
- Minimal PII; redact logs when necessary.
- Feature flags based on env presence.
