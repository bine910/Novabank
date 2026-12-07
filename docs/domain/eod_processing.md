# Xử lý cuối ngày (EOD) và mô hình thời gian

> **Trạng thái:** Accepted (baseline rev 2)  
> **Nguồn migration:** proposal rev 2: mục 1.2, BR-03; D-01, D-33 (đã sửa ở 13.15), D-43 (câu về EV26), D-45; review v0.4 mục A3.4 (8 bước, được D-45 chấp nhận)

## Quy tắc business date

| Mã | Quy tắc | Hệ quả với dữ liệu |
|---|---|---|
| BR-03 | Business date chốt lúc EOD 23:00 | Mỗi giao dịch có `event_time` và `business_date`, hai giá trị có thể khác ngày |

**D-01 — Giờ chốt sổ.** Business date = ngày dương lịch, EOD chạy hằng ngày lúc 23:00, kể cả cuối tuần và lễ. Giao dịch từ 23:00 thuộc business date hôm sau

*Lý do:* Ngân hàng số phục vụ 24/7 nên sổ phải chốt mỗi ngày; nhưng quyết toán liên ngân hàng và kênh chuyển thường chỉ chạy ngày làm việc, tạo ra độ vênh cần đối soát

**D-33 — Mô hình thời gian.** Dùng đủ 7 trường thời gian review đề xuất. `business_date` do **Core gán lúc posting** và không bao giờ đổi: posting trong `[D-1 23:00:00, D 23:00:00)` giờ Việt Nam thuộc ngày D; đúng 23:00:00 thuộc ngày hôm sau. Silver lưu thời gian chuẩn hóa về UTC kèm `business_date`. Báo cáo ngày được tính lại (restate) đến hết ngày làm việc thứ 3 của tháng sau; sau mốc chốt sổ, dữ liệu đến muộn ghi vào kỳ điều chỉnh. REQ-06 trong MVP trả số dư "theo dữ liệu đầy đủ nhất hiện có"; truy vấn "hệ thống biết gì tại thời điểm T" (bitemporal) để v1.5, nhưng vẫn lưu `ingested_at` từ đầu để làm được sau

> Sửa đổi đã duyệt (proposal rev 2, mục 13.15): Thêm ngoại lệ D-45(a) cho posting do EOD sinh

**Quy tắc hiện hành (hợp nhất D-33 và D-45a):** posting của khách trong `[D-1 23:00:00, D 23:00:00)` giờ Việt Nam thuộc ngày D, đúng 23:00:00 thuộc ngày hôm sau. **Ngoại lệ:** posting do EOD sinh cho ngày D mang `business_date = D` dù job chạy sau 23:00.

## Bảy trường thời gian (D-33)

D-33 chấp nhận "đủ 7 trường thời gian review đề xuất". Danh sách lấy từ review v0.3 mục 3.4:

| Trường | Ý nghĩa |
|---|---|
| `event_time` | Thời điểm nghiệp vụ xảy ra |
| `posting_time` | Thời điểm hạch toán vào tài khoản |
| `business_date` | Ngày hạch toán |
| `settlement_date` | Ngày quyết toán |
| `source_updated_at` | Thời điểm hệ thống nguồn cập nhật |
| `ingested_at` | Thời điểm Data Platform nhận dữ liệu |
| `processed_at` | Thời điểm pipeline xử lý |

## Thứ tự EOD (D-45)

**D-45 — Thứ tự EOD.** Theo 8 bước của review, cộng 4 quy tắc: (a) posting do EOD sinh cho ngày D mang `business_date = D` dù job chạy sau 23:00, đây là ngoại lệ của D-33; (b) căn cứ dự chi ngày D là số dư sau mọi posting của khách thuộc ngày D, **trước** các posting hệ thống trong EOD ngày D; posting hệ thống (trả lãi, thu phí, tất toán) chỉ ảnh hưởng căn cứ từ D+1; (c) sổ TD đáo hạn ngày D không dự chi ngày D (bỏ ngày cuối), sổ tái tục bắt đầu dự chi ngay ngày D (tính ngày đầu); (d) EV19 chạy cuối cùng trong EOD ngày 31/12

Tám bước được D-45 tham chiếu (nguyên văn review v0.4 mục A3.4):

1. Đóng tập giao dịch thuộc business date D, xác định cutoff.
2. Kiểm tra các posting đã phát sinh.
3. Tính dự chi theo số dư làm căn cứ của từng sản phẩm.
4. Chạy scheduled events: trả lãi, đáo hạn, tái tục, phí, kết chuyển theo lịch đã chốt.
5. Cập nhật trạng thái tài khoản.
6. Sinh balance snapshot sau nghiệp vụ cuối ngày.
7. Sinh GL interface và batch manifest.
8. Kiểm tra bất biến và lưu checkpoint.

## Sổ cái nhận batch sau EOD

Core gửi bút toán sang GL theo batch EOD, không realtime (proposal mục 1.2). Cấu trúc batch và manifest: [reconciliation_spec.md](reconciliation_spec.md).

## Điều chuyển tiền mặt cuối ngày (D-43, EV26)

EV26: cuối ngày, quỹ chi nhánh dưới ngưỡng thì nhận tiền từ NHNN, vượt trần thì nộp về.

Các ràng buộc thanh khoản còn lại của D-43: [data_quality_rules.md](../quality/data_quality_rules.md) và [simulation_spec.md](../simulator/simulation_spec.md).
