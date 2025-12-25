# 统一扩展

为所有的资源对象增加 `uid` 字段，作为数据库自增主键。

## 类型定义

### 通用字段

对于 Satori App Protocol 中的所有资源对象，均增加以下字段：

| 字段 | 类型 | 描述 |
| --- | --- | --- |
| uid | BigInt | 数据库主键，唯一标识资源 |

## 使用说明

::: tip
`uid` 仅在「主键」场景下使用，例如：
- 数据库主键
- 前端列表渲染的 `:key=uid`
- 缓存索引

`uid` **不应该**在任何业务逻辑中使用。
:::

## 适用资源

统一扩展适用于以下所有资源：

- [Message](./message-extension.md): 消息资源
- [Event](./event.md): 事件资源
- [AppState](./app-state.md): 应用状态资源
- 以及所有其他 Satori Protocol 中的资源

## 示例

```json
{
  "uid": 114514,
  "id": "1001",
  "content": "Hello, world!",
  "created_at": 1234567890
}
```
