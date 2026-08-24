# Chiến Lược Kiểm Thử Phần Mềm (Test Strategy & Verification Gates)

Tài liệu này quy định chiến lược kiểm thử đa tầng (Unit Testing, Integration Testing, Mocking và Simulation Testing) áp dụng cho toàn bộ mã nguồn trong đồ án **CampusTour DT-AMR**.

---

## 1. Nguyên Tắc Bắt Buộc Về Kiểm Thử (Mandatory Testing Rules)

1. **Test-First & Test-Pass DoD**: Không một dòng code nào được merge vào nhánh chính nếu chưa có test case tương ứng và test suite chưa đạt kết quả **100% PASS**.
2. **Cách Ly Môi Trường (Isolated Tests)**: Unit test không được phụ thuộc vào phần cứng robot thực, kết nối mạng Internet, hoặc cơ sở dữ liệu thật. Sử dụng Mock / Stub / In-Memory fixtures.
3. **Phân Tách Rõ Ràng**:
   - **Unit Test**: Kiểm tra tính đúng đắn của hàm, thuật toán toán học, parser, data conversion logic trong vòng đời mili-giây.
   - **Integration Test**: Kiểm tra sự giao tiếp giữa các ROS 2 nodes, Action client/server, hoặc giữa .NET Gateway với WebSocket Clients.

---

## 2. Kiểm Thử ROS 2 Python (`pytest` & `launch_testing`)

### A. Cấu Trúc Thư Mục Test Trong ROS 2 Package:
```
campus_navigation/
├── campus_navigation/
│   ├── __init__.py
│   └── tour_manager_node.py
├── test/
│   ├── test_copyright.py
│   ├── test_flake8.py
│   ├── test_pep257.py
│   ├── test_tour_manager_unit.py         # Unit tests với pytest
│   └── test_tour_manager_integration.py  # Integration tests với launch_testing
├── package.xml
└── setup.py
```

### B. Mẫu Unit Test ROS 2 Node (Python `pytest`):

```python
"""
Unit test kiểm thử TourManagerNode độc lập.
"""

import pytest
import rclpy
from geometry_msgs.msg import PoseStamped
from campus_navigation.tour_manager_node import TourManagerNode


@pytest.fixture(scope="module")
def ros_context():
    """Khởi tạo và giải phóng ngữ cảnh ROS 2."""
    rclpy.init()
    yield
    rclpy.shutdown()


def test_tour_manager_initialization(ros_context):
    """Kiểm tra khởi tạo node và các tham số mặc định."""
    node = TourManagerNode()
    try:
        assert node.get_name() == 'tour_manager_node'
        assert node._tour_name == 'default_campus_tour'
        assert node._timeout_sec == 30.0
    finally:
        node.destroy_node()


def test_pose_callback_handling(ros_context):
    """Kiểm tra callback nhận tọa độ robot."""
    node = TourManagerNode()
    try:
        msg = PoseStamped()
        msg.pose.position.x = 10.5
        msg.pose.position.y = -3.2
        # Gọi trực tiếp handler để kiểm tra xử lý dữ liệu không gây crash
        node._on_pose_received(msg)
    finally:
        node.destroy_node()
```

### C. Lệnh Chạy Kiểm Thử ROS 2:
```bash
# Build và chạy kiểm thử cho package chỉ định
colcon build --packages-select campus_navigation
colcon test --packages-select campus_navigation --event-handlers console_direct+

# Xem kết quả chi tiết
colcon test-result --all --verbose
```

---

## 3. Kiểm Thử C# / .NET 8 Backend (`xUnit` & `Moq`)

### A. Cấu Trúc Dự Án Test:
```
src/
├── CampusTour.DigitalTwin/
│   ├── Services/
│   └── Program.cs
tests/
└── CampusTour.DigitalTwin.Tests/
    ├── Services/
    │   └── TelemetryServiceTests.cs
    └── CampusTour.DigitalTwin.Tests.csproj
```

### B. Mẫu Unit Test C# Với `xUnit` và `Moq`:

```csharp
namespace CampusTour.DigitalTwin.Tests.Services;

using System;
using System.Threading;
using System.Threading.Tasks;
using Microsoft.Extensions.Logging;
using Moq;
using Xunit;
using CampusTour.DigitalTwin.Services;

public class TelemetryServiceTests
{
    private readonly Mock<ILogger<TelemetryService>> _loggerMock;
    private readonly TelemetryService _service;

    public TelemetryServiceTests()
    {
        _loggerMock = new Mock<ILogger<TelemetryService>>();
        _service = new TelemetryService(_loggerMock.Object);
    }

    [Fact]
    public async Task ProcessTelemetryAsync_ValidDto_ExecutesSuccessfully()
    {
        // Arrange
        var telemetry = new RobotTelemetryDto(
            RobotId: "AMR-01",
            PositionX: 12.5,
            PositionY: 8.0,
            BatteryPercentage: 95.0,
            TimestampUtc: DateTime.UtcNow
        );

        // Act
        var exception = await Record.ExceptionAsync(() =>
            _service.ProcessTelemetryAsync(telemetry, CancellationToken.None));

        // Assert
        Assert.Null(exception);
    }

    [Fact]
    public async Task ProcessTelemetryAsync_NullDto_ThrowsArgumentNullException()
    {
        // Act & Assert
        await Assert.ThrowsAsync<ArgumentNullException>(() =>
            _service.ProcessTelemetryAsync(null!, CancellationToken.None));
    }
}
```

### C. Lệnh Chạy Kiểm Thử .NET:
```bash
# Chạy toàn bộ test suite và xuất báo cáo độ bao phủ
dotnet test --logger "console;verbosity=detailed"
```

---

## 4. Bảng Tiêu Chí Nghiệm Thu Test Suite (Test Acceptance Criteria)

| Hạng mục | Mức tối thiểu yêu cầu | Hành động khi thất bại |
| :--- | :--- | :--- |
| **Unit Test Pass Rate** | **100%** | Ngừng toàn bộ quy trình merge, sửa code cho đến khi PASS |
| **Code Coverage (Logic nghiệp vụ)** | $\ge 80\%$ | Bổ sung unit test cho các nhánh điều kiện (branch coverage) |
| **Static Code Analysis (Linter)** | 0 Lỗi (0 errors, 0 warnings) | Chạy linter format lại code trước khi commit |
| **Memory Leak / Teardown Check** | Không treo tiến trình background | Kiểm tra các hàm `destroy_node()`, `Dispose()`, và `CancellationToken` |
