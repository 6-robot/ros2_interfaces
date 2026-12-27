[🏠 首页](../../README.md) / [`tf2_msgs`](../README.md) / `action` / **LookupTransform**

# `tf2_msgs/action/LookupTransform`

> 异步查询坐标变换动作

用于通过 `tf2_ros` 的 BufferServer 跨进程或异步查询两个坐标系之间的变换关系，支持基础查询 API 与指定固定坐标系（`fixed_frame`）的高级时间旅行 API。

## 接口定义（`.action`）

```action
# 目标 (Goal)
# 基础 API
string target_frame  # 目标坐标系名称
string source_frame  # 源坐标系名称
builtin_interfaces/Time source_time  # 源坐标系对应的查询时间戳
builtin_interfaces/Duration timeout  # 等待变换可用的超时时长

# 高级 API
builtin_interfaces/Time target_time  # 目标坐标系对应的查询时间戳
string fixed_frame  # 时间不变的固定参考坐标系名称

# 是否启用高级 API
bool advanced  # true 使用高级 API，false 使用基础 API
---
# 结果 (Result)
geometry_msgs/TransformStamped transform  # 查询到的坐标变换结果
tf2_msgs/TF2Error error  # 错误码与错误描述
---
# 反馈 (Feedback)
# （空，无字段）
```

## 目标参数（Goal）

| 字段名 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `target_frame` | `string` | — | 目标坐标系名称 |
| `source_frame` | `string` | — | 源坐标系名称 |
| `source_time` | [`builtin_interfaces/Time`](../../builtin_interfaces/msg/Time.md) | — | 源坐标系对应的查询时间戳 |
| `timeout` | [`builtin_interfaces/Duration`](../../builtin_interfaces/msg/Duration.md) | — | 等待变换可用的超时时长 |
| `target_time` | [`builtin_interfaces/Time`](../../builtin_interfaces/msg/Time.md) | — | 目标坐标系对应的查询时间戳（高级 API） |
| `fixed_frame` | `string` | — | 时间不变的固定参考坐标系名称（高级 API） |
| `advanced` | `bool` | — | 是否启用高级 API（`true` 启用，`false` 使用基础 API） |

## 结果参数（Result）

| 字段名 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `transform` | [`geometry_msgs/TransformStamped`](../../geometry_msgs/msg/TransformStamped.md) | — | 查询到的坐标变换结果 |
| `error` | [`tf2_msgs/TF2Error`](../msg/TF2Error.md) | — | 错误码与错误描述 |

## 反馈参数（Feedback）

*无反馈参数。*

## 使用示例

### C++ 示例

```cpp
#include "tf2_msgs/action/lookup_transform.hpp"

// 1. 声明动作目标与结果对象
tf2_msgs::action::LookupTransform::Goal goal;
tf2_msgs::action::LookupTransform::Result result;

// 2. 填充目标参数（基础 API）
goal.target_frame = "map";
goal.source_frame = "base_link";
goal.source_time.sec = 0;
goal.source_time.nanosec = 0;
goal.timeout.sec = 1;
goal.timeout.nanosec = 0;
goal.advanced = false;

// 3. 填充结果示例
result.transform.header.frame_id = "map";
result.transform.child_frame_id = "base_link";
result.transform.transform.rotation.w = 1.0;
result.error.error = tf2_msgs::msg::TF2Error::NO_ERROR;
result.error.error_string = "";
```

### Python 示例

```python
from tf2_msgs.action import LookupTransform
from tf2_msgs.msg import TF2Error

# 1. 声明动作目标与结果对象
goal = LookupTransform.Goal()
result = LookupTransform.Result()

# 2. 填充目标参数（基础 API）
goal.target_frame = "map"
goal.source_frame = "base_link"
goal.source_time.sec = 0
goal.source_time.nanosec = 0
goal.timeout.sec = 1
goal.timeout.nanosec = 0
goal.advanced = False

# 3. 填充结果示例
result.transform.header.frame_id = "map"
result.transform.child_frame_id = "base_link"
result.transform.transform.rotation.w = 1.0
result.error.error = TF2Error.NO_ERROR
result.error.error_string = ""
```

---
⬅️ [返回 `tf2_msgs` 目录](../README.md) ｜ 🏠 [返回总目录](../../README.md)
