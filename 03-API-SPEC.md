# API Spec — Nail Platform (Next.js Route Handlers)

> REST via App Router `app/api/**/route.ts`. Clear separation between **Control Plane API** (master) and **Tenant API** (business). Tenant context is resolved from subdomain + JWT, NEVER from the body.

## General conventions
- Base: `https://{subdomain}.app.com/api/...` (tenant) | `https://app.com/api/...` (control).
- Auth: `Authorization: Bearer <accessToken>`.
- Error format: `{ "error": { "code": string, "message": string } }`.
- Pagination: `?page=1&limit=20` → `{ data: [], meta: { total, page, limit } }`.
- Timestamps: ISO 8601 UTC.

---

## A. CONTROL PLANE API (master DB)

### Auth — Platform Admin
| Method | Path | Description |
|---|---|---|
| POST | `/api/admin/auth/login` | Platform admin login |
| POST | `/api/admin/auth/refresh` | Refresh token |

### Tenants
| Method | Path | Description |
|---|---|---|
| GET | `/api/admin/tenants` | Tenant list (filter by status, search) |
| GET | `/api/admin/tenants/:id` | Tenant detail |
| POST | `/api/admin/tenants/:id/suspend` | Suspend |
| POST | `/api/admin/tenants/:id/activate` | Reactivate |
| POST | `/api/admin/tenants/:id/impersonate` | Get a token to access the tenant (writes audit) |

### Plans & Billing
| Method | Path | Description |
|---|---|---|
| GET | `/api/admin/plans` | Plan list |
| POST | `/api/admin/plans` | Create plan |
| PATCH | `/api/admin/plans/:id` | Edit plan |
| GET | `/api/admin/metrics` | MRR, total tenants, churn, active |

### Public — Signup / Onboarding
| Method | Path | Description |
|---|---|---|
| GET | `/api/public/check-subdomain?value=` | Check subdomain availability |
| POST | `/api/public/signup` | Register a new salon → trigger provisioning |

**POST /api/public/signup** body:
```json
{
  "salonName": "Lux Nails",
  "subdomain": "luxnails",
  "ownerName": "Anna",
  "email": "anna@example.com",
  "password": "••••••",
  "planId": "uuid-free"
}
```
→ create Tenant (PROVISIONING) → enqueue provision job → return `{ tenantId, status: "provisioning" }`.

### Stripe Webhook
| Method | Path | Description |
|---|---|---|
| POST | `/api/webhooks/stripe` | Handle subscription events (update Subscription) |

---

## B. TENANT API (dynamic tenant DB)

> Every endpoint below requires the tenant context to be resolved. Middleware: subdomain → tenantId → connection string → PrismaClient (cached).

### Auth — Tenant users
| Method | Path | Description |
|---|---|---|
| POST | `/api/auth/login` | Login (email/phone + password) |
| POST | `/api/auth/refresh` | Refresh |
| POST | `/api/auth/logout` | Logout |
| GET | `/api/auth/me` | Current user info + role |

### Customers
| Method | Path | Role |
|---|---|---|
| GET | `/api/customers` | RECEPTIONIST+ |
| POST | `/api/customers` | RECEPTIONIST+ |
| GET | `/api/customers/:id` | RECEPTIONIST+ |
| PATCH | `/api/customers/:id` | RECEPTIONIST+ |
| GET | `/api/customers/:id/history` | appointment + invoice history |
| POST | `/api/customers/:id/photos` | upload nail sample photos |

### Services
| Method | Path | Role |
|---|---|---|
| GET | `/api/services` | all (including public booking) |
| POST | `/api/services` | MANAGER+ |
| PATCH | `/api/services/:id` | MANAGER+ |
| DELETE | `/api/services/:id` | MANAGER+ (soft delete) |
| GET | `/api/service-categories` | all |

### Staff
| Method | Path | Role |
|---|---|---|
| GET | `/api/staff` | RECEPTIONIST+ |
| POST | `/api/staff` | OWNER/MANAGER |
| PATCH | `/api/staff/:id` | OWNER/MANAGER |
| GET | `/api/staff/:id/schedule` | RECEPTIONIST+ |
| PUT | `/api/staff/:id/schedule` | OWNER/MANAGER |
| GET | `/api/staff/:id/commissions` | OWNER/MANAGER, or the technician themselves |
| GET | `/api/staff/:id/commission-rules` | OWNER/MANAGER (flexible % per service) |
| PUT | `/api/staff/:id/commission-rules` | OWNER/MANAGER |

### Appointments
| Method | Path | Description |
|---|---|---|
| GET | `/api/appointments` | filter `?date=&staffId=&status=` |
| POST | `/api/appointments` | create (checks for scheduling conflicts) |
| GET | `/api/appointments/:id` | detail |
| PATCH | `/api/appointments/:id` | update / reschedule |
| POST | `/api/appointments/:id/status` | change status (confirm/start/complete/cancel/no-show) |
| GET | `/api/appointments/availability` | open time slots `?staffId=&serviceId=&date=` |
| POST | `/api/appointments/:id/deposit` | create a Stripe deposit payment intent for this appointment |

**POST /api/appointments** body:
```json
{
  "customerId": "uuid",
  "staffId": "uuid",
  "startAt": "2026-06-20T03:00:00Z",
  "serviceIds": ["uuid1", "uuid2"],
  "notes": "prefers nude color"
}
```
→ the server computes `endAt` from the total duration, checks for overlap with the technician's schedule, snapshots prices.

### POS — Invoices & Payments
| Method | Path | Description |
|---|---|---|
| POST | `/api/invoices` | create from an appointment or empty |
| GET | `/api/invoices/:id` | detail |
| PATCH | `/api/invoices/:id` | add/edit item, discount, tip (server recomputes 15% GST + total) |
| POST | `/api/invoices/:id/pay` | create payment (cash/card/EFTPOS/Stripe Terminal) → status PAID → record commission |
| POST | `/api/invoices/:id/void` | void the invoice |

> Totals are computed server-side: `taxAmount = (subtotal - discount) * 0.15` (GST 15%, price-exclusive), `total = subtotal - discount + taxAmount + tip`. Tips are not subject to GST.

### Inventory
| Method | Path | Role |
|---|---|---|
| GET | `/api/inventory` | MANAGER+ |
| POST | `/api/inventory` | MANAGER+ |
| POST | `/api/inventory/:id/movement` | stock in/out/adjust |
| GET | `/api/inventory/low-stock` | alert for items below reorderLevel |

### Reports
| Method | Path | Description |
|---|---|---|
| GET | `/api/reports/revenue` | `?from=&to=&groupBy=day\|staff\|service` |
| GET | `/api/reports/staff-performance` | revenue + commission by technician |
| GET | `/api/reports/retention` | returning customers |

### Marketing
| Method | Path | Role |
|---|---|---|
| GET | `/api/promotions` | MANAGER+ |
| POST | `/api/promotions` | MANAGER+ |
| POST | `/api/promotions/validate` | validate a code at checkout |

### Engagement (reminders, loyalty, reviews)
| Method | Path | Description |
|---|---|---|
| GET | `/api/message-templates` | bilingual EN/VI templates (reminder, review, deposit) |
| PUT | `/api/message-templates/:id` | edit template (MANAGER+) |
| POST | `/api/appointments/:id/reminders/resend` | manually re-send a reminder |
| GET | `/api/customers/:id/loyalty` | loyalty balance + transactions |
| POST | `/api/customers/:id/loyalty` | adjust points (earn/redeem) |
| GET | `/api/review-requests` | review-request status list |

> Reminders and review requests are normally dispatched by background jobs (BullMQ) on a schedule; the endpoints above cover manual/admin actions.

### Compliance & Payroll (NZ — Phase 2)
| Method | Path | Role / Description |
|---|---|---|
| GET | `/api/gst/returns` | OWNER/MANAGER — GST period summaries |
| POST | `/api/gst/returns` | generate a GST return for a period (15%, payments basis) |
| POST | `/api/gst/returns/:id/export-xero` | export the return to Xero |
| GET | `/api/timesheets` | OWNER/MANAGER, or the technician themselves |
| POST | `/api/timesheets` | record worked hours |
| GET | `/api/payruns` | OWNER/MANAGER |
| POST | `/api/payruns` | create a pay run for a period (aggregates timesheets + commissions) |
| POST | `/api/payruns/:id/approve` | OWNER — review & approve; computes PAYE/KiwiSaver/holiday pay, flags below-minimum-wage |
| GET | `/api/payruns/:id/payslips` | payslips for the run |
| GET | `/api/staff/:id/contracts` | OWNER/MANAGER — employment agreements |
| POST | `/api/staff/:id/contracts` | upload a signed bilingual agreement (mandatory in NZ) |

> Compliance positioning: these endpoints exist to help owners **comply** (accurate records, alerts). The API must surface min-wage and contractor/employee-classification warnings — it must never be used to record under-minimum-wage cash pay.

### Tenant Settings (white-label)
| Method | Path | Role |
|---|---|---|
| GET | `/api/settings` | MANAGER+ |
| PATCH | `/api/settings` | OWNER (logo, color, timezone, currency, GST rate, default language) |

---

## C. PUBLIC BOOKING API (no auth required, per tenant)
| Method | Path | Description |
|---|---|---|
| GET | `/api/public/booking/services` | services to display |
| GET | `/api/public/booking/availability` | open time slots |
| POST | `/api/public/booking` | book an appointment (create customer if none exists) |
| POST | `/api/public/booking/deposit` | if the salon requires a deposit, create a Stripe payment intent to confirm the booking |

---

## D. Middleware & error handling
- `middleware.ts`: read the Host header → extract subdomain → set `x-tenant-id` header (after looking up Redis/master).
- Route handlers use the `getTenantPrisma(req)` helper to get the correct tenant client.
- Standard error codes: `UNAUTHORIZED`, `FORBIDDEN`, `TENANT_NOT_FOUND`, `TENANT_SUSPENDED`, `VALIDATION_ERROR`, `CONFLICT` (scheduling overlap), `NOT_FOUND`.
- Validate input with Zod at every endpoint.
