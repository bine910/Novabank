# Roadmap

> **Trạng thái:** Accepted (baseline rev 2); mục "Vertical slice" là **Proposed**  
> **Nguồn migration:** proposal rev 2: mục 10, D-27; handoff mục 12

**D-27 — Vị trí so với roadmap.** Side project, chạy song song roadmap 6 tháng

## Các phase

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

## Vertical slice sau migration (Proposed, chờ Bình duyệt)

Đề xuất từ handoff mục 12. Chưa phải quyết định chính thức.

```mermaid
flowchart TD
    A[Documentation migration] --> B[Accounting and transaction specs]
    B --> C[Reconciliation draft and review]
    C --> D[Minimal operational schema and data contracts]
    D --> E[First vertical slice: internal transfer and R1]
    E --> F[Expand simulator XS]
    F --> G[Choose DE technology stack]
    G --> H[Simulator S and MVP pipeline]
```

Lát cắt đầu tiên: khởi tạo ngân hàng (EV00) → mở tài khoản (EV01, EV02) → nạp tiền (EV03) → chuyển nội bộ (EV05) → GL interface → GL → đối soát R1.

**Điều kiện bắt đầu code lát cắt đầu tiên** (handoff mục 12):

- [ ] Phạm vi và business rules của luồng đã rõ.
- [ ] Opening balance hợp lệ.
- [ ] Bút toán EV liên quan chính xác và cân bằng.
- [ ] State transitions liên quan đã xác định.
- [ ] Source ownership rõ ràng.
- [ ] Schema tối thiểu và khóa liên kết.
- [ ] Kết quả mong đợi cụ thể.
- [ ] Acceptance test có thể thực thi.
