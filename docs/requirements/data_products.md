# Data products

> **Trạng thái:** Mục 9.1–9.3 là **Target / mock**, không phải đầu ra MVP  
> **Nguồn migration:** proposal rev 2: mục 9

Đầu ra của MVP là các câu trả lời cho REQ-01–REQ-06 và REQ-09 ([business_requirements.md](business_requirements.md)). Bảng phụ thuộc giữa data product và nguồn (cần cho nhãn `INCOMPLETE`, D-48) **chưa được định nghĩa**: xem backlog.

## Data mart mục tiêu và dashboard minh họa (Target)

> Dashboard dưới đây có Tổng dư nợ, NPL, ATM, POS: thuộc v1.5/v2, không phải MVP. Tỷ trọng kênh MVP dùng cho simulator nằm ở [scale_profiles.md](../simulator/scale_profiles.md).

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

#### 9.1. Executive Dashboard — Mock data

| KPI | Giá trị minh họa | Thay đổi YoY |
|---|---:|---:|
| Tổng tiền gửi | 85.200 tỷ VND | +8,2% |
| Tổng dư nợ | 68.400 tỷ VND | +6,4% |
| Tỷ lệ nợ xấu (NPL) | 1,82% | — |
| Giao dịch thành công | 99,72% | — |

#### 9.2. Khối lượng giao dịch theo tháng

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

#### 9.3. Cơ cấu giao dịch theo kênh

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
