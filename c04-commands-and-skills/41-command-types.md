# 4.1 命令类型与接口

> **核心问题**：Claude Code 的斜杠命令有哪些类型？它们的接口契约如何定义？

## 涉及的文件

| 文件 | 行数 | 职责 |
|------|------|------|
| `src/types/command.ts` | 217 | Command 类型系统的集中定义 |
| `src/commands.ts` | 754 | 命令注册表与类型重导出 |
| `src/commands/clear/index.ts` | 19 | local 命令典型实现 |
| `src/commands/config/index.ts` | 10 | local-jsx 命令典型实现 |
| `src/commands/review.ts` | 57 | prompt 命令典型实现 |

---

## 三种命令类型

Claude Code 的斜杠命令系统建立在一个联合类型之上。每条命令都由 **公共基座 `CommandBase`** 加上 **三种执行方式之一** 组成：

```
Command = CommandBase & (LocalCommand | LocalJSXCommand | PromptCommand)
```

三种类型的核心差异在于 **谁执行、返回什么**：

| 类型 | 执行者 | 返回内容 | 典型用途 |
|------|--------|----------|----------|
| `local` | TypeScript 函数 | 文本结果 / compact 结果 / skip | 状态变更、数据清理 |
| `local-jsx` | React/Ink 组件 | JSX 节点 | 交互式 UI（配置面板、文件选择器） |
| `prompt` | 模型（LLM） | ContentBlockParam[] | 技能指令、代码审查、提交 |

---

## CommandBase：公共基座

所有命令共享的元数据定义在 `CommandBase` 中：

```typescript
// src/types/command.ts (简化)
export type CommandBase = {
  name: string                           // 命令名，如 "clear"、"review"
  description: string                    // 用户可见的描述
  aliases?: string[]                     // 别名，如 clear 的 ["reset", "new"]
  availability?: CommandAvailability[]   // 认证/平台门控
  isEnabled?: () => boolean              // 动态启用/禁用（Feature Flag）
  isHidden?: boolean                     // 是否从 typeahead 和 help 隐藏
  loadedFrom?: LoadedFrom                // 来源标记
  whenToUse?: string                     // 模型可见的使用场景描述
  disableModelInvocation?: boolean       // 禁止模型通过 SkillTool 调用
  userInvocable?: boolean                // 用户是否可以输入 /name 调用
  immediate?: boolean                    // 是否跳过队列立即执行
  kind?: 'workflow'                      // 区分 workflow 类型命令
  // ...
}
```

两个辅助函数避免了调用方重复编写 null-check 逻辑：

```typescript
export function getCommandName(cmd: CommandBase): string {
  return cmd.userFacingName?.() ?? cmd.name
}

export function isCommandEnabled(cmd: CommandBase): boolean {
  return cmd.isEnabled?.() ?? true
}
```

> **设计洞察：默认值内联于辅助函数**  
> `isEnabled` 默认为 `true`、`isHidden` 默认为 `false` -- 这些默认值不在类型上用 `= true` 表达，而是分散在辅助函数和消费端。这是有意为之：只有需要条件启用的命令才声明 `isEnabled`，避免了几十条无条件命令都写 `isEnabled: () => true` 的冗余。

---

## LocalCommand：本地文本命令

`local` 命令在 Node/Bun 进程内执行，返回纯文本结果：

```typescript
type LocalCommand = {
  type: 'local'
  supportsNonInteractive: boolean        // 是否支持非交互模式（CI/headless）
  load: () => Promise<LocalCommandModule> // 懒加载实现模块
}

type LocalCommandModule = {
  call: (args: string, context: LocalJSXCommandContext)
    => Promise<LocalCommandResult>
}
```

返回类型是一个三路联合：

```typescript
type LocalCommandResult =
  | { type: 'text'; value: string }        // 正常文本输出
  | { type: 'compact'; compactionResult: CompactionResult; displayText?: string }
  | { type: 'skip' }                       // 不显示任何内容
```

**典型实现 -- `/clear`**：

```typescript
// src/commands/clear/index.ts
const clear = {
  type: 'local',
  name: 'clear',
  description: 'Clear conversation history and free up context',
  aliases: ['reset', 'new'],
  supportsNonInteractive: false,
  load: () => import('./clear.js'),   // 懒加载
} satisfies Command
```

注意 `load` 使用动态 `import()` -- 命令的实际逻辑（清除缓存、重置状态）直到用户输入 `/clear` 时才被加载。这是整个命令系统贯穿的 **Lazy Require** 模式。

---

## LocalJSXCommand：交互式 UI 命令

`local-jsx` 命令返回 React/Ink 组件，用于渲染交互式终端界面：

```typescript
type LocalJSXCommand = {
  type: 'local-jsx'
  load: () => Promise<LocalJSXCommandModule>
}

type LocalJSXCommandModule = {
  call: (
    onDone: LocalJSXCommandOnDone,
    context: ToolUseContext & LocalJSXCommandContext,
    args: string,
  ) => Promise<React.ReactNode>
}
```

与 `local` 命令的关键区别：

1. **返回 JSX** 而非文本 -- 可以渲染列表、表单、选择器等交互控件
2. **通过 `onDone` 回调** 通知完成 -- UI 组件可以在用户交互后异步完成
3. **不声明 `supportsNonInteractive`** -- JSX 命令本质上需要终端交互

**`onDone` 回调签名**：

```typescript
type LocalJSXCommandOnDone = (
  result?: string,
  options?: {
    display?: 'skip' | 'system' | 'user'  // 结果的显示方式
    shouldQuery?: boolean                   // 完成后是否向模型发送查询
    metaMessages?: string[]                 // 模型可见但用户隐藏的元消息
    nextInput?: string                      // 自动填充下一条输入
    submitNextInput?: boolean               // 自动提交下一条输入
  },
) => void
```

**典型实现 -- `/config`**：

```typescript
// src/commands/config/index.ts
const config = {
  aliases: ['settings'],
  type: 'local-jsx',
  name: 'config',
  description: 'Open config panel',
  load: () => import('./config.js'),
} satisfies Command
```

> **设计洞察：Bridge 安全性与 local-jsx 的天然互斥**  
> 在 `isBridgeSafeCommand` 的实现中，`local-jsx` 类型被无条件拦截（`return false`）。原因是 JSX 命令渲染 Ink 终端 UI，而远程客户端（手机/Web）无法呈现这些组件。这使得命令类型本身就成为了一道安全边界 -- 无需逐个命令配置。

---

## PromptCommand：模型驱动命令

`prompt` 命令是技能系统的核心。它们不执行本地逻辑，而是生成一段提示词注入到对话中，由模型完成实际工作：

```typescript
type PromptCommand = {
  type: 'prompt'
  progressMessage: string                 // 执行时显示的进度文本
  contentLength: number                   // 内容长度（用于 token 估算）
  source: SettingSource | 'builtin' | 'mcp' | 'plugin' | 'bundled'
  argNames?: string[]                     // 命名参数列表
  allowedTools?: string[]                 // 此技能允许使用的工具
  model?: string                          // 模型覆盖
  context?: 'inline' | 'fork'            // 执行上下文
  agent?: string                          // fork 模式下的 agent 类型
  effort?: EffortValue                    // 推理努力程度
  hooks?: HooksSettings                   // 技能专属 hooks
  paths?: string[]                        // 条件激活的文件路径 glob
  skillRoot?: string                      // 技能资源的基目录
  getPromptForCommand(                    // 核心方法：生成提示词
    args: string,
    context: ToolUseContext,
  ): Promise<ContentBlockParam[]>
}
```

**典型实现 -- `/review`**：

```typescript
// src/commands/review.ts (简化)
const review: Command = {
  type: 'prompt',
  name: 'review',
  description: 'Review a pull request',
  progressMessage: 'reviewing pull request',
  contentLength: 0,
  source: 'builtin',
  async getPromptForCommand(args) {
    return [{ type: 'text', text: LOCAL_REVIEW_PROMPT(args) }]
  },
}
```

`getPromptForCommand` 返回 `ContentBlockParam[]` -- 与 Anthropic API 的消息格式对齐。这意味着一个技能可以包含文本、图片、甚至工具调用结果等多种内容块。

---

## 命令上下文对象

命令执行时接收的 context 对象携带了完整的运行时信息：

```typescript
type LocalJSXCommandContext = ToolUseContext & {
  canUseTool?: CanUseToolFn             // 工具权限检查
  setMessages: (updater) => void        // 修改对话消息
  options: {
    dynamicMcpConfig?: Record<string, ScopedMcpServerConfig>
    ideInstallationStatus: IDEExtensionInstallationStatus | null
    theme: ThemeName
  }
  onChangeAPIKey: () => void            // API Key 变更回调
  onChangeDynamicMcpConfig?: (config) => void
  onInstallIDEExtension?: (ide: IdeType) => void
  resume?: (sessionId, log, entrypoint) => Promise<void>
}
```

`local` 和 `local-jsx` 共享此上下文类型，而 `prompt` 命令使用更轻量的 `ToolUseContext`。

---

## 命令执行模式与类型的对应关系

```mermaid
graph TD
    USER["/command args"] --> PARSE[解析命令名 + 参数]
    PARSE --> LOOKUP["findCommand(name, commands)"]
    LOOKUP --> TYPE{command.type?}
    
    TYPE -->|local| LOCAL["load() -> call(args, ctx)"]
    LOCAL --> TEXT_RESULT["LocalCommandResult"]
    TEXT_RESULT --> DISPLAY_TEXT["显示文本 / compact / skip"]
    
    TYPE -->|local-jsx| JSX["load() -> call(onDone, ctx, args)"]
    JSX --> RENDER["渲染 Ink 组件"]
    RENDER --> ONDONE["onDone(result, options)"]
    
    TYPE -->|prompt| PROMPT["getPromptForCommand(args, ctx)"]
    PROMPT --> INJECT["注入 ContentBlockParam[] 到对话"]
    INJECT --> MODEL["模型处理提示词"]
    
    style TYPE fill:#f0f0f0,stroke:#333
    style LOCAL fill:#e6f3ff,stroke:#333
    style JSX fill:#fff3e6,stroke:#333
    style PROMPT fill:#e6ffe6,stroke:#333
```

---

## `satisfies Command` 的类型安全保障

每个命令声明的末尾都使用 TypeScript 4.9 的 `satisfies` 操作符：

```typescript
const clear = {
  type: 'local',
  name: 'clear',
  // ...
} satisfies Command
```

`satisfies` 与 `as Command` 的区别在于：`satisfies` 既检查类型兼容性，又保留字面类型推断。这意味着 `clear.type` 的类型是 `'local'` 而非 `string`，下游代码可以安全地做类型窄化。

---

## 本章小结

Claude Code 通过三种命令类型覆盖了从纯文本操作到交互式 UI 再到 AI 驱动技能的全部场景。类型系统的设计决策体现了几个一致的原则：

- **懒加载一致性**：三种类型都通过 `load()` 或 `getPromptForCommand` 延迟加载重依赖
- **类型即安全边界**：`local-jsx` 在 Bridge 场景被类型级别拦截，而非运行时检查
- **默认值最小化**：只有需要条件启用的命令才声明 `isEnabled`，零配置命令零冗余

---

[上一篇：c03 工具系统](../c03-tools/README.md) | [下一篇：4.2 命令注册与加载](./42-command-registry.md)
