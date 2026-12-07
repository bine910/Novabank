# KPI Dictionary

> **Trạng thái:** Accepted (baseline rev 2)  
> **Nguồn migration:** proposal rev 2: mục 3.1; D-37 (đã sửa ở 13.15); D-44 (câu về KPI)

| KPI | Công thức | Nguồn chuẩn | Ghi chú |
|---|---|---|---|
| Tổng tiền gửi khách hàng | Số dư TK 4210 + 4220 cuối business date | GL | Lãi dự chi chưa trả nằm ở 4910, báo cáo riêng |
| Tỷ lệ CASA | Tiền gửi không kỳ hạn / Tổng tiền gửi khách hàng | GL | CASA là nguồn vốn rẻ nên tỷ lệ càng cao càng tốt |
| Khách hàng active | Khách có ít nhất 1 giao dịch chủ động thành công trong 30 ngày gần nhất | Core | Đếm theo khách hàng đã khử trùng, không theo hồ sơ CRM |
| Tỷ lệ thành công kỹ thuật | Thành công / (Thành công + thất bại do hệ thống hoặc NAPAS) | Core | Đo chất lượng hệ thống; loại trừ thất bại do phía khách (không đủ số dư, sai thông tin, bị chặn KYC). Chi tiết mẫu số: D-37 |
| Tỷ lệ thành công tổng thể | Thành công / mọi giao dịch đã tới trạng thái cuối | Core | Đo trải nghiệm khách hàng; `PENDING` chưa tính |
| Chênh lệch đối soát | Tổng số dư tiền gửi theo Core − theo GL, cùng business date | Core và GL | Mục tiêu bằng 0; khác 0 thì truy vết theo REQ-01: batch hoặc nhóm tài khoản GL, các posting liên quan, giao dịch cụ thể khi đủ bằng chứng (D-32) |
| Chi phí lãi tiền gửi | Tổng lãi dự chi trong kỳ (không phải số lãi đã trả) | GL | Theo nguyên tắc kế toán dồn tích |
| Thu phí dịch vụ | Tổng phí thu thành công trong kỳ, trừ phí đã hoàn | GL | |
| Tỷ lệ khách ngủ đông | Khách `INACTIVE` / khách còn ít nhất 1 tài khoản chưa đóng | Core | Trạng thái khách hàng theo D-36 |

## Grain, trạng thái và kỳ báo cáo (D-37, D-44)

**D-37 — Sửa KPI.** Thay "Tỷ lệ giao dịch thành công" bằng 2 KPI ở bảng trên. Mẫu số chỉ gồm giao dịch đã tới trạng thái cuối trong business date; `PENDING` chưa tính. Giao dịch `REVERSED` do NAPAS hoặc hệ thống tính là thất bại kỹ thuật. KPI ngủ đông chỉ xét khách còn ít nhất 1 tài khoản chưa đóng

> Sửa đổi đã duyệt (proposal rev 2, mục 13.15): Grain và kỳ báo cáo theo D-44

**Quy tắc hiện hành từ D-44:** KPI tính theo **giao dịch gốc** (không theo từng lần thử), vào `business_date` lúc khởi tạo; giao dịch bị đảo về sau thì restate ngày gốc theo D-33.

Trạng thái giao dịch: [transaction_lifecycle.md](../domain/transaction_lifecycle.md). Định nghĩa "giao dịch chủ động": [product_rules.md](../domain/product_rules.md).

> Ghi chú KPI "Chênh lệch đối soát" được đồng bộ với giới hạn bằng chứng của REQ-01 và D-32 (13.15). Nguyên văn cũ: "khác 0 thì phải truy ra từng giao dịch".
