# 4.4 命令可用性与过滤

> **核心问题**：如何根据用户认证状态、部署环境和远程模式精确控制每条命令的可见性？

## 涉及的文件

| 文件 | 行数 | 职责 |
|------|------|------|
| `src/commands.ts` | 754 | meetsAvailabilityRequirement、REMOTE/BRIDGE 安全集合 |
| `src/types/command.ts` | 217 | CommandAvailability 类型定义 |
| `src/utils/auth.ts` | -- | isUsing3PServices、isClaudeAISubscriber |
| `src/utils/model/providers.ts` | -- | isFirstPartyAnthropicBaseUrl |

---

## 可用性过滤的三层架构

命令从注册到用户可见，经过三层独立的过滤：

```mermaid
graph TD
    ALL["全量命令<br/>loadAllCommands()"] 
    ALL --> L1["Layer 1: availability<br/>meetsAvailabilityRequirement"]
    L1 --> L2["Layer 2: isEnabled<br/>isCommandEnabled"]
    L2 --> L3["Layer 3: 环境过滤<br/>REMOTE_SAFE / BRIDGE_SAFE"]
    L3 --> VISIBLE["用户可见命令"]
    
    L1 -.- NOTE1["认证/平台门控<br/>每次调用重算"]
    L2 -.- NOTE2["Feature Flag / 环境变量<br/>每次调用重算"]
    L3 -.- NOTE3["运行模式门控<br/>按场景静态配置"]
    
    style L1 fill:#ffe6e6,stroke:#333
    style L2 fill:#e6f3ff,stroke:#333
    style L3 fill:#e6ffe6,stroke:#333
```

---

## Layer 1: CommandAvailability -- 认证平台门控

### 类型定义

```typescript
// src/types/command.ts
export type CommandAvailability =
  | 'claude-ai'    // claude.ai OAuth 订阅者（Pro/Max/Team/Enterprise）
  | 'console'      // Console API Key 用户（直接 api.anthropic.com）
```

**设计原则**：

- 没有 `availability` 字段的命令 -- 所有人可见
- 有 `availability` 字段的命令 -- 用户必须匹配**至少一个**列出的认证类型

源码注释对两个概念做了清晰区分：

```typescript
/**
 * This is separate from `isEnabled()`:
 *   - `availability` = who can use this (auth/provider requirement, static)
 *   - `isEnabled()`  = is this turned on right now (GrowthBook, platform, env vars)
 *
 * Commands without `availability` are available everywhere.
 */
```

### meetsAvailabilityRequirement 实现

```typescript
// src/commands.ts
export function meetsAvailabilityRequirement(cmd: Command): boolean {
  if (!cmd.availability) return true
  
  for (const a of cmd.availability) {
    switch (a) {
      case 'claude-ai':
        if (isClaudeAISubscriber()) return true
        break
      case 'console':
        // Console = 直接 1P API 客户（非 3P，非 claude.ai）
        // 排除 Bedrock/Vertex/Foundry 用户和自定义 base URL 用户
        if (
          !isClaudeAISubscriber() &&
          !isUsing3PServices() &&
          isFirstPartyAnthropicBaseUrl()
        ) return true
        break
      default: {
        const _exhaustive: never = a
        void _exhaustive
        break
      }
    }
  }
  return false
}
```

几个关键判定：

| 用户类型 | isClaudeAISubscriber | isUsing3PServices | isFirstPartyAnthropicBaseUrl | 结果 |
|---|---|---|---|---|
| claude.ai Pro/Max/Team | true | false | true | 匹配 `claude-ai` |
| Console API Key | false | false | true | 匹配 `console` |
| Bedrock/Vertex/Foundry | false | true | false | 不匹配任何 |
| 自定义 base URL | false | false | false | 不匹配任何 |

> **设计洞察：穷尽性检查强制维护**  
> `default` 分支中的 `const _exhaustive: never = a` 是 TypeScript 的穷尽性检查惯用法。如果未来添加新的 `CommandAvailability` 值（比如 `'bedrock'`），但忘记在 switch 中处理，编译器会在 `_exhaustive` 的赋值处报错，因为新值不能赋给 `never`。这确保了每次扩展认证类型时，过滤逻辑都会被同步更新。

### 为什么不缓存

`meetsAvailabilityRequirement` 在每次 `getCommands()` 调用时重新执行，源码注释明确说明：

```typescript
/**
 * Not memoized -- auth state can change mid-session (e.g. after /login),
 * so this must be re-evaluated on every getCommands() call.
 */
```

用户执行 `/login` 后，`isClaudeAISubscriber()` 的返回值会改变。如果缓存了可用性结果，新解锁的命令在当前会话中将永远不可见。

---

## Layer 2: isEnabled -- Feature Flag 动态控制

`isEnabled` 是每条命令上的可选回调函数。它与 `availability` 互补：

- `availability` 回答"谁可以用？"
- `isEnabled` 回答"现在开着吗？"

典型用法：

```typescript
// src/commands/compact/index.ts
const compact = {
  type: 'local',
  name: 'compact',
  description: 'Clear conversation history but keep a summary in context.',
  isEnabled: () => !isEnvTruthy(process.env.DISABLE_COMPACT),
  // ...
} satisfies Command
```

```typescript
// src/commands/review.ts
const ultrareview: Command = {
  type: 'local-jsx',
  name: 'ultrareview',
  description: 'Finds and verifies bugs in your branch...',
  isEnabled: () => isUltrareviewEnabled(),  // GrowthBook Feature Flag
  // ...
}
```

过滤发生在 `getCommands()` 中：

```typescript
const baseCommands = allCommands.filter(
  _ => meetsAvailabilityRequirement(_) && isCommandEnabled(_),
)
```

辅助函数处理了 `isEnabled` 缺失的情况：

```typescript
export function isCommandEnabled(cmd: CommandBase): boolean {
  return cmd.isEnabled?.() ?? true   // 未声明 = 默认启用
}
```

---

## Layer 3: 环境过滤 -- Remote 与 Bridge 安全集合

### REMOTE_SAFE_COMMANDS

在 `--remote` 模式下，Claude Code 连接到远程 CCR 实例。本地命令需要严格筛选，只保留不依赖本地文件系统、git、shell 或 IDE 的命令：

```typescript
export const REMOTE_SAFE_COMMANDS: Set<Command> = new Set([
  session,     // 显示 QR 码/URL
  exit,        // 退出 TUI
  clear,       // 清屏
  help,        // 帮助
  theme,       // 终端主题
  color,       // agent 颜色
  vim,         // vim 模式
  cost,        // 会话费用
  usage,       // 使用量
  copy,        // 复制最后消息
  btw,         // 快速笔记
  feedback,    // 反馈
  plan,        // 计划模式
  keybindings, // 快捷键
  statusline,  // 状态栏
  stickers,    // 贴纸
  mobile,      // 手机 QR 码
])
```

源码注释说明了它的双重用途：

```typescript
/**
 * Used in two places:
 * 1. Pre-filtering commands in main.tsx before REPL renders
 *    (prevents race with CCR init)
 * 2. Preserving local-only commands in REPL's handleRemoteInit
 *    after CCR filters
 */
```

第一个用途防止了一个竞态条件：在 CCR 初始化消息到达之前，REPL 已经渲染了本地命令列表。通过预过滤，用户不会在短暂的窗口期看到不该出现的命令。

### BRIDGE_SAFE_COMMANDS

Bridge 是 Claude Code 的远程控制协议，允许手机/Web 客户端发送命令。由于 `local-jsx` 命令渲染 Ink UI，在远程客户端无法显示，所以按类型分级控制：

```typescript
export const BRIDGE_SAFE_COMMANDS: Set<Command> = new Set([
  compact,       // 收缩上下文
  clear,         // 清除对话
  cost,          // 显示费用
  summary,       // 总结对话
  releaseNotes,  // 显示更新日志
  files,         // 列出跟踪文件
])
```

安全判定逻辑：

```typescript
export function isBridgeSafeCommand(cmd: Command): boolean {
  if (cmd.type === 'local-jsx') return false    // JSX 命令一律拦截
  if (cmd.type === 'prompt') return true         // prompt 命令一律放行
  return BRIDGE_SAFE_COMMANDS.has(cmd)            // local 命令查白名单
}
```

```mermaid
graph TD
    CMD["命令到达 Bridge"] --> TYPE{command.type?}
    
    TYPE -->|local-jsx| BLOCK["拦截<br/>（无法渲染 Ink UI）"]
    TYPE -->|prompt| ALLOW["放行<br/>（展开为文本发给模型）"]
    TYPE -->|local| CHECK{"在 BRIDGE_SAFE_COMMANDS 中？"}
    
    CHECK -->|Yes| ALLOW2["放行"]
    CHECK -->|No| BLOCK2["拦截"]
    
    style BLOCK fill:#ffe6e6,stroke:#333
    style BLOCK2 fill:#ffe6e6,stroke:#333
    style ALLOW fill:#e6ffe6,stroke:#333
    style ALLOW2 fill:#e6ffe6,stroke:#333
```

> **设计洞察：默认拒绝，显式允许**  
> Bridge 安全模型采用白名单而非黑名单。源码注释直言："When adding a new 'local' command that should work from mobile, add it here. Default is blocked."新增命令默认不可从远程调用 -- 这是安全设计的黄金法则。特别是 PR #19134 的教训：`/model` 命令从 iOS 发送后弹出了本地的 Ink 选择器界面，导致终端状态混乱。

---

## filterCommandsForRemoteMode

Remote 模式的过滤有一个专门的公共函数：

```typescript
export function filterCommandsForRemoteMode(commands: Command[]): Command[] {
  return commands.filter(cmd => REMOTE_SAFE_COMMANDS.has(cmd))
}
```

这个函数在 `main.tsx` 中被调用，将完整命令列表缩减到 17 条安全命令。

---

## 命令来源的格式化展示

过滤之外，系统还需要在 typeahead、help 等界面标注命令来源：

```typescript
export function formatDescriptionWithSource(cmd: Command): string {
  if (cmd.type !== 'prompt') return cmd.description
  
  if (cmd.kind === 'workflow')    return `${cmd.description} (workflow)`
  if (cmd.source === 'plugin') {
    const pluginName = cmd.pluginInfo?.pluginManifest.name
    if (pluginName) return `(${pluginName}) ${cmd.description}`
    return `${cmd.description} (plugin)`
  }
  if (cmd.source === 'builtin' || cmd.source === 'mcp') return cmd.description
  if (cmd.source === 'bundled')   return `${cmd.description} (bundled)`
  
  return `${cmd.description} (${getSettingSourceName(cmd.source)})`
}
```

**标注逻辑**：

| 来源 | 展示格式 | 示例 |
|------|----------|------|
| builtin | 无后缀 | "Review a pull request" |
| bundled | (bundled) | "Review changed code... (bundled)" |
| plugin (有名称) | (插件名) 前缀 | "(my-plugin) Deploy to prod" |
| plugin (无名称) | (plugin) 后缀 | "Deploy to prod (plugin)" |
| workflow | (workflow) | "Run CI pipeline (workflow)" |
| 其余 SettingSource | (来源名) | "Custom lint (Project)" |

注释特别区分了两个使用场景：用户面向的 UI（用 `formatDescriptionWithSource`）vs 模型面向的提示词（直接用 `cmd.description`）。模型不需要知道命令来自哪里。

---

## 完整的过滤决策树

将三层过滤和环境检查合并为一个完整的决策流程：

```mermaid
graph TD
    START["Command 候选"] --> AV{有 availability?}
    
    AV -->|No| EN{isEnabled()?}
    AV -->|Yes| MEETS{"meetsAvailability<br/>Requirement?"}
    MEETS -->|No| HIDDEN["不可见"]
    MEETS -->|Yes| EN
    
    EN -->|false| HIDDEN
    EN -->|true| ENV{运行环境?}
    
    ENV -->|"正常模式"| VISIBLE["可见"]
    ENV -->|"--remote"| REMOTE{"在 REMOTE_SAFE<br/>_COMMANDS 中？"}
    ENV -->|"Bridge 入站"| BRIDGE{"isBridgeSafe<br/>Command？"}
    
    REMOTE -->|Yes| VISIBLE
    REMOTE -->|No| HIDDEN
    
    BRIDGE -->|Yes| VISIBLE
    BRIDGE -->|No| HIDDEN
    
    style VISIBLE fill:#e6ffe6,stroke:#333
    style HIDDEN fill:#ffe6e6,stroke:#333
```

---

## SkillTool 过滤：哪些命令可被模型调用

SkillTool 对命令有自己的过滤标准，与 `/help` 展示的命令列表不同：

```typescript
// 模型可通过 SkillTool 调用的命令
export const getSkillToolCommands = memoize(
  async (cwd: string): Promise<Command[]> => {
    const allCommands = await getCommands(cwd)
    return allCommands.filter(cmd =>
      cmd.type === 'prompt' &&              // 必须是 prompt 类型
      !cmd.disableModelInvocation &&        // 未禁用模型调用
      cmd.source !== 'builtin' &&           // 排除内置命令
      (cmd.loadedFrom === 'bundled' ||      // bundled skills 始终包含
       cmd.loadedFrom === 'skills' ||       // 文件技能始终包含
       cmd.loadedFrom === 'commands_DEPRECATED' || // 旧格式技能
       cmd.hasUserSpecifiedDescription ||   // 有显式描述
       cmd.whenToUse),                      // 有使用场景说明
    )
  },
)
```

**设计逻辑**：

- `source !== 'builtin'` 排除了 `/review`、`/insights` 等内置 prompt 命令（它们由用户通过 `/` 触发，不应被模型自动调用）
- bundled 和 file skills 无条件包含（它们本身就是为模型设计的）
- plugin/MCP 命令需要有 `description` 或 `whenToUse` 才出现在列表中

另一个过滤器 `getSlashCommandToolSkills` 用于斜杠命令的技能子集（排除了 model-invocable 但包含了 disableModelInvocation 的技能），两者的过滤逻辑有微妙差异：

```typescript
export const getSlashCommandToolSkills = memoize(
  async (cwd: string): Promise<Command[]> => {
    const allCommands = await getCommands(cwd)
    return allCommands.filter(cmd =>
      cmd.type === 'prompt' &&
      cmd.source !== 'builtin' &&
      (cmd.hasUserSpecifiedDescription || cmd.whenToUse) &&
      (cmd.loadedFrom === 'skills' ||
       cmd.loadedFrom === 'plugin' ||
       cmd.loadedFrom === 'bundled' ||
       cmd.disableModelInvocation),  // 注意：包含禁用模型调用的
    )
  },
)
```

---

## 本章小结

命令可用性系统通过三层独立的过滤机制实现了精确控制：

1. **`availability`** -- 基于认证平台的静态门控，每次重算以响应 `/login` 等状态变更
2. **`isEnabled()`** -- 基于 Feature Flag 和环境变量的动态开关
3. **环境白名单** -- `REMOTE_SAFE_COMMANDS` 和 `BRIDGE_SAFE_COMMANDS` 用集合查询实现 O(1) 过滤

核心设计原则是 **默认开放 + 显式限制**（`availability` 和 `isEnabled` 未声明即开放）与 **默认拒绝 + 显式允许**（Bridge/Remote 白名单）的组合。前者减少了大量无条件命令的样板代码，后者确保了远程场景的安全性。

---

[上一篇：4.3 技能系统](./43-skill-system.md) | [下一篇：c05 服务层](../c05-services/README.md)
