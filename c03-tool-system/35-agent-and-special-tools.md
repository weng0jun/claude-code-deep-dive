# 35 -- Agent 协作工具和特殊工具

## 涉及的文件

| 文件 | 行数 | 角色 |
|------|------|------|
| `src/tools/AgentTool/AgentTool.tsx` | ~800 | 子代理派发：同步/异步/后台/远程 |
| `src/tools/AgentTool/runAgent.ts` | ~300 | 子代理的查询循环入口 |
| `src/tools/AgentTool/loadAgentsDir.ts` | ~200 | Agent 定义加载（内建 + 自定义） |
| `src/tools/AgentTool/forkSubagent.ts` | ~300 | Fork 子代理（共享 prompt cache） |
| `src/tools/AgentTool/constants.ts` | ~30 | Agent 工具名和常量 |
| `src/tools/SendMessageTool/SendMessageTool.ts` | ~400 | 队友间消息通信 |
| `src/tools/TeamCreateTool/TeamCreateTool.ts` | ~200 | 创建多 Agent 团队 |
| `src/tools/TeamDeleteTool/TeamDeleteTool.ts` | ~100 | 删除团队 |
| `src/tools/SkillTool/SkillTool.ts` | ~500 | Skill（斜杠命令）执行 |
| `src/tools/EnterPlanModeTool/EnterPlanModeTool.ts` | ~100 | 进入计划模式 |
| `src/tools/ExitPlanModeTool/ExitPlanModeV2Tool.ts` | ~150 | 退出计划模式 |
| `src/tools/ToolSearchTool/` | ~200 | 延迟工具发现与 schema 加载 |

---

## 1. AgentTool -- 子代理派发

AgentTool 是 Claude Code 多 Agent 架构的核心，它允许主线程 Claude 派发子任务给独立的子代理执行。

### 1.1 输入 Schema

```typescript
// file: src/tools/AgentTool/AgentTool.tsx:82-101（简化）
const baseInputSchema = z.object({
  description: z.string().describe('A short (3-5 word) description of the task'),
  prompt: z.string().describe('The task for the agent to perform'),
  subagent_type: z.string().optional().describe('The type of specialized agent'),
  model: z.enum(['sonnet', 'opus', 'haiku']).optional(),
  run_in_background: z.boolean().optional(),
})

// 多 Agent 模式时追加
const multiAgentParams = z.object({
  name: z.string().optional().describe('Makes it addressable via SendMessage'),
  team_name: z.string().optional(),
  mode: permissionModeSchema().optional(),
})

// 隔离模式
isolation: z.enum(['worktree', 'remote']).optional()
cwd: z.string().optional()  // 仅 KAIROS feature 启用时可用
```

### 1.2 子代理类型体系

```mermaid
graph TD
    A["AgentTool.call()"] --> B{"subagent_type?"}
    B -->|"无 / 内建类型"| C["内建 Agent"]
    B -->|"自定义类型"| D["用户定义 Agent"]
    
    C --> C1["GENERAL_PURPOSE_AGENT<br/>通用代理"]
    C --> C2["ONE_SHOT 代理<br/>一次性执行"]
    
    D --> D1["loadAgentsDir()"]
    D1 --> D2["~/.claude/agents/"]
    D1 --> D3[".claude/agents/"]
    
    A --> E{"isolation?"}
    E -->|"worktree"| F["createAgentWorktree()"]
    E -->|"remote"| G["teleportToRemote()"]
    E -->|"无"| H["同进程执行"]
    
    A --> I{"run_in_background?"}
    I -->|true| J["异步后台执行"]
    I -->|false| K["同步前台执行"]
```

### 1.3 Agent 定义加载

`loadAgentsDir.ts` 从两个目录加载 Agent 定义：

```typescript
// file: src/tools/AgentTool/loadAgentsDir.ts（概念）
export type AgentDefinition = {
  name: string
  type: string
  description: string
  prompt: string              // Markdown 内容作为系统提示词
  model?: string              // 模型覆盖
  mcpRequirements?: string[]  // 需要的 MCP 服务器
  allowedTools?: string[]     // 工具白名单
}

// 加载路径：
// 1. ~/.claude/agents/*.md   -- 全局自定义 Agent
// 2. .claude/agents/*.md     -- 项目自定义 Agent
// 3. 内建 Agent（built-in/ 目录）
```

### 1.4 工具过滤

子代理不能使用所有工具。`filterToolsForAgent`（在 `runAgent.ts` 中实现）根据 Agent 类型应用不同的过滤规则：

```
主线程工具池
  ├── 移除 ALL_AGENT_DISALLOWED_TOOLS（所有 Agent 禁用）
  ├── 异步 Agent: 只保留 ASYNC_AGENT_ALLOWED_TOOLS
  ├── 自定义 Agent: 额外移除 CUSTOM_AGENT_DISALLOWED_TOOLS
  └── 协调器 Worker: 只保留 COORDINATOR_MODE_ALLOWED_TOOLS
```

### 1.5 执行生命周期

同步前台 Agent 的典型执行流程：

```typescript
// 简化伪代码
async function call(input, context, ...) {
  // 1. 解析 Agent 类型、查找定义
  const agentDef = findAgentDefinition(input.subagent_type)
  
  // 2. 检查权限（deny rules 可以禁止特定 Agent 类型）
  const denyRule = getDenyRuleForAgent(permCtx, agentDef)
  if (denyRule) return { error: 'denied' }
  
  // 3. 构建子代理上下文
  const agentId = createAgentId()
  const agentTools = filterToolsForAgent(tools, agentDef)
  const systemPrompt = buildEffectiveSystemPrompt(agentDef)
  
  // 4. 隔离设置（可选）
  if (input.isolation === 'worktree') {
    await createAgentWorktree(agentId)
  }
  
  // 5. 执行查询循环
  const result = await runAgent({
    agentId, prompt: input.prompt, tools: agentTools, systemPrompt, ...
  })
  
  // 6. 收集结果
  return { data: { result: result.summary, ... } }
}
```

> **设计洞察：Fork 子代理与 Prompt Cache 共享**
>
> `forkSubagent.ts` 实现了一种特殊的子代理模式：Fork 子代理复用父代理的系统提示词字节（`renderedSystemPrompt`），而不是重新生成。这确保了 API 端的 prompt cache 能够命中，因为重新调用 `getSystemPrompt()` 可能因为 GrowthBook 状态变化（cold -> warm）而产生不同的输出，导致缓存失效。

### 1.6 后台 Agent 与进度追踪

`run_in_background: true` 时，Agent 通过 `LocalAgentTask` 注册为后台任务：

```typescript
// 简化
registerAsyncAgent(agentId, { description, prompt, ... })
// ... Agent 异步执行 ...
// 完成时:
completeAsyncAgent(agentId, result)
// 或失败时:
failAsyncAgent(agentId, error)
```

进度通过 `updateProgressFromMessage` 实时更新，主线程通过 `getProgressUpdate(agentId)` 查询状态。

---

## 2. SendMessageTool -- 队友间通信

SendMessageTool 是多 Agent 协作（Agent Swarms）的通信通道。

### 2.1 输入 Schema

```typescript
// file: src/tools/SendMessageTool/SendMessageTool.ts:67-80（简化）
inputSchema: z.object({
  to: z.string().describe('Recipient: teammate name, "*" for broadcast'),
  summary: z.string().optional().describe('5-10 word preview'),
  message: z.union([
    z.string(),
    StructuredMessage,  // shutdown_request / shutdown_response / plan_approval_response
  ]),
})
```

### 2.2 消息路由

```mermaid
graph LR
    A["SendMessage"] --> B{"to 格式?"}
    B -->|"teammate name"| C["queuePendingMessage()"]
    B -->|'"*"'| D["广播到所有队友"]
    B -->|'"uds:<path>"'| E["Unix Domain Socket"]
    B -->|'"bridge:<id>"'| F["Remote Control Bridge"]
    
    C --> G["目标 Agent 的<br/>pendingUserMessages 队列"]
```

### 2.3 结构化消息

`StructuredMessage` 支持三种类型：

| 类型 | 用途 |
|------|------|
| `shutdown_request` | 请求队友关闭 |
| `shutdown_response` | 响应关闭请求（approve/reject） |
| `plan_approval_response` | 响应计划审批请求 |

这些结构化消息用于 Agent 之间的协调协议，而非任务内容通信。

---

## 3. TeamCreateTool / TeamDeleteTool -- 团队管理

### 3.1 TeamCreateTool

```typescript
// file: src/tools/TeamCreateTool/TeamCreateTool.ts:37-49（简化）
inputSchema: z.strictObject({
  team_name: z.string().describe('Name for the new team'),
  description: z.string().optional(),
  agent_type: z.string().optional(),
})
```

TeamCreateTool 执行的核心操作：
1. 生成团队文件路径（`.claude/teams/<team_name>.json`）
2. 创建 TeamFile 记录（包含成员列表、leader 信息）
3. 注册到 session 清理列表（session 结束时自动清理）
4. 分配队友颜色（用于 UI 区分）

### 3.2 TeamDeleteTool

TeamDeleteTool 删除团队文件并通知所有成员关闭。它是 AgentSwarms 功能的配套工具，通过 `isAgentSwarmsEnabled()` 门控。

---

## 4. SkillTool -- 技能/命令执行

SkillTool 是 Skill（斜杠命令）系统与工具系统的桥接点。它允许模型通过工具调用来执行 Skill。

### 4.1 输入 Schema

```typescript
// file: src/tools/SkillTool/SkillTool.ts（推断）
inputSchema: z.object({
  skill: z.string().describe('The skill name, e.g. "commit", "review-pr"'),
  args: z.string().optional().describe('Optional arguments for the skill'),
})
```

### 4.2 执行流程

```mermaid
sequenceDiagram
    participant M as Model
    participant S as SkillTool
    participant C as Commands Registry
    participant A as runAgent()

    M->>S: { skill: "commit", args: "-m 'fix'" }
    S->>C: findCommand("commit")
    C-->>S: PromptCommand { prompt, model?, ... }
    S->>S: parseFrontmatter(command.prompt)
    S->>A: runAgent({ prompt: renderedPrompt, ... })
    A-->>S: AgentResult
    S->>S: extractResultText(result)
    S-->>M: { result: "Committed successfully" }
```

### 4.3 Skill 来源

SkillTool 通过 `getCommands()` 和 `findCommand()` 查找 Skill，来源包括：

1. **内建命令**（`builtInCommandNames`）-- 如 `/help`, `/clear`
2. **本地 Skill**（`.claude/skills/`）-- 项目级 Markdown Skill
3. **全局 Skill**（`~/.claude/skills/`）-- 用户级 Markdown Skill
4. **MCP Skill**（从 MCP 服务器注册的 prompts）

### 4.4 权限与模型覆盖

Skill 可以在 frontmatter 中指定模型覆盖：

```yaml
---
model: opus
---
# My Skill Prompt
...
```

`resolveSkillModelOverride` 解析这个设置，允许特定 Skill 使用不同于主循环的模型。

> **设计洞察：SkillTool 是 Bridge，不是 Runtime**
>
> SkillTool 自身不执行 Skill 逻辑 -- 它将 Skill 的 Markdown prompt 交给 `runAgent()` 执行，本质上是创建一个临时子代理。这意味着 Skill 拥有与 Agent 相同的工具访问和权限模型。Skill 系统的详细架构属于 c04（命令和技能系统）的范畴。

---

## 5. Plan Mode 工具

### 5.1 EnterPlanModeTool

```typescript
// file: src/tools/EnterPlanModeTool/EnterPlanModeTool.ts:36-38
export const EnterPlanModeTool = buildTool({
  name: ENTER_PLAN_MODE_TOOL_NAME,
  searchHint: 'switch to plan mode to design an approach before coding',
  shouldDefer: true,           // 默认延迟加载
  maxResultSizeChars: 100_000,
})
```

EnterPlanModeTool 的 `call` 方法核心是切换权限模式：

```typescript
// 简化伪代码
async call(input, context) {
  // 1. 准备 plan mode 上下文
  prepareContextForPlanMode()
  // 2. 通知状态变更
  handlePlanModeTransition('enter')
  // 3. 应用权限更新（plan mode = 只读 + 需要审批）
  applyPermissionUpdate(...)
  return { data: { message: 'Entered plan mode' } }
}
```

### 5.2 ExitPlanModeV2Tool

退出计划模式，恢复之前的权限设置。它从 `toolPermissionContext.prePlanMode` 恢复原始权限模式。

注意两个 Plan Mode 工具都设置了 `shouldDefer: true`，这意味着它们默认不出现在 prompt 中。模型需要通过 ToolSearch 发现它们，或者在系统提示词中被告知它们的存在。

---

## 6. ToolSearchTool -- 延迟工具发现

### 6.1 工作原理

当工具总数超过阈值时，部分工具的完整 schema 不发送给 API，只发送名称。ToolSearchTool 允许模型按需加载它们：

```typescript
// file: src/tools/ToolSearchTool/prompt.ts:44-50（简化）
// 查询形式:
// - "select:Read,Edit,Grep"  -- 按名称精确获取
// - "notebook jupyter"        -- 关键字搜索
```

### 6.2 搜索匹配

ToolSearchTool 利用每个工具的 `searchHint` 属性进行关键字匹配：

```typescript
// 示例 searchHint:
// FileEditTool:   'modify file contents in place'
// NotebookEditTool: 涵盖 'jupyter' 关键字
// EnterPlanModeTool: 'switch to plan mode to design an approach before coding'
```

### 6.3 结果格式

匹配的工具以 `<functions>` block 形式返回，与 prompt 顶部的工具定义格式完全一致：

```
<functions>
<function>{"description": "...", "name": "Edit", "parameters": {...}}</function>
<function>{"description": "...", "name": "NotebookEdit", "parameters": {...}}</function>
</functions>
```

---

## 7. 其他特殊工具

### 7.1 AskUserQuestionTool

允许 Claude 主动向用户提问。子代理不能使用此工具（`ALL_AGENT_DISALLOWED_TOOLS` 中包含）。

### 7.2 TodoWriteTool

更新 TODO 面板（不产生 transcript 输出 -- `renderToolResultMessage` 为 undefined）。

### 7.3 TaskStopTool / TaskOutputTool

任务控制工具。TaskStopTool 停止当前任务或子代理，TaskOutputTool 用于子代理向主线程返回结果。

### 7.4 WebFetchTool / WebSearchTool

网络访问工具。WebFetchTool 获取 URL 内容，WebSearchTool 执行网络搜索。

### 7.5 ConfigTool

仅限 Anthropic 内部用户（`USER_TYPE === 'ant'`），用于运行时配置修改。

---

## 8. 特殊工具之间的关系

```mermaid
graph TB
    subgraph "Agent 协作"
        AT["AgentTool"] -->|"创建子代理"| RA["runAgent()"]
        SCT["TeamCreateTool"] -->|"创建团队"| TF["TeamFile"]
        SMT["SendMessageTool"] -->|"队友通信"| MQ["消息队列"]
        TDT["TeamDeleteTool"] -->|"删除团队"| TF
    end

    subgraph "任务控制"
        TST["TaskStopTool"] -->|"停止任务"| AT
        TOT["TaskOutputTool"] -->|"返回结果"| RA
    end

    subgraph "模式切换"
        EPM["EnterPlanModeTool"] -->|"切换权限"| PC["PermissionContext"]
        XPM["ExitPlanModeV2Tool"] -->|"恢复权限"| PC
    end

    subgraph "技能桥接"
        SK["SkillTool"] -->|"执行 Skill"| RA
    end

    subgraph "工具发现"
        TS["ToolSearchTool"] -->|"加载 schema"| TOOLS["deferred Tools"]
    end

    style AT fill:#ffd
    style SK fill:#dff
    style TS fill:#fdf
```

> **设计洞察：AgentTool 和 SkillTool 共享 runAgent**
>
> AgentTool 和 SkillTool 都通过 `runAgent()` 执行子代理查询循环。区别在于：AgentTool 接受用户/模型定义的 prompt 和可选的 Agent 定义，而 SkillTool 从 Skill 的 Markdown 文件加载 prompt。这种共享使得 Skill 自动获得与 Agent 相同的工具访问、权限模型和生命周期管理。

---

## 总结

Agent 协作工具和特殊工具构成了 Claude Code 的"高阶能力层"：

1. **AgentTool** -- 多 Agent 的核心枢纽，支持同步/异步/后台/worktree/远程 5 种执行模式
2. **SendMessageTool + TeamCreateTool** -- Agent Swarms 的通信和组织基础设施
3. **SkillTool** -- 将静态 Markdown Skill 转化为动态子代理执行（详见 c04）
4. **Plan Mode 工具** -- 通过权限模式切换实现"先规划后执行"的工作流
5. **ToolSearchTool** -- 延迟工具加载的关键，使系统能在大量工具下保持 prompt 效率

---

[上一篇: 34 -- 核心工具详解](34-file-and-bash-tools.md) | [返回目录](README.md)
