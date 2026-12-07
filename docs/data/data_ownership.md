# Sở hữu dữ liệu và System of Record

> **Trạng thái:** Accepted (baseline rev 2)  
> **Nguồn migration:** proposal rev 2: mục 13.12 (bản sửa theo review v0.4), BR-10, D-06

**Owner** là hệ thống sinh ra dữ liệu. **System of Record (SoR)** là nguồn được tin khi các nguồn mâu thuẫn, xét theo từng thuộc tính.

| Hệ thống | Bảng / dataset | Grain: một dòng là | SoR cho |
|---|---|---|---|
| Mobile / Internet | `payment_requests`, `device_events` + manifest theo giờ | Một yêu cầu từ kênh; một sự kiện thiết bị | Sự kiện xác thực, thiết bị |
| Core (module giao dịch viên) | `payment_requests` kênh BRANCH | Một yêu cầu tại quầy | — |
| CRM | `customers`, `customer_contacts`, `customer_identity_documents` | Một hồ sơ; một phiên bản thông tin liên hệ; một giấy tờ tùy thân | Thông tin liên hệ, giấy tờ tùy thân |
| Core Banking | `accounts`, `account_status_history`, `td_contracts`, `kyc_restrictions` | Một tài khoản; một lần đổi trạng thái; một hợp đồng TD; một lần đổi hạn chế KYC | Số dư, trạng thái tài khoản, trạng thái hạn chế KYC |
| Core Banking | `transactions`, `transaction_status_events`, `account_postings`, `interest_accruals` | Một giao dịch gốc; một lần đổi trạng thái trên một trục (D-44); một biến động số dư; dự chi của một tài khoản trong một ngày | Giao dịch, posting |
| Core Banking | `napas_messages` | Một lệnh gửi hoặc nhận qua NAPAS, có số trace | Liên kết giao dịch ↔ NAPAS |
| Core Banking | `gl_interface_lines`, `gl_batch_manifest` | Một posting gửi sang GL; một batch | Chi tiết đứng sau số tổng của GL |
| General Ledger | `gl_batches`, `journal_headers`, `journal_lines` | Một batch đã nhận; một chứng từ; một dòng Nợ hoặc Có | Báo cáo kế toán |
| NAPAS (bên ngoài) | File đối soát: dòng giao dịch và dòng tổng phiên | Một giao dịch trong một phiên; một phiên quyết toán | Xác nhận bên ngoài. Bút toán EV16 tham chiếu mã phiên; hồ sơ quyết toán là file này, không phải bút toán |
| Data Platform | Khách hàng hợp nhất, fact, dimension | Theo mô hình phân tích | Không phải SoR; là kết quả hợp nhất |

## Quy tắc nguồn chuẩn

| Mã | Quy tắc | Hệ quả với dữ liệu |
|---|---|---|
| BR-10 | Core là nguồn chuẩn cho tài khoản và số dư; CRM là nguồn chuẩn cho thông tin liên hệ; GL là nguồn chuẩn cho báo cáo tài chính | Khi hai nguồn mâu thuẫn, biết phải lấy theo nguồn nào |

## Quy tắc "cùng một khách hàng" (D-06)

**D-06 — Quy tắc "cùng một khách hàng".** Khóa định danh là số CCCD 12 số (giả lập). Hồ sơ CRM cũ còn CMND 9 số thì khớp theo họ tên + ngày sinh + số điện thoại, đánh dấu `NEED_REVIEW`

*Lý do:* Từ 2025 tài khoản phải gắn CCCD gắn chip, nên dữ liệu cũ còn CMND là lỗi tự nhiên của ngân hàng thật
