# Ground truth

> **Trạng thái:** Accepted (baseline rev 2)  
> **Nguồn migration:** proposal rev 2: D-13; câu cuối D-40 và D-48

**D-13 — Ground truth.** Lưu riêng, pipeline không bao giờ đọc, chỉ test đọc: số dư đúng từng tài khoản từng ngày; bảng `person_id` ↔ mọi mã khách hàng; trạng thái cuối cùng đúng của từng giao dịch; danh mục lỗi đã inject (mã lỗi, loại, khóa bị ảnh hưởng, ngày)

## Nguyên tắc sử dụng

- **Ground truth và danh mục lỗi không bao giờ là input của pipeline** (D-48).
- **Ground truth không bao giờ là nguồn phục hồi** (D-40).

Ground truth chỉ dùng để **đánh giá** simulator và pipeline.
