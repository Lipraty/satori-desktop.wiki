# 消息 (Message)

Satori App Protocol 为 [Message](https://satori.chat/zh-CN/resources/message#def-message) 对象增加了以下字段，以支持 IM 应用所需的功能：

## 类型定义

在 Satori App Protocol 中，[Message](https://satori.chat/zh-CN/resources/message#def-message) 对象增加了以下字段:

### Message

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| ... | ... | 其他 [Message](https://satori.chat/zh-CN/resources/message#def-message) 字段 |
| seq | string | 全局唯一消息序列号 |
| channel_id | string | 频道 ID，冗余字段便于查询 |
| dead | boolean? | 是否为死消息，默认为 `false` |
| sync_flag | [SyncFlag](#SyncFlag)? | 消息区间标记 |

### SyncFlag

| 名称 | 值 | 描述 |
| --- | --- | --- |
| SPAN | 0 | 存在消息区间内 |
| START | 1 | 消息区间的起始消息 |
| END | 2 | 消息区间的结束消息 |
| ISOLATED | 3 | 单点消息，独享一个孤立的消息区间 |

## API

### 阅读消息

![POST](https://img.shields.io/badge/POST-green)
`/message.read`

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| channel_id | string | 频道 ID |
| seq | BigInt | 消息序列号 |

标记消息为已读状态。

## 事件

### message-read

当用户（在任一设备上）阅读消息时触发。必需资源: [`message`](https://satori.chat/zh-CN/resources/message#def-message)、[`user`](https://satori.chat/zh-CN/resources/user#def-user)。
