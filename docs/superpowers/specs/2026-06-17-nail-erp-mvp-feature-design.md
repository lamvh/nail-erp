# Nail ERP — MVP Feature Design (fresh feature-first spec)

> **Purpose:** A from-scratch, feature-first design for the nail salon ERP, derived directly from `06-RESEARCH-PAINPOINTS.md` rather than the existing `01-PRD.md`/`07-ROADMAP.md`. Tech/stack is deliberately out of scope here ("feature first, tech later"). Section 12 reconciles this design against the existing locked specs.
>
> **Date:** 2026-06-17. **Scope:** MVP feature set + explicit Phase-2+ deferrals.

---

## 1. Target & positioning

- **Who:** Vietnamese-owned, **walk-in-heavy** nail salons in New Zealand.
- **Win condition (the wedge):** be the tool that runs **daily operations** better than paper/Zalo/Facebook — booking, checkout, automatic commission split. Compliance and growth are earned later by being indispensable every hour first.
- **Positioning — compliance-first, never evasion** (`06-RESEARCH-PAINPOINTS.md` §2.3): the product records accurate money/work data so owners can comply with NZ law. It must never facilitate under-minimum-wage cash pay, missing contracts, or misclassification.

## 2. The spine (load-bearing idea)

> Every service performed is recorded **once** at checkout, and that single record simultaneously (a) splits commission to the technician, (b) tallies their daily earnings, and (c) becomes the raw material for a compliant pay record later.

One entry, three jobs. The owner experiences "ring up the sale." The system experiences "compliance record + commission ledger + revenue line." This is what no competitor (Fresha, Timely, Kitomba, Square) does, and what makes the later informal→formal payroll reconciliation possible without nagging the owner.

## 3. Product shape & account model

- **Shape #1 — shared multi-tenant SaaS.** One deployed app, sold to many independent owners. Each owner is fully isolated — never sees another's data.
- **Account model:** `Owner/Company → Salon(s)`. **MVP provisions exactly one salon per owner**, but the structure already supports adding branches with no migration.
- **Shape #2 — multi-location** (one owner, multiple branches, one login, consolidated/switchable view): **Phase 2 feature**, structurally anticipated, not built day-one.
- **Shape #3 — separate deployed copy per company:** **explicitly out.** Linear ops cost, N-times patching, no shared analytics — fatal at small ARPU in a ~10k-person market (`06-RESEARCH-PAINPOINTS.md` §1). Kept only as a future priced "enterprise / on-prem data-sovereignty" exception; never architected around. Data isolation that would tempt #3 is already delivered by DB-per-tenant (see existing PRD).

## 4. MVP Pillar 1 — Live Operations Board

The front-desk home screen. Because the salon is walk-in-heavy, this **replaces the calendar grid as the primary surface**.

**Shows ("right now"):**
- **A column per working technician**, each in a state: `Free` · `With customer (service, started HH:MM)` · `On break`.
- **A walk-in queue** in **arrival order** with the requested service. **No predicted wait time** in MVP — receptionist eyeballs capacity. (Service durations may be stored for later use but the queue does not compute estimates.)
- **Today's booked appointments** as time-pinned commitments overlaid on techs; the board warns before handing a walk-in to a tech with an imminent booking.

**Daily loop:**
1. Walk-in arrives → **+ Walk-in** → pick service(s), optional requested tech → enters queue.
2. Tech frees up → tap queued customer → **assign to tech** → tech column flips to "with customer," timer starts.
3. Service done → **Check out** → drops into POS (Pillar 2).

**Hard rule (server-enforced):** a technician cannot be in two services at once; a walk-in cannot be assigned over a booked appointment without explicit override. This is "double-booking prevention" reframed for walk-in reality — it is about **tech availability now**, not calendar-slot collisions.

**Light calendar (companion to the board):** a simple **upcoming-appointments list** (date, time, tech, customer) with reminders, for the phone-ahead customer. **No drag-drop week grid** in MVP.

## 5. MVP Pillar 2 — POS Checkout + Auto Commission Split

Where the spine activates.

**Checkout flow (single-tech):**
1. Pre-filled from the board (customer, tech, service) — or a blank quick sale.
2. Line items = service(s) at NZD **GST-exclusive** price.
3. Subtotal → optional discount → **+15% GST (server-side)** → total.
4. Tender: **cash** (with change calc) or **EFTPOS/card**. Payment **method is recorded**; **no surcharge logic is hardcoded** (the 2026 in-store surcharge rules are in flux — `06-RESEARCH-PAINPOINTS.md` §2.4/§6). Method is a recorded attribute that future rules can attach to.
5. Confirm → invoice created → **commission auto-recorded for the tech** → tech's **daily earnings tally** increments → EN receipt available.

**Commission engine (simple but flexible):**
- Each technician has a **default commission rate** (`% of service revenue`).
- **Optional per-service override**; falls back to the tech default.
- At checkout, `commission = rate × service revenue` per line, written as a **commission record** linked to the invoice line + tech + date.
- **Commission base = GST-exclusive** (the service price before tax), **configurable per salon** (resolves the deferred open item in `06-RESEARCH-PAINPOINTS.md` §6).
- **No tiered/sliding rates** in MVP (turnover- or seniority-based) — the model leaves room for them in Phase 2.

**One action → three jobs:** money split (commission record) · daily tally (feeds Pillar 3) · compliance seed (invoice + commission + time become the raw data a Phase-2 pay run consumes).

## 6. MVP Pillar 3 — Earnings & Settlement Ledger

Resolves the core tension: **record everything, settle informally, reconcile to compliant payroll later.** Owner sees their familiar daily-cash world; the system keeps the formal record underneath.

**Per technician (today / week / period):**
- **Earned** — sum of commission records from checkouts.
- **Paid out** — cash actually handed over, recorded as informal **payout events** ("Paid Linh $180 cash, Tue").
- **Balance** — earned minus paid out (what the owner eyeballs at end of day, like the notebook being replaced).

**Owner daily experience:** open tech tally → "earned $180" → hand cash → **Record payout $180** → balance $0. Feels like the notebook, but captured.

**MVP boundary (critical "don't paint into a corner" decision):**
- MVP = **pure ledger only**: earned / paid / balance. **Zero legal computation** — no PAYE, KiwiSaver, holiday pay, or minimum-wage logic. All of that is Phase 2.
- MVP **does not** collect worked hours (no clock-in/out) — known **Phase-2 dependency**: the pay run needs hours added before it can do minimum-wage math. MVP captures earnings + payouts so Phase 2 is a *computation* layer on existing data, not a data-collection retrofit.
- When payroll arrives, informal payouts are treated as **advances/draws** and netted against the formal pay run, so the owner never pays twice and the legal record reconciles to cash reality.

## 7. Supporting — Customers (light now, ERP-ready)

- Capture **name + phone**, auto-created at checkout if new.
- **Notes / preferences** field (preferred tech, allergies, nail style).
- **Service history** accrues automatically from invoices — no manual entry.
- Modeled so loyalty, marketing consent, segments, birthday, etc. attach **later without reshaping** the core record. Minimal entry surface (fits walk-in pace), extensible spine (scales to full ERP).

## 8. Supporting — Bilingual (EN-first, i18n structurally wired)

- All UI strings externalized from commit one; **English shipped**.
- **Vietnamese deferred — but weeks, not "someday."** The VI UI is the wedge (`06-RESEARCH-PAINPOINTS.md` §2.5, §3); recorded as a decision with this explicit caveat and wedge-risk flag.
- **VI translation priority order when it lands:** (1) Live Ops Board → (2) POS → (3) Earnings ledger → (4) rest. Order of how often staff touch each surface.
- Customer-facing touchpoints (receipts, appointment reminders) default **English** — NZ customers read English.

## 9. Explicitly out of MVP (Phase 2+)

| Area | Deferred |
|---|---|
| Booking | Drag-drop week grid; wait-time estimates; deposits / no-show machinery |
| POS | Tips; multi-tech split invoices; tiered/sliding commission; surcharge rules |
| Payroll | Pay runs; PAYE/KiwiSaver/holiday pay; min-wage alerts; hours clock-in/out; advance-netting |
| Compliance | GST period reports; Xero export; employment contracts; 7-year retention (the **moat** — Phase 2) |
| CRM | Loyalty/membership; marketing; segments; Google review requests |
| Multi-owner | Multi-location (#2); enterprise/on-prem (#3) |

## 10. MVP definition of done

- An owner signs up → gets exactly one salon (account model is Owner→Salon).
- Receptionist runs a full day on the **Live Ops Board**: add walk-in → queue → assign to free tech → server blocks double-assignment.
- Phone-ahead customer captured in the **light appointment list** with a reminder.
- **Checkout**: single-tech invoice, cash or EFTPOS, GST 15% (price-exclusive) computed server-side, method recorded, **commission auto-split** (flat % + optional per-service override, GST-exclusive base).
- **Ledger**: tech's earned tally increments; owner records an informal cash payout; balance updates.
- **Customer**: auto-created at checkout, service history accrues.
- **UI** ships in English with all strings externalized for VI.

## 11. Decisions log (this session)

| # | Decision | Note |
|---|---|---|
| D1 | Core wedge = **daily operations** | Entry hook; compliance earned later |
| D2 | Pay model coexists: % per service + daily/weekly cash + base/commission/tips | Resolved via the spine + ledger |
| D3 | Cash vs compliance = **record everything, settle informally, reconcile later** | Pillar 3 |
| D4 | Salon profile = **walk-in heavy** | Board-first, calendar secondary |
| D5 | POS tenders = **cash + EFTPOS only** | Tips & splits deferred |
| D6 | Tips + multi-tech splits = **deliberately out of MVP** | Model leaves room |
| D7 | Customer data = **light now, ERP-extensible** | Name+phone+notes+auto-history |
| D8 | Bilingual = **EN-first, VI deferred (weeks)** | Diverges from PRD "day one"; wedge risk flagged |
| D9 | Product shape = **#1 + #2-later**, #3 out (priced exception only) | DB-per-tenant covers isolation |
| D10 | Account model = **Owner/Company → Salon(s)**, MVP one salon | Cheap insurance for multi-location |
| D11 | Queue = **order only, no wait estimates** | MVP simplicity |
| D12 | Calendar = **light upcoming list + reminders**, no week grid | Walk-in reality |
| D13 | Commission = **flat % per tech + optional per-service override** | Tiers Phase 2 |
| D14 | Commission base = **GST-exclusive**, configurable | Resolves §6 open item |
| D15 | MVP ledger = **pure earned/paid/balance**, no legal computation | Hours = Phase-2 dependency |

## 12. Reconciliation with existing locked specs

This fresh design **diverges** from `01-PRD.md` / `07-ROADMAP.md` in deliberate ways. Each row is the user's to keep or override:

| Topic | Existing PRD/Roadmap | This design | Divergence |
|---|---|---|---|
| Booking primary surface | Multi-tech **calendar** grid, drag-drop | Walk-in **live board**; calendar = light list | **Yes** — driven by D4 walk-in-heavy |
| Bilingual VI | "Day one, not a Phase-4 nicety" (core moat) | **EN-first, VI deferred (weeks)**, i18n wired | **Yes** — D8; wedge risk acknowledged |
| Deposits / no-show | MVP feature ("cuts no-shows 65%") | **De-prioritized** for walk-in profile | **Yes** — D4 |
| Tips | In POS user flow (§5.4) | **Deferred** | **Yes** — D6 |
| Commission split | Flexible % per tech/service | Same, **flat + per-service override**, no tiers MVP | Aligned (narrower) |
| Account model | Tenant = salon (flat) | **Owner/Company → Salon(s)** | **Yes** — D10, enables #2 |
| Payroll/GST/compliance | Phase 2 | Phase 2 | Aligned |
| Multi-tenancy / DB-per-tenant | Locked | Unchanged (tech deferred here) | Aligned |
| Pricing flat-fee | Locked | Unchanged | Aligned |

**Architecture note:** all *technical* decisions in the existing PRD (Next.js + Prisma, DB-per-tenant, subdomain routing, Stripe, Redis/BullMQ) are untouched — this is a feature spec only, per "tech later."

## 13. Open questions

- **VI timeline:** "weeks, not someday" — what is the actual committed date for VI rollout? (Wedge depends on it.)
- **Phase-2 hours capture:** clock-in/out is a prerequisite for min-wage compliance; confirm it lands at the start of Phase 2 before the pay-run feature.
- **Booking divergence:** confirm the walk-in-board-first decision (D4) supersedes the PRD's calendar-first framing for *all* target salons, or whether some are booking-heavy (earlier answer was "not sure / varies" adjacent).
- **Reconciliation rows (§12):** which divergences are approved to override the locked PRD, vs. need PRD owner sign-off?
