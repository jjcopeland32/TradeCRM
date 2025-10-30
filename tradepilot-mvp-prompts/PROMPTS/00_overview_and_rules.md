# 00 — Overview & Agent Working Rules

You are an elite AI software engineer. Follow these rules exactly:

1) **Single source of truth**: This prompt pack. Do not add unrelated libs. Favor boring, proven tech.  
2) **Stack**: Next.js 15 (App Router, TS), Prisma + PostgreSQL, Auth.js, Stripe, Twilio, QBO.  
3) **Security-first**: Validate input, enforce RBAC server-side, verify webhooks.  
4) **Small steps**: After each file change, run typecheck/build/tests; fix all issues before proceeding.  
5) **Determinism**: Commit early/often with meaningful messages. Do not handwave.  
6) **Degrade gracefully**: If env keys missing, stub features with clear banners/logs.  
7) **Docs**: Update docs as you implement; keep API and schema in sync with code.  
8) **Testing**: Implement unit tests for util/formatting, and integration tests for API routes.  
9) **Observability**: Add request logging, error handling, and minimal audit trail.

**Deliverable**: a working MVP that satisfies acceptance criteria in each prompt. When done, produce a short RELEASE_NOTES.md summarizing features and known gaps.
