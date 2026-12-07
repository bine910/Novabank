# Kịch bản lỗi (chaos scenarios)

> **Trạng thái:** Accepted (baseline rev 2)  
> **Nguồn migration:** proposal rev 2: D-12, D-46, 13.5 và 13.13 (gộp thành một bảng)

**D-12 — Kịch bản lỗi.** Xem bảng "Danh mục kịch bản" bên dưới

**D-46 — Trùng giao nhận và trùng thực thi.** **C-01A**: extract trùng, Core chỉ xử lý một lần; platform loại bản sao. **C-06A**: platform nhận trùng batch GL; loại theo `gl_batch_id` và checksum. **C-11**: Core thật sự trừ tiền hai lần; Core tự đảo vào hôm sau; platform phản ánh đủ cả posting lẫn bút toán đảo, không xóa gì. GL hạch toán trùng thật (C-06B) đưa vào backlog

## Danh mục kịch bản

| # | Lỗi | Tần suất | Loại | Kết quả mong đợi | Đơn vị đo |
|---|---|---|---|---|---|
| C-01A | Extract từ Core bị trùng (Core chỉ xử lý một lần) | 0,05% giao dịch | Trùng giao nhận | Phát hiện 100%, loại bản sao | Giao dịch |
| C-02 | Mobile events đến muộn 1–48 giờ | 2% sự kiện | Tình huống vận hành | Sự kiện đến muộn vẫn vào đúng ngày nghiệp vụ; báo cáo đã phát hành được restate theo D-33 | Sự kiện |
| C-03 | File NAPAS thiếu giao dịch hoặc lệch số tiền | 0,02% giao dịch liên ngân hàng | Lỗi dữ liệu | Phát hiện 100%, đưa vào hàng đợi ngoại lệ cho Operations; không tự sửa | Giao dịch |
| C-04 | NAPAS trả kết quả muộn, giao dịch `PENDING` qua đêm | 0,5% giao dịch liên ngân hàng | Tình huống vận hành | Xuất hiện trong danh sách treo REQ-03 khi quá 30 phút; tự hết khi có kết quả | Giao dịch |
| C-05 | GL thật sự không nhận được batch của một ngày | 1 lần/12 tháng | Lỗi nguồn, phục hồi được | Phát hiện qua manifest; script người vận hành phát lại batch vào GL (D-47); platform nạp lại; R1 về 0 | Batch |
| C-06A | Platform nhận trùng một batch GL | 1 lần/12 tháng | Trùng giao nhận | Phát hiện 100% qua `gl_batch_id` và checksum, loại batch trùng | Batch |
| C-07 | CRM đổi schema: thêm `email`, đổi tên `phone` → `mobile_phone` | Ngày 01/06/2026 | Thay đổi schema | Phát hiện ngay ở lần nạp đầu tiên theo data contract; pipeline dừng có kiểm soát hoặc ánh xạ cột mới | Sự kiện schema |
| C-08 | Hồ sơ khách hàng trùng trong CRM | 1,5% khách hàng | Lỗi dữ liệu | Khử trùng theo D-06; đo precision và recall riêng | Cặp hồ sơ |
| C-09 | Cập nhật CRM đến sai thứ tự (`updated_at` cũ hơn bản đã có) | 0,1% bản ghi cập nhật | Lỗi dữ liệu | Không ghi đè bản mới bằng bản cũ | Bản ghi cập nhật |
| C-10 | Mất vĩnh viễn Mobile events của 1 giờ, không có nguồn phát lại (manifest vẫn còn) | 1 lần/12 tháng | Lỗi **không** phục hồi được | Phát hiện qua manifest giờ; chỉ data product phụ thuộc Mobile events (REQ-09, phân tích kênh) mang nhãn `INCOMPLETE`; báo cáo tài chính không bị ảnh hưởng | Giờ dữ liệu |
| C-11 | Core thật sự trừ tiền hai lần cho một yêu cầu, tự đảo vào hôm sau | 0,01% giao dịch | Trùng thực thi | Phản ánh đủ posting gốc, posting trùng và bút toán đảo; số dư khớp ground truth; không xóa gì ở Silver | Giao dịch |

**Backlog:** C-06B (GL hạch toán trùng thật) theo D-46.

Nguyên tắc phục hồi: [recovery_spec.md](../quality/recovery_spec.md). Cách phát hiện thiếu dữ liệu: [completeness_spec.md](../quality/completeness_spec.md).
