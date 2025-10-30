# 13 — Seed Data & Fixtures

**Goal**: Provide realistic seed data for demos and tests.

## Seed
- Org: "Copeland Roofing"
- Users: owner (you), estimator, tech
- Leads: 10 mixed sources, with SMS/email comms
- Quotes: 5 with roofing presets; 2 accepted
- Invoices: 3 open, 2 paid
- Payments: matching Stripe test flows

## Acceptance Criteria
- `pnpm seed` populates dev DB; app loads with meaningful demo state.
