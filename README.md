# Sport ERP
 
**Multi-tenant management system for sports clubs: athletes, groups, subscriptions, cash desk, attendance, payroll and a Telegram bot for parents.**
 
> **Status: Stage 1 of 5, foundation.** The monorepo, tooling, CI and API health checks are in place.
> The domain decisions and the full 17-step delivery plan are written; features land step by step.
> Progress is tracked in [`docs/PROGRESS.md`](docs/PROGRESS.md).
 
---
 
## Why it exists
 
Built for sports clubs, starting with a pilot MMA club. The goal is one place for who trains where, who has paid,
what the cash desk should hold at the end of the day, and what each coach has earned.
 
## What it will do
 
| Area | Scope |
|---|---|
| **Clubs and branches** | Several clubs on one deployment, several branches per club, strict tenant isolation |
| **Athletes and guardians** | Adult athletes as their own contact, guardians for children, Excel import with preview |
| **Subscriptions** | Calendar month with proration, 30-day, session packs, single visits, free trial |
| **Billing** | Charges, payments, advances, discounts with owner approval, reversals with a reason |
| **Cash desk** | Day close with counted cash, recorded differences, owner sign-off, numbered receipts |
| **Attendance** | Coach marks attendance on a phone (PWA), remaining sessions recalculated in the same transaction |
| **Payroll** | Per-session pay or a share of real cash collected, substitute coaches, per-branch rules |
| **Telegram bot** | One bot for all clubs; parents get absence alerts and payment reminders within quiet hours |
 
## Architecture
 
```
apps/web      Next.js · Tailwind · shadcn/ui · TanStack Query   admin panel + coach PWA
apps/api      NestJS · TypeScript                               REST API + BullMQ worker
packages/
  billing-core   pure TypeScript money engine (no DB, no clock), tests first
  db             Drizzle ORM schema and migrations
  shared         types shared by web and API
infra         PostgreSQL 17 · Redis 7 · S3-compatible storage (Docker Compose)
```
 
### Decisions that are hard to change later
 
- **Tenant isolation twice:** server-side checks *and* PostgreSQL row-level security, so one bug cannot expose another club's data.
- **Money is an integer.** Balance = charges − confirmed payments − adjustments; positive is debt, negative is advance.
- **Nothing is edited in place.** A wrong payment is reversed with a reason; a closed day is corrected only by a new entry dated today.
- **Messaging cannot break finance.** Notifications go through an outbox table and BullMQ, outside the money transaction.
- **Settings vs. rules.** Values a club may change (rounding, freeze limits, quiet hours) are settings; structural rules are code.
 
All decisions with their reasons: [`DECISIONS.md`](DECISIONS.md) (Uzbek).
 
## Delivery plan
 
| Stage | Result |
|---|---|
| **S1 Foundation** | Monorepo, database core with RLS, auth and RBAC, web shell |
| **S2 CRM** | Athletes, guardians, groups, coaches, schedule, import, demo data |
| **S3 Billing** | `billing-core` engine, plans, payments, reversals, cash desk |
| **S4 Operations** | Attendance and coach PWA, expenses, payroll, reports |
| **S5 Launch** | Jobs and notifications, Telegram bot, hardening, staging |
 
Each stage has acceptance cases written before the code, for example the billing engine must return
`200 000` for a 400 000 calendar plan started on the 16th of a 30-day month. See [`docs/stages`](docs/stages).
 
## Run locally
 
Requirements: Node.js 22+, pnpm, Docker.
 
```sh
cp .env.example .env
docker compose up -d postgres postgres-test redis
pnpm install
pnpm dev            # web + API
```
 
Health check: `GET /health` reports the database and Redis status.
 
## Quality gates
 
```sh
pnpm lint
pnpm typecheck
pnpm test
```
 
The same commands run in GitHub Actions on every push.
 
---
 
Built by [Ahror](https://github.com/7zet).
 
