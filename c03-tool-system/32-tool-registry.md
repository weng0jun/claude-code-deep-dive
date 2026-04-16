# 32 -- 工具注册表

## 涉及的文件

| 文件 | 行数 | 角色 |
|------|------|------|
| `src/tools.ts` | 389 | 工具注册、过滤、组装的核心模块 |
| `src/constants/tools.ts` | 113 | Agent 工具白名单/黑名单常量 |
| `src/utils/permissions/permissions.ts` | ~600 | deny rule 匹配逻辑 |
| `src/utils/toolSearch.ts` | ~200 | ToolSearch 启用判断 |
| `src/utils/embeddedTools.ts` | ~50 | 嵌入式搜索工具检测 |

---

## 1. 全景视图：从定义到可用

```mermaid
graph TD
    subgraph "定义阶段（模块加载时）"
        A1["BashTool"] --> REG["getAllBaseTools()"]
        A2["FileReadTool"] --> REG
        A3["FileEditTool"] --> REG
        A4["...42 个工具..."] --> REG
        A5["Feature Gate<br/>条件工具"] -.->|"feature() / env 检查"| REG
    end

    subgraph "过滤阶段（每次请求时）"
        REG --> B1["getTools(permCtx)"]
        B1 --> |"filterToolsByDenyRules"| B2["deny rule 过滤"]
        B2 --> |"isEnabled()"| B3["启用检查"]
        B3 --> |"REPL 模式过滤"| B4["内建工具集"]
    end

    subgraph "组装阶段"
        B4 --> C1["assembleToolPool()"]
        MCP["MCP 工具"] --> C1
        C1 --> |"排序 + 去重"| D["最终工具池"]
    end

    style A5 fill:#ffd,stroke:#333
    style C1 fill:#dff,stroke:#333
```

---

## 2. getAllBaseTools -- 全量工具清单

`getAllBaseTools()` 是所有工具的 **源头（source of truth）**，定义在 `src/tools.ts` 第 193-251 行。它返回一个包含所有可能可用的内建工具的数组。

### 2.1 无条件注册的核心工具

以下工具通过 ES module 静态 import 注册，始终存在：

```typescript
// file: src/tools.ts:194-213（核心工具）
export function getAllBaseTools(): Tools {
  return [
    AgentTool,
    TaskOutputTool,
    BashTool,
    ...(hasEmbeddedSearchTools() ? [] : [GlobTool, GrepTool]),
    ExitPlanModeV2Tool,
    FileReadTool,
    FileEditTool,
    FileWriteTool,
    NotebookEditTool,
    WebFetchTool,
    TodoWriteTool,
    WebSearchTool,
    TaskStopTool,
    AskUserQuestionTool,
    SkillTool,
    EnterPlanModeTool,
    // ... 更多条件工具
  ]
}
```

注意 GlobTool 和 GrepTool 的条件：当 `hasEmbeddedSearchTools()` 为 `true`（Anthropic 内部构建版本将 `bfs`/`ugrep` 嵌入 Bun 二进制）时，这两个工具被省略，因为 Bash 中的 `find`/`grep` 已经被别名到快速的嵌入式工具。

### 2.2 Feature Gate -- 条件编译 / 死代码消除

Claude Code 使用 Bun 的 `feature()` 宏和 `process.env` 检查来控制工具的注册。关键模式是 **条件 require**：

```typescript
// file: src/tools.ts:16-53（Feature Gate 条件导入）
const REPLTool =
  process.env.USER_TYPE === 'ant'
    ? require('./tools/REPLTool/REPLTool.js').REPLTool
    : null

const SleepTool =
  feature('PROACTIVE') || feature('KAIROS')
    ? require('./tools/SleepTool/SleepTool.js').SleepTool
    : null

const cronTools = feature('AGENT_TRIGGERS')
  ? [
      require('./tools/ScheduleCronTool/CronCreateTool.js').CronCreateTool,
      require('./tools/ScheduleCronTool/CronDeleteTool.js').CronDeleteTool,
      require('./tools/ScheduleCronTool/CronListTool.js').CronListTool,
    ]
  : []
```

> **设计洞察：Dead Code Elimination (DCE) 与 require**
>
> 这些条件使用 `require()` 而非 `import`，且在模块顶层执行。Bun 的打包器在构建时对 `feature()` 求值：如果条件为 `false`，整个 `require` 分支被消除，相关模块代码不会出现在最终产物中。这就是文件注释中 "Dead code elimination: conditional import" 的含义。使用 `import` 会导致所有分支在任何构建中都被包含。

当前 Feature Gate 控制的工具：

| Feature Flag | 控制的工具 |
|---|---|
| `USER_TYPE === 'ant'` | REPLTool, ConfigTool, TungstenTool, SuggestBackgroundPRTool |
| `PROACTIVE` / `KAIROS` | SleepTool |
| `AGENT_TRIGGERS` | CronCreateTool, CronDeleteTool, CronListTool |
| `AGENT_TRIGGERS_REMOTE` | RemoteTriggerTool |
| `MONITOR_TOOL` | MonitorTool |
| `KAIROS` | SendUserFileTool |
| `KAIROS` / `KAIROS_PUSH_NOTIFICATION` | PushNotificationTool |
| `KAIROS_GITHUB_WEBHOOKS` | SubscribePRTool |
| `OVERFLOW_TEST_TOOL` | OverflowTestTool |
| `CONTEXT_COLLAPSE` | CtxInspectTool |
| `TERMINAL_PANEL` | TerminalCaptureTool |
| `WEB_BROWSER_TOOL` | WebBrowserTool |
| `COORDINATOR_MODE` | coordinatorModeModule |
| `HISTORY_SNIP` | SnipTool |
| `UDS_INBOX` | ListPeersTool |
| `WORKFLOW_SCRIPTS` | WorkflowTool |
| `NODE_ENV === 'test'` | TestingPermissionTool |

### 2.3 Lazy Require -- 打破循环依赖

`src/tools.ts` 第 61-72 行使用了一种特殊的 lazy getter 模式来处理循环依赖：

```typescript
// file: src/tools.ts:61-72
// Lazy require to break circular dependency:
// tools.ts -> TeamCreateTool/TeamDeleteTool -> ... -> tools.ts
const getTeamCreateTool = () =>
  require('./tools/TeamCreateTool/TeamCreateTool.js')
    .TeamCreateTool as typeof import('./tools/TeamCreateTool/TeamCreateTool.js').TeamCreateTool
const getTeamDeleteTool = () =>
  require('./tools/TeamDeleteTool/TeamDeleteTool.js')
    .TeamDeleteTool as typeof import('./tools/TeamDeleteTool/TeamDeleteTool.js').TeamDeleteTool
const getSendMessageTool = () =>
  require('./tools/SendMessageTool/SendMessageTool.js')
    .SendMessageTool as typeof import('./tools/SendMessageTool/SendMessageTool.js').SendMessageTool
```

与 Feature Gate 的条件 `require` 不同，这些 lazy getter 在 `getAllBaseTools()` 被调用时才执行，而非模块加载时。这打破了 `tools.ts` 与 TeamCreateTool/SendMessageTool 之间的循环 import 链。

> **设计洞察：两种 require 模式的区别**
>
> Feature Gate 的 `require` 在模块顶层求值（配合 `bun:bundle` 的 DCE），是编译期优化。Lazy getter 的 `require` 在函数内求值（调用时才触发），是运行期的循环依赖规避。两种看似相同的 `require` 调用服务于完全不同的目的。

---

## 3. getTools -- 过滤与模式切换

`getTools(permissionContext)` 是面向请求的工具集生成函数（`src/tools.ts` 第 271-327 行）。它从 `getAllBaseTools()` 出发，应用三层过滤。

### 3.1 Simple 模式

```typescript
// file: src/tools.ts:273-298（简化）
if (isEnvTruthy(process.env.CLAUDE_CODE_SIMPLE)) {
  // --bare 模式: 只有 Bash + Read + Edit
  const simpleTools: Tool[] = [BashTool, FileReadTool, FileEditTool]
  // Coordinator 模式额外添加 AgentTool + TaskStopTool + SendMessageTool
  if (feature('COORDINATOR_MODE') && coordinatorModeModule?.isCoordinatorMode()) {
    simpleTools.push(AgentTool, TaskStopTool, getSendMessageTool())
  }
  return filterToolsByDenyRules(simpleTools, permissionContext)
}
```

`CLAUDE_CODE_SIMPLE` 对应 CLI 的 `--bare` 标志，将工具集削减到最小的 3 个工具。

### 3.2 Deny Rule 过滤

```typescript
// file: src/tools.ts:262-269
export function filterToolsByDenyRules<T extends { name: string; mcpInfo?: ... }>(
  tools: readonly T[],
  permissionContext: ToolPermissionContext,
): T[] {
  return tools.filter(tool => !getDenyRuleForTool(permissionContext, tool))
}
```

`getDenyRuleForTool` 检查 `permissionContext.alwaysDenyRules` 中是否有匹配该工具名的 **blanket deny rule**（没有 `ruleContent` 的 deny 规则）。MCP 工具还支持服务器前缀匹配：deny `mcp__server` 会剥离该服务器的所有工具。

### 3.3 REPL 模式过滤

```typescript
// file: src/tools.ts:314-323
if (isReplModeEnabled()) {
  const replEnabled = allowedTools.some(tool =>
    toolMatchesName(tool, REPL_TOOL_NAME),
  )
  if (replEnabled) {
    allowedTools = allowedTools.filter(
      tool => !REPL_ONLY_TOOLS.has(tool.name),
    )
  }
}
```

REPL 模式下，BashTool/FileReadTool/FileEditTool 等"原始"工具被隐藏，因为它们被 REPLTool 包装在 VM 内部执行。

### 3.4 isEnabled 检查

```typescript
// file: src/tools.ts:325-326
const isEnabled = allowedTools.map(_ => _.isEnabled())
return allowedTools.filter((_, i) => isEnabled[i])
```

最后一道过滤 -- 工具自身的 `isEnabled()` 判断。例如 EnterPlanModeTool 在 `--channels` 模式下禁用自己（因为退出计划模式需要终端交互）。

---

## 4. assembleToolPool -- 组装最终工具池

`assembleToolPool` 是组装最终工具池的**唯一入口**（`src/tools.ts` 第 345-367 行），被 REPL.tsx 和 runAgent.ts 共同使用：

```typescript
// file: src/tools.ts:345-367
export function assembleToolPool(
  permissionContext: ToolPermissionContext,
  mcpTools: Tools,
): Tools {
  const builtInTools = getTools(permissionContext)
  const allowedMcpTools = filterToolsByDenyRules(mcpTools, permissionContext)

  // 分区排序保证 prompt cache 稳定性：
  // - 内建工具排序后作为前缀
  // - MCP 工具排序后追加
  // - uniqBy 保证内建工具在名称冲突时胜出
  const byName = (a: Tool, b: Tool) => a.name.localeCompare(b.name)
  return uniqBy(
    [...builtInTools].sort(byName).concat(allowedMcpTools.sort(byName)),
    'name',
  )
}
```

> **设计洞察：排序策略与 Prompt Cache**
>
> 工具列表的排序不是为了美观，而是为了 prompt cache 命中率。Anthropic 的 API 服务端在内建工具结束后放置一个 cache breakpoint。如果 MCP 工具和内建工具混排（平铺排序），每次 MCP 工具集变化都会使 breakpoint 之后的所有内容失效。分区排序保证内建工具始终是连续前缀，MCP 工具变化不影响内建部分的缓存。

---

## 5. Agent 工具限制常量

`src/constants/tools.ts` 定义了 Agent（子代理）的工具访问规则：

### 5.1 ALL_AGENT_DISALLOWED_TOOLS

所有类型的 Agent 都不能使用的工具：

```typescript
// file: src/constants/tools.ts:36-46
export const ALL_AGENT_DISALLOWED_TOOLS = new Set([
  TASK_OUTPUT_TOOL_NAME,        // 防止递归
  EXIT_PLAN_MODE_V2_TOOL_NAME,  // Plan mode 是主线程抽象
  ENTER_PLAN_MODE_TOOL_NAME,
  // ant 用户允许嵌套 Agent（递归子代理）
  ...(process.env.USER_TYPE === 'ant' ? [] : [AGENT_TOOL_NAME]),
  ASK_USER_QUESTION_TOOL_NAME,  // 子代理不能直接问用户
  TASK_STOP_TOOL_NAME,          // 需要主线程任务状态
  ...(feature('WORKFLOW_SCRIPTS') ? [WORKFLOW_TOOL_NAME] : []),
])
```

### 5.2 ASYNC_AGENT_ALLOWED_TOOLS -- 异步 Agent 白名单

异步 Agent（后台运行的子代理）使用白名单模式：

```typescript
// file: src/constants/tools.ts:55-71
export const ASYNC_AGENT_ALLOWED_TOOLS = new Set([
  FILE_READ_TOOL_NAME,
  WEB_SEARCH_TOOL_NAME,
  TODO_WRITE_TOOL_NAME,
  GREP_TOOL_NAME,
  WEB_FETCH_TOOL_NAME,
  GLOB_TOOL_NAME,
  ...SHELL_TOOL_NAMES,        // Bash + PowerShell
  FILE_EDIT_TOOL_NAME,
  FILE_WRITE_TOOL_NAME,
  NOTEBOOK_EDIT_TOOL_NAME,
  SKILL_TOOL_NAME,
  SYNTHETIC_OUTPUT_TOOL_NAME,
  TOOL_SEARCH_TOOL_NAME,
  ENTER_WORKTREE_TOOL_NAME,
  EXIT_WORKTREE_TOOL_NAME,
])
```

### 5.3 COORDINATOR_MODE_ALLOWED_TOOLS

协调者模式下的主协调器只能使用管理工具：

```typescript
// file: src/constants/tools.ts:107-112
export const COORDINATOR_MODE_ALLOWED_TOOLS = new Set([
  AGENT_TOOL_NAME,              // 派发任务
  TASK_STOP_TOOL_NAME,          // 停止任务
  SEND_MESSAGE_TOOL_NAME,       // 与 Agent 通信
  SYNTHETIC_OUTPUT_TOOL_NAME,   // 输出结果
])
```

```mermaid
graph LR
    subgraph "工具可见性层级"
        ALL["全量工具<br/>getAllBaseTools()"]
        MAIN["主线程工具<br/>getTools()"]
        AGENT["子代理工具<br/>ALL - DISALLOWED"]
        ASYNC["异步 Agent 工具<br/>ALLOWED 白名单"]
        COORD["协调器工具<br/>4 个管理工具"]
    end

    ALL --> MAIN
    MAIN --> AGENT
    MAIN --> ASYNC
    MAIN --> COORD

    style ALL fill:#fdd
    style COORD fill:#ddf
```

---

## 6. getMergedTools vs assembleToolPool

`src/tools.ts` 提供了两个合并内建和 MCP 工具的函数：

| 函数 | 用途 | 排序 | 去重 |
|------|------|------|------|
| `assembleToolPool` | 构建发送给 API 的工具池 | 分区排序（cache 优化） | `uniqBy` 内建优先 |
| `getMergedTools` | Token 计数、阈值计算 | 无排序 | 无去重 |

`getMergedTools` 用于判断 ToolSearch 是否应该启用（工具总数超过阈值时启用延迟加载），不需要排序和去重的开销。

---

## 7. 特殊工具的排除

`getTools` 内部还排除了几个特殊工具，它们不应出现在标准工具池中：

```typescript
// file: src/tools.ts:301-305
const specialTools = new Set([
  ListMcpResourcesTool.name,    // 仅在有 MCP 资源时注入
  ReadMcpResourceTool.name,     // 同上
  SYNTHETIC_OUTPUT_TOOL_NAME,   // 内部使用，不面向模型
])
```

这些工具通过其他路径（如 `useMergedTools` hook）在需要时条件注入。

---

## 总结

工具注册表的设计体现了三个层次的关注：

1. **编译期优化**：Feature Gate + DCE 确保未启用的工具代码不进入最终产物
2. **运行期安全**：deny rule 过滤 + isEnabled 检查确保只有允许的工具对模型可见
3. **缓存友好**：分区排序和去重策略最大化 prompt cache 命中率

工具从定义到可用的完整路径是：`buildTool()` -> `getAllBaseTools()` -> `getTools()` -> `assembleToolPool()` -> API 请求。

---

[上一篇: 31 -- 一个工具长什么样？](31-tool-anatomy.md) | [下一篇: 33 -- 工具执行引擎](33-tool-execution.md)
