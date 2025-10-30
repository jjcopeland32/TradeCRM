# 10 — Security, Logging, Audit

**Goal**: Ship sane defaults for a production‑bound MVP.

## Requirements
- Input validation (zod) on server actions/APIs.
- Rate limit auth routes and webhook endpoints.
- Verify signatures: Stripe, Twilio.
- RBAC guard for all mutations.
- Audit table: id, orgId, actorUserId?, action, targetType, targetId, meta, createdAt.
- Request logging middleware with requestId; include in responses.
- Error boundary UI + server error logger (console in dev).

## Acceptance Criteria
- Security checklist documented in `docs/SECURITY.md`.  
- Audit entries appear for critical events (login, role change, quote accept, payment).  
