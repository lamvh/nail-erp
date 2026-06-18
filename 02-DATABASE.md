# Database Spec — Nail Platform (DB-per-tenant)

> Two separate Prisma schemas: **master** (control plane) and **tenant** (one DB per salon). Claude Code builds exactly the directory structure below.

## Prisma directory structure

```
prisma/
├── master/
│   └── schema.prisma      # datasource: MASTER_DATABASE_URL
└── tenant/
    └── schema.prisma      # datasource: uses dynamic DATABASE_URL (tenant)
```

The two clients generate to two different outputs:
- `@prisma/master-client`
- `@prisma/tenant-client`

---

## 1. MASTER DB (Control Plane)

```prisma
// prisma/master/schema.prisma
generator client {
  provider = "prisma-client-js"
  output   = "../../node_modules/@prisma/master-client"
}

datasource db {
  provider = "postgresql"
  url      = env("MASTER_DATABASE_URL")
}

enum TenantStatus {
  PROVISIONING
  ACTIVE
  SUSPENDED
  CANCELLED
}

enum SubscriptionStatus {
  TRIALING
  ACTIVE
  PAST_DUE
  CANCELLED
}

model Tenant {
  id            String       @id @default(uuid())
  name          String
  subdomain     String       @unique
  customDomain  String?      @unique
  status        TenantStatus @default(PROVISIONING)
  databaseUrl   String       // connection string to the tenant's DB (encrypted at-rest)
  timezone      String       @default("Pacific/Auckland")
  currency      String       @default("NZD")
  locale        String       @default("en")
  gstRate       Decimal      @default(0.15) // NZ GST 15%, price-exclusive
  // White-label
  logoUrl       String?
  primaryColor  String?      @default("#9C4763") // rosewood — restrained brand accent
  // Relations
  subscription  Subscription?
  createdAt     DateTime     @default(now())
  updatedAt     DateTime     @updatedAt

  @@index([status])
}

model Plan {
  id            String   @id @default(uuid())
  name          String   // Free | Pro | Enterprise
  priceMonthly  Int      // cents
  priceYearly   Int
  // Limits
  maxStaff      Int      // -1 = unlimited
  maxBranches   Int
  // Features (feature flags)
  features      Json     // { "marketing": true, "inventory": false, ... }
  stripePriceId String?
  subscriptions Subscription[]
  createdAt     DateTime @default(now())
}

model Subscription {
  id                   String             @id @default(uuid())
  tenantId             String             @unique
  tenant               Tenant             @relation(fields: [tenantId], references: [id])
  planId               String
  plan                 Plan               @relation(fields: [planId], references: [id])
  status               SubscriptionStatus @default(TRIALING)
  stripeSubscriptionId String?
  stripeCustomerId     String?
  currentPeriodEnd     DateTime?
  trialEndsAt          DateTime?
  createdAt            DateTime           @default(now())
  updatedAt            DateTime           @updatedAt
}

model PlatformAdmin {
  id           String   @id @default(uuid())
  email        String   @unique
  passwordHash String
  name         String
  role         String   @default("admin") // admin | support
  createdAt    DateTime @default(now())
}

// Audit of platform admin access into a tenant (impersonation)
model AdminAuditLog {
  id        String   @id @default(uuid())
  adminId   String
  tenantId  String?
  action    String
  metadata  Json?
  createdAt DateTime @default(now())

  @@index([tenantId])
}
```

---

## 2. TENANT DB (one DB per salon)

> There is NO `tenantId` column here — isolation is achieved at the database level. This is the complete business schema.

```prisma
// prisma/tenant/schema.prisma
generator client {
  provider = "prisma-client-js"
  output   = "../../node_modules/@prisma/tenant-client"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL") // injected dynamically at runtime per tenant
}

// ---------- USERS & AUTH ----------
enum UserRole {
  OWNER
  MANAGER
  RECEPTIONIST
  TECHNICIAN
  CUSTOMER
}

model User {
  id           String   @id @default(uuid())
  email        String?  @unique
  phone        String?  @unique
  passwordHash String?
  name         String
  role         UserRole
  isActive     Boolean  @default(true)
  staff        Staff?
  customer     Customer?
  createdAt    DateTime @default(now())
  updatedAt    DateTime @updatedAt

  @@index([role])
}

// ---------- STAFF (technicians) ----------
model Staff {
  id              String          @id @default(uuid())
  userId          String          @unique
  user            User            @relation(fields: [userId], references: [id])
  displayName     String
  bio             String?
  avatarUrl       String?
  commissionRate  Decimal         @default(0)  // default %
  isActive        Boolean         @default(true)
  // Payroll / compliance (Phase 2)
  employmentType  EmploymentType  @default(EMPLOYEE)
  hourlyRate      Decimal?        // used for min-wage checks
  kiwiSaverRate   Decimal         @default(0.035) // 3.5% from 1 Apr 2026
  irdNumber       String?
  startDate       DateTime?
  schedules       StaffSchedule[]
  appointments    Appointment[]
  commissions     Commission[]
  commissionRules CommissionRule[]
  timesheets      Timesheet[]
  payslips        Payslip[]
  contracts       EmploymentContract[]
  createdAt       DateTime        @default(now())
}

model StaffSchedule {
  id        String   @id @default(uuid())
  staffId   String
  staff     Staff    @relation(fields: [staffId], references: [id])
  weekday   Int      // 0=Sun ... 6=Sat
  startTime String   // "09:00"
  endTime   String   // "18:00"
  isOff     Boolean  @default(false)

  @@unique([staffId, weekday])
}

// ---------- CUSTOMERS ----------
model Customer {
  id           String        @id @default(uuid())
  userId       String?       @unique
  user         User?         @relation(fields: [userId], references: [id])
  name         String
  phone        String?
  email        String?
  birthday     DateTime?
  notes        String?       // allergies, preferences
  loyaltyPoints Int          @default(0)
  appointments Appointment[]
  invoices     Invoice[]
  photos       CustomerPhoto[]
  loyaltyTransactions LoyaltyTransaction[]
  reviewRequests      ReviewRequest[]
  createdAt    DateTime      @default(now())
  updatedAt    DateTime      @updatedAt

  @@index([phone])
}

model CustomerPhoto {
  id         String   @id @default(uuid())
  customerId String
  customer   Customer @relation(fields: [customerId], references: [id])
  url        String
  caption    String?
  createdAt  DateTime @default(now())
}

// ---------- SERVICES ----------
model ServiceCategory {
  id       String    @id @default(uuid())
  name     String    // Gel, Acrylic, Pedicure, Nail Art...
  sortOrder Int      @default(0)
  services Service[]
}

model Service {
  id              String          @id @default(uuid())
  categoryId      String
  category        ServiceCategory @relation(fields: [categoryId], references: [id])
  name            String
  description     String?
  durationMinutes Int
  price           Decimal
  isActive        Boolean         @default(true)
  appointmentItems AppointmentService[]
  invoiceItems    InvoiceItem[]
  createdAt       DateTime        @default(now())
}

// ---------- APPOINTMENTS ----------
enum AppointmentStatus {
  BOOKED
  CONFIRMED
  IN_PROGRESS
  COMPLETED
  CANCELLED
  NO_SHOW
}

model Appointment {
  id          String               @id @default(uuid())
  customerId  String
  customer    Customer             @relation(fields: [customerId], references: [id])
  staffId     String
  staff       Staff                @relation(fields: [staffId], references: [id])
  startAt     DateTime
  endAt       DateTime
  status      AppointmentStatus    @default(BOOKED)
  notes       String?
  source      String               @default("walk_in") // walk_in | online | phone
  // Deposit (no-show reduction)
  depositRequired  Boolean         @default(false)
  depositAmount    Decimal         @default(0)
  depositPaidAt    DateTime?
  depositReference String?         // Stripe payment reference
  services    AppointmentService[]
  invoice     Invoice?
  reminders   ReminderLog[]
  reviewRequest ReviewRequest?
  createdAt   DateTime             @default(now())
  updatedAt   DateTime             @updatedAt

  @@index([staffId, startAt])
  @@index([status])
}

model AppointmentService {
  id            String      @id @default(uuid())
  appointmentId String
  appointment   Appointment @relation(fields: [appointmentId], references: [id])
  serviceId     String
  service       Service     @relation(fields: [serviceId], references: [id])
  priceSnapshot Decimal     // price at the time of booking
}

// ---------- POS: INVOICES & PAYMENTS ----------
enum InvoiceStatus {
  DRAFT
  PAID
  VOID
}

enum PaymentMethod {
  CASH
  CARD
  EFTPOS
  STRIPE_TERMINAL
}

model Invoice {
  id            String        @id @default(uuid())
  appointmentId String?       @unique
  appointment   Appointment?  @relation(fields: [appointmentId], references: [id])
  customerId    String
  customer      Customer      @relation(fields: [customerId], references: [id])
  subtotal      Decimal       // sum of line items, GST-exclusive
  discount      Decimal       @default(0)
  taxRate       Decimal       @default(0.15) // GST rate snapshot at invoice time
  taxAmount     Decimal       @default(0)    // GST on (subtotal - discount)
  tip           Decimal       @default(0)    // gratuity, not subject to GST
  total         Decimal       // subtotal - discount + taxAmount + tip
  depositApplied Decimal      @default(0)    // deposit paid at booking, credited to this invoice
  amountDue     Decimal       // total - depositApplied
  status        InvoiceStatus @default(DRAFT)
  items         InvoiceItem[]
  payments      Payment[]
  commissions   Commission[]
  createdAt     DateTime      @default(now())

  @@index([status])
  @@index([createdAt])
}

model InvoiceItem {
  id        String  @id @default(uuid())
  invoiceId String
  invoice   Invoice @relation(fields: [invoiceId], references: [id])
  serviceId String
  service   Service @relation(fields: [serviceId], references: [id])
  quantity  Int     @default(1)
  unitPrice Decimal // GST-exclusive
  lineTotal Decimal // quantity * unitPrice, GST-exclusive
}

model Payment {
  id        String        @id @default(uuid())
  invoiceId String
  invoice   Invoice       @relation(fields: [invoiceId], references: [id])
  method    PaymentMethod
  amount    Decimal
  reference String?       // payment gateway transaction reference
  paidAt    DateTime      @default(now())
}

model Commission {
  id        String   @id @default(uuid())
  staffId   String
  staff     Staff    @relation(fields: [staffId], references: [id])
  invoiceId String
  invoice   Invoice  @relation(fields: [invoiceId], references: [id])
  rate      Decimal
  amount    Decimal
  createdAt DateTime @default(now())

  @@index([staffId])
}

// Flexible commission overrides (Vietnamese-style splitting): per technician, optionally per service.
// Resolution order: CommissionRule(staff+service) → CommissionRule(staff, service=null) → Staff.commissionRate.
model CommissionRule {
  id        String   @id @default(uuid())
  staffId   String
  staff     Staff    @relation(fields: [staffId], references: [id])
  serviceId String?  // null = applies to all services for this technician
  rate      Decimal  // % of service revenue
  createdAt DateTime @default(now())

  @@unique([staffId, serviceId])
}

// ---------- INVENTORY ----------
model InventoryItem {
  id           String          @id @default(uuid())
  name         String
  sku          String?         @unique
  unit         String          // bottle, box, piece
  quantity     Decimal         @default(0)
  reorderLevel Decimal         @default(0)
  costPrice    Decimal?
  movements    StockMovement[]
  createdAt    DateTime        @default(now())
}

model StockMovement {
  id        String        @id @default(uuid())
  itemId    String
  item      InventoryItem @relation(fields: [itemId], references: [id])
  type      String        // IN | OUT | ADJUST
  quantity  Decimal
  note      String?
  createdAt DateTime      @default(now())
}

// ---------- MARKETING ----------
model Promotion {
  id           String   @id @default(uuid())
  code         String   @unique
  description  String?
  discountType String   // PERCENT | FIXED
  discountValue Decimal
  validFrom    DateTime
  validTo      DateTime
  isActive     Boolean  @default(true)
  usageLimit   Int?
  usedCount    Int      @default(0)
}

// ---------- ENGAGEMENT: reminders, loyalty, reviews ----------
enum ReminderChannel {
  SMS
  EMAIL
  ZALO
}

enum ReminderStatus {
  PENDING
  SENT
  FAILED
}

model MessageTemplate {
  id       String          @id @default(uuid())
  key      String          // "appointment_reminder", "review_request", "deposit_confirmation"
  channel  ReminderChannel
  locale   String          // "en" | "vi" — bilingual
  body     String          // supports {{customerName}}, {{startAt}}, ...
  isActive Boolean         @default(true)

  @@unique([key, channel, locale])
}

model ReminderLog {
  id            String          @id @default(uuid())
  appointmentId String
  appointment   Appointment     @relation(fields: [appointmentId], references: [id])
  channel       ReminderChannel
  status        ReminderStatus  @default(PENDING)
  sentAt        DateTime?
  createdAt     DateTime        @default(now())

  @@index([status])
}

model LoyaltyTransaction {
  id         String   @id @default(uuid())
  customerId String
  customer   Customer @relation(fields: [customerId], references: [id])
  points     Int      // + earn / - redeem
  reason     String   // "visit", "redeem", "manual"
  createdAt  DateTime @default(now())

  @@index([customerId])
}

enum ReviewRequestStatus {
  PENDING
  SENT
  CLICKED
  REVIEWED
}

model ReviewRequest {
  id            String              @id @default(uuid())
  appointmentId String              @unique
  appointment   Appointment         @relation(fields: [appointmentId], references: [id])
  customerId    String
  customer      Customer            @relation(fields: [customerId], references: [id])
  status        ReviewRequestStatus @default(PENDING)
  sentAt        DateTime?
  createdAt     DateTime            @default(now())
}

// ---------- COMPLIANCE & PAYROLL (NZ — Phase 2) ----------
// Helps owners COMPLY: accurate wage/hours/contract records, min-wage & classification checks.
enum EmploymentType {
  EMPLOYEE
  CONTRACTOR
}

enum ContractStatus {
  DRAFT
  ACTIVE
  ENDED
}

model EmploymentContract {
  id          String         @id @default(uuid())
  staffId     String
  staff       Staff          @relation(fields: [staffId], references: [id])
  type        EmploymentType
  locale      String         @default("en") // bilingual template used
  documentUrl String         // signed agreement — mandatory in writing in NZ
  startDate   DateTime
  endDate     DateTime?
  status      ContractStatus @default(DRAFT)
  createdAt   DateTime       @default(now())
  // Records retained 7 years per NZ rules
}

model Timesheet {
  id        String   @id @default(uuid())
  staffId   String
  staff     Staff    @relation(fields: [staffId], references: [id])
  date      DateTime
  startTime String   // "09:00"
  endTime   String   // "18:00"
  breakMins Int      @default(0)
  hours     Decimal  // computed worked hours
  createdAt DateTime @default(now())

  @@index([staffId, date])
}

enum PayRunStatus {
  DRAFT
  APPROVED
  PAID
}

model PayRun {
  id          String       @id @default(uuid())
  periodStart DateTime
  periodEnd   DateTime
  status      PayRunStatus @default(DRAFT)
  payslips    Payslip[]
  createdAt   DateTime     @default(now())
}

model Payslip {
  id               String   @id @default(uuid())
  payRunId         String
  payRun           PayRun   @relation(fields: [payRunId], references: [id])
  staffId          String
  staff            Staff    @relation(fields: [staffId], references: [id])
  hoursWorked      Decimal
  commissionTotal  Decimal  @default(0)
  grossWages       Decimal  // wages + commission
  payeTax          Decimal  @default(0)
  kiwiSaver        Decimal  @default(0)  // employer contribution (3.5%)
  holidayPay       Decimal  @default(0)
  netPay           Decimal
  belowMinimumWage Boolean  @default(false) // compliance flag (min wage 23.95)
  createdAt        DateTime @default(now())

  @@index([staffId])
}

// IRD-ready GST return snapshot (15%, payments basis), exportable to Xero.
model GstReturn {
  id            String   @id @default(uuid())
  periodStart   DateTime
  periodEnd     DateTime
  salesTotal    Decimal  // GST-inclusive sales in period
  gstCollected  Decimal  // output GST
  gstPaid       Decimal  @default(0) // input GST (purchases), if tracked
  netGst        Decimal  // gstCollected - gstPaid
  xeroExportRef String?
  createdAt     DateTime @default(now())
}
```

---

## 3. Sample seed data (for a new tenant)
When provisioning a tenant, seed:
- 4 ServiceCategory: Gel, Acrylic, Pedicure, Nail Art.
- ~8 common Service entries with default NZD prices (GST-exclusive).
- 1 User with role OWNER (from the signup info).
- Default StaffSchedule 9:00–18:00, off on Sunday.
- Default bilingual `MessageTemplate` set (EN + VI) for `appointment_reminder`, `review_request`, `deposit_confirmation`.

## 4. Migration notes
- `MASTER_DATABASE_URL` is fixed.
- Tenant migration: a script reads the list of `Tenant.databaseUrl` (status=ACTIVE) → runs `prisma migrate deploy` one by one with the `DATABASE_URL` env set dynamically.
- Provisioning a new DB = create an empty database → `prisma migrate deploy` → seed.
