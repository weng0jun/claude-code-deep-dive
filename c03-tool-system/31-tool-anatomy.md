# 31 -- 一个工具长什么样？

## 涉及的文件

| 文件 | 行数 | 角色 |
|------|------|------|
| `src/Tool.ts` | 792 | Tool 接口定义、`buildTool` 工厂、类型导出 |
| `src/tools/FileEditTool/FileEditTool.ts` | ~400 | 典型工具实现范例 |
| `src/tools/BashTool/BashTool.tsx` | ~1200 | 最复杂的工具实现 |
| `src/tools/FileReadTool/FileReadTool.ts` | ~800 | 只读工具实现范例 |
| `src/types/tools.ts` | ~100 | 进度数据类型定义 |
| `src/types/permissions.ts` | ~150 | 权限结果类型定义 |

---

## 1. Tool 接口全景

Claude Code 的 42 个内建工具全部实现同一个 TypeScript 接口 `Tool<Input, Output, P>`。这个接口定义在 `src/Tool.ts`，是整个工具系统的类型契约。它有三个泛型参数：

- **Input** -- 工具输入的 Zod schema 类型
- **Output** -- 工具执行结果的数据类型
- **P** -- 工具进度事件的类型（继承自 `ToolProgressData`）

一个完整的 `Tool` 接口包含以下几组方法：

```
Tool 接口方法分组
├── 元数据（name, aliases, searchHint, maxResultSizeChars, strict, shouldDefer）
├── Schema（inputSchema, outputSchema, inputJSONSchema）
├── 生命周期（call, description, prompt, validateInput）
├── 权限（checkPermissions, isReadOnly, isDestructive, isOpenWorld）
├── 并发（isConcurrencySafe, interruptBehavior）
├── UI 渲染（render* 系列，共 10 个方法）
└── 工具函数（getPath, toAutoClassifierInput, mapToolResultToToolResultBlockParam）
```

### 1.1 核心方法签名

`call` 是工具的执行入口：

```typescript
// file: src/Tool.ts:379-385
call(
  args: z.infer<Input>,          // Zod 解析后的类型安全输入
  context: ToolUseContext,        // 运行时上下文（abortController, messages, appState...）
  canUseTool: CanUseToolFn,       // 权限检查回调（供嵌套工具调用时使用）
  parentMessage: AssistantMessage, // 触发此工具的助手消息
  onProgress?: ToolCallProgress<P>, // 进度回调
): Promise<ToolResult<Output>>
```

`ToolResult<T>` 不仅包含数据，还可以携带副作用：

```typescript
// file: src/Tool.ts:321-336
type ToolResult<T> = {
  data: T                        // 工具执行结果
  newMessages?: (UserMessage | AssistantMessage | AttachmentMessage | SystemMessage)[]
  contextModifier?: (context: ToolUseContext) => ToolUseContext  // 修改后续工具的上下文
  mcpMeta?: { ... }              // MCP 协议元数据透传
}
```

> **设计洞察：contextModifier 的单向流动**
>
> `contextModifier` 只在非并发安全的工具上生效（参见 `toolOrchestration.ts` 第 29 行注释："contextModifier is only honored for tools that aren't concurrency safe"）。这确保了并发工具组不会互相覆盖上下文，而串行工具可以链式传递状态。

### 1.2 inputSchema -- Zod 驱动的类型安全

每个工具的 `inputSchema` 都是一个 Zod schema 对象。运行时执行链的第一步就是 `tool.inputSchema.safeParse(input)`（`toolExecution.ts` 第 615 行），失败则立即返回 `InputValidationError` 而不会触及 `call()` 方法。

以 FileEditTool 为例：

```typescript
// file: src/tools/FileEditTool/types.ts（简化）
export const inputSchema = lazySchema(() =>
  z.strictObject({
    file_path: z.string().describe('The absolute path to the file to modify'),
    old_string: z.string().describe('The text to replace'),
    new_string: z.string().describe('The text to replace it with'),
    replace_all: z.boolean().default(false).describe('Replace all occurrences'),
  })
)
```

这里的 `lazySchema` 是一个延迟求值包装器，确保 Zod schema 只在首次访问时构造，避免模块加载时的循环依赖。

> **设计洞察：strictObject 与 fail-closed**
>
> 许多工具使用 `z.strictObject` 而非 `z.object`，这意味着模型传入的额外字段会导致解析失败。BashTool 特别利用了这一点来防御 `_simulatedSedEdit` 字段注入 -- 该字段只能由权限系统内部设置（`toolExecution.ts` 第 760-773 行）。

---

## 2. buildTool -- 工厂函数与安全默认值

所有 42 个工具都不直接构造 Tool 对象，而是通过 `buildTool()` 工厂函数创建。这个函数在 `src/Tool.ts` 第 783-792 行定义：

```typescript
// file: src/Tool.ts:757-769（TOOL_DEFAULTS）
const TOOL_DEFAULTS = {
  isEnabled: () => true,
  isConcurrencySafe: (_input?) => false,   // 假定不安全 -- fail-closed
  isReadOnly: (_input?) => false,           // 假定会写 -- fail-closed
  isDestructive: (_input?) => false,
  checkPermissions: (input, _ctx?) =>
    Promise.resolve({ behavior: 'allow', updatedInput: input }),
  toAutoClassifierInput: (_input?) => '',
  userFacingName: (_input?) => '',
}

// file: src/Tool.ts:783-792
export function buildTool<D extends AnyToolDef>(def: D): BuiltTool<D> {
  return {
    ...TOOL_DEFAULTS,
    userFacingName: () => def.name,
    ...def,                               // 工具定义覆盖默认值
  } as BuiltTool<D>
}
```

> **设计洞察：fail-closed 安全默认值**
>
> `TOOL_DEFAULTS` 的设计遵循 fail-closed 原则：`isConcurrencySafe` 默认为 `false`（强制串行执行），`isReadOnly` 默认为 `false`（触发权限检查）。只有工具显式声明自己是并发安全的或只读的，才能获得优化路径。这意味着新增一个工具时即使忘记实现这些方法，系统也不会产生安全漏洞。

`buildTool` 还配合了一个精巧的类型系统 `BuiltTool<D>`，它在类型层面精确反映了 `{...TOOL_DEFAULTS, ...def}` 的语义：如果工具定义了 `isReadOnly`，最终类型使用定义的签名；否则使用默认值的签名。

```mermaid
graph TD
    A["ToolDef（部分定义）"] --> B["buildTool()"]
    C["TOOL_DEFAULTS"] --> B
    B --> D["Tool（完整实现）"]
    D --> E["getAllBaseTools()"]
    D --> F["getTools()"]
    style C fill:#f9f,stroke:#333
    style B fill:#ff9,stroke:#333
```

---

## 3. 权限模型

每个工具的权限由三层机制控制：

### 3.1 isReadOnly / isDestructive -- 静态声明

```typescript
// FileReadTool -- 只读工具
isReadOnly: () => true

// BashTool -- 取决于命令内容
isReadOnly(input) {
  // 解析命令判断是否只读（ls, cat, grep 等）
}

// FileEditTool -- 显然是写操作
isReadOnly: () => false
isDestructive: () => false  // 不可逆操作需返回 true
```

`isReadOnly` 影响并发调度（只读工具可并行），`isDestructive` 影响 UI 提示。

### 3.2 checkPermissions -- 工具自定义检查

每个工具可以实现自己的 `checkPermissions` 方法，在通用权限系统之前执行工具特有的逻辑：

```typescript
// file: src/Tool.ts:500-503
checkPermissions(
  input: z.infer<Input>,
  context: ToolUseContext,
): Promise<PermissionResult>
```

`PermissionResult` 有三种行为：
- `{ behavior: 'allow', updatedInput }` -- 允许执行，可能修改输入
- `{ behavior: 'deny', message }` -- 拒绝执行
- `{ behavior: 'ask', message }` -- 需要用户确认

### 3.3 validateInput -- 预检查

`validateInput` 在 `checkPermissions` 之前运行，用于快速拒绝明显无效的输入：

```typescript
// file: src/Tool.ts:489-492
validateInput?(
  input: z.infer<Input>,
  context: ToolUseContext,
): Promise<ValidationResult>
```

返回 `{ result: false, message, errorCode }` 时直接短路。BashTool 用它来检查命令安全性，FileEditTool 用它来验证路径合法性。

### 3.4 preparePermissionMatcher -- Hook 规则匹配

```typescript
// file: src/Tool.ts:513-516
preparePermissionMatcher?(
  input: z.infer<Input>,
): Promise<(pattern: string) => boolean>
```

这个方法为 Hook 系统的 `if` 条件匹配提供工具特有的模式解析。例如 BashTool 的实现允许 `Bash(git *)` 这样的模式匹配。

---

## 4. 进度报告系统

长时间运行的工具通过 `onProgress` 回调报告状态：

```typescript
// file: src/Tool.ts:306-309
type ToolProgress<P extends ToolProgressData> = {
  toolUseID: string
  data: P
}
```

不同工具有专门的进度类型：

| 工具 | 进度类型 | 关键字段 |
|------|----------|----------|
| BashTool | `BashProgress` | `stdout`, `stderr`, `command`, `exitCode` |
| AgentTool | `AgentToolProgress` | `tokenCount`, `agentStatus`, `summary` |
| SkillTool | `SkillToolProgress` | `skillName`, `phase` |
| WebSearchTool | `WebSearchProgress` | `searchQuery`, `results` |
| MCPTool | `MCPProgress` | `serverName`, `status` |

进度消息通过 `createProgressMessage()` 封装后写入消息流，UI 层根据工具类型选择不同的 `renderToolUseProgressMessage` 实现来展示。

---

## 5. UI 渲染契约

Tool 接口包含 10 个 `render*` 方法，构成一个完整的 UI 渲染契约：

```
render* 方法族
├── renderToolUseMessage       -- 工具调用时显示（输入参数）
├── renderToolResultMessage    -- 工具完成后显示（输出结果）
├── renderToolUseProgressMessage  -- 执行中显示（进度）
├── renderToolUseQueuedMessage    -- 排队等待时显示
├── renderToolUseRejectedMessage  -- 用户拒绝时显示
├── renderToolUseErrorMessage     -- 执行出错时显示
├── renderToolUseTag              -- 工具标签（超时、模型等元数据）
├── renderGroupedToolUse          -- 并行工具组合显示
├── isResultTruncated             -- 结果是否被截断（控制展开按钮）
└── extractSearchText             -- 文本索引（支持转录搜索）
```

所有 `render*` 方法都返回 `React.ReactNode`，因为 Claude Code 的 UI 基于 React/Ink 构建。大多数方法是可选的 -- 省略意味着使用默认渲染或不渲染。

> **设计洞察：Optional 方法即分层渲染**
>
> `renderToolUseRejectedMessage` 默认回退到 `<FallbackToolUseRejectedMessage />`，而 `renderToolResultMessage` 省略则完全不渲染。这种「有默认回退 vs 无默认回退」的区分让简单工具（如 TodoWriteTool 只更新面板，不需要结果渲染）和复杂工具（如 FileEditTool 需要自定义拒绝时的 diff 展示）都能自然地适配。

---

## 6. 工具延迟加载（Tool Search / Deferred Tools）

当工具数量超过阈值时，Claude Code 启用 ToolSearch 机制。部分工具被标记为 `shouldDefer: true`：

```typescript
// file: src/Tool.ts:439-449
readonly shouldDefer?: boolean    // 延迟加载，需要 ToolSearch 发现
readonly alwaysLoad?: boolean     // 永不延迟，始终出现在 prompt 中
```

延迟工具只向模型发送名称，不发送参数 schema。模型必须先调用 `ToolSearch` 获取完整 schema 后才能调用。如果模型跳过了这一步直接调用延迟工具，`toolExecution.ts` 会检测到 schema 未发送并生成提示：

```typescript
// file: src/services/tools/toolExecution.ts:578-596（简化）
function buildSchemaNotSentHint(tool, messages, tools) {
  if (!isDeferredTool(tool)) return null
  const discovered = extractDiscoveredToolNames(messages)
  if (discovered.has(tool.name)) return null
  return `This tool's schema was not sent to the API...
    Load the tool first: call ToolSearch with query "select:${tool.name}"`
}
```

---

## 7. 其他重要属性

### maxResultSizeChars

控制工具结果的最大字符数。超出限制时结果会被持久化到磁盘，Claude 收到的是预览 + 文件路径：

```typescript
// FileReadTool
maxResultSizeChars: Infinity  // 永不持久化（避免循环 Read -> file -> Read）

// FileEditTool
maxResultSizeChars: 100_000   // 超过 100K 字符时持久化

// BashTool
maxResultSizeChars: 100_000
```

### aliases

支持工具重命名后的向后兼容：

```typescript
// file: src/Tool.ts:368-369
aliases?: string[]  // 旧名字仍可匹配
```

`toolExecution.ts` 第 350-355 行的回退逻辑会在主工具池找不到时，从 `getAllBaseTools()` 中按别名查找。

### toAutoClassifierInput

为安全分类器提供紧凑表示：

```typescript
// BashTool: 返回 `ls -la`（命令摘要）
// FileEditTool: 返回 `/tmp/x: new content`（路径 + 内容）
// 返回 '' 的工具会被分类器跳过
```

---

## 总结

Tool 接口的设计体现了几个核心原则：

1. **类型驱动**：Zod schema 同时服务于运行时验证和 TypeScript 类型推断
2. **fail-closed 默认**：`buildTool` 的默认值总是选择更安全的路径
3. **关注点分离**：权限检查、输入验证、执行逻辑、UI 渲染各有专门方法
4. **渐进式复杂度**：简单工具只需实现少数核心方法，复杂工具可以覆盖全部方法

---

[上一篇: c02 -- 查询引擎](../c02-query-engine/) | [下一篇: 32 -- 工具注册表](32-tool-registry.md)
