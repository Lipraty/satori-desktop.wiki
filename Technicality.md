在这里会记录一些 Satori App for Desktop 的技术细节，方便贡献者理解和参与项目。也是项目开发时产生的思考和决策的记录。

## 项目架构

Satori App for Desktop 在架构上采用了前后端分离的设计，前端使用 Vue.js 构建用户界面，后端使用 Cordis 作为插件化服务容器。前后端通过 Satori App Protocol (SAP) 进行通讯。

### Web 前端

### 后端结构

## 存储设计

在使用 Satori App Protocol 作为前后端通讯协议的基础时，我们就确定了一个核心概念：**资源即数据**。所有 SAP 定义的资源对象，都是我们存储设计的基础单元。

### 资源存储

在数据上，主要会分为两类存储动作：

- **资源入库**: 这是一个被动形式的存储动作，所有 SAP 定义的资源对象都有一个对应的存储表，当收到对应资源时，会将资源对象进行存储。

- **请求入库**: 这是一个主动形式的存储动作，使用了对应事件（x-created、x-updated）和对应 API (x.get、x.list) 的结果进行存储。

### 附件存储

除了数据以外，各类附件文件也是存储设计的重要部分。

> TODO: 详细设计待补充

## 消息缓存

在上文提到的资源存储中，Message 资源是一个特殊的存在。因为即时通讯的核心就是消息的交换，所以消息资源的存储和缓存设计尤为重要。为此我们改进和扩展了 SAP 中 Message 资源的定义，并且以一定原则设计了消息缓存机制。

### Channel ID (channel_id)

在我们的设计中，消息是 channel-aware 的，即每条消息都必须属于一个频道（Channel）。因此我们在 Message 资源中增加了 `channel_id` 字段，用于标识消息所属的频道。

### 消息序列号 (seq)

消息序列号是一个 int64 类型的递增数字，用于标识消息在一个频道中的顺序位置。每条消息在创建时都会被分配一个唯一的 seq 值。格式如下：


```txt
+-------------+------------------+-----------------+
| ZERO(10bit) | TIMESTAMP(42bit) | SEQUENCE(12bit) |
+-------------+------------------+-----------------+
```

- `ZERO`: 固定为 0，预留位
- `TIMESTAMP`: Unix Epoch 纪元时间戳，单位为毫秒
- `SEQUENCE`: 同一毫秒内的自增序列号，范围为 0 ~ 4095

序列号的规则为：

1. 如果消息左右没有连续消息（接收到的、around 返回的中心消息等）则固定为 `2048`
2. 如果消息右侧有连续消息，如果时间戳相同则序号为上一条消息的 -1 否则固定 `4095`
3. 如果消息左侧有连续消息，如果时间戳相同则序号为上一条消息的 +1 否则固定 `0`

### 区间同步标记 (sync_flag)

除了 message 需要本身需要是连续的，我们还需要有一个类似 ChannelTimeline 的概念来组织消息的各种状态。因此我们引入了 Span 的概念，即「消息区间」，详细见下文「消息区间」部分，并且在 Message 资源中增加了 `sync_flag` 字段，用于标识消息在一个消息区间中的位置。

`sync_flag` 是一个枚举类型，定义如下：

- `SPAN` (值为 0): 位于区间内某一位置的普通消息
- `OLDEST` (值为 1): 区间中的最旧端点
- `NEWEST` (值为 2): 区间中的最新端点
- `ISOLATED` (值为 3): 孤立消息，独享一个区间

### 死消息 (dead)

在即时通讯中，消息的删除和失效是常见的需求。为此我们在 Message 资源中增加了 `dead` 字段，用于标识消息是否为死消息（已删除或失效）。死消息在客户端通常不会被展示，但仍然保留在存储中以保证数据完整与 seq 一致性。

## 消息区间

消息区间 (Span) 是指一段连续的消息序列，这是一个不存在于 SAP 协议中的概念，但是消息区间模型能够解决本地模型最复杂的问题：局部分页、缓存机制、数据同步、状态机管理、查询定位等。

并且可以看到，扩展的 Message 对象中的 `sync_flag` 字段正是为支持消息区间而设计的。这些消息在时间和逻辑上是相关联的，并且因为 Span 是 channel-aware 的，所以天然承担了 Channel Timeline 的职能，即在 Channel 维度上对消息进行排序和分段。

其模型实现如下：
```ts
interface Span {
  type: `remote` | `sync` | `local`
  platform: string
  channelId: string
  front: BigInt
  back: BigInt
  data: Message[]
  prev: Span
  next: Span
}
```

每个 Channel 会维护一个 Span 链表，链表中的每个节点代表一个消息区间 (Span)。Span 之间通过 `prev` 和 `next` 字段相互连接，形成一个双向链表。

#### Span.Type

Span 有三种类型：

- `remote`: 一个完备，消息完整且均已入库的 Span
- `local`: 一个完备，消息完整但是在内存中的 Span
- `sync`: 正在入库的 Span

## 用户会话

用户会话 (Conversation) 是指用户与某些频道的聊天会话。每个用户可以有多个会话，每个会话对应一个频道。会话用于管理用户的聊天列表、未读消息数等信息。

究其本质，会话只是用户在应用中的即时上下文状态，其并不属于一个事实数据，因此 SAP 并未对会话进行定义，会话的管理和存储完全由 SAD 实现，并通过 AppState 进行持久化。

在 SAD 视角中，会话是用户 UI 状态与 Span 的集合，因此会话模型实现如下：
```ts
interface Conversation {
  type: `channel` | `group` | `private`
  pinned: boolean
  platform: string
  channelId: string
  spanHead: Span
  spanTail: Span
  unreadCount: number
  draft: string
  mute: boolean
}
```


