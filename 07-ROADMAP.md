# Production Roadmap — Nail Platform (Vietnamese-owned salons in New Zealand)

> The build/production plan. Derived from `06-RESEARCH-PAINPOINTS.md`, reconciled with the architecture in `01-PRD.md` and the build constraints in `05-CLAUDE-CODE-BRIEF.md`. Phases merge the platform's technical foundation with the highest-ROI salon features from the research.

---

## 0. Strategy & positioning

**Wedge:** the only SaaS that is **bilingual Vietnamese–English + automates NZ compliance + does Vietnamese-style commission splitting + flat-fee pricing**. No competitor (Fresha, Timely, Kitomba, Square) does all four.

**Guiding principles**
1. **Compliance-first, never evasion.** The product helps owners *comply* (accurate wage/hours/contract records, GST-ready figures) to avoid six-figure ERA penalties. It must never facilitate under-minimum-wage cash pay, missing contracts, or misclassification. This protects both the salon and the platform.
2. **Bilingual from day one.** i18n EN/VI is not a Phase-4 nicety — it is the core moat. English default (NZ customers), Vietnamese toggle (owners/staff).
3. **Flat-fee pricing.** Per-salon flat monthly fee with feature gating — never per-technician seats, never marketplace commission on clients. This is the strongest deal-closer for small salons.
4. **Low cost-to-serve.** Small market (~10k Vietnamese in NZ) → automated onboarding/provisioning, self-service, expandable to AU later.

---

## 1. Phase 1 — Foundation + Booking MVP (0–6 months)

**Goal:** a salon can sign up, get its own DB, and run daily operations bilingually — booking, deposits, checkout with GST and automatic commission.

**Technical foundation**
- Multi-tenant infra: DB-per-tenant, automated provisioning (create DB → migrate → seed → Owner → ACTIVE), subdomain resolver, cached tenant Prisma clients.
- Auth + RBAC (Owner/Manager/Receptionist/Technician/Customer), platform-admin auth.
- **i18n EN/VI wired through every surface from the first commit** (English default).

**Salon features (highest ROI from research §4)**
1. **Booking + multi-technician/multi-chair calendar** — drag-drop reschedule, walk-in queue, server-side double-booking prevention.
2. **Bilingual reminders + online deposits** — SMS + email reminders (EN/VI); deposit at booking time (online & public booking). *Research: deposits cut no-shows up to 65%, reminders ~29–35%.*
3. **POS checkout** — cash / card / EFTPOS / Stripe Terminal / tip; **GST 15% (price-exclusive)** computed server-side; **automatic commission splitting** with flexible rules (% per technician and/or per service).
4. **Customers** (basic CRM, service history) + **Services** (catalog, price NZD ex-GST, duration).

**New data models:** `Deposit` (or deposit fields on `Appointment`), `CommissionRule`, `ReminderLog`/`MessageTemplate`.
**New APIs:** deposits on booking/appointments, reminder dispatch, commission-rule CRUD, availability.
**Definition of done:** signup → own DB → login at `{subdomain}.localhost:3000`; create/reschedule appointments with overlap checks; take a deposit; check out an invoice with GST + auto commission; switch UI EN↔VI. Tests: overlap, provisioning, GST math, commission split; e2e signup→book→deposit→checkout.

**Why now:** these are the urgent, clear-ROI pain points (no-show, manual commission, English barrier) and unlock revenue immediately.

---

## 2. Phase 2 — Compliance Moat + Monetization (6–12 months)

**Goal:** turn NZ compliance into the defensible moat, and turn the platform on commercially.

**Compliance (the moat)**
5. **IRD-ready GST module** — aggregate 15% revenue by GST period (2- or 6-monthly, payments basis), export period reports, **Xero integration**.
6. **NZ-law-compliant payroll & staff management:**
   - Timesheets + pay runs: **minimum wage NZD 23.95/hr (from 1 Apr 2026)**, **KiwiSaver default 3.5% (from 1 Apr 2026)**, Holidays Act (holiday pay, public holidays, sick leave).
   - **Minimum-wage alert:** warn when commission/hours would push effective pay below the minimum.
   - **Contractor vs employee classification warning** (control/economic test prompts).
   - Store employment agreements (bilingual templates) + **wage/hours record retention for 7 years**.

**Monetization**
- **Flat-fee subscription plans** (Free/Pro/Enterprise — per salon, not per seat) + Stripe Billing + dunning.
- Plan gating (feature flags), super-admin console (tenant list, MRR, health, impersonate w/ audit).

**Retention**
7. **Loyalty/membership** + **automatic Google review request** after completed appointments.

**New data models:** `EmploymentContract`, `Timesheet`, `PayRun`, `Payslip` (gross, PAYE, KiwiSaver, holiday pay, net, min-wage flag), `GstPeriod`/report snapshot, `LoyaltyAccount`/`LoyaltyTransaction`, `ReviewRequest`.
**New APIs:** GST reports + Xero export, timesheets, pay runs/payslips, contracts, loyalty, review requests; Stripe billing webhooks (already specced).
**Definition of done:** generate a GST period report and push to Xero; run a compliant pay run that flags any sub-minimum pay and computes KiwiSaver/holiday pay; store a signed bilingual contract; subscription gating live; review request auto-sent.

**Why now:** compliance is the heaviest pain point (research §2.1–2.3) and the hardest for competitors to copy — it is the retention and pricing-power lever.

---

## 3. Phase 3 — Scale & Expansion (12+ months)

**Goal:** depth, growth channels, and geographic expansion readiness.

8. **Inventory** (gel/acrylic/tools), low-stock alerts; note HEMA-free / Cosmetic Group Standards.
9. **Growth surfaces:** Google Business Profile integration + embeddable online-booking widget for website/Facebook/Instagram.
10. **Financial intelligence:** dashboard + cash-flow forecast + profit reporting by technician/service.
11. **Platform scale:** mobile app (React Native/Expo), per-tenant observability, **Australia-market readiness** (currency/tax/locale abstraction).

**Definition of done:** inventory with reorder alerts; bookable widget embedded externally; profit-by-technician report; mobile app for staff schedule + checkout.

---

## 4. Pricing model (flat-fee)

- **Per-salon flat monthly fee**, tiered by features/limits — never per-technician billing, never commission on clients.
- `Plan.maxStaff` etc. are *plan limits*, not per-seat charges.
- Position against Fresha's marketplace commission and Timely's per-staff scaling as the explicit cost-savings pitch.

---

## 5. Priority-shift triggers (from research §4)
- Owners worry about compliance more than booking → pull Phase 2 GST/payroll forward.
- In-store surcharge ban takes effect (2026) → prioritise POS surcharge logic.
- Strong demand signal from AU → bring Phase 3 multi-market abstraction forward.

---

## 6. Open items to verify before building compliance (research §6 Caveats)
- Re-verify 2026 figures at build time: **minimum wage 23.95**, **KiwiSaver 3.5%**, family-sponsorship threshold 52.50/hr, surcharge-ban status.
- Confirm GST filing basis/frequency defaults (payments basis, 2- or 6-monthly).
- Confirm Xero API scope for GST + payroll export.
- Deferred to a later phase (per prior decision): NZ phone-format validation; whether commissions are computed on GST-exclusive vs GST-inclusive amounts.
