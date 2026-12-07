# Quy tắc sinh dữ liệu (hành vi khách hàng)

> **Trạng thái:** Accepted (baseline rev 2)  
> **Nguồn migration:** proposal rev 2: mục 2.2 (bảng phân khúc và ghi chú SCD)

## Phân khúc khách hàng

| Phân khúc | Tỷ trọng | Thu nhập/tháng | Hành vi chính |
|---|---:|---|---|
| Sinh viên | 15% | 2–5 triệu, gia đình chuyển đầu tháng | Nhiều giao dịch nhỏ, số dư thấp nên hay bị thu phí quản lý |
| Nhân viên văn phòng | 45% | 10–35 triệu, lương ngày 5 hoặc ngày 10 | Chi tiêu dồn vào tuần đầu sau lương, thanh toán hóa đơn, một phần mở TD |
| Hộ kinh doanh | 15% | Không cố định | Nhận nhiều khoản nhỏ liên tục qua QR, rút tiền mặt thường xuyên |
| Khách hàng ưu tiên | 5% | Trên 80 triệu | Số dư lớn, nhiều sổ TD, giao dịch giá trị lớn |
| Hưu trí | 20% | 5–10 triệu, lương hưu ngày cố định | Ít giao dịch, rút tiền mặt tại quầy, ưa gửi có kỳ hạn |

- Khách hàng thay đổi địa chỉ, số điện thoại, phân khúc theo thời gian: đây là nguồn dữ liệu cho SCD Type 2.

Vòng đời và trạng thái tài khoản: [product_rules.md](../domain/product_rules.md). Chỉ số hiệu chỉnh: [scale_profiles.md](scale_profiles.md).
