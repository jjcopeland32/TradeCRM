# 11 — Testing & CI

**Goal**: Establish minimal but meaningful tests and CI.

## Tests
- Unit: utils (currency, tax, quote totals), RBAC guards, webhook signature helpers.
- Integration: create lead → create quote → accept → invoice → Stripe webhook → payment recorded.
- E2E (optional): Playwright smoke test for auth + lead→quote.

## CI
- GitHub Actions: lint, typecheck, unit/integration tests on PR.
- Preview deploy (Vercel) for `main` and PRs.

## Acceptance Criteria
- `pnpm test` passes locally; CI green on GitHub (or local runner).  
