# 事件 (Event)

> [!WARNING]
> 这个资源目前仅处于考虑阶段,随时可能删除或更改。

在 Satori App Protocol 中,事件需要被持久化存储,以便客户端进行历史查询和多端同步。Event 资源是对 Satori 协议中事件的数据库映射。

## 类型定义

### Event {#def-event}

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| uid | string | 事件的唯一标识符,数据库主键 |
| type | string | 事件类型 |
| name | string | 事件名称 |
| timestamp | number | 事件的时间戳 |
| platform | string | 平台名称 |
| self_id | string | 机器人或用户的 ID |
| channel_id | string? | 关联的频道 ID |
| guild_id | string? | 关联的群组 ID |
| user_id | string? | 关联的用户 ID |
| message_id | string? | 关联的消息 ID |
| operator_id | string? | 操作者的用户 ID |
| member_id | string? | 关联的成员 ID |
| role_id | string? | 关联的角色 ID |
| meta | object? | 原始事件数据 |

::: tip
Event 资源中存储的是资源的 ID,而非完整的资源对象。完整的资源对象存储在各自对应的资源表中。
:::

## 存储规则

Event 资源仅存储以下类型的事件:

1. **被动接收的事件**: Satori 从平台接收到的所有事件
2. **主动请求产生的事件**: API 调用成功后生成的对应事件（如 `message-created`）

::: warning
并非所有 Satori 事件都会被存储。例如:
- 内部状态事件（如 WebSocket 的 `PING`/`PONG`）
- 纯客户端本地事件
:::

## 事件与消息的关联

某些平台事件会以消息形式展示在频道中。在这种情况下:

- 事件存储在 Event 表中
- 消息存储在 Message 表中
- 二者同时存在时表示该事件对应了消息

示例:
```json
{
  // ...
  // 消息资源
  "message": {
    "uid": 114514,
    "content": "用户 Alice 加入了群组",
    "seq": "00000000000101001110100110000001",
  },
  // 事件资源
  "event": {
    "uid": 3,
    "type": "system",
    "name": "guild-member-added",
    "message_id": "00000000000101001110100110000001",
    "guild_id": "789",
    "user_id": "123",
  }
  // ...
}
```

## API

### 获取事件 {#api-event-get}

> <badge>POST</badge> `/event.get` {.route}

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| event_id | string | 事件 UID |

根据 UID 获取事件。返回一个 [Event](#def-event) 对象。

### 获取事件列表 {#api-event-list}

> <badge>POST</badge> `/event.list` {.route}

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| type | string? | 事件类型过滤 |
| channel_id | string? | 频道 ID 过滤 |
| guild_id | string? | 群组 ID 过滤 |
| user_id | string? | 用户 ID 过滤 |
| since | number? | 起始时间戳 |
| before | number? | 结束时间戳 |
| next | string? | 分页令牌 |
| limit | number? | 返回数量限制 |

获取事件列表。返回一个 [Event](#def-event) 的 [分页列表](../protocol/api.md#list)。

- 结果按 `timestamp` 降序排列
- `limit` 参数默认值为 50

## 与 Satori 协议的关系

Event 资源是 Satori 协议中 [Event](../protocol/events.md#event) 结构的持久化版本:

| Satori Event | SAP Event 资源 | 说明 |
| --- | --- | --- |
| type | type | 事件类型 |
| timestamp | timestamp | 事件时间戳 |
| login.platform | platform | 平台名称 |
| login.user.id | self_id | 机器人/用户 ID |
| channel.id | channel_id | 频道 ID (仅存储 ID) |
| guild.id | guild_id | 群组 ID (仅存储 ID) |
| user.id | user_id | 用户 ID (仅存储 ID) |
| message.id | message_id | 消息 ID (仅存储 ID) |

::: tip
Satori 事件中的资源对象（如 `channel`, `guild`, `user`）会被分别存储到对应的资源表中,Event 表只存储它们的 ID。这遵循了数据库范式设计,避免数据冗余。
:::
