# 06 — Invoicing & Payments (Stripe)

**Goal**: Convert accepted quotes to invoices, collect payment via Stripe, and reconcile via webhook.

## Features
- Generate invoice from quote; allow manual invoice creation.
- "Pay Invoice" launches **Stripe Checkout** with line items mapped.
- Webhook `/api/stripe/webhook` verifies signature; on `payment_intent.succeeded` → record Payment, mark Invoice PAID, update DSO metrics.
- Email/SMS receipts to customer.
- AR reminders: nightly job to remind OPEN invoices (cron or on-demand action).

## Acceptance Criteria
- End‑to‑end: create invoice → pay via Stripe test card → webhook updates DB → UI shows PAID.  
- If Stripe env missing, display "Payments disabled" and allow marking "Paid (offline)" with reason.  
- Unit test for Stripe webhook signature verification helper.
