# PRD — Nail Salon ERP/CRM Platform (Multi-Tenant SaaS)

> **Document purpose:** This is the source spec for Claude Code (backend/logic) and Claude Design (UI). All architectural decisions are locked — do not change them on your own. If an assumption is needed, state it explicitly in the PR/output.

---

## 1. Product overview

A SaaS platform for managing nail salons, targeted at **Vietnamese-owned nail salons operating in New Zealand**, sold on a subscription model to many salon owners (tenants). Each salon operates independently: appointments, customers, staff, services, payments, inventory, reports. The provider (you) manages all tenants through a separate control plane.

> **Market context:** Owners and staff are predominantly Vietnamese; customers are predominantly English-speaking New Zealanders. The platform defaults to English with a Vietnamese toggle, prices in NZD, operates on NZ time, and accounts for 15% GST.
>
> **Positioning — compliance-first, never evasion:** The product is positioned as a tool that helps owners *comply* with NZ law (accurate wage/hours/contract records, GST-ready figures) to avoid six-figure ERA penalties seen in the industry. It MUST NOT facilitate evasion (under-minimum-wage cash pay, missing contracts, contractor misclassification). This protects both the salon and the platform. See `06-RESEARCH-PAINPOINTS.md` §2.3.

### Two planes
- **Control Plane:** the provider's system — manages tenants, subscriptions, billing, super-admin. Data lives in **one central DB (master DB)**.
- **Tenant Plane:** each salon's business data — **one separate database per tenant (DB-per-tenant)**.

---

## 2. Locked-in architecture decisions

| Item | Choice |
|---|---|
| Stack | Next.js 14+ (App Router, full-stack, Route Handlers) + Prisma ORM |
| Language | TypeScript (strict) |
| Multi-tenancy | **DB-per-tenant** — one PostgreSQL database per salon |
| Master DB | 1 central database holding control-plane data |
| Tenant routing | Subdomain: `{tenant}.app.com` + custom domain mapping |
| Auth | JWT (access + refresh), tenant context embedded in session |
| Cache/Queue | Redis + BullMQ |
| SaaS payments | Stripe Billing (subscription plans) |
| Pricing model | **Flat-fee per salon** (feature-tiered) — not per-technician, not marketplace commission |
| In-salon payments (POS) | Cash, Card, EFTPOS, Stripe Terminal |
| Tax | GST 15% (price-exclusive), computed server-side on invoices |
| UI | Next.js + Tailwind + shadcn/ui |

### Why DB-per-tenant
Strongest data isolation, easy per-salon backup/restore/migrate, suitable when selling to security-conscious customers. Trade-off: requires **smart connection pooling** and **migrations that run repeatedly across N databases**. This spec handles both (see section 6).

---

## 3. Personas & roles

| Role | Plane | Description |
|---|---|---|
| Platform Admin | Control | You — manage all tenants, billing, support |
| Salon Owner (Admin) | Tenant | Salon owner — full control within their own salon |
| Manager | Tenant | Operations management, views reports |
| Receptionist | Tenant | Front desk — appointments, payments |
| Technician (Staff) | Tenant | Technician — views personal schedule, commissions |
| Customer | Tenant | Customer — books online, views history |

---

## 4. Feature scope (by phase)

> Prioritized by ROI from `06-RESEARCH-PAINPOINTS.md`; full production plan in `07-ROADMAP.md`. The biggest pain points are the English-language barrier, no-shows, manual commission splitting, and NZ legal compliance (GST/IRD, labour law) — so bilingual UI and compliance are core, not afterthoughts.

### Phase 1 — Foundation + Booking MVP (0–6 months)
- Tenant provisioning (create tenant → create DB → migrate → seed) + subdomain resolver.
- Multi-tenant auth (login, refresh, RBAC).
- **Bilingual EN/VI UI wired from the first commit** (English default, Vietnamese toggle) — core differentiator.
- **Appointments** module (CRUD, schedule by technician/chair, status, server-side double-booking prevention, walk-in queue).
- **Reminders + online deposits** — bilingual SMS + email reminders; deposit at booking (cuts no-shows up to 65%).
- **Customers** module (basic CRM, service history).
- **Services** module (catalog, price NZD ex-GST, duration).
- **POS** module (invoices, GST 15%, tips, cash/card/EFTPOS/Stripe Terminal) + **automatic technician commission splitting** (flexible % rules per technician/service).

### Phase 2 — Compliance Moat + Monetization (6–12 months)
- **Compliance / GST** module (NEW) — aggregate 15% revenue by GST period, IRD-ready reports, **Xero export**.
- **NZ-compliant payroll & staff management** (NEW) — timesheets, pay runs (minimum wage, KiwiSaver, holiday pay), **min-wage alerts**, **contractor/employee classification warnings**, bilingual employment-contract storage with **7-year record retention**.
- Subscription & plan (Free/Pro/Enterprise, **flat-fee per salon — not per seat**) + plan gating + Stripe Billing + dunning.
- Super-admin console (tenant list, MRR, health, impersonate with audit).
- Self-service onboarding + white-label config (logo, color, domain) + public booking page.
- **Loyalty/membership** + automatic Google review request after appointments.

### Phase 3 — Scale & Expansion (12+ months)
- **Inventory** module (supplies stock, low-stock alerts; HEMA-free / Cosmetic Group Standards).
- **Reports** module (revenue, performance, profit by technician/service, cash-flow forecast).
- **Growth surfaces** — Google Business Profile integration + embeddable booking widget (website/Facebook/Instagram).
- Mobile app (React Native/Expo), per-tenant observability, Australia-market readiness.

---

## 5. Key user flows

### 5.1 Onboarding a new tenant (self-service)
1. Customer signs up at `app.com/signup` (salon name, email, password, desired subdomain).
2. System checks that the subdomain is available.
3. Create a `Tenant` record in the master DB (status = `provisioning`).
4. Background job: create a new database `tenant_{id}` → run migrations → seed sample data (common nail services).
5. Create the Owner user in the tenant DB.
6. Update status = `active`, send activation email.
7. Redirect to `{subdomain}.app.com/dashboard`.

### 5.2 Booking an appointment (receptionist)
1. Select a customer (or create new) → select service → select technician → select an open time slot.
2. System checks for technician/chair scheduling conflicts.
3. Create appointment (status = `booked`) → send SMS appointment reminder.

### 5.3 Online booking (customer)
1. Customer visits the salon's public booking page.
2. Select service → view open time slots → select → enter phone/email.
3. If the salon requires a deposit: pay the deposit (Stripe) to confirm — the deposit applies to the final invoice (cuts no-shows up to 65%).
4. Create appointment + customer account if none exists → send bilingual confirmation + reminder.

### 5.4 Check-out (POS)
1. Open an appointment that is `in_progress`/`completed`.
2. Add any extra services → compute subtotal (GST-exclusive) → apply discount → add 15% GST → add tip.
3. Choose payment method (cash / card / EFTPOS / Stripe Terminal) → create invoice + payment.
4. Automatically record commission for the technician.

### 5.5 Post-appointment retention (automatic)
1. After an appointment is `completed`, accrue loyalty points / membership credit.
2. Send a bilingual review request prompting a Google review (skip if recently asked).

### 5.6 Compliant pay run (owner/manager, Phase 2)
1. Select a pay period → system aggregates timesheets + commissions per staff member.
2. Compute gross, PAYE, KiwiSaver (3.5%), holiday pay; **flag any staff whose effective pay falls below the minimum wage (23.95)**.
3. Owner reviews/approves → generate payslips → records retained 7 years.

---

## 6. Key technical requirements

### Connection management (DB-per-tenant)
- Use **one PrismaClient for the master DB** (singleton).
- For tenant DBs: **cache PrismaClient by tenantId** (LRU, cap the number of concurrently open connections, close idle clients). Do NOT create a new client per request.
- Each request resolves `tenantId` → gets the connection string from the master DB → returns the corresponding PrismaClient.

### Migration
- A single migrate command must be able to run across **all tenant DBs** (script loops over the list of active tenants).
- The master DB migrates separately.
- Migrations must be idempotent and have a rollback plan.

### Security
- Tenant context MUST be resolved from subdomain/JWT, never from the request body.
- Never let tenant A access tenant B's connection string.
- Rate limit per tenant (prevent noisy neighbors).

### Performance
- Cap the number of concurrently open PrismaClients (e.g. 50), evict LRU.
- Cache subdomain → tenantId in Redis (short TTL).

---

## 7. Non-functional
- Availability: 99.9%.
- Backup: daily snapshot of each tenant DB.
- Multilingual: EN + VI (i18n from the start), English by default with a Vietnamese toggle.
- Timezone: store in UTC, display in the tenant's timezone (`Pacific/Auckland` by default).
- Currency: configurable per tenant (NZD by default).
- Tax: GST 15% (price-exclusive) computed on invoices; show the GST component on receipts.

---

## 8. Related documents
- `02-DATABASE.md` — master DB + tenant DB schema (Prisma).
- `03-API-SPEC.md` — all endpoints.
- `04-DESIGN-SYSTEM.md` — design tokens, components, screens (for Claude Design).
- `05-CLAUDE-CODE-BRIEF.md` — build guide for Claude Code.
- `06-RESEARCH-PAINPOINTS.md` — market research, pain points, feature recommendations.
- `07-ROADMAP.md` — phased production plan derived from the research.
