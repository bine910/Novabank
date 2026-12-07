# Tổng quan banking domain

> **Trạng thái:** Accepted (baseline rev 2)  
> **Nguồn migration:** proposal rev 2: mục 2 (phần mở đầu)

Nếu không hiểu nghiệp vụ, Data Engineer có thể xây dựng pipeline đúng về kỹ thuật nhưng sai hoàn toàn về ý nghĩa tài chính.

```mermaid
flowchart TD
    N[NovaBank]
    N --> C[Customer & KYC]
    N --> D[Deposits]
    N --> P[Payments]
    N --> L[Lending]
    N --> R[Credit Risk]
    N --> A[Fraud & AML]
    N --> F[Finance & Accounting]
    N --> T[Treasury]
```

| Business Domain | Nghiệp vụ cần hiểu | Phạm vi |
|---|---|---|
| Customer & KYC | Định danh, hồ sơ khách hàng, phân khúc | MVP |
| Deposits | Tài khoản thanh toán, tiền gửi có kỳ hạn, số dư, lãi tiền gửi | MVP |
| Payments | Chuyển khoản nội bộ, liên ngân hàng (NAPAS), thanh toán hóa đơn | MVP |
| Payments — Thẻ | Thẻ ghi nợ, ATM, POS | v1.5 |
| Finance & Accounting | Sổ cái, hạch toán kép, thu phí, chi phí lãi | MVP |
| Lending | Khoản vay, giải ngân, lãi suất, lịch trả nợ | v2 |
| Credit Risk | Nợ quá hạn, phân loại nợ, nợ xấu | v2 |
| Fraud & AML | Gian lận, giao dịch đáng ngờ, chống rửa tiền | v3 |
| Treasury | Thanh khoản, ngoại hối, nguồn vốn | Ngoài phạm vi |

Các domain có quan hệ với nhau, không phải những dataset độc lập. Ví dụ, một khách hàng trả nợ khoản vay bằng tài khoản thanh toán sẽ đồng thời tạo ra hoặc liên kết dữ liệu trong Customer, Deposits, Payments, Lending và Accounting.
