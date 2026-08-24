# Quy Chuẩn Trích Dẫn & Chống Ảo Giác (Citation & Anti-Hallucination Policy)

Tài liệu này quy định bắt buộc về trích dẫn tài liệu, tra cứu dữ liệu thực tế và ngăn ngừa hiện tượng ảo giác (hallucination) trong tất cả các báo cáo nghiên cứu và quyết định kỹ thuật của đồ án **CampusTour DT-AMR**.

---

## 1. Nguyên Tắc Cốt Lõi Về Trích Dẫn (Citation Principles)

1. **Không giả định (Zero Assumption)**: Tuyệt đối không tự suy diễn hoặc bịa đặt tên thư viện, phiên bản gói, API call, thông số phần cứng LiDAR/Camera, hoặc giao thức mạng.
2. **Nguồn có thể kiểm chứng (Verifiable Sources)**: Mọi thông tin kỹ thuật được đưa vào báo cáo phải bắt nguồn từ:
   - Tài liệu chính thức (Official Documentation): ROS 2 Documentation, Nav2 Docs, .NET Microsoft Learn, FastDDS/CycloneDDS Manuals.
   - Bài báo khoa học có bình duyệt (Peer-reviewed Papers): IEEE, ACM, Springer, ScienceDirect với mã định danh DOI hợp lệ.
   - Mã nguồn mở chính thức (GitHub Repositories): Repo thuộc các tổ chức uy tín (`ros-planning/navigation2`, `SteveMacenski/slam_toolbox`, `dotnet/aspnetcore`).
3. **Phân biệt rõ Ranh giới Tri thức (Knowledge Boundaries)**:
   - Thông tin đã kiểm chứng qua tài liệu $\rightarrow$ Ghi nguồn kèm liên kết.
   - Giả thuyết hoặc đề xuất thiết kế của nhóm $\rightarrow$ Phải ghi rõ là *"Đề xuất của nhóm (Team Proposal)"* hoặc *"Đang thử nghiệm"*.

---

## 2. Định Dạng Trích Dẫn Chuẩn (Standard Citation Formats)

Mọi tài liệu nghiên cứu trong harness phải sử dụng định dạng trích dẫn thống nhất:

### A. Tài liệu Web / Official Docs
Định dạng:
```markdown
[^id]: [Tên tổ chức/Tác giả], "[Tên bài viết/Trang tài liệu]", *Tên nền tảng/Website*, Năm công bố. URL: <đường-dẫn-chính-xác> (Truy cập ngày: YYYY-MM-DD).
```
*Ví dụ*:
- [^nav2_costmap]: Open Navigation LLC, "Costmap 2D Configuration Guide", *Nav2 Documentation (Humble)*, 2023. URL: <https://navigation.ros.org/configuration/packages/configuring-costmaps.html> (Truy cập ngày: 2026-08-24).

### B. Bài báo khoa học (Scientific Paper / Journal / Conference)
Định dạng:
```markdown
[^id]: [Tác giả], "[Tên bài báo]", trong *Tên Hội nghị/Tạp chí*, Tập (Tập số), Trang, Năm. DOI: <mã-doi-hoặc-link-arxiv>.
```
*Ví dụ*:
- [^slam_toolbox]: S. Macenski and I. Jambrecic, "SLAM Toolbox: SLAM for the dynamic world", *Journal of Open Source Software*, 6(61), 2783, 2021. DOI: 10.21105/joss.02783.

### C. Mã nguồn & Thư viện kỹ thuật (Codebase / Library Release)
Định dạng:
```markdown
[^id]: [Tổ chức/Tác giả], `[Tên repository]`, Phiên bản [Tag/Commit], Nền tảng: [GitHub/GitLab], Năm. URL: <đường-dẫn-repo>.
```
*Ví dụ*:
- [^ros2_humble]: Open Source Robotics Foundation (OSRF), `ros2/ros2`, Release: Humble Hawksbill (LTS), GitHub, 2022. URL: <https://github.com/ros2/ros2>.

---

## 3. Quy Trình 3 Bước Kiểm Chứng Chống Ảo Giác (3-Step Verification Process)

Mỗi khi AI Agent trích xuất hoặc đề xuất một giải pháp kỹ thuật, agent phải tự thực hiện 3 bước:

```
[Bước 1: Khẳng định Kỹ thuật]
         │
         ▼
[Bước 2: Đối chiếu Tài liệu Nguồn Thực Tế] ──(Không tìm thấy URL/Doc)──► [DỪNG LẠI & Báo "Chưa xác minh"]
         │
         ▼ (Có nguồn hợp lệ)
[Bước 3: Gắn thẻ Trích dẫn & Ghi vào Thư mục Tài liệu Tham khảo]
```

1. **Bước 1 - Xác định thông số/API**: Liệt kê rõ tên hàm, tham số, QoS profile, cấu trúc message hoặc thuật toán.
2. **Bước 2 - Đối chiếu nguồn**: Kiểm tra xem hàm đó có thực sự tồn tại trong ROS 2 Humble / .NET 8 hay không. Nếu không chắc chắn, phải chạy lệnh kiểm tra hoặc ghi rõ là giả định chưa có kiểm nghiệm thực tế.
3. **Bước 3 - Gắn citation**: Chèn citation ID ngay sau câu khẳng định và liệt kê chi tiết ở phần `Tài Liệu Tham Khảo` cuối bài.

---

## 4. Bảng Tiêu Chuẩn Nguồn Cho Đồ Án CampusTour DT-AMR

| Lĩnh vực | Nguồn được chấp nhận (Primary Sources) | Nguồn cấm sử dụng (Prohibited) |
| :--- | :--- | :--- |
| **ROS 2 & Nav2** | `docs.ros.org/en/humble/`, `navigation.ros.org` | Các blog cá nhân không kiểm chứng, câu trả lời AI sinh không nguồn |
| **SLAM & Odometry** | Paper của Steve Macenski (SLAM Toolbox), ROS 2 Robot Localization Docs | Diễn đàn không chính thống hướng dẫn cấu hình ROS 1 (Noetic/Melodic) |
| **Digital Twin / 3D** | Unity Robotics Hub Docs, Gazebo Fortress/Harmonic Docs, WebSockets RFC 6455 | Code snippet trên mạng không có thông tin bản quyền hoặc phiên bản |
| **Backend & API** | Microsoft Learn .NET 8 / ASP.NET Core Docs, MQTT v5 OASIS Standard | Mã nguồn C# cổ điển (.NET Framework cũ / không hỗ trợ async-await) |
| **Software Req (SRS)**| Karl Wiegers "Software Requirements 3rd Edition", ISO/IEC/IEEE 29148:2018 | Mẫu văn bản SRS tự chế không có phân cấp BR-UR-FR/NFR |
