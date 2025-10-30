# 01 — Bootstrap Monorepo

**Goal**: Scaffold a TypeScript monorepo for TradePilot MVP with Next.js app, shared packages, and basic tooling.

## Requirements
- Package manager: **pnpm**
- Workspace layout:
```
/apps/web          # Next.js 15 app (App Router)
/packages/ui       # shared components (button, input, modal, toast)
/packages/config   # eslint, tsconfig, tailwind, prettier
/prisma            # prisma schema and migrations
```
- Tooling:
  - TypeScript `strict: true`
  - ESLint + Prettier (sane defaults)
  - TailwindCSS in web app
  - `dotenv` support; read `.env.local` in dev
  - Basic request logger (middleware) and error boundary
- Scripts:
  - root: `pnpm build`, `pnpm dev`, `pnpm test`, `pnpm lint`, `pnpm format`
  - web: `dev`, `build`, `start`, `lint`, `typecheck`
- Commit hooks: Husky + lint-staged (format and lint staged files)

## Steps
1. Init pnpm workspace and package.json in root with workspaces.  
2. Create Next.js 15 app in `/apps/web` with TS and App Router.  
3. Add TailwindCSS to web; include a minimalist theme.  
4. Add `/packages/ui` with a basic Button, Input, Modal, Toast.  
5. Add `/packages/config` exporting shared ESLint, tsconfig, prettier, tailwind presets.  
6. Configure **Prisma** in `/prisma`; generate client for web app.  
7. Create `.env.example` and load with `dotenv` in dev; add config util.  
8. Add a landing page: login/register links, and a protected `/app` shell after auth.

## Acceptance Criteria
- `pnpm dev` boots web app at `http://localhost:3000` with landing and `/app` placeholder.  
- Lint/typecheck pass; tailwind styles render.  
- Directory matches exactly; scripts work.  
- README updated with run instructions.
