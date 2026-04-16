# 82 -- 权限检查流程

## 涉及的文件

| 文件 | 职责 |
|------|------|
| `src/utils/permissions/permissions.ts` | 核心权限检查函数 `hasPermissionsToUseTool` |
| `src/services/tools/toolHooks.ts` | PreToolUse hook 执行与权限决策解析 |
| `src/services/tools/toolExecution.ts` | 工具执行主循环，串联 hook 和权限检查 |
| `src/hooks/useCanUseTool.ts` | React hook 封装权限检查 |
| `src/tools/BashTool/bashPermissions.ts` | Bash 工具的 `checkPermissions` 实现 |
| `src/tools/BashTool/modeValidation.ts` | acceptEdits 模式下的命令白名单 |
| `src/utils/permissions/yoloClassifier.ts` | auto 模式转录分类器 |
| `src/utils/permissions/denialTracking.ts` | 连续拒绝追踪与降级逻辑 |

---

## 1. 全局权限检查管线

每次模型产生 `tool_use` block 时，系统执行一个多层决策管线来决定是否允许工具执行。管线的入口是 `hasPermissionsToUseTool`，但在此之前，PreToolUse hook 有机会先行拦截。

```mermaid
graph TD
    TU[tool_use block] --> PRE[PreToolUse Hooks]
    PRE -->|hook 返回 allow| RBC{checkRuleBasedPermissions}
    RBC -->|deny/ask 规则命中| DENY_ASK[deny/ask 结果]
    RBC -->|无规则阻拦| ALLOW_H[hook allow 生效]
    PRE -->|hook 返回 deny| DENY_H[直接拒绝]
    PRE -->|hook 返回 ask 或无决策| CUT[canUseTool]
    CUT --> INNER[hasPermissionsToUseToolInner]
    INNER --> S1[步骤 1: 规则检查]
    S1 --> S2[步骤 2: 模式检查]
    S2 --> S3[步骤 3: passthrough 转 ask]
    S3 --> OUTER[hasPermissionsToUseTool 外层]
    OUTER --> MODE{当前模式?}
    MODE -->|dontAsk| AUTO_DENY[ask 转 deny]
    MODE -->|auto| CLASSIFIER[AI 分类器]
    MODE -->|default| PROMPT[用户确认弹窗]
    CLASSIFIER -->|允许| ALLOW_C[允许执行]
    CLASSIFIER -->|阻止| DENY_OR_PROMPT[deny 或降级到 prompt]
```

---

## 2. PreToolUse Hook 链

在权限系统开始检查之前，PreToolUse hook 有机会直接做出决策。hook 的权限结果通过 `resolveHookPermissionDecision` 函数解析：

```typescript
// src/services/tools/toolHooks.ts

export async function resolveHookPermissionDecision(
  hookPermissionResult: PermissionResult | undefined,
  tool: Tool,
  input: Record<string, unknown>,
  toolUseContext: ToolUseContext,
  canUseTool: CanUseToolFn,
  assistantMessage: AssistantMessage,
  toolUseID: string,
): Promise<{ decision: PermissionDecision; input: Record<string, unknown> }> {

  if (hookPermissionResult?.behavior === 'allow') {
    const hookInput = hookPermissionResult.updatedInput ?? input

    // 关键不变量：hook allow 不能绕过 deny/ask 规则
    const ruleCheck = await checkRuleBasedPermissions(tool, hookInput, toolUseContext)
    if (ruleCheck === null) {
      // 无规则阻拦 -> hook allow 生效
      return { decision: hookPermissionResult, input: hookInput }
    }
    if (ruleCheck.behavior === 'deny') {
      // deny 规则覆盖 hook allow
      return { decision: ruleCheck, input: hookInput }
    }
    // ask 规则 -> 仍需弹窗确认
    return { decision: await canUseTool(...), input: hookInput }
  }

  if (hookPermissionResult?.behavior === 'deny') {
    return { decision: hookPermissionResult, input }
  }

  // 无决策或 ask -> 正常权限流程
  return { decision: await canUseTool(...), input }
}
```

> **设计洞察 -- hook allow 不是特权通行证**
>
> PreToolUse hook 返回 `allow` 时，系统不会直接跳过权限检查。`checkRuleBasedPermissions` 仍然执行步骤 1a-1g 中的规则检查。这意味着 `settings.json` 中配置的 deny 规则始终优先于 hook 的 allow 决策。这是 inc-4788 事件后建立的安全不变量：外部 hook 进程不能覆盖用户显式配置的拒绝规则。

---

## 3. hasPermissionsToUseToolInner -- 7 步决策

核心权限检查函数 `hasPermissionsToUseToolInner` 执行 7 个有序步骤。步骤编号与源代码注释一致：

### 步骤 1a: 整个工具被 deny 规则拒绝

```typescript
const denyRule = getDenyRuleForTool(appState.toolPermissionContext, tool)
if (denyRule) {
  return { behavior: 'deny', decisionReason: { type: 'rule', rule: denyRule }, ... }
}
```

`getDenyRuleForTool` 检查是否有针对整个工具的 deny 规则（无 ruleContent），同时支持 MCP 服务器级匹配：`mcp__server1` deny 规则会匹配 `mcp__server1__tool1`。

### 步骤 1b: 整个工具有 ask 规则

```typescript
const askRule = getAskRuleForTool(appState.toolPermissionContext, tool)
if (askRule) {
  // 特例：Bash + Sandbox 开启 + autoAllowBashIfSandboxed -> 跳过 ask
  const canSandboxAutoAllow = tool.name === BASH_TOOL_NAME
    && SandboxManager.isSandboxingEnabled()
    && SandboxManager.isAutoAllowBashIfSandboxedEnabled()
    && shouldUseSandbox(input)

  if (!canSandboxAutoAllow) {
    return { behavior: 'ask', decisionReason: { type: 'rule', rule: askRule }, ... }
  }
  // Fall through 到工具自身的 checkPermissions
}
```

### 步骤 1c: 工具自身的权限检查

```typescript
let toolPermissionResult = await tool.checkPermissions(parsedInput, context)
```

每个工具实现自己的 `checkPermissions` 方法。对于 Bash 工具，这触发了完整的子命令拆分和规则匹配流程（详见第 5 节）。

### 步骤 1d-1g: 不可绕过的检查

这四个步骤在 bypassPermissions 模式检查（步骤 2a）**之前**执行：

| 步骤 | 检查内容 | 条件 | 即使 bypassPermissions 也生效? |
|------|---------|------|------|
| 1d | 工具实现返回 deny | `toolPermissionResult.behavior === 'deny'` | 是 |
| 1e | 工具需要用户交互 | `tool.requiresUserInteraction()` | 是 |
| 1f | 内容级 ask 规则 | `decisionReason.type === 'rule' && ruleBehavior === 'ask'` | 是 |
| 1g | 安全检查（safetyCheck） | `decisionReason.type === 'safetyCheck'` | 是 |

步骤 1g 保护的是 `.git/`、`.claude/`、`.vscode/`、shell 配置文件等敏感路径。即使在 `bypassPermissions` 模式下，修改这些路径仍需用户确认。

### 步骤 2a: bypassPermissions 模式检查

```typescript
const shouldBypassPermissions =
  appState.toolPermissionContext.mode === 'bypassPermissions' ||
  (appState.toolPermissionContext.mode === 'plan' &&
    appState.toolPermissionContext.isBypassPermissionsModeAvailable)

if (shouldBypassPermissions) {
  return { behavior: 'allow', decisionReason: { type: 'mode', mode: ... } }
}
```

注意 plan 模式 + `isBypassPermissionsModeAvailable` 也会触发 bypass -- 这处理的是用户从 bypassPermissions 进入 plan 再退出的场景。

### 步骤 2b: 整个工具被 allow 规则允许

```typescript
const alwaysAllowedRule = toolAlwaysAllowedRule(appState.toolPermissionContext, tool)
if (alwaysAllowedRule) {
  return { behavior: 'allow', decisionReason: { type: 'rule', rule: alwaysAllowedRule } }
}
```

### 步骤 3: passthrough 转 ask

```typescript
const result: PermissionDecision =
  toolPermissionResult.behavior === 'passthrough'
    ? { ...toolPermissionResult, behavior: 'ask' as const, message: ... }
    : toolPermissionResult
```

`passthrough` 是工具内部使用的中间状态，表示"我没有做出决策"。在管线末端统一转为 `ask`。

---

## 4. 外层处理：模式级变换

`hasPermissionsToUseTool`（外层函数）在内层返回 `ask` 时，根据当前模式进行最终变换：

### dontAsk 模式：ask 转 deny

```typescript
if (appState.toolPermissionContext.mode === 'dontAsk') {
  return {
    behavior: 'deny',
    decisionReason: { type: 'mode', mode: 'dontAsk' },
    message: DONT_ASK_REJECT_MESSAGE(tool.name),
  }
}
```

### auto 模式：AI 分类器决策

auto 模式使用三层快速通道 + 分类器的架构：

```mermaid
graph TD
    ASK[内层返回 ask] --> SC{safetyCheck 且<br/>不可分类器审批?}
    SC -->|是| PROMPT_OR_DENY[弹窗或 deny]
    SC -->|否| INT{requiresUserInteraction?}
    INT -->|是| PROMPT[弹窗]
    INT -->|否| AE{acceptEdits 模式<br/>下会允许?}
    AE -->|是| ALLOW1[快速通道: 允许]
    AE -->|否| AWL{安全工具白名单?}
    AWL -->|是| ALLOW2[快速通道: 允许]
    AWL -->|否| CLS[运行 YOLO 分类器]
    CLS -->|允许| ALLOW3[允许]
    CLS -->|阻止| DNL{连续拒绝<br/>超过阈值?}
    DNL -->|是| FALLBACK[降级到弹窗]
    DNL -->|否| DENY_CLS[deny + 原因]
    CLS -->|不可用| GATE{铁门已关?}
    GATE -->|是| DENY_UNAVAIL[deny: 分类器不可用]
    GATE -->|否| FALLBACK2[降级到正常流程]
```

三个快速通道避免了不必要的分类器 API 调用：

1. **acceptEdits 快速通道**：模拟 acceptEdits 模式调用工具的 `checkPermissions`，如果返回 allow 则直接通过
2. **安全工具白名单**：`isAutoModeAllowlistedTool` 检查工具是否在内置安全列表中
3. **YOLO 分类器**：对转录上下文 + 当前操作运行 AI 分类

### 连续拒绝追踪与降级

auto 模式维护一个 `DenialTrackingState` 来追踪分类器的连续拒绝次数：

```typescript
// src/utils/permissions/denialTracking.ts 概念

type DenialTrackingState = {
  consecutiveDenials: number  // 连续拒绝次数
  totalDenials: number        // 会话总拒绝次数
}

// 当连续拒绝或总拒绝超过阈值时，降级到用户弹窗
function shouldFallbackToPrompting(state: DenialTrackingState): boolean {
  return state.consecutiveDenials >= DENIAL_LIMITS.maxConsecutive
      || state.totalDenials >= DENIAL_LIMITS.maxTotal
}
```

降级到弹窗时，headless 模式（无法显示 UI 的后台 agent）会直接抛出 `AbortError` 终止 agent。

---

## 5. Bash 工具的权限检查：bashToolHasPermission

Bash 工具的权限检查是整个系统中最复杂的部分，因为它需要解析 shell 命令并对子命令逐一检查。主函数 `bashToolHasPermission` 的执行流程：

### 阶段 0: AST 安全解析

```typescript
// 使用 tree-sitter WASM 解析命令
let astRoot = await parseCommandRaw(input.command)
let astResult = parseForSecurityFromAst(input.command, astRoot)
```

解析结果分为三种：
- `simple` -- 纯命令列表，无危险结构（命令替换、控制流等）
- `too-complex` -- 包含分类器无法静态分析的结构
- `parse-unavailable` -- tree-sitter 不可用，回退到 legacy 路径

### 阶段 1: Sandbox auto-allow

```typescript
if (SandboxManager.isSandboxingEnabled()
    && SandboxManager.isAutoAllowBashIfSandboxedEnabled()
    && shouldUseSandbox(input)) {
  const sandboxAutoAllowResult = checkSandboxAutoAllow(input, appState.toolPermissionContext)
  if (sandboxAutoAllowResult.behavior !== 'passthrough') return sandboxAutoAllowResult
}
```

当 Sandbox 和 auto-allow 同时启用时，命令在 Sandbox 内运行可以跳过权限检查 -- 但 deny/ask 规则仍然优先。

### 阶段 2: Bash prompt 级分类器

```typescript
// 并行运行 deny 和 ask 分类器
const [denyResult, askResult] = await Promise.all([
  hasDeny ? classifyBashCommand(input.command, getCwd(), denyDescriptions, 'deny', ...) : null,
  hasAsk  ? classifyBashCommand(input.command, getCwd(), askDescriptions, 'ask', ...) : null,
])
```

Bash prompt 分类器是**独立于 auto 模式分类器**的轻量级检查，它基于用户在 Bash prompt 中配置的自然语言描述（如"不允许删除文件"）来判断命令意图。

### 阶段 3: 子命令拆分与逐一检查

```typescript
// 优先使用 AST 提取的子命令，回退到 legacy splitCommand
const rawSubcommands = astSubcommands ?? splitCommand(input.command)

// 过滤掉 cd ${cwd} 前缀
const { subcommands } = filterCdCwdSubcommands(rawSubcommands, ...)

// 安全上限：超过 50 个子命令直接 ask
if (subcommands.length > MAX_SUBCOMMANDS_FOR_SECURITY_CHECK) {
  return { behavior: 'ask', ... }
}

// 逐一检查每个子命令
const subcommandPermissionDecisions = subcommands.map((command, i) =>
  bashToolCheckPermission({ command }, appState.toolPermissionContext, compoundCommandHasCd, astCommandsByIdx[i])
)
```

每个子命令经过 `bashToolCheckPermission` 的 8 步检查：

1. 精确匹配 deny/ask/allow 规则
2. 前缀/通配符 deny 规则
3. 前缀/通配符 ask 规则
4. 路径约束检查（`checkPathConstraints`）
5. 精确匹配 allow 规则
6. 前缀/通配符 allow 规则
7. sed 约束检查
8. 模式级命令白名单（acceptEdits 的 mkdir/touch/rm/mv/cp/sed）
9. 只读命令判定
10. passthrough（等待用户确认）

> **设计洞察 -- 命令前缀剥离的安全边界**
>
> `stripSafeWrappers` 在 allow 规则匹配时只剥离白名单中的安全环境变量（如 `NODE_ENV`、`RUST_LOG`）和安全包装命令（如 `timeout`、`nohup`）。但在 deny/ask 规则匹配时，`stripAllLeadingEnvVars` 会剥离**所有**环境变量前缀。这种不对称是有意为之：allow 规则需要精确匹配（防止 `DOCKER_HOST=evil.com docker ps` 被 `Bash(docker ps:*)` 允许），而 deny 规则需要尽可能宽泛匹配（防止 `FOO=bar rm -rf /` 绕过 `Bash(rm:*)` 拒绝规则）。

---

## 6. 权限决策的结果类型

权限检查的最终结果是 `PermissionDecision`，它是三种变体的联合类型：

```typescript
// src/types/permissions.ts

type PermissionAllowDecision = {
  behavior: 'allow'
  updatedInput?: Input        // 可选：hook 或分类器修改后的输入
  userModified?: boolean      // 用户是否在弹窗中修改了输入
  decisionReason?: PermissionDecisionReason
  acceptFeedback?: string     // 用户在允许时附加的反馈
  contentBlocks?: ContentBlockParam[]
}

type PermissionAskDecision = {
  behavior: 'ask'
  message: string             // 显示给用户的消息
  suggestions?: PermissionUpdate[]  // 建议的规则更新（"记住此选择"）
  pendingClassifierCheck?: PendingClassifierCheck  // 异步分类器检查
  // ...
}

type PermissionDenyDecision = {
  behavior: 'deny'
  message: string
  decisionReason: PermissionDecisionReason  // deny 时必须提供原因
}
```

`PermissionDecisionReason` 记录了决策的详细来源，共 10 种类型：

| type | 含义 |
|------|------|
| `rule` | 来自 allow/deny/ask 规则 |
| `mode` | 来自权限模式（bypassPermissions/acceptEdits/dontAsk/auto） |
| `subcommandResults` | Bash 复合命令的子命令级结果聚合 |
| `permissionPromptTool` | 自定义权限提示工具 |
| `hook` | PreToolUse/PermissionRequest hook 决策 |
| `asyncAgent` | headless agent 自动拒绝 |
| `sandboxOverride` | Sandbox 排除命令或 dangerouslyDisableSandbox |
| `classifier` | AI 分类器（Bash prompt 或 auto 模式） |
| `workingDir` | 工作目录约束 |
| `safetyCheck` | 敏感路径安全检查 |
| `other` | 其他原因 |

---

## 7. Headless Agent 的权限处理

后台运行的 agent（如 swarm worker）无法显示权限弹窗。系统通过 `shouldAvoidPermissionPrompts` 标志处理这种情况：

```typescript
// 当 ask 决策到达 headless agent 时
if (appState.toolPermissionContext.shouldAvoidPermissionPrompts) {
  // 先给 PermissionRequest hook 一次机会
  const hookDecision = await runPermissionRequestHooksForHeadlessAgent(
    tool, input, toolUseID, context, ...)
  if (hookDecision) return hookDecision

  // 无 hook 决策 -> 自动拒绝
  return {
    behavior: 'deny',
    decisionReason: { type: 'asyncAgent', reason: 'Permission prompts are not available' },
    message: AUTO_REJECT_MESSAGE(tool.name),
  }
}
```

`PermissionRequest` hook 是 headless agent 的"生命线" -- 外部进程可以通过此 hook 实现自定义的权限授予逻辑，如查询中央权限服务或使用预配置的规则集。

---

## 8. 异步分类器检查（pendingClassifierCheck）

当权限弹窗显示给用户时，系统可以并行运行 Bash allow 分类器。如果分类器在用户响应之前返回高置信度的 allow，弹窗会自动消失：

```typescript
// bashPermissions.ts 中构建异步检查元数据
function buildPendingClassifierCheck(command, toolPermissionContext) {
  if (!isClassifierPermissionsEnabled()) return undefined
  if (toolPermissionContext.mode === 'auto') return undefined  // auto 模式有自己的分类器
  if (toolPermissionContext.mode === 'bypassPermissions') return undefined

  const allowDescriptions = getBashPromptAllowDescriptions(toolPermissionContext)
  if (allowDescriptions.length === 0) return undefined

  return { command, cwd: getCwd(), descriptions: allowDescriptions }
}
```

分类器的投机执行（speculative execution）通过 `startSpeculativeClassifierCheck` 提前启动，结果缓存在 `speculativeChecks` Map 中，后续消费时直接使用已有结果。

---

## 导航

| 上一篇 | 当前 | 下一篇 |
|--------|------|--------|
| [81 - 权限模型](./81-permission-model.md) | **82 - 权限检查流程** | [83 - 安全边界](./83-security-boundaries.md) |
