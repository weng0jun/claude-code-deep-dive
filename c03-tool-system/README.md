# Chapter 3: 工具系统 (c03-tool-system)

> 42 个工具如何定义、注册、调度和执行？

## 章节概要

Claude Code 的工具系统是连接 LLM 推理与本地操作的桥梁。模型通过 `tool_use` block 调用工具，工具系统负责验证输入、检查权限、调度并发、执行操作、触发 Hook、收集结果。本章从一个工具的接口定义开始，逐步深入到注册表、执行引擎、核心工具实现，最后到 Agent 协作工具。

## 文章列表

| # | 文件 | 主题 | 关键词 |
|---|------|------|--------|
| 31 | [31-tool-anatomy.md](31-tool-anatomy.md) | 一个工具长什么样？ | Tool 接口、buildTool、inputSchema、权限模型、进度状态、UI 渲染契约 |
| 32 | [32-tool-registry.md](32-tool-registry.md) | 工具注册表 | getAllBaseTools、Feature Gate DCE、Lazy Require、deny rules、assembleToolPool |
| 33 | [33-tool-execution.md](33-tool-execution.md) | 工具执行引擎 | partitionToolCalls、并发控制、StreamingToolExecutor、Hook 触发、结果收集 |
| 34 | [34-file-and-bash-tools.md](34-file-and-bash-tools.md) | 核心工具详解 | FileReadTool、FileEditTool、FileWriteTool、BashTool |
| 35 | [35-agent-and-special-tools.md](35-agent-and-special-tools.md) | Agent 协作工具和特殊工具 | AgentTool、SendMessageTool、TeamCreateTool、SkillTool、PlanModeTool |

## 关键源文件

| 文件 | 行数 | 角色 |
|------|------|------|
| `src/Tool.ts` | 792 | Tool 接口定义、buildTool 工厂函数 |
| `src/tools.ts` | 389 | 工具注册、过滤、组装 |
| `src/services/tools/toolExecution.ts` | 1746 | 单工具执行流水线 |
| `src/services/tools/toolOrchestration.ts` | 189 | 批量工具编排（串行/并发分区） |
| `src/services/tools/StreamingToolExecutor.ts` | 531 | 流式工具执行器 |
| `src/services/tools/toolHooks.ts` | 651 | PreToolUse / PostToolUse Hook 运行器 |
| `src/constants/tools.ts` | 113 | Agent 工具白名单/黑名单 |
| `src/tools/` | 42 目录 | 各工具实现 |

## 核心设计主题

### 1. fail-closed 安全默认值

`buildTool()` 的默认值总是选择更安全的路径：`isConcurrencySafe` 默认 `false`（串行执行），`isReadOnly` 默认 `false`（触发权限检查）。新增工具即使忘记实现这些方法也不会产生安全漏洞。

### 2. Feature Gate DCE（死代码消除）

通过 Bun 的 `feature()` 宏和条件 `require()`，未启用的工具代码在编译时被完全消除，不进入最终产物。

### 3. Lazy Require 打破循环依赖

`tools.ts` 第 61-72 行用 lazy getter 函数包装 `require()`，在调用时而非模块加载时解析模块，打破 `tools.ts -> TeamCreateTool -> ... -> tools.ts` 的循环依赖链。

### 4. Registry Pattern

`getAllBaseTools()` -> `getTools()` -> `assembleToolPool()` 构成三级注册 -> 过滤 -> 组装流水线。每一级服务不同的消费者（全量枚举、权限过滤后的内建工具、最终工具池）。

## 阅读建议

- 从 [31-tool-anatomy.md](31-tool-anatomy.md) 开始，理解 Tool 接口的完整形态
- 如果关注安全模型，重点阅读 [33-tool-execution.md](33-tool-execution.md) 中的权限决策流程
- 如果关注并发性能，重点阅读 [33-tool-execution.md](33-tool-execution.md) 中的 partitionToolCalls 和 StreamingToolExecutor
- 如果关注多 Agent 架构，直接跳到 [35-agent-and-special-tools.md](35-agent-and-special-tools.md)

## 邻章关系

| 方向 | 章节 | 关联点 |
|------|------|--------|
| 上游 | c02 -- 查询引擎 | 查询循环调用 `runTools()` 触发工具执行 |
| 下游 | c04 -- 命令和技能系统 | SkillTool 将 Skill 转化为子代理执行 |
