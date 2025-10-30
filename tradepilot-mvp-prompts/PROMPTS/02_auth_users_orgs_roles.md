# 02 — Auth: Users, Orgs, Roles

**Goal**: Implement multi-tenant auth with organizations and role-based access control (RBAC).

## Data Model (Prisma)
- User: id, email(unique), name, password_hash (bcrypt), createdAt
- Organization: id, name, createdAt
- Membership: userId, organizationId, role (OWNER|ADMIN|ESTIMATOR|TECH), unique(userId, organizationId)
- Session (Auth.js)
- VerificationToken (Auth.js) if magic-link enabled

## Requirements
- Auth.js **Credentials** provider (email+password) and (optional) Magic Link.
- New users create an organization on first login (wizard) or join via invite token.
- RBAC helpers: `requireRole(orgId, roles[])` for server actions and API.
- UI:
  - `/auth/register`, `/auth/login`
  - Post‑login org setup page (create org or accept invite)
  - Org switcher in app shell (if multiple orgs)
- Security:
  - Store passwords with bcrypt (12+ rounds).
  - Session JWT configured with org context.
  - Rate limit login/register attempts.

## Acceptance Criteria
- Can register, login, create org, and see `/app` shell with org context.  
- RBAC enforced server side: protected routes reject unauthorized roles.  
- All prisma migrations generated and run.  
- Unit test for RBAC util.
