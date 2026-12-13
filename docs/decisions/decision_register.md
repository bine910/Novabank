# Decision Register

> **Trạng thái:** Accepted (baseline rev 2); D-15–D-25 Open; D-07 là bài tập  
> **Nguồn migration:** proposal rev 2 mục 13.1–13.7, 13.10, 13.14, 13.15

File này ghi **quyết định, trạng thái và nơi định nghĩa**. Nội dung đầy đủ của mỗi quyết định nằm ở spec trong cột "Định nghĩa chính thức". Việc cần làm nằm ở [backlog.md](../backlog.md), không ở đây.

Quy ước: giữ nguyên mã, không đánh số lại. Không ghi ngày phê duyệt khi không có bằng chứng; cột "Baseline" cho biết quyết định xuất hiện từ phiên bản nào.

| ID | Quyết định | Trạng thái | Baseline | Định nghĩa chính thức | Ghi chú |
|---|---|---|---|---|---|
| D-01 | Giờ chốt sổ | Accepted | v0.3 (13.1–13.7) | [eod_processing.md](../domain/eod_processing.md) | Lý do: Ngân hàng số phục vụ 24/7 nên sổ phải chốt mỗi ngày; nhưng quyết toán liên ngân hàng và kênh chuyển thường chỉ chạy ngày làm việc, tạo ra độ vênh cần đối soát |
| D-02 | Lãi suất, phí | Accepted | v0.3 (13.1–13.7) | [product_rules.md](../domain/product_rules.md) | Lý do: Bám diễn biến thị trường Việt Nam năm 2026; lãi suất thay đổi theo thời gian để luyện SCD2 cho bảng sản phẩm |
| D-03 | Đồng tiền, VAT | Accepted | v0.3 (13.1–13.7) | [scope.md](../scope.md) | Lý do: Biểu phí ngân hàng thường ghi "chưa gồm VAT", nên mở rộng sau là tự nhiên |
| D-04 | Phạm vi MVP | Accepted | v0.3 (13.1–13.7) | [scope.md](../scope.md) | Lý do: Hai quy định đang áp dụng thật, tạo ra giao dịch treo qua cuối tuần và giao dịch bị chặn |
| D-05 | Lịch mô phỏng | Accepted | v0.3 (13.1–13.7) | [scope.md](../scope.md) | Lý do: Bao trọn: chốt sổ cuối năm 31/12/2025, Tết, 30/4–1/5, 2/9, và hai lần đổi lãi suất năm 2026 |
| D-06 | Quy tắc "cùng một khách hàng" | Accepted | v0.3 (13.1–13.7) | [data_ownership.md](../data/data_ownership.md) | Lý do: Từ 2025 tài khoản phải gắn CCCD gắn chip, nên dữ liệu cũ còn CMND là lỗi tự nhiên của ngân hàng thật |
| D-07 | Bút toán EV03–EV16 | Exercise (bài tập, không phải quyết định) | v0.3 (13.1–13.7) | [accounting_spec.md](../domain/accounting_spec.md) | Danh sách bài tập đã mở rộng thành EV00, EV03–EV16, EV19–EV22, EV24, EV26 (ghi chú mục 2.5 rev 2); Lý do: Đây là kiến thức nền, không phải lựa chọn |
| D-08 | Scale | Accepted | v0.3 (13.1–13.7) | [scale_profiles.md](../simulator/scale_profiles.md) |  |
| D-09 | Chế độ sinh | Accepted | v0.3 (13.1–13.7) | [simulation_spec.md](../simulator/simulation_spec.md) |  |
| D-10 | Hệ thống nguồn MVP | Accepted | v0.3 (13.1–13.7) | [source_systems.md](../data/source_systems.md) |  |
| D-11 | ID và timezone | Accepted | v0.3 (13.1–13.7) | [source_systems.md](../data/source_systems.md) |  |
| D-12 | Kịch bản lỗi | Accepted | v0.3 (13.1–13.7) | [chaos_scenarios.md](../simulator/chaos_scenarios.md) |  |
| D-13 | Ground truth | Accepted | v0.3 (13.1–13.7) | [ground_truth.md](../simulator/ground_truth.md) |  |
| D-14 | Tái lập | Accepted | v0.3 (13.1–13.7) | [simulation_spec.md](../simulator/simulation_spec.md) |  |
| D-15 | Ngôn ngữ viết simulator | Open (Bình chọn) | v0.3 (13.6) | Chưa có; ADR khi chốt | Tên điểm quyết định lấy từ danh sách ngày 04/12/2026, không có trong rev 2 |
| D-16 | Database cho các hệ thống nguồn | Open (Bình chọn) | v0.3 (13.6) | Chưa có; ADR khi chốt | Tên điểm quyết định lấy từ danh sách ngày 04/12/2026, không có trong rev 2 |
| D-17 | Cách lấy dữ liệu từ nguồn | Open (Bình chọn) | v0.3 (13.6) | Chưa có; ADR khi chốt | Tên điểm quyết định lấy từ danh sách ngày 04/12/2026, không có trong rev 2 |
| D-18 | Nơi lưu trữ (warehouse hay data lake) | Open (Bình chọn) | v0.3 (13.6) | Chưa có; ADR khi chốt | Tên điểm quyết định lấy từ danh sách ngày 04/12/2026, không có trong rev 2 |
| D-19 | Định dạng bảng trong lake | Open (Bình chọn) | v0.3 (13.6) | Chưa có; ADR khi chốt | Tên điểm quyết định lấy từ danh sách ngày 04/12/2026, không có trong rev 2 |
| D-20 | Engine xử lý, transform | Open (Bình chọn) | v0.3 (13.6) | Chưa có; ADR khi chốt | Tên điểm quyết định lấy từ danh sách ngày 04/12/2026, không có trong rev 2 |
| D-21 | Warehouse, query engine | Open (Bình chọn) | v0.3 (13.6) | Chưa có; ADR khi chốt | Tên điểm quyết định lấy từ danh sách ngày 04/12/2026, không có trong rev 2 |
| D-22 | Orchestration | Open (Bình chọn) | v0.3 (13.6) | Chưa có; ADR khi chốt | Tên điểm quyết định lấy từ danh sách ngày 04/12/2026, không có trong rev 2 |
| D-23 | Data quality | Open (Bình chọn) | v0.3 (13.6) | Chưa có; ADR khi chốt | Tên điểm quyết định lấy từ danh sách ngày 04/12/2026, không có trong rev 2 |
| D-24 | Serving, BI | Open (Bình chọn) | v0.3 (13.6) | Chưa có; ADR khi chốt | Tên điểm quyết định lấy từ danh sách ngày 04/12/2026, không có trong rev 2 |
| D-25 | Hạ tầng | Open (Bình chọn) | v0.3 (13.6) | Chưa có; ADR khi chốt | Tên điểm quyết định lấy từ danh sách ngày 04/12/2026, không có trong rev 2 |
| D-26 | Tiêu chí hoàn thành MVP | Accepted | v0.3 (13.1–13.7) | [definition_of_done.md](../requirements/definition_of_done.md) | Sửa theo review v0.3 |
| D-27 | Vị trí so với roadmap | Accepted | v0.3 (13.1–13.7) | [roadmap.md](../roadmap.md) |  |
| D-28 | Quan hệ với fraud-detection | Accepted | v0.3 (13.1–13.7) | [scope.md](../scope.md) |  |
| D-29 | Repo | Accepted | v0.3 (13.1–13.7) | Tại file này |  |
| D-30 | Trạng thái đầu kỳ | Accepted | v0.4-draft (13.10) | [opening_balance.md](../simulator/opening_balance.md) | Bổ sung 13/12/2026 (Bình quyết): TK 5010, 4590 đầu kỳ = 0 |
| D-31 | Mô hình giao dịch | Accepted | v0.4-draft (13.10) | [transaction_lifecycle.md](../domain/transaction_lifecycle.md), [data_ownership.md](../data/data_ownership.md) | Phần trạng thái **superseded** bởi D-44; thêm quy tắc request tại quầy (13.15) |
| D-32 | Đối soát | Accepted | v0.4-draft (13.10) | [reconciliation_spec.md](../domain/reconciliation_spec.md) | Manifest theo D-48; sửa câu hỏi REQ-01 (13.15) |
| D-33 | Mô hình thời gian | Accepted | v0.4-draft (13.10) | [eod_processing.md](../domain/eod_processing.md) | Thêm ngoại lệ D-45(a) (13.15) |
| D-34 | Tính lãi | Accepted | v0.4-draft (13.10) | [product_rules.md](../domain/product_rules.md) |  |
| D-35 | Tính phí | Accepted | v0.4-draft (13.10) | [product_rules.md](../domain/product_rules.md) |  |
| D-36 | Tách trạng thái | Accepted | v0.4-draft (13.10) | [product_rules.md](../domain/product_rules.md) |  |
| D-37 | Sửa KPI | Accepted | v0.4-draft (13.10) | [kpi_dictionary.md](../requirements/kpi_dictionary.md) | Grain và kỳ báo cáo theo D-44 (13.15) |
| D-38 | Tỷ trọng kênh MVP | Accepted | v0.4-draft (13.10) | [scale_profiles.md](../simulator/scale_profiles.md) |  |
| D-39 | Bất biến tài chính | Accepted | v0.4-draft (13.10) | [data_quality_rules.md](../quality/data_quality_rules.md) |  |
| D-40 | Phát hiện, sửa, phục hồi | Accepted | v0.4-draft (13.10) | [recovery_spec.md](../quality/recovery_spec.md) |  |
| D-41 | Quy mô | Accepted | v0.4-draft (13.10) | [scale_profiles.md](../simulator/scale_profiles.md) |  |
| D-42 | Kết chuyển cuối năm | Accepted | v0.4-draft (13.10) | [accounting_spec.md](../domain/accounting_spec.md), [opening_balance.md](../simulator/opening_balance.md) | EV00 gồm P&L lũy kế 01–11/2025 (13.15) |
| D-43 | Ràng buộc thanh khoản | Accepted | rev 2 (13.14) | [data_quality_rules.md](../quality/data_quality_rules.md), [eod_processing.md](../domain/eod_processing.md), [simulation_spec.md](../simulator/simulation_spec.md), [accounting_spec.md](../domain/accounting_spec.md) | Định nghĩa được tách theo trách nhiệm sang 4 file |
| D-44 | Ba trục trạng thái (thay phần trạng thái của D-31) | Accepted | rev 2 (13.14) | [transaction_lifecycle.md](../domain/transaction_lifecycle.md), [business_requirements.md](../requirements/business_requirements.md), [kpi_dictionary.md](../requirements/kpi_dictionary.md) |  |
| D-45 | Thứ tự EOD | Accepted | rev 2 (13.14) | [eod_processing.md](../domain/eod_processing.md) |  |
| D-46 | Trùng giao nhận và trùng thực thi | Accepted | rev 2 (13.14) | [chaos_scenarios.md](../simulator/chaos_scenarios.md) |  |
| D-47 | Ranh giới phục hồi | Accepted | rev 2 (13.14) | [recovery_spec.md](../quality/recovery_spec.md) |  |
| D-48 | Tính đầy đủ dữ liệu | Accepted | rev 2 (13.14) | [completeness_spec.md](../quality/completeness_spec.md), [reconciliation_spec.md](../domain/reconciliation_spec.md), [ground_truth.md](../simulator/ground_truth.md) |  |

## D-29 — Repo (định nghĩa tại đây)

**D-29 — Repo.** Repo mới. Cấu trúc thư mục chốt sau khi chọn tech stack; phần tài liệu đặt trong `docs/`, mỗi quyết định kiến trúc một file ADR

## Số hiệu không chính thức

Review v0.4 của ChatGPT đề xuất các mã D-43 đến D-53 với nội dung khác. Các mã đó **không** phải quyết định của dự án. D-43–D-48 ở bảng trên là quyết định rev 2. Cách gộp đề xuất của review (13.15): D-43 của review vào D-30 + D-39 + D-43; D-46 của review vào 13.12; D-47 của review vào D-48; D-52 của review vào D-42; D-53 của review vào D-44. Đề xuất không nhận: Nghiêng về một engine cho cả Silver và Gold (A2.5): thuộc D-15 đến D-25, do Bình chọn.
