# Design System — Nail Platform (for Claude Design)

> This document guides the UI so Claude Design builds a consistent interface. There are **3 interface products**: (A) Tenant App — used daily by owner/receptionist/technician; (B) Control Console — where you manage all tenants; (C) Public Booking — the booking page for customers. Each has its own tone but shares the same token foundation.
>
> **Market:** Vietnamese-owned, **walk-in-heavy** nail salons in New Zealand. NZD pricing, `Pacific/Auckland` time, GST 15%.
>
> **MVP scope note (see `docs/superpowers/specs/2026-06-17-nail-erp-mvp-feature-design.md`):** the Tenant App MVP centers on three screens — the **Live Operations Board** (§4.2, primary), **POS** (§4.6), and the **Earnings & Settlement Ledger** (§4.3b). The time-grid Scheduler (§4.2b), tips, deposits, and Compliance/Payroll (§4.14–4.17) are Phase 2.
>
> **Language:** build **English-first** with all strings externalized for i18n; the Vietnamese toggle ships shortly after the core works (VI is the wedge — "weeks, not someday"). VI rollout priority: Live Ops Board → POS → Ledger → rest. Design must tolerate longer Vietnamese strings (flexible chips/labels/headers, no fixed-width buttons on those screens).

---

## 1. Aesthetic direction

The brief is **professional, timeless, clean — restrained, never flashy — yet with a distinct identity**. This is not a candy-pink salon theme, and not a generic gray-blue SaaS dashboard either. It is **quiet, editorial elegance**: a warm neutral canvas, generous whitespace, calm typography, and a *single* refined accent that signals the beauty craft without shouting.

Principles:
- **Neutral-forward.** The interface is mostly warm off-white, ink text, and soft borders. Color is the exception, not the rule.
- **One signature color.** A muted **rosewood** (deep, sophisticated rose — not hot fuchsia) carries the brand identity. Use it sparingly for primary actions and the live/active state.
- **Restraint reads as premium.** Soft rounded geometry, light shadows, precise spacing. Nothing competes for attention.
- **Timeless over trendy.** An editorial serif for headings gives character that ages well; everything else is a clean, neutral sans.

Signature motif: the **"polish dot"** — a small, low-saturation rounded swatch used for statuses and plan tiers. It quietly evokes a nail-polish color chart and is the one recurring identity marker. Keep it small and tasteful; the brand is carried by restraint, not by filling the screen with color.

---

## 2. Design tokens

### Colors
```
--color-bg            #FAF8F6   /* warm off-white canvas */
--color-surface       #FFFFFF   /* card */
--color-surface-alt   #F4F0EC   /* warm greige — secondary background, hover row */
--color-border        #E6DFD8   /* soft hairline border */

/* Identity accent — rosewood, used sparingly */
--color-primary       #9C4763   /* muted rosewood — primary action & active state */
--color-primary-hover #823A52
--color-primary-soft  #F3E8EC   /* light rose tint for subtle badge/highlight */

/* Premium tier accent — soft brass, only for tier/loyalty */
--color-tier          #A98A5E   /* muted brass/taupe — Enterprise/loyalty, never decorative */
--color-tier-soft     #F0E9DD

/* Text */
--color-text          #20191D   /* warm near-black ink */
--color-text-muted    #786E73
--color-text-subtle   #A89FA3
--color-text-invert   #FFFFFF

/* Functional status (muted, calm) */
--color-success       #3F7D58
--color-warning       #B07314
--color-danger        #BB433A
--color-info          #3E6CA8
```

### Appointment status colors (polish dot — muted, distinguishable)
```
BOOKED       #9FB1C4  (soft slate)
CONFIRMED    #6F7AA0  (muted indigo)
IN_PROGRESS  #9C4763  (rosewood — identity)
COMPLETED    #3F7D58  (muted green)
CANCELLED    #B3AAA4  (warm gray)
NO_SHOW      #BB433A  (muted brick)
```
Used as small dots/swatches with a label — never as large saturated blocks.

### Typography
```
Display/Heading : "Fraunces" (editorial serif, optical size) — identity. Reserve for salon name, booking hero, and large page titles. Use sparingly.
Body/UI         : "Inter" — all interface text, tables, forms, buttons.
Numeric/Data    : "Inter" tabular-nums — money (NZD), reports, dashboard.

Scale:
  display  : 40/48  weight 500   (Fraunces, refined — not heavy)
  h1       : 30/38  weight 600
  h2       : 22/30  weight 600
  h3       : 18/26  weight 600
  body     : 15/24  weight 400
  small    : 13/20  weight 400
  caption  : 12/16  weight 500 uppercase tracking-wide (eyebrow/label)
```

### Spacing & shape
```
radius-sm 6px · radius-md 8px · radius-lg 14px · radius-full 9999px
spacing scale: 4 / 8 / 12 / 16 / 24 / 32 / 48 / 64
shadow-sm : 0 1px 2px rgba(32,25,29,.05)
shadow-md : 0 4px 14px rgba(32,25,29,.07)
shadow-lg : 0 14px 34px rgba(32,25,29,.10)
```
Composed, slightly tighter radii and softer shadows than a playful theme — calm and premium.

---

## 3. Component library (built on shadcn/ui)

Use shadcn/ui + Tailwind, overriding tokens per the above. Color stays scarce — most surfaces are neutral; rosewood appears only on the primary action and active state. Core components:
- **Button** — primary (rosewood, one per view ideally) / secondary (neutral outline) / ghost / danger. Rounded `radius-md`.
- **PolishBadge** — small status badge: a low-saturation polish dot + label, for appointment status & plan tier. The single identity motif; keep it subtle.
- **Card** — white surface, `radius-lg`, `shadow-sm`, hairline `border`, padding 24.
- **DataTable** — sortable, paginated, hover `surface-alt`, used for customers/invoices/tenants. Quiet rows, clear hierarchy.
- **Calendar/Scheduler** — time grid by technician column (see 4.2).
- **Sheet/Drawer** — right panel for creating/editing an appointment, customer detail.
- **Stat tile** — dashboard metrics, tabular-nums, optional sparkline. Numbers lead; minimal chrome.
- **Empty state** — a light, restrained illustration + 1 clear CTA (e.g. "No appointments today — Create appointment").
- **Toast** — action feedback with precise verbs ("Saved", "Paid"). Neutral surface, status color only on the icon.

---

## 4. Key screens to build

### A. TENANT APP

**4.1 Dashboard (Owner/Manager)**
- Top bar: salon logo (white-label), salon name (Fraunces), user menu.
- Row of stat tiles: Today's revenue (NZD) · Today's appointments · New customers this week · Top services.
- Upcoming appointments (timeline) + low-stock alerts.

**4.2 Live Operations Board (the most important screen — MVP)**

> The front-desk home screen for a **walk-in-heavy** salon. Replaces the calendar grid as the primary surface. The time-grid Scheduler (§4.2b) is demoted to Phase 2.

Layout — **walk-in queue left, technician columns right**:
```
┌──────────────┬──────────────────────────────────────────────┐
│  WALK-IN     │  Linh        Mai         Tom        Ha         │
│  QUEUE       │  ● with cust ○ free      ● with    ○ break    │
│              │  Gel set     —           Polish    —          │
│ ① An  Polish │  started     [Assign ▸]  started   [back]     │
│ ② Bo  Gel    │  10:42                   10:55                │
│ ③ Cy  SNS    │                                               │
│ [+ Walk-in]  │                                               │
├──────────────┴──────────────────────────────────────────────┤
│  Upcoming appointments ▸ (collapsible — light list)          │
└──────────────────────────────────────────────────────────────┘
```
- **Walk-in queue (left rail, ~280px, `surface-alt`):** ordered by arrival. Each row: position (polish-dot), customer name, requested service(s), optional requested-tech chip. **No wait-time estimate** — order conveys priority. Bottom CTA **`+ Walk-in`** (the one rosewood primary action) opens a right Drawer: name + phone (auto-creates customer), service(s), optional tech. Empty state: "No one waiting. Add a walk-in when they arrive." + CTA.
- **Technician columns (main area):** one Card per working tech. Header = name + a polish-dot status — `Free` (muted green), `With customer` (rosewood IN_PROGRESS dot + service + start time, `tabular-nums`), `On break` (warm gray). Free column shows **`Assign ▸`** (neutral outline); "with customer" column shows **`Check out`** (rosewood) → routes to POS (§4.6). Only the **start time** is shown — no countdown timers.
- **Upcoming appointments (bottom, collapsible):** the light calendar — a plain DataTable list (date, time, tech, customer, service) for phone-ahead bookings. **No week grid, no drag-drop.** "Add appointment" opens the same Drawer with a date/time field.
- **Rules surfaced in UI:** server-enforced one-tech-one-service (Assign disabled on a busy column); assigning a walk-in over an imminent booking shows a calm confirm dialog (warning color on icon only) — "Mai has a 2:00pm booking in 20 min. Assign anyway?" → **Assign anyway** / **Cancel**.
- **Responsive:** desktop = queue rail + columns side by side; phone/small tablet = stacked tabs (`Queue` | `Technicians` | `Upcoming`), primary action stays `+ Walk-in`.

**4.2b Scheduler — time-grid calendar (PHASE 2, deferred)**
- Day grid: columns = technicians, rows = time slots (every 15/30 minutes).
- Each appointment is a calm block tinted by status (polish dot in the corner + soft tint), showing customer name + service. Avoid fully saturated fills.
- Drag to reschedule; click an empty cell to create quickly.
- Filters: date (date picker), technician.
- "Create appointment" button opens a right Drawer: select customer → service → technician → open slot (suggested from the availability API).
- *Deferred:* for a walk-in-heavy salon the §4.2 board covers daily needs; the full drag-drop grid lands in Phase 2 for booking-heavier salons.

**4.3 Customers**
- DataTable: name, phone, most recent visit, loyalty points.
- Click → detail page: info, notes (allergies), nail photo gallery, service + invoice history.

**4.3b Earnings & Settlement Ledger (MVP — the commission spine)**

> Owner/manager screen. Tone: calm, factual — the MVP version is *informal* (no legal computation), so it must feel like a tidy notebook, not a payroll system. This is the screen the §4.6 checkout feeds.

```
┌────────────────────────────────────────────────────────────┐
│  Earnings           Today ▾ | This week | This period       │
├────────────────────────────────────────────────────────────┤
│  Tech      Earned     Paid out    Balance     Action         │
│  Linh      $180.00    $0.00       $180.00     [Record payout]│
│  Mai       $95.00     $95.00      $0.00       Settled ●      │
│  Tom       $240.00    $100.00     $140.00     [Record payout]│
├────────────────────────────────────────────────────────────┤
│  Salon totals: Earned $515  ·  Paid $195  ·  Owing $320      │
└────────────────────────────────────────────────────────────┘
```
- **DataTable:** Tech · Earned · Paid out · Balance · Action. Money in `Inter tabular-nums`, NZD.
- **Period switcher:** segmented control / select — `Today` (default) · `This week` · `This period`.
- **Balance** is the visual anchor: bold ink when > 0, muted + green polish-dot "Settled" when 0.
- **`Record payout`** (rosewood, row primary) → small Sheet: amount (defaults to balance), method = Cash, optional note, date (defaults today) → confirm → Toast "Paid", balance recalculates.
- **Salon totals footer:** Earned / Paid / Owing — stat-tile style, numbers lead.
- **Drill-down:** tap a tech → ledger of commission records (date, invoice ref, service, amount) interleaved with payout events (date, amount, note), running balance — the auditable trail that becomes the Phase-2 payroll input.
- **MVP restraint (must NOT appear):** no PAYE/KiwiSaver/holiday-pay/min-wage figures or flags, no hours/clock-in-out UI — that is the Phase-2 Payroll screen (§4.15). Keep this visibly simpler so the upgrade story is clear.

**4.4 Services**
- Grouped by category (tabs or accordion). Each service: name, duration, price (NZD, GST-exclusive). Inline/drawer CRUD.

**4.5 Staff**
- Technician list (avatar + name + status). Detail: weekly work schedule, commissions, performance.

**4.6 POS / Check-out (MVP — single-tech)**
- Opened from the Live Ops Board "Check out" (or a quick blank sale). Left column: service line item(s), **all by one technician**. Right column: subtotal (GST-exclusive) → optional discount → **GST 15%** → total → choose method (**Cash / EFTPOS-Card**) → "Pay" (rosewood).
- **Cash** selected → change-due calculator appears.
- After payment: confirmation + print/send **GST receipt (English)**. The **commission amount** auto-records for the tech and feeds the Earnings Ledger (§4.3b). Payment **method is recorded with no surcharge logic** (2026 surcharge rules in flux — see `06-RESEARCH-PAINPOINTS.md` §2.4/§6).
- **Deferred to Phase 2 (not in MVP):** tips, multi-tech split invoices, deposit credit line, Stripe Terminal, tiered commission. Layout leaves room to add them without rework.

**4.7 Reports**
- Date-range filter. Revenue chart (line/bar), table by technician/service. Use recharts with the muted palette (no neon series colors).

**4.8 Settings (white-label)**
- Upload logo, choose primary color (color picker, default rosewood), timezone (default `Pacific/Auckland`), currency (default NZD), language (default English), GST rate.

### B. CONTROL CONSOLE (Platform Admin)
An even more **restrained, businesslike tone** — neutral surfaces, rosewood only on primary actions, brass only on tier badges.

**4.9 Platform Dashboard**
- Stats: Total tenants · Active · MRR · Churn rate · New tenants this month.
- Tenant & MRR growth charts (muted palette).

**4.10 Tenants list**
- DataTable: salon name, subdomain, plan (PolishBadge tier), status, created date, MRR.
- Actions: view, suspend/activate, impersonate (with audit warning).

**4.11 Tenant detail**
- Info, subscription, billing history, DB provisioning status.

**4.12 Plans**
- Manage plans: price, limits, feature flags (toggle list).

### C. PUBLIC BOOKING
The **most refined, inviting surface** — this is the salon's face to NZ customers. Still clean and timeless: let the salon's brand color and one hero image do the work, framed by whitespace.

**4.13 Booking page**
- Hero: salon name (large Fraunces), one tasteful brand image, the salon's brand color used as a single accent.
- Step 1 choose service → Step 2 choose technician (or "any") → Step 3 choose open date/time → Step 4 enter phone/name → **Step 5 pay deposit (if required)** → confirm.
- Deposit step is reassuring and clear (amount, that it credits the final bill). Clear stepper, mobile-first, abundant whitespace.

---

## D. COMPLIANCE & PAYROLL (Tenant App — Phase 2)
The moat. Tone: **calm, trustworthy, reassuring** — this is sensitive money/legal data. Neutral surfaces, clear status, no alarming red unless something is genuinely non-compliant (then a clear, actionable warning, not a scare).

**4.14 GST & Compliance**
- GST period summary: sales, GST collected, net GST due, filing-period dates. "Generate return" + "Export to Xero".
- Compliance checklist tiles (record-keeping, contracts on file, H&S licence reminder).

**4.15 Payroll & Timesheets**
- Timesheet entry per technician (hours, breaks). Pay-run wizard: select period → review per-staff gross/commission/PAYE/KiwiSaver/holiday pay/net.
- **Min-wage flag:** any staff below the minimum wage (23.95) is clearly highlighted with guidance — the system helps fix it, never hides it.
- Approve → generate payslips (records retained 7 years).

**4.16 Employment contracts**
- Per-technician: employment type (employee/contractor) with a **classification-warning prompt**, signed bilingual agreement on file, start/end dates, status.

**4.17 Loyalty & reviews**
- Customer loyalty balance + transactions; auto review-request status after appointments (sent / clicked / reviewed).

---

## 5. Content (copy) principles
- English by default (Vietnamese available via toggle), sentence case, clear verbs. "Save" button → toast "Saved".
- Empty state is an invitation to act, not a sad sentence.
- Errors state clearly what happened + how to fix it, no roundabout apologies.
- Name things by what the user controls ("Work schedule"), not by how the system works ("StaffSchedule config").
- Money shown in NZD with GST treatment clear on receipts.

## 6. Baseline quality (mandatory)
Responsive down to mobile (Live Ops Board & Booking are mobile-first), visible keyboard focus, respect `prefers-reduced-motion`, contrast meets AA. Identity is carried by restraint: the rosewood accent, the editorial serif, and the small polish-dot motif. Everything else stays quiet, neutral, and disciplined — professional and timeless rather than colorful.

## 7. Open questions (MVP)
- **"Working today" source for the board:** the §4.2 tech columns need to know who is on shift. MVP has no scheduling — recommend a lightweight manual "who's in today" toggle rather than showing all active techs.
- **Technician-facing earnings:** does a Technician-role user see their own row in the §4.3b ledger, or is it owner/manager-only in MVP? Affects RBAC and whether a tech-facing earnings view is needed.
