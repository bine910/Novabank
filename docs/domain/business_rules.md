# Business Rules (index)

> **Trạng thái:** Accepted (baseline rev 2)  
> **Nguồn migration:** proposal rev 2: mục 2.4

File này là **chỉ mục**. Nội dung đầy đủ của mỗi quy tắc nằm ở đúng một file, theo cột "Định nghĩa chính thức". Riêng BR-08 chưa có spec chuyên biệt nên được định nghĩa ngay tại đây.

| Mã | Tên | Định nghĩa chính thức | Ghi chú migration |
|---|---|---|---|
| BR-01 | Không cho thấu chi | [transaction_lifecycle.md](transaction_lifecycle.md) | Xung đột CF-01 |
| BR-02 | Không sửa, xóa giao dịch và bút toán đã ghi | [transaction_lifecycle.md](transaction_lifecycle.md) |  |
| BR-03 | Business date chốt lúc EOD | [eod_processing.md](eod_processing.md) |  |
| BR-04 | Chuyển đi qua NAPAS | [transaction_lifecycle.md](transaction_lifecycle.md) | Phần trạng thái đã bị D-44 thay |
| BR-05 | Lãi CASA | [product_rules.md](product_rules.md) |  |
| BR-06 | Thu phí quản lý, phí ngủ đông | [product_rules.md](product_rules.md) |  |
| BR-07 | request_id duy nhất | [transaction_lifecycle.md](transaction_lifecycle.md) |  |
| BR-08 | Xác thực sinh trắc học | Tại file này |  |
| BR-09 | Tài khoản ngủ đông | [product_rules.md](product_rules.md) |  |
| BR-10 | Nguồn chuẩn (SoR) | [data_ownership.md](../data/data_ownership.md) |  |
| BR-11 | Hạn chế theo KYC | [product_rules.md](product_rules.md) | Xung đột CF-01 |
| BR-12 | Lệnh liên ngân hàng từ 500 triệu | [transaction_lifecycle.md](transaction_lifecycle.md) | Dùng `PENDING` (trước D-44) |

Xung đột CF-xx: [backlog.md](../backlog.md).

## BR-08 — Xác thực sinh trắc học

| Mã | Quy tắc | Hệ quả với dữ liệu |
|---|---|---|
| BR-08 | Chuyển tiền online trên 10 triệu/lần, hoặc khi tổng trong ngày vượt 20 triệu, hoặc giao dịch đầu tiên trên thiết bị mới, phải xác thực sinh trắc học (Quyết định 2345/QĐ-NHNN; điều khoản xem references/regulatory_references.md) | Sinh `device_event` loại `BIOMETRIC_AUTH`; giao dịch lớn không có sự kiện này là dấu hiệu bất thường |

Dữ liệu phục vụ: REQ-09 ([business_requirements.md](../requirements/business_requirements.md)).
