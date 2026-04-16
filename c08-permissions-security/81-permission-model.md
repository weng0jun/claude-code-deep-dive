# 81 -- 权限模型

## 涉及的文件

| 文件 | 职责 |
|------|------|
| `src/types/permissions.ts` | 纯类型定义，打破循环依赖的中心枢纽 |
| `src/utils/permissions/PermissionMode.ts` | 模式枚举、配置映射、显示字符串 |
| `src/utils/permissions/permissionSetup.ts` | 初始化 ToolPermissionContext、模式转换 |
| `src/utils/permissions/getNextPermissionMode.ts` | Shift+Tab 循环切换逻辑 |
| `src/utils/permissions/PermissionUpdateSchema.ts` | 权限更新操作的 Zod schema |
| `src/Tool.ts` | ToolPermissionContext 定义（DeepImmutable 包装） |

---

## 1. PermissionMode 类型体系

Claude Code 的权限模型首先由 **PermissionMode** 枚举定义用户运行时的"信任等级"。类型定义分为外部可见和内部可见两层：

```typescript
// src/types/permissions.ts

// 外部可见模式（settings.json 可配置）
export const EXTERNAL_PERMISSION_MODES = [
  'acceptEdits',
  'bypassPermissions',
  'default',
  'dontAsk',
  'plan',
] as const

export type ExternalPermissionMode = (typeof EXTERNAL_PERMISSION_MODES)[number]

// 内部模式 = 外部模式 + 'auto' + 'bubble'
export type InternalPermissionMode = ExternalPermissionMode | 'auto' | 'bubble'
export type PermissionMode = InternalPermissionMode
```

**外部模式**可被用户通过 `settings.json` 的 `permissions.defaultMode`、CLI 的 `--permission-mode` 参数直接指定。**内部模式** `auto` 和 `bubble` 仅在特定 feature flag 下可用：

```typescript
// auto 模式仅在 TRANSCRIPT_CLASSIFIER feature flag 开启时注入
export const INTERNAL_PERMISSION_MODES = [
  ...EXTERNAL_PERMISSION_MODES,
  ...(feature('TRANSCRIPT_CLASSIFIER') ? (['auto'] as const) : ([] as const)),
] as const satisfies readonly PermissionMode[]
```

> **设计洞察 -- 编译时条件注入**
>
> `auto` 模式通过 `bun:bundle` 的 `feature()` 函数在构建时决定是否进入常量数组。这意味着外部发布版本中 `auto` 字面量会被 tree-shaking 移除，运行时 Zod schema 验证也不会接受它。这是一种**类型安全 + 构建安全**的双重保障。

---

## 2. 七种权限模式详解

每个模式对应一个配置对象，定义了标题、符号和颜色：

| 模式 | 标题 | 行为概述 |
|------|------|----------|
| `default` | Default | 每次写操作都要求用户确认 |
| `plan` | Plan Mode | 只允许只读操作，写操作被阻止 |
| `acceptEdits` | Accept edits | 自动允许文件编辑和文件系统操作（mkdir/touch/rm/mv/cp/sed），其他写操作仍需确认 |
| `bypassPermissions` | Bypass Permissions | 跳过所有权限检查（deny 规则和 safetyCheck 例外） |
| `dontAsk` | Don't Ask | 将所有 `ask` 决策自动转为 `deny`，模型永远不会弹出权限对话框 |
| `auto` | Auto mode | 使用 AI 分类器（YOLO classifier）代替用户确认，分类器判断命令是否安全 |
| `bubble` | (内部) | 权限决策向上冒泡到父 agent |

```typescript
// src/utils/permissions/PermissionMode.ts 模式配置映射（精简）
const PERMISSION_MODE_CONFIG = {
  default:           { title: 'Default',            color: 'text',       symbol: '' },
  plan:              { title: 'Plan Mode',          color: 'planMode',   symbol: PAUSE_ICON },
  acceptEdits:       { title: 'Accept edits',       color: 'autoAccept', symbol: '⏵⏵' },
  bypassPermissions: { title: 'Bypass Permissions', color: 'error',      symbol: '⏵⏵' },
  dontAsk:           { title: "Don't Ask",          color: 'error',      symbol: '⏵⏵' },
  auto:              { title: 'Auto mode',          color: 'warning',    symbol: '⏵⏵' },
}
```

> **设计洞察 -- bypassPermissions 不是真正的"绕过一切"**
>
> 即使在 `bypassPermissions` 模式下，以下检查仍然强制执行：(1) deny 规则永远生效；(2) content-specific ask 规则（如 `Bash(npm publish:*)`）仍需确认；(3) safetyCheck 类型的决策（涉及 `.git/`、`.claude/`、shell 配置文件）始终要求交互确认。这就是代码中步骤 1d/1f/1g 在步骤 2a（bypass 检查）之前执行的原因。

---

## 3. 三层权限规则：allow / deny / ask

权限模式定义了全局信任等级，而**权限规则**（PermissionRule）提供了细粒度控制。每条规则由三个部分组成：

```typescript
// src/types/permissions.ts

type PermissionBehavior = 'allow' | 'deny' | 'ask'

type PermissionRuleValue = {
  toolName: string        // 工具名，如 'Bash'、'mcp__server1__tool1'
  ruleContent?: string    // 可选的内容限定，如 'npm install:*'
}

type PermissionRule = {
  source: PermissionRuleSource   // 规则来源
  ruleBehavior: PermissionBehavior
  ruleValue: PermissionRuleValue
}
```

规则的文本表示遵循 `ToolName(content)` 语法：

- `Bash` -- 整个 Bash 工具（无内容限定）
- `Bash(npm install:*)` -- 前缀匹配以 `npm install` 开头的命令
- `Bash(git status)` -- 精确匹配 `git status` 命令
- `mcp__server1` -- MCP 服务器级权限（匹配该服务器下所有工具）
- `mcp__server1__*` -- 同上，通配符语法

规则在 `ToolPermissionContext` 中按行为分为三组存储：

```typescript
// src/Tool.ts (DeepImmutable 包装)
type ToolPermissionContext = DeepImmutable<{
  mode: PermissionMode
  alwaysAllowRules: ToolPermissionRulesBySource   // allow 规则
  alwaysDenyRules: ToolPermissionRulesBySource     // deny 规则
  alwaysAskRules: ToolPermissionRulesBySource      // ask 规则
  additionalWorkingDirectories: Map<string, AdditionalWorkingDirectory>
  isBypassPermissionsModeAvailable: boolean
  // ...其他字段
}>
```

`ToolPermissionRulesBySource` 是一个按来源分组的映射：

```typescript
type ToolPermissionRulesBySource = {
  [T in PermissionRuleSource]?: string[]
}
```

---

## 4. 规则来源与优先级

规则可以从 7 种来源加载：

| 来源 | 说明 | 可持久化 |
|------|------|----------|
| `policySettings` | 组织策略（托管设置） | 只读 |
| `flagSettings` | Feature flag 设置 | 只读 |
| `userSettings` | 用户全局 `~/.claude/settings.json` | 读写 |
| `projectSettings` | 项目级 `.claude/settings.json` | 读写 |
| `localSettings` | 本地 `.claude/settings.local.json`（gitignored） | 读写 |
| `cliArg` | CLI `--allowed-tools` / `--disallowed-tools` 参数 | 仅内存 |
| `command` | 命令级注入 | 只读 |
| `session` | 会话级临时规则 | 仅内存 |

规则优先级不是简单的来源排序，而是**行为优先**：

1. **deny 规则最先检查** -- 无论来自哪个来源，deny 一票否决
2. **ask 规则次之** -- 要求用户交互确认
3. **allow 规则最后** -- 只有在没有 deny/ask 规则阻拦时才生效

这体现了 **fail-closed** 原则：宁可多问一次，也不漏过一次危险操作。

```mermaid
graph TD
    A[工具调用请求] --> B{deny 规则匹配?}
    B -->|是| C[拒绝 - 返回错误]
    B -->|否| D{ask 规则匹配?}
    D -->|是| E[要求用户确认]
    D -->|否| F{allow 规则匹配?}
    F -->|是| G[允许执行]
    F -->|否| H{模式检查}
    H -->|bypassPermissions| G
    H -->|acceptEdits + 文件系统命令| G
    H -->|default| I{只读操作?}
    I -->|是| G
    I -->|否| E
    H -->|plan| J{只读操作?}
    J -->|是| G
    J -->|否| C
```

---

## 5. 权限更新操作

用户通过权限弹窗的交互（如"允许此命令并记住"）产生的规则变更，通过 `PermissionUpdate` 类型描述：

```typescript
// src/types/permissions.ts

type PermissionUpdate =
  | { type: 'addRules';       destination: PermissionUpdateDestination; rules: PermissionRuleValue[]; behavior: PermissionBehavior }
  | { type: 'replaceRules';   destination: PermissionUpdateDestination; rules: PermissionRuleValue[]; behavior: PermissionBehavior }
  | { type: 'removeRules';    destination: PermissionUpdateDestination; rules: PermissionRuleValue[]; behavior: PermissionBehavior }
  | { type: 'setMode';        destination: PermissionUpdateDestination; mode: ExternalPermissionMode }
  | { type: 'addDirectories'; destination: PermissionUpdateDestination; directories: string[] }
  | { type: 'removeDirectories'; destination: PermissionUpdateDestination; directories: string[] }
```

`PermissionUpdateDestination` 是来源的可写子集：

```typescript
type PermissionUpdateDestination =
  | 'userSettings'     // 持久化到 ~/.claude/settings.json
  | 'projectSettings'  // 持久化到 .claude/settings.json
  | 'localSettings'    // 持久化到 .claude/settings.local.json
  | 'session'          // 仅当前会话生效
  | 'cliArg'           // 仅内存
```

注意 `policySettings`、`flagSettings`、`command` 不在此列 -- 它们是只读来源，用户无法通过 UI 修改。

---

## 6. 模式循环切换

用户通过 Shift+Tab 在模式之间循环切换，切换顺序由 `getNextPermissionMode` 决定：

```typescript
// src/utils/permissions/getNextPermissionMode.ts

// 外部用户循环：default -> acceptEdits -> plan -> [bypassPermissions] -> [auto] -> default
// Anthropic 员工循环：default -> [bypassPermissions] -> [auto] -> default
//   （跳过 acceptEdits 和 plan，因为 auto 模式取代了它们）

switch (toolPermissionContext.mode) {
  case 'default':
    if (process.env.USER_TYPE === 'ant') {
      // 员工直接跳到 bypassPermissions 或 auto
      if (toolPermissionContext.isBypassPermissionsModeAvailable) return 'bypassPermissions'
      if (canCycleToAuto(toolPermissionContext)) return 'auto'
      return 'default'  // 无处可去，停留在 default
    }
    return 'acceptEdits'

  case 'acceptEdits': return 'plan'
  case 'plan':
    if (isBypassPermissionsModeAvailable) return 'bypassPermissions'
    if (canCycleToAuto) return 'auto'
    return 'default'
  // ...
}
```

模式切换时，`transitionPermissionMode` 函数处理所有副作用：

- 进入 `plan` 模式时保存 `prePlanMode` 以便退出时恢复
- 进入 `auto` 模式时调用 `stripDangerousPermissionsForAutoMode` 移除危险的 allow 规则
- 退出 `auto` 模式时调用 `restoreDangerousPermissions` 恢复被移除的规则

---

## 7. 危险权限检测与剥离

进入 `auto` 模式时，系统会检测并移除"危险的"allow 规则 -- 这些规则如果保留会绕过分类器的安全评估：

```typescript
// src/utils/permissions/permissionSetup.ts

function isDangerousBashPermission(toolName: string, ruleContent: string | undefined): boolean {
  if (toolName !== BASH_TOOL_NAME) return false

  // 无内容限定 = 允许所有命令
  if (ruleContent === undefined || ruleContent === '') return true
  // 通配符
  if (content === '*') return true
  // 脚本解释器前缀：python:*, node:*, bash:*, etc.
  for (const pattern of DANGEROUS_BASH_PATTERNS) {
    if (content === `${lowerPattern}:*`) return true
    if (content === `${lowerPattern}*`) return true
    // ...更多变体
  }
  return false
}
```

类似的检测也适用于 PowerShell（`isDangerousPowerShellPermission`）和 Agent 工具（`isDangerousTaskPermission`）。

被剥离的规则暂存在 `strippedDangerousRules` 字段中，退出 auto 模式时通过 `restoreDangerousPermissions` 恢复：

```typescript
export function stripDangerousPermissionsForAutoMode(
  context: ToolPermissionContext,
): ToolPermissionContext {
  // 1. 收集所有 allow 规则
  // 2. 筛选出危险规则
  // 3. 从 context 中移除
  // 4. 暂存到 strippedDangerousRules
  return {
    ...removeDangerousPermissions(context, dangerousPermissions),
    strippedDangerousRules: stripped,
  }
}
```

> **设计洞察 -- 暂存而非删除**
>
> 危险规则不是被永久删除，而是从运行时上下文中临时移除并暂存。这保证了用户的配置文件不被修改，退出 auto 模式后原有规则完整恢复。这种"可逆剥离"设计兼顾了 auto 模式的安全性和用户配置的完整性。

---

## 8. ToolPermissionContext 的不可变性

`ToolPermissionContext` 被 `DeepImmutable` 类型包装，所有字段都是 `readonly`：

```typescript
// src/Tool.ts
export type ToolPermissionContext = DeepImmutable<{
  mode: PermissionMode
  additionalWorkingDirectories: Map<string, AdditionalWorkingDirectory>
  alwaysAllowRules: ToolPermissionRulesBySource
  alwaysDenyRules: ToolPermissionRulesBySource
  alwaysAskRules: ToolPermissionRulesBySource
  isBypassPermissionsModeAvailable: boolean
  shouldAvoidPermissionPrompts?: boolean
  prePlanMode?: PermissionMode
  // ...
}>
```

所有修改都通过 `applyPermissionUpdate` 返回新对象，原对象从不被修改。这保证了权限状态的可预测性 -- 在并发的 hook 执行和分类器调用中，任何时刻读取到的上下文都是一致的快照。

---

## 导航

| 上一篇 | 当前 | 下一篇 |
|--------|------|--------|
| [c07 - UI 组件] | **81 - 权限模型** | [82 - 权限检查流程](./82-permission-check-flow.md) |
