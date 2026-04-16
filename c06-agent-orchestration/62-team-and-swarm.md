# 6.2 Team 和 Swarm 模式

## 涉及的文件

| 文件 | 角色 |
|------|------|
| `src/tools/TeamCreateTool/TeamCreateTool.ts` | 创建 Team 的工具，初始化 team file 和 task list |
| `src/tools/TeamDeleteTool/TeamDeleteTool.ts` | 解散 Team 的工具，清理目录和状态 |
| `src/tools/shared/spawnMultiAgent.ts` | 1094 行的 Teammate 生成引擎，支持三种后端 |
| `src/tools/SendMessageTool/SendMessageTool.ts` | Agent 间消息传递工具，支持直发、广播、结构化协议 |
| `src/utils/agentSwarmsEnabled.ts` | Swarm 功能的统一 Feature Gate |
| `src/utils/swarm/backends/registry.ts` | 后端检测与注册中心（Tmux/iTerm2/InProcess） |
| `src/utils/swarm/backends/TmuxBackend.ts` | Tmux 后端实现 |
| `src/utils/swarm/backends/ITermBackend.ts` | iTerm2 后端实现 |
| `src/utils/swarm/backends/InProcessBackend.ts` | 进程内后端实现 |
| `src/utils/swarm/teamHelpers.ts` | Team 文件读写、目录管理工具函数 |
| `src/utils/swarm/inProcessRunner.ts` | 进程内 Teammate 执行循环 |
| `src/utils/swarm/spawnInProcess.ts` | 进程内 Teammate 生成配置 |
| `src/utils/swarm/teammateLayoutManager.ts` | Tmux/iTerm2 窗格布局管理 |
| `src/utils/swarm/constants.ts` | Swarm 系统常量 |
| `src/utils/teammate.ts` | Teammate 身份检测工具函数 |
| `src/utils/teammateMailbox.ts` | 基于文件的 mailbox 通信机制 |

---

## 1. Swarm 模式总览

Claude Code 的 Swarm（Agent Teams）模式允许一个 Team Lead 创建并协调多个 Teammate，每个 Teammate 是一个独立的 Claude Code 实例。这与 6.1 中描述的单个子 Agent 不同 -- Swarm 中的 Teammate 是持久化的、可寻址的，它们通过 mailbox 通信，各自维护独立的推理循环。

```mermaid
graph TD
    User[User] --> Lead[Team Lead]
    Lead -->|TeamCreate| TF[Team File<br/>team-name.json]
    Lead -->|Agent tool + name| T1[Teammate A<br/>tmux pane / in-process]
    Lead -->|Agent tool + name| T2[Teammate B<br/>tmux pane / in-process]
    Lead -->|Agent tool + name| T3[Teammate C<br/>tmux pane / in-process]
    T1 -.->|SendMessage| Lead
    T2 -.->|SendMessage| Lead
    T3 -.->|SendMessage| Lead
    T1 -.->|SendMessage| T2
    Lead -->|TeamDelete| Cleanup[清理目录<br/>解散团队]

    style TF fill:#e8e8e8,stroke:#666
    style Cleanup fill:#f0e0e0,stroke:#c66
```

## 2. Feature Gate 与启用条件

Swarm 功能受 `isAgentSwarmsEnabled()` 统一控制：

```typescript
// src/utils/agentSwarmsEnabled.ts
export function isAgentSwarmsEnabled(): boolean {
  // 内部用户：始终启用
  if (process.env.USER_TYPE === 'ant') {
    return true
  }

  // 外部用户：需要主动 opt-in + killswitch 未关闭
  if (!isEnvTruthy(process.env.CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS)
      && !isAgentTeamsFlagSet()) {
    return false
  }

  // GrowthBook killswitch -- 默认 true，可远程关闭
  if (!getFeatureValue_CACHED_MAY_BE_STALE('tengu_amber_flint', true)) {
    return false
  }

  return true
}
```

三道门的设计意图：

1. **用户类型检查** -- 内部用户直接通过，无需任何配置
2. **Opt-in 机制** -- 外部用户必须通过环境变量或 CLI flag 显式启用
3. **远程 Killswitch** -- 即使用户启用了，Anthropic 也可以通过 GrowthBook 远程禁用

TeamCreateTool、TeamDeleteTool、SendMessageTool 的 `isEnabled()` 方法都直接调用这个函数：

```typescript
isEnabled() {
  return isAgentSwarmsEnabled()
}
```

## 3. Team 的生命周期

### 3.1 创建 Team

`TeamCreateTool.call()` 执行以下步骤：

```typescript
// src/tools/TeamCreateTool/TeamCreateTool.ts
async call(input, context) {
  // 1. 限制：一个 Leader 只能管理一个 Team
  if (existingTeam) {
    throw new Error(`Already leading team "${existingTeam}".`)
  }

  // 2. 名称冲突处理：自动生成唯一名称
  const finalTeamName = generateUniqueTeamName(team_name)

  // 3. 生成 Team Lead 的确定性 ID
  const leadAgentId = formatAgentId(TEAM_LEAD_NAME, finalTeamName)

  // 4. 写入 Team File（JSON）
  const teamFile: TeamFile = {
    name: finalTeamName,
    description: _description,
    createdAt: Date.now(),
    leadAgentId,
    leadSessionId: getSessionId(),
    members: [{ agentId: leadAgentId, name: TEAM_LEAD_NAME, ... }],
  }
  await writeTeamFileAsync(finalTeamName, teamFile)

  // 5. 注册 session 清理钩子（防止残留）
  registerTeamForSessionCleanup(finalTeamName)

  // 6. 重置任务列表目录
  await resetTaskList(taskListId)
  await ensureTasksDir(taskListId)

  // 7. 更新 AppState
  setAppState(prev => ({
    ...prev,
    teamContext: {
      teamName: finalTeamName,
      teamFilePath, leadAgentId,
      teammates: { [leadAgentId]: { name: TEAM_LEAD_NAME, ... } },
    },
  }))
}
```

Team File 的结构：

```typescript
type TeamFile = {
  name: string
  description?: string
  createdAt: number
  leadAgentId: string
  leadSessionId: string          // 用于 Team 发现
  members: TeamMember[]          // 扁平成员列表
}

type TeamMember = {
  agentId: string                // 确定性 ID：name@teamName
  name: string
  agentType?: string
  model?: string
  prompt?: string
  color?: string
  planModeRequired?: boolean
  joinedAt: number
  tmuxPaneId: string
  cwd: string
  subscriptions: string[]
  backendType?: BackendType      // 'tmux' | 'iterm2' | 'in-process'
  isActive?: boolean             // false 表示空闲/已完成
}
```

> **设计洞察 1**: Team 的扁平成员模型。`TeamFile.members` 是一个扁平数组而非树形结构。代码中明确禁止 Teammate 嵌套生成 Teammate：`if (isTeammate() && teamName && name) { throw new Error('Teammates cannot spawn other teammates -- the team roster is flat.') }`。这个限制是有意为之的 -- Teammate 只能生成普通子 Agent（omit `name` 参数），而不能注册新的可寻址 Teammate。扁平模型简化了消息路由和生命周期管理。

### 3.2 解散 Team

`TeamDeleteTool` 在清理前执行安全检查：

```typescript
// src/tools/TeamDeleteTool/TeamDeleteTool.ts
async call(_input, context) {
  if (teamName) {
    const teamFile = readTeamFile(teamName)
    if (teamFile) {
      const nonLeadMembers = teamFile.members.filter(
        m => m.name !== TEAM_LEAD_NAME
      )
      const activeMembers = nonLeadMembers.filter(m => m.isActive !== false)

      if (activeMembers.length > 0) {
        return {
          data: {
            success: false,
            message: `Cannot cleanup team with ${activeMembers.length} active member(s): ${memberNames}. Use requestShutdown to gracefully terminate teammates first.`,
          },
        }
      }
    }

    await cleanupTeamDirectories(teamName)
    unregisterTeamForSessionCleanup(teamName)
    clearTeammateColors()
    clearLeaderTeamName()
  }

  setAppState(prev => ({
    ...prev,
    teamContext: undefined,
    inbox: { messages: [] },
  }))
}
```

解散流程的关键约束：**不能在有活跃 Teammate 的情况下解散 Team**。Lead 必须先通过 `requestShutdown` 结构化消息请求 Teammate 优雅退出，等待所有 Teammate 标记为 `isActive: false` 后才能执行清理。

## 4. Teammate 生成的三种后端

### 4.1 后端检测注册中心

`registry.ts` 实现了一个缓存式的后端检测系统。检测结果在进程生命周期内固定不变：

```mermaid
flowchart TD
    Start[detectAndGetBackend]
    Start --> Cache{cached?}
    Cache -->|Yes| ReturnCached[返回缓存结果]
    Cache -->|No| Tmux1{在 tmux 内?}
    Tmux1 -->|Yes| UseTmux[使用 TmuxBackend<br/>isNative=true]
    Tmux1 -->|No| ITerm{在 iTerm2 内?}
    ITerm -->|Yes| It2{it2 CLI 可用?}
    It2 -->|Yes| UseITerm[使用 ITermBackend<br/>isNative=true]
    It2 -->|No| TmuxFB{tmux 可用?}
    TmuxFB -->|Yes| UseTmuxFB[使用 TmuxBackend<br/>needsIt2Setup=true]
    TmuxFB -->|No| Error1[Error: 安装 it2]
    ITerm -->|No| Tmux2{tmux 可用?}
    Tmux2 -->|Yes| UseTmuxExt[使用 TmuxBackend<br/>isNative=false]
    Tmux2 -->|No| Error2[Error: 安装 tmux]
```

检测优先级：

1. **在 tmux 内** -- 始终使用 tmux（即使在 iTerm2 中运行 tmux）
2. **在 iTerm2 内且 it2 CLI 可用** -- 使用原生 iTerm2 分割面板
3. **在 iTerm2 内但无 it2** -- 回退到 tmux（提示安装 it2）
4. **外部环境且 tmux 可用** -- 创建外部 tmux session
5. **都不可用** -- 抛出带有平台特定安装指引的错误

### 4.2 后端注册模式

后端类通过 `register*Backend()` 函数延迟注册，避免循环依赖：

```typescript
// src/utils/swarm/backends/registry.ts
let TmuxBackendClass: (new () => PaneBackend) | null = null
let ITermBackendClass: (new () => PaneBackend) | null = null

export function registerTmuxBackend(backendClass: new () => PaneBackend): void {
  TmuxBackendClass = backendClass
}

export function registerITermBackend(backendClass: new () => PaneBackend): void {
  ITermBackendClass = backendClass
}

// 延迟导入确保 self-registration
export async function ensureBackendsRegistered(): Promise<void> {
  if (backendsRegistered) return
  await import('./TmuxBackend.js')    // TmuxBackend.ts 内部调用 registerTmuxBackend
  await import('./ITermBackend.js')    // 内部调用 registerITermBackend
  backendsRegistered = true
}
```

### 4.3 InProcess 后端

当无法使用面板后端时，系统回退到进程内模式（In-Process）。进程内 Teammate 使用 `AsyncLocalStorage` 实现上下文隔离，在同一个 Node.js 进程中运行多个独立的推理循环：

```typescript
// src/utils/swarm/backends/registry.ts
export function isInProcessEnabled(): boolean {
  // 非交互 session (-p 模式) 强制使用进程内模式
  if (getIsNonInteractiveSession()) return true

  const mode = getTeammateMode()  // 'auto' | 'tmux' | 'in-process'

  if (mode === 'in-process') return true
  if (mode === 'tmux') return false

  // 'auto' 模式：
  if (inProcessFallbackActive) return true  // 之前已回退过
  const insideTmux = isInsideTmuxSync()
  const inITerm2 = isInITerm2()
  return !insideTmux && !inITerm2  // 无面板环境 -> 进程内
}
```

进程内 Teammate 有一个关键限制：

```typescript
// src/tools/AgentTool/AgentTool.tsx
if (isInProcessTeammate() && teamName && run_in_background === true) {
  throw new Error('In-process teammates cannot spawn background agents.')
}
```

原因是进程内 Teammate 的生命周期与 Leader 的进程绑定。如果允许它们生成后台 Agent，当 Leader 退出时，这些 Agent 会成为孤儿进程。

## 5. Teammate 生成流程

`spawnMultiAgent.ts` 的 `handleSpawn()` 是统一入口，根据后端类型分发到三个处理器：

### 5.1 面板生成（Split-pane）

```typescript
async function handleSpawnSplitPane(input, context) {
  // 1. 解析模型
  const model = resolveTeammateModel(input.model, getAppState().mainLoopModel)

  // 2. 生成唯一名称
  const uniqueName = await generateUniqueTeammateName(name, teamName)
  const sanitizedName = sanitizeAgentName(uniqueName)
  const teammateId = formatAgentId(sanitizedName, teamName)

  // 3. 检测后端，必要时显示 iTerm2 安装提示
  let detectionResult = await detectAndGetBackend()
  if (detectionResult.needsIt2Setup && context.setToolJSX) {
    // 交互式提示用户安装 it2 或使用 tmux
    const setupResult = await new Promise(resolve => {
      context.setToolJSX!({
        jsx: React.createElement(It2SetupPrompt, { onDone: resolve, ... }),
        shouldHidePromptInput: true,
      })
    })
    // ...
  }

  // 4. 分配颜色
  const teammateColor = assignTeammateColor(teammateId)

  // 5. 在 swarm view 中创建面板
  const { paneId, isFirstTeammate } = await createTeammatePaneInSwarmView(
    sanitizedName, teammateColor
  )

  // 6. 构建启动命令
  const binaryPath = getTeammateCommand()
  const teammateArgs = [
    `--agent-id ${quote([teammateId])}`,
    `--agent-name ${quote([sanitizedName])}`,
    `--team-name ${quote([teamName])}`,
    `--agent-color ${quote([teammateColor])}`,
    `--parent-session-id ${quote([getSessionId()])}`,
    plan_mode_required ? '--plan-mode-required' : '',
  ].filter(Boolean).join(' ')

  const spawnCommand = `cd ${quote([workingDir])} && env ${envStr} ${quote([binaryPath])} ${teammateArgs}${flagsStr}`

  // 7. 发送命令到面板
  await sendCommandToPane(paneId, spawnCommand, !insideTmux)

  // 8. 注册到 Team File 和 AppState
  // 9. 通过 mailbox 发送初始指令
  await writeToMailbox(sanitizedName, {
    from: TEAM_LEAD_NAME,
    text: prompt,
    timestamp: new Date().toISOString(),
  }, teamName)
}
```

Teammate 的 CLI 参数继承策略：

| 参数 | 继承规则 |
|------|----------|
| `--permission-mode` | 继承 Leader 的权限模式 |
| `--dangerously-skip-permissions` | 仅在非 plan-mode 时继承 |
| `--model` | 显式覆盖 > Agent 定义 > 默认值 |
| `--settings` | 继承 Leader 的 settings 路径 |
| `--plugin-dir` | 继承所有 inline plugin 目录 |
| `--chrome/--no-chrome` | 继承 Leader 的 Chrome flag |

### 5.2 进程内生成

进程内 Teammate 不启动新进程，而是在同一进程中创建隔离的执行上下文：

```typescript
async function handleSpawnInProcess(input, context) {
  // ... 名称/ID 生成同上 ...

  const config: InProcessSpawnConfig = {
    name: sanitizedName,
    teamName, prompt,
    color: teammateColor,
    planModeRequired: plan_mode_required ?? false,
    model,
  }

  const result = await spawnInProcessTeammate(config, context)

  // 启动 Agent 执行循环（fire-and-forget）
  if (result.taskId && result.teammateContext && result.abortController) {
    startInProcessTeammate({
      identity: { agentId: teammateId, ... },
      taskId: result.taskId,
      prompt, model, agentDefinition,
      // 关键：不传递父级的 messages，防止内存泄漏
      toolUseContext: { ...context, messages: [] },
      abortController: result.abortController,
    })
  }
}
```

> **设计洞察 2**: 进程内 Teammate 的消息传递差异。面板 Teammate 通过 mailbox 文件接收初始指令（`writeToMailbox`），因为它们是独立进程，需要文件系统作为 IPC 媒介。而进程内 Teammate 直接通过 `startInProcessTeammate()` 的 `prompt` 参数接收，不走 mailbox。代码注释明确警告：`Note: Do NOT send the prompt via mailbox for in-process teammates ... Sending via both paths would cause duplicate welcome messages.` 两种路径、两种传递机制，同一份生成代码必须正确区分。

### 5.3 自动回退机制

当 auto 模式下面板后端不可用时，系统静默回退到进程内模式：

```typescript
async function handleSpawn(input, context) {
  if (isInProcessEnabled()) {
    return handleSpawnInProcess(input, context)
  }

  try {
    await detectAndGetBackend()
  } catch (error) {
    // 仅在 auto 模式下静默回退
    if (getTeammateModeFromSnapshot() !== 'auto') {
      throw error  // 显式配置 tmux 模式时，暴露安装错误
    }
    markInProcessFallback()
    return handleSpawnInProcess(input, context)
  }

  // 后端可用，使用面板生成
  const useSplitPane = input.use_splitpane !== false
  return useSplitPane
    ? handleSpawnSplitPane(input, context)
    : handleSpawnSeparateWindow(input, context)
}
```

`markInProcessFallback()` 的设计意图：一旦回退发生，后续所有 spawn 操作直接走进程内路径（`isInProcessEnabled()` 返回 true）。这避免了每次 spawn 都重复检测然后失败的开销。

## 6. 消息传递系统

### 6.1 SendMessageTool 的路由逻辑

SendMessageTool 处理四种不同的消息路由场景：

```mermaid
flowchart TD
    Input[SendMessage input]
    Input --> TypeCheck{message 类型}
    TypeCheck -->|string| AddrCheck{to 地址}
    AddrCheck -->|bridge:| Bridge[跨 session 发送<br/>via Remote Control]
    AddrCheck -->|uds:| UDS[Unix Domain Socket]
    AddrCheck -->|*| Broadcast[广播到所有 Teammate]
    AddrCheck -->|name/id| InProcess{本地 Agent?}
    InProcess -->|running| Queue[队列等待下一轮]
    InProcess -->|stopped| Resume[自动恢复 Agent]
    InProcess -->|no task| Mailbox[写入 mailbox]
    TypeCheck -->|structured| Structured{message.type}
    Structured -->|shutdown_request| SR[发送关机请求]
    Structured -->|shutdown_response| SResp{approve?}
    SResp -->|true| Approve[执行优雅关机]
    SResp -->|false| Reject[拒绝并说明原因]
    Structured -->|plan_approval_response| PA{approve?}
    PA -->|true| PApprove[审批通过<br/>继承权限模式]
    PA -->|false| PReject[驳回计划<br/>附带反馈]
```

### 6.2 Coordinator 模式下的路由

Coordinator 模式的 SendMessage 主要路由到异步子 Agent（非 Swarm Teammate）：

```typescript
// src/tools/SendMessageTool/SendMessageTool.ts
if (typeof input.message === 'string' && input.to !== '*') {
  const appState = context.getAppState()
  // 先查 agentNameRegistry（Agent 工具注册的名称映射）
  const registered = appState.agentNameRegistry.get(input.to)
  const agentId = registered ?? toAgentId(input.to)

  if (agentId) {
    const task = appState.tasks[agentId]
    if (isLocalAgentTask(task) && !isMainSessionTask(task)) {
      if (task.status === 'running') {
        // 运行中 -> 队列消息
        queuePendingMessage(agentId, input.message, ...)
        return { data: { success: true, message: 'Message queued for delivery...' } }
      }
      // 已停止 -> 自动恢复
      const result = await resumeAgentBackground({
        agentId, prompt: input.message, ...
      })
      return { data: { success: true, message: `Agent resumed with your message...` } }
    }
  }
}
```

`agentNameRegistry` 是 AgentTool 在异步模式下注册的名称到 agentId 的映射：

```typescript
// src/tools/AgentTool/AgentTool.tsx -- 异步启动后注册名称
if (name) {
  rootSetAppState(prev => {
    const next = new Map(prev.agentNameRegistry)
    next.set(name, asAgentId(asyncAgentId))
    return { ...prev, agentNameRegistry: next }
  })
}
```

### 6.3 结构化协议消息

SendMessageTool 支持三种结构化消息类型：

```typescript
const StructuredMessage = z.discriminatedUnion('type', [
  z.object({
    type: z.literal('shutdown_request'),
    reason: z.string().optional(),
  }),
  z.object({
    type: z.literal('shutdown_response'),
    request_id: z.string(),
    approve: semanticBoolean(),
    reason: z.string().optional(),
  }),
  z.object({
    type: z.literal('plan_approval_response'),
    request_id: z.string(),
    approve: semanticBoolean(),
    feedback: z.string().optional(),
  }),
])
```

**关机协议**的完整流程：

1. Lead 发送 `shutdown_request` 到 Teammate
2. Teammate 收到后决定是否批准
3. 如果批准，Teammate 发送 `shutdown_response(approve=true)` 到 `team-lead`
4. 进程内 Teammate：通过 `abortController.abort()` 终止
5. 面板 Teammate：调用 `gracefulShutdown()` 退出进程

**计划审批协议**：

1. Teammate（在 plan mode 下）提交计划给 Lead
2. Lead 通过 `plan_approval_response(approve=true)` 审批
3. 审批时，Lead 的权限模式会被继承：`const modeToInherit = leaderMode === 'plan' ? 'default' : leaderMode`
4. 这确保审批后的 Teammate 获得足够的执行权限

### 6.4 广播机制

广播遍历 Team File 中的所有成员，跳过发送者自己：

```typescript
async function handleBroadcast(content, summary, context) {
  const teamFile = await readTeamFileAsync(teamName)
  const recipients: string[] = []

  for (const member of teamFile.members) {
    if (member.name.toLowerCase() === senderName.toLowerCase()) continue
    recipients.push(member.name)
  }

  for (const recipientName of recipients) {
    await writeToMailbox(recipientName, {
      from: senderName,
      text: content,
      summary,
      timestamp: new Date().toISOString(),
      color: senderColor,
    }, teamName)
  }
}
```

## 7. Worktree 隔离与 Swarm 的结合

Swarm 中的 Teammate 可以结合 worktree 隔离。当 Agent 定义中设置 `isolation: 'worktree'` 时，每个 Teammate 在自己的 git worktree 中工作，避免文件冲突：

```
main repo (Leader)
    |
    +-- .claude/worktrees/agent-a1b2c3d4/  (Teammate A 的 worktree)
    +-- .claude/worktrees/agent-e5f6g7h8/  (Teammate B 的 worktree)
    +-- .claude/worktrees/agent-i9j0k1l2/  (Teammate C 的 worktree)
```

Worktree 的生命周期管理（详见 6.1）确保无变更的 worktree 被自动清理。TeamDeleteTool 的 `cleanupTeamDirectories()` 会清理 Team 级别的共享目录（team file、mailbox、task list），但不直接清理 worktree -- worktree 由各个 Agent 自行管理。

> **设计洞察 3**: Team File 作为分布式协调的真相之源。Team File 是一个磁盘上的 JSON 文件，所有 Teammate（无论是面板进程还是进程内）都通过它发现彼此。Lead 进程的 `AppState.teamContext` 是内存中的快照，而 Team File 是持久化的真相。面板 Teammate 通过读取 Team File 找到其他成员的 mailbox 路径；进程内 Teammate 通过 `readTeamFileAsync()` 获取成员列表进行广播。这种"文件作为协调媒介"的设计使得面板 Teammate（独立进程）和进程内 Teammate 可以在同一个 Team 中共存。

## 8. 名称去重与 ID 生成

### 8.1 唯一名称生成

Team 名称和 Teammate 名称都有去重机制：

```typescript
// Team 名称：如果已存在则生成随机 word slug
function generateUniqueTeamName(providedName: string): string {
  if (!readTeamFile(providedName)) return providedName
  return generateWordSlug()  // 随机词组合
}

// Teammate 名称：数字后缀递增
async function generateUniqueTeammateName(baseName, teamName) {
  const existingNames = new Set(teamFile.members.map(m => m.name.toLowerCase()))
  if (!existingNames.has(baseName.toLowerCase())) return baseName

  let suffix = 2
  while (existingNames.has(`${baseName}-${suffix}`.toLowerCase())) {
    suffix++
  }
  return `${baseName}-${suffix}`  // e.g., tester-2, tester-3
}
```

### 8.2 确定性 Agent ID

Agent ID 由名称和 Team 名称确定性生成：

```typescript
const teammateId = formatAgentId(sanitizedName, teamName)
// 格式：sanitizedName@sanitized(teamName)
```

这保证了同一个 Teammate 在系统重启或 resume 后仍能被正确识别。名称经过 `sanitizeAgentName()` 处理，防止 `@` 字符出现在名称中（否则会破坏 `name@team` 格式）。

---

[上一篇: 6.1 AgentTool 深度解析](61-agent-tool.md) | [下一篇: 6.3 Coordinator 模式](63-coordinator-mode.md) | [本章目录](README.md)
