[🏠 首页](../README.md) / **tf2_msgs**

# `tf2_msgs` — 坐标变换接口包（扩展参考）

注：`tf2_msgs` 在 ROS 2 中实际归属 [`ros2/geometry2`](https://github.com/ros2/geometry2/tree/humble/tf2_msgs) 仓库（`humble` 分支），并非 `ros2/common_interfaces` 成员。由于 TF2 坐标变换（`/tf`、`/tf_static`）在导航、感知与可视化中高频使用，特作为扩展参考收录于此。

## 消息列表（`msg/`，共 2 个）

| 消息名称 | 简介 |
| :--- | :--- |
| [`TF2Error`](./msg/TF2Error.md) | TF2 坐标变换查询错误码与描述信息 |
| [`TFMessage`](./msg/TFMessage.md) | 坐标变换数组消息（用于 `/tf` 与 `/tf_static` 话题） |

## 服务列表（`srv/`，共 1 个）

| 服务名称 | 简介 |
| :--- | :--- |
| [`FrameGraph`](./srv/FrameGraph.md) | 获取当前 TF 坐标系树结构（YAML 格式） |

## 动作列表（`action/`，共 1 个）

| 动作名称 | 简介 |
| :--- | :--- |
| [`LookupTransform`](./action/LookupTransform.md) | 异步查询指定坐标系间的变换关系（支持基础/高级 API） |

---
⬅️ [返回总目录](../README.md)
