[🏠 首页](../../README.md) / [`tf2_msgs`](../README.md) / `srv` / **FrameGraph**

# `tf2_msgs/srv/FrameGraph`

> 获取当前 TF 坐标系树结构服务

无需请求参数即可向 TF2 服务端查询当前维护的全部坐标系拓扑关系，常用于 `tf2_tools/view_frames` 等调试工具。

## 接口定义（`.srv`）

```srv
# 请求 (Request)
# （空，无字段）
---
# 响应 (Response)
string frame_yaml  # 以 YAML 格式描述的当前 TF 坐标系树信息
```

## 请求参数（Request）

*无请求参数。*

## 响应参数（Response）

| 字段名 | 类型 | 默认值 | 说明 |
| :--- | :--- | :--- | :--- |
| `frame_yaml` | `string` | — | 以 YAML 格式描述的当前 TF 坐标系树信息 |

## 使用示例

### C++ 示例

```cpp
#include <memory>
#include "tf2_msgs/srv/frame_graph.hpp"

// 1. 声明服务请求与响应对象
auto request = std::make_shared<tf2_msgs::srv::FrameGraph::Request>();
auto response = std::make_shared<tf2_msgs::srv::FrameGraph::Response>();

// 2. 对请求与响应数据内容进行赋值
// --- 请求 (Request) ---
// 请求体无字段

// --- 响应 (Response) ---
response->frame_yaml = "base_link: {parent: 'odom', broadcaster: 'default_authority'}";
```

### Python 示例

```python
from tf2_msgs.srv import FrameGraph

# 1. 声明服务请求与响应对象
request = FrameGraph.Request()
response = FrameGraph.Response()

# 2. 对请求与响应数据内容进行赋值
# --- 请求 (Request) ---
# 请求体无字段

# --- 响应 (Response) ---
response.frame_yaml = "base_link: {parent: 'odom', broadcaster: 'default_authority'}"
```

---
⬅️ [返回 `tf2_msgs` 目录](../README.md) ｜ 🏠 [返回总目录](../../README.md)
