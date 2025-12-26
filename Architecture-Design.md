Satori App for Desktop 是一个基于 [Satori 协议](https://satori.js.org/) 的跨平台通用聊天应用程序。它采用本地化的 C/S 架构设计，客户端和服务端都运行在同一台机器上，通过多种通讯方式进行交互。

### 技术选型

- **前端框架**: Vue.js 3 + TypeScript + Vite
- **桌面端**: Electron (ESM) + electron-vite (热重载支持)
- **后端框架**: Cordis (依赖注入框架) + 简化 SDK 层
- **协议支持**: Satori Protocol (统一聊天协议) + Satori App Protocol (SAP) 扩展层
- **构建工具**: Yakumo + 代码生成器
- **包管理**: Yarn Workspaces (monorepo)
- **代码规范**: ESLint + Prettier + Husky (Git hooks)
- **测试框架**: Vitest + Playwright Test (E2E 测试)

### 支持平台

**运行环境**:
- Windows、macOS、Linux (Electron 版本)
- 现代浏览器 (Web 版本)
- Android (React Native 版本，计划中)

**聊天平台**:
- 基于 Satori 协议支持多种平台适配器

## 总体架构

Satori App for Desktop 采用**混合架构**设计，结合传统 C/S 模式与现代插件化架构。

### 核心架构组件

```mermaid
graph TB
    subgraph "客户端层 (Frontend)"
        A[Vue.js 应用]
        B["路由管理 (Vue Router)"]
        C["状态管理 (Pinia)"]
        D[UI 组件]
    end
    
    subgraph "通讯抽象层 (Communication Layer)"
        E[Communication Service]
        F[IPC Adapter]
        G[WebSocket Adapter]
        H[HTTP Adapter]
    end
    
    subgraph "服务端层 (Backend)"
        I[Cordis 容器]
        J[插件系统]
        K[Satori Core]
        L[平台适配器]
    end
    
    subgraph "平台层 (Platform)"
        M[Electron 主进程]
        N[Node.js 运行时]
        O[浏览器环境]
    end
    
    A --> E
    E --> F
    E --> G
    E --> H
    F --> M
    G --> I
    H --> I
    I --> J
    J --> K
    K --> L
    M --> N
    I --> N
    O --> G
```

### 分层架构详解

#### 1. 应用层 (Application Layer)
- **技术栈**: Vue.js 3 + TypeScript + Vite
- **职责**: 用户界面渲染、用户交互处理、状态管理
- **基础组件**:
  - UI 组件库
  - 虚拟列表
  - 右键菜单
  - 窗口管理
  - 国际化支持
- **主要界面**:
  - 网络配置
  - 联系人
  - 聊天界面
  - 个人中心
  - 界面设置
  - 系统设置

#### 2. 业务层 (Business Layer)
- **职责**: 平台适配器、业务逻辑、标准插件接口
- **开发工具**: Plugin SDK、错误处理流程、日志系统、配置管理
- **主要工作**: 
  - **Platform Adapters**: 调用 Satori 插件支持多平台
  - **Core Services**: 消息处理、事件总线、数据持久化
  - **Plugin Interfaces**: 插件开发规范和生命周期管理
  - **Message Database**: 本地消息存储和检索
  - **API Endpoints**: 前后端数据交互接口

#### 3. 通讯层 (Communication Layer)
- **设计模式**: 适配器模式 + 抽象工厂模式
- **职责**: 统一不同环境下的通讯接口，屏蔽底层通讯差异
- **适配器类型**:
  - **IPC Adapter**: Electron 环境下主进程与渲染进程通讯
  - **WebSocket Adapter**: Web 环境下实时双向通讯
  - **HTTP Adapter**: RESTful API 调用

#### 4. 架构层 (Architecture Layer)
- **技术栈**: Cordis + Satori Protocol
- **职责**: 系统架构设计、依赖注入、插件管理
- **核心服务**:
  - **Cordis**: 依赖注入容器，管理服务生命周期、动态插件加载和管理
  - **Satori Core**: 统一聊天协议处理

### 数据流图

以下是 Satori App for Desktop 的完整数据处理流程，涵盖从平台消息接收到用户界面展示的全链路：

```mermaid
flowchart TD
    %% 外部输入
    A[平台网络事件<br/>Discord/Telegram/QQ等] --> B[Satori Platform Adapter<br/>协议解码转换]
    
    %% 服务端处理层
    B --> C[Satori Core<br/>统一消息协议]
    C --> D[Event Bus<br/>Cordis事件系统]
    D --> E[Core Service Layer<br/>业务逻辑处理]
    E --> F[Data Persistence<br/>消息存储/历史记录]
    
    %% 通讯层
    E --> G[Communication Layer<br/>通讯层]
    D --> G
    
    %% 适配器支持
    G --> H[IPC Adapter<br/>Electron环境]
    G --> I[WebSocket Adapter<br/>Web环境] 
    G --> J[HTTP Adapter<br/>RESTful API]
    
    %% 客户端层
    H --> K[Frontend<br/>Vue.js应用]
    I --> K
    J --> K
    
    %% UI渲染
    K --> L[Message<br/>消息界面]
    K --> M[Network<br/>网络配置]
    K --> N[Settings<br/>系统设置]
    
    %% 用户交互回流
    L --> O[User Actions<br/>发送消息/操作]
    M --> O
    N --> O
    O --> G
    
    %% 配置管理
    P[Configuration<br/>config.json] --> E
    P --> K
    
    %% 插件系统
    Q[Plugin System<br/>动态插件加载] --> D
    Q --> R[External Plugins<br/>第三方扩展]
    R --> D

    %% 样式定义
    classDef platform fill:#e1f5fe
    classDef service fill:#f3e5f5  
    classDef communication fill:#fff3e0
    classDef frontend fill:#e8f5e8
    classDef plugin fill:#fce4ec
    
    class A,B platform
    class C,D,E,F service
    class G,H,I,J communication
    class K,L,M,N frontend
    class Q,R plugin
```
