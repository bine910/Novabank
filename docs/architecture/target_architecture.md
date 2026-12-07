# Kiến trúc mục tiêu

> **Trạng thái:** **Target**. Mọi công nghệ ở đây là **ứng viên**, D-15–D-25 còn mở  
> **Nguồn migration:** proposal rev 2: mục 7, 13.6

> Lựa chọn công nghệ (D-15–D-25) do Bình quyết, ghi thành ADR trong `architecture/adr/` khi chốt. Danh sách điểm quyết định: [decision_register.md](../decisions/decision_register.md).

#### 7.1. High-level Architecture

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

#### 7.2. Technology Stack đề xuất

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
