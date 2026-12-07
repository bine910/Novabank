# NovaBank — Consolidated Technical & Business Review

> **Project:** End-to-End Enterprise Banking Data Platform  
> **Baseline hiện tại:** Project Proposal v0.4-draft (836 dòng)  
> **Phạm vi:** Review v0.3, phản hồi năm phản biện và review phiên bản mới nhất v0.4-draft.  
> **Trạng thái:** Tài liệu nhận xét độc lập; không sửa proposal, không tự chốt các quyết định mới.

## Cách sử dụng tài liệu

- **Phần A:** Review v0.4-draft mới nhất, dùng làm căn cứ cho các bước tiếp theo.
- **Phần B:** Review v0.3 nguyên bản, giữ lại để theo dõi lịch sử thay đổi. Khi có mâu thuẫn, ưu tiên Phần A; không áp dụng lại các đề xuất cũ đã bị thay thế.
- Các mức ưu tiên P0/P1, số điểm và quyết định D-43–D-53 là đề xuất của reviewer, chưa phải quyết định chính thức.
- Review đánh giá tính nhất quán nội bộ, nghiệp vụ và khả năng thiết kế kỹ thuật. Chưa kiểm chứng độc lập căn cứ pháp lý hoặc dữ liệu thị trường; chưa chạy simulator hay benchmark.

---

# Phần A — Review mới nhất: NovaBank v0.4-draft

## A1. Đánh giá tổng quan

Bản v0.4-draft tiến bộ đáng kể so với v0.3. Cách xử lý GL Interface, Batch Manifest, Source System Ownership và phân loại khả năng phục hồi dữ liệu tốt hơn các đề xuất ban đầu của reviewer. Tài liệu đang hình thành Business Specification thay vì chỉ mô tả ý tưởng project.

**Điểm tổng thể đề xuất: 9,1/10 ở cấp độ Project Proposal**, so với 8,5/10 của v0.3. Đây là nhận định chủ quan, không phải điểm hoàn thành triển khai hay trung bình số học.

| Tiêu chí | v0.3 | v0.4-draft |
|---|---:|---:|
| Banking Domain | 9,0 | 9,3 |
| Financial & Accounting Logic | 7,5 | 9,0 |
| Business Requirements | 9,0 | 9,2 |
| Data Modeling | 6,0 | 7,5 |
| Data Simulator Design | 9,0 | 9,5 |
| Data Quality & Recovery | 9,0 | 9,5 |
| Data Architecture | 7,0 | 7,0 |
| Scope Management | 9,0 | 9,2 |

**Kết luận:** Giữ cả năm cải tiến của người thực hiện. Chưa cần mở rộng phạm vi business hoặc chốt công nghệ. Hoàn thiện đặc tả nghiệp vụ có thể chuyển trực tiếp thành code và test trước khi thiết kế schema chi tiết.

## A2. Phản hồi năm ý kiến đối với review v0.3

### A2.1. Opening Balance và tài khoản 1900 — Đồng ý

**Tham chiếu:** v0.4 mục 2.3, D-30, D-39, D-42.

Reviewer đồng ý rằng bảng minh họa cũ với 900 tỷ tiền gửi tại NHNN trên tổng tài sản 1.000 tỷ không phù hợp mục tiêu mô phỏng cơ cấu ngân hàng bán lẻ. Nó cân về kế toán nhưng quá đơn giản về kinh tế. Tài khoản giả định `1900 — Tài sản ngoài phạm vi MVP` là lựa chọn phù hợp hơn để đại diện cho tài sản cho vay, đầu tư chưa mô phỏng chi tiết.

Ví dụ mới (chỉ minh họa, đơn vị tỷ VND):

| Tài sản | Số dư | Nợ phải trả và vốn chủ sở hữu | Số dư |
|---|---:|---|---:|
| 1010 — Tiền mặt | 50 | 4210 — CASA | 200 |
| 1110 — Tiền gửi NHNN | 100 | 4220 — TD | 590 |
| 1900 — Tài sản ngoài MVP | 850 | 4910 — Lãi phải trả | 10 |
| | | Equity | 200 |
| **Tổng** | **1.000** | **Tổng** | **1.000** |

Tỷ lệ minh họa không phải cơ cấu chuẩn của ngân hàng thật, chưa hiệu chỉnh theo scale S và chưa thay thế Opening Balance chính thức.

**Rủi ro mới: Liquidity Constraint.** Nếu khách liên tục rút tiền mặt hoặc chuyển tiền liên ngân hàng, tài khoản thanh khoản có thể âm dù mọi tài khoản khách hàng không âm và bảng cân đối vẫn cân. Không cần mở rộng Treasury, chỉ cần quy định giới hạn thanh khoản và cách sinh dòng tiền hợp lý.

| Tài khoản | Ràng buộc đề xuất |
|---|---|
| 1010 | Không âm (theo quỹ/chi nhánh nếu có phân cấp) |
| 1110 | Không âm trong giả định không có thấu chi liên ngân hàng |
| 1900 | Cố định hoặc thay đổi theo quy tắc được chốt, không dùng để tự động bù chênh lệch |
| 4210, 4220 | Số dư từng tài khoản khách hàng không âm |
| 5010 | Cho phép số dư theo hai chiều; xác định quy ước dấu rõ ràng |

Do 1900 không sinh thu nhập cho vay/đầu tư trong MVP, chỉ gọi kết quả thu nhập trừ chi phí được mô phỏng là **kết quả kinh doanh trong phạm vi MVP**, không phải lợi nhuận toàn ngân hàng.

### A2.2. Source System Ownership — Đồng ý, cần bổ sung

**Tham chiếu:** D-10, D-31, D-32, mục 13.12.

Cần gán owner cho từng bảng trước khi viết Data Contract. Đồng ý `payment_requests` thuộc kênh Mobile/Internet; Core sở hữu giao dịch, posting và GL interface; GL sở hữu bút toán chính thức.

| Source system | Dataset/bảng | Ghi chú |
|---|---|---|
| Mobile / Internet | `payment_requests`, `device_events` | Request và telemetry của kênh |
| CRM | `customers`, `customer_kyc`, `customer_history` | Cần xác định authority của từng thuộc tính KYC |
| Core Banking | `accounts`, `transactions`, `transaction_status_events`, `account_postings`, `interest_accruals` | Nghiệp vụ và số dư khách hàng |
| Core Banking | `gl_interface_lines`, `gl_batch_manifest` | Chi tiết và control metadata gửi GL |
| GL | `gl_batches`, `journal_headers`, `journal_lines`, `settlements` (đề xuất) | Hạch toán chính thức và hồ sơ quyết toán nội bộ |
| NAPAS | File đối soát, settlement details | Nguồn bên ngoài; không nhất thiết là bảng DB |
| Data Platform | Conformed Customer, analytical facts/dimensions | Dữ liệu hợp nhất và phân tích, không phải hệ thống thực thi nghiệp vụ |

Ba điểm còn thiếu:

1. Request tại quầy: thêm Branch Banking Channel hoặc quy định Core tạo request tại quầy; xác định namespace của `request_id` giữa các kênh.
2. D-31 đề cập settlement nhưng mục 13.12 mới có EV16. Cần xác định grain, owner và key của `settlements` và `settlement_items` (hoặc mô hình tương đương); EV16 chỉ là bút toán quyết toán, không thay hồ sơ quyết toán.
3. Phân biệt Source System Owner và System of Record (SoR). Ví dụ, CRM là nguồn chuẩn thông tin liên hệ; Core là nguồn chuẩn số dư; GL là nguồn chuẩn báo cáo kế toán; NAPAS là nguồn xác nhận đối soát bên ngoài; Conformed Customer là kết quả hợp nhất ở Data Platform.

```mermaid
flowchart TD
    CH[Mobile / Internet / Branch] --> CORE[Core Banking]
    CRM[CRM] --> CORE
    CORE -->|GL interface + manifest| GL[General Ledger]
    NAPAS[NAPAS files] --> GL
    CH --> DP[Data Platform]
    CRM --> DP
    CORE --> DP
    GL --> DP
    NAPAS --> DP
```

Sơ đồ chỉ mô tả ranh giới logic đề xuất; không quy định giao thức tích hợp thực tế.

### A2.3. GL Interface và Batch Manifest — Giải pháp tốt hơn review cũ

**Tham chiếu:** D-32, REQ-01, mục 13.12.

Đồng ý GL không cần lưu toàn bộ posting chi tiết từng tài khoản khách hàng. Core giữ GL Interface Lines có khóa gộp, manifest; GL lưu journal tổng hợp và `gl_batch_id`. Data Platform có thể truy vết từ GL về nhóm posting tại Core.

Tuy nhiên, số dòng và tổng Nợ/Có chưa đủ bảo đảm tính toàn vẹn. Ví dụ hai dòng Nợ đúng là 100.000 và 200.000 VND; dữ liệu sai là 150.000 và 150.000 VND. Tổng tiền và số dòng vẫn giống nhau.

Đề xuất manifest:

```yaml
gl_batch_manifest:
  batch_id:
  business_date:
  schema_version:
  source_detail_count:
  expected_gl_line_count:
  total_debit:
  total_credit:
  detail_checksum:
  expected_gl_checksum:
  aggregation_rule_version:
  created_at:
```

- Checksum trên tập dữ liệu được chuẩn hóa và sắp xếp ổn định.
- Tách checksum chi tiết với checksum GL tổng hợp; không so trực tiếp hai checksum của hai tập khác nhau.
- Chốt `aggregation_key`: GL account, branch, product, business date và các chiều cần thiết.
- Tổng Nợ/Có phải kiểm tra theo các nhóm cần đối soát, không chỉ toàn batch.

```mermaid
flowchart TD
    A[Core posting details] --> B[GL interface lines]
    B --> C[Aggregation rules]
    B --> M[Batch manifest]
    C --> G[GL aggregated journals]
    M --> R[Reconciliation engine]
    G --> R
    B --> R
    R --> X[Exceptions and drill-down]
```

**Giới hạn REQ-01:** nếu GL chỉ lưu tổng bị sai, interface xác định được tập posting đóng góp và nhóm bị ảnh hưởng, nhưng không luôn xác định duy nhất posting gây lỗi. Nên sửa câu hỏi thành: truy được batch/nhóm bị lệch và posting liên quan; xác định giao dịch cụ thể khi bằng chứng đủ. Checksum không thể tự tìm nguyên nhân hay bảo đảm dữ liệu nguồn vốn đã đúng.

### A2.4. C-05 phục hồi được; thêm C-10 — Đồng ý

**Tham chiếu:** C-05, C-10, D-40, mục 13.8 và 13.13.

| Kịch bản | Phát hiện | Phục hồi | Kết quả |
|---|---|---|---|
| C-01 — Duplicate | Có | Có nếu chỉ trùng delivery | Loại trùng bản sao |
| C-03 — NAPAS mismatch | Có | Phụ thuộc nguồn sửa | Exception |
| C-05 — Missing GL batch | Có qua manifest | Core interface replay | Reconcile lại |
| C-06 — Duplicate GL batch | Có | Theo loại lỗi | Dedup hoặc reversal nguồn |
| C-07 — Schema change | Có | Có điều kiện | Dừng có kiểm soát hoặc adapt |
| C-10 — Lost Mobile events | Có nếu có control metadata | Không | INCOMPLETE |

Giữ nguyên nguyên tắc **Ground truth không bao giờ là nguồn phục hồi**.

C-10 cần hai bổ sung để thành test khả thi:

**A. Cơ chế phát hiện mất dữ liệu.** Một giờ không có event chưa chắc bị mất. Source cung cấp control manifest/heartbeat độc lập liệt kê partition mong đợi, số dòng, checksum và xác nhận cả giờ có 0 event. C-10 làm mất payload nhưng vẫn giữ control metadata để pipeline phát hiện. Không dùng danh mục chaos trong ground truth làm input pipeline.

```text
mobile_events/
└── date=2026-05-15/
    ├── hour=09/events.jsonl
    ├── hour=10/events.jsonl  # missing, không thể replay
    ├── hour=11/events.jsonl
    └── daily_manifest.json
```

**B. Phạm vi ảnh hưởng.** Không đánh dấu toàn bộ Data Platform là INCOMPLETE nếu chỉ Mobile events bị mất.

| Data product | Ảnh hưởng |
|---|---|
| Finance Reconciliation | Không trực tiếp ảnh hưởng nếu Core/GL đầy đủ |
| Deposit Balance | Không trực tiếp ảnh hưởng |
| Core Transaction Volume | Không ảnh hưởng nếu Core đầy đủ |
| Device Activity Report | INCOMPLETE |
| Biometric Authentication Audit | INCOMPLETE |
| Mobile Channel Analytics | INCOMPLETE nếu phụ thuộc phần event bị mất |

Có thể bổ sung một yêu cầu nhỏ `REQ-09 — Mobile Authentication Audit` hoặc data quality report phục vụ Compliance, để C-10 có đầu ra kiểm thử cụ thể trong MVP. Đây là đề xuất, không bắt buộc mở thêm domain Fraud.

### A2.5. Hai processing engine và dbt adapter — Đồng ý

**Tham chiếu:** mục 7, D-15–D-25 (chưa chốt).

Silver chạy DuckDB và Gold chạy PostgreSQL sẽ cần chuyển dữ liệu qua ranh giới engine, điều phối job, kiểm soát tính nhất quán, retry và schema mapping. Nếu cả hai tầng dùng dbt transformation trực tiếp thì cần adapter/target phù hợp cho mỗi engine. Không bắt buộc dùng dbt ở cả hai tầng; có thể dùng Python hoặc SQL độc lập.

Reviewer hiện nghiêng về một transformation engine chính cho cả Silver và Gold trong MVP.

| Tiêu chí | PostgreSQL | DuckDB | Spark + Iceberg |
|---|---|---|---|
| Độ phức tạp | Thấp | Thấp | Cao |
| Batch SQL | Tốt | Rất tốt | Rất tốt |
| Incremental modeling | Tốt | Tốt | Tốt |
| Concurrent BI serving | Tốt | Hạn chế hơn | Cần thiết kế thêm |
| Distributed processing | Không phải thế mạnh | Không phải thế mạnh | Tốt |
| Giá trị học tập | Warehouse, indexing, SQL | Columnar analytics | Lakehouse, distributed compute |

Kiến trúc ứng viên đơn giản, chưa phải quyết định cuối cùng:

```mermaid
flowchart TD
    S[Core / CRM / GL / CSV / JSON] --> I[Python + Airflow]
    I --> B[Bronze - Raw Parquet / Object Storage]
    B --> L[Load into Warehouse]
    L --> W[PostgreSQL - Silver and Gold / dbt]
    W --> O[BI / Reconciliation / Audit]
```

Chốt D-15–D-25 sau Data Model, workload, tài nguyên máy và mục tiêu học tập. Không coi bảng so sánh trên là benchmark thực nghiệm.

## A3. Các vấn đề mới phát hiện trong v0.4-draft

### A3.1. Tách Transaction, Posting và Settlement state machine — P0

**Tham chiếu:** BR-04, D-31, D-37, REQ-03.

D-31 tốt hơn bản cũ, nhưng vẫn gộp `POSTED`, `SUCCESS`, `SETTLED` vào một chuỗi trạng thái. Giao dịch có thể thành công đối với khách hàng nhưng chưa quyết toán giữa hai ngân hàng.

Đề xuất ba trục trạng thái logic riêng, có ràng buộc liên trục (không phải các trạng thái được phép kết hợp tùy ý):

| Trục | Trạng thái ứng viên |
|---|---|
| Transaction status | RECEIVED, PROCESSING, SUCCESS, REJECTED, FAILED |
| Posting status | NOT_POSTED, POSTED, REVERSED |
| Settlement status | NOT_APPLICABLE, PENDING, PROCESSING, SETTLED, FAILED |

```json
{
  "transaction_id": "TXN000001",
  "transaction_status": "SUCCESS",
  "posting_status": "POSTED",
  "settlement_status": "PENDING"
}
```

Khi quyết toán xong, không cần thay đổi kết quả thành công của giao dịch khách hàng. Cần đặc tả các transition, thời điểm phát sinh posting/reversal, terminal status, retry và những tổ hợp trạng thái hợp lệ.

KPI D-37 phải map thống nhất giao dịch nội bộ `COMPLETED` và giao dịch liên ngân hàng `SUCCESS`, không đợi `SETTLED` mới tính thành công với khách hàng. REQ-03 cần phân biệt pending kết quả thanh toán với pending settlement hợp lệ. Chốt grain là giao dịch gốc hay attempt, kỳ báo cáo theo ngày khởi tạo hay ngày kết thúc, cách restate khi reversal phát sinh, loại trừ các event hệ thống.

### A3.2. Duplicate delivery khác duplicate execution — P0

**Tham chiếu:** BR-02, BR-07, C-01, C-06, D-40.

| Trường hợp | Cách xử lý đúng |
|---|---|
| C-01A: Core xử lý một lần, extract/delivery trùng | Dedup bản sao trong platform, không thay đổi nguồn |
| C-01B: Core thật sự xử lý hai lần, tiền bị trừ hai lần | Nguồn thực hiện reversal theo nghiệp vụ; platform phản ánh đầy đủ cả posting và reversal |
| C-06A: Platform nhận GL batch trùng | Dedup theo khóa batch và nội dung |
| C-06B: GL thực sự hạch toán batch hai lần | Phát hiện, cảnh báo và sửa bằng quy trình GL; không xóa bút toán nguồn ở Silver |

MVP có thể chỉ triển khai C-01A và C-06A, đưa các lỗi thực thi tài chính vào backlog, hoặc chủ động mô phỏng source-side reversal. Cần ghi rõ lựa chọn, vì v0.4 đang mô tả C-06 là GL nạp trùng batch, có thể được hiểu là hạch toán trùng thực sự.

### A3.3. Business Event Catalog chưa bao phủ hết quy tắc mới — P0

**Tham chiếu:** mục 2.5, D-34, D-35, D-36.

Cách làm tròn dự chi lũy kế ở D-34 rất tốt:

```text
interest_posted(D) = floor(accrued_total(D)) - floor(accrued_total(D-1))
```

Ví dụ số dư 20 triệu VND, lãi suất 0,1%/năm, giữ nguyên 7 ngày:

| Ngày | Lãi lũy kế (xấp xỉ VND) | Hạch toán ngày (VND) |
|---:|---:|---:|
| 1 | 54,794521 | 54 |
| 2 | 109,589041 | 55 |
| 3 | 164,383562 | 55 |
| 4 | 219,178082 | 55 |
| 5 | 273,972603 | 54 |
| 6 | 328,767123 | 55 |
| 7 | 383,561644 | 55 |
| **Tổng** | **383,561644** | **383** |

Ví dụ tính theo công thức lý tưởng, chưa áp dụng một quy tắc làm tròn trung gian cụ thể ở scale 6. Khi code phải chốt precision/rounding của phép chia và phần lũy kế.

Các event/subtype còn thiếu hoặc chưa rõ:

| Event ứng viên | Nội dung |
|---|---|
| TD_INTEREST_ACCRUAL | Dự chi lãi TD hằng ngày |
| TD_RENEWAL | Tái tục sổ tiết kiệm |
| INTEREST_ACCRUAL_REVERSAL | Đảo dự chi khi tất toán trước hạn |
| BILLER_SETTLEMENT | Quyết toán đơn vị thu hộ hóa đơn |
| ACCOUNT_REACTIVATION | Kích hoạt tài khoản ngủ đông |
| ACCOUNT_CLOSURE | Đóng tài khoản |
| KYC_STATUS_CHANGE | Thay đổi trạng thái KYC |

Nếu không có BILLER_SETTLEMENT, TK 4590 có thể tăng liên tục mà không thanh toán. Không nhất thiết mỗi event phải có một bảng riêng; có thể dùng subtype với đặc tả rõ ràng.

Hoàn thiện bút toán EV00, EV03–EV16, EV19 và event bổ sung trước khi thiết kế posting schema. Giữ các bài tập kế toán cho người thực hiện, review này không tự điền thay.

### A3.4. EOD Execution Order — P0

**Tham chiếu:** D-01, D-33, D-34, D-35, D-42.

Cần chốt thứ tự job và căn cứ số dư, không chỉ chốt giờ EOD 23:00. Trình tự ứng viên:

1. Đóng tập giao dịch thuộc business date D, xác định cutoff.
2. Kiểm tra các posting đã phát sinh.
3. Tính dự chi theo số dư làm căn cứ của từng sản phẩm.
4. Chạy scheduled events: trả lãi, đáo hạn, tái tục, phí, kết chuyển theo lịch đã chốt.
5. Cập nhật trạng thái tài khoản.
6. Sinh balance snapshot sau nghiệp vụ cuối ngày.
7. Sinh GL interface và batch manifest.
8. Kiểm tra bất biến và lưu checkpoint.

```mermaid
flowchart TD
    A[Close business date D] --> B[Validate postings]
    B --> C[Accrue interest]
    C --> E[Scheduled events]
    E --> F[Account status]
    F --> G[Balance snapshots]
    G --> H[GL interface and manifest]
    H --> I[Validation and checkpoint]
```

Trình tự trên cần làm rõ riêng các trường hợp tính ngày đầu, bỏ ngày cuối; TD đáo hạn; CASA trả lãi cuối tháng; phí ngày 1. Không dùng snapshot sau trả lãi làm căn cứ tính lại lãi của cùng ngày nếu không có quy tắc rõ ràng.

Đặc biệt, các posting do EOD sinh cho ngày D phải có logical business date D dù job thực thi sau 23:00. D-33 cần nêu ngoại lệ đối với posting EOD có ngày hạch toán được chỉ định; tránh chuyển dự chi ngày D sang D+1.

### A3.5. Opening P&L và kết chuyển cuối năm — P1

**Tham chiếu:** EV00, EV19, D-30, D-39, D-42.

Nếu EV19 kết chuyển cả năm 2025, Opening Balance ngày 30/11/2025 cần có thu nhập và chi phí lũy kế tháng 1–11, ngoài lợi nhuận chưa phân phối các kỳ trước. Nếu khởi tạo các tài khoản P&L bằng 0, EV19 chỉ phản ánh kết quả tháng 12 trong mô phỏng. Cả hai lựa chọn đều khả thi nhưng cần ghi rõ phạm vi, không gọi kết quả tháng 12 là kết quả cả năm.

### A3.6. Source-side recovery và pipeline recovery — P0

**Tham chiếu:** C-05, C-06, D-40.

Nếu GL thực sự chưa nhận batch, Core/integration job hoặc source operator phải gửi lại batch. Nếu GL đã đúng nhưng Data Platform thiếu dữ liệu, chỉ cần re-ingest. Hai tình huống cần tách riêng trong Chaos Scenarios và Recovery Specification.

```mermaid
flowchart LR
    C[Core GL Interface] -->|Authorized source replay| G[General Ledger]
    C --> P[Data Platform]
    G --> P
    P --> R[Detect / Re-ingest / Reconcile]
```

Data Platform không trực tiếp sửa bút toán ở Core/GL. Trong simulator có thể có source recovery script riêng, mô phỏng operator được cấp quyền, độc lập với pipeline ingestion read-only. Ground truth chỉ dùng để đánh giá.

## A4. Decision Log đề xuất bổ sung

Các mã sau là đề xuất của reviewer, **chưa chốt**; có thể gộp vào D-30–D-42 nếu muốn tránh Decision Log phình to.

| ID | Decision | Priority | Deliverable / tiêu chí chốt |
|---|---|---|---|
| D-43 | Opening Balance & Liquidity Constraints | P0 | Bảng cân đối, liquidity guardrails, scope kết quả tài chính |
| D-44 | Transaction, Posting, Settlement State Machines | P0 | Transition matrix, trạng thái terminal, cross-state constraints |
| D-45 | EOD Execution Order | P0 | Thứ tự job, ngày hạch toán EOD, các edge case |
| D-46 | Source System Ownership & System of Record | P0 | Owner, grain, keys, authority theo thuộc tính |
| D-47 | GL Interface Aggregation & Manifest Integrity | P1 | Aggregation key, control totals, checksum và version |
| D-48 | Source Recovery & Pipeline Recovery Boundary | P0 | Recovery actor, replay, re-ingestion, quyền truy cập |
| D-49 | Data Product Completeness & Dependency | P1 | Expected partitions, dependency map, INCOMPLETE semantics |
| D-50 | Duplicate Delivery & Duplicate Execution | P0 | C-01/C-06 subtype, dedup hoặc reversal |
| D-51 | Business Event Catalog | P0 | Event đầy đủ, trigger, posting rules, source owner |
| D-52 | Opening P&L & Year-end Closing | P1 | Chốt phạm vi P&L và bút toán kết chuyển |
| D-53 | KPI Grain, Status Mapping & Reporting Period | P1 | Mẫu số, ngày báo cáo, trạng thái và restatement |

P0: ảnh hưởng trực tiếp đến tính đúng đắn nghiệp vụ, simulator hoặc schema. P1: hoàn thiện trong đặc tả chi tiết tương ứng, trước khi thực hiện tính năng phụ thuộc.

## A5. Mức độ sẵn sàng triển khai

| Hạng mục | Trạng thái |
|---|---|
| Business Context | Đủ tốt |
| MVP Scope | Có thể giữ nguyên |
| Product Rules | Gần hoàn thiện |
| Accounting Specification | Thiếu bút toán EV00–EV19 và event bổ sung |
| Transaction Lifecycle | Cần tách trục trạng thái |
| Reconciliation Specification | Đã có nền tảng tốt |
| Source Data Ownership | Cần bổ sung bảng và authority |
| Data Quality & Recovery | Gần hoàn thiện; cần chốt loại duplicate, C-10 và recovery boundary |
| Operational ERD | Chưa thiết kế chi tiết |
| Data Contract | Chưa thực hiện |
| Technology Stack | Chưa chốt |

Các mục 4–12 vẫn phần lớn giữ nội dung v0.3, trong đó có Target Architecture, ERD Loan/Card, dashboard NPL và tỷ trọng ATM/POS. Bản v0.4-draft đã nêu rõ phạm vi cập nhật tập trung vào nghiệp vụ và Decision Log; đây là nợ đồng bộ tài liệu, không phải lý do thiết kế lại dự án. Cần phân biệt MVP với Target Model khi chuyển Phase 1–2.

## A6. Đề xuất tổ chức tài liệu

Proposal đã dài hơn 830 dòng. Nên tách đặc tả chi tiết khỏi master proposal và chỉ giữ Decision Log hoặc liên kết ADR ở một nơi có thẩm quyền.

```text
NovaBank/
├── README.md
└── docs/
    ├── project_proposal.md
    ├── domain/
    │   ├── banking_overview.md
    │   ├── chart_of_accounts.md
    │   ├── accounting_spec.md
    │   ├── product_rules.md
    │   ├── transaction_lifecycle.md
    │   ├── eod_processing.md
    │   └── reconciliation_spec.md
    ├── requirements/
    │   ├── business_requirements.md
    │   ├── kpi_dictionary.md
    │   └── definition_of_done.md
    ├── data/
    │   ├── source_systems.md
    │   ├── data_ownership.md
    │   ├── operational_erd.md
    │   └── contracts/
    ├── simulator/
    │   ├── simulation_spec.md
    │   ├── opening_balance.md
    │   ├── ground_truth.md
    │   └── chaos_scenarios.md
    ├── architecture/
    │   └── adr/
    └── reviews/
        ├── review_v0.3.md
        └── review_v0.4.md
```

Cấu trúc trên là đề xuất tổ chức documentation, chưa phải cấu trúc repo đã chốt.

## A7. Kết luận và công việc tiếp theo

Giữ ranh giới giữa bốn thành phần:

| Thành phần | Trách nhiệm |
|---|---|
| Banking System | Thực thi nghiệp vụ và quản lý tiền |
| Data Platform | Thu thập, chuẩn hóa, lưu trữ và cung cấp dữ liệu |
| Reconciliation | Kiểm tra nhất quán, truy vết và phát hiện chênh lệch |
| Ground Truth | Kiểm chứng simulator và pipeline, không phục hồi dữ liệu |

Không cần tạo thêm v0.5 chỉ để mở rộng danh sách business rules. Ưu tiên kết thúc Phase 0 với các đặc tả có thể chuyển thành code/test.

- [ ] `accounting_spec.md`: Opening Balance, Chart of Accounts, bút toán EV00–EV19, event còn thiếu, dự chi, EOD, liquidity và bất biến tài chính.
- [ ] `transaction_lifecycle.md`: request, transaction, posting, settlement, status mapping, retry/reversal và source owner.
- [ ] `reconciliation_spec.md`: R1/R2/R3, GL interface, manifest, drill-down, exception handling, recovery boundaries và completeness.
- [ ] Đồng bộ KPI Dictionary, Data Quality/DoD và phạm vi MVP với ba đặc tả.
- [ ] Thiết kế Operational ERD và Data Contract sau khi các rule phụ thuộc đã chốt.
- [ ] Chọn tech stack sau khi xác định workload; không bắt buộc triển khai Kafka/Spark trong MVP.

**Giới hạn review:** Chưa xác minh độc lập các văn bản tại mục 13.11. Các lựa chọn 1900, trạng thái, số liệu ví dụ, manifest và decision mới là thiết kế cho NovaBank giả định. Cần thống nhất với người thực hiện trước khi đưa vào baseline chính thức.

---

# Phần B — Review v0.3 (lịch sử, nguyên bản)

> **Lưu ý:** Nội dung sau được giữ nguyên từ review v0.3 để theo dõi sự thay đổi. Một số đề xuất đã được sửa hoặc thay thế ở Phần A, đặc biệt bảng cân đối đầu kỳ, quyền sở hữu dữ liệu, GL interface, khả năng phục hồi C-05 và kiến trúc hai engine. Không sử dụng phần lịch sử như đặc tả hiện hành.

# NovaBank — Project Review v0.3

> **Dự án:** NovaBank — End-to-End Enterprise Banking Data Platform  
> **Tài liệu được review:** Project Proposal v0.3 (764 dòng), tập trung cập nhật mục 1–3 và Decision Log mục 13.  
> **Góc nhìn review:** Business Analysis, Banking Domain, Data Architecture, Data Engineering.  
> **Mục đích:** Đánh giá proposal, chỉ ra các rủi ro và xác định những việc cần hoàn thiện trước khi triển khai MVP.  
> **Trạng thái:** Đề xuất review, chưa thay thế các quyết định đã chốt của dự án.

---

## Mục lục

1. [Đánh giá tổng quan](#1-đánh-giá-tổng-quan)
2. [Những điểm mạnh](#2-những-điểm-mạnh)
3. [Các vấn đề cần sửa trước khi code](#3-các-vấn-đề-cần-sửa-trước-khi-code)
4. [Các điểm chưa nhất quán](#4-các-điểm-chưa-nhất-quán)
5. [Đánh giá quy mô dữ liệu](#5-đánh-giá-quy-mô-dữ-liệu)
6. [Đề xuất kiến trúc và technology stack](#6-đề-xuất-kiến-trúc-và-technology-stack)
7. [Điều chỉnh Definition of Done](#7-điều-chỉnh-definition-of-done)
8. [Giá trị học tập của project](#8-giá-trị-học-tập-của-project)
9. [Roadmap hoàn thiện v0.4](#9-roadmap-hoàn-thiện-v04)
10. [Kết luận](#10-kết-luận)

---

## 1. Đánh giá tổng quan

**Điểm tổng thể: 8,5/10 ở cấp độ Project Proposal.**

Bản v0.3 tiến bộ rõ rệt so với proposal ban đầu. Dự án đã chuyển từ định hướng xây dựng một hệ sinh thái công nghệ sang **Business-driven Data Engineering**: xuất phát từ vấn đề doanh nghiệp, nghiệp vụ, yêu cầu dữ liệu, sau đó mới lựa chọn công nghệ.

| Tiêu chí | Điểm / 10 | Nhận xét |
|---|---:|---|
| Business Domain | 9 | Có sản phẩm, quy tắc, sự kiện nghiệp vụ, phạm vi phiên bản |
| Business Requirements | 9 | Câu hỏi cụ thể, stakeholder, hạn và liên kết pain point |
| Tính thực tế của bài toán | 8,5 | Có EOD, đối soát, dữ liệu đa nguồn và các sự cố |
| Data Simulator Design | 9 | Stateful, ground truth, seed, chaos injection |
| Financial & Accounting Logic | 7,5 | Cần hoàn thiện hạch toán, số dư đầu kỳ, vòng đời giao dịch |
| Data Modeling | 6 | ERD vẫn chủ yếu ở mức khái niệm của bản cũ |
| Data Architecture | 7 | Có kiến trúc mục tiêu nhưng chưa có thiết kế MVP riêng |
| Data Quality & Testing | 9 | Có tiêu chí đo được, cần phân biệt phát hiện và phục hồi |
| Scope Management | 9 | MVP và các phiên bản mở rộng tương đối rõ |
| Giá trị học tập và Portfolio | 9,5 | Có khả năng thể hiện năng lực DE gắn với domain |

Điểm số là đánh giá chuyên môn chủ quan về proposal, không phải kết quả kiểm thử hệ thống. Điểm tổng thể là nhận định tổng hợp, không phải trung bình số học của các tiêu chí.

**Nhận định:** Không cần xây dựng lại bài toán. Nên tiếp tục v0.3, hoàn thiện nghiệp vụ và data contracts trước khi dựng hạ tầng.

## 2. Những điểm mạnh

### 2.1. Phạm vi MVP hợp lý

| Phiên bản | Phạm vi |
|---|---|
| MVP | Customer, KYC, CASA, TD, Payments, General Ledger, Reconciliation |
| v1.5 | Thẻ, ATM, POS, VAT |
| v2 | Lending, Credit Risk, DPD, NPL |
| v3 | Real-time Fraud & AML, streaming |

MVP giải quyết REQ-01 đến REQ-06 bằng batch hằng ngày và một job mỗi giờ cho REQ-03. Không nên đưa Kafka hay Spark vào chỉ vì xuất hiện phổ biến trong JD Data Engineer.

### 2.2. Pain Points gắn với Business Requirements

| Pain Point | Requirement | Giá trị mang lại |
|---|---|---|
| P1 — Số tiền gửi không khớp | REQ-01, REQ-04 | Thống nhất và đối soát số liệu |
| P2 — Đối soát NAPAS thủ công | REQ-03 | Giảm thao tác thủ công, phát hiện giao dịch treo |
| P3 — Hồ sơ khách hàng trùng | REQ-04, REQ-05 | Customer Single View |
| P4 — Truy vết kiểm toán chậm | REQ-06 | Auditability |
| P6 — Không biết hiệu quả sản phẩm | REQ-02 | Phân tích chi phí lãi và thu phí |
| P5 — Phát hiện gian lận chậm | REQ-08 (v3) | Cảnh báo gần thời gian thực |

Điểm mạnh là đã trả lời được câu hỏi: **Tại sao pipeline này cần tồn tại?**

Khi trình bày project, việc giải thích pipeline giúp đối soát số dư Core Banking với GL, phát hiện sai lệch và cung cấp báo cáo trước 07:00 có giá trị hơn chỉ liệt kê PostgreSQL, Kafka, Spark và Data Warehouse.

### 2.3. Ground Truth, Chaos Injection và tính tái lập

Các quyết định D-09, D-13 và D-14 rất đáng giữ lại. Simulator sinh dữ liệu đúng theo nghiệp vụ, có trạng thái và seed; dữ liệu quan sát được bị chèn lỗi có chủ đích; pipeline không được đọc ground truth, chỉ bộ kiểm thử được phép sử dụng.

```mermaid
flowchart TD
    S[Stateful Banking Simulator: Seed + Business Rules]
    S --> T[Ground Truth]
    S --> C[Chaos Injection]
    C --> R[Source Systems]
    R --> P[Data Pipeline: Bronze / Silver / Gold]
    T --> V[Automated Validation]
    P --> V
    V --> E[Expected vs Actual]
```

Đây là cơ chế để chứng minh dữ liệu đúng, đánh giá deduplication, late-arriving data, schema evolution, replay, idempotency và khả năng phục hồi thay vì chỉ kiểm tra dashboard bằng mắt.

### 2.4. Decision Log và traceability

Các mã P-xx, BR-xx, EV-xx, REQ-xx, D-xx và C-xx giúp truy ngược từ test hoặc data product về business rule và yêu cầu ban đầu.

Chuỗi traceability mong muốn:

```mermaid
flowchart LR
    P[Pain Point] --> R[Requirement]
    R --> B[Business Rule]
    B --> E[Business Event]
    E --> M[Data Model / Pipeline]
    M --> T[Data Quality Test]
    T --> K[KPI / Data Product]
```

Definition of Done (D-26) là một cải tiến tốt, mặc dù một số tiêu chí cần sửa để phù hợp khả năng quan sát và phục hồi dữ liệu.

## 3. Các vấn đề cần sửa trước khi code

### 3.1. Opening Balance và trạng thái khởi tạo ngân hàng

**Mức độ: P0 — nghiêm trọng.**  
**Liên quan:** Mục 1.2, 2.3, REQ-06, D-08, D-13, D-26.

NovaBank đã hoạt động trước 01/12/2025, nhưng tài liệu chưa quy định trạng thái tại thời điểm bắt đầu mô phỏng.

Cần xác định:

- Số dư CASA và TD đầu kỳ của từng tài khoản.
- Các sổ TD đang hoạt động, ngày mở và ngày đáo hạn.
- Tiền mặt tại quỹ và tiền gửi tại NHNN.
- Các giao dịch đang chờ kết quả hoặc quyết toán, nếu có.
- Lãi đã dự chi từ kỳ trước và lịch sử hoạt động cần cho Dormant/Active.
- Vốn chủ sở hữu và các tài khoản GL cần thiết để cân đối đầu kỳ.

Đề xuất bổ sung business event `INITIALIZE_BANK_STATE` hoặc một quy trình tạo opening balances có hạch toán cân bằng.

Ví dụ bảng cân đối khởi tạo đơn giản, chỉ để minh họa (tỷ VND):

| Tài sản | Giá trị | Nợ phải trả + Vốn chủ sở hữu | Giá trị |
|---|---:|---|---:|
| Tiền gửi tại NHNN | 900 | CASA | 200 |
| Tiền mặt | 100 | TD | 600 |
| | | Vốn chủ sở hữu | 200 |
| **Tổng** | **1.000** | **Tổng** | **1.000** |

`Assets = Liabilities + Equity`

Ví dụ trên không phải cơ cấu tài sản thực tế của ngân hàng hay số liệu đã chốt cho simulator. Cần scale nhất quán khi triển khai.

Công thức kiểm tra số dư:

$$
B_t = B_0 + \sum_{i=1}^{n} \Delta B_i
$$

Trong đó B0 là số dư đầu kỳ, ΔBi là biến động số dư có dấu theo loại tài khoản và bút toán. Nếu opening balance được thể hiện bằng posting khởi tạo thì không cộng nó lần thứ hai.

**Rủi ro nếu bỏ qua:** REQ-06 không thể tái dựng số dư chính xác từ lịch sử trong kỳ; bảng cân đối và số dư kiểm thử có thể sai từ ngày đầu tiên.

### 3.2. Phân biệt Transaction, Posting và Settlement

**Mức độ: P0 — nghiêm trọng.**  
**Liên quan:** BR-02, BR-04, BR-07, BR-12, EV05–EV08, EV16.

BR-02 yêu cầu giao dịch đã hạch toán không được sửa/xóa và bảng transaction chỉ INSERT. BR-04 lại mô tả trạng thái thay đổi từ `PENDING` sang `SUCCESS` hoặc `FAILED`, sau đó có thể đảo bút toán.

Cần tách lịch sử trạng thái giao dịch khỏi dữ liệu hạch toán bất biến; bảng trạng thái hiện hành có thể được suy ra từ lịch sử event. Giao dịch đảo cần tham chiếu giao dịch gốc, không sửa bút toán cũ.

```mermaid
flowchart TD
    A[Transaction Request] --> B[Validation and Authorization]
    B -->|Rejected| F[Failed Request]
    B -->|Accepted| C[Accounting Posting]
    C --> D[Payment Processing]
    D -->|Success| E[Settlement]
    D -->|Failure after posting| R[Reversal Posting]
```

Sơ đồ là ví dụ của cơ chế chuyển tiền giả định tại NovaBank; không phải quy trình chung bắt buộc cho mọi giao dịch ngân hàng.

| Bảng đề xuất | Grain — Một dòng đại diện cho |
|---|---|
| `payment_requests` | Một yêu cầu giao dịch |
| `transactions` | Một giao dịch nghiệp vụ |
| `transaction_status_events` | Một lần thay đổi trạng thái |
| `account_postings` | Một biến động số dư tài khoản |
| `journal_headers` | Một chứng từ hạch toán |
| `journal_lines` | Một dòng Debit hoặc Credit |
| `settlements` | Một khoản hoặc nhóm khoản quyết toán |
| `settlement_items` | Một giao dịch trong đợt quyết toán |

Cần định nghĩa trạng thái hợp lệ, điều kiện chuyển trạng thái, thời điểm posting, quan hệ với request_id và reversal_of, cách xử lý retry, và phân biệt thất bại trước hạch toán với thất bại sau hạch toán.

**Rủi ro nếu bỏ qua:** ghi nhận tiền hai lần, mất lịch sử giao dịch, không phân biệt giao dịch thành công với quyết toán thành công.

### 3.3. Phân biệt các loại đối soát

**Mức độ: P0 — nghiêm trọng.**  
**Liên quan:** P1, P2, REQ-01, REQ-03, BR-05, BR-10, D-10.

Nên coi **Reconciliation Engine** là data product trung tâm của MVP.

```mermaid
flowchart LR
    C[Core Banking] <-->|R1: Financial Reconciliation| G[General Ledger]
    C <-->|R2: Transaction Reconciliation| N[NAPAS]
    G <-->|R3: Settlement Reconciliation| N
```

| Loại đối soát | Kiểm tra |
|---|---|
| R1 — Core ↔ GL | Số dư và bút toán cùng business date có khớp không? |
| R2 — Core ↔ NAPAS | Giao dịch có ở cả hai bên, cùng số tiền và trạng thái phù hợp không? |
| R3 — GL ↔ NAPAS | Số tiền quyết toán và số dư trung gian có khớp không? |

Giao dịch NAPAS chưa quyết toán không nhất thiết gây lệch tiền gửi Core–GL nếu hai hệ thống đã hạch toán đúng. Cần tách chênh lệch hợp lệ do timing với chênh lệch do lỗi.

GL chỉ nhận bút toán dự chi tổng hợp theo sản phẩm, trong khi REQ-01 yêu cầu tìm ra giao dịch gây lệch. Thiếu dữ liệu liên kết thì không thể luôn xác định được từng giao dịch từ một số tổng.

Đề xuất bổ sung:

- `gl_batch_id` và metadata của batch: business date, số dòng, control totals, trạng thái nhận.
- `source_posting_id` và mapping từ các posting chi tiết sang bút toán tổng hợp GL.
- Khóa liên kết giữa transaction, trace NAPAS và settlement item.
- Quy tắc xử lý mismatch, missing record, duplicate, timing difference, replay và exception.

Không được dùng ground truth làm nguồn phục hồi cho pipeline; cần nguồn nghiệp vụ hoặc cơ chế re-ingestion/replay hợp lệ.

### 3.4. Mô hình thời gian chưa đầy đủ

**Mức độ đề xuất: P1 — cao; cần chốt trước thiết kế schema.**  
**Liên quan:** D-01, D-11, BR-03, REQ-06, C-02, C-09.

| Trường thời gian | Ý nghĩa |
|---|---|
| `event_time` | Thời điểm nghiệp vụ xảy ra |
| `posting_time` | Thời điểm hạch toán vào tài khoản |
| `business_date` | Ngày hạch toán |
| `settlement_date` | Ngày quyết toán |
| `source_updated_at` | Thời điểm hệ thống nguồn cập nhật |
| `ingested_at` | Thời điểm Data Platform nhận dữ liệu |
| `processed_at` | Thời điểm pipeline xử lý |

Ví dụ độc lập, ngoài giai đoạn mô phỏng hiện tại:

| Thời điểm | Ý nghĩa |
|---|---|
| Thứ Sáu 04/12/2026, 23:30 | Khách chuyển khoản (`event_time`) |
| 05/12/2026, 00:02 | Data Platform nhận sự kiện (`ingested_at`) |
| 05/12/2026 | Business date theo quy tắc EOD 23:00 giả định |
| Thứ Hai 07/12/2026 | Settlement date giả định, nếu đủ điều kiện quyết toán ngày làm việc kế tiếp |

Cần định nghĩa rõ khoảng thời gian thuộc một business date (bao gồm ranh giới đúng 23:00), timezone gốc và timezone chuẩn, chính sách late data và restatement của báo cáo.

REQ-06 cần phân biệt:

- Số dư nghiệp vụ thực tế tại thời điểm T, xét cả dữ liệu được bổ sung sau đó.
- Số dư mà hệ thống biết tại thời điểm T, chưa xét dữ liệu đến sau T.

Đây là bài toán Point-in-Time Query. Bitemporal Data Modeling có thể dùng nếu cả hai cách truy vấn là yêu cầu, nhưng không nhất thiết triển khai toàn bộ trong MVP.

### 3.5. Quy tắc lãi và phí chưa đủ để code

**Mức độ đề xuất: P1 — cao.**  
**Liên quan:** BR-05, BR-06, D-02, mục 2.1 và 13.3, EV11–EV15.

Ví dụ CASA với số dư 100.000 VND, lãi suất 0,1%/năm:

$$
I_{daily}=\frac{100000\times0.001}{365}\approx0.274\ \text{VND}
$$

| Phương án làm tròn (ví dụ đơn giản) | Lãi sau 365 ngày |
|---|---:|
| Làm tròn xuống mỗi ngày | 0 VND |
| Cộng dồn phần lẻ rồi làm tròn một lần cuối năm | 100 VND |

Giả sử số dư không đổi, không tính lãi kép; ví dụ không mô phỏng lịch trả lãi CASA hằng tháng của NovaBank. Mục đích là minh họa tác động của thời điểm làm tròn.

Cần chốt:

- Precision tính lãi, thời điểm làm tròn và cách giữ phần lẻ giữa các kỳ; số tiền hạch toán VND vẫn là số nguyên.
- Day-count convention, ngày bắt đầu/kết thúc tính lãi CASA và TD.
- Cách tính lãi TD khi mở mới, tái tục, tất toán đúng hạn/trước hạn.
- Dự chi TD và cách đảo phần lãi đã dự chi khi tất toán trước hạn.
- Đáo hạn gặp ngày nghỉ, quy tắc ngày xử lý.
- Số dư bình quân tháng dùng để tính phí ngày 1 thuộc tháng nào, tài khoản mở giữa kỳ xử lý thế nào.
- Thu phí quản lý và phí ngủ đông đồng thời hay loại trừ nhau; miễn phí tài khoản lương; không đủ số dư.

**Rủi ro nếu bỏ qua:** simulator và pipeline có thể cùng chạy đúng về kỹ thuật nhưng sinh ra số liệu tài chính sai.

## 4. Các điểm chưa nhất quán

| Vị trí trong v0.3 | Vấn đề | Đề xuất |
|---|---|---|
| Mục 2.2 | Vòng đời khách hàng gộp với trạng thái tài khoản | Tách Customer Status và Account Status |
| Mục 2.2 | Dormant sau 12 tháng nhưng simulator chỉ chạy 12 tháng | Khởi tạo `last_customer_initiated_activity_at` và lịch sử cần thiết trước kỳ |
| Mục 3.1 | Success rate loại trừ lỗi khách hàng | Đổi tên Technical Success Rate và bổ sung Overall Success Rate; định nghĩa mẫu số, pending và reversal |
| Mục 3.1 | KPI Dormant chưa xử lý khách đóng toàn bộ tài khoản | Định nghĩa population đủ điều kiện |
| Mục 4–5 | Source Systems và ERD vẫn chứa Loan, Card, FX | Tách MVP Model và Target Model |
| Mục 6.2 | Timestamp 01/12/2026 ngoài kỳ mô phỏng | Sửa timestamp hoặc ghi rõ ví dụ độc lập |
| Mục 7 | Kiến trúc thiên về CDC và streaming | Bổ sung MVP Architecture riêng |
| Mục 9 | Dashboard có dư nợ, NPL, ATM, POS | Tách dashboard theo phiên bản |
| Mục 13.3 | Calibration kênh tham chiếu ATM/POS chưa thuộc MVP | Thiết kế lại tỷ trọng kênh MVP |
| Mục 13.8 | Bất biến mọi tài khoản không âm quá rộng | Chỉ áp dụng cho các tài khoản khách hàng không được thấu chi |
| Mục 13.8 | Yêu cầu phục hồi chính xác ngay cả khi thiếu dữ liệu nguồn | Phân biệt Detection, Correction và Recovery |

Đây phần lớn là hệ quả của việc bản v0.3 cập nhật mục 1–3 và Decision Log nhưng chưa đồng bộ mục 4–12. Không phải sai sót về hướng đi tổng thể.

## 5. Đánh giá quy mô dữ liệu

Đồng ý với mức S tại D-08: 20.000 khách hàng, khoảng 5.000 giao dịch/ngày, 12 tháng. Không cần tăng quy mô MVP ngay.

Giả định để ước tính: 1,75 tài khoản/khách, 0,25 giao dịch/khách/ngày, trung bình 2,5 journal lines/giao dịch, mọi tài khoản tồn tại suốt kỳ.

| Scale | Khách hàng | Số ngày | Tài khoản | Transactions | Daily Balance Snapshots | Journal Lines ước tính |
|---|---:|---:|---:|---:|---:|---:|
| XS | 1.000 | 90 | 1.750 | 22.500 | 157.500 | 56.250 |
| S | 20.000 | 365 | 35.000 | 1.825.000 | 12.775.000 | 4.562.500 |
| M | 100.000 | 365 | 175.000 | 9.125.000 | 63.875.000 | 22.812.500 |
| L | 500.000 | 365 | 875.000 | 45.625.000 | 319.375.000 | 114.062.500 |
| Full | 2.000.000 | 365 | 3.500.000 | 182.500.000 | 1.277.500.000 | 456.250.000 |

Công thức:

```text
accounts = customers * 1.75
transactions = customers * 0.25 * days
balance_snapshots = accounts * days
estimated_journal_lines = transactions * 2.5
```

XS và S là các mức đã nêu trong proposal; M, L và Full ở đây là kịch bản ước tính bổ sung, không phải quyết định đã chốt. XS dùng 90 ngày xấp xỉ 3 tháng. Số journal lines chưa tính đầy đủ bút toán dự chi lãi, phí, sự kiện hệ thống, trạng thái giao dịch và dữ liệu kiểm thử. Đây là ước lượng số bản ghi, chưa phải benchmark dung lượng đĩa hay RAM.

Mức S có khoảng 12,8 triệu daily balance snapshots, đủ để luyện incremental processing, partitioning, indexing, query optimization, backfill và benchmark.

## 6. Đề xuất kiến trúc và technology stack

Giữ mục 7 của proposal làm **Target Architecture**. Bổ sung kiến trúc triển khai MVP với ít thành phần hơn.

| Thành phần | MVP — ứng viên | Mở rộng sau |
|---|---|---|
| Simulator | Python, Faker, NumPy | Distributed Generator |
| Source Database | PostgreSQL, MySQL | SQL Server |
| Ingestion | Python, SQL | Debezium |
| Orchestration | Airflow | Distributed Executors |
| Storage | MinIO, Parquet | Apache Iceberg |
| Processing | DuckDB, SQL hoặc Python | Apache Spark |
| Transformation | dbt | Distributed Transformation |
| Data Warehouse | PostgreSQL | ClickHouse |
| Query Engine | DuckDB | Trino |
| Streaming | Chưa cần | Kafka, Flink |
| Data Quality | pytest, dbt tests | Great Expectations |
| Visualization | Superset hoặc Metabase | Theo nhu cầu |
| Infrastructure | Docker Compose | Kubernetes |
| CI/CD | GitHub Actions | Theo nhu cầu |

```mermaid
flowchart TD
    SIM[Banking Simulator] --> CBS[Core / CRM]
    SIM --> GL[GL Database]
    SIM --> FILE[CSV / JSON Sources]
    CBS --> I[Batch Ingestion: Python + Airflow]
    GL --> I
    FILE --> I
    I --> B[Bronze: MinIO + Parquet]
    B --> S[Silver: DuckDB / SQL / dbt]
    S --> G[Gold: PostgreSQL / dbt]
    G --> CFO[CFO Reports]
    G --> OPS[Operations Reports]
    G --> AUD[Audit / BI]
    DQ[Data Quality / Reconciliation / Logging] -.-> I
    DQ -.-> B
    DQ -.-> S
    DQ -.-> G
```

**Lưu ý:** Đây là kiến trúc ứng viên, không thay thế D-15 đến D-25 đang để mở. Chưa benchmark trên máy thực tế, chưa chốt adapter dbt, đường chuyển dữ liệu DuckDB → PostgreSQL hay cơ chế incremental cụ thể. Có thể đơn giản hơn nữa nếu workload và mục tiêu học tập cho phép.

Ưu tiên giải quyết đúng bài toán trước khi mở rộng số lượng công nghệ. CDC, streaming, Iceberg, Spark và Kubernetes không phải điều kiện để hoàn thành MVP.

## 7. Điều chỉnh Definition of Done

### 7.1. Vấn đề với tiêu chí hiện tại

D-26 yêu cầu phát hiện 100% lỗi C-01, C-05, C-06, C-07, ít nhất 95% lỗi còn lại và số tiền gửi khớp ground truth đến từng đồng.

**Phát hiện lỗi không đồng nghĩa sửa được lỗi.** Nếu GL mất toàn bộ batch và không có bản gốc hoặc nguồn phục hồi, pipeline không thể tự khôi phục chính xác dữ liệu đã mất. Cần đánh dấu báo cáo chưa hoàn chỉnh và cảnh báo thay vì tự sinh dữ liệu thay thế.

C-02 (late events) và C-04 (pending qua đêm) có thể là hiện tượng vận hành bình thường. Cần tách lỗi dữ liệu khỏi trạng thái nghiệp vụ cần theo dõi.

### 7.2. Tiêu chí đề xuất

| Metric | Mục tiêu ứng viên |
|---|---|
| Error Detection Recall | ≥ 95% trên bộ test xác định, với tiêu chí riêng cho từng loại lỗi |
| Error Detection Precision | ≥ 95% |
| Duplicate Removal | 100% với duplicate có định danh chắc chắn |
| Unbalanced Journals | 0 journal không cân được đưa vào báo cáo chính thức |
| Idempotency | Chạy lại cùng input không làm thay đổi dữ liệu nghiệp vụ |
| Financial Accuracy | Chênh lệch 0 VND sau khi nguồn đầy đủ và đã phục hồi lỗi |
| Missing Data Recovery | Replay hoặc re-ingestion nếu có nguồn phục hồi |
| Unrecoverable Errors | Quarantine, alert, đánh dấu báo cáo chưa hoàn chỉnh |
| Audit Query | Dưới 60 giây ở scale S trên cấu hình kiểm thử xác định |

Cần quy định đơn vị đánh giá (record, batch, schema event hoặc exception), thời gian quan sát, mẫu số và trường hợp không có lỗi. Không nên gộp tất cả loại chaos thành một tỷ lệ duy nhất khiến lỗi hiếm bị che lấp.

```text
Precision = TP / (TP + FP)
Recall    = TP / (TP + FN)
```

Có thể giữ yêu cầu 100% với các kịch bản xác định và quan sát được như thiếu batch có manifest, batch trùng có khóa chắc chắn, schema không tương thích có contract. Các ngưỡng trên là đề xuất review, chưa phải SLA đã được stakeholder phê duyệt.

### 7.3. Các tiêu chí gốc cần giữ

- Simulator thỏa các bất biến tài chính đã được sửa theo opening balance và loại tài khoản.
- Tái lập dữ liệu với cùng seed/config; chốt phạm vi checksum (loại trừ metadata không xác định nếu cần).
- Pipeline chạy được backfill và incremental.
- Idempotency khi replay cùng input; không cản trở cập nhật hợp lệ khi input thay đổi.
- Trả lời được REQ-01 đến REQ-06; có test và bằng chứng.
- Người khác có thể clone repo và chạy theo README.

## 8. Giá trị học tập của project

| Kiến thức Data Engineering | Use case tại NovaBank |
|---|---|
| OLTP Modeling | Core Banking, CRM, GL |
| OLAP Modeling | Data Mart tài chính và khách hàng |
| SCD Type 2 | Phân khúc, thông tin khách, bảng lãi suất |
| Entity Resolution | Khử trùng khách hàng CRM/Core |
| Incremental Load | Nạp dữ liệu theo business date và thay đổi nguồn |
| Backfill | Xử lý lịch sử 12 tháng |
| Idempotency | Duplicate request và GL batch |
| Data Reconciliation | Core, GL, NAPAS |
| Schema Evolution | CRM đổi schema giữa năm |
| Late-arriving Data | Mobile events đến muộn |
| Temporal Modeling | Lịch sử số dư và trạng thái giao dịch |
| Data Lineage | Truy ngược KPI về dữ liệu nguồn |
| Data Governance | PII, quyền truy cập, audit |
| Automated Testing | Expected vs Actual với Ground Truth |
| Data Observability | Freshness, completeness, alerts |

Điểm mạnh là mỗi kiến thức kỹ thuật đều có lý do nghiệp vụ để tồn tại. Nếu triển khai và kiểm thử thành công, NovaBank có thể trở thành flagship project trong portfolio DE.

## 9. Roadmap hoàn thiện v0.4

Không cần mở rộng phạm vi business. Tập trung giải quyết các vấn đề nền tảng theo thứ tự dưới đây.

| Thứ tự | Công việc | Deliverable đề xuất |
|---|---|---|
| 1 | Accounting Domain | `banking_accounting_spec.md` |
| 2 | Transaction Lifecycle | `transaction_lifecycle_spec.md` |
| 3 | Business Rules Specification | `business_rules_spec.md` |
| 4 | Reconciliation Specification | `reconciliation_spec.md` |
| 5 | Operational Data Modeling | ERD, grain, PK/FK, data dictionary |
| 6 | Data Contracts | Schema, format, metadata, tần suất từng nguồn |
| 7 | Technology Stack | D-15–D-25 và ADR |
| 8 | Simulator | Stateful generator, ground truth, chaos injection |

### Checklist 1 — Accounting Domain

- [ ] Điền và review các bút toán EV03–EV16 (D-07).
- [ ] Bổ sung Chart of Accounts tối thiểu và vốn chủ sở hữu.
- [ ] Thiết kế opening balance và lịch sử cần thiết trước kỳ.
- [ ] Mô tả hạch toán giao dịch, phí, lãi, reversal, settlement.
- [ ] Định nghĩa bất biến kế toán và test cases.

### Checklist 2 — Transaction Lifecycle

- [ ] Phân biệt request, transaction, status event, posting, journal và settlement.
- [ ] Vẽ state machine và điều kiện chuyển trạng thái.
- [ ] Định nghĩa khóa nghiệp vụ, request_id và reversal_of.
- [ ] Chốt time semantics, EOD và quy tắc late data.
- [ ] Tách thất bại trước posting và thất bại sau posting.

### Checklist 3 — Business Rules

- [ ] Chốt precision, làm tròn và dự chi lãi CASA/TD.
- [ ] Chốt quy tắc tái tục, đáo hạn và tất toán trước hạn.
- [ ] Chốt tính phí, miễn phí, trạng thái ngủ đông.
- [ ] Tách Customer Status và Account Status.
- [ ] Chuẩn hóa KPI Active, Dormant và Success Rate.
- [ ] Đối chiếu quy định KYC, sinh trắc học, chuyển tiền với nguồn chính thức hoặc ghi rõ là giả định mô phỏng.

### Checklist 4 — Reconciliation

- [ ] R1: Core ↔ GL.
- [ ] R2: Core ↔ NAPAS.
- [ ] R3: GL ↔ NAPAS.
- [ ] Thiết kế mapping bút toán tổng hợp và batch metadata.
- [ ] Phân loại timing differences, missing, duplicate, amount mismatch.
- [ ] Định nghĩa chính sách quarantine, replay và báo cáo incomplete.
- [ ] Chỉnh Definition of Done cho các kịch bản kiểm thử.

### Checklist 5 — Modeling, contracts và triển khai

- [ ] Đồng bộ mục 4–12 theo phạm vi MVP đã chốt.
- [ ] Xây dựng ERD nghiệp vụ MVP riêng với grain rõ ràng.
- [ ] Định nghĩa data dictionary, PK/FK, constraints và data contracts.
- [ ] Chốt stack theo workload, cấu hình máy và mục tiêu học tập.
- [ ] Lưu các lựa chọn kiến trúc dưới dạng ADR.
- [ ] Xây dựng simulator mức XS trước, kiểm thử rồi mới chạy mức S.
- [ ] Triển khai pipeline backfill/incremental và data marts.

### Giới hạn của review và các quyết định chưa chốt

- Review dựa trên nội dung proposal v0.3 và các nhận xét đã trình bày trong cuộc trao đổi; chưa thực hiện kiểm toán nghiệp vụ ngân hàng độc lập.
- Chưa kiểm chứng các văn bản pháp lý, giới hạn chuyển tiền, quy định sinh trắc học, lịch nghỉ, lãi suất và số liệu thị trường năm 2026 được dẫn tại mục 13.9. Cần ưu tiên văn bản chính thức, ngày hiệu lực và phạm vi áp dụng nếu muốn khẳng định là quy định thực tế; nếu không, ghi rõ là giả định NovaBank.
- Các schema, mức ưu tiên P0/P1, stack, metric, số dư khởi tạo minh họa và các file đặc tả là đề xuất của reviewer, không phải business decisions đã được người thực hiện phê duyệt.
- Chưa có code, kết quả chạy simulator, benchmark hay dữ liệu thực để xác nhận tính khả thi hoặc hiệu năng.
- Tài liệu này không sửa trực tiếp proposal v0.3; các bút toán EV03–EV16 vẫn là bài tập D-07 cần hoàn thiện.

## 10. Kết luận

**Tiếp tục phát triển NovaBank v0.3, không cần xây dựng lại bài toán.**

Thứ tự ưu tiên đề xuất:

1. **Financial Correctness** — Tính đúng đắn của số liệu tài chính.
2. **Data Reliability** — Độ tin cậy và khả năng phục hồi.
3. **Business Value** — Giải quyết yêu cầu nghiệp vụ.
4. **Scalability** — Khả năng mở rộng theo nhu cầu.
5. **Technology Complexity** — Chỉ tăng độ phức tạp khi có lý do.

Một pipeline PostgreSQL/Python có thể đối soát chính xác hàng triệu giao dịch, xử lý late data, phục hồi batch khi có nguồn replay và giải thích từng khoản chênh lệch có giá trị hơn việc sử dụng nhiều công nghệ mà không chứng minh được số liệu đúng.

Trước khi dựng hạ tầng, ưu tiên ba tài liệu nền tảng:

```text
docs/
├── banking_accounting_spec.md
├── transaction_lifecycle_spec.md
└── reconciliation_spec.md
```

Ba tài liệu trên, cùng Business Rules được chốt, sẽ là cơ sở thiết kế simulator, OLTP schema, pipeline, data quality tests và data marts.

---

*End of review — NovaBank Project Proposal v0.3.*
