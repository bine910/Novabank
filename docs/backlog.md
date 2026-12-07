# Backlog và câu hỏi mở

> **Trạng thái:** Sống (cập nhật liên tục)  
> **Nguồn migration:** proposal rev 2 mục 12; ghi chú migration

## 1. Bài tập của Bình (Option B+)

- [ ] Bút toán EV00, EV03–EV16, EV19–EV22, EV24, EV26: [accounting_spec.md, mục 6](domain/accounting_spec.md) (D-07). Ưu tiên các event của lát cắt đầu: EV00, EV03, EV05.
- [ ] Tổ hợp trạng thái và ma trận chuyển trạng thái: [transaction_lifecycle.md, mục 5–6](domain/transaction_lifecycle.md).
- [ ] Review và phê duyệt bản nháp [reconciliation_spec.md](domain/reconciliation_spec.md).

## 2. Xung đột và điểm cần Bình quyết

| ID | Vấn đề | Vị trí | Ghi chú |
|---|---|---|---|
| CF-01 | BR-01 và BR-11 ghi giao dịch bị từ chối trước hạch toán là `FAILED`; D-44 có trạng thái `REJECTED` cho trường hợp này | transaction_lifecycle.md, product_rules.md | Chưa sửa |
| CF-02 | Problem statement và DoD tiêu chí 5 vẫn ghi "REQ-01 đến REQ-06", trong khi REQ-09 đã là MVP | business_requirements.md, definition_of_done.md | Chưa sửa |
| CF-03 | D-45 chấp nhận "8 bước của review" và D-33 chấp nhận "7 trường thời gian review đề xuất" bằng cách tham chiếu. Hai danh sách đã được chép nguyên văn từ archive vào eod_processing.md | eod_processing.md | Cần xác nhận đúng ý |
| CF-04 | Proposal mục 1.2 ghi "tiền lãi làm tròn xuống đến đồng"; D-34 quy định chi tiết hơn (làm tròn theo lũy kế). Migration lấy D-34 làm nguồn duy nhất, không chép câu ở 1.2 | product_rules.md | Cần xác nhận |
| CF-05 | Mục 8 có các sự cố chưa thành mã C-xx: database mất kết nối, pipeline crash giữa chừng, báo cáo tài chính không cân bằng | simulation_spec.md | Thêm C-xx hay bỏ? |
| CF-06 | D-48 cần "bảng phụ thuộc" giữa data product và nguồn để gắn `INCOMPLETE`, nhưng bảng này chưa có | data_products.md | Cần thiết kế |
| CF-07 | Bảng sản phẩm TD ghi cứng "tất toán trước hạn chỉ hưởng lãi 0,1%/năm"; D-34 ghi theo quy tắc "lãi suất không kỳ hạn thấp nhất tại thời điểm rút". Hiện hai cách cho cùng kết quả vì lãi CASA không đổi | product_rules.md | Có nên sửa câu ở bảng TD thành tham chiếu D-34? |

## 3. Câu hỏi mở trong các spec

- Q-ACC-01 đến Q-ACC-03: [accounting_spec.md](domain/accounting_spec.md), mục 13.
- Q-TL-01 đến Q-TL-03: [transaction_lifecycle.md](domain/transaction_lifecycle.md), mục 10.
- Q-REC-01 đến Q-REC-04: [reconciliation_spec.md](domain/reconciliation_spec.md), mục 9.

## 4. Căn cứ pháp lý chưa xác định điều khoản

- [ ] BR-08: Quyết định 2345/QĐ-NHNN.
- [ ] BR-12: Thông tư 40/2024/TT-NHNN (đã sửa đổi).
- [ ] Trần lãi suất: Quyết định 2411/QĐ-NHNN.
- [ ] BR-11: phần "giấy tờ hết hạn bị chặn mọi kênh".

Chi tiết: [regulatory_references.md](references/regulatory_references.md).

## 5. Tài liệu Phase 1–2 (chưa tạo, theo handoff mục 6.3)

- [ ] `data/operational_erd.md`, `data/data_dictionary.md`, `data/contracts/`
- [ ] `requirements/non_functional_requirements.md`, `requirements/traceability_matrix.md`
- [ ] `architecture/mvp_architecture.md`, `architecture/technology_stack.md`, `architecture/adr/` (D-15–D-25)
- [ ] `quality/testing_strategy.md`
- [ ] `glossary.md`
- [ ] Cập nhật ví dụ JSON ở transaction_lifecycle.md mục 8 theo ba trục D-44

## 6. Phiên bản sau MVP

- C-06B: GL hạch toán trùng thật (D-46).
- Rút TD một phần (D-34): v1.5.
- Truy vấn bitemporal cho REQ-06 (D-33): v1.5.
- VAT trên phí (D-03): v1.5.
- Thẻ, ATM, POS (v1.5); cho vay, rủi ro tín dụng (v2); fraud, streaming (v3).

## 7. Câu hỏi học Phase 0 (proposal mục 12)

- [ ] Ngân hàng kiếm tiền như thế nào?
- [ ] Dòng tiền trong ngân hàng đi đâu?
- [ ] Tại sao tiền gửi khách hàng là liability của ngân hàng?
- [ ] Tại sao khoản vay là asset của ngân hàng?
- [ ] Giao dịch được hạch toán như thế nào?
- [ ] Những dữ liệu nào cần tồn tại để mô tả đúng nghiệp vụ và tại sao?
