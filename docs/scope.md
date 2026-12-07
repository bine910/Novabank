# Phạm vi

> **Trạng thái:** Accepted (baseline rev 2)  
> **Nguồn migration:** proposal rev 2: mục 1.2, 2.1, 11; D-03, D-04, D-05, D-28

## Phạm vi theo domain

Bảng domain kèm phiên bản (MVP, v1.5, v2, v3) nằm ở [banking_overview.md](domain/banking_overview.md).

## Quyết định phạm vi MVP

**D-03 — Đồng tiền, VAT.** Chỉ VND. Phí chưa tính VAT trong MVP; thêm VAT ở v1.5

*Lý do:* Biểu phí ngân hàng thường ghi "chưa gồm VAT", nên mở rộng sau là tự nhiên

**D-04 — Phạm vi MVP.** product_rules.md, bổ sung kênh chuyển thường cho lệnh từ 500 triệu (BR-12) và trạng thái KYC (BR-11)

*Lý do:* Hai quy định đang áp dụng thật, tạo ra giao dịch treo qua cuối tuần và giao dịch bị chặn

**D-05 — Lịch mô phỏng.** 01/12/2025 – 30/11/2026. Lịch nghỉ lễ lấy từ thông báo chính thức, lưu thành dữ liệu tham chiếu `holidays`. Tết Bính Ngọ: nghỉ 14/02 – 22/02/2026

*Lý do:* Bao trọn: chốt sổ cuối năm 31/12/2025, Tết, 30/4–1/5, 2/9, và hai lần đổi lãi suất năm 2026

**D-28 — Quan hệ với fraud-detection.** Không liên quan

## Giả định vận hành thuộc phạm vi

| Hạng mục | Giả định |
|---|---|
| Giai đoạn mô phỏng | 01/12/2025 – 30/11/2026 (12 tháng) |
| Đồng tiền | Chỉ VND trong MVP |
| Kênh giao dịch | Mobile Banking, Internet Banking, quầy giao dịch. ATM/POS thuộc v1.5 |

## Ngoài phạm vi MVP

Thẻ, ATM, POS (v1.5); khoản vay (v2); ngoại tệ; cho vay doanh nghiệp; Treasury. Danh mục sản phẩm trong phạm vi: [product_rules.md](domain/product_rules.md).

## Lựa chọn phạm vi project

#### Option A — Retail Banking Data Platform

Tập trung vào ngân hàng bán lẻ: khách hàng, tài khoản, tiền gửi, chuyển khoản, thẻ, khoản vay và báo cáo kinh doanh.

**Kiến thức DE:** Batch, CDC, Streaming, Data Warehouse và Lakehouse.

#### Option B — Credit Risk & Lending Platform

Tập trung vào hồ sơ vay, giải ngân, lịch trả nợ, nợ quá hạn, credit scoring và quản trị rủi ro.

**Kiến thức DE:** Temporal Modeling, Snapshot Fact, dữ liệu lịch sử, Feature Engineering.

#### Option C — Real-time Payment & Fraud Platform

Tập trung vào giao dịch tốc độ cao, phát hiện bất thường và xử lý dữ liệu thời gian thực.

**Kiến thức DE:** Kafka, Flink, Stateful Processing, Windowing, Event Time, Exactly-once Processing.

#### Phạm vi đề xuất

Chọn **Option A** làm project tổng thể, sau đó tích hợp B và C dưới dạng các sub-project, hình thành một hệ sinh thái dữ liệu thống nhất.

```mermaid
flowchart TD
    N[NovaBank Data Platform]
    N --> A[Retail Banking - Core Platform]
    A --> B[Credit Risk and Lending]
    A --> C[Real-time Payment and Fraud]
```

Các quyết định về quy mô ngân hàng, công nghệ và kiến trúc mới là đề xuất ban đầu. Không cần sinh hàng trăm triệu bản ghi ngay; simulator có thể có nhiều mức scale để phù hợp với cấu hình máy.
