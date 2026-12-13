# Trạng thái đầu kỳ (Opening Balance)

> **Trạng thái:** Accepted (baseline rev 2)  
> **Nguồn migration:** proposal rev 2: D-30, D-42 (phần EV00 theo 13.15)

**D-30 — Trạng thái đầu kỳ.** Sinh trực tiếp ảnh chụp trạng thái tại cuối ngày 30/11/2025 rồi ghi một bút toán khởi tạo **EV00**, thay vì chạy "warm-up" thêm một năm. Ảnh chụp gồm: số dư từng tài khoản CASA/TD; các sổ TD đang chạy (ngày mở ≤ 30/11/2025); lãi TD đã dự chi đến 30/11/2025 (TK 4910); `last_customer_initiated_activity_at` (một phần đã gần 12 tháng để có khách chuyển ngủ đông trong kỳ); trạng thái KYC (một phần còn CMND 9 số). Lãi CASA đã trả hết ngày 30/11 nên dự chi CASA đầu kỳ = 0. Phía tài sản dùng TK 1900 "Tài sản ngoài phạm vi MVP" (cho vay, đầu tư) để cân đối, vì ngân hàng thật không giữ phần lớn tài sản ở tiền mặt hay tiền gửi NHNN

**Số dư đầu kỳ của TK 5010 và 4590 (Bình quyết, 13/12/2026):** bằng 0. Giả định đầu kỳ không có giao dịch NAPAS chờ quyết toán và không có tiền thu hộ chưa trả đơn vị cung cấp, để đơn giản cho M0. Thực tế 30/11/2025 là Chủ nhật nên có thể có giao dịch cuối tuần chờ quyết toán; xem lại khi mở rộng NAPAS (B4).

**Số lũy kế P&L trong EV00 (D-42, sửa theo 13.15):** Trạng thái đầu kỳ (EV00) gồm cả số lũy kế thu nhập và chi phí tháng 1–11/2025, nên EV19 kết chuyển **đủ năm 2025** (trong phạm vi MVP)

Bút toán EV00 là bài tập (D-07): [accounting_spec.md](../domain/accounting_spec.md). Ràng buộc tài khoản 1900: [data_quality_rules.md](../quality/data_quality_rules.md).
