# 12 — Deployment (Vercel + Neon)

**Goal**: Deploy a working MVP with webhooks wired.

## Steps
1. Create Neon DB; set `DATABASE_URL`. Run migrations.
2. Deploy to Vercel (project = apps/web); set env vars; connect to repo.
3. Configure **Stripe** webhook to Vercel URL `/api/stripe/webhook`.
4. Configure **Twilio** webhook to Vercel URL `/api/twilio/inbound` (protect via token).
5. Optionally configure **QBO** OAuth redirect to `/api/qbo/callback`.
6. Rotate secrets; verify logs and dashboards.

## Acceptance Criteria
- Live URL usable by a test org; can create lead, send quote, pay invoice, see dashboard.  
