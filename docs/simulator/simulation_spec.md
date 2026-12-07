# Đặc tả simulator

> **Trạng thái:** Accepted (baseline rev 2)  
> **Nguồn migration:** proposal rev 2: mục 8, D-09, D-14, D-43 (câu về hiệu chỉnh dòng tiền và điều kiện dừng)

**D-09 — Chế độ sinh.** Cả hai: sinh lịch sử từ 01/12/2025 đến một ngày cắt, lưu trạng thái, sau đó chạy tiếp **từng business date** như đồng hồ thật. Nhờ vậy luyện được cả backfill lẫn incremental load

**D-14 — Tái lập.** Seed nằm trong file config. Cùng seed + cùng config phải ra dữ liệu giống hệt (kiểm bằng checksum)

## Thanh khoản trong simulator (D-43)

- Simulator hiệu chỉnh để dòng tiền về (lương, nhận liên ngân hàng) xấp xỉ dòng tiền đi.
- Nếu 1110 vẫn chạm ngưỡng âm thì coi là **tham số simulator sai** và dừng chạy, không tự bù.

Quy tắc điều chuyển tiền mặt EV26: [eod_processing.md](../domain/eod_processing.md). Ràng buộc không âm: [data_quality_rules.md](../quality/data_quality_rules.md).

## Tính thực tế của dữ liệu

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

> Danh sách "Kịch bản sự cố production" ở trên là ý tưởng ban đầu. Danh mục chính thức là [chaos_scenarios.md](chaos_scenarios.md); các ý tưởng chưa có mã C-xx được ghi vào backlog.

Tham số hành vi khách hàng: [generation_rules.md](generation_rules.md). Trạng thái đầu kỳ: [opening_balance.md](opening_balance.md).
