> [!NOTE]
> 当前的 App State 只是草案，未来可能会根据实际需求进行调整和优化。

AppState 是 Satori App for Desktop 的应用状态管理体系，基于 [Satori App Protocol 中的 AppState 资源](App-State)。

SAD 中的 AppState 设计采用**具名空间隔离**的策略，将应用状态分为多个独立的命名空间，以避免不同模块之间的状态冲突。本文档详细说明 SAD 定义的命名空间及其 TypeScript 接口定义。

核心原则：

1. **具名空间隔离** - 每个模块在存储和读取 AppState 时必须指定唯一的命名空间
2. **职责明确** - AppState 存储与业务逻辑无关的 UI 状态和应用配置
3. **多端同步** - 所有 AppState 变更应支持跨设备同步，确保用户体验一致性
4. **增量更新** - 优先使用 Patch 机制进行增量变更，减少网络传输

## 命名空间: `app`

**用途**：SAD 前端本身的状态，包括主题、语言、窗口配置、消息编辑器设置等。

### Interface 定义

```typescript
interface AppState {
  theme: 'light' | 'dark'
  locale: string
  fontSize: 'small' | 'medium' | 'large'
  window: {
    width: number
    height: number
    x: number
    y: number
  }
  sidebar: {
    collapsed: boolean
    width: number
  }
  messageInput: {
    sendKey: 'Enter' | 'Ctrl+Enter' | 'Cmd+Enter'
  }
}
```

### 字段说明

| 字段 | 类型 | 说明 |
|------|------|------|
| `theme` | string | 应用主题，`light` 为浅色，`dark` 为深色 |
| `locale` | string | 应用语言和地区设置 |
| `fontSize` | string | 全局字体大小级别 |
| `window` | object | 主窗口的位置和大小信息 |
| `window.width` | number | 窗口宽度（像素） |
| `window.height` | number | 窗口高度（像素） |
| `window.x` | number | 窗口距离屏幕左边的距离（像素） |
| `window.y` | number | 窗口距离屏幕顶部的距离（像素） |
| `sidebar` | object | 左侧导航栏状态 |
| `sidebar.collapsed` | boolean | 导航栏是否收起 |
| `sidebar.width` | number | 导航栏宽度（像素） |
| `messageInput` | object | 消息编辑器配置 |
| `messageInput.sendKey` | string | 发送消息的快捷键 |

---

## 命名空间: `conversation`

**用途**：用户会话相关的状态，包括当前打开的会话、会话列表、各会话的草稿等。

### 相关概念

在 SAD 视角中，会话（Conversation）是用户 UI 状态与消息 Span 的集合。会话本身并不属于事实数据，而是用户在应用中的即时上下文状态，因此 SAP 协议并未对其进行定义，会话的管理和存储完全由 SAD 实现，并通过 AppState 进行持久化。

更多关于 Span 模型的细节，请参考 [Technicality - 消息区间](./Technicality.md#消息区间)。

### Interface 定义

```typescript
interface ConversationState {
  currentId: string
  list: Conversation[]
  drafts: {
    [conversationId: string]: string
  }
}

interface Conversation {
  type: 'channel' | 'group' | 'private'
  opened: boolean
  pinned: boolean
  platform: string
  channelId: string
  unreadCount: number
  mute: boolean
}
```

### 字段说明

#### ConversationState

| 字段 | 类型 | 说明 |
|------|------|------|
| `currentId` | string | 当前打开的会话 ID（channelId） |
| `list` | Conversation[] | 会话列表 |
| `drafts` | object | 各会话草稿映射表，key 为 conversationId，value 为草稿内容 |

#### Conversation

| 字段 | 类型 | 说明 |
|------|------|------|
| `type` | string | 会话类型：`channel`（频道）、`group`（群组）、`private`（私聊） |
| `opened` | boolean | 会话是否已打开 |
| `pinned` | boolean | 是否在列表中置顶 |
| `platform` | string | 平台标识符 |
| `channelId` | string | 对应的频道 ID，用于关联该会话的 Span 链表 |
| `unreadCount` | number | 未读消息数量 |
| `mute` | boolean | 是否静音（静音时不显示通知） |

### 关键设计点

1. **通过 channelId 关联 Span 链表** - Conversation 通过 channelId 与内存中维护的 Span Map（`Map<channelId, Span>`）关联，最新消息可直接查询该 channel 对应 Span 链表的最新节点
2. **Span 链表本身不在 AppState 中** - Span 链表是内存中维护的双向链表结构，由消息缓存模块管理，不需要持久化
3. **draft 独占 drafts 对象** - 支持多个会话的并行草稿编辑，草稿内容是需要持久化的 UI 状态
4. **unreadCount 实时维护** - 由消息同步模块根据 Span 中的消息内容计算得出

---

## 同步策略

### 何时使用完整状态 (state)

当变更影响多个字段或整体结构变化时，使用完整快照：

```
POST /app.state.update
{
  user_id: "user123",
  state: {
    theme: "dark",
    locale: "zh-CN",
    fontSize: "large",
    ...
  }
}
```

**适用场景**：应用初始化、导入设置、主题/语言切换

### 何时使用增量更新 (patchs)

当修改单个或少量字段时，使用 Patch 机制：

```
POST /app.state.update
{
  user_id: "user123",
  patchs: [
    { p: "theme", o: "set", v: "dark" },
    { p: "sidebar.width", o: "set", v: 280 }
  ]
}
```

**适用场景**：用户调整窗口大小、修改单个设置、更新草稿

### 多端同步时机

- **即时同步** - `theme`、`locale` 等全局配置变更，应立即同步到其他设备
- **延迟同步** - `window` 位置大小信息可按需延迟（如每 500ms 合并一次更新）
- **本地优先** - `drafts` 中的草稿内容可先本地存储，定期同步或消息发送前同步

---

## 扩展机制

### 插件定义新命名空间

插件可以定义自己的命名空间来管理状态，遵循以下规范：

```typescript
// 示例：emoji 插件的状态定义
interface EmojiPluginState {
  recentEmojis: string[]
  customPacks: {
    [packId: string]: EmojiPack
  }
}

// 使用
POST /app.state.update
{
  user_id: "user123",
  namespace: "plugin-emoji",
  state: { ... }
}
```

### 命名空间命名规范

一般情况下，SAD 对第三方插件会自动添加 `plugin:{name}` 前缀以避免冲突，因此插件本身并不需要自行维护和管理其顶级命名空间。分类如下：

- **核心应用** - `app`、`conversation`
- **内置功能** - `notification`、`search` 等
- **第三方插件** - `plugin:{name}` 格式，避免冲突

### 避免冲突的原则

1. 不同命名空间应有明确的所有权关系
2. 命名空间的划分应当是**稳定且有限的**
3. 不得在一个命名空间中混合不相关的状态数据
4. 禁止跨命名空间的状态依赖

---

## 事件

### app-state-updated

当应用状态被更新时触发，包括来自其他设备的更新。

```typescript
event: 'app-state-updated'
data: {
  namespace: string     // 更新的命名空间
  patchs?: Patch[]      // 增量变更
  timestamp: number     // 更新时间戳
}
```

---

## 最佳实践

1. **避免过度同步** - 不必要的状态变更会增加网络负担，谨慎设计同步策略

2. **使用类型安全** - 在应用代码中为每个命名空间定义对应的 TypeScript Interface

3. **版本兼容** - 新增字段时应提供默认值，旧客户端可安全地忽略不识别的字段

4. **性能考虑** - 大型 state 应优先使用 Patch 机制进行增量更新

5. **测试同步** - 测试多端同步场景，确保状态一致性
