# API SPEC (tRPC-first)

Document key routers/mutations/queries and expected inputs/outputs (zod schemas). Keep in sync with code.

## Examples
### lead.create
Input:
```
{ name: string, phone: string, email?: string, address?: string, notes?: string, source: 'PHONE'|'WEB'|'REFERRAL'|'MANUAL' }
```
Output:
```
{ id: string }
```

### quote.acceptPublic
Input:
```
{ quoteId: string, signerName: string, signatureDataUrl: string, acceptTnC: boolean }
```
Output:
```
{ status: 'ACCEPTED', signedAt: string }
```
