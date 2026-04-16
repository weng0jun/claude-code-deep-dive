# Chapter 9: 状态管理与配置

> 核心问题：会话状态、用户配置和设置如何管理？

Claude Code 的运行时状态分散在三个层面：React 组件树内的 AppState、进程级 bootstrap 单例、以及磁盘上的配置与记忆文件。本章剖析这三个层面的架构设计。

## 文章列表

| # | 文件 | 主题 | 关键目录/文件 |
|---|------|------|--------------|
| 9.1 | [91-app-state.md](./91-app-state.md) | AppState 架构 | `src/state/` |
| 9.2 | [92-config-and-settings.md](./92-config-and-settings.md) | 配置系统 | `src/utils/config.ts`, `src/utils/settings/` |
| 9.3 | [93-memory-system.md](./93-memory-system.md) | 持久化记忆 | `src/memdir/` |

## 章节概要

### 9.1 AppState 架构

34 行极简 Store 实现（无第三方依赖） + React Context + `useSyncExternalStore` 精确订阅。AppState 类型超过 450 行，涵盖 UI 状态、权限上下文、MCP 连接、Agent 任务等。`onChangeAppState` 作为统一副作用入口，将状态变更同步到 CCR、GlobalConfig 和各类缓存。

### 9.2 配置系统

双轨配置体系：GlobalConfig（`~/.claude.json`，TypeScript 类型）和 SettingsJson（多来源 `settings.json`，Zod Schema 验证）。SettingsJson 支持 5 个来源（user < project < local < flag < policy），policy 内部使用 first-source-wins 级联（remote > MDM > file > HKCU）。写入保护包括文件锁、auth 丢失检测和时间戳备份。

### 9.3 持久化记忆

文件驱动的知识库：记忆以 Markdown 文件存储，通过 frontmatter 标记四种类型（user/feedback/project/reference）。MEMORY.md 作为索引始终加载到系统提示词，有 200 行 / 25KB 双重截断保护。运行时通过 Sonnet 侧查询做语义召回，最多返回 5 条相关记忆。

## 与其他章节的关系

- **c01 启动流程**：覆盖了配置的初始加载时序，本章深入配置系统的完整读写架构。
- **c08 权限系统**：覆盖了 `permissions` 字段的评估逻辑，本章聚焦 settings.json 的整体架构和非权限字段。
- **c10 系统提示词**（预期）：CLAUDE.md 和记忆内容如何注入到 system prompt 中。
