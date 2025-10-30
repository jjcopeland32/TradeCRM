# TradePilot MVP — Build Pack for an AI Coding Agent (Codex/Cursor/Copilot)

**Date:** 2025-10-30

This repo contains **prescriptive prompts** and **reference docs** for an AI coding agent to build the **TradePilot** MVP end‑to‑end. The MVP is a **vertical SaaS** for roofing/HVAC contractors focused on: **lead intake (incl. missed‑call SMS), quote builder, invoice & payments (Stripe), QuickBooks Online sync, lightweight CRM pipeline, and basic reporting.**

> **How to use this pack**
> 1) Open your AI IDE (Cursor/Copilot/Cline/etc.).  
> 2) Create an **empty monorepo** folder locally.  
> 3) Start with `PROMPTS/00_overview_and_rules.md` and paste its content into the agent.  
> 4) Proceed **in order** through the numbered prompts. Do not skip.  
> 5) Keep the agent on a **tight feedback loop**: after each prompt, run the code, fix, test, then move to the next prompt.

---

## Target Stack (prescriptive)
- **Frontend/Backend**: **Next.js 15** (App Router, TypeScript) with **tRPC** for typed API *or* REST (prompt chooses tRPC, but allows REST fallback).
- **ORM/DB**: **Prisma** + **PostgreSQL** (Neon or Supabase in dev/prod).
- **Auth**: **Auth.js (NextAuth)** with Email/Password (Credential) + Magic Link (optional) and **Organization/Role** model (Owner, Admin, Estimator, Tech).
- **Payments**: **Stripe Checkout/Payment Links + Webhooks**.
- **Accounting Sync**: **QuickBooks Online (QBO) Sandbox** OAuth2 (with graceful stub if keys absent).
- **SMS**: **Twilio** for missed‑call autoresponder + lead qualification SMS.
- **Email (optional)**: **Resend** or **SendGrid**.
- **File Storage (optional)**: local for dev; S3/Supabase for prod (for photos/attachments).
- **Deployment**: **Vercel** (web/app) + **Neon** (DB). Webhooks supported via Vercel Serverless.

## MVP Scope (must-have)
1. **AI missed-call intake**: If a call is missed, send SMS auto‑reply with a link to a short intake form. Store lead. (Dev uses Twilio inbound webhook simulator.)
2. **Lead → Quote**: Quote builder with trade‑specific templates (roof squares/materials/labor). Generate PDF and capture **e‑signature**.
3. **Invoice & Pay**: Create invoice from accepted quote; **Stripe Checkout** for card/ACH; handle webhooks; record payment.
4. **QBO Sync**: Push Customer, Invoice, Payment to QBO Sandbox (or stub log if not configured).
5. **Light CRM**: Kanban stages (New, Quoted, Won, Lost), tasks, activity log (SMS/email/notes).
6. **Reporting**: Quotes sent, win rate, DSO, collected cash (daily/weekly).

## Directory (what this pack provides)
```
tradepilot-mvp-prompts/
├─ README.md  ← you are here
├─ .env.example
├─ PROMPTS/   ← feed these to your agent in order
│  ├─ 00_overview_and_rules.md
│  ├─ 01_bootstrap_monorepo.md
│  ├─ 02_auth_users_orgs_roles.md
│  ├─ 03_db_schema_prisma.md
│  ├─ 04_lead_intake_sms_twilio.md
│  ├─ 05_quote_builder_pdf_esign.md
│  ├─ 06_invoice_payments_stripe.md
│  ├─ 07_qbo_sync_oauth.md
│  ├─ 08_crm_pipeline_tasks.md
│  ├─ 09_reporting_metrics.md
│  ├─ 10_security_logging_audit.md
│  ├─ 11_testing_ci.md
│  ├─ 12_deployment_vercel_neon.md
│  ├─ 13_seed_data_fixtures.md
│  └─ 14_api_contracts_trpc_rest.md
└─ docs/
   ├─ ARCHITECTURE.md
   ├─ API_SPEC.md
   ├─ DATA_MODEL.md
   ├─ SECURITY.md
   ├─ DEPLOYMENT.md
   ├─ QA_PLAN.md
   └─ CHANGELOG_TEMPLATE.md
```

## Quickstart (human)
1. Duplicate `.env.example` → `.env.local` and fill values.  
2. Ask your agent to run `pnpm install`, `pnpm prisma migrate dev`, and `pnpm dev`.  
3. Use the **seed script** to create demo org and users.  
4. Run **Stripe** and **Twilio** webhook emulators locally; verify logs.  
5. Deploy to Vercel + Neon; rotate keys; retest webhooks.

---

## Non‑negotiable Quality Bar
- TypeScript strict mode. ESLint + Prettier clean.  
- Role‑based access control enforced **server‑side**.  
- Prisma schema and migration history committed.  
- Webhooks verified (Stripe signatures; Twilio auth).  
- Minimal PII, encrypted at rest where stored (if any).  
- **Observability**: request logging, error boundaries, audit trail for critical actions.

See `PROMPTS/00_overview_and_rules.md` to begin.
