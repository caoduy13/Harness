# Quy Chuẩn Cấu Trúc Báo Cáo 4 Heading (4-Heading Report Output Schema)

Tất cả tài liệu nghiên cứu kỹ thuật (Mode `RESEARCH`) trong dự án **CampusTour DT-AMR** bắt buộc phải tuân theo cấu trúc 4 heading chuẩn dưới đây. Không tự ý cắt bỏ hoặc gộp các heading chính.

---

## 1. Cấu Trúc Bắt Buộc (Required 4-Heading Structure)

```markdown
# [MÃ_TÀI_LIỆU] Tiêu Đề Báo Cáo Nghiên Cứu

- **Tác giả / AI Model**: [Tên thành viên / Tool]
- **Thời gian**: YYYY-MM-DD
- **Trạng thái**: [DRAFT / UNDER_REVIEW / APPROVED]
- **Phạm vi tác động**: [ROS 2 / Digital Twin / Backend / Navigation / SLAM]

---

## 1. Bối Cảnh & Mục Tiêu (Context & Objectives)
### 1.1. Vấn đề thực tiễn (Problem Statement)
- Mô tả bài toán thực tế mà robot AMR hoặc Digital Twin đang đối mặt.
- Ranh giới phạm vi và yêu cầu từ đề tài CampusTour.
### 1.2. Mục tiêu kỹ thuật cụ thể (Technical Objectives)
- Các chỉ số KPI/Metrics kỹ thuật cần đạt (độ trễ, sai số định vị, FPS hiển thị, throughput).

---

## 2. Phân Tích Kỹ Thuật & Khảo Sát (Technical Analysis & Survey)
### 2.1. Khảo sát các giải pháp hiện hữu (State-of-the-Art Survey)
- Phân tích ưu/nhược điểm của ít nhất 2–3 phương án công nghệ khả thi.
- Bảng so sánh đa chiều (Hiệu năng, độ phức tạp, khả năng tương thích ROS 2 Humble).
### 2.2. Cơ sở lý thuyết & Bằng chứng thực nghiệm (Theoretical Basis)
- Nguyên lý toán học / Thuật toán (ví dụ: EKF Fusion, A*, Smac 2D, WebSockets vs gRPC).
- Toàn bộ luận điểm kỹ thuật phải có trích dẫn nguồn theo `citation-policy.md`.

---

## 3. Đề Xuất Kiến Trúc & Quyết Định Kỹ Thuật (Architecture & Decisions)
### 3.1. Phương án lựa chọn (Selected Approach)
- Lý do chọn phương án tối ưu dựa trên phân tích ở Phần 2.
### 3.2. Sơ đồ kiến trúc & Luồng dữ liệu (Architecture & Data Flow)
- Sơ đồ khối (Mermaid diagram hoặc text-based architecture) mô tả node/service/topic.
- Cấu hình tham số mẫu (Parameters snippet YAML / C# interface / ROS 2 QoS).
### 3.3. Giao diện & Định dạng thông điệp (Interfaces & Message Contracts)
- Chi tiết ROS 2 msg/srv/action hoặc API JSON schema kết nối với Digital Twin / Backend.

---

## 4. Đánh Giá Rủi Ro & Kế Hoạch Hành Động (Risk Assessment & Action Plan)
### 4.1. Ma trận rủi ro & Phương án giảm thiểu (Risk Matrix)
- Liệt kê các rủi ro kỹ thuật (mất gói tin WiFi, hiện tượng trượt bánh odometry, quá tải CPU).
- Biện pháp phòng ngừa và xử lý dự phòng (Fallbacks & Recovery behaviors).
### 4.2. Kế hoạch triển khai & Tiêu chí nghiệm thu (Action Plan & Acceptance Criteria)
- Các bước thực hiện từng chặng (Phân công người phụ trách, thời hạn dự kiến).
- Tiêu chí nghiệm thu cụ thể theo `dod-rules.md`.

---

## Tài Liệu Tham Khảo (References)
[^1]: [Trích dẫn theo chuẩn citation-policy.md]
[^2]: [Trích dẫn theo chuẩn citation-policy.md]
```

---

## 2. Tiêu Chí Kiểm Tra Tính Hợp Lệ Của Báo Cáo

Trước khi lưu báo cáo hoặc cập nhật trạng thái `COMPLETED`:
- [ ] Báo cáo có đủ 4 heading cấp 1 (`## 1.` đến `## 4.`).
- [ ] Có bảng so sánh kỹ thuật định lượng trong mục `## 2`.
- [ ] Có sơ đồ kiến trúc / luồng dữ liệu trong mục `## 3`.
- [ ] Có bảng ma trận rủi ro và tiêu chí nghiệm thu rõ ràng trong mục `## 4`.
- [ ] Không tồn tại các placeholder như `[TODO]`, `[TBD]`, `[Chưa viết]`.
- [ ] Phần tài liệu tham khảo có trích dẫn đầy đủ URL/DOI có thể truy cập được.
