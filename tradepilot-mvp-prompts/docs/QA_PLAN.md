# QA PLAN

## Smoke Tests
- Register/login; create org; switch org.
- Create lead via form; check appears in pipeline.
- Create quote; generate PDF; send link.
- Accept quote; invoice generated.
- Pay invoice (Stripe test); webhook marks PAID.
- Dashboard metrics reflect new payment.

## Regression
- RBAC: each role limited correctly.
- Missing envs: app degrades with visible banners, no crashes.
