# NovaBank — Rev 2 Review & Documentation Refactoring Handoff

> **Baseline:** `NovaBank_DE_Project.md` — v0.4-draft rev 2 (876 dòng, bản được gửi trong cuộc trao đổi).
> **Mục đích:** Chuyển ý kiến của ChatGPT thành tài liệu làm việc cho Claude và người thực hiện project.
> **Trạng thái:** Đề xuất, chưa phải quyết định được phê duyệt. Không thay đổi proposal gốc, không chốt D-15–D-25.
> **Định hướng:** Kết thúc vòng review tổng thể, tổ chức lại tài liệu, hoàn thiện Phase 0 và bắt đầu vertical slice của simulator.

## 1. Nhận xét về v0.4-draft rev 2

Đồng ý với việc dừng review tổng thể. Rev 2 đã xử lý các vấn đề quan trọng về ba trục trạng thái, ngoại lệ business date cho EOD, phân biệt trùng giao nhận và trùng thực thi, ranh giới phục hồi nguồn, manifest và tính đầy đủ theo data product, thanh khoản, opening P&L và event catalog.

Đồng ý với cách chỉ thêm sáu quyết định D-43–D-48 và hợp nhất các điều chỉnh còn lại vào quyết định hiện hữu. Decision Log không phải backlog. Không nên áp dụng lại số hiệu D-43–D-53 của review trước như các quyết định chính thức, vì rev 2 đã sử dụng một số hiệu cho nội dung khác.

Đồng ý giữ file NAPAS là hồ sơ quyết toán bên ngoài, GL ghi EV16 tham chiếu phiên. Không cần tạo bản sao hồ sơ quyết toán trong GL chỉ để có thêm bảng. Checksum là kiểm soát toàn vẹn hợp lý, dù kịch bản lỗi hiện tại chưa kiểm thử đầy đủ trường hợp sai số bù trừ.

Việc lựa chọn một hay nhiều transformation engine vẫn là quyết định kỹ thuật mở. Không coi kiến trúc một engine của review trước là quyết định đã chốt.

Vấn đề chính hiện tại là quản lý tri thức: proposal đang chứa cả bối cảnh, đặc tả, quy tắc, yêu cầu, lịch sử sửa đổi, nguồn tham khảo và tiêu chí kiểm thử. Càng bổ sung vào cuối file, càng khó xác định quy tắc nào còn hiệu lực.

**Khuyến nghị:** chuyển sang Documentation as Code, quản lý bằng Git, áp dụng Single Source of Truth (SSOT) và tổ chức công việc theo vertical slice.

## 2. Chọn Option B+ thay vì Option A

| Tiêu chí | A — Tự viết toàn bộ | B — AI tạo khung | B+ — Đề xuất |
|---|---|---|---|
| Hiểu Banking Domain | Cao | Phụ thuộc mức chủ động | Cao, có bài tập bắt buộc |
| Tốc độ triển khai | Chậm | Nhanh | Nhanh vừa đủ |
| Công sức tổ chức tài liệu | Cao | Thấp | Thấp |
| Quyền quyết định thiết kế | Người thực hiện | Có thể lệ thuộc AI | Người thực hiện giữ quyền phê duyệt |
| Phù hợp side project | Trung bình | Cao | Cao |

Option B+ nghĩa là AI hỗ trợ các công việc cơ học và phản biện, còn người thực hiện trực tiếp giải những vấn đề nghiệp vụ, modeling và kiến trúc có giá trị học tập cao. Không cần tự gõ lại 876 dòng, nhưng phải có khả năng giải thích và bảo vệ thiết kế.

| Công việc | Trách nhiệm đề xuất |
|---|---|
| Tách tài liệu, tạo index, trích xuất quy tắc | Claude / AI |
| Tạo khung specification, đề xuất test case | Claude / AI |
| Hiểu tài sản, nợ phải trả, thu nhập, chi phí | Người thực hiện |
| Hoàn thiện bút toán EV00–EV26 | Người thực hiện; AI review |
| Hoàn thiện state transition matrix | Người thực hiện; AI review |
| Reconciliation R1/R2/R3 | AI viết nháp; người thực hiện kiểm tra, sửa và phê duyệt |
| Operational ERD và data contract | Người thực hiện thiết kế; AI phản biện |
| Technology stack, ADR | Người thực hiện quyết định |
| Simulator và pipeline | Người thực hiện triển khai với AI hỗ trợ |
| Acceptance tests | Hai bên cùng thiết kế; người thực hiện chạy và xác nhận |
| Phê duyệt thay đổi | Người thực hiện |

## 3. Mô hình quản lý tài liệu

```mermaid
flowchart TD
    R[README.md] --> I[docs/index.md]
    I --> C[Context and Scope]
    I --> D[Domain Specifications]
    I --> Q[Business Requirements]
    I --> S[Data Sources and Simulator]
    I --> A[Architecture and ADRs]
    I --> T[Quality and Tests]
    I --> L[Decision Register and Backlog]
    I --> H[Archive and References]
```

- README: giới thiệu project, trạng thái, cách chạy khi đã có code, liên kết index.
- Index: bản đồ tài liệu đang có hiệu lực, chỉ dẫn đọc theo nhiệm vụ.
- Specification: mô tả hành vi hệ thống, điều kiện, kết quả và quy tắc.
- Decision Register: ghi quyết định, lý do, trạng thái và liên kết tới specification chính thức.
- Backlog: quản lý công việc chưa hoàn thành và câu hỏi mở.
- Archive: chỉ lưu lịch sử, không dùng làm nguồn nghiệp vụ hiện hành.
- Git: quản lý thay đổi, diff, review và truy vết phiên bản.

## 4. Cấu trúc repository mục tiêu

Đây là cấu trúc định hướng, không yêu cầu tạo tất cả file rỗng ngay. Các thư mục code và hạ tầng chưa phải quyết định chính thức.

```text
NovaBank/
├── README.md
├── AGENTS.md
├── CLAUDE.md
├── CHANGELOG.md
├── .gitignore
├── docs/
│   ├── index.md
│   ├── project_context.md
│   ├── scope.md
│   ├── glossary.md
│   ├── roadmap.md
│   ├── backlog.md
│   ├── domain/
│   │   ├── banking_overview.md
│   │   ├── product_rules.md
│   │   ├── business_rules.md
│   │   ├── business_events.md
│   │   ├── chart_of_accounts.md
│   │   ├── accounting_spec.md
│   │   ├── transaction_lifecycle.md
│   │   ├── reconciliation_spec.md
│   │   └── eod_processing.md
│   ├── requirements/
│   │   ├── business_requirements.md
│   │   ├── kpi_dictionary.md
│   │   ├── data_products.md
│   │   ├── non_functional_requirements.md
│   │   ├── definition_of_done.md
│   │   └── traceability_matrix.md
│   ├── data/
│   │   ├── source_systems.md
│   │   ├── data_ownership.md
│   │   ├── conceptual_erd.md
│   │   ├── operational_erd.md
│   │   ├── data_dictionary.md
│   │   └── contracts/
│   ├── simulator/
│   │   ├── simulation_spec.md
│   │   ├── opening_balance.md
│   │   ├── generation_rules.md
│   │   ├── scale_profiles.md
│   │   ├── ground_truth.md
│   │   └── chaos_scenarios.md
│   ├── architecture/
│   │   ├── target_architecture.md
│   │   ├── mvp_architecture.md
│   │   ├── technology_stack.md
│   │   └── adr/
│   ├── quality/
│   │   ├── data_quality_rules.md
│   │   ├── testing_strategy.md
│   │   ├── recovery_spec.md
│   │   └── completeness_spec.md
│   ├── decisions/
│   │   └── decision_register.md
│   ├── references/
│   │   ├── regulatory_references.md
│   │   └── banking_references.md
│   └── archive/
│       ├── proposals/
│       │   └── proposal_v0.4_rev2.md
│       └── reviews/
│           ├── review_v0.3.md
│           └── review_v0.4.md
├── configs/              # Sau này
├── simulator/            # Sau này
├── pipelines/            # Sau này
├── transformations/      # Sau này
├── orchestration/        # Sau này
├── infrastructure/       # Sau này
└── tests/                # Sau này
```

Bổ sung `requirements/data_products.md` để có nơi lưu mục 9 và đánh dấu dashboard minh họa thuộc target, không nhầm với đầu ra MVP. Đây là điều chỉnh nhỏ so với cây thư mục trong câu trả lời trước, nhằm tránh bỏ sót nội dung khi migration.

## 5. Migration mapping từ proposal rev 2

| Nội dung nguồn | File đích chính (dưới docs/) |
|---|---|
| Mục tiêu, mục 1, P1–P6 | `project_context.md` |
| Mục 2: tổng quan domain | `domain/banking_overview.md` |
| Mục 2.1–2.2, 13.3, D-02, D-34–36, D-38 | `domain/product_rules.md` (calibration tham chiếu simulator) |
| Mục 2.3 | `domain/chart_of_accounts.md` |
| Mục 2.4, BR-01–BR-12 | `domain/business_rules.md` (index và tham chiếu spec chuyên biệt) |
| Mục 2.5, EV00–EV26 | `domain/business_events.md` |
| Mục 6, bài tập bút toán, D-07, D-42 về kết chuyển | `domain/accounting_spec.md` |
| D-31 đã sửa, D-44 | `domain/transaction_lifecycle.md` |
| D-32, phần GL interface/manifest của D-48 | `domain/reconciliation_spec.md` |
| D-01, D-33 đã sửa, D-45 | `domain/eod_processing.md` |
| Mục 3, REQ-01–REQ-09, mục 3.2 | `requirements/business_requirements.md` |
| Mục 3.1, D-37 đã sửa | `requirements/kpi_dictionary.md` |
| Mục 4, D-10, D-11, 13.4 | `data/source_systems.md` |
| Mục 5 | `data/conceptual_erd.md` (đánh dấu target/conceptual, chưa phải schema MVP) |
| Mục 13.12, D-06, BR-10 liên quan SoR | `data/data_ownership.md` |
| Mục 7 | `architecture/target_architecture.md` (stack chỉ là ứng viên) |
| Mục 8, D-09, D-14 | `simulator/simulation_spec.md` |
| D-08, D-41, calibration 13.3 | `simulator/scale_profiles.md` |
| D-30, D-43, D-42 về trạng thái đầu kỳ | `simulator/opening_balance.md` |
| D-13 | `simulator/ground_truth.md` |
| Mục 13.5, 13.13, D-12, D-46 | `simulator/chaos_scenarios.md` |
| D-39, ràng buộc bổ sung D-43 | `quality/data_quality_rules.md` (tham chiếu định nghĩa nghiệp vụ) |
| D-40, D-47 | `quality/recovery_spec.md` |
| D-48 về completeness và file manifest | `quality/completeness_spec.md` |
| Mục 9 | `requirements/data_products.md` (phân biệt MVP và target) |
| Mục 13.8, D-26 | `requirements/definition_of_done.md` |
| Mục 13.9 và 13.11 | `references/regulatory_references.md`, `references/banking_references.md` |
| Mục 10, D-27 | `roadmap.md` |
| Mục 11, D-03–05, D-28 | `scope.md` |
| Mục 12, các bài tập và câu hỏi mở | `backlog.md`, `index.md` |
| Mục 13, các sửa đổi 13.15, D-29 | `decisions/decision_register.md` (tóm tắt quyết định, lý do, liên kết) |
| Toàn bộ rev 2 nguyên văn | `archive/proposals/proposal_v0.4_rev2.md` |

Khi một quyết định có nhiều khía cạnh, có thể phân chia theo trách nhiệm của từng spec, nhưng một điều kiện hoặc công thức cụ thể chỉ được định nghĩa ở một nơi. Các file còn lại dùng liên kết. Ví dụ D-48 có kiểm soát GL và kiểm soát completeness chung; không sao chép nguyên văn toàn bộ D-48 vào cả hai spec.

## 6. Phân kỳ tạo tài liệu

### 6.1. Tạo ngay — migration

- [ ] README, AGENTS, CLAUDE và `docs/index.md`.
- [ ] Context, scope, roadmap, backlog.
- [ ] Domain hiện có: sản phẩm, business rules, events, CoA, EOD.
- [ ] Requirements, KPI, DoD, data products.
- [ ] Source systems và ownership.
- [ ] Simulator, scale, chaos, các kiểm soát đã xác định trong rev 2.
- [ ] Decision Register, references và archive.
- [ ] Di chuyển conceptual ERD và target architecture nếu đã có nội dung, giữ trạng thái conceptual/target.

Chỉ tách thành file riêng khi có nội dung thực tế hoặc nhiệm vụ cụ thể cần hoàn thành. Có thể gộp các nhóm nhỏ trong lần đầu và tách sau khi chúng phát triển độc lập.

### 6.2. Tạo khung và hoàn thành Phase 0

- [ ] `domain/accounting_spec.md`.
- [ ] `domain/transaction_lifecycle.md`.
- [ ] `domain/reconciliation_spec.md`.
- [ ] `simulator/opening_balance.md` và `simulator/ground_truth.md` (trích xuất nội dung hiện có, hoàn thiện khi làm bài tập).

### 6.3. Tạo khi bắt đầu Phase 1–2 và triển khai

Operational ERD, data dictionary, contracts, non-functional requirements, traceability matrix đầy đủ, MVP architecture, technology stack, ADR, testing strategy. Chưa cần tạo hàng loạt file rỗng hoặc thư mục code theo một stack chưa chọn.

## 7. Ba specification cốt lõi

### 7.1. `accounting_spec.md`

Khung đề xuất:

1. Purpose and scope.
2. Accounting principles.
3. Chart of Accounts — tham chiếu nguồn chính.
4. Opening Balance — liên kết snapshot khởi tạo.
5. Journal structure.
6. Posting rules by business event.
7. Interest accrual and payment.
8. Reversal and correction.
9. Year-end closing.
10. Financial invariants.
11. Worked examples.
12. Acceptance tests.
13. Open questions.

AI tạo bảng bài tập EV00–EV26, bảo toàn event ID và các bút toán đã xác nhận. Người thực hiện tự giải bút toán. Không tự điền đáp án cho những phần đang là bài tập.

| Event | Debit | Credit | Amount | Điều kiện / ghi chú |
|---|---|---|---|---|
| EV00 — Khởi tạo | TODO | TODO | Theo snapshot | Cân đối tài sản, nợ, vốn và P&L đầu kỳ |
| EV03 — Nạp tiền | TODO | TODO | A | Tài khoản hợp lệ |
| EV04 — Rút tiền | TODO | TODO | A | Đủ số dư và tiền mặt |
| EV05 — Chuyển nội bộ | 4210 KH A | 4210 KH B | A | Bút toán đã xác nhận |
| EV06 — Chuyển liên ngân hàng | TODO | TODO | A, phí nếu có | Phân biệt posting và settlement |
| EV07 — Đảo giao dịch | TODO | TODO | Theo giao dịch gốc | Tham chiếu posting gốc |
| EV11 — Dự chi CASA/TD | TODO | TODO | I | D-34, D-45 |
| EV16 — Quyết toán NAPAS | TODO | TODO | S | Theo phiên, hướng tiền ròng |
| EV19 — Kết chuyển | TODO | TODO | Theo P&L | EV00 có P&L tháng 1–11/2025 |
| EV26 — Điều chuyển tiền | TODO | TODO | A | D-43 |

Bảng trên chỉ minh họa cấu trúc, không thay thế danh mục đầy đủ 27 event của rev 2. Event không phát sinh hạch toán phải ghi N/A, không ép có Debit/Credit. Event phức tạp có thể tạo nhiều journal hoặc nhiều dòng bút toán.

Acceptance tests cần liên kết D-39, D-43: cân bằng journal, phương trình kế toán, số dư đầu kỳ cộng posting, số dư khách không âm, tiền mặt từng chi nhánh và tiền gửi NHNN không âm; TK 1900 không được dùng để tự bù sai số. Có ví dụ số cụ thể và kiểm tra cả trường hợp thất bại.

### 7.2. `transaction_lifecycle.md`

Giữ nguyên ba trục D-44:

| Trục | Trạng thái |
|---|---|
| Transaction | RECEIVED, PROCESSING, SUCCESS, REJECTED, FAILED |
| Posting | NOT_POSTED, POSTED, REVERSED |
| Settlement | NOT_APPLICABLE, PENDING, SETTLED, FAILED |

Trích xuất D-31 đã sửa, D-44 và D-46. Không giữ chuỗi trạng thái cũ của D-31 như quy tắc hiện hành.

Người thực hiện tự hoàn thiện transition matrix, guard conditions, tổ hợp hợp lệ giữa ba trục, sự kiện kích hoạt, side effect, thời điểm, idempotency và liên kết reversal.

| Axis | From | To | Trigger | Guard | Event | Side effect |
|---|---|---|---|---|---|---|
| Transaction | RECEIVED | PROCESSING | Validate | TODO | TODO | TODO |
| Transaction | PROCESSING | SUCCESS | Payment result | TODO | TODO | TODO |
| Transaction | PROCESSING | FAILED | Payment error | TODO | TODO | TODO |

Các dòng trên chỉ là khung bài tập, chưa phải ma trận hoàn chỉnh được duyệt. Phải có test normal flow, reject trước posting, failure sau posting, reversal, retry, C-01A, C-11 và settlement. Giao dịch thành công với khách không phải đợi SETTLED. KPI theo giao dịch gốc, không đếm từng lần thử.

### 7.3. `reconciliation_spec.md`

AI có thể viết bản nháp đầy đủ hơn để người thực hiện review và sửa.

```mermaid
flowchart TD
    C[Core Banking] <-->|R1: financial| G[General Ledger]
    C <-->|R2: transaction| N[NAPAS reconciliation file]
    G <-->|R3: settlement| N
```

| Thành phần | Nội dung cần xác định |
|---|---|
| Input | Nguồn, dataset và manifest |
| Grain | Giao dịch, batch, nhóm hạch toán hoặc phiên quyết toán |
| Matching key | ID ổn định theo D-11, D-31 và ownership |
| Time window | Business date, ngày quyết toán hoặc phiên đối soát |
| Expected result | Điều kiện khớp, sai số và tính đầy đủ |
| Exceptions | TIMING, MISSING, DUPLICATE, AMOUNT_MISMATCH, UNMATCHED |
| Recovery | Source-side replay hoặc platform re-ingestion |
| Output | Kết quả, exception, lineage, trạng thái completeness |
| Acceptance tests | REQ, BR, D, C tương ứng |

R1 kiểm tra Core ↔ GL theo batch, GL account và aggregation key. Giữ chi tiết tại Core GL interface, GL giữ số tổng và batch ID. R2 đối chiếu giao dịch Core với NAPAS. R3 so sánh bút toán quyết toán EV16 và phiên NAPAS. Hồ sơ phiên là file NAPAS, không tạo thêm SoR trùng tại GL.

Phải giữ các giới hạn đã thống nhất: chỉ kết luận giao dịch cụ thể gây lệch khi đủ bằng chứng; platform chỉ đọc; C-05 do script vận hành nguồn phát lại; ground truth và danh mục lỗi không phải input của pipeline hay nguồn recovery. C-10 chỉ ảnh hưởng data product phụ thuộc nguồn Mobile events.

## 8. Chống tích tụ thông tin lâu dài

### 8.1. Phân biệt loại tri thức

| Loại | Nơi lưu | Câu hỏi |
|---|---|---|
| Requirement | requirements/ | Cần đạt điều gì? |
| Specification | domain/, data/ | Hệ thống phải hoạt động thế nào? |
| Decision | decisions/, adr/ | Vì sao chọn cách này? |
| Task | backlog.md hoặc GitHub Issues | Việc gì chưa làm? |
| Configuration | configs/ khi triển khai | Tham số thực thi là gì? |
| Test | tests/, quality/ | Chứng minh đúng thế nào? |
| History | Git, archive/ | Thiết kế trước đây là gì? |

### 8.2. Single Source of Truth

Ví dụ EOD: `eod_processing.md` là nơi định nghĩa chính thức BR-03, cutoff và ngoại lệ D-45. `business_rules.md` chỉ liệt kê ID và dẫn liên kết; decision register ghi lý do D-01/D-33/D-45; simulator tham chiếu EOD spec. Không sao chép nguyên văn quy tắc sang bốn file.

Khi có config thực thi, thiết lập quy trình cập nhật đồng bộ spec, config và test; không để nhiều giá trị độc lập cùng được coi là chính thức.

### 8.3. Decision Register

Giữ mã hiện hữu và không tái đánh số. Dùng trạng thái Accepted, Proposed/Open, Superseded hoặc tương đương; trường hợp D-07 là bài tập phải phân biệt với quyết định đã được duyệt. Chỉ ghi ngày khi có bằng chứng hoặc dùng TBD. Không tự suy ra ngày phê duyệt.

| ID | Tóm tắt | Trạng thái | Specification |
|---|---|---|---|
| D-01 | Chốt sổ lúc 23:00 | Accepted | eod_processing.md |
| D-31 | Tách thực thể và ownership | Accepted, phần trạng thái đã thay | transaction_lifecycle.md, data_ownership.md |
| D-44 | Ba trục trạng thái | Accepted theo baseline rev 2 | transaction_lifecycle.md |
| D-45 | Thứ tự EOD và ngoại lệ ngày | Accepted theo baseline rev 2 | eod_processing.md |
| D-15–D-25 | Technology choices | Open | Chưa chốt |

Các quyết định kiến trúc lớn có ADR riêng (ví dụ storage strategy, processing engine, orchestration, warehouse, ingestion). Không tạo ADR cho mọi business rule nhỏ. Backlog giữ task, không đưa task vào Decision Register.

### 8.4. Traceability

```mermaid
flowchart TD
    P[P1: So du tien gui lech] --> R[REQ-01]
    R --> B[BR-10 / D-32 / D-48]
    B --> S[R1: Reconciliation spec]
    S --> M[Reconciliation implementation]
    M --> T[C-05 / C-06A acceptance tests]
```

Khi chuyển sang code, bổ sung matrix Requirement → Rule/Decision → Spec → Implementation → Test → Evidence. Chưa có implementation hoặc test thì ghi TODO, không ghi như đã hoàn thành. Dùng ID và liên kết tương đối để truy vết.

## 9. Quản lý context cho ChatGPT và Claude

`docs/index.md` là bản đồ tài liệu. `AGENTS.md` chứa nguyên tắc làm việc chung. `CLAUDE.md` dẫn đến AGENTS và chỉ bổ sung chỉ dẫn riêng nếu cần. Không biến hai file hướng dẫn AI thành bản sao proposal.

### Nội dung mẫu cho AGENTS.md

```markdown
# NovaBank — Project Agent Instructions

NovaBank is a simulated retail banking data engineering project.
Read docs/index.md to locate the relevant active specifications.

## Working rules

1. Treat approved specifications as the source of truth.
2. Do not introduce new business rules without project-owner approval.
3. Preserve existing P, BR, EV, REQ, D and C identifiers.
4. Do not duplicate specifications across documents.
5. Record architectural decisions in ADRs and pending work in the backlog.
6. Never use ground truth or the injected-error catalog as pipeline inputs or recovery sources.
7. The Data Platform must not modify operational source systems.
8. Technology decisions D-15 through D-25 remain open until approved.
9. Link implementation to relevant specifications and acceptance tests.
10. Report conflicting requirements instead of silently resolving them.
11. Do not treat draft proposals as accepted decisions.
12. Update relevant specifications, tests and decision references together.

## Context loading

- Accounting: accounting_spec, chart_of_accounts, relevant business events and product rules.
- Transactions: transaction_lifecycle, relevant business rules and ownership.
- Reconciliation: reconciliation_spec, source ownership, manifest and relevant chaos scenarios.
- EOD: eod_processing, product rules and relevant accounting events.
- Load only the documents relevant to the current task.
- Do not load archived proposals or reviews unless historical context is required.
```

### Nội dung mẫu cho CLAUDE.md

```markdown
# Claude project instructions

Read and follow AGENTS.md and use docs/index.md as the documentation map.
Do not treat archived proposals or reviews as active specifications.
Ask for project-owner approval before changing accepted business behavior or selecting the technology stack.
```

## 10. Lưu ý migration cần xử lý hoặc ghi backlog

Đây không phải một vòng review nghiệp vụ mới; chỉ là các điểm đã thấy trực tiếp khi đọc rev 2, cần tránh truyền mâu thuẫn sang file mới.

| Vị trí rev 2 | Vấn đề | Hướng xử lý đề xuất |
|---|---|---|
| Mục 3.2 và 13.8 tiêu chí 5 | Vẫn chỉ REQ-01–REQ-06 dù REQ-09 đã là MVP | Đề xuất đồng bộ thêm REQ-09, ghi rõ trong migration report để chủ project duyệt |
| D-31, 13.15 | Chuỗi trạng thái cũ vẫn xuất hiện | Hợp nhất D-44 làm định nghĩa hiện hành; giữ lịch sử ở archive/decision register |
| REQ-03 và D-44 | Bảng requirement vẫn dùng PENDING; D-44 đã tách chờ kết quả và chờ quyết toán | Đưa hai danh sách vào requirement hiện hành theo D-44 |
| D-33 và D-45 | Ngoại lệ EOD chỉ xuất hiện ở phần bổ sung | Hợp nhất ngoại lệ vào EOD spec |
| D-37 và D-44 | Grain/kỳ KPI được sửa cuối file | Hợp nhất trong KPI dictionary, giữ câu hỏi mở nếu chưa đủ chi tiết |
| Mục 3.1 và REQ-01 | KPI chênh lệch vẫn yêu cầu truy từng giao dịch | Đồng bộ giới hạn bằng chứng đã chốt trong REQ-01/D-32 |
| Mục 4–5, 7, 9 | Vẫn chứa target systems, ERD và dashboard có Loan/Card/FX/ATM/POS | Đánh dấu target, không ngầm biến thành MVP |
| D-07 | Tiêu đề bài tập vẫn EV03–EV16 trong khi catalog đã mở rộng | Đưa danh mục đầy đủ vào accounting spec và giữ TODO cho bài tập |

Giữ nguyên nội dung chưa xác minh pháp lý dưới trạng thái của baseline; không nâng giả định NovaBank thành quy định pháp lý đã xác nhận. Nếu gặp mâu thuẫn chưa có quyết định giải quyết, đưa vào Open Questions hoặc backlog, không tự quyết thay chủ project.

## 11. Chỉ thị thực hiện cho Claude (handoff)

Tôi chọn Option B+, áp dụng Documentation as Code và Single Source of Truth. Dùng bản `NovaBank_DE_Project.md` v0.4-draft rev 2 làm baseline cho migration, không dùng review cũ làm nguồn nghiệp vụ hiện hành.

### Task 1 — Documentation refactoring

- [ ] Kiểm tra đúng phiên bản file nguồn (rev 2, có mục 13.14–13.15 và EV00–EV26).
- [ ] Lưu nguyên văn baseline vào `docs/archive/proposals/proposal_v0.4_rev2.md` hoặc bảo toàn bằng Git commit/tag kèm đường dẫn rõ ràng; không ghi đè bản duy nhất trước khi sao lưu.
- [ ] Tách tài liệu theo mapping tại mục 5 và nhóm trách nhiệm tại mục 4–6.
- [ ] Tạo `docs/index.md`, `docs/backlog.md`, `AGENTS.md`, `CLAUDE.md`.
- [ ] Không mở rộng proposal nguyên khối; nếu giữ file gốc ở vị trí cũ thì chuyển thành trang giới thiệu/dẫn link sau khi đã bảo toàn archive.
- [ ] Chỉ tạo file có nội dung hiện hữu hoặc khung bài tập cần thiết, không tạo hàng loạt file rỗng.

### Task 2 — Preserve and consolidate knowledge

- [ ] Giữ nguyên mã P, BR, EV, REQ, D, C và các nội dung nguồn.
- [ ] Áp dụng các sửa đổi đã có ở 13.15, không tự thêm quy tắc nghiệp vụ.
- [ ] Phân biệt ID của review trước với ID chính thức rev 2; không tái sử dụng số hiệu cho quyết định khác.
- [ ] D-44 thay phần trạng thái D-31; D-45 bổ sung ngoại lệ EOD vào D-33; D-44 cập nhật grain/kỳ báo cáo D-37.
- [ ] Giữ ranh giới read-only, source-side recovery, manifest, completeness, quy tắc ground truth.
- [ ] D-15–D-25 vẫn mở, không tự chốt stack.
- [ ] Chỉ định một nguồn định nghĩa cho mỗi quy tắc; file khác dùng link.
- [ ] Ghi xung đột chưa giải quyết vào backlog. Các sửa đổi nội dung ngoài việc hợp nhất quyết định đã duyệt cần ghi rõ và xin phê duyệt.

### Task 3 — Core specifications

- [ ] `accounting_spec.md`: khung đầy đủ, EV00–EV26, giữ bút toán đã xác nhận và để TODO cho bài tập, thêm khung acceptance tests.
- [ ] `transaction_lifecycle.md`: ba trục D-44, khung transition/guard/combination matrix, test normal/reject/reversal/duplicate/settlement; người thực hiện tự hoàn thiện phần cốt lõi.
- [ ] `reconciliation_spec.md`: viết nháp R1–R3 với input, grain, keys, time window, exception, output, recovery, manifest, lineage, tests; đánh dấu Draft để người thực hiện review.

### Task 4 — Migration verification report

Tạo `docs/migration_report.md` (có thể đưa vào archive sau khi duyệt) gồm:

- [ ] Baseline/version được sử dụng và danh sách file tạo/sửa.
- [ ] Mapping từng mục nguồn tới file đích, kể cả nội dung target và mock dashboard.
- [ ] Kiểm tra các ID: P1–P6, BR-01–12, EV00–26, REQ-01–09, D-01–48 (D-15–25 mở), C-01A, C-02–05, C-06A, C-07–11; giữ C-06B là backlog theo baseline.
- [ ] Danh sách nội dung được hợp nhất, quy tắc bị thay thế, nguồn chính thức mới.
- [ ] Xung đột, TODO và nội dung cần chủ project duyệt.
- [ ] Kiểm tra link tương đối, các file còn thiếu và trạng thái Draft/Accepted.
- [ ] Xác nhận archive nguyên vẹn (có thể dùng checksum), không dùng archive làm input mặc định của AI.

Không thực hiện một vòng review proposal tổng thể mới. Không chuyển sang triển khai stack khi chưa được yêu cầu.

## 12. Roadmap sau migration: Vertical Slice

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

Thứ tự đề xuất:

1. Tổ chức lại tài liệu, bảo toàn baseline.
2. Hoàn thành bút toán và transition matrix, ưu tiên event cho vertical slice đầu tiên; các event còn lại tiếp tục hoàn thiện theo backlog.
3. Review R1, R2, R3; R1 là phần thực hiện trước.
4. Thiết kế schema và data contract tối thiểu của các nguồn liên quan.
5. Prototype: khởi tạo ngân hàng → mở tài khoản → nạp tiền → chuyển nội bộ → GL interface → GL → đối soát R1.
6. Mở rộng simulator XS với lãi, phí, TD, NAPAS và chaos; dùng fixture ép lỗi cho các kịch bản hiếm nếu cần (đề xuất kiểm thử, không thay đổi tần suất baseline).
7. Đo workload, chọn technology stack và ghi ADR. Có thể chọn công cụ tối thiểu cho prototype mà không coi đó là stack MVP chính thức.
8. Chạy mức S, backfill, incremental, recovery, acceptance tests theo Definition of Done.

### Điều kiện bắt đầu code cho vertical slice đầu tiên

- [ ] Phạm vi và business rules của luồng đã rõ.
- [ ] Opening balance hợp lệ.
- [ ] Bút toán EV liên quan chính xác và cân bằng.
- [ ] State transitions liên quan đã xác định.
- [ ] Source ownership rõ ràng.
- [ ] Schema tối thiểu và khóa liên kết.
- [ ] Kết quả mong đợi cụ thể.
- [ ] Acceptance test có thể thực thi.

Không cần chờ tất cả tài liệu hoàn hảo hoặc tất cả ADR được chốt để chạy prototype nhỏ. Tuy nhiên, prototype không phải bằng chứng rằng toàn bộ Phase 0 hoặc MVP đã hoàn thành.

## 13. Kết luận và giới hạn

Chọn Option B+ để giảm công việc tổ chức tài liệu nhưng không giảm trách nhiệm học nghiệp vụ và thiết kế của người thực hiện. Chuyển trọng tâm từ review proposal sang specification và automated tests.

Mục tiêu tiếp theo không phải bộ tài liệu 2.000 dòng, mà là giao dịch đầu tiên được sinh ra, hạch toán đúng, nạp vào platform và đối soát thành công bằng test.

Tài liệu này là ý kiến/handoff của ChatGPT dựa trên bản rev 2 đã được cung cấp. Cấu trúc thư mục, cách phân vai, quy trình migration và vertical slice là đề xuất, chưa phải quyết định chính thức. Việc tách file và triển khai chưa được thực hiện trong tài liệu này. Không kiểm chứng độc lập các nguồn pháp lý/ngân hàng và không chốt technology stack. Các điều chỉnh nhỏ về mapping, bảo toàn ID, data products và kiểm tra migration được bổ sung để Claude thực hiện an toàn hơn; chúng không thay đổi business rules của baseline.
