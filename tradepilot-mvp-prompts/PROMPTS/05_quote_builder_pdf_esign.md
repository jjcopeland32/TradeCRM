# 05 — Quote Builder (PDF + e‑Sign)

**Goal**: Convert a lead to a quote with trade-specific templates and capture acceptance with e‑signature.

## Features
- Quote items: description, qty, unit, unit price, taxable flag; auto totals.
- Roofing helpers: roof squares calculator, material/labor presets (seed data).
- Generate PDF (server) with company branding (org logo, address, license #).
- Send quote via email and SMS (link to public quote page).
- Public quote page `/q/{quoteId}` with "Accept & Sign" flow: typed signature, checkboxes for T&Cs, date/time. On accept → status=ACCEPTED, signedAt.
- Create **Invoice** draft from accepted quote.

## Libraries
- PDF: `pdf-lib` or `@react-pdf/renderer` (server).  
- e‑sign: capture name + signature (canvas); store image and hash.

## Acceptance Criteria
- Create quote from lead; preview PDF; send link.  
- Accept and sign as a customer; invoice draft appears.  
- All operations audited (who/when).  
