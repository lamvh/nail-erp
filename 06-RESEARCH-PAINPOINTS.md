# Research: Painpoint chủ tiệm nail người Việt tại New Zealand & Khuyến nghị tính năng SaaS

> Tài liệu nghiên cứu nền tảng cho việc lập kế hoạch (planning) sản phẩm. Dùng kèm: `01-PRD.md`, `04-DESIGN-SYSTEM.md`, `05-CLAUDE-CODE-BRIEF.md`.
> Ngày tổng hợp: tháng 6/2026. Lưu ý các số liệu compliance 2026 cần kiểm tra lại trước khi build (xem phần Caveats).

---

## TL;DR (tóm tắt cho người lập kế hoạch)

- Painpoint lớn nhất **không phải kỹ thuật làm nail** mà là **gánh nặng tuân thủ pháp lý (compliance) bằng tiếng Anh** — thuế GST/IRD, luật lao động (Employment Relations Act 2000, Holidays Act 2003, KiwiSaver), và visa thợ — cộng với **khủng hoảng thiếu thợ giỏi** và **vận hành thủ công (sổ giấy, Zalo, Facebook)**.
- Các phần mềm hiện có (Fresha, Timely, Kitomba, Square) mạnh về booking nhưng **chỉ có tiếng Anh, không hỗ trợ quy trình chia hoa hồng thợ kiểu tiệm Việt, không tích hợp hướng dẫn compliance NZ**, và mô hình giá theo đầu thợ/hoa hồng marketplace gây khó cho tiệm nhỏ.
- Khoảng trống thị trường = **SaaS song ngữ Việt–Anh + compliance NZ tự động + chia hoa hồng kiểu Việt + giá flat-fee**.
- Thứ tự ưu tiên theo ROI: (1) Booking + nhắc SMS giảm no-show + đặt cọc; (2) POS + chia hoa hồng tự động + số liệu GST sẵn sàng; (3) Quản lý thợ/ca/lương tuân thủ luật NZ; (4) Giao diện song ngữ làm khác biệt cốt lõi.

---

## 1. Bối cảnh thị trường & cộng đồng

- Ngành "Hairdressing & Beauty Services" tại NZ: ~6.000+ doanh nghiệp, quy mô ~1,6 tỷ NZD (IBISWorld 2025). Nail care là phân khúc nhỏ, **không tách riêng trong dữ liệu công khai**.
- Cộng đồng người Việt tại NZ: **10.086 người** (điều tra dân số 2018, Stats NZ / Te Ara), tăng từ 6.660 (2013) và 4.770 (2006). Tập trung Auckland, Wellington, Christchurch. Nhỏ hơn nhiều so với cộng đồng Việt ở Mỹ/Úc/Canada.
- **KHÔNG có số liệu NZ chính thức** về tỷ lệ tiệm nail do người Việt sở hữu. Các con số 43–80% là của **Mỹ**, không áp dụng cho NZ.

**Ý nghĩa cho planning:** Thị trường nhỏ → cần giữ chi phí phục vụ mỗi tenant thấp, onboarding tự động, và mở rộng được sang thị trường lân cận (Úc) hoặc cộng đồng nhập cư khác sau này.

---

## 2. Painpoint theo nhóm chủ đề

### 2.1 Compliance pháp lý — RỦI RO & PAINPOINT NẶNG NHẤT

| Hạng mục | Chi tiết (NZ) | Phần mềm giải quyết được? |
|---|---|---|
| **GST** | Bắt buộc đăng ký khi doanh thu ≥ **60.000 NZD/12 tháng**; thuế suất 15%; khai 2 hoặc 6 tháng/lần qua myIR; tiệm nhỏ thường dùng payments basis | ✅ Tổng hợp doanh thu, xuất báo cáo GST, tích hợp Xero |
| **Lương tối thiểu** | **23,95 NZD/giờ từ 1/4/2026** (từ 23,50); starting-out/training 19,16 NZD/giờ | ✅ Cảnh báo nếu hoa hồng/giờ làm khiến lương < tối thiểu |
| **KiwiSaver** | Default **tăng 3% → 3,5% từ 1/4/2026** (4% từ 2028); chủ đóng cho cả thợ 16–17 tuổi | ✅ Tính tự động trong payroll |
| **Hợp đồng lao động** | **BẮT BUỘC bằng văn bản** với mọi nhân viên kể cả part-time/thử việc | ✅ Lưu trữ hợp đồng, template song ngữ |
| **Holidays Act 2003** | Holiday pay, public holiday, sick leave | ✅ Tính & theo dõi |
| **Lưu hồ sơ** | Hồ sơ lương/giờ làm phải lưu **7 năm** | ✅ Lưu trữ tự động, chống rủi ro phạt |
| **Sức khỏe & an toàn** | Code of practice hội đồng địa phương (tiệt trùng, thông gió gel/acrylic, Health Protection Licence treo nơi dễ thấy). Khảo sát Wellington: 88% tiệm không đạt chuẩn khử trùng → nguy cơ siết quy định | ⚠️ Checklist/nhắc nhở (gián tiếp) |

### 2.2 Nhân sự & Visa — gốc rễ khủng hoảng thiếu thợ

- Nghề nail (nhóm "Beauty Therapist") là **ANZSCO skill level 4 (thấp)**, **KHÔNG trên Green List**, **KHÔNG trên danh sách thiếu hụt kỹ năng**.
- Bảo lãnh thợ qua **AEWV** rất khó: yêu cầu tiếng Anh, phải quảng cáo việc + làm việc với MSD chứng minh không có người NZ, thời gian lưu trú ngắn hơn (tối đa 3 năm), không có lộ trình định cư rõ.
- Ngưỡng thu nhập để bảo lãnh người thân (skill level 4–5) tăng lên **52,50 NZD/giờ từ 9/3/2026**.
- **Phân loại sai contractor vs employee** là rủi ro lớn: NZ dùng "fundamental/economic test" + "control test"; người trả theo hoa hồng/khoán vẫn có thể là employee → phải đảm bảo lương tối thiểu, holiday pay, KiwiSaver. IRD truy thu PAYE + phạt nếu sai.

### 2.3 Cảnh báo: ngành đang bị giám sát chặt vì bóc lột lao động

Các vụ Employment Relations Authority (ERA) liên quan trực tiếp tiệm nail người Việt:

- **Amy's Hair and Beauty (Wellington):** chủ bị buộc trả 7 nữ thợ Việt **tổng 230.929,60 NZD**. Hợp đồng ghi 29,66 NZD/giờ × 40h/tuần nhưng thực trả ban đầu chỉ **200 NZD/tuần tiền mặt**. Đã mất accreditation AEWV.
- **Royal Nail Spa (Cambridge):** thợ Việt được bồi thường **35.187 NZD** vì trả lương thiếu + sa thải không công bằng (chỉ 245 NZD/tuần tiền mặt trong 7 tuần đầu).
- **Kaya Beauty Plus (Auckland):** bị kiện ra ERA về nợ lương tối thiểu/holiday pay; 1 trong 5 tiệm bị Labour Inspectorate điều tra. MBIE triển khai **"Operation Antic"** nhắm ngành beauty (lo ngại rửa tiền, tội phạm có tổ chức).

> **Định vị sản phẩm (quan trọng):** Phần mềm phải định vị rõ là **công cụ giúp chủ tiệm TUÂN THỦ luật** — tự động lưu hồ sơ lương/giờ/hợp đồng đúng chuẩn, giúp tránh các vụ phạt hàng trăm nghìn NZD. **TUYỆT ĐỐI không** hỗ trợ thực hành né tránh (trả tiền mặt dưới mức tối thiểu, không hợp đồng), để bảo vệ chính nền tảng khỏi rủi ro pháp lý & thương hiệu.

### 2.4 Vận hành hàng ngày

- **Booking:** pha trộn walk-in + đặt trước; vấn đề double-booking, quản lý ghế/thợ, no-show. Khách đặt online quay lại cao gấp ~2 lần walk-in.
- **No-show:** tỷ lệ ngành beauty ~10–20%; **đặt cọc online giảm no-show tới 65%**; nhắc SMS giảm ~29–35%; ~46–50% lượt đặt diễn ra ngoài giờ mở cửa (số liệu Mỹ/Anh — tham khảo).
- **Giữ chân khách:** ~87% doanh thu salon đến từ khách quay lại (số liệu Mỹ). Review Google quan trọng (71% người dùng bỏ qua business dưới 3 sao).
- **Thanh toán:** EFTPOS (debit nội địa) gần như miễn phí; contactless/credit chịu phí ~2–2,5%. **Luật cấm surcharge in-store đang thay đổi (2026)** — cần thiết kế POS linh hoạt.
- **Kho vật tư:** nhà cung cấp NZ (Pure Nails Supply, Gilt, NSI NZ, VNZ, Designer Nails); lưu ý quy định HEMA-free & Cosmetic Group Standards.

### 2.5 Rào cản đặc thù cộng đồng Việt

- Rào cản tiếng Anh khi dùng phần mềm, giao tiếp khách bản địa, làm việc với IRD/INZ.
- Thói quen dùng **sổ giấy, Facebook, Zalo** thay vì phần mềm chuyên dụng.
- Văn hóa vận hành kiểu "tình thân" (người nhà/người quen) làm mờ ranh giới chủ–thợ, dễ dẫn tới vi phạm luật lao động.
- **Không phần mềm salon lớn nào có tiếng Việt.**

---

## 3. Phân tích phần mềm hiện có & khoảng trống

| Phần mềm | Xuất xứ | Giá (tham khảo) | Điểm yếu với chủ tiệm Việt |
|---|---|---|---|
| **Fresha** | Toàn cầu | ~19,95 USD/th (Individual), ~14,95 USD/thợ (Team) + phí thanh toán ~2,19–2,29% + 0,20 USD/giao dịch + **hoa hồng 20% khách mới từ marketplace** | Chỉ tiếng Anh; phàn nàn "hidden fees"; tính phí khách mới gây tranh cãi |
| **Timely** | NZ | ~15 USD/tuần (Solo) → 60+ USD/tuần (6+ thợ) | Chỉ tiếng Anh; chi phí tăng nhanh theo số thợ |
| **Kitomba** | NZ | Không có free version/trial | Khó cho người không rành công nghệ; chỉ tiếng Anh |
| **Square / Vagaro / Mangomint** | Mỹ | Đa dạng | Chỉ tiếng Anh; không tối ưu quy trình tiệm Việt |

**Khoảng trống (market gap) — đây là cơ hội định vị:**
1. Không phần mềm nào có **tiếng Việt**.
2. Không tích hợp **hướng dẫn/tự động hóa compliance NZ**.
3. Không tối ưu cho **quy trình chia hoa hồng thợ kiểu Việt**.
4. Mô hình giá theo đầu thợ / hoa hồng marketplace **gây đau cho tiệm nhỏ** → cơ hội cho **flat-fee**.

---

## 4. Khuyến nghị tính năng theo lộ trình (cho planning)

### Giai đoạn 1 — MVP (0–6 tháng): painpoint cấp thiết, ROI rõ
1. **Booking + Calendar đa thợ/đa ghế** — drag-drop, hàng đợi walk-in, chống double-booking.
2. **Nhắc hẹn SMS/Zalo song ngữ + đặt cọc online** — ROI rõ nhất (giảm no-show tới 65% với đặt cọc, ~29–35% với SMS).
3. **POS tính tiền** (tiền mặt/EFTPOS/contactless/tip) + **tự động chia hoa hồng thợ** theo % doanh thu — khác biệt so với Fresha/Timely.
4. **Giao diện song ngữ Việt–Anh + onboarding/hỗ trợ tiếng Việt** — khác biệt cốt lõi, hàng rào cạnh tranh.

### Giai đoạn 2 (6–12 tháng): biến compliance thành "moat"
5. **Module GST sẵn sàng IRD** — tổng hợp doanh thu 15%, xuất báo cáo theo kỳ, tích hợp Xero.
6. **Quản lý thợ tuân thủ luật NZ** — timesheet, payroll theo minimum wage/KiwiSaver/holiday pay, lưu hợp đồng & hồ sơ 7 năm, **cảnh báo phân loại contractor/employee** và cảnh báo nếu lương rơi dưới mức tối thiểu.
7. **Hồ sơ khách + loyalty/membership** + thu thập review Google tự động sau lượt hẹn.

### Giai đoạn 3 (12+ tháng): mở rộng
8. Quản lý kho vật tư (gel/acrylic/dụng cụ) + cảnh báo hết hàng.
9. Tích hợp Google Business Profile + widget online booking nhúng website/Facebook/Instagram.
10. Dashboard tài chính + dự báo dòng tiền + báo cáo lợi nhuận theo thợ/dịch vụ.

### Điều kiện làm thay đổi ưu tiên
- Nếu khảo sát cho thấy chủ tiệm lo compliance hơn booking → đẩy module GST/lương lên sớm.
- Nếu luật cấm surcharge in-store có hiệu lực → ưu tiên cập nhật logic POS.
- **Giá nên là flat-fee** (không tính theo đầu thợ, không hoa hồng marketplace) — đòn bẩy chốt khách mạnh.

---

## 5. Liên kết painpoint → tính năng trong spec hiện tại

| Painpoint | Module trong PRD (`01-PRD.md`) | Ghi chú bổ sung cần thêm vào spec |
|---|---|---|
| No-show | Appointments | Thêm: nhắc SMS/Zalo song ngữ, đặt cọc online |
| Chia hoa hồng thủ công | POS + Commission | Đã có model `Commission` — bổ sung quy tắc % linh hoạt theo thợ/dịch vụ |
| GST/IRD | Reports | **Thêm module Compliance/GST + xuất Xero** (chưa có trong spec) |
| Lương/luật lao động | Staff | **Thêm payroll tuân thủ NZ + lưu hợp đồng + cảnh báo min-wage** (mở rộng `StaffSchedule`) |
| Rào cản tiếng Anh | Toàn hệ thống | i18n VI/EN đã ghi trong PRD — nâng lên ưu tiên cao nhất |
| Giữ chân khách | CRM + Marketing | Loyalty + auto review request |

---

## 6. Caveats (lưu ý khi dùng tài liệu này để lập kế hoạch)

- **Không có số liệu NZ chính thức** về số tiệm nail & tỷ lệ sở hữu của người Việt. Tỷ lệ 43–80% là của Mỹ.
- Một số thống kê no-show/retention/doanh thu là của Mỹ/Anh, có thể khác NZ.
- Luật 2026 (surcharge, KiwiSaver, median wage, minimum wage) còn đang thay đổi → **kiểm tra lại trước khi build module compliance**.
- Nguồn cộng đồng Việt (trang tuyển lao động, vina.nz, hocviennail.com) mang tính tiếp thị → thận trọng với số liệu lương/visa.
- Ngày & con số các vụ ERA đã xác nhận chéo qua RNZ, The Post, NZ Herald (Amy's: cuối 2024–đầu 2025).

---

## 7. Nguồn chính tham khảo

- Te Ara Encyclopedia of New Zealand — dân số người Việt
- Inland Revenue (ird.govt.nz) — GST, KiwiSaver, IR335
- MBIE / Employment New Zealand — minimum wage 2026
- Immigration New Zealand — National Occupation List, AEWV, skill shortages
- The Post / RNZ / NZ Herald — các vụ ERA (Amy's, Royal Nail Spa, Kaya Beauty Plus), Operation Antic
- Auckland Council — Manicure and pedicure code of practice
- SoftwareAdvice / Capterra / Bellabooking / Schedulingkit — so sánh phần mềm & giá
- Beany / Xero / Employment Hero — contractor vs employee NZ
