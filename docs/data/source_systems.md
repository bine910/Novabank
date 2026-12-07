# Hệ thống nguồn

> **Trạng thái:** Accepted (baseline rev 2); mục "Target" là kiến trúc mục tiêu  
> **Nguồn migration:** proposal rev 2: mục 4, D-10, D-11, 13.4

## Nguồn trong MVP (D-10)

**D-10 — Hệ thống nguồn MVP.** Core Banking (DB quan hệ), CRM (DB quan hệ), GL (DB quan hệ, nhận batch sau EOD), file đối soát NAPAS (CSV, mỗi ngày làm việc một file), Mobile events (JSON Lines theo giờ), dữ liệu tham chiếu (lịch nghỉ, bảng lãi suất, biểu phí: CSV). Card và Loan để sau

## Định dạng ID và timezone theo nguồn (D-11)

**D-11 — ID và timezone.** Xem bảng bên dưới

| Nguồn | Khóa chính | Thời gian | Điểm "khó chịu" cố ý |
|---|---|---|---|
| CRM | `customer_code` dạng `KH` + 8 số | UTC, có timezone | Có hồ sơ trùng; một số hồ sơ cũ dùng CMND 9 số |
| Core Banking | `cif` 10 số; số tài khoản 13 số | Giờ Việt Nam, **không** lưu timezone | Một phần khách không có `customer_code` của CRM, phải khớp qua CCCD |
| GL | `journal_id` | Chỉ có `business_date`, không có giờ | Bút toán dự chi lãi chỉ có số tổng theo sản phẩm |
| File NAPAS | Số trace của NAPAS + mã giao dịch của NovaBank | Giờ Việt Nam | Ngày quyết toán khác ngày giao dịch |
| Mobile events | `event_id` UUID, `device_id` | Epoch milliseconds, UTC | Đến muộn, sai thứ tự |

## Target: danh sách hệ thống nguồn ban đầu

> Bảng dưới là thiết kế mục tiêu từ proposal ban đầu, có Loan, Card, SQL Server. **Không phải MVP.** Cột "Công nghệ giả định" thuộc D-15–D-25 (chưa chốt).

Thay vì tạo một file CSV chứa tất cả dữ liệu, dự án mô phỏng nhiều hệ thống độc lập như trong ngân hàng thật.

| Source System | Công nghệ giả định | Dữ liệu |
|---|---|---|
| Core Banking | PostgreSQL | Tài khoản, số dư, giao dịch |
| CRM | MySQL | Khách hàng, KYC |
| Loan Management | PostgreSQL | Khoản vay, lịch trả nợ |
| Card Management | SQL Server | Thẻ, ATM, POS |
| Mobile Banking | JSON Events | Clickstream, login, thiết bị |
| Payment Gateway | Kafka | Luồng giao dịch thanh toán |
| General Ledger | Relational DB | Bút toán kế toán |
| External Systems | REST API, CSV | Tỷ giá, dữ liệu tham chiếu |

Mỗi hệ thống có schema, primary key, quy tắc nghiệp vụ, tốc độ phát sinh và phương thức ingestion khác nhau.

Dự kiến viết một **Banking Data Simulator** bằng Python để tạo ra toàn bộ hệ sinh thái dữ liệu này.
