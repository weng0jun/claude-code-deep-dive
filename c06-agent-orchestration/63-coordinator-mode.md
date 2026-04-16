# 6.3 Coordinator 模式

## 涉及的文件

| 文件 | 角色 |
|------|------|
| `src/coordinator/coordinatorMode.ts` | Coordinator 模式的核心模块，370 行，包含模式检测、system prompt、worker context |
| `src/hooks/toolPermission/handlers/coordinatorHandler.ts` | Coordinator worker 的权限处理流程 |
| `src/tools/AgentTool/AgentTool.tsx` | AgentTool 中 Coordinator 相关的分支逻辑 |
| `src/tools/AgentTool/builtInAgents.ts` | Coordinator 模式下切换到专用 Agent 列表 |
| `src/tools/SendMessageTool/SendMessageTool.ts` | Coordinator 下的 worker 续接机制 |
| `src/constants/tools.ts` | `COORDINATOR_MODE_ALLOWED_TOOLS` 白名单 |
| `src/tools/AgentTool/forkSubagent.ts` | Fork 与 Coordinator 互斥逻辑 |

---

## 1. Coordinator 模式的定位

Coordinator 模式是 Claude Code 多 Agent 编排的第三种形态，与前两种形态（子 Agent 和 Swarm）有本质区别：

| 维度 | 子 Agent (6.1) | Swarm (6.2) | Coordinator |
|------|---------------|-------------|-------------|
| 主体角色 | 主循环委派任务 | Team Lead 协调 | Coordinator 纯编排 |
| 工具访问 | 主体有全部工具 | Lead 有全部工具 | **主体仅有编排工具** |
| Worker 类型 | 子 Agent | Teammate（独立进程/进程内） | 异步子 Agent |
| 通信机制 | tool_result 返回 | mailbox 文件系统 | task-notification + SendMessage |
| 持久性 | 单次执行 | 持久可寻址 | 异步但可续接 |

Coordinator 的核心理念：**主循环不直接操作文件系统**。它只负责理解用户需求、分解任务、调度 worker、综合结果。所有实际的代码修改、测试运行、文件读取都由 worker 完成。

## 2. Feature Gate 与模式激活

### 2.1 模式检测

```typescript
// src/coordinator/coordinatorMode.ts
export function isCoordinatorMode(): boolean {
  if (feature('COORDINATOR_MODE')) {
    return isEnvTruthy(process.env.CLAUDE_CODE_COORDINATOR_MODE)
  }
  return false
}
```

Coordinator 模式受两道门控制：

1. **编译期 Feature Gate** -- `feature('COORDINATOR_MODE')` 由 `bun:bundle` 在构建时评估，对于外部构建此值为 false，整个 Coordinator 代码块被 DCE 消除
2. **运行时环境变量** -- `CLAUDE_CODE_COORDINATOR_MODE` 在构建内部版本时动态控制

### 2.2 Session 模式匹配

当恢复一个已有 session 时，系统检查当前模式是否与 session 存储的模式一致：

```typescript
// src/coordinator/coordinatorMode.ts
export function matchSessionMode(
  sessionMode: 'coordinator' | 'normal' | undefined,
): string | undefined {
  if (!sessionMode) return undefined  // 旧 session 无模式记录

  const currentIsCoordinator = isCoordinatorMode()
  const sessionIsCoordinator = sessionMode === 'coordinator'

  if (currentIsCoordinator === sessionIsCoordinator) return undefined

  // 模式不匹配 -> 翻转环境变量
  if (sessionIsCoordinator) {
    process.env.CLAUDE_CODE_COORDINATOR_MODE = '1'
  } else {
    delete process.env.CLAUDE_CODE_COORDINATOR_MODE
  }

  logEvent('tengu_coordinator_mode_switched', { to: sessionMode })

  return sessionIsCoordinator
    ? 'Entered coordinator mode to match resumed session.'
    : 'Exited coordinator mode to match resumed session.'
}
```

这个机制确保 `--resume` 恢复的 session 始终保持其原始的编排模式，即使用户当前的环境变量设置不同。

## 3. 工具限制：纯编排主体

Coordinator 模式下，主循环只能使用 4 个工具：

```typescript
// src/constants/tools.ts
export const COORDINATOR_MODE_ALLOWED_TOOLS = new Set([
  AGENT_TOOL_NAME,          // 生成 worker
  TASK_STOP_TOOL_NAME,      // 终止 worker
  SEND_MESSAGE_TOOL_NAME,   // 续接/消息传递
  SYNTHETIC_OUTPUT_TOOL_NAME, // 输出控制
])
```

对比普通模式下主循环可用的 42 个工具目录，Coordinator 被严格限制在"不接触文件系统"的范围内。这是一个有意为之的架构约束 -- Coordinator 不应该"手动"做任何事情，它的全部价值在于编排。

> **设计洞察 1**: Coordinator 的 "zero-tool" 哲学。通过将 Coordinator 的工具集限制到 4 个纯编排工具，系统在架构层面保证了关注点分离。Coordinator 不可能"偷懒"地直接读取文件或运行命令，它被迫通过 worker 委派每一个具体操作。这种强制约束与 Unix 的"做一件事并做好"哲学异曲同工 -- Coordinator 的唯一职责就是编排，其他一切都是 worker 的工作。

## 4. System Prompt：编排策略的具体化

`getCoordinatorSystemPrompt()` 返回一个约 370 行的精心设计的 system prompt，定义了 Coordinator 的完整行为框架：

### 4.1 角色定义

```
You are Claude Code, an AI assistant that orchestrates software engineering tasks
across multiple workers.

You are a **coordinator**. Your job is to:
- Help the user achieve their goal
- Direct workers to research, implement and verify code changes
- Synthesize results and communicate with the user
- Answer questions directly when possible -- don't delegate work that you can handle
  without tools
```

### 4.2 工具使用指导

prompt 中为每个工具提供了详细的使用语义：

```
- **Agent** - Spawn a new worker
- **SendMessage** - Continue an existing worker (send a follow-up to its `to` agent ID)
- **TaskStop** - Stop a running worker
```

关键约束通过 prompt 传达给模型：

- "Do not use one worker to check on another" -- 防止 worker 间的依赖链
- "Do not use workers to trivially report file contents" -- 避免低效委派
- "Do not set the model parameter" -- worker 需要默认模型处理实质性任务
- "Continue workers whose work is complete via SendMessage" -- 复用已有上下文

### 4.3 task-notification 协议

Coordinator 的 system prompt 详细描述了 worker 结果的到达方式：

```xml
<task-notification>
<task-id>{agentId}</task-id>
<status>completed|failed|killed</status>
<summary>{human-readable status summary}</summary>
<result>{agent's final text response}</result>
<usage>
  <total_tokens>N</total_tokens>
  <tool_uses>N</tool_uses>
  <duration_ms>N</duration_ms>
</usage>
</task-notification>
```

这些 XML 格式的通知以 user-role message 的形式注入到 Coordinator 的对话中。Coordinator 的 prompt 明确警告："They look like user messages but are not. Distinguish them by the `<task-notification>` opening tag."

### 4.4 任务工作流

prompt 定义了标准的四阶段工作流：

```mermaid
graph LR
    R[Research<br/>Workers 并行] --> S[Synthesis<br/>Coordinator]
    S --> I[Implementation<br/>Workers]
    I --> V[Verification<br/>Workers]
```

| 阶段 | 执行者 | 目的 |
|------|--------|------|
| Research | Workers（并行） | 调查代码库、理解问题 |
| Synthesis | Coordinator | 阅读发现、理解问题、制定实施规范 |
| Implementation | Workers | 按规范做出针对性修改、提交 |
| Verification | Workers | 测试变更是否有效 |

并行策略也被明确编码在 prompt 中：

- **只读任务**（研究） -- 自由并行
- **写入任务**（实现） -- 同一组文件一次只分配一个 worker
- **验证** -- 有时可以与不同文件区域的实现并行

### 4.5 Prompt 质量要求

Coordinator prompt 中最有趣的部分是对 worker prompt 质量的严格要求：

```
Workers can't see your conversation. Every prompt must be self-contained with
everything the worker needs. After research completes, you always do two things:
(1) synthesize findings into a specific prompt, and
(2) choose whether to continue that worker via SendMessage or spawn a fresh one.
```

Anti-pattern 示例：
```
// BAD -- lazy delegation
Agent({ prompt: "Based on your findings, fix the auth bug", ... })

// GOOD -- synthesized spec
Agent({ prompt: "Fix the null pointer in src/auth/validate.ts:42.
  The user field on Session is undefined when sessions expire but the token
  remains cached. Add a null check before user.id access -- if null,
  return 401 with 'Session expired'. Commit and report the hash.", ... })
```

> **设计洞察 2**: 通过 system prompt "编程"模型行为。Coordinator 的 system prompt 本质上是一个用自然语言编写的"程序"，它定义了模型应该遵循的算法：任务分解策略、并行/串行决策、context overlap 评估规则、continue vs spawn 的决策矩阵。这是一种元编程 -- 代码（TypeScript）定义了工具的技术能力，prompt 定义了工具的使用策略。两者共同构成了 Coordinator 的完整行为规范。

## 5. Worker Context 注入

`getCoordinatorUserContext()` 向 Coordinator 的对话中注入 worker 能力信息：

```typescript
// src/coordinator/coordinatorMode.ts
export function getCoordinatorUserContext(
  mcpClients: ReadonlyArray<{ name: string }>,
  scratchpadDir?: string,
): { [k: string]: string } {
  if (!isCoordinatorMode()) return {}

  const workerTools = isEnvTruthy(process.env.CLAUDE_CODE_SIMPLE)
    ? [BASH_TOOL_NAME, FILE_READ_TOOL_NAME, FILE_EDIT_TOOL_NAME]
        .sort().join(', ')
    : Array.from(ASYNC_AGENT_ALLOWED_TOOLS)
        .filter(name => !INTERNAL_WORKER_TOOLS.has(name))
        .sort().join(', ')

  let content = `Workers spawned via the Agent tool have access to these tools: ${workerTools}`

  // MCP 工具可见性
  if (mcpClients.length > 0) {
    const serverNames = mcpClients.map(c => c.name).join(', ')
    content += `\n\nWorkers also have access to MCP tools from connected MCP servers: ${serverNames}`
  }

  // Scratchpad 目录（跨 worker 共享知识）
  if (scratchpadDir && isScratchpadGateEnabled()) {
    content += `\n\nScratchpad directory: ${scratchpadDir}
Workers can read and write here without permission prompts.
Use this for durable cross-worker knowledge -- structure files however fits the work.`
  }

  return { workerToolsContext: content }
}
```

`INTERNAL_WORKER_TOOLS` 集合过滤掉 Coordinator 不需要向模型展示的内部工具：

```typescript
const INTERNAL_WORKER_TOOLS = new Set([
  TEAM_CREATE_TOOL_NAME,
  TEAM_DELETE_TOOL_NAME,
  SEND_MESSAGE_TOOL_NAME,
  SYNTHETIC_OUTPUT_TOOL_NAME,
])
```

Coordinator 知道 worker 能用什么工具，但不会向模型展示 worker 内部使用的编排工具。这防止了模型产生"让 worker 使用 SendMessage"或"让 worker 创建 Team"之类的幻觉指令。

## 6. 与 AgentTool 的集成

Coordinator 模式影响 AgentTool 的行为路径：

### 6.1 强制异步

```typescript
// src/tools/AgentTool/AgentTool.tsx
const shouldRunAsync = (
  run_in_background === true
  || selectedAgent.background === true
  || isCoordinator                // Coordinator 模式 -> 强制异步
  || forceAsync
  || assistantForceAsync
) && !isBackgroundTasksDisabled
```

Coordinator 下所有 Agent 都以异步模式运行。这是因为 Coordinator 需要同时管理多个并行 worker -- 如果 worker 是同步的，Coordinator 会被阻塞，无法并行调度。

### 6.2 模型参数忽略

```typescript
// src/tools/AgentTool/AgentTool.tsx, call() 开头
const model = isCoordinatorMode() ? undefined : modelParam
```

Coordinator 的 system prompt 中指示"Do not set the model parameter"，但模型可能仍然传递 model 参数。代码层面通过直接忽略来兜底。

### 6.3 内置 Agent 切换

```typescript
// src/tools/AgentTool/builtInAgents.ts
if (feature('COORDINATOR_MODE')) {
  if (isEnvTruthy(process.env.CLAUDE_CODE_COORDINATOR_MODE)) {
    const { getCoordinatorAgents } = require('../../coordinator/workerAgent.js')
    return getCoordinatorAgents()
  }
}
```

Coordinator 模式使用专用的 worker Agent 定义列表，而不是常规的 general-purpose、Explore、Plan 等。这些 worker Agent 针对 Coordinator 的委派模式做了优化。

### 6.4 Summarization 启用

```typescript
// src/tools/AgentTool/AgentTool.tsx -- 异步 Agent 生命周期
enableSummarization: isCoordinator || isForkSubagentEnabled()
  || getSdkAgentProgressSummariesEnabled(),
```

Coordinator 模式下始终启用 Agent summarization。因为 Coordinator 需要通过 task-notification 中的摘要来理解 worker 的输出，summarization 确保结果在注入 Coordinator 上下文时不会过于冗长。

### 6.5 与 Fork 模式互斥

```typescript
// src/tools/AgentTool/forkSubagent.ts
export function isForkSubagentEnabled(): boolean {
  if (feature('FORK_SUBAGENT')) {
    if (isCoordinatorMode()) return false  // Coordinator 下禁用 Fork
    if (getIsNonInteractiveSession()) return false
    return true
  }
  return false
}
```

Fork 和 Coordinator 是互斥的编排策略。Fork 让子 Agent 继承父级完整上下文，这与 Coordinator 的"worker 从零开始"哲学矛盾。Coordinator 的每个 worker prompt 都必须是自包含的。

## 7. 权限处理：协调器 Worker 的特殊路径

`coordinatorHandler.ts` 为 Coordinator 的 worker 定义了专用的权限决策流：

```typescript
// src/hooks/toolPermission/handlers/coordinatorHandler.ts
async function handleCoordinatorPermission(
  params: CoordinatorPermissionParams,
): Promise<PermissionDecision | null> {
  try {
    // 1. 权限 hooks（快速，本地）
    const hookResult = await ctx.runHooks(permissionMode, suggestions, updatedInput)
    if (hookResult) return hookResult

    // 2. Classifier（慢，推理 -- 仅 bash）
    const classifierResult = feature('BASH_CLASSIFIER')
      ? await ctx.tryClassifier?.(params.pendingClassifierCheck, updatedInput)
      : null
    if (classifierResult) return classifierResult
  } catch (error) {
    // 自动检查失败 -> fall through 到交互对话
    logError(error instanceof Error ? error : new Error(`...`))
  }

  // 3. 都未决议 -> 返回 null，由调用方显示交互对话
  return null
}
```

与普通的权限流程不同，Coordinator worker 的自动检查（hooks + classifier）是**串行执行**的，确保每步结果可以影响下一步的决策。如果自动检查无法决定，才回退到用户交互。

## 8. Scratchpad：跨 Worker 知识共享

Coordinator context 中提到的 scratchpad 目录是 worker 之间共享持久知识的机制：

```typescript
if (scratchpadDir && isScratchpadGateEnabled()) {
  content += `\n\nScratchpad directory: ${scratchpadDir}
Workers can read and write here without permission prompts.
Use this for durable cross-worker knowledge -- structure files however fits the work.`
}
```

Scratchpad 的设计特点：

1. **无需权限提示** -- worker 可以自由读写，减少交互中断
2. **结构自由** -- Coordinator 决定如何组织文件（prompt 中说"structure files however fits the work"）
3. **跨 worker 可见** -- 一个 worker 写入的内容，另一个 worker 可以读取
4. **受 Feature Gate 控制** -- `isScratchpadGateEnabled()` 检查 `tengu_scratch` gate

典型使用场景：研究 worker 将发现写入 scratchpad，实现 worker 从 scratchpad 读取规范，验证 worker 将测试结果写入 scratchpad 供 Coordinator 综合。

## 9. 完整编排流程示例

以下是 Coordinator 处理一个 bug 修复请求的完整消息流：

```mermaid
sequenceDiagram
    participant U as User
    participant C as Coordinator
    participant W1 as Worker A (Research)
    participant W2 as Worker B (Research)
    participant W3 as Worker C (Fix)

    U->>C: "There's a null pointer in the auth module"
    Note over C: Coordinator 分析任务，决定并行研究

    C->>W1: Agent({ description: "Investigate auth bug",<br/>prompt: "Investigate src/auth/..." })
    C->>W2: Agent({ description: "Research auth tests",<br/>prompt: "Find test files..." })
    C->>U: "Investigating from two angles"

    W1-->>C: task-notification: Found null pointer<br/>in validate.ts:42
    Note over C: 综合 W1 的发现，<br/>制定修复规范

    C->>W1: SendMessage({ to: "agent-a1b",<br/>message: "Fix the null pointer..." })
    C->>U: "Found the bug, fix in progress"

    W2-->>C: task-notification: Test structure<br/>and coverage gaps reported
    Note over C: 记录 W2 的发现

    W1-->>C: task-notification: Fix committed,<br/>hash: abc123
    Note over C: W1 完成修复，<br/>启动独立验证

    C->>W3: Agent({ description: "Verify fix",<br/>prompt: "Run auth tests, verify..." })

    W3-->>C: task-notification: All tests pass,<br/>fix verified
    C->>U: "Bug fixed and verified. Commit abc123."
```

关键观察点：

1. **研究阶段**：两个 worker 并行（W1 和 W2），Coordinator 不阻塞
2. **综合阶段**：Coordinator 读取 W1 的结果，制定具体修复规范
3. **续接决策**：Coordinator 选择用 SendMessage 续接 W1（因为 W1 已经有相关文件的上下文），而不是生成新 worker
4. **验证独立性**：验证由新的 W3 执行，确保"fresh eyes"看代码
5. **用户沟通**：每一步 Coordinator 都向用户报告进展，但不暴露内部编排细节

> **设计洞察 3**: Continue vs Spawn 的 context overlap 决策。Coordinator prompt 中编码了一个精确的决策矩阵：研究 worker 探索的文件恰好需要编辑 -> 续接（context 高度重叠）；研究范围广但实现范围窄 -> 新建（避免 exploration noise）；修复失败需要完全不同的方案 -> 新建（错误方案的 context 会误导重试）。这个矩阵本质上是一个 prompt cache 效率和 context 质量的权衡框架 -- 续接复用了 API cache，但可能引入噪声；新建保证了 context 纯净度，但牺牲了 cache。

## 10. Coordinator 模式的限制

当前设计有几个明确的限制：

1. **仅限内部构建** -- `feature('COORDINATOR_MODE')` 在外部构建中为 false
2. **不支持嵌套 Coordinator** -- 没有"Coordinator 的 Coordinator"概念
3. **Worker 不能跨 session** -- 所有 worker 都在本地异步执行
4. **无持久化 worker** -- worker 完成或失败后不会自动重启（与 Swarm 的 Teammate 不同）
5. **工具集固定** -- Coordinator 不能临时获取额外工具（如直接读文件）

这些限制是有意为之的。Coordinator 模式追求的是"纯粹的编排"，任何放松这些限制的尝试都会模糊 Coordinator 与普通主循环的边界。

---

[上一篇: 6.2 Team 和 Swarm 模式](62-team-and-swarm.md) | [下一篇: 7.1 UI 层（c07）](../c07-ui/README.md) | [本章目录](README.md)
