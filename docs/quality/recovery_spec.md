# Phát hiện, sửa và phục hồi

> **Trạng thái:** Accepted (baseline rev 2)  
> **Nguồn migration:** proposal rev 2: D-40, D-47

**D-40 — Phát hiện, sửa, phục hồi.** Mỗi kịch bản lỗi có kết quả mong đợi riêng (bảng kết quả mong đợi ở chaos_scenarios.md). Lỗi phục hồi được khi có nguồn hợp lệ để lấy lại (Core giữ GL interface nên batch GL mất thì nạp lại được). Lỗi không phục hồi được thì quarantine, cảnh báo và đánh dấu báo cáo `INCOMPLETE`, không tự sinh dữ liệu thay thế. **Ground truth không bao giờ là nguồn phục hồi**

**D-47 — Ranh giới phục hồi.** Platform **chỉ đọc** nguồn, không sửa Core hay GL. C-05 nghĩa là GL thật sự không nhận được batch: một script "người vận hành nguồn" (mô phỏng người có quyền) phát lại batch từ GL interface vào GL, sau đó platform nạp lại. Trường hợp platform tự nạp thiếu chỉ cần nạp lại; đây là bài test idempotency, không phải kịch bản lỗi

Kết quả mong đợi theo từng kịch bản: [chaos_scenarios.md](../simulator/chaos_scenarios.md).
