# SLAM & Kiến Trúc DDS Single-Master Trên ROS 2 Humble

Tài liệu này trình bày các nguyên lý kỹ thuật, cấu hình mạng DDS và phương pháp triển khai **SLAM (Simultaneous Localization and Mapping)** đơn trạm điều phối (Single-Master) kết hợp hợp nhất Odometry cho robot **CampusTour DT-AMR**.

---

## 1. Kiến Trúc Mạng DDS Trong ROS 2 (Single-Master vs Multi-Domain)

Khác với ROS 1 sử dụng `roscore` tập trung, ROS 2 dựa trên giao thức truyền thông phân tán **DDS (Data Distribution Service)** (thường là `eProsima Fast DDS` hoặc `Eclipse Cyclone DDS`).

```
                ┌─────────────────────────────────────────┐
                │          ROS_DOMAIN_ID = 42             │
                │                                         │
┌───────────────┴───────────────┐         ┌───────────────┴───────────────┐
│     Onboard AMR Computer      │         │   Digital Twin / Workstation  │
│  (Jetson Orin / Raspberry Pi) │         │     (Monitoring & Map Viz)    │
│                               │  WiFi   │                               │
│ - SLAM Node (slam_toolbox)    │◄───────►│ - RViz2 Visualization         │
│ - robot_localization (EKF)    │ (DDS)   │ - Navigation Goal Dispatcher  │
│ - Motor Driver & Micro-ROS    │         │ - Web Bridge / Backend Gateway│
└───────────────────────────────┘         └───────────────────────────────┘
```

### Quy Tắc Cấu Hình DDS Cho Nhóm 5 Người:
1. **Cô Lập Miền (Domain Isolation)**:
   - Mỗi nhóm hoặc mỗi trạm robot thực/mô phỏng phải sử dụng một mã định danh miền DDS riêng biệt bằng biến môi trường:
     ```bash
     export ROS_DOMAIN_ID=42
     export ROS_LOCALHOST_ONLY=0   # Cho phép giao tiếp giữa Robot và Laptop điều khiển qua mạng nội bộ
     ```
2. **Khắc Phục Hiện Tượng Nghẽn Khám Phá (Discovery Storm)**:
   - Trong mạng WiFi trường học đông thiết bị, DDS Simple Discovery Multicast có thể bị chặn bởi Router.
   - **Giải pháp**: Cấu hình `Fast DDS Discovery Server` hoặc sử dụng `cyclonedds.xml` với danh sách Unicast IP tĩnh (Peer-to-Peer).

---

## 2. Lựa Chọn Thuật Toán SLAM: SLAM Toolbox vs Cartographer

| Tiêu chí | SLAM Toolbox (Khuyên dùng cho đồ án) | Google Cartographer |
| :--- | :--- | :--- |
| **Thuật toán cốt lõi** | Karto SLAM mở rộng (Graph-based SLAM, Ceres Scan Matcher) | Submaps + Global Graph Optimization (Branch-and-Bound) |
| **Chế độ hoạt động** | Hỗ trợ đầy đủ: Sync, Async, Lifelong Mapping, Map Merging | Real-time mapping, 2D/3D SLAM, Offline bag processing |
| **Tải tính toán (CPU)** | Thấp - Trung bình, tối ưu hóa rất tốt trên nền tảng nhúng (Jetson, ARM64) | Khá cao, cần nhiều luồng CPU khi bản đồ mở rộng |
| **Lưu & Tải bản đồ** | Hỗ trợ định dạng chuỗi tuần tự hóa `.posegraph` và `.data`, cho phép nối tiếp bản đồ | Xuất ra file `.pbstream`, cần chuyển đổi sang OccupancyGrid |
| **Tương thích Nav2** | Tích hợp gốc và liền mạch với Nav2 Lifecycle Nodes | Cần node chuyển đổi trung gian |

---

## 3. Cấu Hình SLAM Toolbox Chuẩn (Async Mode)

```yaml
slam_toolbox:
  ros__parameters:
    # Solver Parameters
    solver_plugin: solver_plugins::CeresSolver
    ceres_linear_solver: SPARSE_NORMAL_CHOLESKY
    ceres_preconditioner: JACOBI
    ceres_trust_strategy: LEVENBERG_MARQUARDT
    ceres_dogleg_type: TRADITIONAL_DOGLEG
    ceres_loss_function: None

    # ROS Frame Parameters
    odom_frame: odom
    map_frame: map
    base_frame: base_footprint
    scan_topic: /scan
    mode: mapping # mapping hoặc localization

    # Scan Matcher & Map Parameters
    debug_logging: false
    throttle_scans: 1
    transform_publish_period: 0.02 # 50Hz tf transform (map -> odom)
    map_update_interval: 2.0       # Chu kỳ cập nhật grid map lên topic /map
    resolution: 0.05               # Kích thước ô lưới: 5cm
    max_laser_range: 12.0          # Tầm xa LiDAR tối đa
    minimum_time_interval: 0.2
    transform_timeout: 0.2
    tf_buffer_duration: 10.0
    stack_size_to_use: 40000000

    # Loop Closure Parameters (Đóng vòng bản đồ)
    do_loop_closing: true
    loop_match_minimum_chain_size: 10
    loop_match_maximum_variance_coarse: 3.0
    loop_match_minimum_response_coarse: 0.35
    loop_match_minimum_response_fine: 0.45

    # Correlation Parameters
    correlation_search_space_dimension: 0.5
    correlation_search_space_resolution: 0.01
    correlation_search_space_smear_deviation: 0.1
```

---

## 4. Hợp Nhất Odometry Bằng EKF (Extended Kalman Filter)

Để thuật toán SLAM và Nav2 hoạt động chính xác, dữ liệu Odometry phải kết hợp giữa:
1. **Wheel Encoders (Vận tốc bánh xe)**: Đo chính xác vận tốc tịnh tiến ngắn hạn $v_x$, nhưng dễ bị tích lũy sai số trượt (wheel slippage).
2. **IMU 9-DOF (Con quay hồi chuyển & Gia tốc kế)**: Đo chính xác vận tốc góc xoay $\omega_z$ (Yaw Rate) và gia tốc $a_x$.

### Cấu Hình Package `robot_localization` (Node: `ekf_node`):

```yaml
ekf_filter_node:
  ros__parameters:
    frequency: 30.0
    sensor_timeout: 0.1
    two_d_mode: true               # AMR hoạt động trên mặt phẳng 2D
    transform_time_offset: 0.0
    transform_timeout: 0.0
    print_diagnostics: true
    publish_tf: true

    map_frame: map
    odom_frame: odom
    base_link_frame: base_footprint
    world_frame: odom              # EKF phát hành tf odom -> base_footprint

    # Cấu hình nguồn 1: Wheel Odometry (/wheel/odom)
    odom0: /wheel/odom
    odom0_config: [false, false, false, # x, y, z
                   false, false, false, # roll, pitch, yaw
                   true,  true,  false, # vx, vy, vz
                   false, false, false, # vroll, vpitch, vyaw
                   false, false, false] # ax, ay, az
    odom0_queue_size: 10
    odom0_differential: false

    # Cấu hình nguồn 2: IMU (/imu/data)
    imu0: /imu/data
    imu0_config: [false, false, false, # x, y, z
                  false, false, true,  # roll, pitch, yaw
                  false, false, false, # vx, vy, vz
                  false, false, true,  # vroll, vpitch, vyaw (đặc biệt quan trọng cho Yaw rate)
                  true,  false, false] # ax, ay, az
    imu0_queue_size: 10
    imu0_differential: false
    imu0_remove_gravitational_acceleration: true
```

---

## 5. Quy Trình Tạo Bản Đồ & Vận Hành Thực Địa (Field Operational Steps)

1. **Khởi động cảm biến & EKF**:
   ```bash
   ros2 launch campus_bringup robot_sensors.launch.py
   ```
2. **Khởi chạy SLAM Toolbox**:
   ```bash
   ros2 launch slam_toolbox online_async_launch.py
   ```
3. **Điều khiển Teleop robot đi tuần tra khuôn viên**:
   - Di chuyển với vận tốc chậm ($0.2 - 0.3\text{ m/s}$), tránh quay giật đột ngột.
   - Quay lại điểm xuất phát để kích hoạt cơ chế đóng vòng (Loop Closure).
4. **Lưu bản đồ hoàn chỉnh**:
   ```bash
   ros2 run nav2_map_server map_saver_cli -f ~/campus_map/campus_zone_a
   ```
