# 4.2 命令注册与加载

> **核心问题**：86 个命令目录、15 个独立命令文件、多种技能来源 -- 它们如何汇聚成一个统一的命令列表？

## 涉及的文件

| 文件 | 行数 | 职责 |
|------|------|------|
| `src/commands.ts` | 754 | 命令注册表主文件 |
| `src/skills/loadSkillsDir.ts` | 1086 | 技能目录加载器 |
| `src/skills/bundledSkills.ts` | 220 | 内置技能注册器 |
| `src/skills/bundled/index.ts` | 79 | 内置技能初始化入口 |
| `src/utils/plugins/loadPluginCommands.ts` | -- | 插件命令加载器 |

---

## 架构概览

命令注册遵循 **Registry Pattern + Lazy Loading + Memoization** 的组合模式。整个加载链可以简化为：

```mermaid
graph TD
    GC["getCommands(cwd)"] --> LAC["loadAllCommands(cwd)<br/>memoize by cwd"]
    
    LAC --> GS["getSkills(cwd)"]
    LAC --> GPC["getPluginCommands()"]
    LAC --> GWC["getWorkflowCommands(cwd)"]
    LAC --> CMDS["COMMANDS()"]
    
    GS --> BUNDLED["getBundledSkills()"]
    GS --> BUILTIN_P["getBuiltinPluginSkillCommands()"]
    GS --> SKILL_DIR["getSkillDirCommands(cwd)"]
    GS --> PLUGIN_S["getPluginSkills()"]
    
    GC --> DYN["getDynamicSkills()"]
    GC --> FILTER["meetsAvailabilityRequirement<br/>+ isCommandEnabled"]
    
    FILTER --> RESULT["Command[]"]
    
    style GC fill:#e6f3ff,stroke:#333
    style LAC fill:#fff3e6,stroke:#333
    style FILTER fill:#ffe6e6,stroke:#333
```

---

## COMMANDS()：内置命令的惰性注册

`COMMANDS()` 是系统的核心命令列表，用 `memoize` 包裹确保只构建一次：

```typescript
// src/commands.ts
const COMMANDS = memoize((): Command[] => [
  addDir,
  advisor,
  agents,
  branch,
  // ... 直接 import 的命令
  clear,
  compact,
  config,
  // ... 约 70 个无条件命令
  
  // Feature Gate 控制的命令
  ...(proactive ? [proactive] : []),
  ...(bridge ? [bridge] : []),
  ...(voiceCommand ? [voiceCommand] : []),
  
  // 认证条件命令
  ...(!isUsing3PServices() ? [logout, login()] : []),
  
  // 内部命令（仅 Anthropic 员工）
  ...(process.env.USER_TYPE === 'ant' && !process.env.IS_DEMO
    ? INTERNAL_ONLY_COMMANDS
    : []),
])
```

> **设计洞察：函数而非常量**  
> `COMMANDS` 声明为函数（被 memoize 包裹）而非模块级常量，注释中明确解释了原因："underlying functions read from config, which can't be read at module initialization time"。`isUsing3PServices()` 和 `login()` 等调用依赖运行时配置，如果放在模块顶层，会在配置就绪前被执行。memoize 保证了首次调用后缓存结果，后续调用零开销。

---

## Feature Gate DCE：编译期死代码消除

文件顶部有一段引人注目的条件 require 块：

```typescript
import { feature } from 'bun:bundle'

const proactive =
  feature('PROACTIVE') || feature('KAIROS')
    ? require('./commands/proactive.js').default
    : null

const bridge = feature('BRIDGE_MODE')
  ? require('./commands/bridge/index.js').default
  : null

const voiceCommand = feature('VOICE_MODE')
  ? require('./commands/voice/index.js').default
  : null
```

`feature()` 是 Bun bundler 的编译期 API -- 在构建时被替换为 `true` 或 `false` 字面量。当 `feature('VOICE_MODE')` 编译为 `false` 时，整个 `require('./commands/voice/index.js')` 分支被 Tree Shaking 删除。这意味着：

- **外部构建**（非 Anthropic 员工版本）不包含实验性命令的代码
- **内部构建**包含全部命令，但可通过运行时 flag 控制可见性
- **零运行时开销**：不满足 feature gate 的命令连模块都不会被加载

统计 `src/commands.ts` 中的 feature gate 命令：

| Feature Flag | 命令 | 说明 |
|---|---|---|
| `PROACTIVE` / `KAIROS` | proactive | 主动式 AI 助手 |
| `KAIROS` / `KAIROS_BRIEF` | briefCommand | 简报命令 |
| `KAIROS` | assistantCommand | 助手模式 |
| `BRIDGE_MODE` | bridge | 远程控制桥接 |
| `DAEMON` + `BRIDGE_MODE` | remoteControlServerCommand | 远程控制服务器 |
| `VOICE_MODE` | voiceCommand | 语音模式 |
| `HISTORY_SNIP` | forceSnip | 历史裁剪 |
| `WORKFLOW_SCRIPTS` | workflowsCmd | 工作流脚本 |
| `CCR_REMOTE_SETUP` | webCmd | 远程设置 |
| `ULTRAPLAN` | ultraplan | 超级计划 |
| `TORCH` | torch | Torch 功能 |
| `UDS_INBOX` | peersCmd | 对等通信 |
| `FORK_SUBAGENT` | forkCmd | 子 agent 分叉 |
| `BUDDY` | buddy | Buddy 功能 |

共 14 个 feature-gated 命令。

---

## INTERNAL_ONLY_COMMANDS：内部专用命令

一个单独的数组收集了仅 Anthropic 员工可见的命令：

```typescript
export const INTERNAL_ONLY_COMMANDS = [
  backfillSessions,
  breakCache,
  bughunter,
  commit,
  commitPushPr,
  ctx_viz,
  goodClaude,
  issue,
  initVerifiers,
  ...(forceSnip ? [forceSnip] : []),
  mockLimits,
  bridgeKick,
  version,
  ...(ultraplan ? [ultraplan] : []),
  ...(subscribePr ? [subscribePr] : []),
  resetLimits,
  resetLimitsNonInteractive,
  onboarding,
  share,
  summary,
  teleport,
  antTrace,
  perfIssue,
  env,
  oauthRefresh,
  debugToolCall,
  agentsPlatform,
  autofixPr,
].filter(Boolean)
```

通过 `process.env.USER_TYPE === 'ant' && !process.env.IS_DEMO` 在运行时控制注入。注意 `filter(Boolean)` 的尾部调用 -- 因为 `agentsPlatform` 本身也是条件加载的（`process.env.USER_TYPE === 'ant' ? require(...) : null`），需要过滤掉 `null` 值。

---

## loadAllCommands()：全量加载与合并

`loadAllCommands` 是命令系统的核心聚合点，按 cwd 缓存：

```typescript
const loadAllCommands = memoize(async (cwd: string): Promise<Command[]> => {
  const [
    { skillDirCommands, pluginSkills, bundledSkills, builtinPluginSkills },
    pluginCommands,
    workflowCommands,
  ] = await Promise.all([
    getSkills(cwd),              // 技能类命令（4 种来源）
    getPluginCommands(),          // 插件注册的命令
    getWorkflowCommands          // workflow 脚本生成的命令
      ? getWorkflowCommands(cwd)
      : Promise.resolve([]),
  ])

  return [
    ...bundledSkills,            // 内置技能优先
    ...builtinPluginSkills,      // 内置插件技能
    ...skillDirCommands,         // 文件系统技能
    ...workflowCommands,         // Workflow 命令
    ...pluginCommands,           // 第三方插件命令
    ...pluginSkills,             // 第三方插件技能
    ...COMMANDS(),               // 内置命令放在最后
  ]
})
```

**合并顺序的意义**：数组的顺序决定了 `findCommand` 的匹配优先级。bundled skills 排在最前，COMMANDS() 排在最后，这意味着用户自定义的技能可以"覆盖"同名的内置命令。

---

## getCommands()：带过滤的公共接口

`getCommands` 是外部消费者调用的入口。注意它与 `loadAllCommands` 的分工：

```typescript
export async function getCommands(cwd: string): Promise<Command[]> {
  const allCommands = await loadAllCommands(cwd)
  
  // 动态发现的技能（文件操作时自动发现）
  const dynamicSkills = getDynamicSkills()
  
  // 过滤：可用性 + 启用状态
  const baseCommands = allCommands.filter(
    _ => meetsAvailabilityRequirement(_) && isCommandEnabled(_),
  )
  
  if (dynamicSkills.length === 0) {
    return baseCommands
  }
  
  // 去重：动态技能不覆盖已有命令
  const baseCommandNames = new Set(baseCommands.map(c => c.name))
  const uniqueDynamicSkills = dynamicSkills.filter(
    s => !baseCommandNames.has(s.name)
      && meetsAvailabilityRequirement(s)
      && isCommandEnabled(s),
  )
  
  // 插入位置：内置命令之前
  const builtInNames = new Set(COMMANDS().map(c => c.name))
  const insertIndex = baseCommands.findIndex(c => builtInNames.has(c.name))
  
  return [
    ...baseCommands.slice(0, insertIndex),
    ...uniqueDynamicSkills,
    ...baseCommands.slice(insertIndex),
  ]
}
```

> **设计洞察：加载缓存但过滤不缓存**  
> `loadAllCommands` 被 memoize（磁盘 I/O 昂贵），但 `getCommands` 每次调用都重新执行 `meetsAvailabilityRequirement` 和 `isCommandEnabled` 过滤。源码注释解释："auth state can change mid-session (e.g. after /login)"。用户执行 `/login` 后认证状态改变，某些命令的可见性需要立即更新，所以过滤逻辑不能缓存。

---

## Lazy Load 模式的三个层次

命令系统的懒加载贯穿三个层次：

```
层次 1: Feature Gate DCE（编译期）
  feature('VOICE_MODE') ? require(...) : null
  不满足条件 → 代码被物理删除

层次 2: COMMANDS() memoize（首次调用）
  memoize(() => [...]) 
  模块加载时不执行 → getCommands 首次调用时构建

层次 3: load()（用户调用时）
  load: () => import('./clear.js')
  命令元数据已知 → 实现代码按需加载
```

**特殊案例 -- `/insights` 的 Lazy Shim**：

```typescript
// src/commands.ts
// insights.ts is 113KB (3200 lines, includes diffLines/html rendering).
// Lazy shim defers the heavy module until /insights is actually invoked.
const usageReport: Command = {
  type: 'prompt',
  name: 'insights',
  description: 'Generate a report analyzing your Claude Code sessions',
  contentLength: 0,
  progressMessage: 'analyzing your sessions',
  source: 'builtin',
  async getPromptForCommand(args, context) {
    const real = (await import('./commands/insights.js')).default
    if (real.type !== 'prompt') throw new Error('unreachable')
    return real.getPromptForCommand(args, context)
  },
}
```

113KB 的 `insights.ts`（3200 行）通过一个轻量的 shim 对象延迟加载。shim 只包含元数据，`getPromptForCommand` 在首次调用时才 `import()` 完整模块。

---

## 缓存失效策略

命令系统维护了多层 memoize 缓存，需要协调失效：

```typescript
// 仅清除命令列表缓存，不清除技能缓存
export function clearCommandMemoizationCaches(): void {
  loadAllCommands.cache?.clear?.()
  getSkillToolCommands.cache?.clear?.()
  getSlashCommandToolSkills.cache?.clear?.()
  clearSkillIndexCache?.()     // 外层搜索索引也要清除
}

// 全量清除：命令 + 插件 + 技能
export function clearCommandsCache(): void {
  clearCommandMemoizationCaches()
  clearPluginCommandCache()
  clearPluginSkillsCache()
  clearSkillCaches()
}
```

注释中特别指出了一个微妙的问题：`getSkillIndex` 是建立在 `getSkillToolCommands` 之上的外层 memoize。如果只清除内层缓存（`getSkillToolCommands`）而不清除外层（`getSkillIndex`），lodash memoize 会直接返回外层的缓存值，根本不会触及已清除的内层。所以 `clearSkillIndexCache` 必须显式调用。

---

## 命令查找

三个查找函数覆盖了不同的调用场景：

```typescript
// 查找命令（返回 undefined 或 Command）
export function findCommand(
  commandName: string,
  commands: Command[],
): Command | undefined {
  return commands.find(
    _ => _.name === commandName
      || getCommandName(_) === commandName
      || _.aliases?.includes(commandName),
  )
}

// 判断命令是否存在
export function hasCommand(commandName: string, commands: Command[]): boolean {
  return findCommand(commandName, commands) !== undefined
}

// 获取命令（不存在则抛出 ReferenceError）
export function getCommand(commandName: string, commands: Command[]): Command {
  const command = findCommand(commandName, commands)
  if (!command) {
    throw ReferenceError(
      `Command ${commandName} not found. Available commands: ${commands
        .map(_ => { /* 格式化可用命令列表 */ })
        .sort(...)
        .join(', ')}`,
    )
  }
  return command
}
```

查找优先级：`name` > `userFacingName()` > `aliases`。

---

## builtInCommandNames：快速集合查询

为了避免每次判断"是否内置命令"都遍历数组，系统维护了一个 memoized 的 Set：

```typescript
export const builtInCommandNames = memoize(
  (): Set<string> =>
    new Set(COMMANDS().flatMap(_ => [_.name, ...(_.aliases ?? [])])),
)
```

这个 Set 在 SkillTool 中被频繁使用，用于决定是否对命令名脱敏（非内置命令在遥测中被替换为 `'custom'`）。

---

## 本章小结

命令注册系统的设计核心是 **分层惰性加载**：

1. Feature Gate DCE 在编译期消除不需要的命令代码
2. `COMMANDS()` 的 memoize 将构建推迟到首次需要时
3. 每个命令的 `load()` 将实现代码推迟到用户调用时
4. `loadAllCommands` 的 memoize 将磁盘 I/O 缓存到进程生命周期
5. `getCommands` 的过滤在每次调用时都重新执行，保证认证状态实时生效

这种设计在冷启动时只需加载命令元数据（名称、描述、类型），而将 113KB 的 insights 模块、交互式 UI 组件、远程技能加载器等重依赖全部推迟到真正需要的时刻。

---

[上一篇：4.1 命令类型与接口](./41-command-types.md) | [下一篇：4.3 技能系统](./43-skill-system.md)
