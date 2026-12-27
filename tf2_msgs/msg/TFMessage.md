[🏠 首页](../../README.md) / [`tf2_msgs`](../README.md) / `msg` / **TFMessage**

# `tf2_msgs/msg/TFMessage`

> 坐标变换数组消息

ROS 2 话题 `/tf`（动态变换）与 `/tf_static`（静态变换）使用的标准消息类型，用于一次发布多组带时间戳的父子坐标系变换。

## 接口定义（`.msg`）

```msg
geometry_msgs/TransformStamped[] transforms  # 带时间戳与父子坐标系名的变换数组
```

## 字段说明

| 字段名          | 类型                                                                                  | 默认值 | 说明               |
|:------------ |:----------------------------------------------------------------------------------- |:--- |:---------------- |
| `transforms` | [`geometry_msgs/TransformStamped`](../../geometry_msgs/msg/TransformStamped.md)`[]` | —   | 带时间戳与父子坐标系名的变换数组 |

## 结构分级图

<img title="" src="./TFMessage_hierarchy.png" alt="TFMessage 消息结构层级图" width="1414">

## 使用示例

### C++ 示例

```cpp
#include "tf2_msgs/msg/tf_message.hpp"
#include "geometry_msgs/msg/transform_stamped.hpp"

// 1. 声明消息对象
tf2_msgs::msg::TFMessage msg;

// 2. 构造并添加坐标变换元素
geometry_msgs::msg::TransformStamped tf;
tf.header.stamp.sec = 1700000000;
tf.header.stamp.nanosec = 500000000;
tf.header.frame_id = "odom";
tf.child_frame_id = "base_link";
tf.transform.translation.x = 1.0;
tf.transform.translation.y = 2.0;
tf.transform.translation.z = 0.0;
tf.transform.rotation.x = 0.0;
tf.transform.rotation.y = 0.0;
tf.transform.rotation.z = 0.0;
tf.transform.rotation.w = 1.0;
msg.transforms.push_back(tf);
```

### Python 示例

```python
from tf2_msgs.msg import TFMessage
from geometry_msgs.msg import TransformStamped

# 1. 声明消息对象
msg = TFMessage()

# 2. 构造并添加坐标变换元素
tf = TransformStamped()
tf.header.stamp.sec = 1700000000
tf.header.stamp.nanosec = 500000000
tf.header.frame_id = "odom"
tf.child_frame_id = "base_link"
tf.transform.translation.x = 1.0
tf.transform.translation.y = 2.0
tf.transform.translation.z = 0.0
tf.transform.rotation.x = 0.0
tf.transform.rotation.y = 0.0
tf.transform.rotation.z = 0.0
tf.transform.rotation.w = 1.0
msg.transforms.append(tf)
```

---

⬅️ [返回 `tf2_msgs` 目录](../README.md) ｜ 🏠 [返回总目录](../../README.md)
