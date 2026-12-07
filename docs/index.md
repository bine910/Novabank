# NovaBank — Bản đồ tài liệu

Đây là danh sách tài liệu **đang có hiệu lực**. Mỗi quy tắc chỉ được định nghĩa ở một file; file khác dẫn link tới đó.

## Trạng thái tài liệu

| Nhãn | Ý nghĩa |
|---|---|
| Accepted | Đã chốt trong baseline rev 2. Sửa phải được Bình duyệt |
| Draft | Bản nháp, chờ Bình review |
| Exercise / TODO | Bài tập của Bình, AI không điền |
| [Đề xuất] | Thiết kế mới trong một Draft, chưa có trong baseline |
| Target | Kiến trúc hoặc mô hình mục tiêu, không phải MVP |
| Archive | Lịch sử, không phải nguồn nghiệp vụ |

## Danh mục

| Nhóm | File | Trạng thái |
|---|---|---|
| Bối cảnh | [project_context.md](project_context.md), [scope.md](scope.md), [roadmap.md](roadmap.md) | Accepted (vertical slice: Proposed) |
| Việc cần làm | [backlog.md](backlog.md) | Sống |
| Domain | [banking_overview.md](domain/banking_overview.md), [product_rules.md](domain/product_rules.md), [business_rules.md](domain/business_rules.md), [business_events.md](domain/business_events.md), [chart_of_accounts.md](domain/chart_of_accounts.md), [eod_processing.md](domain/eod_processing.md) | Accepted |
| Spec cốt lõi | [accounting_spec.md](domain/accounting_spec.md), [transaction_lifecycle.md](domain/transaction_lifecycle.md), [reconciliation_spec.md](domain/reconciliation_spec.md) | Draft |
| Yêu cầu | [business_requirements.md](requirements/business_requirements.md), [kpi_dictionary.md](requirements/kpi_dictionary.md), [definition_of_done.md](requirements/definition_of_done.md) | Accepted |
| Data product | [data_products.md](requirements/data_products.md) | Target / mock |
| Dữ liệu | [source_systems.md](data/source_systems.md), [data_ownership.md](data/data_ownership.md) | Accepted |
| Dữ liệu (mục tiêu) | [conceptual_erd.md](data/conceptual_erd.md) | Target |
| Simulator | [simulation_spec.md](simulator/simulation_spec.md), [generation_rules.md](simulator/generation_rules.md), [scale_profiles.md](simulator/scale_profiles.md), [opening_balance.md](simulator/opening_balance.md), [ground_truth.md](simulator/ground_truth.md), [chaos_scenarios.md](simulator/chaos_scenarios.md) | Accepted |
| Chất lượng | [data_quality_rules.md](quality/data_quality_rules.md), [recovery_spec.md](quality/recovery_spec.md), [completeness_spec.md](quality/completeness_spec.md) | Accepted |
| Kiến trúc | [target_architecture.md](architecture/target_architecture.md) | Target; D-15–D-25 Open |
| Quyết định | [decision_register.md](decisions/decision_register.md) | Accepted / Open |
| Tham khảo | [regulatory_references.md](references/regulatory_references.md), [banking_references.md](references/banking_references.md) | Accepted |
| Migration | [migration_report.md](migration_report.md) | Chờ Bình duyệt |
| Lịch sử | [archive/](archive/README.md) | Archive |

## Mã định danh được định nghĩa ở đâu

| Mã | Nơi định nghĩa |
|---|---|
| P1–P6 | [project_context.md](project_context.md) |
| BR-01–BR-12 | Chỉ mục [business_rules.md](domain/business_rules.md) (mỗi BR có một file chủ) |
| EV00–EV26 | Danh mục [business_events.md](domain/business_events.md); bút toán [accounting_spec.md](domain/accounting_spec.md) |
| REQ-01–REQ-09 | [business_requirements.md](requirements/business_requirements.md) |
| D-01–D-48 | [decision_register.md](decisions/decision_register.md) (trỏ tới spec chủ) |
| C-01A–C-11 | [chaos_scenarios.md](simulator/chaos_scenarios.md) |
| CF-xx | [backlog.md](backlog.md) |
| Q-ACC, Q-TL, Q-REC | Mục "Câu hỏi mở" của spec tương ứng |
| AT-ACC, TL, AT-REC | Mục test của spec tương ứng |

## Đọc theo nhiệm vụ

| Nhiệm vụ | Đọc |
|---|---|
| Làm bút toán | accounting_spec, chart_of_accounts, business_events, product_rules |
| Làm trạng thái giao dịch | transaction_lifecycle, business_rules, data_ownership |
| Đối soát | reconciliation_spec, data_ownership, completeness_spec, chaos_scenarios |
| EOD | eod_processing, product_rules, accounting_spec |
| Viết simulator | simulation_spec, generation_rules, scale_profiles, opening_balance, ground_truth, chaos_scenarios |

Không đọc archive trừ khi cần lịch sử. Số mục kiểu "13.x" trong nội dung quyết định là số mục của proposal rev 2 (archive); bảng ánh xạ ở [migration_report.md](migration_report.md).
