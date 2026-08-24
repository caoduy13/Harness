# Kiến Trúc & Cấu Hình ROS 2 Humble Navigation 2 (Nav2)

Tài liệu này cung cấp kiến thức chuẩn xác và hướng dẫn kỹ thuật chuyên sâu về ngăn xếp điều hướng **Nav2 (Navigation 2)** trên nền tảng **ROS 2 Humble Hawksbill (LTS)** áp dụng cho robot tự hành khuôn viên trường (**CampusTour DT-AMR**).

---

## 1. Tổng Quan Kiến Trúc Nav2 (Nav2 Architecture Overview)

Nav2 hoạt động dựa trên mô hình **Action Server** kết hợp với **Behavior Tree (BT)** để điều phối các tác vụ điều hướng phức tạp, xử lý sự cố và tự phục hồi.

```
                     [User / Mission Manager]
                                │ (NavigateToPose Action)
                                ▼
                    ┌───────────────────────┐
                    │     bt_navigator      │
                    └───────────┬───────────┘
         ┌──────────────────────┼──────────────────────┐
         ▼                      ▼                      ▼
┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│  planner_server  │  │ controller_server│  │ recoveries_server│
│ (Global Planner) │  │  (Local Planner) │  │ (Spin, BackUp...)│
└────────┬─────────┘  └─────────┬────────┘  └────────┬─────────┘
         │                      │                      │
         ▼                      ▼                      ▼
┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│  global_costmap  │  │  local_costmap   │  │ costmap_cleaner  │
└──────────────────┘  └──────────────────┘  └──────────────────┘
         ▲                      ▲
         └──────────┬───────────┘
                    │ Sensor Data (LaserScan / PointCloud2)
              [Laser / Depth]
```

### Các Node Cốt Lõi trong Nav2:
1. **`bt_navigator`**: Tiếp nhận mục tiêu `NavigateToPose` hoặc `NavigateThroughPoses`, điều phối cây hành vi Behavior Tree XML.
2. **`planner_server`**: Tính toán lộ trình toàn cục (Global Path) từ vị trí hiện tại đến đích trên bản đồ tĩnh/bản đồ chi phí toàn cục.
3. **`controller_server`**: Bám theo quỹ đạo toàn cục, sinh lệnh vận tốc tức thời `cmd_vel` (tuyến tính $v$ và góc $\omega$) đồng thời tránh vật cản động.
4. **`recoveries_server` (Behavior Server)**: Thực thi các hành vi giải cứu khi robot bị kẹt (xoay tại chỗ, lùi lại, xóa costmap, đợi).
5. **`lifecycle_manager`**: Quản lý vòng đời (Lifecycle state transitions: *unconfigured* $\rightarrow$ *inactive* $\rightarrow$ *active*) của tất cả các server trong Nav2.

---

## 2. Bản Đồ Chi Phí (Costmap 2D Configuration)

Nav2 sử dụng 2 bản đồ chi phí dạng lưới lớp (Layered Costmaps):

### A. Global Costmap (Toàn Cục)
- **Mục đích**: Lập kế hoạch đường đi dài hạn trên toàn bộ khuôn viên trường.
- **Kích thước**: Khớp với toàn bộ bản đồ SLAM tĩnh (`static_layer`), cập nhật theo chu kỳ thấp ($1.0 - 5.0\text{ Hz}$).
- **Các Layer tiêu chuẩn**:
  - `static_layer`: Bản đồ chiếm chỗ tĩnh (OccupancyGrid từ SLAM).
  - `obstacle_layer`: Chướng ngại vật được phát hiện bởi 2D LiDAR (LaserScan) với `raytrace_range` và `obstacle_range`.
  - `inflation_layer`: Tạo vùng đệm an toàn xung quanh vật cản dựa trên bán kính robot ($r_{robot}$) và hệ số suy giảm (`cost_scaling_factor`, `inflation_radius`).

### B. Local Costmap (Cục Bộ)
- **Mục đích**: Phát hiện chướng ngại vật tức thời xung quanh robot và tránh va chạm thời gian thực.
- **Cấu hình Rolling Window**: Bản đồ di chuyển liên tục theo tâm robot (`rolling_window: true`), kích thước thường là $3.0\text{m} \times 3.0\text{m}$ hoặc $4.0\text{m} \times 4.0\text{m}$ với độ phân giải $0.05\text{m}$.
- **Tần số cập nhật**: Cao ($5.0 - 10.0\text{ Hz}$) để phản ứng nhanh với người đi bộ hoặc phương tiện trong sân trường.
- **Layer bổ sung**: `voxel_layer` (xử lý dữ liệu không gian 3D từ Camera chiều sâu RGB-D).

---

## 3. Bộ Lập Tuyến Toàn Cục & Cục Bộ (Planners & Controllers)

### A. Global Planners (Bộ Lập Kế Hoạch Toàn Cục)
1. **NavFn Planner**: Sử dụng thuật toán Dijkstra hoặc A* trên bản đồ lưới 2D. Ổn định, tiêu tốn ít tài nguyên tính toán.
2. **Smac Planner 2D / Hybrid-A\***:
   - Hỗ trợ mô hình động học Ackermann và vi sai (Differential Drive).
   - Đảm bảo đường đi mượt, liên tục về độ cong (curvature-continuous), rất phù hợp cho robot AMR chạy ngoài trời và hành lang trường học.

### B. Local Controllers (Bộ Điều Khiển Cục Bộ)
1. **DWB Controller (Dynamic Window Approach)**:
   - Tính toán tập các vector vận tốc khả dĩ $(v, \omega)$ trong khoảng thời gian ngắn, đánh giá qua các hàm chấm điểm (critics: `ObstacleFootprintCritic`, `PathAlignCritic`, `GoalDistCritic`).
   - Phù hợp cho cấu hình AMR 2 bánh vi sai tiêu chuẩn.
2. **RPP (Regulated Pure Pursuit)**:
   - Thuật toán bám đuổi thuần túy có điều tiết vận tốc theo độ cong đường đi và khoảng cách tới vật cản. Hoạt động cực kỳ ổn định trên các đường đi dài, ít chướng ngại vật phức tạp.
3. **MPPI Controller (Model Predictive Path Integral)**:
   - Bộ điều khiển dự báo mô hình tối ưu hóa ngẫu nhiên trên GPU/CPU đa nhân. Xử lý xuất sắc các tình huống né tránh người đi bộ động trong khuôn viên đông đúc.

---

## 4. Behavior Trees & Phục Hồi Lỗi (Recovery Behaviors)

Behavior Tree trong Nav2 được định nghĩa dưới dạng file XML (`navigate_w_replanning_and_recovery.xml`).

### Luồng Hoạt Động Điển Hình:
1. **RateController (1 Hz)**: Kích hoạt `ComputePathToPose` để tái tính toán lộ trình khi có vật cản mới.
2. **FollowPath**: Gửi đường đi cho `controller_server`.
3. **Recovery Sequence (Khi FollowPath hoặc ComputePath thất bại)**:
   - Bước 1: `ClearEntireCostmap` (Xóa nhiễu trong local và global costmap).
   - Bước 2: `Spin` (Robot xoay tại chỗ $360^\circ$ với vận tốc góc an toàn $0.4\text{ rad/s}$ để cảm biến quét lại toàn cảnh).
   - Bước 3: `BackUp` (Robot lùi lại $0.3\text{m}$ để thoát khỏi góc kẹt).
   - Bước 4: Thử lại lộ trình hoặc chuyển sang trạng thái cảnh báo an toàn.

---

## 5. Tham Số Cấu Hình Mẫu Cho CampusTour AMR (Differential Drive)

```yaml
amcl:
  ros__parameters:
    use_sim_time: false
    alpha1: 0.2
    alpha2: 0.2
    alpha3: 0.2
    alpha4: 0.2
    base_frame_id: "base_footprint"
    global_frame_id: "map"
    odom_frame_id: "odom"
    scan_topic: "scan"
    min_particles: 500
    max_particles: 2000
    laser_max_range: 12.0

controller_server:
  ros__parameters:
    use_sim_time: false
    controller_frequency: 10.0
    min_x_velocity_threshold: 0.001
    min_y_velocity_threshold: 0.5
    min_theta_velocity_threshold: 0.001
    controller_plugins: ["FollowPath"]
    FollowPath:
      plugin: "dwb_core::DWBLocalPlanner"
      max_vel_x: 0.8
      min_vel_x: 0.0
      max_vel_theta: 1.0
      min_speed_xy: 0.0
      max_speed_xy: 0.8
      acc_lim_x: 1.2
      acc_lim_theta: 1.5
      decel_lim_x: -1.2
      decel_lim_theta: -1.5
      critics: ["RotateToGoal", "Oscillation", "BaseObstacle", "GoalAlign", "PathAlign", "PathDist", "GoalDist"]

local_costmap:
  local_costmap:
    ros__parameters:
      update_frequency: 10.0
      publish_frequency: 5.0
      global_frame: "odom"
      robot_base_frame: "base_link"
      rolling_window: true
      width: 4
      height: 4
      resolution: 0.05
      robot_radius: 0.35
      plugins: ["obstacle_layer", "inflation_layer"]
      inflation_layer:
        plugin: "nav2_costmap_2d::InflationLayer"
        cost_scaling_factor: 3.0
        inflation_radius: 0.65
      obstacle_layer:
        plugin: "nav2_costmap_2d::ObstacleLayer"
        observation_sources: "scan"
        scan:
          topic: "/scan"
          max_obstacle_height: 2.0
          clearing: true
          marking: true
          data_type: "LaserScan"
```
