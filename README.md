# CampusTour DT-AMR Harness Repository

Hệ thống Harness quản trị tri thức, quy chuẩn kỹ thuật và phối hợp đa tác nhân AI dùng chung cho nhóm 5 thành viên trong đồ án **CampusTour DT-AMR** (Bản Sao Số & Robot Tự Hành Hướng Dẫn Viên Khuôn Viên Trường).

---

## 1. Harness Này Là Gì & Dùng Để Làm Gì?

Trong các dự án kỹ thuật phức tạp kết hợp giữa Robotics (ROS 2 Humble), Bản Sao Số (Unity 3D / WebGL) và Backend (.NET 8), các thành viên trong nhóm thường sử dụng các công cụ lập trình trợ lý AI khác nhau (như DeepSeek Harness / Codex, Claude Code, Cursor IDE, Gemini CLI).

**Repository Harness này được thiết kế để:**
- **Thống nhất 100% chuẩn mực**: Đảm bảo tất cả AI trợ lý của các thành viên đều tuân theo cùng một bộ luật kỹ thuật, coding standards, quy chuẩn trích dẫn và cấu trúc tài liệu SRS chuẩn.
- **Không phân mảnh quy tắc**: Áp dụng nguyên tắc **"Một nguồn rule duy nhất (.ai/harness.md), nhiều file vệ tinh trỏ về"**.
- **Quản lý quy trình 3 chế độ (Modes)**:
  - `RESEARCH`: Nghiên cứu, khảo sát công nghệ (Nav2, SLAM, Digital Twin), xuất báo cáo 4 heading, chống ảo giác.
  - `CODE`: Lập trình ROS 2 (`rclpy`) và .NET 8 (C#) kèm unit test bắt buộc pass 100%.
  - `SRS`: Soạn thảo tài liệu đặc tả yêu cầu phần mềm chuẩn Karl Wiegers (BR $\rightarrow$ UR/UC $\rightarrow$ FR/NFR, RTM).

---

## 2. Hướng Dẫn Khởi Đầu Từng Bước Cho Thành Viên

Chỉ cần biết sử dụng Git cơ bản, mỗi thành viên bắt đầu làm việc theo các bước sau:

### Bước 1: Clone Repository & Cài Đặt Môi Trường
Mở terminal (PowerShell, Bash hoặc Command Prompt) và chạy các lệnh sau:

```bash
# 1. Clone repository
git clone https://github.com/deepseek-ai/deepseek-harness.git
cd deepseek-harness

# 2. Khởi tạo môi trường ảo Python
python -m venv .venv

# 3. Kích hoạt môi trường ảo (trên Linux/macOS hoặc Windows Bash)
. .venv/bin/activate
# (Trên Windows PowerShell: .venv\Scripts\Activate.ps1)

# 4. Cài đặt SDK DeepSeek Harness
python -m pip install deepseek-harness-sdk
```

> **Repo làm việc của nhóm**: `https://github.com/caoduy13/Harness`


### Bước 2: Mở thư mục dự án bằng công cụ AI yêu thích của bạn
Bạn chỉ cần mở thư mục gốc của repository bằng công cụ AI bạn đang sử dụng. Công cụ sẽ **tự động phát hiện và nạp file cấu hình tương ứng**:
- Nếu bạn dùng **Cursor**: Mở thư mục bằng Cursor IDE $\rightarrow$ Cursor tự động nạp `.cursorrules`.
- If bạn dùng **Claude Code**: Chạy `claude` trong thư mục gốc $\rightarrow$ Claude Code tự động nạp `CLAUDE.md`.
- Nếu bạn dùng **DeepSeek Harness (DSH) / Codex**: Khởi chạy `dsh` $\rightarrow$ DSH tự động nạp `AGENTS.md`.
- Nếu bạn dùng **Gemini CLI / Antigravity**: Mở workspace $\rightarrow$ Công cụ tự động nạp `GEMINI.md`.

---

## 3. Bảng Ánh Xạ Công Cụ AI & Tệp Cấu Hình Vệ Tinh

Tất cả các file vệ tinh ở gốc repo chỉ chứa 2–3 dòng trỏ trực tiếp về nguồn duy nhất là `.ai/harness.md`:

| Công cụ AI của bạn | File vệ tinh tự động đọc | Nội dung tệp | Nguồn quy tắc thực tế |
| :--- | :--- | :--- | :--- |
| **DSH / Codex** | [`AGENTS.md`](file:///d:/User/Downloads/Harness/AGENTS.md) | Trỏ về `.ai/harness.md` | [`/.ai/harness.md`](file:///d:/User/Downloads/Harness/.ai/harness.md) |
| **Claude Code** | [`CLAUDE.md`](file:///d:/User/Downloads/Harness/CLAUDE.md) | Trỏ về `.ai/harness.md` | [`/.ai/harness.md`](file:///d:/User/Downloads/Harness/.ai/harness.md) |
| **Cursor IDE** | [`.cursorrules`](file:///d:/User/Downloads/Harness/.cursorrules) | Trỏ về `.ai/harness.md` | [`/.ai/harness.md`](file:///d:/User/Downloads/Harness/.ai/harness.md) |
| **Gemini CLI / Antigravity** | [`GEMINI.md`](file:///d:/User/Downloads/Harness/GEMINI.md) | Trỏ về `.ai/harness.md` | [`/.ai/harness.md`](file:///d:/User/Downloads/Harness/.ai/harness.md) |

---

## 4. Quy Trình Làm Việc Hàng Ngày (Workflow)

```
[1. Xác định Mode] ──► [2. Thực hiện tác vụ] ──► [3. Kiểm tra DoD] ──► [4. Cập nhật State]
(Research/Code/SRS)     (Tuân thủ Stop-Rules)     (Lớp 1 & Lớp 2)       (feature/progress/handoff)
```

1. **Xác định Chế độ (Mode)**:
   - Khi ra lệnh cho AI, nói rõ mục tiêu: *"Thực hiện khảo sát SLAM theo Mode RESEARCH"* hoặc *"Viết node ROS 2 theo Mode CODE"*.
2. **Tuân thủ Stop-Rules**:
   - Nếu AI phát hiện thiếu thông số phần cứng, lỗi compile, hoặc mâu thuẫn kiến trúc, AI sẽ dừng lại và hỏi bạn để làm rõ trước khi tiếp tục.
3. **Thỏa mãn Tiêu chuẩn Hoàn thành (DoD 2 lớp)**:
   - **Lớp 1 (Artifact)**: Code phải build không lỗi, test pass 100%; tài liệu nghiên cứu đủ 4 heading, trích dẫn rõ ràng, không có TODO rỗng.
   - **Lớp 2 (Integration)**: Không làm ảnh hưởng code của thành viên khác.
4. **Cập nhật Trạng thái (State Management)**:
   - Cập nhật [`feature_list.json`](file:///d:/User/Downloads/Harness/feature_list.json) khi chuyển trạng thái tính năng.
   - Thêm nhật ký vào [`progress.md`](file:///d:/User/Downloads/Harness/progress.md).
   - Điền bản ghi bàn giao vào [`session_handoff.md`](file:///d:/User/Downloads/Harness/session_handoff.md) trước khi kết thúc phiên làm việc.

---

## 5. Cấu Trúc Tài Liệu Tham Khảo (Reference Packs)

Khi cần hướng dẫn chuyên sâu, tham khảo các tài liệu trong `packs/`:

```
packs/
├── research-core/references/
│   ├── citation-policy.md       # Quy tắc trích dẫn nguồn, chống ảo giác (hallucination)
│   ├── output-schema.md         # Khung cấu trúc báo cáo 4 heading bắt buộc
│   └── dod-rules.md             # Bộ tiêu chuẩn hoàn thành Definition of Done 2 lớp
├── robotics/references/
│   ├── ros2-nav-stack.md        # Kiến thức chuẩn ROS 2 Humble Nav2, Costmaps, BT Navigator
│   ├── slam-single-master.md    # SLAM Toolbox, DDS Single-Master, EKF robot_localization
│   └── digital-twin.md          # Digital Twin Unity 3D, đồng bộ Telemetry & Điều khiển 2 chiều
├── code/references/
│   ├── coding-standards.md      # Chuẩn code Python (rclpy) và C# (.NET 8 Clean Architecture)
│   └── test-strategy.md         # Chiến lược kiểm thử ROS 2 pytest và .NET xUnit (100% PASS)
└── requirements/references/
    └── wiegers-srs.md           # Khung đặc tả yêu cầu phần mềm Karl Wiegers & ma trận RTM
```

---

## 6. Cách Cập Nhật Quy Tắc (Updating Rules)

Nếu nhóm thảo luận và thống nhất thay đổi một quy ước lập trình hoặc luật làm việc:
1. **Chỉ chỉnh sửa một file duy nhất**: Mở [`.ai/harness.md`](file:///d:/User/Downloads/Harness/.ai/harness.md) và sửa nội dung tại đó.
2. **Tuyệt đối KHÔNG sửa các file vệ tinh** (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.cursorrules`).
3. **Commit và Push lên Git**:
   ```bash
   git add .ai/harness.md
   git commit -m "chore(rules): cap nhat quy dinh moi ve DDS domain id"
   git push origin main
   ```
4. **Các thành viên khác**: Chỉ cần chạy `git pull` là mọi công cụ AI trên máy của các bạn sẽ tự động áp dụng rule mới nhất.

---

## 7. Cảnh Báo An Toàn & Bảo Mật (Security Guidelines)

- **TUYỆT ĐỐI KHÔNG COMMIT API KEYS, SECRET, HOẶC TOKEN**:
  - Không đưa DeepSeek API Key, OpenAI Key, Claude Key, Anthropic Key vào code.
  - File `.env` và các file tạm của AI IDE đã được khai báo chặn trong [`.gitignore`](file:///d:/User/Downloads/Harness/.gitignore).
- **Cấu hình cá nhân**:
  - Mỗi thành viên tự cài đặt API key trong môi trường hoặc phần mềm trên máy tính cá nhân của mình (ví dụ qua biến môi trường `DEEPSEEK_API_KEY` hoặc setting của Cursor/Claude).
