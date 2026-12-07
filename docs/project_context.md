# Bối cảnh dự án

> **Trạng thái:** Accepted (baseline rev 2)  
> **Nguồn migration:** proposal rev 2: Mục tiêu dự án, mục 1, mục 6.4, mục 12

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

## Bối cảnh doanh nghiệp giả định

**NovaBank Vietnam** là một ngân hàng thương mại cổ phần giả định, tập trung vào **ngân hàng bán lẻ**, đang chuyển đổi từ ngân hàng truyền thống sang ngân hàng số.

### Quy mô

| Chỉ tiêu | Quy mô đầy đủ (giả định) |
|---|---:|
| Khách hàng | 2.000.000 |
| Chi nhánh | 120 |
| Tài khoản ngân hàng | 3.500.000 |
| Giao dịch mỗi ngày | 500.000 |
| Giao dịch mỗi năm | 182.500.000 |
| Dữ liệu lịch sử | 3 năm |

> Đây là quy mô của "ngân hàng thật" trong câu chuyện. Simulator sẽ chạy ở các mức nhỏ hơn nhưng giữ nguyên tỷ lệ (khoảng 0,25 giao dịch/khách hàng/ngày).

### Giả định vận hành

Mỗi giả định được định nghĩa chính thức ở một file duy nhất:

| Hạng mục | Định nghĩa chính thức |
|---|---|
| Giai đoạn mô phỏng, đồng tiền, kênh giao dịch | [scope.md](scope.md) |
| Ngày hạch toán (business date), batch GL sau EOD | [eod_processing.md](domain/eod_processing.md) |
| Quyết toán liên ngân hàng, lệnh từ 500 triệu | [transaction_lifecycle.md](domain/transaction_lifecycle.md) (BR-04, BR-12) |
| Lưu trữ tiền và làm tròn lãi | [product_rules.md](domain/product_rules.md) (D-34) |

### Vấn đề hiện tại (pain points)

Các hệ thống được xây ở những thời điểm khác nhau, công nghệ khác nhau, chưa có nền tảng dữ liệu tập trung. Mỗi phòng ban tự trích xuất dữ liệu và làm báo cáo Excel, dẫn đến các vấn đề sau:

| Mã | Vấn đề | Nguyên nhân | Hậu quả |
|---|---|---|---|
| P1 | Số tổng tiền gửi lệch giữa các phòng ban | Khối Bán lẻ lấy số dư từ Core lúc 17:00, Kế toán lấy từ GL sau EOD; ngoài ra có ngày GL nhận thiếu hoặc trùng batch từ Core | Mỗi cuối tháng mất 2–3 ngày giải trình chênh lệch |
| P2 | Đối soát NAPAS làm thủ công | Vận hành tải file đối soát NAPAS mỗi sáng, so với Core bằng Excel (khoảng 3 giờ/ngày) | Giao dịch treo bị phát hiện chậm; khách khiếu nại "bị trừ tiền nhưng người nhận chưa nhận được" |
| P3 | Không đếm đúng khách hàng | CRM có hồ sơ trùng (một người mở tài khoản ở hai chi nhánh); mỗi phòng định nghĩa "khách hàng active" một kiểu | Số khách hàng trên báo cáo CEO và Marketing không khớp nhau |
| P4 | Truy vết kiểm toán chậm | Muốn biết "số dư tài khoản X ngày 31/12 gồm những giao dịch nào" phải nhờ IT query trên production | Mất vài ngày cho mỗi yêu cầu, rủi ro ảnh hưởng hệ thống đang chạy |
| P5 | Gian lận phát hiện muộn | Fraud team xem báo cáo T+1 | Tiền đã bị chuyển đi trước khi phát hiện (thuộc v3) |
| P6 | Không biết hiệu quả từng sản phẩm | Chi phí lãi và thu phí chỉ có số tổng trên GL | Không tách được theo sản phẩm, phân khúc |

Bạn được tuyển vào đội **Data Platform Engineering**. Mỗi yêu cầu ở business_requirements.md phải giải quyết ít nhất một vấn đề trong bảng trên.

## Trách nhiệm của Data Engineer

- Giao dịch không bị ghi nhận hai lần vào dữ liệu nghiệp vụ.
- Tổng Debit luôn bằng tổng Credit trong bút toán hoàn chỉnh, đối với ví dụ cùng đồng tiền này.
- Số dư tài khoản khớp với lịch sử hạch toán.
- Các giao dịch đến muộn vẫn được xử lý chính xác.
- Có thể replay pipeline mà không làm sai lệch số liệu tài chính.

Đây là điểm khác biệt giữa project ETL thông thường và Banking Data Engineering.

## Phân vai trong dự án (Option B+)

Bình chọn Option B+ ngày 07/12/2026. Bảng phân vai cũ ở mục 12 của proposal (ChatGPT đóng mọi vai) đã được thay bằng bảng dưới, lấy nguyên văn từ handoff.

| Công việc | Trách nhiệm |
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

## Mục tiêu cuối cùng

Mục tiêu cuối cùng là khi đi phỏng vấn Data Engineer trong lĩnh vực Banking & Finance, người thực hiện không chỉ giải thích được pipeline chạy như thế nào, mà còn giải thích được **tại sao pipeline đó phải tồn tại và nó đang giải quyết vấn đề kinh doanh gì**.
