# CLAUDE.md — Nail ERP

Hướng dẫn cho mọi phiên Claude làm việc trong repo này. Đọc trước khi code hoặc thiết kế UI.

## Sản phẩm
SaaS quản lý tiệm nail cho **chủ tiệm người Việt, kiểu walk-in-heavy, tại New Zealand**. Multi-tenant (mỗi chủ một salon, DB-per-tenant). NZD, `Pacific/Auckland`, GST 15%. Định vị: **compliance-first, never evasion** — giúp chủ tuân thủ luật NZ, không bao giờ hỗ trợ né tránh (xem `06-RESEARCH-PAINPOINTS.md` §2.3).

## Nguồn sự thật (đọc đúng file cho đúng việc)

| Việc | File |
|---|---|
| **UI/UX, design tokens, màn hình** | `04-DESIGN-SYSTEM.md` ← **nguồn sự thật cho design** |
| Tính năng MVP (làm gì) | `docs/superpowers/specs/2026-06-17-nail-erp-mvp-feature-design.md` |
| Kiến trúc, multi-tenancy, persona | `01-PRD.md` |
| Schema DB | `02-DATABASE.md` |
| API endpoints | `03-API-SPEC.md` |
| Nghiên cứu thị trường / painpoint | `06-RESEARCH-PAINPOINTS.md` |
| Roadmap theo phase | `07-ROADMAP.md` |

> **Lưu ý lệch spec:** `01-PRD.md` và `07-ROADMAP.md` còn theo framing cũ (calendar-first, VI day-one). Feature spec mới (link trên, §12) đã ghi rõ các điểm lệch — khi xung đột, **feature spec + `04-DESIGN-SYSTEM.md` thắng** cho phần MVP, trừ khi user nói khác.

## Quy tắc UI (BẮT BUỘC)
- Mọi công việc UI **PHẢI** theo `04-DESIGN-SYSTEM.md`: tokens (rosewood `#9C4763`, Fraunces + Inter, polish-dot motif), shadcn/ui, copy principles (§5), baseline quality (§6 — responsive, AA contrast, visible focus, reduced-motion).
- MVP Tenant App = 3 màn: **Live Operations Board** (§4.2, màn chính) · **POS** (§4.6) · **Earnings & Settlement Ledger** (§4.3b). Scheduler time-grid (§4.2b), tips, deposit, Compliance/Payroll (§4.14–4.17) là **Phase 2** — đừng dựng trong MVP.
- Build **English-first**, externalize toàn bộ string cho i18n. VI toggle ship ngay sau khi core chạy (VI là wedge). Thứ tự dịch: Board → POS → Ledger → còn lại.

## Sync code ↔ design (hai chiều)
`04-DESIGN-SYSTEM.md` là điểm đồng bộ giữa design và code. Giữ hai bên khớp nhau:

- **Design → Code:** khi dựng/sửa UI, đọc `04-DESIGN-SYSTEM.md` trước, code đúng tokens & layout đã đặc tả. Không tự chế màu/spacing/component ngoài hệ thống.
- **Code → Design:** khi code làm UI **lệch** khỏi design system (thêm màn mới, đổi layout, thêm token), **cập nhật `04-DESIGN-SYSTEM.md` ngay trong cùng PR** để file không bị lạc hậu. Nêu rõ trong phần mô tả: "Design impact: [none|minor|major]".
- **Không** để hai bên trôi xa nhau. Nếu phát hiện code và design lệch, dừng lại và hỏi user nên bên nào thắng.

## Tech (đã khóa trong 01-PRD.md — đừng đổi giữa chừng)
Next.js (App Router) + Prisma + PostgreSQL (DB-per-tenant) + Redis/BullMQ, TypeScript strict, Tailwind + shadcn/ui, Stripe Billing, subdomain routing `{tenant}.app.com`.
