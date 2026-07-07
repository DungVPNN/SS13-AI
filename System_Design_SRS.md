# TÀI LIỆU ĐẶC TẢ YÊU CẦU PHẦN MỀM (SRS)
## HỆ THỐNG QUẢN LÝ BỆNH VIỆN ĐA KHOA — SMART HOSPITAL

| Thông tin | Nội dung |
| --- | --- |
| Tên hệ thống | Smart Hospital Management System (SHMS) |
| Phiên bản tài liệu | 1.0 |
| Chuẩn tham chiếu | IEEE 830-1998 |
| Vai trò thực hiện | IT Consultant & System Analyst |
| Ngày lập | 06/07/2026 |

---

## MỤC LỤC
1. Giới thiệu
2. Mô tả tổng quan
3. Yêu cầu chức năng (Functional Requirements)
4. Yêu cầu phi chức năng (Non-Functional Requirements)
5. Các sơ đồ thiết kế (Diagrams)
6. Đặc tả chi tiết Use Case
7. Phụ lục

---

## 1. GIỚI THIỆU

### 1.1 Mục đích
Tài liệu này đặc tả đầy đủ các yêu cầu chức năng và phi chức năng của **Hệ thống Quản lý Bệnh viện Đa khoa (Smart Hospital Management System — SHMS)**. Tài liệu dành cho đội phát triển, kiểm thử, quản lý dự án và các bên liên quan (bệnh viện chủ đầu tư) làm cơ sở thống nhất để thiết kế, xây dựng và nghiệm thu phần mềm.

### 1.2 Phạm vi (Scope)
SHMS số hóa toàn bộ quy trình vận hành của một bệnh viện đa khoa quy mô trung bình (200–300 giường), thay thế các quy trình giấy tờ thủ công. Hệ thống bao gồm **6 phân hệ (module) cốt lõi** và phục vụ **5 nhóm người dùng (actor)**, vượt yêu cầu tối thiểu (3 module, 3 actor).

**Ngoài phạm vi (Out of scope) phiên bản 1.0:** tích hợp máy xét nghiệm LIS/PACS chuyên sâu, telemedicine (khám từ xa), ứng dụng di động cho bệnh nhân (dự kiến giai đoạn 2).

### 1.3 Định nghĩa & Từ viết tắt
| Thuật ngữ | Ý nghĩa |
| --- | --- |
| SRS | Software Requirements Specification |
| HIS | Hospital Information System |
| EMR | Electronic Medical Record — Hồ sơ bệnh án điện tử |
| FR / NFR | Functional / Non-Functional Requirement |
| Actor | Đối tượng người dùng tương tác với hệ thống |
| POS | Point of Sale — điểm thanh toán |

---

## 2. MÔ TẢ TỔNG QUAN

### 2.1 Bối cảnh nghiệp vụ
Bệnh viện đang quản lý bằng sổ giấy và các file Excel rời rạc, dẫn tới: trùng lịch khám, thất lạc hồ sơ bệnh án, sai sót khi kê đơn/cấp thuốc, khó tra cứu lịch sử điều trị, và không tổng hợp được báo cáo doanh thu/tồn kho thuốc theo thời gian thực. SHMS giải quyết các vấn đề này bằng một nền tảng dữ liệu tập trung.

### 2.2 Các phân hệ cốt lõi (Modules)
| Mã | Module | Mô tả |
| --- | --- | --- |
| M1 | Quản lý Tiếp nhận & Lịch hẹn (Reception & Appointment) | Đăng ký bệnh nhân, đặt/xác nhận lịch khám, check-in. |
| M2 | Quản lý Khám bệnh & Hồ sơ điện tử (EMR) | Ghi nhận triệu chứng, chẩn đoán, chỉ định, lưu bệnh án. |
| M3 | Quản lý Kê đơn & Dược (Prescription & Pharmacy) | Bác sĩ kê đơn; Dược sĩ kiểm tra tồn kho, cấp phát thuốc. |
| M4 | Quản lý Viện phí & Thanh toán (Billing) | Lập hóa đơn, thanh toán, đối soát bảo hiểm y tế. |
| M5 | Quản trị & Phân quyền (Administration) | Quản lý tài khoản, vai trò, danh mục, cấu hình. |
| M6 | Báo cáo & Thống kê (Reporting) | Báo cáo doanh thu, lượt khám, tồn kho thuốc, hiệu suất. |

### 2.3 Các nhóm người dùng (Actors)
| Actor | Vai trò & Quyền hạn chính |
| --- | --- |
| Bệnh nhân (Patient) | Đăng ký, đặt lịch khám online, xem lịch sử khám & hóa đơn. |
| Lễ tân (Receptionist) | Tiếp nhận, xác nhận lịch, check-in, thu viện phí. |
| Bác sĩ (Doctor) | Khám bệnh, ghi bệnh án, chẩn đoán, kê đơn thuốc. |
| Dược sĩ (Pharmacist) | Kiểm tra đơn thuốc, quản lý kho thuốc, cấp phát thuốc. |
| Quản trị viên (Admin) | Quản lý người dùng, phân quyền, danh mục, xem báo cáo. |

---

## 3. YÊU CẦU CHỨC NĂNG (FUNCTIONAL REQUIREMENTS)

### 3.1 Module Tiếp nhận & Lịch hẹn (M1)
| Mã | Mô tả |
| --- | --- |
| FR-APP-01 | Hệ thống PHẢI cho phép Bệnh nhân đăng ký tài khoản và hồ sơ cá nhân. |
| FR-APP-02 | Hệ thống PHẢI cho phép Bệnh nhân đặt lịch khám online theo chuyên khoa và bác sĩ. |
| FR-APP-03 | Hệ thống PHẢI cho phép Lễ tân xác nhận, sửa hoặc hủy lịch hẹn. |
| FR-APP-04 | Hệ thống PHẢI cho phép Lễ tân thực hiện check-in bệnh nhân khi đến khám. |
| FR-APP-05 | Hệ thống PHẢI tự động cảnh báo khi có xung đột lịch (trùng khung giờ của bác sĩ). |

### 3.2 Module Khám bệnh & EMR (M2)
| Mã | Mô tả |
| --- | --- |
| FR-EMR-01 | Hệ thống PHẢI cho phép Bác sĩ xem danh sách bệnh nhân đã check-in. |
| FR-EMR-02 | Hệ thống PHẢI cho phép Bác sĩ ghi nhận triệu chứng, chẩn đoán và chỉ định. |
| FR-EMR-03 | Hệ thống PHẢI lưu trữ bệnh án điện tử gắn với lịch sử của từng bệnh nhân. |
| FR-EMR-04 | Hệ thống PHẢI cho phép Bác sĩ tra cứu lịch sử khám của bệnh nhân. |

### 3.3 Module Kê đơn & Dược (M3)
| Mã | Mô tả |
| --- | --- |
| FR-PHA-01 | Hệ thống PHẢI cho phép Bác sĩ kê đơn thuốc gắn với bệnh án. |
| FR-PHA-02 | Hệ thống PHẢI cho phép Dược sĩ xem đơn thuốc và kiểm tra tồn kho. |
| FR-PHA-03 | Hệ thống PHẢI cho phép Dược sĩ cấp phát thuốc và trừ tồn kho tự động. |
| FR-PHA-04 | Hệ thống PHẢI cảnh báo Dược sĩ khi thuốc sắp hết hạn hoặc dưới định mức tồn. |

### 3.4 Module Viện phí & Thanh toán (M4)
| Mã | Mô tả |
| --- | --- |
| FR-BIL-01 | Hệ thống PHẢI tự động tổng hợp chi phí (khám + thuốc + dịch vụ) thành hóa đơn. |
| FR-BIL-02 | Hệ thống PHẢI cho phép Lễ tân thu tiền và ghi nhận trạng thái thanh toán. |
| FR-BIL-03 | Hệ thống PHẢI hỗ trợ tính phần chi trả bảo hiểm y tế (BHYT). |

### 3.5 Module Quản trị (M5)
| Mã | Mô tả |
| --- | --- |
| FR-ADM-01 | Hệ thống PHẢI cho phép Admin tạo/khóa tài khoản và gán vai trò. |
| FR-ADM-02 | Hệ thống PHẢI cho phép Admin cấu hình danh mục (chuyên khoa, dịch vụ, thuốc). |

### 3.6 Module Báo cáo (M6)
| Mã | Mô tả |
| --- | --- |
| FR-REP-01 | Hệ thống PHẢI cho phép Admin xem báo cáo doanh thu và lượt khám theo thời gian. |
| FR-REP-02 | Hệ thống PHẢI cho phép Admin xuất báo cáo tồn kho thuốc ra Excel/PDF. |

---

## 4. YÊU CẦU PHI CHỨC NĂNG (NON-FUNCTIONAL REQUIREMENTS)

| Mã | Loại | Mô tả |
| --- | --- | --- |
| NFR-01 | Bảo mật | Dữ liệu bệnh nhân PHẢI được mã hóa (at-rest & in-transit, TLS 1.2+), tuân thủ Nghị định 13/2023/NĐ-CP về bảo vệ dữ liệu cá nhân. |
| NFR-02 | Phân quyền | Hệ thống PHẢI áp dụng RBAC (Role-Based Access Control); mỗi actor chỉ thấy dữ liệu trong phạm vi quyền hạn. |
| NFR-03 | Audit log | Mọi thao tác trên bệnh án và đơn thuốc PHẢI được ghi log (ai, khi nào, làm gì). |
| NFR-04 | Hiệu năng | Tra cứu hồ sơ bệnh án PHẢI trả kết quả trong ≤ 2 giây với 500 người dùng đồng thời. |
| NFR-05 | Tính sẵn sàng | Hệ thống PHẢI đạt uptime ≥ 99.5%; có cơ chế sao lưu dữ liệu hằng ngày. |
| NFR-06 | Khả dụng | Giao diện tiếng Việt, thân thiện, tối đa 3 cú click để hoàn tất thao tác thường dùng. |
| NFR-07 | Khả năng mở rộng | Kiến trúc phải cho phép thêm module (LIS/PACS) mà không ảnh hưởng lõi. |

---

## 5. CÁC SƠ ĐỒ THIẾT KẾ (DIAGRAMS)

> Các sơ đồ dưới đây viết bằng cú pháp **Mermaid**. Khi xuất PDF/DOCX cần render thành hình ảnh (dùng mermaid.live hoặc plugin Mermaid).

### 5.1 Sơ đồ Use Case tổng quát
```mermaid
flowchart LR
    Patient([Bệnh nhân])
    Reception([Lễ tân])
    Doctor([Bác sĩ])
    Pharmacist([Dược sĩ])
    Admin([Quản trị viên])

    subgraph SHMS[Hệ thống Smart Hospital]
      UC1((Đăng ký & Đặt lịch))
      UC2((Xác nhận & Check-in))
      UC3((Khám & Ghi bệnh án))
      UC4((Kê đơn thuốc))
      UC5((Cấp phát thuốc & Quản lý kho))
      UC6((Lập & Thu viện phí))
      UC7((Quản lý người dùng & Phân quyền))
      UC8((Xem báo cáo thống kê))
    end

    Patient --> UC1
    Patient --> UC6
    Reception --> UC2
    Reception --> UC6
    Doctor --> UC3
    Doctor --> UC4
    Pharmacist --> UC5
    Admin --> UC7
    Admin --> UC8
```

### 5.2 Sơ đồ tuần tự — Luồng khám bệnh trọn vẹn
```mermaid
sequenceDiagram
    actor P as Bệnh nhân
    actor R as Lễ tân
    actor D as Bác sĩ
    actor Ph as Dược sĩ
    participant S as Hệ thống SHMS

    P->>S: Đặt lịch khám online
    S-->>P: Xác nhận (status = PENDING)
    R->>S: Xác nhận lịch (status = CONFIRMED)
    P->>R: Đến bệnh viện
    R->>S: Check-in (status = CHECKED_IN)
    S-->>D: Hiển thị trong danh sách chờ khám
    D->>S: Ghi triệu chứng, chẩn đoán (tạo bệnh án)
    D->>S: Kê đơn thuốc
    S-->>Ph: Chuyển đơn thuốc
    Ph->>S: Kiểm tra tồn kho & cấp phát (trừ kho)
    S->>S: Tổng hợp hóa đơn (khám + thuốc)
    P->>R: Thanh toán
    R->>S: Ghi nhận thanh toán (status = COMPLETED)
    S-->>P: Xuất hóa đơn
```

### 5.3 Sơ đồ thực thể quan hệ (ERD)
```mermaid
erDiagram
    USER ||--o{ DOCTOR : "là"
    USER ||--o{ PATIENT : "là"
    PATIENT ||--o{ APPOINTMENT : "đặt"
    DOCTOR ||--o{ APPOINTMENT : "phụ trách"
    APPOINTMENT ||--|| MEDICAL_RECORD : "sinh ra"
    MEDICAL_RECORD ||--o{ PRESCRIPTION : "kèm"
    PRESCRIPTION }o--o{ MEDICINE : "gồm"
    APPOINTMENT ||--|| INVOICE : "phát sinh"

    USER {
        int user_id PK
        string username
        string password_hash
        string role
    }
    PATIENT {
        int patient_id PK
        int user_id FK
        string full_name
        date dob
        string insurance_no
    }
    DOCTOR {
        int doctor_id PK
        int user_id FK
        string full_name
        string specialty
    }
    APPOINTMENT {
        int appt_id PK
        int patient_id FK
        int doctor_id FK
        datetime schedule_time
        string status
    }
    MEDICAL_RECORD {
        int record_id PK
        int appt_id FK
        string symptoms
        string diagnosis
    }
    PRESCRIPTION {
        int pres_id PK
        int record_id FK
        string dosage_note
    }
    MEDICINE {
        int medicine_id PK
        string name
        int stock_qty
        date expiry_date
        decimal unit_price
    }
    INVOICE {
        int invoice_id PK
        int appt_id FK
        decimal total_amount
        decimal insurance_covered
        string payment_status
    }
```

### 5.4 Sơ đồ trạng thái — Vòng đời Lịch hẹn (Appointment)
```mermaid
stateDiagram-v2
    [*] --> PENDING: Bệnh nhân đặt lịch
    PENDING --> CONFIRMED: Lễ tân xác nhận
    PENDING --> CANCELLED: Hủy trước xác nhận
    CONFIRMED --> CHECKED_IN: Bệnh nhân đến & check-in
    CONFIRMED --> CANCELLED: Hủy lịch
    CHECKED_IN --> COMPLETED: Khám xong & thanh toán
    CANCELLED --> [*]
    COMPLETED --> [*]
```

---

## 6. ĐẶC TẢ CHI TIẾT USE CASE

### 6.1 UC-01: Đặt lịch khám
| Mục | Nội dung |
| --- | --- |
| **Tên Use Case** | Đặt lịch khám |
| **Actor** | Bệnh nhân (chính), Lễ tân (phụ) |
| **Tiền điều kiện** | Bệnh nhân đã có tài khoản và đăng nhập. |
| **Luồng chính** | 1. Bệnh nhân chọn chuyên khoa và bác sĩ.<br>2. Hệ thống hiển thị các khung giờ trống.<br>3. Bệnh nhân chọn khung giờ và xác nhận.<br>4. Hệ thống tạo lịch hẹn với status = PENDING.<br>5. Hệ thống gửi thông báo xác nhận. |
| **Luồng thay thế** | 3a. Khung giờ vừa bị người khác đặt → Hệ thống báo lỗi, quay lại bước 2.<br>2a. Không còn khung giờ trống → gợi ý ngày khác. |
| **Hậu điều kiện** | Lịch hẹn được lưu; chờ Lễ tân xác nhận. |

### 6.2 UC-02: Kê đơn thuốc
| Mục | Nội dung |
| --- | --- |
| **Tên Use Case** | Kê đơn thuốc |
| **Actor** | Bác sĩ (chính), Dược sĩ (phụ) |
| **Tiền điều kiện** | Bệnh nhân đã được khám và có bệnh án; Bác sĩ đã đăng nhập. |
| **Luồng chính** | 1. Bác sĩ mở bệnh án của bệnh nhân.<br>2. Bác sĩ chọn thuốc từ danh mục, nhập liều lượng & hướng dẫn.<br>3. Hệ thống kiểm tra tương tác thuốc cơ bản.<br>4. Bác sĩ lưu đơn thuốc.<br>5. Hệ thống chuyển đơn cho Dược sĩ. |
| **Luồng thay thế** | 3a. Phát hiện cảnh báo tương tác/ dị ứng → Bác sĩ điều chỉnh đơn.<br>2a. Thuốc hết hàng → Hệ thống báo, Bác sĩ chọn thuốc thay thế. |
| **Hậu điều kiện** | Đơn thuốc được lưu, chuyển sang trạng thái chờ cấp phát. |

---

## 7. PHỤ LỤC

### 7.1 Truy vết yêu cầu (Traceability Matrix — trích)
| FR | Use Case liên quan | Thực thể ERD liên quan |
| --- | --- | --- |
| FR-APP-02 | UC-01 Đặt lịch khám | APPOINTMENT, PATIENT, DOCTOR |
| FR-EMR-02 | (Khám bệnh) | MEDICAL_RECORD, APPOINTMENT |
| FR-PHA-01 | UC-02 Kê đơn thuốc | PRESCRIPTION, MEDICINE |
| FR-BIL-01 | (Lập hóa đơn) | INVOICE, APPOINTMENT |

### 7.2 Giả định & Ràng buộc
- Hệ thống chạy trên nền web, hỗ trợ trình duyệt Chrome/Edge phiên bản mới.
- Dữ liệu danh mục thuốc được nhập ban đầu bởi Admin/Dược sĩ trưởng.
- Mỗi lịch hẹn tương ứng với một bệnh án; mỗi bệnh án có thể có nhiều đơn thuốc.

---
*Tài liệu được xây dựng theo phương pháp AI-Assisted (Iterative Prompting). Xem file `History_Prompts.txt` đính kèm để biết chuỗi prompt đã sử dụng.*
