# Mức scale và chỉ số hiệu chỉnh

> **Trạng thái:** Accepted (baseline rev 2)  
> **Nguồn migration:** proposal rev 2: D-08, D-41, 13.3 (calibration), D-38

**D-08 — Scale.** Mức **S** cho MVP: 20.000 khách hàng, 12 tháng, khoảng 5.000 giao dịch/ngày (≈1,8 triệu giao dịch). Mức **XS** (1.000 khách, 3 tháng) để dev và test

**D-41 — Quy mô.** Giữ định nghĩa XS/S/M như D-08 (M = 200.000 khách, 3 năm). Dùng công thức ước tính số bản ghi của review, bổ sung: dự chi lãi chi tiết ở Core ≈ số tài khoản × số ngày (≈ 12,8 triệu dòng ở mức S), nhiều ngang daily balance snapshot

## Chỉ số hiệu chỉnh (calibration)

dữ liệu sinh ra phải "trông giống thật" ở các mức sau, nếu lệch thì chỉnh tham số simulator:

| Chỉ số | Mục tiêu |
|---|---|
| Tỷ lệ CASA | 20–25% (thấp hơn nhóm dẫn đầu thị trường, quanh 32–35%) |
| Tỷ lệ giao dịch chuyển tiền online trên 10 triệu | Khoảng 11% |
| Tỷ trọng kênh (MVP) | Mobile 78%, Internet 12%, Quầy 10% (D-38) |

**D-38 — Tỷ trọng kênh MVP.** Mobile 78%, Internet 12%, Quầy 10%, chỉ tính giao dịch do khách khởi tạo. Giao dịch hệ thống (lãi, phí) không tính vào tỷ trọng kênh

Công thức ước tính số bản ghi mà D-41 tham chiếu (review v0.3 mục 5):

```text
accounts = customers * 1.75
transactions = customers * 0.25 * days
balance_snapshots = accounts * days
estimated_journal_lines = transactions * 2.5
```
