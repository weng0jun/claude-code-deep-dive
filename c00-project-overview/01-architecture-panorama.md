# 0.1 架构全景 -- Architecture Panorama

> Claude Code 是一个基于 React+Ink 的终端应用，以 LLM Query Loop 为核心引擎，通过工具系统执行文件操作、命令运行等软件工程任务。

## 涉及的文件

| 文件（完整路径） | 职责 | 规模 |
|------------------|------|------|
| `src/main.tsx` | CLI 入口、Commander.js 解析、REPL 启动 | 4,683 行 |
| `src/tools.ts` | 工具注册表，所有内置工具的集中管理 | 389 行 |
| `src/commands.ts` | 命令注册表，斜杠命令和技能的加载 | 754 行 |
| `src/query.ts` | 核心查询循环，驱动 LLM API 调用和工具执行 | 1,729 行 |
| `src/QueryEngine.ts` | 查询引擎，封装会话级别的查询逻辑 | 1,295 行 |
| `src/Tool.ts` | 工具类型定义，所有工具的接口契约 | 792 行 |
| `src/context.ts` | 系统/用户上下文收集（git 状态、CLAUDE.md 等） | 189 行 |

## 分层架构

Claude Code 的架构可以分为五个层级，从上到下依次是：

```mermaid
graph TB
    subgraph "Entry Layer -- 入口层"
        MAIN["main.tsx<br/>CLI 解析 + REPL 启动"]
        INIT["entrypoints/init.ts<br/>初始化与预热"]
    end

    subgraph "UI Layer -- 界面层"
        REPL["screens/REPL.tsx<br/>主交互界面"]
        COMP["components/<br/>389 个 UI 组件"]
        HOOKS["hooks/<br/>104 个 React Hooks"]
    end

    subgraph "Engine Layer -- 引擎层"
        QE["QueryEngine.ts<br/>会话查询引擎"]
        QUERY["query.ts<br/>核心 Query Loop"]
        TOOL_EXEC["services/tools/<br/>工具编排与执行"]
    end

    subgraph "Tool & Command Layer -- 工具与命令层"
        TOOLS["tools.ts + tools/<br/>42 个工具"]
        CMDS["commands.ts + commands/<br/>86 个命令"]
        SKILLS["skills/<br/>技能系统"]
        PLUGINS["plugins/<br/>插件系统"]
    end

    subgraph "Service Layer -- 服务层"
        API["services/api/<br/>Anthropic API 客户端"]
        MCP["services/mcp/<br/>MCP 服务器管理"]
        COMPACT["services/compact/<br/>上下文压缩"]
        AUTH["services/oauth/<br/>OAuth 认证"]
        ANALYTICS["services/analytics/<br/>GrowthBook + 遥测"]
    end

    MAIN --> INIT
    MAIN --> REPL
    REPL --> QE
    REPL --> COMP
    REPL --> HOOKS
    QE --> QUERY
    QUERY --> TOOL_EXEC
    TOOL_EXEC --> TOOLS
    QUERY --> API
    TOOLS --> CMDS
    TOOLS --> SKILLS
    TOOLS --> PLUGINS
    API --> AUTH
    API --> ANALYTICS
    TOOLS --> MCP
    QE --> COMPACT

    classDef entry fill:#e1f5fe
    classDef ui fill:#f3e5f5
    classDef engine fill:#fff3e0
    classDef tool fill:#e8f5e9
    classDef service fill:#fce4ec

    class MAIN,INIT entry
    class REPL,COMP,HOOKS ui
    class QE,QUERY,TOOL_EXEC engine
    class TOOLS,CMDS,SKILLS,PLUGINS tool
    class API,MCP,COMPACT,AUTH,ANALYTICS service
```

## 各层职责

| 层级 | 核心职责 | 关键模块 |
|------|---------|---------|
| **入口层** | CLI 参数解析、启动优化（并行预取 MDM/Keychain/GrowthBook）、React/Ink 渲染器初始化 | `main.tsx`, `entrypoints/init.ts` |
| **界面层** | 终端 UI 渲染、用户输入处理、权限弹窗、进度展示 | `screens/`, `components/`, `hooks/` |
| **引擎层** | LLM API 调用、流式响应处理、工具调用循环、自动上下文压缩 | `QueryEngine.ts`, `query.ts`, `services/tools/` |
| **工具与命令层** | 42 个内置工具（文件操作、搜索、Agent 等）+ 86 个斜杠命令 + 技能/插件扩展 | `tools/`, `commands/`, `skills/`, `plugins/` |
| **服务层** | API 通信、MCP 协议、OAuth 认证、Feature Flags、遥测、上下文压缩 | `services/` |

## 关键设计决策

| 决策 | 取舍 | 为什么 |
|------|------|--------|
| React + Ink 做终端 UI | 引入了 React 运行时开销，换取组件化和声明式 UI | 终端交互复杂（权限弹窗、进度条、多 Agent 状态），声明式比命令式更易维护 |
| Bun 作为运行时 | 放弃 Node.js 生态兼容性，换取更快的启动和 `feature()` 编译期 DCE | 启动速度对 CLI 工具至关重要；Feature Gate DCE 减少发布包体积 |
| 集中式工具注册表 | 所有工具在 `tools.ts` 硬编码注册，换取可预测性 | 工具列表直接影响 System Prompt 的 token 消耗和缓存命中率 |
| 循环依赖用 lazy require 解决 | 每次访问多一次函数调用，换取模块加载不死锁 | `tools.ts -> TeamCreateTool -> ... -> tools.ts` 四步循环无法用静态 import 解决 |

> **设计洞察 -- CLI 即 React App**：Claude Code 把终端当作浏览器，用 React 组件树管理 UI 状态。这意味着它可以复用 React 生态的状态管理、组件复用和声明式渲染能力，代价是需要 Ink 作为渲染中间层。

> **设计洞察 -- 注册表是 Prompt 的一部分**：工具注册表不只是运行时概念。`getAllBaseTools()` 的返回顺序直接决定 System Prompt 中工具描述的排列，影响 API 级别的 prompt cache 命中率。这就是为什么 `assembleToolPool()` 要对工具按名称排序并保持 built-in 工具作为连续前缀。

> **下一节**：[0.2 启动流程概览](./02-boot-overview.md)
> 返回 [Chapter 0 目录](./README.md)
