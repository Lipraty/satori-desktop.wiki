# Satori App Protocol

Satori App Protocol (简称 SAP) 是 [Satori Protocol](https://satori.chat/zh-CN) 的超集。是为进一步支持即时通讯客户端应用场景而设计的扩展协议。

## 扩展

在 Satori Protocol 的基础上引入了以下扩展

### 统一扩展

为所有的资源对象增加 `uid` 字段，吃饱并且作为数据库自增主键:

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| uid | BigInt | 数据库主键 |

> [!TIP]
> `uid` 仅在「主键」场景下使用，例如「数据库主键」或前端列表中的 `:key=uid`，不在任何业务逻辑中使用。

### 资源扩展

增加了专为 IM App 所使用的资源扩展，以完整适应 Satori Desktop 的所有场景:

#### 消息 (Message)

在 Satori Protocol 原有的基础上增加了一些字段，以更好的支持例如消息同步、状态追踪等需要的功能。

##### 类型定义

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| seq |  BigInt | 消息序列号，int64 类型 |
| channel_id | string | 频道 ID |
| sync_flag | SyncFlag | 同步标记 |
| dead | boolean? | 是否为死消息 |

##### SyncFlag

同步标记用于标识消息在一个消息 Span 中的位置:

| 名称 | 值 | 描述 |
| --- | --- | --- |
| SPAN | 0 | 位于区间内的普通消息 |
| OLDEST | 1 | 最旧端点 |
| NEWEST | 2 | 最新端点 |
| ISOLATED | 3 | 孤立消息，不在区间内 |

##### API

<badge>post</badge> `/v1/message/sync`

#### 应用实例 (App)

应用实例资源表示一个 Satori App 实例的所有运行时数据和状态，包括配置项、UI 状态、插件 UI 等。

#### 会话 (Conversation)

会话是用户与频道之间的关联关系。每个会话代表用户在一个特定频道中的上下文，包括例如未读消息数、草稿、免打扰等设置。