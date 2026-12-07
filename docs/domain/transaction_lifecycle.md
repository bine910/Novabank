# Transaction Lifecycle Specification

> **Trạng thái:** **Draft** (khung Phase 0). Ma trận chuyển trạng thái và tổ hợp hợp lệ là bài tập của Bình (Option B+)  
> **Nguồn migration:** proposal rev 2: D-31 (đã sửa), D-44, BR-01, BR-02, BR-04, BR-07, BR-12, mục 6.2

## 1. Phạm vi

Vòng đời một yêu cầu thanh toán từ kênh tới posting và quyết toán: chuyển khoản nội bộ, liên ngân hàng (NAPAS 247 và kênh thường), thanh toán hóa đơn, nạp và rút tại quầy.

## 2. Thực thể và khóa (D-31)

**D-31 — Mô hình giao dịch.** Tách request, transaction, status event, posting, journal, settlement như review đề xuất, nhưng **gán mỗi bảng cho đúng hệ thống nguồn sở hữu nó** (data_ownership.md). Trạng thái hợp lệ: `RECEIVED → REJECTED` (thất bại trước hạch toán, không có posting) hoặc `RECEIVED → POSTED → COMPLETED` (nội bộ) hoặc `POSTED → SENT → SUCCESS → SETTLED` / `SENT → FAILED → REVERSED` (liên ngân hàng). Retry cùng `request_id`: Core trả lại giao dịch cũ, không tạo mới

> Phần "Trạng thái hợp lệ" ở trên đã bị **D-44 thay thế** (mục 4). Sửa đổi đã duyệt (13.15): Phần trạng thái thay bằng D-44. Giao dịch tại quầy do module giao dịch viên của Core tạo request. `request_id` = mã kênh + UUID, nên không trùng giữa các kênh

Bảng, grain và hệ thống sở hữu: [data_ownership.md](../data/data_ownership.md).

## 3. Quy tắc gốc

| Mã | Quy tắc | Hệ quả với dữ liệu |
|---|---|---|
| BR-01 | Không cho thấu chi: giao dịch ghi nợ bị từ chối nếu số dư nhỏ hơn số tiền cộng phí | Sinh giao dịch `FAILED`, lý do `INSUFFICIENT_FUNDS`, không có bút toán |
| BR-02 | Giao dịch và bút toán đã ghi không được sửa hay xóa. Đổi trạng thái được ghi thành một sự kiện mới; sửa sai bằng giao dịch đảo, tham chiếu giao dịch gốc | Posting và status event chỉ INSERT; trạng thái hiện hành suy ra từ lịch sử sự kiện; cần cột `reversal_of` (xem D-31) |
| BR-04 | Chuyển đi qua NAPAS: trừ tiền khách ngay, tiền nằm ở tài khoản trung gian chờ kết quả. NAPAS trả kết quả sau vài giây đến vài giờ; thất bại thì đảo giao dịch | Trạng thái `PENDING → SUCCESS / FAILED → REVERSED`; giao dịch đảo có thể khác business date với giao dịch gốc |
| BR-07 | Mỗi yêu cầu từ kênh có `request_id` duy nhất; gửi lại cùng `request_id` không tạo giao dịch mới | Khi hệ thống lỗi (kịch bản chaos), dữ liệu xuất hiện bản trùng và pipeline phải phát hiện được |
| BR-12 | Chuyển liên ngân hàng từ 500 triệu đi kênh thường; NovaBank chọn không tách lệnh qua NAPAS 247 (chính sách riêng, xem regulatory_references.md) | Lệnh lớn đặt tối thứ Sáu nằm `PENDING` đến sáng thứ Hai |

**Giả định vận hành về quyết toán** (proposal mục 1.2, nguyên văn):

| Hạng mục | Giả định |
|---|---|
| Quyết toán liên ngân hàng | Khách chuyển tiền nhanh qua NAPAS 24/7, nhưng NovaBank quyết toán bù trừ với NAPAS vào ngày làm việc. Cuối tuần và lễ Tết, khoản chờ quyết toán dồn lại (đơn giản hóa). Lệnh từ 500 triệu trở lên đi kênh thường, chỉ xử lý trong giờ hành chính ngày làm việc |

> **Ghi chú migration (không sửa nghiệp vụ):**
> - BR-01 dùng `FAILED` cho giao dịch bị từ chối trước hạch toán, trong khi D-44 có trạng thái `REJECTED` cho trường hợp này. Chờ Bình quyết (CF-01).
> - Cột hệ quả của BR-04 và BR-12 dùng chuỗi trạng thái và `PENDING` trước D-44. Giữ nguyên văn để truy vết; trạng thái hiện hành theo mục 4.

## 4. Ba trục trạng thái (D-44)

| Trục | Trạng thái |
|---|---|
| Transaction (`transaction_status`) | RECEIVED, PROCESSING, SUCCESS, REJECTED, FAILED |
| Posting (`posting_status`) | NOT_POSTED, POSTED, REVERSED |
| Settlement (`settlement_status`) | NOT_APPLICABLE, PENDING, SETTLED, FAILED |

- Giao dịch thành công với khách khi `transaction_status = SUCCESS`, không đợi quyết toán.
- REQ-03 dùng hai danh sách theo D-44: [business_requirements.md](../requirements/business_requirements.md).
- Grain KPI và kỳ báo cáo: [kpi_dictionary.md](../requirements/kpi_dictionary.md).

## 5. Tổ hợp hợp lệ giữa ba trục (bài tập)

| Loại giao dịch | transaction_status | posting_status | settlement_status | Hợp lệ? | Giải thích |
|---|---|---|---|---|---|
| TODO | TODO | TODO | TODO | TODO | TODO |

## 6. Ma trận chuyển trạng thái (bài tập)

Ba dòng đầu là khung lấy từ handoff, **chưa duyệt**.

| Trục | Từ | Đến | Trigger | Guard | Event (EV) | Side effect | Idempotency |
|---|---|---|---|---|---|---|---|
| Transaction | RECEIVED | PROCESSING | Validate | TODO | TODO | TODO | TODO |
| Transaction | PROCESSING | SUCCESS | Payment result | TODO | TODO | TODO | TODO |
| Transaction | PROCESSING | FAILED | Payment error | TODO | TODO | TODO | TODO |
| TODO | TODO | TODO | TODO | TODO | TODO | TODO | TODO |

Cần bao phủ: luồng bình thường, từ chối trước posting, thất bại sau posting, đảo, retry, trạng thái kết thúc của từng trục, liên kết `reversal_of`.

## 7. Retry, trùng lặp và đảo

- Retry cùng `request_id`: theo BR-07 và D-31 (mục 2, 3).
- Trùng giao nhận (C-01A) và trùng thực thi (C-11): D-46 tại [chaos_scenarios.md](../simulator/chaos_scenarios.md).
- Bút toán đảo: [accounting_spec.md, mục 8](accounting_spec.md).

## 8. Ví dụ cũ (trước D-44)

> Ví dụ dưới chỉ có một trường `status`, chưa theo ba trục D-44. Giữ lại để cập nhật khi ma trận hoàn thành (backlog).

Hệ thống sinh ra một giao dịch:

```json
{
  "transaction_id": "TXN000001",
  "transaction_type": "INTERNAL_TRANSFER",
  "from_account": "ACC001",
  "to_account": "ACC002",
  "amount": 2000000,
  "currency": "VND",
  "channel": "MOBILE_BANKING",
  "status": "SUCCESS",
  "event_time": "2025-12-01T08:30:00+07:00"
}
```

## 9. Test cases bắt buộc (khung)

| ID | Tình huống | Căn cứ | Kết quả mong đợi |
|---|---|---|---|
| TL-01 | Chuyển nội bộ thành công | EV05 | TODO (theo ma trận) |
| TL-02 | Liên ngân hàng NAPAS 247 thành công, sau đó quyết toán | EV06, EV16, D-44 | `SUCCESS` với khách trước khi `SETTLED` |
| TL-03 | Từ chối trước posting: không đủ số dư; bị chặn KYC | BR-01, BR-11 | Không có posting; trạng thái theo quyết định CF-01 |
| TL-04 | Thất bại sau posting, đảo | BR-04, EV07 | TODO |
| TL-05 | Gửi lại cùng `request_id` | BR-07, D-31 | Không tạo giao dịch mới |
| TL-06 | C-01A: extract trùng | D-46 | Platform loại bản sao |
| TL-07 | C-11: Core trừ tiền hai lần | D-46 | Có posting trùng và bút toán đảo hôm sau; số dư khớp ground truth |
| TL-08 | Lệnh từ 500 triệu đặt tối thứ Sáu | BR-12 | Chờ tới ngày làm việc kế tiếp |
| TL-09 | `PROCESSING` quá 30 phút | REQ-03, C-04 | Xuất hiện trong danh sách chờ kết quả |
| TL-10 | Chuyển trạng thái quyết toán không đổi kết quả với khách | D-44 | `transaction_status` vẫn `SUCCESS` |

## 10. Câu hỏi mở

| ID | Câu hỏi |
|---|---|
| CF-01 | Giao dịch bị từ chối trước hạch toán (BR-01, BR-11) mang `FAILED` hay `REJECTED`? |
| Q-TL-01 | Sự kiện hệ thống (lãi, phí, EV18) có tạo bản ghi `transactions` không, hay chỉ có posting? |
| Q-TL-02 | `settlement_status = FAILED` xử lý thế nào trong MVP? Hiện chưa có kịch bản lỗi nào sinh ra trạng thái này |
| Q-TL-03 | Giao dịch nội bộ có đi qua `PROCESSING` không? |
