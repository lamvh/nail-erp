# Nail Platform — Spec Package

Source spec package for building a SaaS nail-salon management platform for **Vietnamese-owned nail salons in New Zealand** (multi-tenant, DB-per-tenant) with Next.js + Prisma.

## How to use

**With Claude Code** (backend + logic + UI code):
Feed in order: `05-CLAUDE-CODE-BRIEF.md` (read first) → `01-PRD.md` → `02-DATABASE.md` → `03-API-SPEC.md`. Opening request: *"Read these specs and scaffold Phase 1 following the priority order in the brief."*

**With Claude Design** (UI/UX):
Feed `04-DESIGN-SYSTEM.md` + `01-PRD.md`. Start with the most important screen: *"Build the Scheduler (section 4.2) following this design system."*

## Files
| File | Contents |
|---|---|
| `01-PRD.md` | Overview, locked-in architecture, personas, phases, user flows |
| `02-DATABASE.md` | Prisma master + tenant schema, seed, migration |
| `03-API-SPEC.md` | All control-plane + tenant + public endpoints |
| `04-DESIGN-SYSTEM.md` | Design tokens, components, screen list |
| `05-CLAUDE-CODE-BRIEF.md` | Build order, constraints, directory structure, definition of done |
| `06-RESEARCH-PAINPOINTS.md` | Market research, owner pain points, feature recommendations |
| `07-ROADMAP.md` | Phased production plan derived from the research |

## Platform decisions (do not change midway)
- Stack: Next.js App Router + Prisma + PostgreSQL + Redis, TypeScript strict.
- Multi-tenancy: **DB-per-tenant** (one database per salon).
- Routing: subdomain `{tenant}.app.com` + custom domain.
- Two planes: Control Plane (master DB) + Tenant Plane (tenant DB).

## Market defaults (New Zealand)
- Currency: NZD. Timezone: `Pacific/Auckland`.
- UI language: English by default, Vietnamese available as a toggle (owners are Vietnamese, customers mostly English-speaking).
- GST: 15%, price-exclusive (added on top at checkout).
- In-salon payments: Cash, Card, EFTPOS, Stripe Terminal. SaaS subscription billing via Stripe.
