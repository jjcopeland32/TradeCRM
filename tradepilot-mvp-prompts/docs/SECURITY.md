# SECURITY CHECKLIST

- [ ] Input validation with zod everywhere crossing a trust boundary.
- [ ] RBAC enforced server-side; UI hides unauthorized actions.
- [ ] Passwords hashed with bcrypt (>= 12 rounds).
- [ ] Session cookies: secure, httpOnly; JWT with minimal claims.
- [ ] Stripe webhook: signature verified; idempotency keys used.
- [ ] Twilio webhook: signature or shared token query verified.
- [ ] QBO tokens encrypted; rotated/refresh flow implemented.
- [ ] PII minimized; logs redacted; GDPR-style export/delete (later).
- [ ] Audit log for critical actions.
- [ ] Rate limiting on auth and webhook routes.
