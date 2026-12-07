# Definition of Done cho MVP

> **Trạng thái:** Accepted (baseline rev 2)  
> **Nguồn migration:** proposal rev 2: mục 13.8, D-26

**D-26 — Tiêu chí hoàn thành MVP.** Xem các tiêu chí bên dưới

MVP được coi là xong khi đạt đủ 8 tiêu chí:

1. **Simulator đúng:** ground truth thỏa 4 bất biến ở D-39.
2. **Tái lập được:** chạy 2 lần cùng seed và config ra checksum giống nhau. Checksum chỉ tính trên dữ liệu nghiệp vụ, loại trừ metadata như thời gian chạy.
3. **Hai chế độ chạy:** backfill toàn bộ lịch sử, và chạy hằng ngày cho business date mới.
4. **Idempotent:** chạy lại cùng input thì dữ liệu nghiệp vụ không đổi; input thay đổi hợp lệ thì kết quả cập nhật theo.
5. **Trả lời được REQ-01 đến REQ-06,** mỗi yêu cầu có bảng hoặc query, test và bằng chứng. REQ-06 trả kết quả dưới 60 giây ở mức S trên cấu hình máy ghi trong README.
6. **Xử lý lỗi đúng theo bảng kết quả mong đợi ở chaos_scenarios.md.** Mỗi loại lỗi đo **riêng** precision và recall, không gộp thành một tỷ lệ chung. Mục tiêu: 100% cho C-01A, C-03, C-05, C-06A, C-07, C-09, C-10, C-11; precision và recall ≥ 95% cho C-08.
7. **Đúng tiền:** 0 journal không cân lọt vào báo cáo chính thức. Sau khi phục hồi các lỗi phục hồi được, số dư tiền gửi khớp ground truth đến từng đồng. Báo cáo dính lỗi không phục hồi được phải mang nhãn `INCOMPLETE`.
8. **Người khác chạy được:** clone repo, làm theo README là chạy được; có sơ đồ kiến trúc và Decision Log.

> Tiêu chí 5 vẫn ghi "REQ-01 đến REQ-06" trong khi REQ-09 đã là MVP. Chưa sửa, chờ Bình quyết (CF-02). Kết quả mong đợi từng kịch bản lỗi: [chaos_scenarios.md](../simulator/chaos_scenarios.md).
