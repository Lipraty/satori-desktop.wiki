# 应用状态 (AppState)

AppState 资源用于存储和同步与后端业务逻辑无关的应用状态，以支持多端同步。

## 类型定义

### AppState {#def-app-state}

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| uid | string | 数据库主键 |
| user_id | string | 用户 ID |
| state | object | 应用自定义的状态数据 |
| version | string? | 版本号，用于冲突检测 |
| updated_at | number? | 更新时间戳 |

::: tip
`state` 字段的内容完全由应用自定义，协议不对其结构做任何限制。常见的内容包括:
- UI 配置(窗口位置、大小、可见性等)
- 主题设置(颜色、字体、模式等)
- 语言和地区设置
- 插件配置
- 自定义快捷键
- 用户偏好设置
:::

## API

### 获取应用状态 {#api-app-state-get}

> <badge>POST</badge> `/app.state.get` {.route}

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| user_id | string | 用户 ID |
| fields | string[]? | 需要获取的字段列表 |

获取应用状态。返回一个 [AppState](#def-app-state) 对象。如果状态不存在，返回一个默认的空对象。

### 更新应用状态 {#api-app-state-update}

> <badge>POST</badge> `/app.state.update` {.route}

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| user_id | string | 用户 ID |
| state | object | 新的状态数据 |
| fields | string[]? | 需要更新的字段列表 |s
| version | string? | 当前版本号 |

更新应用状态。具体的行为和处理方式由客户端自行决定。

## 事件

### app-state-updated

当应用状态被更新时触发(包括来自其他设备的更新)。必需资源: [`app_state`](#def-app-state)。
