# 07 — QuickBooks Online (QBO) Sync (OAuth2)

**Goal**: Push Customers, Invoices, Payments to QBO Sandbox; gracefully stub if keys absent.

## Features
- OAuth connect page `/app/settings/integrations/qbo` with connect/disconnect.
- Store tokens encrypted; refresh automatically.
- Map org → QBO Company (realmId).
- On invoice paid, push Payment; on invoice created, push Customer (if needed) + Invoice.
- Sync status per entity with lastSyncAt and lastError.

## Acceptance Criteria
- With sandbox keys, can connect and see at least one invoice + payment appear in QBO Sandbox.  
- Without keys, the system **logs intended payloads** and marks status as "stubbed".  
- Clear UI badges for sync state.
