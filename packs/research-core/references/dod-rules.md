# Tiêu Chuẩn Hoàn Thành 2 Lớp (2-Tier Definition of Done - DoD)

Tài liệu này quy định chi tiết bộ tiêu chuẩn hoàn thành bắt buộc áp dụng cho mọi kết quả đầu ra (báo cáo nghiên cứu, tài liệu SRS, mã nguồn phần mềm, file cấu hình) trong đồ án **CampusTour DT-AMR**.

---

## 1. Tổng Quan Kiến Trúc DoD 2 Lớp

Mọi tác vụ phải vượt qua tuần tự 2 lớp kiểm duyệt trước khi được đánh dấu `COMPLETED`:

```
                 [Yêu Cầu Tác Vụ]
                        │
                        ▼
┌─────────────────────────────────────────────────┐
│ LỚP 1: Artifact-Level DoD (Mức Thành Phần)      │
│ - Kiểm tra tính toàn vẹn của file đơn lẻ        │
│ - Quy chuẩn nội dung, compile, test pass 100%   │
└───────────────────────┬─────────────────────────┘
                        │ (Đạt chuẩn Lớp 1)
                        ▼
┌─────────────────────────────────────────────────┐
│ LỚP 2: Integration-Level DoD (Mức Tích Hợp)     │
│ - Tương thích hệ sinh thái toàn repo            │
│ - Đồng bộ state: feature_list, progress, handoff│
│ - Sẵn sàng chuyển giao cho thành viên tiếp theo │
└───────────────────────┬─────────────────────────┘
                        │ (Đạt chuẩn Lớp 2)
                        ▼
                 [Tác Vụ HOÀN TẤT]
```

---

## 2. LỚP 1: Artifact-Level DoD (Tiêu Chuẩn Mức Thành Phần)

Tùy theo loại sản phẩm (Artifact Type), tiêu chuẩn lớp 1 được quy định như sau:

### A. Đối với Tài Liệu Nghiên Cứu (Research Artifacts)
1. **Tuân thủ Output Schema**: Đủ 4 heading chính theo `output-schema.md`.
2. **Không có Placeholder**: Tuyệt đối không chứa `TODO`, `TBD`, `đang cập nhật`, hoặc các đoạn code mẫu rỗng `pass`.
3. **Trích dẫn chuẩn hóa**: Mọi thông số phần cứng, thuật toán phải có trích dẫn IEEE/Web URL theo `citation-policy.md`.
4. **Tính định lượng**: Các kết luận phải có số liệu đo lường hoặc cơ sở lý thuyết cụ thể (ví dụ: LiDAR scan rate $\ge 10\text{Hz}$, sai số vị trí $< 5\text{cm}$).

### B. Đối với Mã Nguồn (Code Artifacts - ROS 2 Python & .NET C#)
1. **Compile & Linting**:
   - ROS 2 Python: Tuân thủ PEP 8, chạy `flake8` và `colcon build` không báo lỗi/warning.
   - C# / .NET 8: Chạy `dotnet build` đạt 0 lỗi (0 errors, 0 warnings).
2. **Unit Testing**:
   - Phải có file test tương ứng trong thư mục `tests/`.
   - Tất cả test cases phải chạy thành công 100% (`colcon test` hoặc `dotnet test`).
3. **Coding Standards**:
   - Tuân thủ cấu trúc kế thừa `Node` (ROS 2) hoặc Dependency Injection / Service Pattern (.NET) theo `coding-standards.md`.
   - Khai báo đầy đủ Type Hints (Python) và Strong Typing (C#).
   - Xử lý ngoại lệ rõ ràng, không để `except: pass` hoặc `catch {}` rỗng.

### C. Đối với Tài Liệu Đặc Tả Yêu Cầu (Requirements / SRS Artifacts)
1. **Phân cấp 3 tầng**: Có đầy đủ Business Requirements (BR), User Requirements / Use Cases (UR/UC), System Requirements (FR/NFR) theo `wiegers-srs.md`.
2. **Ma trận RTM**: Có bảng Requirements Traceability Matrix liên kết từ Business Need đến System Feature và Test Case.
3. **Tiêu chuẩn SMART**: Mỗi yêu cầu chức năng (FR) phải cụ thể, đo lường được và kiểm chứng được bằng bài test.

---

## 3. LỚP 2: Integration-Level DoD (Tiêu Chuẩn Mức Tích Hợp Hệ Thống)

Sau khi sản phẩm đơn lẻ đã đạt chuẩn Lớp 1, AI Agent / Thành viên nhóm phải hoàn thành các bước tích hợp sau:

1. **Kiểm tra tính tương thích liên module (Cross-Module Compatibility)**:
   - Các topic ROS 2, message types, hoặc API Endpoints mới không làm gãy (break) các node/service đang chạy của thành viên khác.
   - QoS profile giữa Publisher và Subscriber phải tương thích (ví dụ: Sensor Data QoS vs Reliable QoS).
2. **Cập nhật Bảng Tính Năng (`feature_list.json`)**:
   - Cập nhật trạng thái tính năng từ `in_progress` sang `completed`.
   - Điền đầy đủ thông tin `id`, `name`, `mode`, `owner`, `updated_at`.
3. **Ghi Nhật Ký Tiến Độ (`progress.md`)**:
   - Thêm 1 dòng ghi nhận công việc hoàn thành vào bảng nhật ký kèm mốc thời gian GMT+7.
4. **Lập Biên Bản Bàn Giao (`session_handoff.md`)**:
   - Tạo bản ghi bàn giao phiên làm việc mới nhất.
   - Nêu rõ những gì đã làm, điểm cần lưu ý, và lệnh kiểm tra cho thành viên tiếp theo.
5. **Kiểm tra an toàn bảo mật (Security Gate)**:
   - Đảm bảo không có file secret, token, key cá nhân, hoặc file tạm bị thêm vào git staging.

---

## 4. Bảng Checklist Tự Kiểm Tra Trước Khi Hoàn Thành (DoD Checklist)

| STT | Hạng mục kiểm tra | Lớp DoD | Kết quả bắt buộc |
| :--- | :--- | :--- | :--- |
| 1 | Không còn TODO / TBD trong nội dung | Lớp 1 | PASS |
| 2 | Trích dẫn nguồn đầy đủ (áp dụng cho Research) | Lớp 1 | PASS |
| 3 | Build & Linting không có lỗi/cảnh báo | Lớp 1 | PASS |
| 4 | 100% Unit Test chạy thành công | Lớp 1 | PASS |
| 5 | Không gây xung đột interface với các module khác | Lớp 2 | PASS |
| 6 | Đã cập nhật `feature_list.json` | Lớp 2 | PASS |
| 7 | Đã cập nhật `progress.md` | Lớp 2 | PASS |
| 8 | Đã cập nhật `session_handoff.md` | Lớp 2 | PASS |
| 9 | `.gitignore` đã chặn toàn bộ secret và file tạm | Lớp 2 | PASS |
