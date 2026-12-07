# Danh mục tài khoản sổ cái (Chart of Accounts)

> **Trạng thái:** Accepted (baseline rev 2)  
> **Nguồn migration:** proposal rev 2: mục 2.3

> Mã giả định, tham khảo cấu trúc hệ thống tài khoản kế toán ngân hàng. Chỉ đủ dùng cho MVP.

| Mã | Tên tài khoản | Loại |
|---|---|---|
| 1010 | Tiền mặt tại quỹ chi nhánh | Tài sản |
| 1110 | Tiền gửi tại Ngân hàng Nhà nước | Tài sản |
| 1900 | Tài sản ngoài phạm vi MVP (cho vay, đầu tư; số dư gần như cố định) | Tài sản |
| 4210 | Tiền gửi không kỳ hạn của khách hàng (CASA) | Nợ phải trả |
| 4220 | Tiền gửi có kỳ hạn của khách hàng (TD) | Nợ phải trả |
| 4910 | Lãi phải trả cho tiền gửi | Nợ phải trả |
| 4590 | Phải trả đơn vị thu hộ hóa đơn | Nợ phải trả |
| 5010 | Trung gian thanh toán NAPAS (chờ quyết toán) | Trung gian |
| 7110 | Thu phí dịch vụ thanh toán | Thu nhập |
| 7120 | Thu phí quản lý tài khoản | Thu nhập |
| 8010 | Chi phí trả lãi tiền gửi | Chi phí |
| 6010 | Vốn chủ sở hữu | Vốn chủ sở hữu |
| 6910 | Lợi nhuận chưa phân phối | Vốn chủ sở hữu |

Ràng buộc số dư của từng tài khoản (không âm, TK 1900, TK 5010): [data_quality_rules.md](../quality/data_quality_rules.md). Cách hạch toán: [accounting_spec.md](accounting_spec.md).
