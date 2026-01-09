Satori App Protocol (简称 SAP) 是 [Satori 协议](https://satori.chat/zh-CN/) 的超集。是为进一步支持即时通讯客户端应用场景而设计的扩展协议。

## 核心扩展

SAP 在 Satori 协议的基础上引入了以下扩展:

- [**统一扩展**](./Extension): 为所有资源添加 `uid` 字段，作为数据库主键
- [**消息扩展**](./Message): 增强消息在排序、存储等方面的能力
- [**应用状态**](./App-State): 用于多端同步应用配置和 UI 状态
- [**元信息元素**](./Meta-Elements): 新增消息元素，用于支持更多消息类型

## 兼容性

应用可以通过后端的 `features` 字段来判断是否支持 SAP 扩展功能。
