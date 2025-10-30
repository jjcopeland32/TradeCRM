# 14 — API Contracts (tRPC & REST Fallback)

**Goal**: Define contracts clearly so front/back stay aligned.

## tRPC Routers
- `auth`: login, register, session, org switch
- `lead`: list/create/update, timeline (communications), upload attachment
- `quote`: create from lead, update, generate pdf, send, accept (public)
- `invoice`: create, list, open/paid, stripe checkout link
- `payment`: list
- `task`: CRUD
- `report`: metrics

## REST (if chosen)
- `POST /api/leads`, `GET /api/leads`, `PATCH /api/leads/:id`
- `POST /api/quotes`, `POST /api/quotes/:id/send`, `POST /api/quotes/:id/accept`
- `POST /api/invoices`, `POST /api/invoices/:id/pay`
- `POST /api/stripe/webhook`, `POST /api/twilio/inbound`
- `GET /api/reports/summary`

## Acceptance Criteria
- Contracts documented in `docs/API_SPEC.md`; types shared between front/back.
