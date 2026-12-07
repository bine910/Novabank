# NovaBank — End-to-End Enterprise Banking Data Platform

> **Project:** Data Engineering trong lĩnh vực Banking & Finance  
> **Loại dự án:** Mô phỏng nền tảng dữ liệu ngân hàng thương mại  
> **Trạng thái:** Project proposal — bản thiết kế ban đầu  
> **Lưu ý:** NovaBank, dữ liệu, quy mô, KPI và các kịch bản trong tài liệu đều là giả định phục vụ học tập. Các lựa chọn công nghệ chưa phải yêu cầu cố định.

## Mục lục

1. [Bối cảnh doanh nghiệp](#1-bối-cảnh-doanh-nghiệp-giả-định)
2. [Banking Domain](#2-hiểu-banking-domain-trước-khi-làm-data)
3. [Business Requirements](#3-đặt-bài-toán-business-thực-tế)
4. [Source Systems](#4-giả-lập-các-hệ-thống-nguồn-source-systems)
5. [Data Modeling](#5-thiết-kế-mô-hình-dữ-liệu-nghiệp-vụ)
6. [Ví dụ nghiệp vụ](#6-ví-dụ-về-cách-giả-lập-một-nghiệp-vụ)
7. [Data Architecture](#7-kiến-trúc-data-platform-dự-kiến)
8. [Data Simulator](#8-data-simulator-phải-có-tính-thực-tế)
9. [Data Products](#9-các-data-product-cuối-cùng)
10. [Roadmap](#10-roadmap-thực-hiện-toàn-bộ-project)
11. [Phạm vi project](#11-lựa-chọn-phạm-vi-project)
12. [Bước tiếp theo](#12-bước-tiếp-theo)

---

## Mục tiêu dự án

Xây dựng một project mô phỏng dự án Data Engineering thực tế tại ngân hàng, thay vì chỉ lấy dataset từ Kaggle, chạy ETL rồi đưa lên dashboard.

Dự án giả lập cả một doanh nghiệp, có nghiệp vụ ngân hàng, các phòng ban, hệ thống nguồn, dữ liệu phát sinh, yêu cầu kinh doanh và những vấn đề mà một Data Engineer thực sự phải giải quyết.

Quy trình tiếp cận:

```mermaid
flowchart TD
    A[Business Domain] --> B[Business Requirements]
    B --> C[Data Sources]
    C --> D[Data Modeling]
    D --> E[Data Architecture]
    E --> F[Data Pipeline]
    F --> G[Data Quality]
    G --> H[Data Serving]
```

## 1. Bối cảnh doanh nghiệp giả định

**NovaBank Vietnam** là một ngân hàng thương mại giả định đang chuyển đổi từ ngân hàng truyền thống sang ngân hàng số.

| Chỉ tiêu | Quy mô giả định |
|---|---:|
| Khách hàng | 2.000.000 |
| Chi nhánh | 120 |
| Tài khoản ngân hàng | 3.500.000 |
| Giao dịch mỗi ngày | 500.000 |
| Giao dịch mỗi năm | 182.500.000 |
| Dữ liệu lịch sử | 3 năm |

Các hệ thống dữ liệu được xây dựng ở những thời điểm khác nhau, sử dụng các công nghệ khác nhau và chưa có một nền tảng dữ liệu tập trung.

Bạn được tuyển vào đội **Data Platform Engineering** với nhiệm vụ xây dựng nền tảng dữ liệu phục vụ toàn bộ ngân hàng.

## 2. Hiểu Banking Domain trước khi làm Data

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

| Business Domain | Nghiệp vụ cần hiểu |
|---|---|
| Customer & KYC | Định danh, hồ sơ khách hàng, phân khúc khách hàng |
| Deposits | Tài khoản thanh toán, tiết kiệm, số dư, lãi tiền gửi |
| Payments | Chuyển khoản, ATM, POS, QR, thanh toán liên ngân hàng |
| Lending | Khoản vay, giải ngân, lãi suất, lịch trả nợ |
| Credit Risk | Nợ quá hạn, nợ xấu, khả năng trả nợ |
| Fraud & AML | Gian lận, giao dịch đáng ngờ, chống rửa tiền |
| Finance & Accounting | Sổ cái, hạch toán kép, doanh thu, chi phí |
| Treasury | Thanh khoản, ngoại hối, quản lý nguồn vốn |

Các domain có quan hệ với nhau, không phải những dataset độc lập.

Ví dụ, một khách hàng trả nợ khoản vay bằng tài khoản thanh toán sẽ đồng thời tạo ra hoặc liên kết dữ liệu trong Customer, Deposits, Payments, Lending và Accounting.

## 3. Đặt bài toán Business thực tế

Giả sử ban lãnh đạo NovaBank tổ chức một cuộc họp và đưa ra các yêu cầu sau:

| Stakeholder | Business Requirement |
|---|---|
| CEO | Theo dõi tình hình kinh doanh toàn ngân hàng |
| CFO | Đối soát giao dịch, doanh thu, chi phí và lợi nhuận |
| CRO | Theo dõi dư nợ, nợ quá hạn, tỷ lệ nợ xấu |
| Fraud Team | Phát hiện các giao dịch có dấu hiệu gian lận gần thời gian thực |
| Marketing | Phân tích hành vi và phân khúc khách hàng |
| Operations | Phát hiện giao dịch lỗi, trùng lặp hoặc chưa hoàn tất |
| Compliance | Truy xuất lịch sử giao dịch phục vụ kiểm toán |

Hiện tại, mỗi phòng ban tự trích xuất dữ liệu và làm báo cáo Excel. Điều này dẫn đến tình trạng số liệu giữa các phòng ban không khớp nhau.

### Problem statement

Xây dựng một **Enterprise Banking Data Platform**, cung cấp nguồn dữ liệu thống nhất, chính xác, có khả năng mở rộng và hỗ trợ cả Batch Processing lẫn Stream Processing.

## 4. Giả lập các hệ thống nguồn (Source Systems)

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

## 5. Thiết kế mô hình dữ liệu nghiệp vụ

### 5.1. Conceptual ERD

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

### 5.2. Các bảng dữ liệu dự kiến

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

## 6. Ví dụ về cách giả lập một nghiệp vụ

### 6.1. Chuyển khoản nội bộ (Internal Transfer)

Giả sử khách hàng A chuyển 2.000.000 VND cho khách hàng B trong cùng ngân hàng, không mất phí.

```mermaid
flowchart LR
    A["Tài khoản A<br/>Trước: 10.000.000 VND<br/>Sau: 8.000.000 VND"]
    B["Tài khoản B<br/>Trước: 5.000.000 VND<br/>Sau: 7.000.000 VND"]
    A -->|2.000.000 VND| B
```

| Tài khoản | Số dư trước (VND) | Thay đổi (VND) | Số dư sau (VND) |
|---|---:|---:|---:|
| A | 10.000.000 | -2.000.000 | 8.000.000 |
| B | 5.000.000 | +2.000.000 | 7.000.000 |
| **Tổng** | **15.000.000** | **0** | **15.000.000** |

### 6.2. Transaction event

Hệ thống sinh ra một giao dịch:

```json
{
  "transaction_id": "TXN000001",
  "transaction_type": "INTERNAL_TRANSFER",
  "from_account": "ACC001",
  "to_account": "ACC002",
  "amount": 2000000,
  "currency": "VND",
  "channel": "MOBILE_BANKING",
  "status": "SUCCESS",
  "event_time": "2026-12-01T08:30:00+07:00"
}
```

### 6.3. Double-entry Accounting

Đồng thời, hệ thống kế toán sinh ra hai dòng bút toán theo nguyên tắc hạch toán kép.

| Ledger Account | Debit (VND) | Credit (VND) |
|---|---:|---:|
| Tiền gửi khách hàng A | 2.000.000 | 0 |
| Tiền gửi khách hàng B | 0 | 2.000.000 |
| **Tổng** | **2.000.000** | **2.000.000** |

Vì tiền gửi khách hàng là khoản nợ phải trả (liability) của ngân hàng, Debit làm giảm nghĩa vụ đối với A, Credit làm tăng nghĩa vụ đối với B.

### 6.4. Trách nhiệm của Data Engineer

- Giao dịch không bị ghi nhận hai lần vào dữ liệu nghiệp vụ.
- Tổng Debit luôn bằng tổng Credit trong bút toán hoàn chỉnh, đối với ví dụ cùng đồng tiền này.
- Số dư tài khoản khớp với lịch sử hạch toán.
- Các giao dịch đến muộn vẫn được xử lý chính xác.
- Có thể replay pipeline mà không làm sai lệch số liệu tài chính.

Đây là điểm khác biệt giữa project ETL thông thường và Banking Data Engineering.

## 7. Kiến trúc Data Platform dự kiến

### 7.1. High-level Architecture

```mermaid
flowchart TD
    subgraph SRC[Source Systems]
        CBS[Core Banking]
        CRM[CRM]
        LMS[Loan Management]
        EVT[Payment and Mobile Events]
        GL[General Ledger]
        EXT[External Sources]
    end
    CRM --> B[Batch Ingestion: Airflow / Python]
    EXT --> B
    CBS --> C[CDC: Debezium / Kafka]
    LMS --> C
    GL --> C
    EVT --> K[Streaming Ingestion: Kafka]
    B --> BR[Bronze: Raw Data]
    C --> BR
    K --> BR
    BR --> SI[Silver: Clean and Conformed Data]
    SI --> GO[Gold: Business Data Models]
    GO --> SE[Serving Layer: ClickHouse / Trino]
    SE --> BI[BI and Reporting]
    SE --> RF[Risk and Fraud]
    SE --> DS[Data Science]
    GOV[Governance / Security / Lineage / Observability] -.-> BR
    GOV -.-> SI
    GOV -.-> GO
    GOV -.-> SE
```

| Layer | Vai trò |
|---|---|
| Bronze | Lưu dữ liệu nguồn, phục vụ truy vết và replay |
| Silver | Làm sạch, chuẩn hóa, hợp nhất và kiểm tra chất lượng dữ liệu |
| Gold | Mô hình dữ liệu nghiệp vụ, chỉ số và Data Mart |
| Serving | Cung cấp dữ liệu cho BI, Risk, Fraud và Data Science |
| Cross-cutting | Governance, Security, Lineage và Observability |

Đây là kiến trúc mục tiêu, chưa bắt buộc triển khai tất cả công nghệ ngay từ đầu. Luồng fraud gần thời gian thực sẽ cần thiết kế latency và xử lý streaming chi tiết trong giai đoạn sau.

### 7.2. Technology Stack đề xuất

| Thành phần | Công nghệ |
|---|---|
| Data Generator | Python, Faker, NumPy |
| Source Database | PostgreSQL, MySQL, SQL Server (mô phỏng hệ thống thẻ) |
| CDC | Debezium |
| Message Broker | Apache Kafka |
| Object Storage | MinIO |
| Lakehouse Table Format | Apache Iceberg |
| Data Processing | Apache Spark |
| Orchestration | Apache Airflow |
| Transformation | dbt |
| Query Engine | Trino |
| OLAP | ClickHouse |
| Data Quality | Great Expectations, dbt tests |
| Data Catalog | OpenMetadata |
| Visualization | Apache Superset |
| Infrastructure | Docker Compose, sau đó Kubernetes |
| CI/CD | GitHub Actions |

Ưu tiên công nghệ open-source khi có thể để triển khai trên máy cá nhân mà không phụ thuộc vào chi phí cloud. Công nghệ và tài nguyên triển khai cụ thể sẽ được lựa chọn ở giai đoạn thiết kế.

## 8. Data Simulator phải có tính thực tế

Simulator cần có trạng thái và quy tắc nghiệp vụ thay vì random các dòng dữ liệu độc lập.

| Nhóm mô phỏng | Nội dung |
|---|---|
| Temporal Patterns | Giờ cao điểm, ngày nhận lương, cuối tháng, ngày lễ |
| Customer Behavior | Thu nhập, độ tuổi, nghề nghiệp, thói quen chi tiêu |
| Data Anomalies | Duplicate, missing values, late events, schema changes |
| Risk Scenarios | Nợ quá hạn, gian lận, giao dịch đáng ngờ |

### Kịch bản sự cố production cần giả lập

- Message được gửi hoặc tiêu thụ trùng lặp.
- Database mất kết nối.
- Pipeline bị crash giữa chừng.
- Dữ liệu đến sai thứ tự hoặc đến muộn.
- Thay đổi schema của hệ thống nguồn.
- Báo cáo tài chính không cân bằng.

Các quy luật trên là giả định để xây dựng dữ liệu tổng hợp, chưa phải kết quả phân tích dữ liệu ngân hàng thực tế.

## 9. Các Data Product cuối cùng

Sau khi xây dựng nền tảng, cung cấp những Data Mart phục vụ từng phòng ban.

| Data Mart | Chỉ số nghiệp vụ (KPI) |
|---|---|
| Executive Mart | Total Assets, Total Deposits, Total Loans |
| Customer 360 | Customer Lifetime Value, Active Customers |
| Transaction Mart | Transaction Volume, Success Rate, Transaction Value |
| Credit Risk Mart | DPD, Outstanding Balance, NPL Ratio |
| Finance Mart | Net Interest Income, Fee Income, Operating Expense |
| Fraud Mart | Suspicious Transactions, Alert Rate |
| Operations Mart | Failed Transactions, Reconciliation Gap |

### 9.1. Executive Dashboard — Mock data

| KPI | Giá trị minh họa | Thay đổi YoY |
|---|---:|---:|
| Tổng tiền gửi | 85.200 tỷ VND | +8,2% |
| Tổng dư nợ | 68.400 tỷ VND | +6,4% |
| Tỷ lệ nợ xấu (NPL) | 1,82% | — |
| Giao dịch thành công | 99,72% | — |

### 9.2. Khối lượng giao dịch theo tháng

| Tháng | Triệu giao dịch |
|---|---:|
| T1 | 12,2 |
| T2 | 11,8 |
| T3 | 13,4 |
| T4 | 14,1 |
| T5 | 14,6 |
| T6 | 15,2 |
| T7 | 15,4 |
| T8 | 15,1 |
| T9 | 15,8 |
| T10 | 16,2 |
| T11 | 17,1 |
| T12 | 19,2 |

```mermaid
xychart-beta
    title "Khoi luong giao dich theo thang (mock data)"
    x-axis [T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12]
    y-axis "Trieu giao dich" 0 --> 20
    bar [12.2, 11.8, 13.4, 14.1, 14.6, 15.2, 15.4, 15.1, 15.8, 16.2, 17.1, 19.2]
```

### 9.3. Cơ cấu giao dịch theo kênh

| Kênh | Tỷ trọng |
|---|---:|
| Mobile Banking | 55% |
| Internet Banking | 20% |
| POS | 12% |
| ATM | 8% |
| Chi nhánh | 5% |

```mermaid
pie showData
    title Co cau giao dich theo kenh
    "Mobile Banking" : 55
    "Internet Banking" : 20
    "POS" : 12
    "ATM" : 8
    "Chi nhanh" : 5
```

> Các KPI và chuỗi số liệu dashboard chỉ để minh họa, chưa được sinh từ simulator hay đối soát với quy mô giao dịch trung bình ở phần 1. Công thức KPI, kỳ báo cáo và nguồn dữ liệu sẽ được thống nhất trong Phase 1.

## 10. Roadmap thực hiện toàn bộ project

| Phase | Tên giai đoạn | Nội dung |
|---|---|---|
| 0 | Business Domain Analysis | Cách ngân hàng vận hành, dòng tiền, sản phẩm tài chính, kế toán ngân hàng, vòng đời giao dịch |
| 1 | Business Requirements | Stakeholder, business use case, KPI, SLA, yêu cầu phi chức năng |
| 2 | Operational Data Modeling | ERD, OLTP schema, Data Dictionary, Business Rules, Data Contract |
| 3 | Synthetic Data Generation | Banking Simulator, historical data, real-time events, kịch bản lỗi |
| 4 | Data Ingestion | Full Load, Incremental Load, CDC, Batch, Streaming |
| 5 | Data Lakehouse | Bronze, Silver, Gold, partitioning, schema evolution, compaction |
| 6 | Analytical Data Modeling | Star Schema, Fact, Dimension, SCD Type 2, Snapshot Fact, Transaction Fact |
| 7 | Data Quality & Reconciliation | Kiểm thử dữ liệu, đối soát tài chính, idempotency, late-arriving data |
| 8 | Data Serving | Data Mart, OLAP, Dashboard, near-real-time analytics |
| 9 | Production Engineering | Monitoring, Alerting, CI/CD, Data Lineage, bảo mật PII, disaster recovery, performance testing |

## 11. Lựa chọn phạm vi project

### Option A — Retail Banking Data Platform

Tập trung vào ngân hàng bán lẻ: khách hàng, tài khoản, tiền gửi, chuyển khoản, thẻ, khoản vay và báo cáo kinh doanh.

**Kiến thức DE:** Batch, CDC, Streaming, Data Warehouse và Lakehouse.

### Option B — Credit Risk & Lending Platform

Tập trung vào hồ sơ vay, giải ngân, lịch trả nợ, nợ quá hạn, credit scoring và quản trị rủi ro.

**Kiến thức DE:** Temporal Modeling, Snapshot Fact, dữ liệu lịch sử, Feature Engineering.

### Option C — Real-time Payment & Fraud Platform

Tập trung vào giao dịch tốc độ cao, phát hiện bất thường và xử lý dữ liệu thời gian thực.

**Kiến thức DE:** Kafka, Flink, Stateful Processing, Windowing, Event Time, Exactly-once Processing.

### Phạm vi đề xuất

Chọn **Option A** làm project tổng thể, sau đó tích hợp B và C dưới dạng các sub-project, hình thành một hệ sinh thái dữ liệu thống nhất.

```mermaid
flowchart TD
    N[NovaBank Data Platform]
    N --> A[Retail Banking - Core Platform]
    A --> B[Credit Risk and Lending]
    A --> C[Real-time Payment and Fraud]
```

Các quyết định về quy mô ngân hàng, công nghệ và kiến trúc mới là đề xuất ban đầu. Không cần sinh hàng trăm triệu bản ghi ngay; simulator có thể có nhiều mức scale để phù hợp với cấu hình máy.

## 12. Bước tiếp theo

Bắt đầu với **Phase 0 — Banking Business Domain Analysis**, chưa viết code, chưa dựng Kafka hay Airflow.

### Phân vai trong dự án

| Vai trò | Người đảm nhiệm |
|---|---|
| Business Analyst | ChatGPT |
| Banking Domain Expert (mô phỏng) | ChatGPT |
| Stakeholder (mô phỏng) | ChatGPT |
| Data Architect | ChatGPT và người thực hiện cùng thiết kế |
| Data Engineer | Người thực hiện project |

### Nội dung cần tìm hiểu đầu tiên

- [ ] Ngân hàng kiếm tiền như thế nào?
- [ ] Dòng tiền trong ngân hàng đi đâu?
- [ ] Tại sao tiền gửi khách hàng là liability của ngân hàng?
- [ ] Tại sao khoản vay là asset của ngân hàng?
- [ ] Giao dịch được hạch toán như thế nào?
- [ ] Những dữ liệu nào cần tồn tại để mô tả đúng nghiệp vụ và tại sao?

Mục tiêu cuối cùng là khi đi phỏng vấn Data Engineer trong lĩnh vực Banking & Finance, người thực hiện không chỉ giải thích được pipeline chạy như thế nào, mà còn giải thích được **tại sao pipeline đó phải tồn tại và nó đang giải quyết vấn đề kinh doanh gì**.

---

*Document status: Initial project proposal. Business rules, data contracts, KPI definitions, SLA và kiến trúc triển khai chi tiết sẽ được phát triển trong các phase tiếp theo.*
