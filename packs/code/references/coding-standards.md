# Quy Chuẩn Lập Trình & Thiết Kế Phần Mềm (Coding Standards)

Tài liệu này định nghĩa toàn bộ quy chuẩn lập trình bắt buộc đối với hai ngôn ngữ chủ đạo trong đồ án **CampusTour DT-AMR**:
1. **Python / `rclpy`**: Dành cho các ROS 2 Nodes trên robot và mô phỏng.
2. **C# / .NET 8**: Dành cho dịch vụ Backend, Digital Twin Gateway, và API Server.

---

## 1. Quy Chuẩn Python & ROS 2 (`rclpy`)

### A. Cấu Trúc File & Đặt Tên (Naming & Structure)
- **Tên package**: Chữ thường, phân cách bằng dấu gạch dưới (snake_case), ví dụ: `campus_navigation`, `campus_bringup`, `campus_telemetry`.
- **Tên file node**: `*_node.py` (ví dụ: `tour_manager_node.py`, `lidar_filter_node.py`).
- **Tên Class**: PascalCase kế thừa từ `rclpy.node.Node` (ví dụ: `TourManagerNode`, `LidarFilterNode`).
- **Tên Topic**: snake_case có namespace phân cấp rõ ràng (ví dụ: `/campus/robot_pose`, `/campus/tour/state`).

### B. Mẫu Thiết Kế Node Chuẩn (Standard ROS 2 Node Pattern)
Mọi Node phải:
1. Kế thừa từ `rclpy.node.Node`.
2. Khai báo và đọc parameters trong hàm `__init__`.
3. Sử dụng `self.get_logger()` thay vì lệnh `print()` thông thường.
4. Quản lý tác vụ định kỳ bằng Timer (`create_timer`) hoặc Subscriptions với QoS phù hợp.
5. Khai báo Type Hints đầy đủ.

```python
#!/usr/bin/env python3
"""
Node quản lý tiến trình dẫn tour khuôn viên (TourManagerNode).
Tuân thủ chuẩn rclpy trong CampusTour DT-AMR harness.
"""

from typing import List, Optional
import rclpy
from rclpy.node import Node
from rclpy.qos import QoSProfile, ReliabilityPolicy, HistoryPolicy
from geometry_msgs.msg import PoseStamped
from std_msgs.msg import String


class TourManagerNode(Node):
    """Điều phối các trạm dừng và phát thông báo thuyết minh."""

    def __init__(self) -> None:
        super().__init__('tour_manager_node')

        # 1. Khai báo parameters có giá trị mặc định và mô tả
        self.declare_parameter('tour_name', 'default_campus_tour')
        self.declare_parameter('waypoint_timeout_sec', 30.0)

        self._tour_name: str = self.get_parameter('tour_name').get_parameter_value().string_value
        self._timeout_sec: float = self.get_parameter('waypoint_timeout_sec').get_parameter_value().double_value

        # 2. Cấu hình QoS
        sensor_qos = QoSProfile(
            reliability=ReliabilityPolicy.BEST_EFFORT,
            history=HistoryPolicy.KEEP_LAST,
            depth=10
        )

        # 3. Publishers & Subscribers
        self._status_publisher = self.create_publisher(String, '/campus/tour/status', 10)
        self._pose_subscriber = self.create_subscription(
            PoseStamped,
            '/campus/robot_pose',
            self._on_pose_received,
            sensor_qos
        )

        # 4. Timer định kỳ (1.0 Hz)
        self._timer = self.create_timer(1.0, self._on_heartbeat_tick)

        self.get_logger().info(f"TourManagerNode đã khởi động thành công với tour: {self._tour_name}")

    def _on_pose_received(self, msg: PoseStamped) -> None:
        """Callback xử lý tọa độ vị trí hiện tại của robot."""
        x = msg.pose.position.x
        y = msg.pose.position.y
        self.get_logger().debug(f"Nhận vị trí robot: x={x:.2f}, y={y:.2f}")

    def _on_heartbeat_tick(self) -> None:
        """Phát thông điệp trạng thái định kỳ."""
        status_msg = String()
        status_msg.data = f"TOUR_ACTIVE: {self._tour_name}"
        self._status_publisher.publish(status_msg)


def main(args: Optional[List[str]] = None) -> None:
    rclpy.init(args=args)
    node = TourManagerNode()
    try:
        rclpy.spin(node)
    except KeyboardInterrupt:
        node.get_logger().info("Nhận tín hiệu dừng từ bàn phím.")
    finally:
        node.destroy_node()
        rclpy.shutdown()


if __name__ == '__main__':
    main()
```

---

## 2. Quy Chuẩn C# & .NET 8 Backend

### A. Quy Ước Đặt Tên & Định Dạng (Conventions)
- **Namespace & Class & Method**: PascalCase (ví dụ: `CampusTour.DigitalTwin.Services`, `TelemetryGatewayService`, `BroadcastTelemetryAsync`).
- **Interface**: PascalCase có tiền tố `I` (ví dụ: `ITelemetryService`, `IRobotCommandDispatcher`).
- **Tham số hàm & Biến cục bộ**: camelCase (ví dụ: `robotId`, `targetPose`).
- **Field private**: `_camelCase` (ví dụ: `_logger`, `_hubContext`).
- **Async Methods**: Bắt buộc có hậu tố `Async` và nhận `CancellationToken` (ví dụ: `GetRobotStateAsync(string id, CancellationToken ct)`).

### B. Mẫu Thiết Kế Clean Service Pattern
Mọi Service trong .NET 8 phải:
1. Đăng ký qua Dependency Injection (DI) trong `Program.cs`.
2. Áp dụng Nullable Reference Types (`<Nullable>enable</Nullable>`).
3. Sử dụng `ILogger<T>` để ghi log có cấu trúc (structured logging).
4. Không chặn luồng bằng `.Result` hoặc `.Wait()`, luôn sử dụng `await`.

```csharp
namespace CampusTour.DigitalTwin.Services;

using System;
using System.Threading;
using System.Threading.Tasks;
using Microsoft.Extensions.Logging;

public record RobotTelemetryDto(
    string RobotId,
    double PositionX,
    double PositionY,
    double BatteryPercentage,
    DateTime TimestampUtc
);

public interface ITelemetryService
{
    Task ProcessTelemetryAsync(RobotTelemetryDto telemetry, CancellationToken cancellationToken = default);
    Task<RobotTelemetryDto?> GetLatestTelemetryAsync(string robotId, CancellationToken cancellationToken = default);
}

public sealed class TelemetryService : ITelemetryService
{
    private readonly ILogger<TelemetryService> _logger;

    public TelemetryService(ILogger<TelemetryService> logger)
    {
        _logger = logger ?? throw new ArgumentNullException(nameof(logger));
    }

    public async Task ProcessTelemetryAsync(RobotTelemetryDto telemetry, CancellationToken cancellationToken = default)
    {
        ArgumentNullException.ThrowIfNull(telemetry);

        _logger.LogInformation(
            "Xử lý telemetry cho robot {RobotId} tại vị trí ({X:F2}, {Y:F2}), Pin: {Battery:F1}%",
            telemetry.RobotId,
            telemetry.PositionX,
            telemetry.PositionY,
            telemetry.BatteryPercentage
        );

        // Giả lập lưu trữ dữ liệu hoặc phát qua WebSocket SignalR
        await Task.Yield();
    }

    public Task<RobotTelemetryDto?> GetLatestTelemetryAsync(string robotId, CancellationToken cancellationToken = default)
    {
        if (string.IsNullOrWhiteSpace(robotId))
        {
            throw new ArgumentException("Mã Robot không được để trống.", nameof(robotId));
        }

        // Truy vấn dữ liệu thực tế từ Database / In-Memory Cache
        return Task.FromResult<RobotTelemetryDto?>(null);
    }
}
```

---

## 3. Quy Định Xử Lý Lỗi & Quản Lý Bộ Nhớ

1. **Không nuốt ngoại lệ (No Silent Exceptions)**: Tuyệt đối không viết `except: pass` hoặc `catch (Exception) {}` rỗng. Bắt buộc phải log lỗi với mức độ `ERROR` hoặc `CRITICAL`.
2. **Giải phóng tài nguyên (Deterministic Resource Cleanup)**:
   - Python: Đảm bảo gọi `node.destroy_node()` trong khối `finally`.
   - C#: Thực thi interface `IDisposable` / `IAsyncDisposable` cho các kết nối Socket, Database, hoặc File streams.
