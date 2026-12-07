# NovaBank — End-to-End Enterprise Banking Data Platform

> **Project:** Data Engineering trong lĩnh vực Banking & Finance  
> **Loại dự án:** Mô phỏng nền tảng dữ liệu ngân hàng thương mại  
> **Trạng thái:** Project proposal — v0.4-draft rev 2 (xử lý review v0.3 và v0.4: mục 2, 3, 13.8, 13.10–13.15)  
> **Lưu ý:** NovaBank, dữ liệu, quy mô, KPI và các kịch bản trong tài liệu đều là giả định phục vụ học tập. Các lựa chọn công nghệ chưa phải yêu cầu cố định.

## Mục lục

1. [Bối cảnh doanh nghiệp](#1-bối-cảnh-doanh-nghiệp-giả-định)
2. [Banking Domain](#2-hiểu-banking-domain-trước-khi-làm-data)
3. [Business Requirements](#3-đặt-bài-toán-business-thực-tế)
4. [Source Systems](#4-giả-lập-các-hệ-thống-nguồn-source-systems)
5. [Data Modeling](#5-thiết-kế-mô-hình-dữ-liệu-nghiệp-vụ)
6. [Ví dụ nghiệp vụ](#6-ví-dụ-về-cách-giả-lập-một-nghiệp-vụ)
7. [Data Architecture](#7-kiến-trúc-data-platform-dự-kiến)
8. [Data Simulator](#8-data-simulator-phải-có-tính-thực-tế)
9. [Data Products](#9-các-data-product-cuối-cùng)
10. [Roadmap](#10-roadmap-thực-hiện-toàn-bộ-project)
11. [Phạm vi project](#11-lựa-chọn-phạm-vi-project)
12. [Bước tiếp theo](#12-bước-tiếp-theo)
13. [Decision Log](#13-decision-log)

---

## Mục tiêu dự án

Xây dựng một project mô phỏng dự án Data Engineering thực tế tại ngân hàng, thay vì chỉ lấy dataset từ Kaggle, chạy ETL rồi đưa lên dashboard.

Dự án giả lập cả một doanh nghiệp, có nghiệp vụ ngân hàng, các phòng ban, hệ thống nguồn, dữ liệu phát sinh, yêu cầu kinh doanh và những vấn đề mà một Data Engineer thực sự phải giải quyết.

Quy trình tiếp cận:

```mermaid
flowchart TD
    A[Business Domain] --> B[Business Requirements]
    B --> C[Data Sources]
    C --> D[Data Modeling]
    D --> E[Data Architecture]
    E --> F[Data Pipeline]
    F --> G[Data Quality]
    G --> H[Data Serving]
```

## 1. Bối cảnh doanh nghiệp giả định

**NovaBank Vietnam** là một ngân hàng thương mại cổ phần giả định, tập trung vào **ngân hàng bán lẻ**, đang chuyển đổi từ ngân hàng truyền thống sang ngân hàng số.

### 1.1. Quy mô

| Chỉ tiêu | Quy mô đầy đủ (giả định) |
|---|---:|
| Khách hàng | 2.000.000 |
| Chi nhánh | 120 |
| Tài khoản ngân hàng | 3.500.000 |
| Giao dịch mỗi ngày | 500.000 |
| Giao dịch mỗi năm | 182.500.000 |
| Dữ liệu lịch sử | 3 năm |

> Đây là quy mô của "ngân hàng thật" trong câu chuyện. Simulator sẽ chạy ở các mức nhỏ hơn nhưng giữ nguyên tỷ lệ (khoảng 0,25 giao dịch/khách hàng/ngày).

### 1.2. Giả định vận hành

| Hạng mục | Giả định |
|---|---|
| Giai đoạn mô phỏng | 01/12/2025 – 30/11/2026 (12 tháng) |
| Đồng tiền | Chỉ VND trong MVP |
| Ngày hạch toán (business date) | Core Banking phục vụ khách 24/7. Batch cuối ngày (EOD) chốt sổ lúc 23:00; giao dịch sau 23:00 thuộc business date của ngày hôm sau |
| Quyết toán liên ngân hàng | Khách chuyển tiền nhanh qua NAPAS 24/7, nhưng NovaBank quyết toán bù trừ với NAPAS vào ngày làm việc. Cuối tuần và lễ Tết, khoản chờ quyết toán dồn lại (đơn giản hóa). Lệnh từ 500 triệu trở lên đi kênh thường, chỉ xử lý trong giờ hành chính ngày làm việc |
| Sổ cái (GL) | Core gửi bút toán sang GL theo batch EOD, không realtime |
| Kênh giao dịch | Mobile Banking, Internet Banking, quầy giao dịch. ATM/POS thuộc v1.5 |
| Lưu trữ tiền | Số nguyên VND, không dùng float. Tiền lãi làm tròn xuống đến đồng |

### 1.3. Vấn đề hiện tại (pain points)

Các hệ thống được xây ở những thời điểm khác nhau, công nghệ khác nhau, chưa có nền tảng dữ liệu tập trung. Mỗi phòng ban tự trích xuất dữ liệu và làm báo cáo Excel, dẫn đến các vấn đề sau:

| Mã | Vấn đề | Nguyên nhân | Hậu quả |
|---|---|---|---|
| P1 | Số tổng tiền gửi lệch giữa các phòng ban | Khối Bán lẻ lấy số dư từ Core lúc 17:00, Kế toán lấy từ GL sau EOD; ngoài ra có ngày GL nhận thiếu hoặc trùng batch từ Core | Mỗi cuối tháng mất 2–3 ngày giải trình chênh lệch |
| P2 | Đối soát NAPAS làm thủ công | Vận hành tải file đối soát NAPAS mỗi sáng, so với Core bằng Excel (khoảng 3 giờ/ngày) | Giao dịch treo bị phát hiện chậm; khách khiếu nại "bị trừ tiền nhưng người nhận chưa nhận được" |
| P3 | Không đếm đúng khách hàng | CRM có hồ sơ trùng (một người mở tài khoản ở hai chi nhánh); mỗi phòng định nghĩa "khách hàng active" một kiểu | Số khách hàng trên báo cáo CEO và Marketing không khớp nhau |
| P4 | Truy vết kiểm toán chậm | Muốn biết "số dư tài khoản X ngày 31/12 gồm những giao dịch nào" phải nhờ IT query trên production | Mất vài ngày cho mỗi yêu cầu, rủi ro ảnh hưởng hệ thống đang chạy |
| P5 | Gian lận phát hiện muộn | Fraud team xem báo cáo T+1 | Tiền đã bị chuyển đi trước khi phát hiện (thuộc v3) |
| P6 | Không biết hiệu quả từng sản phẩm | Chi phí lãi và thu phí chỉ có số tổng trên GL | Không tách được theo sản phẩm, phân khúc |

Bạn được tuyển vào đội **Data Platform Engineering**. Mỗi yêu cầu ở phần 3 phải giải quyết ít nhất một vấn đề trong bảng trên.

## 2. Hiểu Banking Domain trước khi làm Data

Nếu không hiểu nghiệp vụ, Data Engineer có thể xây dựng pipeline đúng về kỹ thuật nhưng sai hoàn toàn về ý nghĩa tài chính.

```mermaid
flowchart TD
    N[NovaBank]
    N --> C[Customer & KYC]
    N --> D[Deposits]
    N --> P[Payments]
    N --> L[Lending]
    N --> R[Credit Risk]
    N --> A[Fraud & AML]
    N --> F[Finance & Accounting]
    N --> T[Treasury]
```

| Business Domain | Nghiệp vụ cần hiểu | Phạm vi |
|---|---|---|
| Customer & KYC | Định danh, hồ sơ khách hàng, phân khúc | MVP |
| Deposits | Tài khoản thanh toán, tiền gửi có kỳ hạn, số dư, lãi tiền gửi | MVP |
| Payments | Chuyển khoản nội bộ, liên ngân hàng (NAPAS), thanh toán hóa đơn | MVP |
| Payments — Thẻ | Thẻ ghi nợ, ATM, POS | v1.5 |
| Finance & Accounting | Sổ cái, hạch toán kép, thu phí, chi phí lãi | MVP |
| Lending | Khoản vay, giải ngân, lãi suất, lịch trả nợ | v2 |
| Credit Risk | Nợ quá hạn, phân loại nợ, nợ xấu | v2 |
| Fraud & AML | Gian lận, giao dịch đáng ngờ, chống rửa tiền | v3 |
| Treasury | Thanh khoản, ngoại hối, nguồn vốn | Ngoài phạm vi |

Các domain có quan hệ với nhau, không phải những dataset độc lập. Ví dụ, một khách hàng trả nợ khoản vay bằng tài khoản thanh toán sẽ đồng thời tạo ra hoặc liên kết dữ liệu trong Customer, Deposits, Payments, Lending và Accounting.

### 2.1. Danh mục sản phẩm (MVP)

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

**Ngoài phạm vi MVP:** thẻ, ATM, POS (v1.5); khoản vay (v2); ngoại tệ; cho vay doanh nghiệp; Treasury.

### 2.2. Phân khúc khách hàng

| Phân khúc | Tỷ trọng | Thu nhập/tháng | Hành vi chính |
|---|---:|---|---|
| Sinh viên | 15% | 2–5 triệu, gia đình chuyển đầu tháng | Nhiều giao dịch nhỏ, số dư thấp nên hay bị thu phí quản lý |
| Nhân viên văn phòng | 45% | 10–35 triệu, lương ngày 5 hoặc ngày 10 | Chi tiêu dồn vào tuần đầu sau lương, thanh toán hóa đơn, một phần mở TD |
| Hộ kinh doanh | 15% | Không cố định | Nhận nhiều khoản nhỏ liên tục qua QR, rút tiền mặt thường xuyên |
| Khách hàng ưu tiên | 5% | Trên 80 triệu | Số dư lớn, nhiều sổ TD, giao dịch giá trị lớn |
| Hưu trí | 20% | 5–10 triệu, lương hưu ngày cố định | Ít giao dịch, rút tiền mặt tại quầy, ưa gửi có kỳ hạn |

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
- Khách hàng thay đổi địa chỉ, số điện thoại, phân khúc theo thời gian: đây là nguồn dữ liệu cho SCD Type 2.

### 2.3. Danh mục tài khoản sổ cái (Chart of Accounts tối thiểu)

> Mã giả định, tham khảo cấu trúc hệ thống tài khoản kế toán ngân hàng. Chỉ đủ dùng cho MVP.

| Mã | Tên tài khoản | Loại |
|---|---|---|
| 1010 | Tiền mặt tại quỹ chi nhánh | Tài sản |
| 1110 | Tiền gửi tại Ngân hàng Nhà nước | Tài sản |
| 1900 | Tài sản ngoài phạm vi MVP (cho vay, đầu tư; số dư gần như cố định) | Tài sản |
| 4210 | Tiền gửi không kỳ hạn của khách hàng (CASA) | Nợ phải trả |
| 4220 | Tiền gửi có kỳ hạn của khách hàng (TD) | Nợ phải trả |
| 4910 | Lãi phải trả cho tiền gửi | Nợ phải trả |
| 4590 | Phải trả đơn vị thu hộ hóa đơn | Nợ phải trả |
| 5010 | Trung gian thanh toán NAPAS (chờ quyết toán) | Trung gian |
| 7110 | Thu phí dịch vụ thanh toán | Thu nhập |
| 7120 | Thu phí quản lý tài khoản | Thu nhập |
| 8010 | Chi phí trả lãi tiền gửi | Chi phí |
| 6010 | Vốn chủ sở hữu | Vốn chủ sở hữu |
| 6910 | Lợi nhuận chưa phân phối | Vốn chủ sở hữu |

### 2.4. Quy tắc nghiệp vụ (Business Rules)

| Mã | Quy tắc | Hệ quả với dữ liệu |
|---|---|---|
| BR-01 | Không cho thấu chi: giao dịch ghi nợ bị từ chối nếu số dư nhỏ hơn số tiền cộng phí | Sinh giao dịch `FAILED`, lý do `INSUFFICIENT_FUNDS`, không có bút toán |
| BR-02 | Giao dịch và bút toán đã ghi không được sửa hay xóa. Đổi trạng thái được ghi thành một sự kiện mới; sửa sai bằng giao dịch đảo, tham chiếu giao dịch gốc | Posting và status event chỉ INSERT; trạng thái hiện hành suy ra từ lịch sử sự kiện; cần cột `reversal_of` (xem D-31) |
| BR-03 | Business date chốt lúc EOD 23:00 | Mỗi giao dịch có `event_time` và `business_date`, hai giá trị có thể khác ngày |
| BR-04 | Chuyển đi qua NAPAS: trừ tiền khách ngay, tiền nằm ở tài khoản trung gian chờ kết quả. NAPAS trả kết quả sau vài giây đến vài giờ; thất bại thì đảo giao dịch | Trạng thái `PENDING → SUCCESS / FAILED → REVERSED`; giao dịch đảo có thể khác business date với giao dịch gốc |
| BR-05 | Lãi CASA = số dư cuối ngày × lãi suất / 365, dự chi hằng ngày, trả cuối tháng (căn cứ và quy tắc làm tròn: D-34) | Core lưu dự chi chi tiết theo từng tài khoản; GL chỉ nhận bút toán tổng hợp theo sản phẩm, nên phải đối soát chi tiết với tổng |
| BR-06 | Phí quản lý (và phí ngủ đông) thu ngày 1 hằng tháng; số dư không đủ thì bỏ qua tháng đó | Ghi sự kiện `FEE_SKIPPED`, không có bút toán |
| BR-07 | Mỗi yêu cầu từ kênh có `request_id` duy nhất; gửi lại cùng `request_id` không tạo giao dịch mới | Khi hệ thống lỗi (kịch bản chaos), dữ liệu xuất hiện bản trùng và pipeline phải phát hiện được |
| BR-08 | Chuyển tiền online trên 10 triệu/lần, hoặc khi tổng trong ngày vượt 20 triệu, hoặc giao dịch đầu tiên trên thiết bị mới, phải xác thực sinh trắc học (Quyết định 2345/QĐ-NHNN; điều khoản xem 13.11) | Sinh `device_event` loại `BIOMETRIC_AUTH`; giao dịch lớn không có sự kiện này là dấu hiệu bất thường |
| BR-09 | Tài khoản ngủ đông bị chặn giao dịch ghi nợ do khách khởi tạo, nhưng vẫn nhận tiền và nhận lãi | Trạng thái tài khoản thay đổi theo thời gian, cần lưu lịch sử trạng thái |
| BR-10 | Core là nguồn chuẩn cho tài khoản và số dư; CRM là nguồn chuẩn cho thông tin liên hệ; GL là nguồn chuẩn cho báo cáo tài chính | Khi hai nguồn mâu thuẫn, biết phải lấy theo nguồn nào |
| BR-11 | Khách chưa xác thực sinh trắc học khớp CCCD gắn chip bị chặn giao dịch online; giấy tờ tùy thân hết hạn bị chặn mọi kênh (điểm c khoản 5 Điều 17 Thông tư 17/2024/TT-NHNN; xem 13.11) | Cần trạng thái KYC theo thời gian; giao dịch bị chặn sinh `FAILED`, lý do `KYC_RESTRICTED` |
| BR-12 | Chuyển liên ngân hàng từ 500 triệu đi kênh thường; NovaBank chọn không tách lệnh qua NAPAS 247 (chính sách riêng, xem 13.11) | Lệnh lớn đặt tối thứ Sáu nằm `PENDING` đến sáng thứ Hai |

### 2.5. Danh mục sự kiện nghiệp vụ (Business Events)

Mọi dữ liệu trong simulator đều phát sinh từ các sự kiện dưới đây.

| Mã | Sự kiện | Kích hoạt bởi | Hệ thống ghi nhận | Bút toán (Nợ / Có) |
|---|---|---|---|---|
| EV00 | Khởi tạo trạng thái đầu kỳ (30/11/2025) | Hệ thống (một lần) | Core, GL | _Bạn điền_ |
| EV01 | Tạo khách hàng, KYC | Khách | CRM, Core | — |
| EV02 | Mở tài khoản CASA | Khách | Core | — |
| EV03 | Nạp tiền mặt tại quầy | Khách | Core, GL | _Bạn điền_ |
| EV04 | Rút tiền mặt tại quầy | Khách | Core, GL | _Bạn điền_ |
| EV05 | Chuyển khoản nội bộ | Khách | Mobile, Core, GL | Nợ 4210 (KH A) / Có 4210 (KH B) |
| EV06 | Chuyển đi liên ngân hàng (có phí nếu tại quầy) | Khách | Mobile, Core, NAPAS, GL | _Bạn điền_ |
| EV07 | NAPAS báo thất bại, đảo giao dịch | NAPAS | Core, GL | _Bạn điền_ |
| EV08 | Nhận tiền liên ngân hàng (gồm lương từ DN ngoài) | NAPAS | Core, GL | _Bạn điền_ |
| EV09 | Doanh nghiệp tại NovaBank chi lương | Doanh nghiệp | Core, GL | _Bạn điền_ |
| EV10 | Thanh toán hóa đơn | Khách | Mobile, Core, GL | _Bạn điền_ |
| EV11 | Dự chi lãi hằng ngày (CASA và TD) | Hệ thống (EOD) | Core, GL | _Bạn điền_ |
| EV12 | Trả lãi CASA cuối tháng | Hệ thống | Core, GL | _Bạn điền_ |
| EV13 | Thu phí quản lý tài khoản | Hệ thống | Core, GL | _Bạn điền_ |
| EV14 | Mở sổ tiết kiệm có kỳ hạn từ CASA | Khách | Core, GL | _Bạn điền_ |
| EV15 | Tất toán sổ tiết kiệm (đúng hạn / trước hạn) | Khách / Hệ thống | Core, GL | _Bạn điền_ |
| EV16 | Quyết toán bù trừ với NAPAS | Hệ thống (ngày làm việc) | GL | _Bạn điền_ |
| EV17 | Cập nhật thông tin khách hàng | Khách | CRM | — |
| EV18 | Chuyển trạng thái ngủ đông | Hệ thống (EOD) | Core | — |
| EV19 | Kết chuyển thu nhập, chi phí cuối năm (31/12/2025) | Hệ thống (EOD) | GL | _Bạn điền_ |
| EV20 | Tái tục sổ TD khi đáo hạn | Hệ thống (EOD) | Core, GL | _Bạn điền_ |
| EV21 | Đảo phần lãi đã dự chi khi tất toán TD trước hạn | Khách | Core, GL | _Bạn điền_ |
| EV22 | Thanh toán tiền thu hộ cho đơn vị cung cấp hóa đơn | Hệ thống (ngày làm việc) | Core, GL | _Bạn điền_ |
| EV23 | Kích hoạt lại tài khoản ngủ đông | Khách (tại quầy) | Core | — |
| EV24 | Đóng tài khoản (chuyển số dư còn lại) | Khách | Core, GL | _Bạn điền_ |
| EV25 | Thay đổi trạng thái KYC | Hệ thống / Khách | CRM, Core | — |
| EV26 | Điều chuyển tiền mặt giữa quỹ chi nhánh và NHNN | Hệ thống (EOD) | GL | _Bạn điền_ |

> Cột bút toán là bài tập của Phase 0 (EV00, EV03–EV16, EV19–EV22, EV24, EV26). Mỗi dòng phải cân bằng: tổng Nợ = tổng Có. Simulator sẽ được code đúng theo bảng này.

## 3. Đặt bài toán Business thực tế

Ban lãnh đạo NovaBank họp và chốt các yêu cầu dưới đây. Mỗi yêu cầu là một câu hỏi cụ thể, trả lời được bằng dữ liệu, có hạn và gắn với một vấn đề ở mục 1.3.

| Mã | Stakeholder | Câu hỏi nghiệp vụ | Giải quyết | Tần suất / hạn | Phiên bản |
|---|---|---|---|---|---|
| REQ-01 | CFO | Tổng tiền gửi khách hàng cuối mỗi business date theo GL có khớp với Core không? Nếu lệch: lệch bao nhiêu, ở batch hoặc nhóm tài khoản GL nào, gồm những posting nào; chỉ ra giao dịch cụ thể khi đủ bằng chứng | P1 | Hằng ngày, trước 07:00 | MVP |
| REQ-02 | CFO | Chi phí lãi tiền gửi và thu phí theo tháng, tách theo sản phẩm và phân khúc | P6 | Hằng tháng, trước ngày làm việc thứ 3 | MVP |
| REQ-03 | Operations | Giao dịch NAPAS còn `PENDING` quá 30 phút, giao dịch đã đảo, và chênh lệch với file đối soát NAPAS | P2 | Báo cáo 07:00 hằng ngày; danh sách treo cập nhật mỗi giờ | MVP |
| REQ-04 | CEO | Tổng tiền gửi, tỷ lệ CASA, số khách hàng active, tăng trưởng so với tháng trước | P1, P3 | Hằng ngày (số liệu ngày T-1) | MVP |
| REQ-05 | Marketing | Cơ cấu phân khúc, tỷ lệ khách ngủ đông, tỷ lệ khách nhận lương qua NovaBank | P3 | Hằng tuần | MVP |
| REQ-06 | Compliance | Số dư của một tài khoản tại thời điểm bất kỳ, kèm toàn bộ giao dịch tạo nên số dư đó | P4 | Theo yêu cầu, trả kết quả dưới 1 phút | MVP |
| REQ-09 | Compliance | Giao dịch online vượt ngưỡng BR-08 có sự kiện xác thực sinh trắc học đi kèm không? Báo cáo phải mang nhãn `INCOMPLETE` khi thiếu dữ liệu Mobile events | P4 | Hằng ngày | MVP |
| REQ-07 | CRO | Dư nợ, số ngày quá hạn (DPD), nhóm nợ, tỷ lệ nợ xấu | — | Hằng ngày | v2 |
| REQ-08 | Fraud Team | Cảnh báo giao dịch bất thường trong vài giây | P5 | Gần thời gian thực | v3 |

### 3.1. Định nghĩa KPI (KPI Dictionary)

| KPI | Công thức | Nguồn chuẩn | Ghi chú |
|---|---|---|---|
| Tổng tiền gửi khách hàng | Số dư TK 4210 + 4220 cuối business date | GL | Lãi dự chi chưa trả nằm ở 4910, báo cáo riêng |
| Tỷ lệ CASA | Tiền gửi không kỳ hạn / Tổng tiền gửi khách hàng | GL | CASA là nguồn vốn rẻ nên tỷ lệ càng cao càng tốt |
| Khách hàng active | Khách có ít nhất 1 giao dịch chủ động thành công trong 30 ngày gần nhất | Core | Đếm theo khách hàng đã khử trùng, không theo hồ sơ CRM |
| Tỷ lệ thành công kỹ thuật | Thành công / (Thành công + thất bại do hệ thống hoặc NAPAS) | Core | Đo chất lượng hệ thống; loại trừ thất bại do phía khách (không đủ số dư, sai thông tin, bị chặn KYC). Chi tiết mẫu số: D-37 |
| Tỷ lệ thành công tổng thể | Thành công / mọi giao dịch đã tới trạng thái cuối | Core | Đo trải nghiệm khách hàng; `PENDING` chưa tính |
| Chênh lệch đối soát | Tổng số dư tiền gửi theo Core − theo GL, cùng business date | Core và GL | Mục tiêu bằng 0; khác 0 thì phải truy ra từng giao dịch |
| Chi phí lãi tiền gửi | Tổng lãi dự chi trong kỳ (không phải số lãi đã trả) | GL | Theo nguyên tắc kế toán dồn tích |
| Thu phí dịch vụ | Tổng phí thu thành công trong kỳ, trừ phí đã hoàn | GL | |
| Tỷ lệ khách ngủ đông | Khách `INACTIVE` / khách còn ít nhất 1 tài khoản chưa đóng | Core | Trạng thái khách hàng theo D-36 |

### 3.2. Problem statement

Xây dựng một **Enterprise Banking Data Platform** cung cấp nguồn dữ liệu thống nhất, chính xác, có khả năng mở rộng.

- **MVP** giải quyết REQ-01 đến REQ-06, chỉ cần **batch hằng ngày** (cộng một job chạy mỗi giờ cho REQ-03).
- **Stream processing** chỉ bắt buộc từ v3 (REQ-08).

## 4. Giả lập các hệ thống nguồn (Source Systems)

Thay vì tạo một file CSV chứa tất cả dữ liệu, dự án mô phỏng nhiều hệ thống độc lập như trong ngân hàng thật.

| Source System | Công nghệ giả định | Dữ liệu |
|---|---|---|
| Core Banking | PostgreSQL | Tài khoản, số dư, giao dịch |
| CRM | MySQL | Khách hàng, KYC |
| Loan Management | PostgreSQL | Khoản vay, lịch trả nợ |
| Card Management | SQL Server | Thẻ, ATM, POS |
| Mobile Banking | JSON Events | Clickstream, login, thiết bị |
| Payment Gateway | Kafka | Luồng giao dịch thanh toán |
| General Ledger | Relational DB | Bút toán kế toán |
| External Systems | REST API, CSV | Tỷ giá, dữ liệu tham chiếu |

Mỗi hệ thống có schema, primary key, quy tắc nghiệp vụ, tốc độ phát sinh và phương thức ingestion khác nhau.

Dự kiến viết một **Banking Data Simulator** bằng Python để tạo ra toàn bộ hệ sinh thái dữ liệu này.

## 5. Thiết kế mô hình dữ liệu nghiệp vụ

### 5.1. Conceptual ERD

Đây là ERD khái niệm ban đầu, chưa phải mô hình OLTP hay Data Warehouse hoàn chỉnh.

```mermaid
erDiagram
    CUSTOMERS ||--o{ ACCOUNTS : owns
    CUSTOMERS ||--o{ LOANS : borrows
    ACCOUNTS o|--o{ TRANSACTIONS : source
    ACCOUNTS o|--o{ TRANSACTIONS : destination
    ACCOUNTS ||--o{ CARDS : links
    LOANS ||--o{ REPAYMENTS : receives
    TRANSACTIONS ||--o{ LEDGER_ENTRIES : generates

    CUSTOMERS {
        string customer_id PK
    }
    ACCOUNTS {
        string account_id PK
        string customer_id FK
    }
    LOANS {
        string loan_id PK
        string customer_id FK
    }
    TRANSACTIONS {
        string transaction_id PK
        string from_account FK
        string to_account FK
    }
    CARDS {
        string card_id PK
        string account_id FK
    }
    REPAYMENTS {
        string repayment_id PK
        string loan_id FK
    }
    LEDGER_ENTRIES {
        string entry_id PK
        string transaction_id FK
    }
```

> Quan hệ được đơn giản hóa ở mức khái niệm. Mô hình chi tiết sẽ bổ sung journal, chủ sở hữu tài khoản, các quan hệ trung gian và các bút toán không phát sinh trực tiếp từ giao dịch thanh toán.

### 5.2. Các bảng dữ liệu dự kiến

| Table | Số bản ghi giả định |
|---|---:|
| `customers` | 2.000.000 |
| `customer_kyc` | 2.000.000+ |
| `branches` | 120 |
| `accounts` | 3.500.000 |
| `account_balance_daily` | Phát sinh hằng ngày |
| `transactions` | 500.000/ngày |
| `cards` | 1.500.000 |
| `loans` | 400.000 |
| `loan_repayment_schedule` | Hàng triệu |
| `loan_repayments` | Hàng triệu |
| `ledger_accounts` | 5.000 |
| `ledger_entries` | Hàng triệu/ngày tùy nghiệp vụ |
| `exchange_rates` | Phát sinh hằng ngày |
| `device_events` | Hàng triệu/ngày |

Điều quan trọng là dữ liệu phải có tính nhất quán về nghiệp vụ, không chỉ random các bản ghi bằng thư viện Faker.

## 6. Ví dụ về cách giả lập một nghiệp vụ

### 6.1. Chuyển khoản nội bộ (Internal Transfer)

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

### 6.2. Transaction event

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

### 6.3. Double-entry Accounting

Đồng thời, hệ thống kế toán sinh ra hai dòng bút toán theo nguyên tắc hạch toán kép.

| Ledger Account | Debit (VND) | Credit (VND) |
|---|---:|---:|
| Tiền gửi khách hàng A | 2.000.000 | 0 |
| Tiền gửi khách hàng B | 0 | 2.000.000 |
| **Tổng** | **2.000.000** | **2.000.000** |

Vì tiền gửi khách hàng là khoản nợ phải trả (liability) của ngân hàng, Debit làm giảm nghĩa vụ đối với A, Credit làm tăng nghĩa vụ đối với B.

### 6.4. Trách nhiệm của Data Engineer

- Giao dịch không bị ghi nhận hai lần vào dữ liệu nghiệp vụ.
- Tổng Debit luôn bằng tổng Credit trong bút toán hoàn chỉnh, đối với ví dụ cùng đồng tiền này.
- Số dư tài khoản khớp với lịch sử hạch toán.
- Các giao dịch đến muộn vẫn được xử lý chính xác.
- Có thể replay pipeline mà không làm sai lệch số liệu tài chính.

Đây là điểm khác biệt giữa project ETL thông thường và Banking Data Engineering.

## 7. Kiến trúc Data Platform dự kiến

### 7.1. High-level Architecture

```mermaid
flowchart TD
    subgraph SRC[Source Systems]
        CBS[Core Banking]
        CRM[CRM]
        LMS[Loan Management]
        EVT[Payment and Mobile Events]
        GL[General Ledger]
        EXT[External Sources]
    end
    CRM --> B[Batch Ingestion: Airflow / Python]
    EXT --> B
    CBS --> C[CDC: Debezium / Kafka]
    LMS --> C
    GL --> C
    EVT --> K[Streaming Ingestion: Kafka]
    B --> BR[Bronze: Raw Data]
    C --> BR
    K --> BR
    BR --> SI[Silver: Clean and Conformed Data]
    SI --> GO[Gold: Business Data Models]
    GO --> SE[Serving Layer: ClickHouse / Trino]
    SE --> BI[BI and Reporting]
    SE --> RF[Risk and Fraud]
    SE --> DS[Data Science]
    GOV[Governance / Security / Lineage / Observability] -.-> BR
    GOV -.-> SI
    GOV -.-> GO
    GOV -.-> SE
```

| Layer | Vai trò |
|---|---|
| Bronze | Lưu dữ liệu nguồn, phục vụ truy vết và replay |
| Silver | Làm sạch, chuẩn hóa, hợp nhất và kiểm tra chất lượng dữ liệu |
| Gold | Mô hình dữ liệu nghiệp vụ, chỉ số và Data Mart |
| Serving | Cung cấp dữ liệu cho BI, Risk, Fraud và Data Science |
| Cross-cutting | Governance, Security, Lineage và Observability |

Đây là kiến trúc mục tiêu, chưa bắt buộc triển khai tất cả công nghệ ngay từ đầu. Luồng fraud gần thời gian thực sẽ cần thiết kế latency và xử lý streaming chi tiết trong giai đoạn sau.

### 7.2. Technology Stack đề xuất

| Thành phần | Công nghệ |
|---|---|
| Data Generator | Python, Faker, NumPy |
| Source Database | PostgreSQL, MySQL, SQL Server (mô phỏng hệ thống thẻ) |
| CDC | Debezium |
| Message Broker | Apache Kafka |
| Object Storage | MinIO |
| Lakehouse Table Format | Apache Iceberg |
| Data Processing | Apache Spark |
| Orchestration | Apache Airflow |
| Transformation | dbt |
| Query Engine | Trino |
| OLAP | ClickHouse |
| Data Quality | Great Expectations, dbt tests |
| Data Catalog | OpenMetadata |
| Visualization | Apache Superset |
| Infrastructure | Docker Compose, sau đó Kubernetes |
| CI/CD | GitHub Actions |

Ưu tiên công nghệ open-source khi có thể để triển khai trên máy cá nhân mà không phụ thuộc vào chi phí cloud. Công nghệ và tài nguyên triển khai cụ thể sẽ được lựa chọn ở giai đoạn thiết kế.

## 8. Data Simulator phải có tính thực tế

Simulator cần có trạng thái và quy tắc nghiệp vụ thay vì random các dòng dữ liệu độc lập.

| Nhóm mô phỏng | Nội dung |
|---|---|
| Temporal Patterns | Giờ cao điểm, ngày nhận lương, cuối tháng, ngày lễ |
| Customer Behavior | Thu nhập, độ tuổi, nghề nghiệp, thói quen chi tiêu |
| Data Anomalies | Duplicate, missing values, late events, schema changes |
| Risk Scenarios | Nợ quá hạn, gian lận, giao dịch đáng ngờ |

### Kịch bản sự cố production cần giả lập

- Message được gửi hoặc tiêu thụ trùng lặp.
- Database mất kết nối.
- Pipeline bị crash giữa chừng.
- Dữ liệu đến sai thứ tự hoặc đến muộn.
- Thay đổi schema của hệ thống nguồn.
- Báo cáo tài chính không cân bằng.

Các quy luật trên là giả định để xây dựng dữ liệu tổng hợp, chưa phải kết quả phân tích dữ liệu ngân hàng thực tế.

## 9. Các Data Product cuối cùng

Sau khi xây dựng nền tảng, cung cấp những Data Mart phục vụ từng phòng ban.

| Data Mart | Chỉ số nghiệp vụ (KPI) |
|---|---|
| Executive Mart | Total Assets, Total Deposits, Total Loans |
| Customer 360 | Customer Lifetime Value, Active Customers |
| Transaction Mart | Transaction Volume, Success Rate, Transaction Value |
| Credit Risk Mart | DPD, Outstanding Balance, NPL Ratio |
| Finance Mart | Net Interest Income, Fee Income, Operating Expense |
| Fraud Mart | Suspicious Transactions, Alert Rate |
| Operations Mart | Failed Transactions, Reconciliation Gap |

### 9.1. Executive Dashboard — Mock data

| KPI | Giá trị minh họa | Thay đổi YoY |
|---|---:|---:|
| Tổng tiền gửi | 85.200 tỷ VND | +8,2% |
| Tổng dư nợ | 68.400 tỷ VND | +6,4% |
| Tỷ lệ nợ xấu (NPL) | 1,82% | — |
| Giao dịch thành công | 99,72% | — |

### 9.2. Khối lượng giao dịch theo tháng

| Tháng | Triệu giao dịch |
|---|---:|
| T1 | 12,2 |
| T2 | 11,8 |
| T3 | 13,4 |
| T4 | 14,1 |
| T5 | 14,6 |
| T6 | 15,2 |
| T7 | 15,4 |
| T8 | 15,1 |
| T9 | 15,8 |
| T10 | 16,2 |
| T11 | 17,1 |
| T12 | 19,2 |

```mermaid
xychart-beta
    title "Khoi luong giao dich theo thang (mock data)"
    x-axis [T1, T2, T3, T4, T5, T6, T7, T8, T9, T10, T11, T12]
    y-axis "Trieu giao dich" 0 --> 20
    bar [12.2, 11.8, 13.4, 14.1, 14.6, 15.2, 15.4, 15.1, 15.8, 16.2, 17.1, 19.2]
```

### 9.3. Cơ cấu giao dịch theo kênh

| Kênh | Tỷ trọng |
|---|---:|
| Mobile Banking | 55% |
| Internet Banking | 20% |
| POS | 12% |
| ATM | 8% |
| Chi nhánh | 5% |

```mermaid
pie showData
    title Co cau giao dich theo kenh
    "Mobile Banking" : 55
    "Internet Banking" : 20
    "POS" : 12
    "ATM" : 8
    "Chi nhanh" : 5
```

> Các KPI và chuỗi số liệu dashboard chỉ để minh họa, chưa được sinh từ simulator hay đối soát với quy mô giao dịch trung bình ở phần 1. Công thức KPI, kỳ báo cáo và nguồn dữ liệu sẽ được thống nhất trong Phase 1.

## 10. Roadmap thực hiện toàn bộ project

| Phase | Tên giai đoạn | Nội dung |
|---|---|---|
| 0 | Business Domain Analysis | Cách ngân hàng vận hành, dòng tiền, sản phẩm tài chính, kế toán ngân hàng, vòng đời giao dịch |
| 1 | Business Requirements | Stakeholder, business use case, KPI, SLA, yêu cầu phi chức năng |
| 2 | Operational Data Modeling | ERD, OLTP schema, Data Dictionary, Business Rules, Data Contract |
| 3 | Synthetic Data Generation | Banking Simulator, historical data, real-time events, kịch bản lỗi |
| 4 | Data Ingestion | Full Load, Incremental Load, CDC, Batch, Streaming |
| 5 | Data Lakehouse | Bronze, Silver, Gold, partitioning, schema evolution, compaction |
| 6 | Analytical Data Modeling | Star Schema, Fact, Dimension, SCD Type 2, Snapshot Fact, Transaction Fact |
| 7 | Data Quality & Reconciliation | Kiểm thử dữ liệu, đối soát tài chính, idempotency, late-arriving data |
| 8 | Data Serving | Data Mart, OLAP, Dashboard, near-real-time analytics |
| 9 | Production Engineering | Monitoring, Alerting, CI/CD, Data Lineage, bảo mật PII, disaster recovery, performance testing |

## 11. Lựa chọn phạm vi project

### Option A — Retail Banking Data Platform

Tập trung vào ngân hàng bán lẻ: khách hàng, tài khoản, tiền gửi, chuyển khoản, thẻ, khoản vay và báo cáo kinh doanh.

**Kiến thức DE:** Batch, CDC, Streaming, Data Warehouse và Lakehouse.

### Option B — Credit Risk & Lending Platform

Tập trung vào hồ sơ vay, giải ngân, lịch trả nợ, nợ quá hạn, credit scoring và quản trị rủi ro.

**Kiến thức DE:** Temporal Modeling, Snapshot Fact, dữ liệu lịch sử, Feature Engineering.

### Option C — Real-time Payment & Fraud Platform

Tập trung vào giao dịch tốc độ cao, phát hiện bất thường và xử lý dữ liệu thời gian thực.

**Kiến thức DE:** Kafka, Flink, Stateful Processing, Windowing, Event Time, Exactly-once Processing.

### Phạm vi đề xuất

Chọn **Option A** làm project tổng thể, sau đó tích hợp B và C dưới dạng các sub-project, hình thành một hệ sinh thái dữ liệu thống nhất.

```mermaid
flowchart TD
    N[NovaBank Data Platform]
    N --> A[Retail Banking - Core Platform]
    A --> B[Credit Risk and Lending]
    A --> C[Real-time Payment and Fraud]
```

Các quyết định về quy mô ngân hàng, công nghệ và kiến trúc mới là đề xuất ban đầu. Không cần sinh hàng trăm triệu bản ghi ngay; simulator có thể có nhiều mức scale để phù hợp với cấu hình máy.

## 12. Bước tiếp theo

Bắt đầu với **Phase 0 — Banking Business Domain Analysis**, chưa viết code, chưa dựng Kafka hay Airflow.

### Phân vai trong dự án

| Vai trò | Người đảm nhiệm |
|---|---|
| Business Analyst | ChatGPT |
| Banking Domain Expert (mô phỏng) | ChatGPT |
| Stakeholder (mô phỏng) | ChatGPT |
| Data Architect | ChatGPT và người thực hiện cùng thiết kế |
| Data Engineer | Người thực hiện project |

### Nội dung cần tìm hiểu đầu tiên

- [ ] Ngân hàng kiếm tiền như thế nào?
- [ ] Dòng tiền trong ngân hàng đi đâu?
- [ ] Tại sao tiền gửi khách hàng là liability của ngân hàng?
- [ ] Tại sao khoản vay là asset của ngân hàng?
- [ ] Giao dịch được hạch toán như thế nào?
- [ ] Những dữ liệu nào cần tồn tại để mô tả đúng nghiệp vụ và tại sao?

Mục tiêu cuối cùng là khi đi phỏng vấn Data Engineer trong lĩnh vực Banking & Finance, người thực hiện không chỉ giải thích được pipeline chạy như thế nào, mà còn giải thích được **tại sao pipeline đó phải tồn tại và nó đang giải quyết vấn đề kinh doanh gì**.


## 13. Decision Log

Ghi lại mọi quyết định trước khi code, kèm lý do, để sau này nhìn lại biết vì sao chọn như vậy. Trạng thái: **Chốt**, **Bài tập** (Bình tự làm), **Bình chọn** (chưa chốt).

### 13.1. Nhóm 1 — Business

| # | Quyết định | Trạng thái | Nội dung | Lý do |
|---|---|---|---|---|
| D-01 | Giờ chốt sổ | Chốt | Business date = ngày dương lịch, EOD chạy hằng ngày lúc 23:00, kể cả cuối tuần và lễ. Giao dịch từ 23:00 thuộc business date hôm sau | Ngân hàng số phục vụ 24/7 nên sổ phải chốt mỗi ngày; nhưng quyết toán liên ngân hàng và kênh chuyển thường chỉ chạy ngày làm việc, tạo ra độ vênh cần đối soát |
| D-02 | Lãi suất, phí | Chốt | Xem bảng 13.3 | Bám diễn biến thị trường Việt Nam năm 2026; lãi suất thay đổi theo thời gian để luyện SCD2 cho bảng sản phẩm |
| D-03 | Đồng tiền, VAT | Chốt | Chỉ VND. Phí chưa tính VAT trong MVP; thêm VAT ở v1.5 | Biểu phí ngân hàng thường ghi "chưa gồm VAT", nên mở rộng sau là tự nhiên |
| D-04 | Phạm vi MVP | Chốt | Mục 2.1, bổ sung kênh chuyển thường cho lệnh từ 500 triệu (BR-12) và trạng thái KYC (BR-11) | Hai quy định đang áp dụng thật, tạo ra giao dịch treo qua cuối tuần và giao dịch bị chặn |
| D-05 | Lịch mô phỏng | Chốt | 01/12/2025 – 30/11/2026. Lịch nghỉ lễ lấy từ thông báo chính thức, lưu thành dữ liệu tham chiếu `holidays`. Tết Bính Ngọ: nghỉ 14/02 – 22/02/2026 | Bao trọn: chốt sổ cuối năm 31/12/2025, Tết, 30/4–1/5, 2/9, và hai lần đổi lãi suất năm 2026 |
| D-06 | Quy tắc "cùng một khách hàng" | Chốt | Khóa định danh là số CCCD 12 số (giả lập). Hồ sơ CRM cũ còn CMND 9 số thì khớp theo họ tên + ngày sinh + số điện thoại, đánh dấu `NEED_REVIEW` | Từ 2025 tài khoản phải gắn CCCD gắn chip, nên dữ liệu cũ còn CMND là lỗi tự nhiên của ngân hàng thật |
| D-07 | Bút toán EV03–EV16 | Bài tập | Bình điền ở mục 2.5, Claude review | Đây là kiến thức nền, không phải lựa chọn |

### 13.2. Nhóm 2 — Simulator và dữ liệu

| # | Quyết định | Trạng thái | Nội dung |
|---|---|---|---|
| D-08 | Scale | Chốt | Mức **S** cho MVP: 20.000 khách hàng, 12 tháng, khoảng 5.000 giao dịch/ngày (≈1,8 triệu giao dịch). Mức **XS** (1.000 khách, 3 tháng) để dev và test |
| D-09 | Chế độ sinh | Chốt | Cả hai: sinh lịch sử từ 01/12/2025 đến một ngày cắt, lưu trạng thái, sau đó chạy tiếp **từng business date** như đồng hồ thật. Nhờ vậy luyện được cả backfill lẫn incremental load |
| D-10 | Hệ thống nguồn MVP | Chốt | Core Banking (DB quan hệ), CRM (DB quan hệ), GL (DB quan hệ, nhận batch sau EOD), file đối soát NAPAS (CSV, mỗi ngày làm việc một file), Mobile events (JSON Lines theo giờ), dữ liệu tham chiếu (lịch nghỉ, bảng lãi suất, biểu phí: CSV). Card và Loan để sau |
| D-11 | ID và timezone | Chốt | Xem bảng 13.4 |
| D-12 | Kịch bản lỗi | Chốt | Xem bảng 13.5 |
| D-13 | Ground truth | Chốt | Lưu riêng, pipeline không bao giờ đọc, chỉ test đọc: số dư đúng từng tài khoản từng ngày; bảng `person_id` ↔ mọi mã khách hàng; trạng thái cuối cùng đúng của từng giao dịch; danh mục lỗi đã inject (mã lỗi, loại, khóa bị ảnh hưởng, ngày) |
| D-14 | Tái lập | Chốt | Seed nằm trong file config. Cùng seed + cùng config phải ra dữ liệu giống hệt (kiểm bằng checksum) |

### 13.3. Bảng lãi suất và biểu phí (D-02)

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

**Chỉ số hiệu chỉnh (calibration):** dữ liệu sinh ra phải "trông giống thật" ở các mức sau, nếu lệch thì chỉnh tham số simulator:

| Chỉ số | Mục tiêu |
|---|---|
| Tỷ lệ CASA | 20–25% (thấp hơn nhóm dẫn đầu thị trường, quanh 32–35%) |
| Tỷ lệ giao dịch chuyển tiền online trên 10 triệu | Khoảng 11% |
| Tỷ trọng kênh (MVP) | Mobile 78%, Internet 12%, Quầy 10% (D-38) |

### 13.4. Định dạng ID và timezone theo nguồn (D-11)

| Nguồn | Khóa chính | Thời gian | Điểm "khó chịu" cố ý |
|---|---|---|---|
| CRM | `customer_code` dạng `KH` + 8 số | UTC, có timezone | Có hồ sơ trùng; một số hồ sơ cũ dùng CMND 9 số |
| Core Banking | `cif` 10 số; số tài khoản 13 số | Giờ Việt Nam, **không** lưu timezone | Một phần khách không có `customer_code` của CRM, phải khớp qua CCCD |
| GL | `journal_id` | Chỉ có `business_date`, không có giờ | Bút toán dự chi lãi chỉ có số tổng theo sản phẩm |
| File NAPAS | Số trace của NAPAS + mã giao dịch của NovaBank | Giờ Việt Nam | Ngày quyết toán khác ngày giao dịch |
| Mobile events | `event_id` UUID, `device_id` | Epoch milliseconds, UTC | Đến muộn, sai thứ tự |

### 13.5. Kịch bản lỗi MVP (D-12)

| # | Lỗi | Tần suất |
|---|---|---|
| C-01A | Extract từ Core bị trùng (Core chỉ xử lý một lần) | 0,05% giao dịch |
| C-02 | Mobile events đến muộn 1–48 giờ | 2% sự kiện |
| C-03 | File NAPAS thiếu giao dịch hoặc lệch số tiền | 0,02% giao dịch liên ngân hàng |
| C-04 | NAPAS trả kết quả muộn, giao dịch `PENDING` qua đêm | 0,5% giao dịch liên ngân hàng |
| C-05 | GL thật sự không nhận được batch của một ngày | 1 lần/12 tháng |
| C-06A | Platform nhận trùng một batch GL | 1 lần/12 tháng |
| C-07 | CRM đổi schema: thêm `email`, đổi tên `phone` → `mobile_phone` | Ngày 01/06/2026 |
| C-08 | Hồ sơ khách hàng trùng trong CRM | 1,5% khách hàng |
| C-09 | Cập nhật CRM đến sai thứ tự (`updated_at` cũ hơn bản đã có) | 0,1% bản ghi cập nhật |
| C-10 | Mất vĩnh viễn Mobile events của 1 giờ, không có nguồn phát lại (manifest vẫn còn) | 1 lần/12 tháng |
| C-11 | Core thật sự trừ tiền hai lần cho một yêu cầu, tự đảo vào hôm sau | 0,01% giao dịch |

### 13.6. Nhóm 3 — Tech stack

D-15 đến D-25: **Bình chọn**, chưa chốt. Các lựa chọn và câu hỏi cần trả lời đã liệt kê khi lập danh sách quyết định.

### 13.7. Nhóm 4 — Cách làm

| # | Quyết định | Trạng thái | Nội dung |
|---|---|---|---|
| D-26 | Tiêu chí hoàn thành MVP | Chốt | Xem 13.8 |
| D-27 | Vị trí so với roadmap | Chốt | Side project, chạy song song roadmap 6 tháng |
| D-28 | Quan hệ với fraud-detection | Chốt | Không liên quan |
| D-29 | Repo | Chốt | Repo mới. Cấu trúc thư mục chốt sau khi chọn tech stack; phần tài liệu đặt trong `docs/`, mỗi quyết định kiến trúc một file ADR |

### 13.8. Definition of Done cho MVP (D-26, sửa theo review)

MVP được coi là xong khi đạt đủ 8 tiêu chí:

1. **Simulator đúng:** ground truth thỏa 4 bất biến ở D-39.
2. **Tái lập được:** chạy 2 lần cùng seed và config ra checksum giống nhau. Checksum chỉ tính trên dữ liệu nghiệp vụ, loại trừ metadata như thời gian chạy.
3. **Hai chế độ chạy:** backfill toàn bộ lịch sử, và chạy hằng ngày cho business date mới.
4. **Idempotent:** chạy lại cùng input thì dữ liệu nghiệp vụ không đổi; input thay đổi hợp lệ thì kết quả cập nhật theo.
5. **Trả lời được REQ-01 đến REQ-06,** mỗi yêu cầu có bảng hoặc query, test và bằng chứng. REQ-06 trả kết quả dưới 60 giây ở mức S trên cấu hình máy ghi trong README.
6. **Xử lý lỗi đúng theo bảng 13.13.** Mỗi loại lỗi đo **riêng** precision và recall, không gộp thành một tỷ lệ chung. Mục tiêu: 100% cho C-01A, C-03, C-05, C-06A, C-07, C-09, C-10, C-11; precision và recall ≥ 95% cho C-08.
7. **Đúng tiền:** 0 journal không cân lọt vào báo cáo chính thức. Sau khi phục hồi các lỗi phục hồi được, số dư tiền gửi khớp ground truth đến từng đồng. Báo cáo dính lỗi không phục hồi được phải mang nhãn `INCOMPLETE`.
8. **Người khác chạy được:** clone repo, làm theo README là chạy được; có sơ đồ kiến trúc và Decision Log.

### 13.9. Nguồn tham khảo cho các quyết định

- Quy định xác thực sinh trắc học (QĐ 2345/QĐ-NHNN): https://hoanghamobile.com/tin-tuc/?p=625885
- Tạm dừng giao dịch khi chưa cập nhật sinh trắc học (Thông tư 17/2024/TT-NHNN): https://www.vcci.com.vn/en/news/ba-quy-dinh-moi-tu-1-1-2025-chu-the-ngan-hang-can-biet-de-khong-bi-cat-giao-dich
- Lệnh liên ngân hàng từ 500 triệu: https://baodautu.vn/ngan-hang-nha-nuoc-dung-chuyen-khoan-nhanh-tu-500-trieu-dong-la-dung-quy-dinh-tranh-bi-lua-dao-d572895.html
- Lịch nghỉ Tết Bính Ngọ 2026: https://thitruongtaichinhtiente.vn/print/77774.html
- Biểu phí chuyển tiền tham khảo (Techcombank, ABBank): https://techcombank.com/content/dam/techcombank/public-site/documents/bieu-phi-dich-vu-ngan-hang-dien-tu-va-chuyen-tien-cho-khach-hang-thuong-07102026.pdf , https://abbank.vn/uploads/files/2026/04/24/4b1fdd/phpceggik-bpsme-bieu-phi-b-huy-dong-dich-vu-69eadde07b823.pdf
- Diễn biến lãi suất 2026: https://www.vietnamplus.vn/lai-suat-ngan-hang-ngay-2010-lai-suat-tiet-kiem-giam-dong-loat-post1143012.amp , https://www.vietnamplus.vn/lai-suat-ngan-hang-ngay-68-ky-han-3-thang-dang-duoc-muc-lai-suat-toi-da-post1128416.amp
- Tỷ lệ CASA các ngân hàng 2026: https://vietnamfinance.vn/casa-lao-doc-ngan-hang-tim-cach-tang-nguon-von-re-d151451.html
- Tỷ lệ giao dịch trên 10 triệu: https://vnreview.vn/threads/se-ra-sao-neu-sau-1-7-van-chua-kip-xac-thuc-sinh-trac-hoc-chuyen-tien-ngan-hang-co-bi-anh-huong.43238/latest


### 13.10. Quyết định bổ sung sau review v0.3

| # | Quyết định | Nội dung |
|---|---|---|
| D-30 | Trạng thái đầu kỳ | Sinh trực tiếp ảnh chụp trạng thái tại cuối ngày 30/11/2025 rồi ghi một bút toán khởi tạo **EV00**, thay vì chạy "warm-up" thêm một năm. Ảnh chụp gồm: số dư từng tài khoản CASA/TD; các sổ TD đang chạy (ngày mở ≤ 30/11/2025); lãi TD đã dự chi đến 30/11/2025 (TK 4910); `last_customer_initiated_activity_at` (một phần đã gần 12 tháng để có khách chuyển ngủ đông trong kỳ); trạng thái KYC (một phần còn CMND 9 số). Lãi CASA đã trả hết ngày 30/11 nên dự chi CASA đầu kỳ = 0. Phía tài sản dùng TK 1900 "Tài sản ngoài phạm vi MVP" (cho vay, đầu tư) để cân đối, vì ngân hàng thật không giữ phần lớn tài sản ở tiền mặt hay tiền gửi NHNN |
| D-31 | Mô hình giao dịch | Tách request, transaction, status event, posting, journal, settlement như review đề xuất, nhưng **gán mỗi bảng cho đúng hệ thống nguồn sở hữu nó** (bảng 13.12). Trạng thái hợp lệ: `RECEIVED → REJECTED` (thất bại trước hạch toán, không có posting) hoặc `RECEIVED → POSTED → COMPLETED` (nội bộ) hoặc `POSTED → SENT → SUCCESS → SETTLED` / `SENT → FAILED → REVERSED` (liên ngân hàng). Retry cùng `request_id`: Core trả lại giao dịch cũ, không tạo mới |
| D-32 | Đối soát | Áp dụng R1 (Core ↔ GL), R2 (Core ↔ NAPAS), R3 (GL ↔ NAPAS). R1 đối soát **theo từng tài khoản GL** (4210, 4220, 4910…) mỗi business date. Để truy ra giao dịch từ số tổng: Core lưu **GL interface lines** (chi tiết từng posting kèm khóa gộp) và **batch manifest** (số dòng, tổng Nợ, tổng Có). GL chỉ lưu số tổng kèm `gl_batch_id`. Chênh lệch phân loại: `TIMING` (hợp lệ, tự hết), `MISSING`, `DUPLICATE`, `AMOUNT_MISMATCH`, `UNMATCHED` |
| D-33 | Mô hình thời gian | Dùng đủ 7 trường thời gian review đề xuất. `business_date` do **Core gán lúc posting** và không bao giờ đổi: posting trong `[D-1 23:00:00, D 23:00:00)` giờ Việt Nam thuộc ngày D; đúng 23:00:00 thuộc ngày hôm sau. Silver lưu thời gian chuẩn hóa về UTC kèm `business_date`. Báo cáo ngày được tính lại (restate) đến hết ngày làm việc thứ 3 của tháng sau; sau mốc chốt sổ, dữ liệu đến muộn ghi vào kỳ điều chỉnh. REQ-06 trong MVP trả số dư "theo dữ liệu đầy đủ nhất hiện có"; truy vấn "hệ thống biết gì tại thời điểm T" (bitemporal) để v1.5, nhưng vẫn lưu `ingested_at` từ đầu để làm được sau |
| D-34 | Tính lãi | Theo Thông tư 14/2017/TT-NHNN: năm 365 ngày; thời hạn tính lãi theo cách **tính ngày đầu, bỏ ngày cuối**, số dư xác định cuối mỗi ngày; lãi = Σ(số dư × lãi suất ÷ 365). Thông tư không quy định làm tròn, NovaBank tự chốt: dự chi tính NUMERIC 6 chữ số thập phân; bút toán dự chi hằng ngày = `floor(lũy kế hôm nay) − floor(lũy kế hôm qua)` để tổng các ngày luôn khớp số làm tròn của cả kỳ; phần lẻ dưới 1 đồng bỏ khi hết kỳ. CASA: kỳ tính lãi là tháng dương lịch, trả trong EOD ngày cuối tháng. TD: lãi suất cố định lúc mở; ngày đáo hạn = cùng ngày của tháng thứ N, tháng không có ngày đó thì lấy ngày cuối tháng; đáo hạn rơi vào ngày nghỉ vẫn xử lý trong EOD của chính ngày đó (EOD chạy mọi ngày); tái tục gốc, lãi chuyển về CASA. Tất toán trước hạn (chỉ toàn bộ, trong MVP): áp lãi suất không kỳ hạn thấp nhất tại thời điểm rút; đảo phần lãi đã dự chi theo lãi suất TD rồi ghi lại theo lãi suất mới. Rút một phần để v1.5 |
| D-35 | Tính phí | Phí quản lý thu ngày 1 tháng M+1, dựa trên bình quân số dư cuối ngày của tháng M, chỉ tính trên các ngày tài khoản đang mở. Tháng mở tài khoản được miễn. "Tài khoản nhận lương" = có ít nhất 1 khoản lương về trong tháng M. Phí ngủ đông **thay thế** phí quản lý, không thu cả hai. Không đủ số dư thì bỏ qua (`FEE_SKIPPED`), không ghi nợ phí |
| D-36 | Tách trạng thái | Account status: `ACTIVE / DORMANT / CLOSED`. KYC status: `VERIFIED / RESTRICTED_ONLINE / RESTRICTED_ALL`. Customer status suy ra từ tài khoản: `CLOSED` nếu mọi tài khoản đã đóng; `INACTIVE` nếu mọi tài khoản chưa đóng đều ngủ đông; còn lại `ACTIVE` |
| D-37 | Sửa KPI | Thay "Tỷ lệ giao dịch thành công" bằng 2 KPI ở mục 3.1. Mẫu số chỉ gồm giao dịch đã tới trạng thái cuối trong business date; `PENDING` chưa tính. Giao dịch `REVERSED` do NAPAS hoặc hệ thống tính là thất bại kỹ thuật. KPI ngủ đông chỉ xét khách còn ít nhất 1 tài khoản chưa đóng |
| D-38 | Tỷ trọng kênh MVP | Mobile 78%, Internet 12%, Quầy 10%, chỉ tính giao dịch do khách khởi tạo. Giao dịch hệ thống (lãi, phí) không tính vào tỷ trọng kênh |
| D-39 | Bất biến tài chính | (1) Mọi journal cân. (2) Phương trình kế toán Tài sản = Nợ phải trả + Vốn chủ sở hữu (gồm lợi nhuận trong kỳ) đúng ở cuối mỗi business date. (3) Số dư từng tài khoản khách hàng = số dư đầu kỳ + Σ posting. (4) Chỉ tài khoản **khách hàng** (CASA, TD) không được âm; tài khoản trung gian 5010 được phép mang cả hai chiều |
| D-40 | Phát hiện, sửa, phục hồi | Mỗi kịch bản lỗi có kết quả mong đợi riêng (bảng 13.13). Lỗi phục hồi được khi có nguồn hợp lệ để lấy lại (Core giữ GL interface nên batch GL mất thì nạp lại được). Lỗi không phục hồi được thì quarantine, cảnh báo và đánh dấu báo cáo `INCOMPLETE`, không tự sinh dữ liệu thay thế. **Ground truth không bao giờ là nguồn phục hồi** |
| D-41 | Quy mô | Giữ định nghĩa XS/S/M như mục 13.2 (M = 200.000 khách, 3 năm). Dùng công thức ước tính số bản ghi của review, bổ sung: dự chi lãi chi tiết ở Core ≈ số tài khoản × số ngày (≈ 12,8 triệu dòng ở mức S), nhiều ngang daily balance snapshot |
| D-42 | Kết chuyển cuối năm | Thêm **EV19**: kết chuyển số dư thu nhập (7xxx) và chi phí (8xxx) vào lợi nhuận chưa phân phối (6910) tại EOD 31/12/2025. Đây là sự kiện tự nhiên nằm trong kỳ mô phỏng và là phép thử tốt cho bất biến D-39 |

### 13.11. Căn cứ pháp lý đã đối chiếu

| Quy tắc | Văn bản | Điều, khoản | Nội dung dùng trong NovaBank | Mức kiểm chứng |
|---|---|---|---|---|
| D-34 (365 ngày) | Thông tư 14/2017/TT-NHNN | Khoản 1 Điều 4 | Một năm là 365 ngày | Đã đối chiếu nội dung điều khoản |
| D-34 (thời hạn tính lãi) | Thông tư 14/2017/TT-NHNN | Khoản 2 Điều 4 | Hai cách do các bên thỏa thuận; NovaBank chọn "tính ngày đầu, bỏ ngày cuối", số dư cuối ngày | Đã đối chiếu nội dung điều khoản |
| D-34 (công thức) | Thông tư 14/2017/TT-NHNN | Khoản 1 Điều 5 | Lãi ngày = số dư thực tế × lãi suất ÷ 365; lãi kỳ = tổng lãi các ngày | Đã đối chiếu nội dung điều khoản; Thông tư không quy định làm tròn |
| D-34 (tất toán trước hạn) | Thông tư 04/2022/TT-NHNN (sửa đổi bởi Thông tư 47/2024/TT-NHNN) | Khoản 1 Điều 5 | Rút toàn bộ trước hạn: lãi suất tối đa bằng lãi suất không kỳ hạn thấp nhất tại thời điểm rút | Đã đối chiếu nội dung khoản 1 qua nguồn trích dẫn |
| BR-08 | Quyết định 2345/QĐ-NHNN ngày 18/12/2023, hiệu lực 01/7/2024 | **Chưa xác định được điều/khoản** | Sinh trắc học khi chuyển online trên 10 triệu/lần, tổng trên 20 triệu/ngày, hoặc đổi thiết bị | Mới đối chiếu qua nguồn tin thứ cấp; cần đọc văn bản gốc để ghi điều khoản |
| BR-11 | Thông tư 17/2024/TT-NHNN (sửa đổi bởi Thông tư 25/2025/TT-NHNN) | Điểm c khoản 5 Điều 17 | Tạm dừng giao dịch điện tử khi chưa đối chiếu sinh trắc học | Điều khoản theo nguồn tra cứu pháp luật; phần "giấy tờ hết hạn bị chặn mọi kênh" **chưa xác định điều khoản** |
| BR-12 | Thông tư 40/2024/TT-NHNN (đã sửa đổi) | **Chưa xác định được điều/khoản** | Lệnh liên ngân hàng từ 500 triệu đi luồng thường | Nguồn tin thứ cấp. Sau hướng dẫn của NHNN, một số ngân hàng đã cho tách lệnh lại nếu khách xác nhận từng lệnh, nên "không tách lệnh" là **chính sách riêng của NovaBank**, không phải yêu cầu pháp lý |
| D-02 (trần lãi suất) | Quyết định 2411/QĐ-NHNN ngày 01/11/2024 (theo Thông tư 48/2024/TT-NHNN) | **Chưa xác định được điều/khoản** | Không kỳ hạn và dưới 1 tháng tối đa 0,5%/năm; 1 đến dưới 6 tháng tối đa 4,75%/năm. Simulator phải có test kiểm tra bảng lãi suất không vượt trần | Nguồn tin thứ cấp |
| D-02 (mốc 01/11/2026) | Công văn 9736/NHNN-CSTT ngày 21/10/2026 | Khoản 2 | Giảm tối thiểu 0,5%/năm lãi suất bình quân của giao dịch phát sinh mới, kỳ hạn từ 6 tháng, so với kỳ 11–20/10/2026 | Đã đối chiếu nội dung khoản 2. Vì chỉ áp cho giao dịch mới nên sổ cũ giữ lãi suất, khớp D-34 |

Các quy tắc đánh dấu **chưa xác định điều/khoản** vẫn được dùng như **giả định mô phỏng của NovaBank** cho đến khi đọc được văn bản gốc.

### 13.12. Sở hữu dữ liệu và System of Record (D-31, D-32, sửa theo review v0.4)

**Owner** là hệ thống sinh ra dữ liệu. **System of Record (SoR)** là nguồn được tin khi các nguồn mâu thuẫn, xét theo từng thuộc tính.

| Hệ thống | Bảng / dataset | Grain: một dòng là | SoR cho |
|---|---|---|---|
| Mobile / Internet | `payment_requests`, `device_events` + manifest theo giờ | Một yêu cầu từ kênh; một sự kiện thiết bị | Sự kiện xác thực, thiết bị |
| Core (module giao dịch viên) | `payment_requests` kênh BRANCH | Một yêu cầu tại quầy | — |
| CRM | `customers`, `customer_contacts`, `customer_identity_documents` | Một hồ sơ; một phiên bản thông tin liên hệ; một giấy tờ tùy thân | Thông tin liên hệ, giấy tờ tùy thân |
| Core Banking | `accounts`, `account_status_history`, `td_contracts`, `kyc_restrictions` | Một tài khoản; một lần đổi trạng thái; một hợp đồng TD; một lần đổi hạn chế KYC | Số dư, trạng thái tài khoản, trạng thái hạn chế KYC |
| Core Banking | `transactions`, `transaction_status_events`, `account_postings`, `interest_accruals` | Một giao dịch gốc; một lần đổi trạng thái trên một trục (D-44); một biến động số dư; dự chi của một tài khoản trong một ngày | Giao dịch, posting |
| Core Banking | `napas_messages` | Một lệnh gửi hoặc nhận qua NAPAS, có số trace | Liên kết giao dịch ↔ NAPAS |
| Core Banking | `gl_interface_lines`, `gl_batch_manifest` | Một posting gửi sang GL; một batch | Chi tiết đứng sau số tổng của GL |
| General Ledger | `gl_batches`, `journal_headers`, `journal_lines` | Một batch đã nhận; một chứng từ; một dòng Nợ hoặc Có | Báo cáo kế toán |
| NAPAS (bên ngoài) | File đối soát: dòng giao dịch và dòng tổng phiên | Một giao dịch trong một phiên; một phiên quyết toán | Xác nhận bên ngoài. Bút toán EV16 tham chiếu mã phiên; hồ sơ quyết toán là file này, không phải bút toán |
| Data Platform | Khách hàng hợp nhất, fact, dimension | Theo mô hình phân tích | Không phải SoR; là kết quả hợp nhất |

### 13.13. Kết quả mong đợi theo kịch bản lỗi (D-40)

| # | Loại | Kết quả mong đợi | Đơn vị đo |
|---|---|---|---|
| C-01A | Trùng giao nhận | Phát hiện 100%, loại bản sao | Giao dịch |
| C-02 | Tình huống vận hành | Sự kiện đến muộn vẫn vào đúng ngày nghiệp vụ; báo cáo đã phát hành được restate theo D-33 | Sự kiện |
| C-03 | Lỗi dữ liệu | Phát hiện 100%, đưa vào hàng đợi ngoại lệ cho Operations; không tự sửa | Giao dịch |
| C-04 | Tình huống vận hành | Xuất hiện trong danh sách treo REQ-03 khi quá 30 phút; tự hết khi có kết quả | Giao dịch |
| C-05 | Lỗi nguồn, phục hồi được | Phát hiện qua manifest; script người vận hành phát lại batch vào GL (D-47); platform nạp lại; R1 về 0 | Batch |
| C-06A | Trùng giao nhận | Phát hiện 100% qua `gl_batch_id` và checksum, loại batch trùng | Batch |
| C-07 | Thay đổi schema | Phát hiện ngay ở lần nạp đầu tiên theo data contract; pipeline dừng có kiểm soát hoặc ánh xạ cột mới | Sự kiện schema |
| C-08 | Lỗi dữ liệu | Khử trùng theo D-06; đo precision và recall riêng | Cặp hồ sơ |
| C-09 | Lỗi dữ liệu | Không ghi đè bản mới bằng bản cũ | Bản ghi cập nhật |
| C-10 | Lỗi **không** phục hồi được | Phát hiện qua manifest giờ; chỉ data product phụ thuộc Mobile events (REQ-09, phân tích kênh) mang nhãn `INCOMPLETE`; báo cáo tài chính không bị ảnh hưởng | Giờ dữ liệu |
| C-11 | Trùng thực thi | Phản ánh đủ posting gốc, posting trùng và bút toán đảo; số dư khớp ground truth; không xóa gì ở Silver | Giao dịch |


### 13.14. Quyết định bổ sung sau review v0.4-draft

Review v0.4 đề xuất 11 quyết định mới (D-43 đến D-53). Năm đề xuất trùng với quyết định đã có, nên được **gộp vào quyết định cũ** (xem 13.15). Chỉ 6 quyết định dưới đây là mới.

| # | Quyết định | Nội dung |
|---|---|---|
| D-43 | Ràng buộc thanh khoản | TK 1010 không âm **theo từng chi nhánh**; TK 1110 không âm; TK 1900 chỉ thay đổi qua sự kiện có quy tắc, không dùng để tự bù chênh lệch. Simulator hiệu chỉnh để dòng tiền về (lương, nhận liên ngân hàng) xấp xỉ dòng tiền đi. EV26: cuối ngày, quỹ chi nhánh dưới ngưỡng thì nhận tiền từ NHNN, vượt trần thì nộp về. Nếu 1110 vẫn chạm ngưỡng âm thì coi là **tham số simulator sai** và dừng chạy, không tự bù. Thu nhập trừ chi phí chỉ gọi là "kết quả trong phạm vi MVP"; kết quả âm là bình thường vì TK 1900 không sinh lãi |
| D-44 | Ba trục trạng thái (thay phần trạng thái của D-31) | `transaction_status`: RECEIVED, PROCESSING, SUCCESS, REJECTED, FAILED. `posting_status`: NOT_POSTED, POSTED, REVERSED. `settlement_status`: NOT_APPLICABLE, PENDING, SETTLED, FAILED. Giao dịch thành công với khách khi `transaction_status = SUCCESS`, không đợi quyết toán. REQ-03 tách hai danh sách: chờ kết quả thanh toán (PROCESSING quá 30 phút) và chờ quyết toán (settlement PENDING, hợp lệ đến phiên quyết toán kế tiếp). KPI tính theo **giao dịch gốc** (không theo từng lần thử), vào `business_date` lúc khởi tạo; giao dịch bị đảo về sau thì restate ngày gốc theo D-33. Ma trận chuyển trạng thái và các tổ hợp hợp lệ nằm trong `transaction_lifecycle.md` |
| D-45 | Thứ tự EOD | Theo 8 bước của review, cộng 4 quy tắc: (a) posting do EOD sinh cho ngày D mang `business_date = D` dù job chạy sau 23:00, đây là ngoại lệ của D-33; (b) căn cứ dự chi ngày D là số dư sau mọi posting của khách thuộc ngày D, **trước** các posting hệ thống trong EOD ngày D; posting hệ thống (trả lãi, thu phí, tất toán) chỉ ảnh hưởng căn cứ từ D+1; (c) sổ TD đáo hạn ngày D không dự chi ngày D (bỏ ngày cuối), sổ tái tục bắt đầu dự chi ngay ngày D (tính ngày đầu); (d) EV19 chạy cuối cùng trong EOD ngày 31/12 |
| D-46 | Trùng giao nhận và trùng thực thi | **C-01A**: extract trùng, Core chỉ xử lý một lần; platform loại bản sao. **C-06A**: platform nhận trùng batch GL; loại theo `gl_batch_id` và checksum. **C-11**: Core thật sự trừ tiền hai lần; Core tự đảo vào hôm sau; platform phản ánh đủ cả posting lẫn bút toán đảo, không xóa gì. GL hạch toán trùng thật (C-06B) đưa vào backlog |
| D-47 | Ranh giới phục hồi | Platform **chỉ đọc** nguồn, không sửa Core hay GL. C-05 nghĩa là GL thật sự không nhận được batch: một script "người vận hành nguồn" (mô phỏng người có quyền) phát lại batch từ GL interface vào GL, sau đó platform nạp lại. Trường hợp platform tự nạp thiếu chỉ cần nạp lại; đây là bài test idempotency, không phải kịch bản lỗi |
| D-48 | Tính đầy đủ dữ liệu | Mỗi nguồn file có manifest độc lập: partition mong đợi, số dòng, checksum, và xác nhận rõ "0 dòng" khi không có dữ liệu. Manifest GL bổ sung checksum chi tiết, checksum tổng hợp (không so chéo hai checksum này), `aggregation_rule_version`, tổng Nợ/Có theo từng `aggregation_key` (TK GL, chi nhánh, sản phẩm, business date). Nhãn `INCOMPLETE` chỉ gắn cho data product phụ thuộc nguồn bị thiếu, dựa trên bảng phụ thuộc. **Ground truth và danh mục lỗi không bao giờ là input của pipeline** |

### 13.15. Sửa các quyết định cũ theo review v0.4

| Quyết định | Sửa |
|---|---|
| D-31 | Phần trạng thái thay bằng D-44. Giao dịch tại quầy do module giao dịch viên của Core tạo request. `request_id` = mã kênh + UUID, nên không trùng giữa các kênh |
| D-32 | Manifest theo D-48. REQ-01 sửa câu hỏi: truy ra batch hoặc nhóm bị lệch và các posting liên quan, chỉ ra giao dịch cụ thể khi đủ bằng chứng |
| D-33 | Thêm ngoại lệ D-45(a) cho posting do EOD sinh |
| D-37 | Grain và kỳ báo cáo theo D-44 |
| D-42 | Trạng thái đầu kỳ (EV00) gồm cả số lũy kế thu nhập và chi phí tháng 1–11/2025, nên EV19 kết chuyển **đủ năm 2025** (trong phạm vi MVP) |
| 13.12 | Bổ sung bảng và System of Record theo từng thuộc tính |
| Gộp | D-43 của review vào D-30 + D-39 + D-43; D-46 của review vào 13.12; D-47 của review vào D-48; D-52 của review vào D-42; D-53 của review vào D-44 |
| Không nhận | Nghiêng về một engine cho cả Silver và Gold (A2.5): thuộc D-15 đến D-25, do Bình chọn |

---

*Document status: Initial project proposal. Business rules, data contracts, KPI definitions, SLA và kiến trúc triển khai chi tiết sẽ được phát triển trong các phase tiếp theo.*
