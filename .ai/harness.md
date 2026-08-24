# CampusTour DT-AMR Harness Master Rule
Version: 1.0.0
Project: CampusTour DT-AMR (Digital Twin Autonomous Mobile Robot for Campus Tour)
Target Team: 5 Developers & Researchers using multi-AI tooling (DSH, Claude Code, Cursor, Gemini CLI)

---

## 1. Mục Đích & Nguyên Tắc Cốt Lõi (Core Principles)

Tài liệu này là **Single Source of Truth (Nguồn Sự Thật Duy Nhất)** về toàn bộ quy tắc làm việc, tiêu chuẩn kỹ thuật, quản lý trạng thái và quy trình cộng tác giữa người và AI trong đồ án **CampusTour DT-AMR**.

### Nguyên tắc bất biến:
1. **Một nguồn rule duy nhất**: Mọi công cụ AI (DSH, Claude Code, Cursor, Gemini CLI) đều đọc quy tắc từ file này thông qua các file vệ tinh ở thư mục gốc (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.cursorrules`).
2. **Không hallucination**: Mọi khẳng định kỹ thuật, thông số ROS 2, cấu hình mạng, thư viện C# đều phải trích dẫn nguồn thực tế hoặc có kiểm chứng thực nghiệm.
3. **Phân định rõ 3 chế độ (Modes)**: Mọi phiên làm việc phải xác định rõ đang ở chế độ `RESEARCH`, `CODE`, hay `SRS`.
4. **State-First Workflow**: Trước khi kết thúc phiên hoặc đổi nhiệm vụ, bắt buộc phải cập nhật `feature_list.json`, `progress.md`, và `session_handoff.md`.
5. **Bảo mật tuyệt đối**: Tuyệt đối không commit API keys, token, mật khẩu, file `.env` vào repository.

---

## 2. Ba Chế Độ Làm Việc (Operating Modes)

Khi nhận lệnh từ người dùng, công cụ AI phải xác định ngay chế độ tương ứng và tuân thủ chặt chẽ các chỉ dẫn sau:

### Mode 1: RESEARCH (Nghiên cứu & Khảo sát kỹ thuật)
- **Mục tiêu**: Khảo sát giải pháp, so sánh công nghệ (ROS 2 Nav2, SLAM, Digital Twin Sync, AI Tour Guide).
- **Quy chuẩn bắt buộc**:
  - Tuân thủ cấu trúc báo cáo 4 heading theo [packs/research-core/references/output-schema.md](file:///d:/User/Downloads/Harness/packs/research-core/references/output-schema.md).
  - Áp dụng chính sách trích dẫn nghiêm ngặt theo [packs/research-core/references/citation-policy.md](file:///d:/User/Downloads/Harness/packs/research-core/references/citation-policy.md).
  - Tra cứu kiến thức chuyên sâu trong `packs/robotics/references/` (Nav2, SLAM Single-Master, Digital Twin).

### Mode 2: CODE (Lập trình & Kiểm thử)
- **Mục tiêu**: Xây dựng các ROS 2 nodes (Python/rclpy) và dịch vụ Backend/Digital Twin (.NET 8/C#).
- **Quy chuẩn bắt buộc**:
  - Tuân thủ quy chuẩn viết code theo [packs/code/references/coding-standards.md](file:///d:/User/Downloads/Harness/packs/code/references/coding-standards.md).
  - Thực hiện kiểm thử đơn vị và tích hợp theo [packs/code/references/test-strategy.md](file:///d:/User/Downloads/Harness/packs/code/references/test-strategy.md).
  - Mọi đoạn code sinh ra phải có test case đi kèm và phải đảm bảo chạy thành công (PASS).

### Mode 3: REQUIREMENTS / SRS (Đặc tả yêu cầu phần mềm)
- **Mục tiêu**: Soạn thảo tài liệu đặc tả yêu cầu phần mềm chuẩn công nghiệp cho đồ án.
- **Quy chuẩn bắt buộc**:
  - Áp dụng cấu trúc chuẩn Karl Wiegers theo [packs/requirements/references/wiegers-srs.md](file:///d:/User/Downloads/Harness/packs/requirements/references/wiegers-srs.md).
  - Đảm bảo tính liên kết 3 tầng: Business Requirements (BR) $\rightarrow$ User Requirements / Use Cases (UR/UC) $\rightarrow$ Functional / Non-Functional Requirements (FR/NFR).
  - Lập Ma trận Truy xuất Nguồn gốc (Requirements Traceability Matrix - RTM).

---

## 3. Definition of Done (DoD) - Tiêu Chuẩn Hoàn Thành 2 Lớp

Mỗi tác vụ chỉ được coi là hoàn thành khi thỏa mãn cả 2 lớp tiêu chuẩn theo [packs/research-core/references/dod-rules.md](file:///d:/User/Downloads/Harness/packs/research-core/references/dod-rules.md):

1. **Lớp 1: Artifact-level DoD (Mức thành phần)**
   - Tài liệu/Code không chứa nội dung giả định, không có TODO/TBD chưa giải quyết.
   - Code compile thành công, sạch cảnh báo (warnings), unit test pass 100%.
   - Tài liệu nghiên cứu có đủ 4 phần, trích dẫn đầy đủ URL/Paper DOI.
2. **Lớp 2: Integration-level DoD (Mức tích hợp hệ thống)**
   - Không gây xung đột với các module đã có.
   - Trạng thái đã được cập nhật đồng bộ vào `feature_list.json` và `progress.md`.
   - Phiên làm việc được ghi nhận trong `session_handoff.md` để thành viên tiếp theo có thể tiếp quản ngay lập tức.

---

## 4. Stop-Rules (Quy Tắc Buộc Dừng & Hỏi Lại)

AI Agent **PHẢI DỪNG LẠI** và yêu cầu người dùng xác nhận/làm rõ trong các trường hợp sau:
1. **Thiếu yêu cầu cốt lõi**: Khi phát hiện yêu cầu người dùng mâu thuẫn với kiến trúc hiện tại hoặc thiếu tham số phần cứng quan trọng (ví dụ: LiDAR FOV, độ phân giải camera, DDS domain ID).
2. **Lỗi kiểm thử không giải quyết được**: Khi code sinh ra không vượt qua unit test hoặc crash trong môi trường mô phỏng/ROS 2 runtime.
3. **Thay đổi phạm vi (Scope Creep)**: Khi tác vụ yêu cầu sửa đổi vượt quá ranh giới module được giao mà chưa có sự đồng thuận của nhóm.
4. **Hết token / Chuẩn bị kết thúc phiên**: Khi chuẩn bị kết thúc câu trả lời, agent phải cập nhật `session_handoff.md` trước khi bàn giao.

---

## 5. Quản Lý Trạng Thái Dự Án (State Management)

Ba file trạng thái tại thư mục gốc đóng vai trò bộ nhớ chung của nhóm:

| File | Vai trò | Quy tắc cập nhật |
| :--- | :--- | :--- |
| `feature_list.json` | Danh sách tính năng, backlog, trạng thái tiến độ | Lưu trữ dạng JSON array hợp lệ. Cập nhật `status` (`pending`, `in_progress`, `completed`), `owner`, `mode`. |
| `progress.md` | Nhật ký hoạt động theo thời gian thực | Ghi log tóm tắt theo định dạng: `[YYYY-MM-DD HH:mm] [Member/AI] [Action] [Details]`. |
| `session_handoff.md` | Bản ghi bàn giao phiên làm việc | Điền đầy đủ mục tiêu đã làm, việc đang dở dang, điểm cần lưu ý cho người tiếp theo. |

---

## 6. Sơ Đồ Cấu Trúc Reference Packs

Khi cần tra cứu tri thức chuyên ngành, agent và thành viên nhóm đọc tại các đường dẫn:
```
packs/
├── research-core/references/
│   ├── citation-policy.md       # Quy chuẩn trích dẫn nguồn, chống hallucination
│   ├── output-schema.md         # Khung báo cáo 4 heading chuẩn
│   └── dod-rules.md             # Tiêu chuẩn Definition of Done 2 lớp
├── robotics/references/
│   ├── ros2-nav-stack.md        # Kiến thức ROS 2 Humble, Nav2, Costmaps, BT Navigator
│   ├── slam-single-master.md    # SLAM Toolbox, Cartographer, FastDDS/CycloneDDS, EKF
│   └── digital-twin.md          # Unity/Gazebo Co-simulation, WebSockets/MQTT Telemetry
├── code/references/
│   ├── coding-standards.md      # Chuẩn rclpy (ROS2 Python) và .NET 8 / C# Clean Architecture
│   └── test-strategy.md         # Chiến lược test ROS 2 & C# backend, CI gates
└── requirements/references/
    └── wiegers-srs.md           # Khung SRS Karl Wiegers, Use Case, NFR, RTM
```

---

## 7. Quy Trình Cập Nhật Rule

- Mọi thay đổi về quy ước, luật làm việc, thông số kiến trúc **CHỈ ĐƯỢC PHÉP CHỈNH SỬA TẠI FILE NÀY (`.ai/harness.md`)**.
- Các file vệ tinh (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.cursorrules`) **tuyệt đối không sao chép lại nội dung** để tránh phân mảnh phiên bản.
- Sau khi chỉnh sửa `.ai/harness.md`:
  ```bash
  git add .ai/harness.md
  git commit -m "chore(rules): update master harness rules"
  git push
  ```
  Các thành viên khác chạy `git pull` để nhận rule mới nhất.
