# 6.1 AgentTool 深度解析

## 涉及的文件

| 文件 | 角色 |
|------|------|
| `src/tools/AgentTool/AgentTool.tsx` | 核心 Tool 定义，1397 行，包含调度、生命周期、前后台切换全部逻辑 |
| `src/tools/AgentTool/runAgent.ts` | Agent 执行引擎，调用 `query()` 驱动 LLM 推理循环 |
| `src/tools/AgentTool/loadAgentsDir.ts` | Agent 定义加载器，解析 Markdown frontmatter 和 JSON 定义 |
| `src/tools/AgentTool/builtInAgents.ts` | 内置 Agent 注册表，按 Feature Gate 组合可用 Agent 列表 |
| `src/tools/AgentTool/forkSubagent.ts` | Fork 子 Agent 实验路径，继承父级完整上下文 |
| `src/tools/AgentTool/built-in/generalPurposeAgent.ts` | 默认通用 Agent 定义 |
| `src/tools/AgentTool/constants.ts` | 工具名称常量和 One-shot Agent 集合 |
| `src/tools/AgentTool/prompt.ts` | Agent 工具提示词构建 |
| `src/tools/AgentTool/agentToolUtils.ts` | 异步生命周期管理、结果提取等工具函数 |
| `src/constants/tools.ts` | 各类 Agent 的工具允许/禁止列表 |

---

## 1. AgentTool 在架构中的位置

AgentTool 是 Claude Code 工具体系中唯一一个"可以启动另一个 LLM 推理循环"的工具。当主循环中的模型判断当前任务需要委派时，它会调用 `Agent` 工具，由此触发一个完整的子 Agent 生命周期：选择 Agent 定义 -> 组装工具池 -> 构建 system prompt -> 启动 `query()` 循环 -> 收集结果 -> 返回父级。

```
User Prompt
    |
    v
Main Loop (query)
    |
    +-- Agent tool_use detected
    |       |
    |       v
    |   AgentTool.call()
    |       |
    |       +-- selectAgent()  // 选择 Agent 定义
    |       +-- assembleToolPool()  // 组装子 Agent 工具池
    |       +-- runAgent()  // 启动新的 query 循环
    |       |       |
    |       |       +-- query() --> stream messages
    |       |       |       |
    |       |       |       +-- tool_use -> canUseTool -> tool.call()
    |       |       |       +-- ...
    |       |       |       +-- [done]
    |       |       v
    |       +-- finalizeAgentTool()  // 聚合结果
    |       v
    +-- tool_result injected back to main loop
```

## 2. Agent 定义体系

### 2.1 AgentDefinition 接口

每个 Agent 都由一个 `AgentDefinition` 对象描述。`loadAgentsDir.ts` 定义了完整的 frontmatter schema：

```typescript
// src/tools/AgentTool/loadAgentsDir.ts (简化展示)
const AgentJsonSchema = z.object({
  description: z.string().min(1),
  tools: z.array(z.string()).optional(),       // 工具允许列表
  disallowedTools: z.array(z.string()).optional(), // 工具禁止列表
  prompt: z.string().min(1),                   // system prompt
  model: z.string().optional(),                // 模型选择
  effort: z.union([z.enum(EFFORT_LEVELS), z.number().int()]).optional(),
  permissionMode: z.enum(PERMISSION_MODES).optional(),
  mcpServers: z.array(AgentMcpServerSpecSchema()).optional(),
  hooks: HooksSchema().optional(),             // Agent 专属 hooks
  maxTurns: z.number().int().positive().optional(),
  skills: z.array(z.string()).optional(),
  memory: z.enum(['user', 'project', 'local']).optional(),
  background: z.boolean().optional(),          // 强制后台运行
  isolation: z.enum(['worktree']).optional(),  // 隔离模式
})
```

这个 schema 支持两种来源的 Agent 定义：

1. **Markdown 文件** -- 放在 `.claude/agents/` 目录下，通过 frontmatter 声明属性，正文作为 prompt
2. **JSON 文件** -- 同样放在 `.claude/agents/` 目录下，完整的结构化定义

### 2.2 内置 Agent

`builtInAgents.ts` 根据 Feature Gate 动态组合内置 Agent 列表：

```typescript
// src/tools/AgentTool/builtInAgents.ts
export function getBuiltInAgents(): AgentDefinition[] {
  // SDK 模式下可通过环境变量禁用所有内置 Agent
  if (isEnvTruthy(process.env.CLAUDE_AGENT_SDK_DISABLE_BUILTIN_AGENTS)
      && getIsNonInteractiveSession()) {
    return []
  }

  // Coordinator 模式使用专用 Agent 列表
  if (feature('COORDINATOR_MODE')) {
    if (isEnvTruthy(process.env.CLAUDE_CODE_COORDINATOR_MODE)) {
      const { getCoordinatorAgents } = require('../../coordinator/workerAgent.js')
      return getCoordinatorAgents()
    }
  }

  const agents: AgentDefinition[] = [
    GENERAL_PURPOSE_AGENT,    // 通用 Agent，始终存在
    STATUSLINE_SETUP_AGENT,   // 状态栏配置
  ]

  if (areExplorePlanAgentsEnabled()) {
    agents.push(EXPLORE_AGENT, PLAN_AGENT)  // Explore 和 Plan Agent
  }

  // Code Guide Agent 仅在非 SDK 入口提供
  if (isNonSdkEntrypoint) {
    agents.push(CLAUDE_CODE_GUIDE_AGENT)
  }

  // Verification Agent，受 Feature Gate 控制
  if (feature('VERIFICATION_AGENT')
      && getFeatureValue_CACHED_MAY_BE_STALE('tengu_hive_evidence', false)) {
    agents.push(VERIFICATION_AGENT)
  }

  return agents
}
```

当前内置 Agent 完整列表：

| Agent | agentType | 用途 | 工具 |
|-------|-----------|------|------|
| General Purpose | `general-purpose` | 代码搜索、多文件分析、多步研究 | `['*']` |
| Explore | `Explore` | 代码库探索（One-shot） | 受限读取工具 |
| Plan | `Plan` | 实现方案规划（One-shot） | 受限读取工具 |
| Statusline Setup | - | 终端状态栏配置 | 特定 |
| Claude Code Guide | - | 使用指南 | 特定 |
| Verification | `verification` | 代码变更验证 | `['*']` |

> **设计洞察 1**: One-shot Agent 的 token 节省策略。`constants.ts` 定义了 `ONE_SHOT_BUILTIN_AGENT_TYPES` 集合（包含 `Explore` 和 `Plan`），这类 Agent 运行一次即返回报告，父级不会通过 SendMessage 继续与它们交互。因此 AgentTool 会跳过返回值中的 agentId/SendMessage/usage 尾部信息，每次调用节省约 135 字节 token。考虑到 Explore Agent 每周被调用约 3400 万次（代码注释中的数据），这一优化的累积效果极为可观。

## 3. Agent 选择与路由

### 3.1 类型路由逻辑

`AgentTool.call()` 中的 Agent 选择遵循一条精确的三分支路由：

```typescript
// src/tools/AgentTool/AgentTool.tsx, call() 方法内部
const effectiveType = subagent_type
  ?? (isForkSubagentEnabled() ? undefined : GENERAL_PURPOSE_AGENT.agentType)
const isForkPath = effectiveType === undefined

let selectedAgent: AgentDefinition
if (isForkPath) {
  // Fork 路径：子 Agent 继承父级完整上下文
  selectedAgent = FORK_AGENT
} else {
  // 正常路径：从已注册 Agent 中查找
  const agents = filterDeniedAgents(allAgents, ...)
  const found = agents.find(agent => agent.agentType === effectiveType)
  if (!found) throw new Error(...)
  selectedAgent = found
}
```

路由决策树：

```
subagent_type 参数
    |
    +-- 显式指定 --> 在 activeAgents 中精确查找
    |                   |
    |                   +-- 找到 --> 使用该 Agent
    |                   +-- 未找到 --> 检查是否被权限拒绝
    |                                  |
    |                                  +-- 被拒绝 --> 抛出权限错误
    |                                  +-- 不存在 --> 抛出未找到错误
    |
    +-- 未指定
          |
          +-- Fork 实验开启 --> Fork 路径 (FORK_AGENT)
          +-- Fork 实验关闭 --> 默认使用 general-purpose
```

### 3.2 Agent 过滤

在 Agent 可用之前，系统执行两级过滤：

1. **MCP 依赖检查** -- `filterAgentsByMcpRequirements()` 排除其 `requiredMcpServers` 未满足的 Agent
2. **权限规则过滤** -- `filterDeniedAgents()` 排除被 `Agent(AgentName)` 语法显式拒绝的 Agent

```typescript
// prompt() 中的过滤流程
const agentsWithMcpRequirementsMet = filterAgentsByMcpRequirements(
  agents, mcpServersWithTools
)
const filteredAgents = filterDeniedAgents(
  agentsWithMcpRequirementsMet, toolPermissionContext, AGENT_TOOL_NAME
)
```

### 3.3 MCP 服务器等待机制

当 Agent 声明了 `requiredMcpServers` 但对应服务器仍在连接中（`pending` 状态），AgentTool 不会立即失败，而是进入最长 30 秒的轮询等待：

```typescript
// src/tools/AgentTool/AgentTool.tsx
const MAX_WAIT_MS = 30_000
const POLL_INTERVAL_MS = 500
const deadline = Date.now() + MAX_WAIT_MS

while (Date.now() < deadline) {
  await sleep(POLL_INTERVAL_MS)
  currentAppState = toolUseContext.getAppState()

  // 有任一必需服务器已失败 -> 提前退出
  const hasFailedRequiredServer = currentAppState.mcp.clients.some(
    c => c.type === 'failed' && requiredMcpServers.some(...)
  )
  if (hasFailedRequiredServer) break

  // 没有 pending 的必需服务器了 -> 退出等待
  const stillPending = currentAppState.mcp.clients.some(
    c => c.type === 'pending' && requiredMcpServers.some(...)
  )
  if (!stillPending) break
}
```

## 4. 输入 Schema 的条件化构建

AgentTool 的输入 schema 并非固定不变，而是通过多级 Feature Gate 动态裁剪：

```typescript
// src/tools/AgentTool/AgentTool.tsx

// 基础 schema
const baseInputSchema = lazySchema(() => z.object({
  description: z.string(),
  prompt: z.string(),
  subagent_type: z.string().optional(),
  model: z.enum(['sonnet', 'opus', 'haiku']).optional(),
  run_in_background: z.boolean().optional(),
}))

// 完整 schema = 基础 + 多 Agent 参数 + 隔离参数
const fullInputSchema = lazySchema(() => {
  const multiAgentInputSchema = z.object({
    name: z.string().optional(),        // Swarm 中的可寻址名称
    team_name: z.string().optional(),   // 所属团队
    mode: permissionModeSchema().optional(),
  })
  return baseInputSchema().merge(multiAgentInputSchema).extend({
    isolation: z.enum(['worktree']).optional(),
    cwd: z.string().optional(),
  })
})

// 导出 schema -- 按 Feature Gate 裁剪字段
export const inputSchema = lazySchema(() => {
  const schema = feature('KAIROS')
    ? fullInputSchema()
    : fullInputSchema().omit({ cwd: true })

  return isBackgroundTasksDisabled || isForkSubagentEnabled()
    ? schema.omit({ run_in_background: true })
    : schema
})
```

这里使用 `.omit()` 而非条件 spread 是一个经过考量的技术决策。代码注释明确指出：spread-ternary 写法会破坏 Zod 的类型推断，导致字段类型坍塌为 `unknown`。

> **设计洞察 2**: Schema 裁剪的 Dead Code Elimination 协同。当 Feature Gate 为 false 时，`fullInputSchema().omit({ cwd: true })` 确保模型永远看不到 `cwd` 参数。同时，由于使用 `bun:bundle` 的 `feature()` 函数，bundler 可以在构建时消除整个 `cwd` 相关的分支代码。这是 schema 设计与 DCE 策略的协同：schema 裁剪影响模型行为，DCE 裁剪影响 bundle 大小，两者在同一个 Feature Gate 下保持一致。

## 5. 同步与异步执行模式

AgentTool 支持两种截然不同的执行模式，由 `shouldRunAsync` 标志决定：

```typescript
const shouldRunAsync = (
  run_in_background === true           // 显式指定后台
  || selectedAgent.background === true  // Agent 定义强制后台
  || isCoordinator                      // Coordinator 模式
  || forceAsync                         // Fork 实验全异步
  || assistantForceAsync                // Kairos 助手模式
  || (proactiveModule?.isProactiveActive() ?? false)
) && !isBackgroundTasksDisabled
```

### 5.1 异步模式

异步模式下，AgentTool 立即返回一个 `async_launched` 结果，Agent 在后台独立运行：

```typescript
if (shouldRunAsync) {
  const agentBackgroundTask = registerAsyncAgent({
    agentId: asyncAgentId,
    description, prompt, selectedAgent,
    setAppState: rootSetAppState,
    toolUseId: toolUseContext.toolUseId
  })

  // 火并遗忘：在 AgentContext 中启动异步生命周期
  void runWithAgentContext(asyncAgentContext, () =>
    wrapWithCwd(() => runAsyncAgentLifecycle({
      taskId: agentBackgroundTask.agentId,
      abortController: agentBackgroundTask.abortController!,
      makeStream: (onCacheSafeParams) => runAgent({...}),
      ...
    }))
  )

  return {
    data: {
      status: 'async_launched',
      agentId: agentBackgroundTask.agentId,
      outputFile: getTaskOutputPath(agentBackgroundTask.agentId),
      ...
    }
  }
}
```

关键设计：异步 Agent 不绑定父级的 `abortController`。当用户按 ESC 取消主线程时，后台 Agent 继续运行，只能通过 `chat:killAgents` 显式终止。

### 5.2 同步模式与前后台切换

同步模式是 AgentTool 最复杂的路径。它不仅需要驱动 Agent 执行循环，还要支持运行时从前台切换到后台：

```mermaid
stateDiagram-v2
    [*] --> Foreground: 同步启动
    Foreground --> Processing: 消息迭代
    Processing --> Processing: 处理 message
    Processing --> BackgroundHint: elapsed >= 2000ms
    BackgroundHint --> Processing: 继续处理
    Processing --> Backgrounded: backgroundSignal 触发
    Backgrounded --> AsyncRunning: 重启 runAgent（异步模式）
    Processing --> Completed: iterator done
    Completed --> [*]: 返回 agentResult
    AsyncRunning --> [*]: 异步完成，通知父级
```

同步 Agent 通过 `Promise.race` 在每次迭代中竞争两个 promise：

```typescript
// 消息 promise vs 后台化信号
const raceResult = backgroundPromise
  ? await Promise.race([
      nextMessagePromise.then(r => ({ type: 'message', result: r })),
      backgroundPromise
    ])
  : { type: 'message', result: await nextMessagePromise }
```

当用户触发后台化时，系统需要：
1. 停止前台 summarization
2. 关闭前台迭代器（释放 MCP 连接等资源）
3. 用已有的 `agentMessages` 初始化新的 progress tracker
4. 以异步模式重新启动 `runAgent()`
5. 立即返回 `async_launched` 给父级

这是一个完整的"热迁移"过程，从同步阻塞切换到后台独立运行，且不丢失已经产生的消息。

## 6. Fork 子 Agent

Fork 是一种特殊的子 Agent 模式，在 `FORK_SUBAGENT` Feature Gate 开启时生效。与普通 Agent 的关键区别：

| 维度 | 普通 Agent | Fork Agent |
|------|-----------|------------|
| System Prompt | Agent 自己的 prompt | 继承父级完整 system prompt |
| 工具池 | 独立组装（`assembleToolPool`） | 继承父级完整工具池 |
| 上下文 | 仅收到 user message | 获得父级完整对话历史 |
| 权限模式 | Agent 定义决定 | `bubble`（冒泡到父级终端） |
| 模型 | 可覆盖 | `inherit`（继承父级） |
| 执行方式 | 可同步/异步 | 强制异步 |

```typescript
// src/tools/AgentTool/forkSubagent.ts
export const FORK_AGENT = {
  agentType: FORK_SUBAGENT_TYPE,  // 'fork'
  tools: ['*'],
  maxTurns: 200,
  model: 'inherit',
  permissionMode: 'bubble',
  source: 'built-in',
  baseDir: 'built-in',
  getSystemPrompt: () => '',  // 不使用，Fork 路径传递父级 system prompt
} satisfies BuiltInAgentDefinition
```

Fork 的核心目的是**最大化 prompt cache 命中率**。子 Agent 的 API 请求前缀与父级完全一致（相同的 system prompt + 相同的 tool definitions），确保 Anthropic API 的 prompt cache 机制可以复用。

防止递归 Fork 的双重检查机制：

```typescript
// 主检查：querySource（抗 compaction）
if (toolUseContext.options.querySource === `agent:builtin:${FORK_AGENT.agentType}`) {
  throw new Error('Fork is not available inside a forked worker.')
}
// 回退检查：扫描消息中的 fork 标记
if (isInForkChild(toolUseContext.messages)) {
  throw new Error('Fork is not available inside a forked worker.')
}
```

## 7. Worktree 隔离

当 `isolation: 'worktree'` 时，AgentTool 会为子 Agent 创建一个独立的 git worktree：

```typescript
if (effectiveIsolation === 'worktree') {
  const slug = `agent-${earlyAgentId.slice(0, 8)}`
  worktreeInfo = await createAgentWorktree(slug)
}
```

Agent 的所有文件操作都在 worktree 目录下进行（通过 `runWithCwdOverride`），与主仓库的工作区完全隔离。Agent 完成后，系统检查 worktree 是否有变更：

```typescript
const cleanupWorktreeIfNeeded = async () => {
  if (!worktreeInfo) return {}
  const { worktreePath, worktreeBranch, headCommit, gitRoot, hookBased } = worktreeInfo
  worktreeInfo = null  // 幂等保护

  if (hookBased) {
    // Hook-based worktree 始终保留
    return { worktreePath }
  }

  if (headCommit) {
    const changed = await hasWorktreeChanges(worktreePath, headCommit)
    if (!changed) {
      // 无变更 -> 删除 worktree
      await removeAgentWorktree(worktreePath, worktreeBranch, gitRoot)
      return {}
    }
  }

  // 有变更 -> 保留 worktree
  return { worktreePath, worktreeBranch }
}
```

## 8. 工具池组装

子 Agent 的工具池独立于父级组装：

```typescript
const workerPermissionContext = {
  ...appState.toolPermissionContext,
  mode: selectedAgent.permissionMode ?? 'acceptEdits'
}
const workerTools = assembleToolPool(workerPermissionContext, appState.mcp.tools)
```

`constants.ts` 中定义了三级工具限制：

```typescript
// 所有 Agent 禁用的工具
export const ALL_AGENT_DISALLOWED_TOOLS = new Set([
  TASK_OUTPUT_TOOL_NAME,
  EXIT_PLAN_MODE_V2_TOOL_NAME,
  ENTER_PLAN_MODE_TOOL_NAME,
  ASK_USER_QUESTION_TOOL_NAME,
  TASK_STOP_TOOL_NAME,
  // Agent 工具仅在 ant 用户中允许嵌套
  ...(process.env.USER_TYPE === 'ant' ? [] : [AGENT_TOOL_NAME]),
])

// 异步 Agent 可用工具白名单
export const ASYNC_AGENT_ALLOWED_TOOLS = new Set([
  FILE_READ_TOOL_NAME, WEB_SEARCH_TOOL_NAME, TODO_WRITE_TOOL_NAME,
  GREP_TOOL_NAME, WEB_FETCH_TOOL_NAME, GLOB_TOOL_NAME,
  ...SHELL_TOOL_NAMES, FILE_EDIT_TOOL_NAME, FILE_WRITE_TOOL_NAME,
  NOTEBOOK_EDIT_TOOL_NAME, SKILL_TOOL_NAME, SYNTHETIC_OUTPUT_TOOL_NAME,
  TOOL_SEARCH_TOOL_NAME, ENTER_WORKTREE_TOOL_NAME, EXIT_WORKTREE_TOOL_NAME,
])
```

> **设计洞察 3**: 递归嵌套的显式控制。`AGENT_TOOL_NAME` 是否出现在 `ALL_AGENT_DISALLOWED_TOOLS` 中取决于 `process.env.USER_TYPE`。对于内部用户，Agent 可以嵌套调用 Agent（形成 Agent 树），这是 Coordinator 模式和 Swarm 模式的基础。而对于外部用户，嵌套被禁止以防止资源失控。这种"同一代码，不同行为"的模式在整个 Claude Code 中反复出现，且始终通过编译期 DCE 而非运行时分支实现。

## 9. 进度追踪与事件传播

AgentTool 维护一个细粒度的进度追踪系统，用于 VS Code 面板和 SDK 消费者：

```typescript
// 同步 Agent 的进度追踪
const syncTracker = createProgressTracker()
const syncResolveActivity = createActivityDescriptionResolver(
  toolUseContext.options.tools
)

// 每收到一条消息，更新追踪器
updateProgressFromMessage(syncTracker, message, syncResolveActivity,
  toolUseContext.options.tools)

// 发射 task_progress 事件
if (lastToolName) {
  emitTaskProgress(syncTracker, foregroundTaskId, toolUseContext.toolUseId,
    description, agentStartTime, lastToolName)
}
```

子 Agent 的 Bash 进度事件会被转发到父级：

```typescript
// 转发 bash_progress 事件
if (message.type === 'progress'
    && (message.data.type === 'bash_progress'
        || message.data.type === 'powershell_progress')
    && onProgress) {
  onProgress({
    toolUseID: message.toolUseID,
    data: message.data
  })
}
```

## 10. 错误处理与优雅降级

AgentTool 的错误处理策略体现了"尽量返回部分结果"的原则：

```typescript
// 同步 Agent 循环中的错误恢复
if (syncAgentError) {
  const hasAssistantMessages = agentMessages.some(
    msg => msg.type === 'assistant'
  )
  if (!hasAssistantMessages) {
    throw syncAgentError  // 无消息 -> 重新抛出
  }
  // 有部分消息 -> 尝试 finalize 并返回
  logForDebugging(
    `Sync agent recovering from error with ${agentMessages.length} messages`
  )
}
```

对于被 abort 的 Agent，AgentTool 有三层检测：

1. 捕获 `AbortError` 并记录终止原因
2. 检查最后一条消息是否为 synthetic message（合成消息表示被中断）
3. 在 finally 块中清理所有资源（background hint UI、summarization、foreground task 注册、worktree）

---

[上一篇: 5.x 命令系统](../c05-commands/README.md) | [下一篇: 6.2 Team 和 Swarm 模式](62-team-and-swarm.md) | [本章目录](README.md)
