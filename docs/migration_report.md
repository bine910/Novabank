# Báo cáo migration tài liệu

> **Trạng thái:** Chờ Bình duyệt. Sau khi duyệt có thể chuyển vào `archive/`.  
> **Ngày thực hiện:** 07/12/2026  
> **Người thực hiện:** Claude, theo handoff mục 11 (Option B+)

## 1. Baseline

| Mục | Giá trị |
|---|---|
| File nguồn | `NovaBank_DE_Project.md`, v0.4-draft rev 2 |
| Số dòng | 876 |
| Có mục 13.14–13.15 | Có |
| Có EV00–EV26 | Có (27 event) |
| SHA-256 | `aa61e7c5611eaa15836438f40ada052c933e61a0ceb7c00b5247d6335acc9032` |
| Bản lưu | [archive/proposals/proposal_v0.4_rev2.md](archive/proposals/proposal_v0.4_rev2.md), trùng khớp checksum với file nguồn |

Review cũ không được dùng làm nguồn nghiệp vụ. Chỉ hai danh sách được D-33 và D-45 chấp nhận bằng tham chiếu được chép từ review (xem mục 5, CF-03).

## 2. File đã tạo

**Gốc repo:** `README.md`, `AGENTS.md`, `CLAUDE.md`, `CHANGELOG.md`, `.gitignore`.

**docs/:** `index.md`, `project_context.md`, `scope.md`, `roadmap.md`, `backlog.md`, `migration_report.md`.

| Thư mục | File |
|---|---|
| `domain/` | banking_overview, product_rules, business_rules, business_events, chart_of_accounts, eod_processing, **accounting_spec**, **transaction_lifecycle**, **reconciliation_spec** |
| `requirements/` | business_requirements, kpi_dictionary, data_products, definition_of_done |
| `data/` | source_systems, data_ownership, conceptual_erd |
| `simulator/` | simulation_spec, generation_rules, scale_profiles, opening_balance, ground_truth, chaos_scenarios |
| `quality/` | data_quality_rules, recovery_spec, completeness_spec |
| `architecture/` | target_architecture |
| `decisions/` | decision_register |
| `references/` | regulatory_references, banking_references |
| `archive/` | README, SHA256SUMS, proposals/ (2 file), reviews/ (3 file) |

**Chưa tạo** (theo handoff mục 6.1 và 6.3, chỉ tạo file có nội dung): glossary, operational_erd, data_dictionary, contracts/, non_functional_requirements, traceability_matrix, mvp_architecture, technology_stack, adr/, testing_strategy. Đã ghi ở [backlog.md](backlog.md), mục 5.

## 3. Ánh xạ nội dung

| Mục trong rev 2 | File đích |
|---|---|
| Khối tiêu đề, mục lục | `README.md`, `index.md` (thay thế) |
| Mục tiêu dự án | `project_context.md` |
| 1, 1.1, 1.3 | `project_context.md` |
| 1.2 | `project_context.md` (bảng link). Từng dòng: giai đoạn, đồng tiền, kênh → `scope.md`; business date → D-01 ở `eod_processing.md`; quyết toán → `transaction_lifecycle.md` (nguyên văn); batch GL → `eod_processing.md`; lưu trữ tiền → `accounting_spec.md` và D-34 (CF-04) |
| 2 (mở đầu, bảng domain) | `domain/banking_overview.md` |
| 2.1 | `domain/product_rules.md`; dòng "Ngoài phạm vi MVP" → `scope.md` |
| 2.2 bảng phân khúc, ghi chú SCD | `simulator/generation_rules.md` (lệch mapping, MR-01) |
| 2.2 vòng đời tài khoản, "giao dịch chủ động" | `domain/product_rules.md` |
| 2.3 | `domain/chart_of_accounts.md` |
| 2.4 | `domain/business_rules.md` (chỉ mục) + file chủ của từng BR |
| 2.5 | `domain/business_events.md` (danh mục) + `domain/accounting_spec.md` mục 6 (bút toán) |
| 3, REQ-01–REQ-09, 3.2 | `requirements/business_requirements.md` |
| 3.1 | `requirements/kpi_dictionary.md` |
| 4 | `data/source_systems.md` (đánh dấu Target) |
| 5 | `data/conceptual_erd.md` (đánh dấu Target) |
| 6.1, 6.3 | `domain/accounting_spec.md` mục 11 |
| 6.2 | `domain/transaction_lifecycle.md` mục 8 (đánh dấu ví dụ cũ) |
| 6.4 | `project_context.md` |
| 7 | `architecture/target_architecture.md` (Target, công nghệ là ứng viên) |
| 8 | `simulator/simulation_spec.md` |
| 9 | `requirements/data_products.md` (Target / mock) |
| 10 | `roadmap.md` |
| 11 | `scope.md` |
| 12 | Mục tiêu cuối → `project_context.md`; câu hỏi học → `backlog.md` mục 7; bảng phân vai cũ → thay bằng bảng Option B+ |
| 13.1–13.7, 13.10, 13.14 | `decisions/decision_register.md` + spec chủ của từng D |
| 13.3 | Lãi suất, biểu phí → `product_rules.md`; calibration → `simulator/scale_profiles.md` |
| 13.4 | `data/source_systems.md` |
| 13.5 + 13.13 | `simulator/chaos_scenarios.md` (gộp thành một bảng, giữ nguyên mọi ô) |
| 13.8 | `requirements/definition_of_done.md` |
| 13.9 | `references/regulatory_references.md` (nguồn pháp lý), `references/banking_references.md` (nguồn thị trường) |
| 13.11 | `references/regulatory_references.md` |
| 13.12 | `data/data_ownership.md` |
| 13.15 | Đã áp dụng vào spec chủ; ghi chú ở register |
| Dòng trạng thái cuối file | Không chuyển |

## 4. Kiểm tra mã định danh

Bằng script so sánh tập mã trong baseline và trong mọi file không thuộc archive:

| Kết quả | Chi tiết |
|---|---|
| Mã trong baseline | 107 |
| Thiếu trong tài liệu mới | **Không có** |
| Mã mới xuất hiện | D-16 đến D-24. Baseline chỉ ghi dạng khoảng "D-15–D-25"; register liệt kê từng mã |
| P1–P6, BR-01–BR-12, EV00–EV26, REQ-01–REQ-09, D-01–D-48 | Đủ |
| C-01A, C-02–C-05, C-06A, C-07–C-11 | Đủ; C-06B ghi ở backlog theo D-46 |
| Mã D-43–D-53 của review v0.4 | Không dùng làm quyết định; ghi chú ở register |

Các dòng bảng nguyên văn: mọi dòng BR, REQ, C của baseline có mặt nguyên văn, trừ các dòng sửa có chủ đích ở mục 5.

## 5. Nội dung đã hợp nhất hoặc sửa chữ

Không thay đổi business rule. Các thay đổi dưới đây đều là áp dụng quyết định đã chốt, hoặc sửa tham chiếu:

| # | Thay đổi | Căn cứ |
|---|---|---|
| 1 | REQ-03 viết lại thành hai danh sách | D-44 (đã chốt) nêu rõ REQ-03 tách hai danh sách |
| 2 | Ghi chú KPI "Chênh lệch đối soát" đổi từ "phải truy ra từng giao dịch" sang giới hạn bằng chứng của REQ-01 | D-32 sửa theo 13.15 |
| 3 | Quy tắc business date hiện hành = D-33 + ngoại lệ D-45(a) | 13.15 |
| 4 | D-31: phần trạng thái đánh dấu bị D-44 thay; thêm quy tắc request tại quầy | 13.15 |
| 5 | EV00 gồm P&L lũy kế 01–11/2025 | D-42 sửa theo 13.15 |
| 6 | Tham chiếu số mục cũ trong nội dung quyết định được đổi sang tên file (ví dụ "xem 13.11" → "xem regulatory_references.md"; "Xem bảng 13.5" → "Xem bảng bên dưới"). Ảnh hưởng nguyên văn BR-08, BR-11, BR-12, D-02, D-04, D-07, D-11, D-12, D-26, D-31, D-37, D-40, D-41 | Sửa tham chiếu |
| 7 | Bảng business events bỏ cột bút toán; bút toán chỉ ở accounting_spec | SSOT |
| 8 | Bảng 13.5 và 13.13 gộp thành một bảng | SSOT |
| 9 | Quyết định nhiều khía cạnh được tách theo câu sang đúng file chủ: D-43 (4 file), D-44 (3 file), D-48 (3 file) | Handoff mục 5 |

**Quy tắc bị thay thế (chỉ còn trong archive):** chuỗi trạng thái của D-31; chuỗi trạng thái trong cột hệ quả BR-04 (giữ nguyên văn, có ghi chú); bảng phân vai mục 12.

## 6. Điểm lệch so với mapping của handoff (cần Bình duyệt)

| ID | Điểm lệch | Lý do |
|---|---|---|
| MR-01 | Bảng phân khúc khách hàng (2.2) vào `simulator/generation_rules.md` thay vì `product_rules.md` | Đây là tham số hành vi để sinh dữ liệu, không phải quy tắc sản phẩm |
| MR-02 | D-38 (tỷ trọng kênh) vào `scale_profiles.md` thay vì `product_rules.md` | Mapping vừa xếp D-38 vào product_rules vừa xếp calibration vào scale_profiles; chọn một nơi |
| MR-03 | Bảy trường thời gian (D-33) và tám bước EOD (D-45) chép từ review v0.3, v0.4 vào `eod_processing.md` | Hai quyết định chấp nhận nội dung bằng tham chiếu; nếu không chép, nội dung đã chốt chỉ nằm trong archive (CF-03) |
| MR-04 | Tên các điểm quyết định D-15–D-25 lấy từ danh sách trong trao đổi ngày 04/12/2026 | Rev 2 chỉ ghi "D-15 đến D-25: Bình chọn" |
| MR-05 | Archive thêm `proposal_v0.1_original.md` | Giữ đủ lịch sử |
| MR-06 | Các spec Draft trích nguyên văn BR và D đã chốt. Phần đó vẫn là Accepted; chỉ ô TODO và chỗ ghi [Đề xuất] là nháp | Tránh hiểu nhầm trạng thái |
| MR-07 | Thiết kế mới đánh dấu [Đề xuất]: định nghĩa 5 loại chênh lệch, trạng thái "chờ batch", đầu ra đối soát, kiểm tra số dư TK 5010 (reconciliation_spec); cấu trúc journal (accounting_spec mục 5) | Chưa có trong baseline |

## 7. Xung đột và câu hỏi chờ Bình quyết

Xung đột CF-01 đến CF-07: [backlog.md](backlog.md), mục 2. Câu hỏi mở trong spec: Q-ACC-01–03, Q-TL-01–03, Q-REC-01–04.

## 8. TODO và trạng thái spec

| Spec | Trạng thái | Phần TODO |
|---|---|---|
| accounting_spec.md | Draft | 20 event có bút toán TODO; 6 event N/A; EV05 đã xác nhận (đủ 27) |
| transaction_lifecycle.md | Draft | Bảng tổ hợp trạng thái; ma trận chuyển trạng thái (3 dòng khung từ handoff); kết quả TL-01, TL-04 |
| reconciliation_spec.md | Draft (AI viết) | Toàn bộ chờ review; 4 câu hỏi mở |

## 9. Link và toàn vẹn

- Link tương đối trong mọi file không thuộc archive: kiểm bằng script, **không có link hỏng**.
- Archive: `cd docs/archive && sha256sum -c SHA256SUMS` cho kết quả OK với cả 5 file.
- `AGENTS.md` và `index.md` ghi rõ không nạp archive làm nguồn mặc định.
