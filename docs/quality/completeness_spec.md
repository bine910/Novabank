# Tính đầy đủ dữ liệu

> **Trạng thái:** Accepted (baseline rev 2)  
> **Nguồn migration:** proposal rev 2: D-48 (câu 1 và 3)

- Mỗi nguồn file có manifest độc lập: partition mong đợi, số dòng, checksum, và xác nhận rõ "0 dòng" khi không có dữ liệu.
- Nhãn `INCOMPLETE` chỉ gắn cho data product phụ thuộc nguồn bị thiếu, dựa trên bảng phụ thuộc.

Phần manifest riêng của GL (checksum, aggregation key): [reconciliation_spec.md](../domain/reconciliation_spec.md). Nguyên tắc ground truth: [ground_truth.md](../simulator/ground_truth.md).

> Bảng phụ thuộc giữa data product và nguồn chưa có (backlog).
