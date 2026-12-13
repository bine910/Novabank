# Accounting Specification

> **Trạng thái:** **Draft** (khung Phase 0). Bút toán là bài tập của Bình (D-07); AI không điền đáp án  
> **Nguồn migration:** proposal rev 2: mục 2.5 (cột bút toán), 6.1, 6.3; D-07, D-42, D-43

## 1. Mục đích và phạm vi

Định nghĩa chính thức cách NovaBank hạch toán từng business event trong MVP. Simulator sinh bút toán và test kiểm tra bút toán theo file này.

Ngoài phạm vi: VAT (v1.5), cho vay (v2), ngoại tệ. Xem [scope.md](../scope.md).

## 2. Nguyên tắc kế toán

- **Hạch toán kép:** mỗi journal có tổng Nợ = tổng Có. Bất biến chính thức: [data_quality_rules.md](../quality/data_quality_rules.md) (D-39).
- **Không sửa, không xóa:** BR-02, định nghĩa tại [transaction_lifecycle.md](transaction_lifecycle.md). Sửa sai bằng bút toán đảo tham chiếu bút toán gốc.
- **Dồn tích:** chi phí lãi ghi nhận theo dự chi, không theo lúc trả (KPI "Chi phí lãi tiền gửi" tại [kpi_dictionary.md](../requirements/kpi_dictionary.md)).
- **Tiền:** số nguyên VND. Quy tắc làm tròn lãi: D-34 tại [product_rules.md](product_rules.md).
- **Ngày hạch toán:** [eod_processing.md](eod_processing.md) (D-33, D-45).

## 3. Chart of Accounts

Định nghĩa tại [chart_of_accounts.md](chart_of_accounts.md). File này không lặp lại danh mục.

## 4. Opening Balance

Nội dung snapshot đầu kỳ: [opening_balance.md](../simulator/opening_balance.md) (D-30, D-42). Bút toán EV00 nằm ở mục 6.

## 5. Cấu trúc journal

> [Đề xuất, chờ duyệt ở Phase 2] Mô tả khái niệm, chưa phải schema.

- **Journal header:** định danh chứng từ, `business_date`, mã business event (EV), tham chiếu nguồn (giao dịch gốc, batch GL hoặc phiên NAPAS).
- **Journal line:** tài khoản GL, chiều Nợ hoặc Có, số tiền (số nguyên VND, lớn hơn 0), các chiều của `aggregation_key` theo D-48 (chi nhánh, sản phẩm).
- Một event có thể sinh nhiều dòng hoặc nhiều journal.
- GL chỉ nhận số tổng theo batch; chi tiết nằm ở GL interface của Core ([data_ownership.md](../data/data_ownership.md)).

## 6. Bút toán theo business event (bài tập D-07)

Danh mục sự kiện gốc: [business_events.md](business_events.md). Cột "Điều kiện / ghi chú" chỉ dẫn tới quy tắc liên quan, **không** gợi ý tài khoản.

| Event | Tên | Nợ | Có | Số tiền | Điều kiện / ghi chú |
|---|---|---|---|---|---|
| EV00 | Khởi tạo trạng thái đầu kỳ (30/11/2025) | 1010 (từng chi nhánh), 1110, 1900, 8010 (lũy kế) | 4210 (từng khách), 4220 (từng sổ TD), 4910, 6010, 6910, 7110, 7120 (lũy kế) | Theo snapshot | **Bình làm, đã review 13/12/2026.** Mỗi tài khoản ghi ở cột tăng của loại tài khoản. 1900 = phần chênh để tổng Nợ = tổng Có, chỉ dùng lúc khởi tạo (D-30, D-43). 5010 và 4590 đầu kỳ = 0 ([opening_balance.md](../simulator/opening_balance.md)). P&L lũy kế 01–11/2025 theo D-42 |
| EV01 | Tạo khách hàng, KYC | N/A | N/A | N/A | Không phát sinh hạch toán |
| EV02 | Mở tài khoản CASA | N/A | N/A | N/A | Không phát sinh hạch toán |
| EV03 | Nạp tiền mặt tại quầy | 1010 (chi nhánh nhận tiền) | 4210 (KH nạp) | A | **Bình làm, đã review 13/12/2026.** Tài khoản hợp lệ |
| EV04 | Rút tiền mặt tại quầy | TODO | TODO | TODO | Đủ số dư (BR-01) và đủ tiền mặt quỹ chi nhánh (D-43); xem Q-ACC-02 |
| EV05 | Chuyển khoản nội bộ | 4210 (KH A) | 4210 (KH B) | A | **Đã xác nhận** (proposal mục 2.5, 6.3) |
| EV06 | Chuyển đi liên ngân hàng (có phí nếu tại quầy) | TODO | TODO | TODO | Phí tại quầy theo product_rules; phân biệt posting và settlement (D-44) |
| EV07 | NAPAS báo thất bại, đảo giao dịch | TODO | TODO | TODO | Tham chiếu posting gốc (BR-02) |
| EV08 | Nhận tiền liên ngân hàng (gồm lương từ DN ngoài) | TODO | TODO | TODO | Gồm lương từ doanh nghiệp ngoài |
| EV09 | Doanh nghiệp tại NovaBank chi lương | TODO | TODO | TODO | Doanh nghiệp có tài khoản tại NovaBank |
| EV10 | Thanh toán hóa đơn | TODO | TODO | TODO |  |
| EV11 | Dự chi lãi hằng ngày (CASA và TD) | TODO | TODO | TODO | Công thức D-34; căn cứ số dư D-45(b); GL nhận tổng theo sản phẩm (BR-05) |
| EV12 | Trả lãi CASA cuối tháng | TODO | TODO | TODO | Kỳ tính lãi là tháng dương lịch (D-34) |
| EV13 | Thu phí quản lý tài khoản | TODO | TODO | TODO | D-35; `FEE_SKIPPED` không hạch toán (BR-06) |
| EV14 | Mở sổ tiết kiệm có kỳ hạn từ CASA | TODO | TODO | TODO |  |
| EV15 | Tất toán sổ tiết kiệm (đúng hạn / trước hạn) | TODO | TODO | TODO | Đúng hạn và trước hạn (D-34); xem Q-ACC-01 |
| EV16 | Quyết toán bù trừ với NAPAS | TODO | TODO | TODO | Theo phiên NAPAS, chiều tiền ròng; tham chiếu mã phiên |
| EV17 | Cập nhật thông tin khách hàng | N/A | N/A | N/A | Không phát sinh hạch toán |
| EV18 | Chuyển trạng thái ngủ đông | N/A | N/A | N/A | Không phát sinh hạch toán |
| EV19 | Kết chuyển thu nhập, chi phí cuối năm (31/12/2025) | TODO | TODO | TODO | Chạy cuối cùng trong EOD 31/12/2025 (D-45d) |
| EV20 | Tái tục sổ TD khi đáo hạn | TODO | TODO | TODO | Gốc tái tục, lãi chuyển về CASA (D-34); xem Q-ACC-01 |
| EV21 | Đảo phần lãi đã dự chi khi tất toán TD trước hạn | TODO | TODO | TODO | D-34: đảo lãi đã dự chi theo lãi suất TD rồi ghi lại theo lãi suất mới |
| EV22 | Thanh toán tiền thu hộ cho đơn vị cung cấp hóa đơn | TODO | TODO | TODO | Ngày làm việc |
| EV23 | Kích hoạt lại tài khoản ngủ đông | N/A | N/A | N/A | Không phát sinh hạch toán |
| EV24 | Đóng tài khoản (chuyển số dư còn lại) | TODO | TODO | TODO | Chuyển số dư còn lại; xem Q-ACC-03 |
| EV25 | Thay đổi trạng thái KYC | N/A | N/A | N/A | Không phát sinh hạch toán |
| EV26 | Điều chuyển tiền mặt giữa quỹ chi nhánh và NHNN | TODO | TODO | TODO | D-43 |

Tự kiểm tra trước khi gửi review:

1. Mỗi dòng: tổng Nợ = tổng Có.
2. Mỗi tài khoản dùng đúng chiều theo loại (tài sản, nợ phải trả, vốn, thu nhập, chi phí).
3. Event có phí: phí là một dòng riêng.
4. Event có thể thất bại sau khi đã ghi: có event đảo tương ứng.

## 7. Dự chi và trả lãi

- Công thức và làm tròn: D-34 ([product_rules.md](product_rules.md)).
- Thứ tự trong EOD và căn cứ số dư: D-45 ([eod_processing.md](eod_processing.md)).
- Hạch toán: EV11, EV12, EV15, EV20, EV21 ở mục 6.

## 8. Đảo và sửa sai

- Nguyên tắc: BR-02 ([transaction_lifecycle.md](transaction_lifecycle.md)).
- Event liên quan: EV07 (NAPAS thất bại), EV21 (đảo dự chi khi tất toán trước hạn), C-11 (Core tự đảo khi trừ tiền hai lần, [chaos_scenarios.md](../simulator/chaos_scenarios.md)).
- Bút toán đảo có thể mang `business_date` khác bút toán gốc (BR-04).

## 9. Kết chuyển cuối năm và phạm vi kết quả

**D-42 — Kết chuyển cuối năm.** Thêm **EV19**: kết chuyển số dư thu nhập (7xxx) và chi phí (8xxx) vào lợi nhuận chưa phân phối (6910) tại EOD 31/12/2025. Đây là sự kiện tự nhiên nằm trong kỳ mô phỏng và là phép thử tốt cho bất biến D-39

Số lũy kế P&L tháng 1–11/2025 trong EV00: [opening_balance.md](../simulator/opening_balance.md).

**Phạm vi kết quả (D-43):** Thu nhập trừ chi phí chỉ gọi là "kết quả trong phạm vi MVP"; kết quả âm là bình thường vì TK 1900 không sinh lãi.

## 10. Bất biến tài chính

Định nghĩa chính thức tại [data_quality_rules.md](../quality/data_quality_rules.md) (D-39, D-43). File này chỉ dùng chúng trong mục 12.

## 11. Ví dụ: chuyển khoản nội bộ

Giả sử khách hàng A chuyển 2.000.000 VND cho khách hàng B trong cùng ngân hàng, không mất phí.

```mermaid
flowchart LR
    A["Tài khoản A<br/>Trước: 10.000.000 VND<br/>Sau: 8.000.000 VND"]
    B["Tài khoản B<br/>Trước: 5.000.000 VND<br/>Sau: 7.000.000 VND"]
    A -->|2.000.000 VND| B
```

| Tài khoản | Số dư trước (VND) | Thay đổi (VND) | Số dư sau (VND) |
|---|---:|---:|---:|
| A | 10.000.000 | -2.000.000 | 8.000.000 |
| B | 5.000.000 | +2.000.000 | 7.000.000 |
| **Tổng** | **15.000.000** | **0** | **15.000.000** |

Đồng thời, hệ thống kế toán sinh ra hai dòng bút toán theo nguyên tắc hạch toán kép.

| Ledger Account | Debit (VND) | Credit (VND) |
|---|---:|---:|
| Tiền gửi khách hàng A | 2.000.000 | 0 |
| Tiền gửi khách hàng B | 0 | 2.000.000 |
| **Tổng** | **2.000.000** | **2.000.000** |

Vì tiền gửi khách hàng là khoản nợ phải trả (liability) của ngân hàng, Debit làm giảm nghĩa vụ đối với A, Credit làm tăng nghĩa vụ đối với B.

## 12. Acceptance tests (khung)

> Kết quả mong đợi ghi theo quy tắc đã chốt. Các test phụ thuộc bút toán sẽ chạy được khi mục 6 hoàn thành.

| ID | Kiểm tra | Căn cứ | Ca đạt | Ca thất bại cần bắt |
|---|---|---|---|---|
| AT-ACC-01 | Mọi journal cân | D-39 (1) | Tổng Nợ = tổng Có | Journal lệch 1 VND không được vào báo cáo chính thức (DoD tiêu chí 7) |
| AT-ACC-02 | Phương trình kế toán cuối mỗi business date | D-39 (2) | Tài sản = Nợ phải trả + Vốn chủ sở hữu (gồm lợi nhuận trong kỳ) | Thiếu một vế của bút toán làm lệch phương trình |
| AT-ACC-03 | Số dư khách hàng tái dựng từ posting | D-39 (3) | Số dư = đầu kỳ + Σ posting | Thiếu một posting làm lệch số dư |
| AT-ACC-04 | Không âm | D-39 (4), D-43 | CASA, TD từng tài khoản; 1010 từng chi nhánh; 1110 | Rút tiền vượt số dư hoặc vượt quỹ |
| AT-ACC-05 | TK 1900 không bù chênh lệch | D-43 | 1900 chỉ thay đổi qua sự kiện có quy tắc | Có posting vào 1900 ngoài sự kiện được duyệt |
| AT-ACC-06 | Làm tròn lãi lũy kế | D-34 | Số dư 20.000.000 VND, lãi 0,1%/năm, 7 ngày không đổi: bút toán từng ngày 54, 55, 55, 55, 54, 55, 55; tổng 383 VND | Làm tròn từng ngày riêng lẻ làm tổng khác 383 |
| AT-ACC-07 | Kết chuyển cuối năm | D-42 | Cuối 31/12/2025, số dư TK 7xxx và 8xxx = 0; TK 6910 thay đổi đúng bằng thu nhập trừ chi phí cả năm 2025 | Kết chuyển chạy trước dự chi ngày 31/12 (sai D-45d) |
| AT-ACC-08 | Ví dụ chuyển nội bộ | Mục 11 | A: 10.000.000 → 8.000.000; B: 5.000.000 → 7.000.000; tổng không đổi | — |

## 13. Câu hỏi mở

| ID | Câu hỏi |
|---|---|
| Q-ACC-01 | Khi sổ TD đáo hạn và tự tái tục, phần lãi chuyển về CASA được hạch toán trong EV15 hay EV20? |
| Q-ACC-02 | Khách rút tiền mặt khi quỹ chi nhánh không đủ: từ chối giao dịch (lý do gì) hay cho điều chuyển trong ngày? D-43 chỉ quy định điều chuyển cuối ngày |
| Q-ACC-03 | Đóng tài khoản (EV24) khi còn lãi dự chi chưa trả: trả lãi trước khi đóng hay bỏ? |
