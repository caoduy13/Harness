# Kiến Trúc Bản Sao Số (Digital Twin) Cho Hệ Thống AMR Khuôn Viên

Tài liệu này cung cấp kiến trúc và giải pháp kỹ thuật cho phân hệ **Digital Twin (Bản Sao Số)** trong đồ án **CampusTour DT-AMR**, phục vụ việc đồng bộ hóa dữ liệu thời gian thực giữa robot vật lý và mô hình 3D ảo trên Unity/Web 3D.

---

## 1. Tổng Quan Kiến Trúc Digital Twin (System Topology)

Digital Twin trong hệ thống CampusTour thực hiện 2 chức năng chính:
1. **Giám sát thời gian thực (Live Telemetry & State Reflection)**: Tái hiện chuyển động thực, hướng nhìn của robot, dữ liệu LiDAR, trạng thái pin và lộ trình trên mô hình khuôn viên 3D.
2. **Điều khiển hai chiều (Bidirectional Interaction & Tour Control)**: Cho phép người dùng hoặc quản trị viên từ Dashboard 3D phát lệnh dẫn tour, chỉ định điểm đến, hoặc can thiệp dừng khẩn cấp (E-Stop).

```
┌───────────────────────────┐                       ┌───────────────────────────┐
│     Physical AMR Node     │                       │    Unity 3D / Web Twin    │
│  (ROS 2 Humble / Jetson)  │                       │   (Virtual Campus World)  │
│                           │                       │                           │
│ - /odom, /tf, /robot_pose │                       │ - Real-time 3D Kinematics │
│ - /battery_state, /scan   │                       │ - Nav2 Path Visualizer    │
│ - /tour/voice_audio_state │                       │ - Interactive Waypoints   │
└─────────────┬─────────────┘                       └─────────────▲─────────────┘
              │                                                   │
              │ ROS 2 Native Topics                               │ WebSockets / WebGL
              ▼                                                   ▼
┌───────────────────────────────────────────────────────────────────────────────┐
│              .NET 8 Gateway & Bridge (Digital Twin Backend)                   │
│                                                                               │
│ - ROS2-WebSocket Bridge (`rosbridge_suite` / `rclnet`)                        │
│ - MQTT Broker / SignalR Hub (Telemetry Streaming at 20-30 Hz)                 │
│ - Tour State Machine & Tour Guide Dispatcher                                  │
│ - Persistence Layer (Telemetry History & Analytics Logging)                   │
└───────────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Mô Hình 3D & Chuẩn Hóa Khung Tọa Độ (URDF, Xacro & TF Tree)

Để mô hình ảo trong Unity/Gazebo khớp tuyệt đối với thực tế:

### A. Chuẩn hóa Khung Tọa Độ (Coordinate Frames):
- **ROS 2 Standard (REP 105)**: Hệ tọa độ thuận tay phải (Right-handed), $X$ hướng về phía trước, $Y$ hướng sang trái, $Z$ hướng lên trên.
- **Unity 3D Standard**: Hệ tọa độ thuận tay trái (Left-handed), $X$ hướng sang phải, $Y$ hướng lên trên, $Z$ hướng về phía trước.
- **Quy tắc chuyển đổi tọa độ (ROS $\rightarrow$ Unity)**:
  $$\begin{cases}
  X_{Unity} = -Y_{ROS} \\
  Y_{Unity} = Z_{ROS} \\
  Z_{Unity} = X_{ROS}
  \end{cases} \quad \text{và chuyển đổi Quaternion: } (q_x, q_y, q_z, q_w)_{Unity} = (-q_y, q_z, -q_x, q_w)_{ROS}$$

### B. Cấu trúc Cây TF (TF Transformation Tree):
```
map (Global Fixed Frame)
 └── odom (Continuously drifted Odometry Frame)
      └── base_footprint (Projection on ground floor)
           └── base_link (Robot center of rotation)
                ├── laser_frame (2D LiDAR mounting)
                ├── camera_link (RGB-D Depth Camera)
                │    └── camera_optical_frame
                ├── left_wheel_link
                └── right_wheel_link
```

---

## 3. Giao Thức Đồng Bộ Dữ Liệu Thời Gian Thực (Telemetry Protocols)

Để đảm bảo hiệu năng cao và độ trễ thấp trên mạng không dây khuôn viên:

| Luồng dữ liệu | Giao thức | Tần số (Hz) | Cấu trúc Payload (JSON / Binary) |
| :--- | :--- | :--- | :--- |
| **Vị trí & Tư thế (Pose)** | WebSockets / SignalR | 20 - 30 Hz | `{"x": 12.45, "y": -4.21, "yaw": 1.5708, "vx": 0.5, "wz": 0.05}` |
| **Bản đồ tĩnh / Costmap** | HTTP / Binary WebSockets | Khi có thay đổi | PNG 8-bit grayscale hoặc mảng nhị phân nén `int8[]` |
| **Lộ trình dự kiến (Path)** | WebSockets | 2 - 5 Hz | `{"poses": [{"x": 12.4, "y": -4.2}, {"x": 13.0, "y": -3.8}]}` |
| **Trạng thái trạm / Pin** | MQTT / SignalR | 1 Hz | `{"battery_pct": 87.5, "state": "GUIDING_TOUR", "current_stop": "A1_HALL"}` |
| **Lệnh điều khiển / E-Stop** | TCP / WebSockets | Khi có sự kiện | `{"action": "CANCEL_TOUR", "reason": "USER_TRIGGERED_EMERGENCY"}` |

---

## 4. Định Dạng Thông Điệp JSON Telemetry Mẫu

### Telemetry Packet (Robot $\rightarrow$ Digital Twin):
```json
{
  "header": {
    "timestamp_ms": 1787563200000,
    "robot_id": "amr_campus_01",
    "domain_id": 42
  },
  "kinematics": {
    "position": { "x": 15.342, "y": 8.119, "z": 0.0 },
    "orientation": { "x": 0.0, "y": 0.0, "z": 0.7071, "w": 0.7071 },
    "linear_velocity": 0.65,
    "angular_velocity": 0.02
  },
  "diagnostics": {
    "battery_percentage": 92.4,
    "is_charging": false,
    "emergency_stop": false,
    "temperature_celsius": 42.1
  },
  "mission": {
    "status": "NAVIGATING_TO_CHECKPOINT",
    "tour_id": "tour_welcome_freshmen_2026",
    "current_waypoint_index": 3,
    "target_poi": "Innovation_Building_Hall"
  }
}
```

### Control Command (Digital Twin $\rightarrow$ Robot):
```json
{
  "command_id": "cmd_9921_goto_poi",
  "target_poi_name": "Library_Entrance",
  "target_pose": {
    "x": 28.50,
    "y": 14.20,
    "theta": 3.14159
  },
  "speech_on_arrival": "Chào mừng các bạn đến với Thư viện trung tâm.",
  "priority": "NORMAL"
}
```

---

## 5. Xử Lý Tình Huống Mất Kết Nối (Connection Drop & Recovery)

1. **Heartbeat Signal**: Digital Twin Client và Robot duy trì tín hiệu nhịp tim định kỳ $1.0\text{ s}$.
2. **Fail-Safe Action**: Nếu mất kết nối mạng quá $3.0\text{ s}$:
   - Robot tự động giảm tốc và tạm dừng tại chỗ an toàn nếu đang trong chế độ dẫn tour ngoài trời.
   - Digital Twin UI chuyển sang trạng thái cảnh báo màu cam `STATUS: RECONNECTING`.
3. **Reconnection & State Re-sync**: Khi kết nối mạng phục hồi, backend gửi ngay lập tức gói tin `STATE_SYNC_REQUEST` để tái đồng bộ hóa toàn bộ biến trạng thái.
