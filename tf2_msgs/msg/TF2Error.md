[🏠 首页](../../README.md) / [`tf2_msgs`](../README.md) / `msg` / **TF2Error**

# `tf2_msgs/msg/TF2Error`

> TF2 坐标变换查询错误码与描述信息

用于在 TF2 变换查询（如 `LookupTransform` 动作结果）中返回标准化的错误类型枚举及具体原因说明。

## 接口定义（`.msg`）

```msg
# --- 常量定义 ---
uint8 NO_ERROR = 0  # 无错误
uint8 LOOKUP_ERROR = 1  # 查找错误
uint8 CONNECTIVITY_ERROR = 2  # 连通性错误（两个坐标系不在同一棵变换树中）
uint8 EXTRAPOLATION_ERROR = 3  # 外推错误（请求时间超出缓存时间范围）
uint8 INVALID_ARGUMENT_ERROR = 4  # 参数无效错误（如坐标系名为空或非法四元数）
uint8 TIMEOUT_ERROR = 5  # 超时错误
uint8 TRANSFORM_ERROR = 6  # 其他通用变换错误

# --- 字段定义 ---
uint8 error  # 错误码（对应上述常量）
string error_string  # 错误详情描述文本
```

## 常量说明

| 常量名 | 类型 | 值 | 说明 |
| :--- | :--- | :--- | :--- |
| `NO_ERROR` | `uint8` | `0` | 无错误 |
| `LOOKUP_ERROR` | `uint8` | `1` | 查找错误 |
| `CONNECTIVITY_ERROR` | `uint8` | `2` | 连通性错误（两个坐标系不在同一棵变换树中） |
| `EXTRAPOLATION_ERROR` | `uint8` | `3` | 外推错误（请求时间超出缓存时间范围） |
| `INVALID_ARGUMENT_ERROR` | `uint8` | `4` | 参数无效错误（如坐标系名为空或非法四元数） |
| `TIMEOUT_ERROR` | `uint8` | `5` | 超时错误 |
| `TRANSFORM_ERROR` | `uint8` | `6` | 其他通用变换错误 |

## 字段说明

| 字段名 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `error` | `uint8` | — | 错误码（对应上述常量） |
| `error_string` | `string` | — | 错误详情描述文本 |

## 使用示例

### C++ 示例

```cpp
#include "tf2_msgs/msg/tf2_error.hpp"

// 1. 声明消息对象
tf2_msgs::msg::TF2Error msg;

// 2. 对消息字段进行赋值
msg.error = tf2_msgs::msg::TF2Error::NO_ERROR;
msg.error_string = "";
```

### Python 示例

```python
from tf2_msgs.msg import TF2Error

# 1. 声明消息对象
msg = TF2Error()

# 2. 对消息字段进行赋值
msg.error = TF2Error.NO_ERROR
msg.error_string = ""
```

---
⬅️ [返回 `tf2_msgs` 目录](../README.md) ｜ 🏠 [返回总目录](../../README.md)
