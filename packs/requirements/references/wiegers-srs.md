# Khung Đặc Tả Yêu Cầu Phần Mềm Chuẩn Karl Wiegers (SRS Framework)

Tài liệu này định nghĩa cấu trúc đặc tả yêu cầu phần mềm (Software Requirements Specification - SRS) theo phương pháp luận của **Karl Wiegers** (tác giả cuốn sách kinh điển *Software Requirements, 3rd Edition*), áp dụng cho toàn bộ phạm vi đồ án **CampusTour DT-AMR**.

---

## 1. Mô Hình Phân Cấp Yêu Cầu 3 Tầng (3-Level Requirements Model)

Hệ thống yêu cầu được phân cấp nghiêm ngặt từ mục tiêu nghiệp vụ cấp cao đến các tính năng kỹ thuật chi tiết:

```
┌─────────────────────────────────────────────────────────────┐
│ 1. BUSINESS REQUIREMENTS (Yêu Cầu Nghiệp Vụ - BR)           │
│ - Tầm nhìn dự án (Vision & Scope), Mục tiêu kinh doanh/học thuật│
│ - Lợi ích cốt lõi: Tự động hóa dẫn tour, Tối ưu trải nghiệm  │
└──────────────────────────────┬──────────────────────────────┘
                               │ Phân rã thành
                               ▼
┌─────────────────────────────────────────────────────────────┐
│ 2. USER REQUIREMENTS / USE CASES (Yêu Cầu Người Dùng - UR/UC)│
│ - Góc nhìn của Khách tham quan (Visitor), Quản trị viên (Admin)│
│ - Các kịch bản Use Case, Luồng sự kiện chính/phụ (Main/Alt Flows)│
└──────────────────────────────┬──────────────────────────────┘
                               │ Chi tiết hóa thành
                               ▼
┌─────────────────────────────────────────────────────────────┐
│ 3. SYSTEM REQUIREMENTS (Yêu Cầu Hệ Thống)                   │
│ ├── 3.1 Functional Requirements (Yêu Cầu Chức Năng - FR)    │
│ │   - Điều hướng tự hành, Nhận diện giọng nói, Đồng bộ Twin │
│ └── 3.2 Non-Functional Requirements (Yêu Cầu Phi Chức Năng) │
│     - Hiệu năng (Latency), Độ tin cậy (Safety), Bảo mật (Sec)│
└─────────────────────────────────────────────────────────────┘
```

---

## 2. Cấu Trúc Khung SRS Chuẩn (Standard SRS Outline)

Khi thực hiện tài liệu đặc tả (Mode `SRS`), các thành viên và AI Agent phải trình bày theo khung sau:

```markdown
# [SRS-DOC] Tài Liệu Đặc Tả Yêu Cầu Phần Mềm: Phân Hệ [Tên Phân Hệ]

## 1. Giới Thiệu & Phạm Vi (Introduction & Scope)
### 1.1. Mục đích tài liệu (Purpose)
### 1.2. Phạm vi sản phẩm (Product Scope)
### 1.3. Định nghĩa, Từ viết tắt (Definitions & Acronyms)

## 2. Yêu Cầu Nghiệp Vụ (Business Requirements - BR)
- **BR-01**: Giảm tải 80% nhân sự hướng dẫn viên dẫn đoàn tham quan trực tiếp tại cơ sở.
- **BR-02**: Tăng cường trải nghiệm tương tác thông qua Bản Sao Số thời gian thực với độ trễ < 200ms.

## 3. Chân Dung Tác Nhân & Yêu Cầu Người Dùng (User Requirements & Use Cases)
### 3.1. Các Tác nhân (User Personas & Actors)
- **Actor 1: Visitor (Khách tham quan)**: Xem lộ trình, nghe thuyết minh tự động, tương tác hỏi đáp.
- **Actor 2: Tour Operator (Quản trị viên)**: Lập lịch trình tour, giám sát vị trí trên 3D Digital Twin, can thiệp khẩn cấp.
### 3.2. Bảng Tóm Tắt Use Case (Use Case Specifications)
- **UC-01: Bắt đầu Tour Tham quan Tự động**
  - *Actor chính*: Visitor / Operator
  - *Tiền điều kiện*: Robot ở trạm chờ, pin > 30%, kết nối mạng ổn định.
  - *Luồng sự kiện chính (Main Flow)*:
    1. Operator chọn tuyến tham quan "Tour Tân Sinh Viên".
    2. Robot phát âm thanh chào mừng và bắt đầu di chuyển đến Checkpoint 1.
    3. Đến Checkpoint 1, robot dừng lại, xoay hướng về tòa nhà và kích hoạt giọng thuyết minh.
  - *Hậu điều kiện*: Robot hoàn thành toàn bộ danh sách điểm tham quan và tự quay về trạm sạc.

## 4. Yêu Cầu Chức Năng Hệ Thống (Functional Requirements - FR)
- **FR-NAV-01 (Tự hành an toàn)**: Hệ thống ROS 2 phải tự động lập lộ trình tránh vật cản động với khoảng cách an toàn tối thiểu $0.4\text{m}$.
- **FR-TWIN-01 (Đồng bộ vị trí 3D)**: Hệ thống phải gửi tọa độ $(x, y, \theta)$ của robot lên Digital Twin Backend qua WebSocket với tần số tối thiểu $20\text{Hz}$.
- **FR-AUDIO-01 (Thuyết minh tự động)**: Hệ thống phải tự động phát file âm thanh thuyết minh tương ứng khi robot đi vào bán kính kích hoạt $1.5\text{m}$ quanh POI (Point of Interest).

## 5. Yêu Cầu Phi Chức Năng (Non-Functional Requirements - NFR)
- **NFR-PERF-01 (Hiệu năng)**: Độ trễ phản hồi lệnh dừng khẩn cấp (E-Stop) từ Dashboard 3D đến động cơ robot không quá $100\text{ms}$.
- **NFR-RELY-01 (Độ tin cậy)**: Hệ thống Nav2 phải tự động phục hồi (Recovery Behavior) và tiếp tục hành trình trong $95\%$ các tình huống bị người đi bộ cắt ngang.
- **NFR-USAB-01 (Tính khả dụng)**: Giao diện 3D Digital Twin phải chạy mượt mà trên trình duyệt WebGL với tốc độ khung hình tối thiểu $30\text{ FPS}$.

## 6. Ma Trận Truy Xuất Nguồn Gốc (Requirements Traceability Matrix - RTM)
```

---

## 3. Ma Trận Truy Xuất Nguồn Gốc (Requirements Traceability Matrix - RTM)

Mọi yêu cầu kỹ thuật phải được liên kết chéo để đảm bảo không có tính năng dư thừa và không bỏ sót yêu cầu nghiệp vụ:

| Mã BR (Nghiệp vụ) | Mã UC (Use Case) | Mã FR / NFR (Hệ thống) | Mã Module / Component Code | Mã Test Case (Verification) |
| :--- | :--- | :--- | :--- | :--- |
| **BR-01** (Tự hành dẫn tour) | **UC-01** (Chạy tour tự động) | **FR-NAV-01**, **FR-AUDIO-01** | `campus_navigation/tour_manager_node.py` | `test_tour_manager_unit.py` |
| **BR-02** (Giám sát 3D) | **UC-02** (Xem live telemetry) | **FR-TWIN-01**, **NFR-PERF-01**| `CampusTour.DigitalTwin/TelemetryService.cs` | `TelemetryServiceTests.cs` |
| **BR-03** (An toàn vận hành) | **UC-03** (Dừng khẩn cấp E-Stop) | **NFR-RELY-01**, **NFR-PERF-01**| `campus_safety/estop_monitor_node.py` | `test_estop_response_time.py` |

---

## 4. Tiêu Chuẩn Viết Yêu Cầu SMART

Mỗi câu đặc tả yêu cầu (FR/NFR) phải thỏa mãn 5 tiêu chí:
- **S (Specific)**: Rõ ràng, không mơ hồ (Không dùng từ: *nhanh chóng, thân thiện, mạnh mẽ*).
- **M (Measurable)**: Đo lường được bằng số liệu cụ thể (ví dụ: $< 200\text{ms}$, $\ge 20\text{Hz}$, sai số $< 5\text{cm}$).
- **A (Achievable)**: Khả thi với phần cứng thực tế và công nghệ hiện tại (Jetson Orin, 2D LiDAR, ROS 2 Humble).
- **R (Relevant)**: Phục vụ trực tiếp cho mục tiêu đồ án CampusTour DT-AMR.
- **T (Testable / Time-bound)**: Có thể viết kịch bản kiểm thử tự động hoặc bán tự động để xác nhận.
