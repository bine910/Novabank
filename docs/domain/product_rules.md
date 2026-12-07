# Quy tắc sản phẩm

> **Trạng thái:** Accepted (baseline rev 2)  
> **Nguồn migration:** proposal rev 2: mục 2.1, 2.2 (vòng đời), 13.3; BR-05, BR-06, BR-09, BR-11; D-02, D-34, D-35, D-36

## Danh mục sản phẩm (MVP)

**Sản phẩm tiền gửi**

| Mã | Sản phẩm | Quy tắc chính (giả định) |
|---|---|---|
| CASA | Tài khoản thanh toán | Lãi 0,1%/năm tính trên số dư cuối ngày, dự chi hằng ngày, trả vào tài khoản ngày cuối tháng. Phí quản lý 20.000 VND/tháng nếu số dư bình quân tháng dưới 2.000.000 VND (miễn cho tài khoản nhận lương); tài khoản ngủ đông 30.000 VND/tháng |
| TD | Tiền gửi có kỳ hạn | Kỳ hạn 1, 3, 6, 12 tháng; lãi suất theo bảng có ngày hiệu lực (xem D-02); sổ đã mở giữ nguyên lãi suất đến đáo hạn; trả lãi cuối kỳ; mở và tất toán qua CASA. Tất toán trước hạn chỉ hưởng lãi 0,1%/năm. Đến hạn mà khách không tất toán thì tự động tái tục cùng kỳ hạn với lãi suất hiện hành |

**Dịch vụ thanh toán** (phí giả định, chưa tính VAT để đơn giản)

| Dịch vụ | Phí |
|---|---|
| Chuyển khoản nội bộ | Miễn phí |
| Chuyển khoản liên ngân hàng (NAPAS 247) | Miễn phí qua Mobile/Internet; tại quầy 0,02% số tiền, tối thiểu 20.000 VND, tối đa 1.000.000 VND |
| Chuyển khoản liên ngân hàng từ 500 triệu (kênh thường) | Như trên; chỉ xử lý giờ hành chính ngày làm việc |
| Nhận tiền liên ngân hàng | Miễn phí |
| Thanh toán hóa đơn (điện, nước, viễn thông) | Miễn phí |
| Nạp/rút tiền mặt tại quầy | Miễn phí |

**Khách hàng doanh nghiệp:** chỉ mô phỏng khoảng 200 doanh nghiệp có tài khoản tại NovaBank để chi lương nội bộ. Lương từ doanh nghiệp ở ngân hàng khác về qua NAPAS.

Phạm vi ngoài MVP: [scope.md](../scope.md).

## Lãi suất và biểu phí (D-02)

**D-02 — Lãi suất, phí.** Xem bảng bên dưới

*Lý do:* Bám diễn biến thị trường Việt Nam năm 2026; lãi suất thay đổi theo thời gian để luyện SCD2 cho bảng sản phẩm

Lãi suất tiền gửi (%/năm, giả định cho ngân hàng TMCP quy mô vừa):

| Hiệu lực từ | CASA | TD 1T | TD 3T | TD 6T | TD 12T | Bối cảnh |
|---|---:|---:|---:|---:|---:|---|
| 01/12/2025 | 0,1 | 3,8 | 4,1 | 5,0 | 5,6 | Mặt bằng đầu kỳ |
| 01/08/2026 | 0,1 | 4,5 | 4,75 | 6,5 | 6,9 | Lãi suất huy động tăng giữa năm; kỳ dưới 6 tháng chạm trần 4,75% |
| 01/11/2026 | 0,1 | 4,5 | 4,75 | 6,0 | 6,4 | Giảm 0,5 điểm % cho kỳ từ 6 tháng theo chỉ đạo của NHNN |

Biểu phí:

| Phí | Mức |
|---|---|
| Quản lý tài khoản thanh toán | 20.000 VND/tháng nếu số dư bình quân tháng dưới 2.000.000 VND; miễn cho tài khoản nhận lương |
| Tài khoản ngủ đông | 30.000 VND/tháng |
| Chuyển liên ngân hàng qua Mobile/Internet | Miễn phí |
| Chuyển liên ngân hàng tại quầy | 0,02% số tiền, tối thiểu 20.000 VND, tối đa 1.000.000 VND |

## Quy tắc tính lãi (D-34, BR-05)

| Mã | Quy tắc | Hệ quả với dữ liệu |
|---|---|---|
| BR-05 | Lãi CASA = số dư cuối ngày × lãi suất / 365, dự chi hằng ngày, trả cuối tháng (căn cứ và quy tắc làm tròn: D-34) | Core lưu dự chi chi tiết theo từng tài khoản; GL chỉ nhận bút toán tổng hợp theo sản phẩm, nên phải đối soát chi tiết với tổng |

**D-34 — Tính lãi.** Theo Thông tư 14/2017/TT-NHNN: năm 365 ngày; thời hạn tính lãi theo cách **tính ngày đầu, bỏ ngày cuối**, số dư xác định cuối mỗi ngày; lãi = Σ(số dư × lãi suất ÷ 365). Thông tư không quy định làm tròn, NovaBank tự chốt: dự chi tính NUMERIC 6 chữ số thập phân; bút toán dự chi hằng ngày = `floor(lũy kế hôm nay) − floor(lũy kế hôm qua)` để tổng các ngày luôn khớp số làm tròn của cả kỳ; phần lẻ dưới 1 đồng bỏ khi hết kỳ. CASA: kỳ tính lãi là tháng dương lịch, trả trong EOD ngày cuối tháng. TD: lãi suất cố định lúc mở; ngày đáo hạn = cùng ngày của tháng thứ N, tháng không có ngày đó thì lấy ngày cuối tháng; đáo hạn rơi vào ngày nghỉ vẫn xử lý trong EOD của chính ngày đó (EOD chạy mọi ngày); tái tục gốc, lãi chuyển về CASA. Tất toán trước hạn (chỉ toàn bộ, trong MVP): áp lãi suất không kỳ hạn thấp nhất tại thời điểm rút; đảo phần lãi đã dự chi theo lãi suất TD rồi ghi lại theo lãi suất mới. Rút một phần để v1.5

Căn cứ pháp lý: [regulatory_references.md](../references/regulatory_references.md). Thứ tự tính trong EOD và căn cứ số dư: [eod_processing.md](eod_processing.md) (D-45).

## Quy tắc tính phí (D-35, BR-06)

| Mã | Quy tắc | Hệ quả với dữ liệu |
|---|---|---|
| BR-06 | Phí quản lý (và phí ngủ đông) thu ngày 1 hằng tháng; số dư không đủ thì bỏ qua tháng đó | Ghi sự kiện `FEE_SKIPPED`, không có bút toán |

**D-35 — Tính phí.** Phí quản lý thu ngày 1 tháng M+1, dựa trên bình quân số dư cuối ngày của tháng M, chỉ tính trên các ngày tài khoản đang mở. Tháng mở tài khoản được miễn. "Tài khoản nhận lương" = có ít nhất 1 khoản lương về trong tháng M. Phí ngủ đông **thay thế** phí quản lý, không thu cả hai. Không đủ số dư thì bỏ qua (`FEE_SKIPPED`), không ghi nợ phí

## Trạng thái tài khoản, khách hàng, KYC (D-36, BR-09, BR-11)

| Mã | Quy tắc | Hệ quả với dữ liệu |
|---|---|---|
| BR-09 | Tài khoản ngủ đông bị chặn giao dịch ghi nợ do khách khởi tạo, nhưng vẫn nhận tiền và nhận lãi | Trạng thái tài khoản thay đổi theo thời gian, cần lưu lịch sử trạng thái |
| BR-11 | Khách chưa xác thực sinh trắc học khớp CCCD gắn chip bị chặn giao dịch online; giấy tờ tùy thân hết hạn bị chặn mọi kênh (điểm c khoản 5 Điều 17 Thông tư 17/2024/TT-NHNN; xem regulatory_references.md) | Cần trạng thái KYC theo thời gian; giao dịch bị chặn sinh `FAILED`, lý do `KYC_RESTRICTED` |

**D-36 — Tách trạng thái.** Account status: `ACTIVE / DORMANT / CLOSED`. KYC status: `VERIFIED / RESTRICTED_ONLINE / RESTRICTED_ALL`. Customer status suy ra từ tài khoản: `CLOSED` nếu mọi tài khoản đã đóng; `INACTIVE` nếu mọi tài khoản chưa đóng đều ngủ đông; còn lại `ACTIVE`

**Vòng đời tài khoản cần mô phỏng** (trạng thái khách hàng suy ra từ tài khoản, xem D-36):

```mermaid
stateDiagram-v2
    [*] --> ACTIVE: Mở tài khoản + KYC
    ACTIVE --> DORMANT: 12 tháng không có giao dịch chủ động
    DORMANT --> ACTIVE: Kích hoạt lại tại quầy
    ACTIVE --> CLOSED: Đóng tài khoản
    DORMANT --> CLOSED: Đóng tài khoản
    CLOSED --> [*]
```

- **Giao dịch chủ động** là giao dịch do khách khởi tạo. Lãi và phí do hệ thống tự ghi không tính.
