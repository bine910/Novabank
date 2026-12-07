# ERD khái niệm

> **Trạng thái:** **Target / conceptual**: chưa phải schema MVP  
> **Nguồn migration:** proposal rev 2: mục 5

> ERD và bảng số bản ghi dưới đây có `loans`, `cards`, `exchange_rates`, `device_events` ở quy mô đầy đủ. Đây là mô hình mục tiêu. Operational ERD cho MVP sẽ thiết kế ở Phase 2 (Bình thiết kế, AI phản biện).

#### 5.1. Conceptual ERD

Đây là ERD khái niệm ban đầu, chưa phải mô hình OLTP hay Data Warehouse hoàn chỉnh.

```mermaid
erDiagram
    CUSTOMERS ||--o{ ACCOUNTS : owns
    CUSTOMERS ||--o{ LOANS : borrows
    ACCOUNTS o|--o{ TRANSACTIONS : source
    ACCOUNTS o|--o{ TRANSACTIONS : destination
    ACCOUNTS ||--o{ CARDS : links
    LOANS ||--o{ REPAYMENTS : receives
    TRANSACTIONS ||--o{ LEDGER_ENTRIES : generates

    CUSTOMERS {
        string customer_id PK
    }
    ACCOUNTS {
        string account_id PK
        string customer_id FK
    }
    LOANS {
        string loan_id PK
        string customer_id FK
    }
    TRANSACTIONS {
        string transaction_id PK
        string from_account FK
        string to_account FK
    }
    CARDS {
        string card_id PK
        string account_id FK
    }
    REPAYMENTS {
        string repayment_id PK
        string loan_id FK
    }
    LEDGER_ENTRIES {
        string entry_id PK
        string transaction_id FK
    }
```

> Quan hệ được đơn giản hóa ở mức khái niệm. Mô hình chi tiết sẽ bổ sung journal, chủ sở hữu tài khoản, các quan hệ trung gian và các bút toán không phát sinh trực tiếp từ giao dịch thanh toán.

#### 5.2. Các bảng dữ liệu dự kiến

| Table | Số bản ghi giả định |
|---|---:|
| `customers` | 2.000.000 |
| `customer_kyc` | 2.000.000+ |
| `branches` | 120 |
| `accounts` | 3.500.000 |
| `account_balance_daily` | Phát sinh hằng ngày |
| `transactions` | 500.000/ngày |
| `cards` | 1.500.000 |
| `loans` | 400.000 |
| `loan_repayment_schedule` | Hàng triệu |
| `loan_repayments` | Hàng triệu |
| `ledger_accounts` | 5.000 |
| `ledger_entries` | Hàng triệu/ngày tùy nghiệp vụ |
| `exchange_rates` | Phát sinh hằng ngày |
| `device_events` | Hàng triệu/ngày |

Điều quan trọng là dữ liệu phải có tính nhất quán về nghiệp vụ, không chỉ random các bản ghi bằng thư viện Faker.
