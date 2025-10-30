# DEPLOYMENT

## Dev
- Run Postgres (Neon/Supabase). `DATABASE_URL` set. `pnpm prisma migrate dev`.
- `pnpm dev` to run Next app. Use Stripe CLI: `stripe listen --forward-to localhost:3000/api/stripe/webhook`.
- Simulate Twilio webhook with a signed request or dev token.

## Prod
- Vercel app with environment variables.
- Neon Postgres with connection pooling.
- Stripe/QBO/Twilio webhooks pointed at prod URLs.
- Backups enabled; error monitoring (Vercel/Logflare or similar).
