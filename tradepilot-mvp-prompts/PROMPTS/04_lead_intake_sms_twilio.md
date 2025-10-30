# 04 — Lead Intake & SMS (Twilio)

**Goal**: Handle inbound/missed calls via Twilio webhook and send SMS autoresponse with a link to a short lead form.

## Features
- Endpoint: `POST /api/twilio/inbound` (verify with shared token query or Twilio signature).
- If inbound was a missed call: send SMS: "Sorry we missed you. Tap to tell us about your project: {leadFormUrl}"
- Lead form at `/lead/new`: name, phone, email, address, brief description, trade type (Roof/HVAC/Other), photo upload (optional, local dev only).
- Store Lead (status NEW) + Communication entries.
- Org routing: For MVP, route to the **active org** (from env) or org by phone number mapping (later).

## Libraries
- Official Twilio SDK.
- zod validations for form inputs.

## Acceptance Criteria
- Local simulator: calling the endpoint with sample payload triggers SMS to a test number.  
- New lead entries visible in `/app/leads` list, with timeline (communications).  
- If Twilio vars missing, show a banner "SMS disabled" and log stubs instead.
