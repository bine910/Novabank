# Bất biến tài chính và ràng buộc dữ liệu

> **Trạng thái:** Accepted (baseline rev 2)  
> **Nguồn migration:** proposal rev 2: D-39, D-43 (câu về ràng buộc tài khoản)

File này là nơi định nghĩa chính thức các bất biến tài chính. Accounting spec, simulator và test tham chiếu tới đây.

**D-39 — Bất biến tài chính.** (1) Mọi journal cân. (2) Phương trình kế toán Tài sản = Nợ phải trả + Vốn chủ sở hữu (gồm lợi nhuận trong kỳ) đúng ở cuối mỗi business date. (3) Số dư từng tài khoản khách hàng = số dư đầu kỳ + Σ posting. (4) Chỉ tài khoản **khách hàng** (CASA, TD) không được âm; tài khoản trung gian 5010 được phép mang cả hai chiều

## Ràng buộc thanh khoản (D-43)

TK 1010 không âm **theo từng chi nhánh**; TK 1110 không âm; TK 1900 chỉ thay đổi qua sự kiện có quy tắc, không dùng để tự bù chênh lệch.

Test chấp nhận tương ứng: [accounting_spec.md, mục 12](../domain/accounting_spec.md).
