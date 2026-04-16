# Claude Code Architecture Deep Dive

> Claude Code 是 Anthropic 官方的命令行工具，让开发者在终端中与 Claude 交互完成软件工程任务。本书系统性地解析其架构设计、核心机制和工程哲学。

## 仓库概况

| 属性 | 值 |
|------|-----|
| 语言 | TypeScript (strict) |
| 运行时 | Bun |
| 终端 UI | React + Ink |
| CLI 解析 | Commander.js |
| Schema 验证 | Zod v4 |
| 规模 | 1,884 个源文件，512,000+ 行代码 |
| 核心子系统 | 42 个工具、86 个命令、389 个组件、20 个服务、104 个 Hooks |

## Table of Contents

| Chapter | Title | Articles | Core Question |
|---------|-------|----------|--------------|
| [c00](./c00-project-overview/README.md) | 全局架构总览 | 6 | 系统由什么组成？ |
| [c01](./c01-boot-sequence/README.md) | 启动流程与引导 | 3 | 从 `claude` 命令到 REPL 就绪经历了什么？ |
| [c02](./c02-query-engine/README.md) | 查询引擎与核心循环 | 4 | 用户消息如何驱动 LLM 调用和工具执行？ |
| [c03](./c03-tool-system/README.md) | 工具系统 | 5 | 42 个工具如何定义、注册、调度和执行？ |
| [c04](./c04-commands-and-skills/README.md) | 命令与技能系统 | 4 | 斜杠命令和 Skill 如何加载和执行？ |
| [c05](./c05-services/README.md) | 服务层 | 5 | API、MCP、OAuth 等外部集成如何工作？ |
| [c06](./c06-agent-orchestration/README.md) | Agent 编排与协调 | 3 | 子 Agent 如何生成、通信和协调？ |
| [c07](./c07-terminal-ui/README.md) | 终端 UI 与渲染 | 4 | React+Ink 如何在终端中渲染交互界面？ |
| [c08](./c08-permissions-security/README.md) | 权限与安全模型 | 3 | 工具执行的权限检查如何工作？ |
| [c09](./c09-state-and-config/README.md) | 状态管理与配置 | 3 | 会话状态、用户配置和设置如何管理？ |
| [c10](./c10-extension-systems/README.md) | 扩展系统 | 4 | MCP、插件、Bridge 如何接入系统？ |
| [c11](./c11-design-philosophy/README.md) | 设计哲学 | 3 | 哪些跨模块设计模式贯穿整个系统？ |

**Total: 12 chapters, 47 articles**

## How to Read

1. **快速了解**：只读 [c00 全局架构总览](./c00-project-overview/README.md)（6 篇文章），约 30 分钟，获得完整的系统全貌
2. **按兴趣深入**：根据 c00 的概览，跳转到感兴趣的章节深入阅读
3. **顺序阅读**：从 c00 到 c11，约 4-6 小时，获得系统性的深度理解

## 建议阅读路径

```
入门路径：c00 → c02（核心引擎）→ c03（工具系统）→ c11（设计哲学）
安全研究：c00 → c08（权限安全）→ c11.2（安全默认）
扩展开发：c00 → c04（命令技能）→ c10（MCP/插件/Bridge）
UI/UX 研究：c00 → c07（终端 UI）→ c01（启动流程）
```

## Key Design Themes

贯穿全书的五个核心设计主题：

1. **Feature Gate DCE** -- 编译期死代码消除，一个代码库服务多个产品变体（[c11.1](./c11-design-philosophy/111-compile-vs-runtime.md)）
2. **fail-closed Safety** -- 默认拒绝一切，逐步授予信任（[c11.2](./c11-design-philosophy/112-safety-defaults.md)）
3. **Parallel Prefetch** -- 启动时并行预取，隐藏 I/O 延迟（[c11.3](./c11-design-philosophy/113-performance-engineering.md)）
4. **Registry Pattern** -- 工具和命令通过集中注册表管理，影响 Prompt Cache 效率（[c03](./c03-tool-system/README.md)）
5. **React + Ink TUI** -- 用 React 组件模型管理复杂的终端交互（[c07](./c07-terminal-ui/README.md)）
