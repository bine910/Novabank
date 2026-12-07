# Business Requirements

> **Trạng thái:** Accepted (baseline rev 2)  
> **Nguồn migration:** proposal rev 2: mục 3, 3.2; D-44 (câu về REQ-03)

Ban lãnh đạo NovaBank họp và chốt các yêu cầu dưới đây. Mỗi yêu cầu là một câu hỏi cụ thể, trả lời được bằng dữ liệu, có hạn và gắn với một vấn đề ở project_context.md.

| Mã | Stakeholder | Câu hỏi nghiệp vụ | Giải quyết | Tần suất / hạn | Phiên bản |
|---|---|---|---|---|---|
| REQ-01 | CFO | Tổng tiền gửi khách hàng cuối mỗi business date theo GL có khớp với Core không? Nếu lệch: lệch bao nhiêu, ở batch hoặc nhóm tài khoản GL nào, gồm những posting nào; chỉ ra giao dịch cụ thể khi đủ bằng chứng | P1 | Hằng ngày, trước 07:00 | MVP |
| REQ-02 | CFO | Chi phí lãi tiền gửi và thu phí theo tháng, tách theo sản phẩm và phân khúc | P6 | Hằng tháng, trước ngày làm việc thứ 3 | MVP |
| REQ-03 | Operations | Hai danh sách theo D-44: (1) giao dịch chờ kết quả thanh toán (`PROCESSING` quá 30 phút); (2) giao dịch chờ quyết toán (settlement `PENDING`, hợp lệ đến phiên quyết toán kế tiếp). Kèm giao dịch đã đảo và chênh lệch với file đối soát NAPAS | P2 | Báo cáo 07:00 hằng ngày; danh sách treo cập nhật mỗi giờ | MVP |
| REQ-04 | CEO | Tổng tiền gửi, tỷ lệ CASA, số khách hàng active, tăng trưởng so với tháng trước | P1, P3 | Hằng ngày (số liệu ngày T-1) | MVP |
| REQ-05 | Marketing | Cơ cấu phân khúc, tỷ lệ khách ngủ đông, tỷ lệ khách nhận lương qua NovaBank | P3 | Hằng tuần | MVP |
| REQ-06 | Compliance | Số dư của một tài khoản tại thời điểm bất kỳ, kèm toàn bộ giao dịch tạo nên số dư đó | P4 | Theo yêu cầu, trả kết quả dưới 1 phút | MVP |
| REQ-09 | Compliance | Giao dịch online vượt ngưỡng BR-08 có sự kiện xác thực sinh trắc học đi kèm không? Báo cáo phải mang nhãn `INCOMPLETE` khi thiếu dữ liệu Mobile events | P4 | Hằng ngày | MVP |
| REQ-07 | CRO | Dư nợ, số ngày quá hạn (DPD), nhóm nợ, tỷ lệ nợ xấu | — | Hằng ngày | v2 |
| REQ-08 | Fraud Team | Cảnh báo giao dịch bất thường trong vài giây | P5 | Gần thời gian thực | v3 |

REQ-03 được viết lại để áp dụng D-44 (đã chấp nhận): "REQ-03 tách hai danh sách: chờ kết quả thanh toán (PROCESSING quá 30 phút) và chờ quyết toán (settlement PENDING, hợp lệ đến phiên quyết toán kế tiếp).". Nguyên văn cũ còn trong archive.

## Problem statement

Xây dựng một **Enterprise Banking Data Platform** cung cấp nguồn dữ liệu thống nhất, chính xác, có khả năng mở rộng.

- **MVP** giải quyết REQ-01 đến REQ-06, chỉ cần **batch hằng ngày** (cộng một job chạy mỗi giờ cho REQ-03).
- **Stream processing** chỉ bắt buộc từ v3 (REQ-08).

> Mục này vẫn ghi "REQ-01 đến REQ-06" trong khi REQ-09 đã là MVP. Chưa sửa, chờ Bình quyết (CF-02 trong [backlog.md](../backlog.md)).
