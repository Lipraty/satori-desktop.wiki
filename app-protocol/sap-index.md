# Satori App Protocol

Satori App Protocol (简称 SAP) 是 Satori Protocol 的超集。是为进一步支持即时通讯客户端应用场景而设计的扩展协议。

## 核心扩展

SAP 在 Satori Protocol 的基础上引入了以下扩展:

### 通用扩展

- [**统一扩展**](./universal-extension.md): 为所有资源添加 `uid` 字段，作为数据库主键

### 资源扩展

- [**消息扩展**](./message-extension.md): 增强消息在排序、存储等方面的能力
- [**事件资源**](./event.md): 将 Satori 事件持久化存储
- [**应用状态**](./app-state.md): 用于多端同步应用配置和 UI 状态

## 兼容性

应用可以通过后端的 `features` 字段来判断是否支持 SAP 扩展功能。

## 快速开始

- [实现指导](./implement.md): 了解如何实现 SAP 协议
