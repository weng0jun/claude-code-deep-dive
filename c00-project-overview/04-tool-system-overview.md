# 0.4 工具系统概览 -- Tool System Overview

> 工具是 Claude Code 的"手和脚"。LLM 通过工具读写文件、执行命令、搜索代码、生成子 Agent。42 个工具目录通过集中注册表管理，配合权限系统和 Feature Gate 实现精细控制。

## 涉及的文件

| 文件（完整路径） | 职责 | 规模 |
|------------------|------|------|
| `src/Tool.ts` | 工具接口定义：输入 Schema、权限模型、进度类型 | 792 行 |
| `src/tools.ts` | 工具注册表：`getAllBaseTools()` + 过滤 + 组装 | 389 行 |
| `src/tools/` | 42 个工具目录，每个工具一个子目录 | ~42 目录 |
| `src/services/tools/toolExecution.ts` | 工具执行引擎：并发、Hook、结果收集 | ~600 行 |
| `src/services/tools/toolOrchestration.ts` | 工具编排：批量执行策略 | ~200 行 |
| `src/constants/tools.ts` | 工具常量：Agent 禁用列表、协调器工具列表 | ~50 行 |

## 工具注册机制

所有工具在 `tools.ts` 的 `getAllBaseTools()` 中集中注册。注册分三类：

```typescript
// src/tools.ts:193-251（简化）
export function getAllBaseTools(): Tools {
  return [
    // 1. 无条件加载的核心工具
    AgentTool,
    BashTool,
    FileReadTool, FileEditTool, FileWriteTool,
    WebFetchTool, WebSearchTool,
    // ...

    // 2. Feature Gate 控制的工具（编译期 DCE）
    ...(SleepTool ? [SleepTool] : []),           // feature('PROACTIVE')
    ...cronTools,                                  // feature('AGENT_TRIGGERS')
    ...(WebBrowserTool ? [WebBrowserTool] : []),  // feature('WEB_BROWSER_TOOL')

    // 3. 运行时条件加载的工具
    ...(isWorktreeModeEnabled() ? [EnterWorktreeTool, ExitWorktreeTool] : []),
    ...(isAgentSwarmsEnabled() ? [getTeamCreateTool(), getTeamDeleteTool()] : []),
  ]
}
```

## 工具分类

| 类别 | 工具 | 说明 |
|------|------|------|
| **文件操作** | FileReadTool, FileWriteTool, FileEditTool, GlobTool, GrepTool | 读写搜索文件 |
| **命令执行** | BashTool, PowerShellTool | Shell 命令 |
| **Agent 协作** | AgentTool, SendMessageTool, TeamCreateTool/DeleteTool | 子 Agent 生成与通信 |
| **搜索与获取** | WebFetchTool, WebSearchTool, LSPTool | 网络搜索、代码智能 |
| **任务管理** | TaskCreateTool, TaskGetTool, TaskUpdateTool, TaskListTool, TaskStopTool, TaskOutputTool | 任务追踪 |
| **模式控制** | EnterPlanModeTool, ExitPlanModeTool, EnterWorktreeTool, ExitWorktreeTool | 工作模式切换 |
| **扩展** | SkillTool, MCPTool, NotebookEditTool | 技能执行、MCP 调用、Notebook 编辑 |
| **调度** | CronCreateTool, CronDeleteTool, CronListTool, SleepTool | 定时任务 |

## 工具过滤管线

从注册到 LLM 可见，工具经过四层过滤：

```
getAllBaseTools()          → 42 个工具（含 Feature Gate 过滤）
    ↓
filterToolsByDenyRules()  → 移除被权限规则 blanket deny 的工具
    ↓
isEnabled() check         → 移除运行时禁用的工具
    ↓
assembleToolPool()        → 合并 MCP 工具 → 按名称排序 → 去重
    ↓
最终工具列表              → 写入 System Prompt，LLM 可见
```

> **设计洞察 -- fail-closed 默认值**：工具的 `isConcurrencySafe` 和 `isReadOnly` 属性默认返回 `false`。不声明并发安全就不并行，不声明只读就当作可写。忘写属性的最坏结果是执行慢（不并行），而非安全问题。这是经典的 fail-closed 设计。

> **设计洞察 -- 排序影响缓存**：`assembleToolPool()` 将 built-in 工具和 MCP 工具分别排序后拼接（built-in 在前），而非统一排序。原因：Anthropic API 服务端在 built-in 工具序列末尾放置 cache breakpoint，如果 MCP 工具插入到 built-in 工具之间，会破坏所有下游 cache key。

> **下一节**：[0.5 命令与扩展概览](./05-commands-extensions-overview.md)
> 返回 [Chapter 0 目录](./README.md)
