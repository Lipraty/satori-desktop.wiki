# Satori App Protocol

Satori App Protocol (简称 SAP) 是 Satori Protocol 的超集。是为 Satori Desktop 的完整 IM 应用场景需求诞生的协议，并且完全兼容原有的 Satori Protocol。

## 设计

Satori App Protocol 在 Satori Protocol 优秀的设计上进一步完整支持了 IM App 应用场景，包括：

- **应用资源**: 提供一个 App 实例的运行时数据和状态
- **会话管理**: 提供会话列表、未读计数、草稿等功能
- **消息同步**: 支持离线消息、消息序列、增量同步等机制
- **状态追踪**: 提供消息状态、已读回执、输入状态等实时反馈
- **设备管理**: 支持多设备同步、在线状态、推送通知等功能

## 扩展

在 Satori Protocol 的基础上引入了以下核心概念:

### 统一扩展

为所有的资源对象增加 `uid` 字段，并且作为数据库自增主键:

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| uid | BigInt | 资源的唯一标识符,自增主键 |

### 资源扩展

增加了专为 IM App 所使用的资源扩展，以完整适应 Satori Desktop 的所有场景:

#### 消息 (Message)

在 Satori Protocol 原有的基础上增加了一些字段，以更好的支持例如消息同步、状态追踪等需要的功能。

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| seq |  BigInt | 消息序列号，int64 类型 |
| channel_id | string | 频道 ID |
| sync_flag | SyncFlag | 同步标记 |
| dead | boolean? | 是否为死消息 |
| is_event | boolean? | 是否为事件消息 |
| event_type | string? | 事件类型 |
| event_id | string? | 事件 ID 对应事件表的 uid |
| edited_at | number? | 消息编辑的时间戳 |
| dead_at | number? | 消息删除的时间戳 |

##### SyncFlag

同步标记用于标识消息在一个消息 Span 中的位置:

| 名称 | 值 | 描述 |
| --- | --- | --- |
| SPAN | 0 | 位于区间内的普通消息 |
| OLDEST | 1 | 最旧端点 |
| NEWEST | 2 | 最新端点 |
| ISOLATED | 3 | 孤立消息，不在区间内 |



#### 应用实例 (App)

应用实例资源表示一个 Satori App 实例的所有运行时数据和状态，包括配置项、UI 状态、插件 UI 等。

#### 会话 (Conversation)

会话是用户与频道之间的关联关系。每个会话代表用户在一个特定频道中的上下文，包括例如未读消息数、草稿、免打扰等设置。