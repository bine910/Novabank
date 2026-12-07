# Danh mục business events

> **Trạng thái:** Accepted (baseline rev 2)  
> **Nguồn migration:** proposal rev 2: mục 2.5 (bỏ cột bút toán)

Mọi dữ liệu trong simulator đều phát sinh từ các sự kiện dưới đây. File này định nghĩa **danh mục** (mã, tên, ai kích hoạt, hệ thống ghi nhận). **Bút toán** của từng sự kiện chỉ định nghĩa ở [accounting_spec.md](accounting_spec.md).

| Mã | Sự kiện | Kích hoạt bởi | Hệ thống ghi nhận | Bút toán |
|---|---|---|---|---|
| EV00 | Khởi tạo trạng thái đầu kỳ (30/11/2025) | Hệ thống (một lần) | Core, GL | Xem accounting_spec |
| EV01 | Tạo khách hàng, KYC | Khách | CRM, Core | N/A |
| EV02 | Mở tài khoản CASA | Khách | Core | N/A |
| EV03 | Nạp tiền mặt tại quầy | Khách | Core, GL | Xem accounting_spec |
| EV04 | Rút tiền mặt tại quầy | Khách | Core, GL | Xem accounting_spec |
| EV05 | Chuyển khoản nội bộ | Khách | Mobile, Core, GL | Xem accounting_spec |
| EV06 | Chuyển đi liên ngân hàng (có phí nếu tại quầy) | Khách | Mobile, Core, NAPAS, GL | Xem accounting_spec |
| EV07 | NAPAS báo thất bại, đảo giao dịch | NAPAS | Core, GL | Xem accounting_spec |
| EV08 | Nhận tiền liên ngân hàng (gồm lương từ DN ngoài) | NAPAS | Core, GL | Xem accounting_spec |
| EV09 | Doanh nghiệp tại NovaBank chi lương | Doanh nghiệp | Core, GL | Xem accounting_spec |
| EV10 | Thanh toán hóa đơn | Khách | Mobile, Core, GL | Xem accounting_spec |
| EV11 | Dự chi lãi hằng ngày (CASA và TD) | Hệ thống (EOD) | Core, GL | Xem accounting_spec |
| EV12 | Trả lãi CASA cuối tháng | Hệ thống | Core, GL | Xem accounting_spec |
| EV13 | Thu phí quản lý tài khoản | Hệ thống | Core, GL | Xem accounting_spec |
| EV14 | Mở sổ tiết kiệm có kỳ hạn từ CASA | Khách | Core, GL | Xem accounting_spec |
| EV15 | Tất toán sổ tiết kiệm (đúng hạn / trước hạn) | Khách / Hệ thống | Core, GL | Xem accounting_spec |
| EV16 | Quyết toán bù trừ với NAPAS | Hệ thống (ngày làm việc) | GL | Xem accounting_spec |
| EV17 | Cập nhật thông tin khách hàng | Khách | CRM | N/A |
| EV18 | Chuyển trạng thái ngủ đông | Hệ thống (EOD) | Core | N/A |
| EV19 | Kết chuyển thu nhập, chi phí cuối năm (31/12/2025) | Hệ thống (EOD) | GL | Xem accounting_spec |
| EV20 | Tái tục sổ TD khi đáo hạn | Hệ thống (EOD) | Core, GL | Xem accounting_spec |
| EV21 | Đảo phần lãi đã dự chi khi tất toán TD trước hạn | Khách | Core, GL | Xem accounting_spec |
| EV22 | Thanh toán tiền thu hộ cho đơn vị cung cấp hóa đơn | Hệ thống (ngày làm việc) | Core, GL | Xem accounting_spec |
| EV23 | Kích hoạt lại tài khoản ngủ đông | Khách (tại quầy) | Core | N/A |
| EV24 | Đóng tài khoản (chuyển số dư còn lại) | Khách | Core, GL | Xem accounting_spec |
| EV25 | Thay đổi trạng thái KYC | Hệ thống / Khách | CRM, Core | N/A |
| EV26 | Điều chuyển tiền mặt giữa quỹ chi nhánh và NHNN | Hệ thống (EOD) | GL | Xem accounting_spec |

N/A: sự kiện không phát sinh hạch toán. Thứ tự các sự kiện hệ thống trong EOD: [eod_processing.md](eod_processing.md).
