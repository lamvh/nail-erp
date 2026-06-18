# Claude Code Brief — Nail Platform

> Give this file to Claude Code as the starting point. Read alongside `01-PRD.md`, `02-DATABASE.md`, `03-API-SPEC.md`. For UI, reference `04-DESIGN-SYSTEM.md`.

## Goal
Build a multi-tenant SaaS nail-salon management platform for **Vietnamese-owned salons in New Zealand**, on the **DB-per-tenant** model, stack **Next.js (App Router) + Prisma + PostgreSQL + Redis**, TypeScript strict. Phased plan: `07-ROADMAP.md`. Market rationale: `06-RESEARCH-PAINPOINTS.md`.

## Build priority order (Phase 1 — Foundation + Booking MVP)
1. **Project setup**: Next.js + TS strict + Tailwind + shadcn/ui + ESLint/Prettier. Two Prisma schemas (master, tenant) per `02-DATABASE.md`, generating 2 separate clients. **Wire i18n (EN default, VI toggle) from this first step** — it is the core differentiator, not a later add-on.
2. **Tenant infrastructure**:
   - `middleware.ts`: resolve subdomain from Host → look up tenant (Redis cache) → set `x-tenant-id`.
   - `lib/tenant-prisma.ts`: factory that caches PrismaClient by tenantId (LRU, connection cap, close idle). Do NOT create a client per request.
   - `lib/master-prisma.ts`: singleton master client.
   - Handle `SUSPENDED`/`PROVISIONING` states → block access correctly.
3. **Provisioning**: a (BullMQ) job creates a new database → `prisma migrate deploy` with dynamic DATABASE_URL → seed (incl. bilingual message templates) → create Owner → set ACTIVE.
4. **Auth**: JWT access+refresh, RBAC by `UserRole`, `requireRole()` helper. Separate platform admin auth.
5. **Appointments + Customers + Services modules** (API per spec + Scheduler/Customers/Services UI), with server-side double-booking prevention.
6. **Reminders + deposits + POS + commission** (highest ROI):
   - Bilingual SMS + email reminders (BullMQ jobs) + online deposits via Stripe (book → deposit → confirm; credit deposit to invoice).
   - POS checkout with GST 15% + cash/card/EFTPOS/Stripe Terminal + **automatic commission splitting** (resolve rate: `CommissionRule(staff+service)` → `CommissionRule(staff)` → `Staff.commissionRate`).

## Phase 2 (compliance moat — see `07-ROADMAP.md`)
GST module + Xero export; NZ payroll (timesheets, pay runs, KiwiSaver/holiday pay, **min-wage & contractor/employee warnings**, 7-year retention); flat-fee subscriptions + Stripe Billing; loyalty + auto review request.

## Mandatory constraints
- Tenant context ONLY from subdomain/JWT, do NOT accept `tenantId` from the body/query of tenant APIs.
- Validate all input with Zod.
- Use `Decimal` (Prisma) for money — do not use float for money.
- Compute GST 15% (price-exclusive) server-side on invoices: `taxAmount = (subtotal - discount) * gstRate`; tips are GST-free. Never trust client-sent totals.
- Store time in UTC, display in `Tenant.timezone` (`Pacific/Auckland` by default).
- Check for scheduling overlap server-side when creating/editing an appointment.
- Store the tenant connection string encrypted, never log it externally.
- i18n EN/VI from the start (next-intl or equivalent), English as the default locale.
- Deposits: charge via Stripe at booking; credit the paid deposit to the final invoice (`depositApplied`, `amountDue = total - depositApplied`).
- **Compliance-first, never evasion:** payroll/records features exist to help owners COMPLY. Surface min-wage (23.95) and contractor/employee-classification warnings; retain wage/hours/contract records 7 years. Never build flows that record under-minimum-wage cash pay or skip mandatory written agreements.

## Suggested directory structure
```
app/
  (tenant)/...           # tenant app UI
  (public)/booking/...   # public booking
  admin/...              # control console UI
  api/
    auth/...
    customers/... services/... staff/... appointments/...
    invoices/... inventory/... reports/... promotions/... settings/...
    message-templates/... review-requests/...        # engagement
    gst/... payruns/... timesheets/...                # compliance & payroll (Phase 2)
    admin/...            # control plane
    public/...           # signup, booking, deposit, check-subdomain
    webhooks/stripe/route.ts
lib/
  master-prisma.ts  tenant-prisma.ts  auth.ts  rbac.ts  redis.ts  i18n.ts
  commission.ts  gst.ts  payroll.ts                   # business logic helpers
prisma/
  master/schema.prisma  tenant/schema.prisma
jobs/
  provision-tenant.ts  run-tenant-migrations.ts
  send-reminders.ts  send-review-requests.ts
```

## Definition of "done" for Phase 1
- Registering a new salon via `/api/public/signup` → automatically gets its own DB, can log in at `{subdomain}.localhost:3000`.
- Create/edit/view customers, services, appointments works, with scheduling-overlap checks.
- Scheduler UI shows appointments by technician column with status colors.
- UI switches EN↔VI; reminders send in the customer's locale; a deposit can be taken and is credited to the invoice.
- POS checkout computes GST 15% + amount due and records automatic commission per the resolution order.
- Tests: unit for overlap check + provisioning + GST math + commission split; e2e for signup → login → book → deposit → checkout.

## Dev experience notes
- Local: use 1 Postgres instance, one database per tenant within the same instance (enough for dev). Local subdomains via `*.localhost`.
- Provide a `pnpm migrate:tenants` script that runs migrations across all active tenants.
- Pre-seed 1 demo tenant for fast dev.
