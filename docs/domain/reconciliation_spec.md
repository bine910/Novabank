# Reconciliation Specification

> **Trạng thái:** **Draft** do AI viết (Option B+). Chờ Bình review, sửa và phê duyệt. Chỗ ghi **[Đề xuất]** là thiết kế mới chưa có trong baseline  
> **Nguồn migration:** proposal rev 2: D-32 (đã sửa), D-48 (phần GL), REQ-01, REQ-03, BR-05, 13.12, 13.13

## 1. Mục đích

Đối soát trả lời REQ-01 (P1: tiền gửi lệch giữa Core và GL) và REQ-03 (P2: đối soát NAPAS thủ công). Ba phép đối soát theo D-32:

```mermaid
flowchart TD
    C[Core Banking] <-->|R1: financial| G[General Ledger]
    C <-->|R2: transaction| N[NAPAS reconciliation file]
    G <-->|R3: settlement| N
```

**D-32 — Đối soát.** Áp dụng R1 (Core ↔ GL), R2 (Core ↔ NAPAS), R3 (GL ↔ NAPAS). R1 đối soát **theo từng tài khoản GL** (4210, 4220, 4910…) mỗi business date. Để truy ra giao dịch từ số tổng: Core lưu **GL interface lines** (chi tiết từng posting kèm khóa gộp) và **batch manifest** (số dòng, tổng Nợ, tổng Có). GL chỉ lưu số tổng kèm `gl_batch_id`. Chênh lệch phân loại: `TIMING` (hợp lệ, tự hết), `MISSING`, `DUPLICATE`, `AMOUNT_MISMATCH`, `UNMATCHED`

> Sửa đổi đã duyệt (13.15): Manifest theo D-48. REQ-01 sửa câu hỏi: truy ra batch hoặc nhóm bị lệch và các posting liên quan, chỉ ra giao dịch cụ thể khi đủ bằng chứng

## 2. Nguyên tắc chung

- Platform chỉ đọc nguồn ([recovery_spec.md](../quality/recovery_spec.md), D-47).
- Ground truth và danh mục lỗi không phải input ([ground_truth.md](../simulator/ground_truth.md)).
- Chỉ kết luận giao dịch cụ thể gây lệch khi đủ bằng chứng (REQ-01).
- Phân loại chênh lệch theo D-32. **[Đề xuất]** định nghĩa từng loại:

| Loại | Định nghĩa đề xuất | Là lỗi? |
|---|---|---|
| `TIMING` | Có ở một bên, bên kia sẽ có trong cửa sổ thời gian hợp lệ | Không (D-32: hợp lệ, tự hết) |
| `MISSING` | Có ở một bên, hết cửa sổ thời gian vẫn không có ở bên kia | Có |
| `DUPLICATE` | Cùng khóa xuất hiện nhiều hơn một lần | Có |
| `AMOUNT_MISMATCH` | Khớp khóa, lệch số tiền | Có |
| `UNMATCHED` | Không ghép được vì khóa thiếu hoặc sai định dạng | Có |

## 3. Đầu vào và manifest GL

Đầu vào theo [data_ownership.md](../data/data_ownership.md): `gl_interface_lines`, `gl_batch_manifest`, `account_postings`, `napas_messages` (Core); `gl_batches`, `journal_headers`, `journal_lines` (GL); file đối soát NAPAS (dòng giao dịch và dòng tổng phiên).

**Manifest GL** (định nghĩa chính thức tại đây):

- Từ D-32: số dòng, tổng Nợ, tổng Có.
- Từ D-48: Manifest GL bổ sung checksum chi tiết, checksum tổng hợp (không so chéo hai checksum này), `aggregation_rule_version`, tổng Nợ/Có theo từng `aggregation_key` (TK GL, chi nhánh, sản phẩm, business date).

Manifest chung của mọi nguồn file: [completeness_spec.md](../quality/completeness_spec.md).

## 4. R1 — Core ↔ GL (tài chính)

| Thành phần | Nội dung |
|---|---|
| Mục tiêu | REQ-01 |
| Grain | (business_date, tài khoản GL) cho số dư; (`gl_batch_id`, `aggregation_key`) cho batch |
| Khóa | `gl_batch_id`, `aggregation_key`, định danh posting trong GL interface |
| Cửa sổ thời gian | Business date D, chạy sau bước 7 của EOD D (D-45); báo cáo trước 07:00 (REQ-01) |
| Kết quả mong đợi | Mọi kiểm tra khớp, chênh lệch 0 VND |
| Phục hồi | C-05: script vận hành nguồn phát lại batch, platform nạp lại, chạy lại R1 (D-47). C-06A: loại batch trùng theo `gl_batch_id` và checksum |

Các kiểm tra:

| # | Kiểm tra | Chênh lệch có thể có |
|---|---|---|
| R1.1 | Mỗi business date có đúng một batch được GL nhận, khớp manifest Core | `MISSING` (C-05), `DUPLICATE` (C-06A) |
| R1.2 | Tổng Nợ/Có theo từng `aggregation_key`: GL interface ↔ journal GL | `AMOUNT_MISMATCH` |
| R1.3 | Checksum chi tiết (GL interface ↔ manifest) và checksum tổng hợp (journal GL ↔ manifest), không so chéo | `AMOUNT_MISMATCH`, `UNMATCHED` |
| R1.4 | Số dư theo tài khoản GL (4210, 4220, 4910…) cuối D: tổng số dư chi tiết ở Core ↔ số dư GL (D-32) | `AMOUNT_MISMATCH` |
| R1.5 | Truy vết: nhóm lệch → GL interface lines → posting Core | Bằng chứng cho REQ-01 |

**[Đề xuất]** Trước 07:00, batch chưa tới GL được ghi là "chờ batch", chưa phải `MISSING`.

## 5. R2 — Core ↔ NAPAS (giao dịch)

| Thành phần | Nội dung |
|---|---|
| Mục tiêu | REQ-03 |
| Grain | Một giao dịch liên ngân hàng |
| Khóa | Số trace NAPAS + mã giao dịch NovaBank (D-11) |
| Cửa sổ thời gian | Phiên quyết toán NAPAS; giao dịch sát giờ chốt phiên có thể sang phiên sau (`TIMING`) |
| Kiểm tra | Có ở cả hai bên; cùng số tiền; trạng thái nhất quán (Core `SUCCESS` ↔ NAPAS thành công; Core `FAILED` hoặc posting `REVERSED` ↔ NAPAS thất bại hoặc không có) |
| Ngoại lệ | C-03: phát hiện 100%, đưa vào hàng đợi ngoại lệ cho Operations, không tự sửa (chaos_scenarios.md) |

Danh sách chờ kết quả thanh toán (C-04) lấy từ trạng thái giao dịch ở Core, không phải từ chênh lệch R2.

## 6. R3 — GL ↔ NAPAS (quyết toán)

| Thành phần | Nội dung |
|---|---|
| Grain | Một phiên quyết toán NAPAS |
| Khóa | Mã phiên NAPAS; bút toán EV16 tham chiếu mã phiên (data_ownership.md) |
| Hồ sơ quyết toán | File NAPAS, không phải bút toán GL (data_ownership.md) |
| Kiểm tra | Số tiền ròng của EV16 = số tiền ròng của phiên trong file NAPAS |
| Cửa sổ thời gian | Ngày làm việc; cuối tuần và Tết số chờ quyết toán dồn lại (`TIMING`) |

**[Đề xuất, phụ thuộc bài tập D-07]** Số dư TK 5010 cuối ngày D bằng tổng giao dịch liên ngân hàng thành công chưa quyết toán. Chỉ xác nhận được sau khi có bút toán EV06, EV08, EV16.

## 7. Đầu ra và lineage

**[Đề xuất]** Mỗi lần chạy sinh: kết quả theo (business_date, kiểm tra, khóa) với trạng thái khớp hoặc loại chênh lệch, số tiền lệch, tham chiếu bằng chứng (`gl_batch_id`, định danh dòng GL interface, số trace), `ingested_at` của dữ liệu dùng để đối soát, và trạng thái completeness.

## 8. Acceptance tests

| ID | Tình huống | Căn cứ | Kết quả mong đợi |
|---|---|---|---|
| AT-REC-01 | Ngày bình thường | R1, R2, R3 | Không có chênh lệch lỗi |
| AT-REC-02 | GL thiếu batch | C-05, D-47 | Phát hiện qua manifest; sau khi phát lại, R1 về 0 |
| AT-REC-03 | Platform nhận trùng batch | C-06A | Phát hiện 100%, loại batch trùng |
| AT-REC-04 | Truy vết nhóm lệch | REQ-01 | Trả về batch, nhóm tài khoản GL và posting liên quan |
| AT-REC-05 | File NAPAS thiếu hoặc lệch số tiền | C-03 | Phát hiện 100%, vào hàng đợi ngoại lệ |
| AT-REC-06 | Giao dịch chờ kết quả qua đêm | C-04 | Có trong danh sách REQ-03 khi quá 30 phút, tự hết khi có kết quả |
| AT-REC-07 | Kỳ nghỉ Tết 14–22/02/2026 | R3, D-05 | Số chờ quyết toán dồn lại là `TIMING`, hết sau phiên quyết toán ngày làm việc đầu tiên |

## 9. Câu hỏi mở

| ID | Câu hỏi |
|---|---|
| Q-REC-01 | Hạn để batch chưa tới bị coi là `MISSING`: 07:00 theo REQ-01? |
| Q-REC-02 | Có thêm vào manifest GL các trường review v0.4 đề xuất nhưng D-48 chưa nhận (`schema_version`, `expected_gl_line_count`, `created_at`)? |
| Q-REC-03 | R1 cho TK 4910: dự chi chi tiết ở Core (BR-05) so với tổng ở GL theo sản phẩm, cần aggregation key nào? |
| Q-REC-04 | Định nghĩa đề xuất cho năm loại chênh lệch ở mục 2 có được chấp nhận? |
