# 03 — Database Schema (Prisma)

**Goal**: Define and migrate all core entities for MVP.

## Entities
- Lead: id, orgId, source(enum PHONE|WEB|REFERRAL|MANUAL), name, phone, email, address, notes, status(enum NEW|QUALIFIED|DISQUALIFIED), createdAt
- Communication: id, orgId, leadId?, channel(enum SMS|EMAIL|CALL|NOTE), direction(enum IN|OUT), body, meta(json), createdAt
- Quote: id, orgId, leadId, number(seq), items(json or line-item table), subtotal, tax, total, status(enum DRAFT|SENT|ACCEPTED|REJECTED), pdfUrl?, signedAt?
- Invoice: id, orgId, quoteId?, customerRef, number(seq), total, balance, status(enum DRAFT|OPEN|PAID|VOID), stripeCheckoutId?, createdAt
- Payment: id, orgId, invoiceId, amount, method(enum CARD|ACH), stripePaymentIntentId?, createdAt
- Job: id, orgId, leadId, quoteId?, status(enum SCHEDULED|IN_PROGRESS|COMPLETE|CANCELLED)
- Task: id, orgId, leadId?, jobId?, title, dueAt, assignedToUserId?, done
- ReportSnapshot: id, orgId, period(date), metrics(json)

## Notes
- Prefer separate **LineItem** table over JSON if you want granular reporting; MVP may start with JSON + zod validation.
- Add audit fields: createdAt, updatedAt on most tables.
- Add composite indexes on (orgId, status), etc.

## Acceptance Criteria
- Prisma schema defined; `prisma migrate dev` completes.  
- Seed script creates: 1 org, 1 owner user, 1 estimator, a handful of leads/quotes.
