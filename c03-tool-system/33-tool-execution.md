# 33 -- 工具执行引擎

## 涉及的文件

| 文件 | 行数 | 角色 |
|------|------|------|
| `src/services/tools/toolExecution.ts` | 1746 | 单工具执行：验证、权限、调用、Hook 触发 |
| `src/services/tools/toolOrchestration.ts` | 189 | 批量工具编排：分区 + 串行/并发调度 |
| `src/services/tools/StreamingToolExecutor.ts` | 531 | 流式工具执行器：边接收边执行 |
| `src/services/tools/toolHooks.ts` | 651 | PreToolUse / PostToolUse Hook 运行器 |
| `src/utils/stream.ts` | ~100 | Stream 工具类（进度事件桥接） |

---

## 1. 执行引擎全景

当模型在一个 turn 中返回若干 `tool_use` block 时，执行引擎负责：验证输入、检查权限、调度并发、执行工具、触发 Hook、收集结果。这个过程涉及四个文件的协作：

```mermaid
sequenceDiagram
    participant Q as query.ts
    participant O as toolOrchestration.ts
    participant E as toolExecution.ts
    participant H as toolHooks.ts
    participant T as Tool.call()

    Q->>O: runTools(toolUseBlocks)
    O->>O: partitionToolCalls()
    
    loop 每个 Batch
        alt 并发安全 batch
            O->>E: runToolUse() x N 并发
        else 串行 batch
            O->>E: runToolUse() 逐个
        end
    end

    E->>E: safeParse(input)
    E->>E: validateInput()
    E->>H: runPreToolUseHooks()
    E->>E: resolveHookPermissionDecision()
    E->>E: canUseTool() / checkPermissions()
    E->>T: tool.call(input, context)
    T-->>E: ToolResult
    E->>H: runPostToolUseHooks()
    E-->>O: MessageUpdate[]
    O-->>Q: yield messages
```

---

## 2. toolOrchestration.ts -- 分区与调度

### 2.1 partitionToolCalls -- 按并发安全性分区

`partitionToolCalls`（第 91-116 行）将模型返回的工具调用序列分成若干 Batch：

```typescript
// file: src/services/tools/toolOrchestration.ts:84-116（简化）
type Batch = { isConcurrencySafe: boolean; blocks: ToolUseBlock[] }

function partitionToolCalls(
  toolUseMessages: ToolUseBlock[],
  toolUseContext: ToolUseContext,
): Batch[] {
  return toolUseMessages.reduce((acc: Batch[], toolUse) => {
    const tool = findToolByName(toolUseContext.options.tools, toolUse.name)
    const parsedInput = tool?.inputSchema.safeParse(toolUse.input)
    const isConcurrencySafe = parsedInput?.success
      ? (() => {
          try {
            return Boolean(tool?.isConcurrencySafe(parsedInput.data))
          } catch {
            return false  // 解析失败 -> 保守处理为不安全
          }
        })()
      : false

    // 相邻的并发安全工具合并为一个 batch
    if (isConcurrencySafe && acc[acc.length - 1]?.isConcurrencySafe) {
      acc[acc.length - 1]!.blocks.push(toolUse)
    } else {
      acc.push({ isConcurrencySafe, blocks: [toolUse] })
    }
    return acc
  }, [])
}
```

分区规则：
- 连续的并发安全工具合并为一个 batch（并行执行）
- 每个非并发安全工具独占一个 batch（串行执行）
- `isConcurrencySafe` 抛异常时保守地视为不安全

> **设计洞察：运行时输入决定并发性**
>
> `isConcurrencySafe` 接受 `input` 参数，这意味着同一个工具的不同调用可能有不同的并发属性。例如 BashTool，`ls` 是只读并发安全的，而 `rm -rf` 显然不是。分区在 `safeParse` 之后进行，确保输入已经过验证。

### 2.2 runTools -- 主入口

```typescript
// file: src/services/tools/toolOrchestration.ts:19-82（简化）
export async function* runTools(
  toolUseMessages: ToolUseBlock[],
  assistantMessages: AssistantMessage[],
  canUseTool: CanUseToolFn,
  toolUseContext: ToolUseContext,
): AsyncGenerator<MessageUpdate, void> {
  let currentContext = toolUseContext
  for (const { isConcurrencySafe, blocks } of partitionToolCalls(...)) {
    if (isConcurrencySafe) {
      // 并发执行，排队 contextModifier 到 batch 结束后再应用
      for await (const update of runToolsConcurrently(blocks, ...)) {
        yield { message: update.message, newContext: currentContext }
      }
      // batch 完成后按工具顺序应用 contextModifier
      for (const block of blocks) { /* apply modifiers */ }
    } else {
      // 串行执行，每个工具的 contextModifier 立即生效
      for await (const update of runToolsSerially(blocks, ...)) {
        if (update.newContext) currentContext = update.newContext
        yield { message: update.message, newContext: currentContext }
      }
    }
  }
}
```

### 2.3 并发控制

并发执行使用 `all()` 工具函数（来自 `src/utils/generators.ts`），它是一个带最大并发度的 AsyncGenerator 合并器：

```typescript
// file: src/services/tools/toolOrchestration.ts:152-177（简化）
async function* runToolsConcurrently(...) {
  yield* all(
    toolUseMessages.map(async function* (toolUse) {
      yield* runToolUse(toolUse, ...)
      markToolUseAsComplete(toolUseContext, toolUse.id)
    }),
    getMaxToolUseConcurrency(),  // 默认 10，可通过环境变量覆盖
  )
}

function getMaxToolUseConcurrency(): number {
  return parseInt(process.env.CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY || '', 10) || 10
}
```

---

## 3. StreamingToolExecutor -- 边流式接收边执行

`toolOrchestration.ts` 的 `runTools` 假定所有 tool_use block 已经完整接收。`StreamingToolExecutor`（531 行）则支持**边流式接收 tool_use block 边开始执行**：

```typescript
// file: src/services/tools/StreamingToolExecutor.ts:40-44
export class StreamingToolExecutor {
  private tools: TrackedTool[] = []
  private toolUseContext: ToolUseContext
  private hasErrored = false
  private siblingAbortController: AbortController
  private discarded = false
```

### 3.1 核心状态机

每个 TrackedTool 经历四个状态：

```mermaid
stateDiagram-v2
    [*] --> queued: addTool()
    queued --> executing: canExecuteTool() = true
    executing --> completed: 执行完毕
    completed --> yielded: getCompletedResults()

    queued --> completed: abort / discard
    executing --> completed: abort / error
```

### 3.2 并发控制逻辑

```typescript
// file: src/services/tools/StreamingToolExecutor.ts:129-135
private canExecuteTool(isConcurrencySafe: boolean): boolean {
  const executingTools = this.tools.filter(t => t.status === 'executing')
  return (
    executingTools.length === 0 ||
    (isConcurrencySafe && executingTools.every(t => t.isConcurrencySafe))
  )
}
```

规则简明：要么没有工具在执行，要么当前工具和所有正在执行的工具都是并发安全的。

### 3.3 Bash 错误级联中止

```typescript
// file: src/services/tools/StreamingToolExecutor.ts:357-364
if (isErrorResult) {
  // 只有 Bash 错误会级联中止兄弟工具
  // Bash 命令通常有隐式依赖链（mkdir 失败 -> 后续命令无意义）
  // Read/WebFetch 等是独立的，一个失败不应影响其他
  if (tool.block.name === BASH_TOOL_NAME) {
    this.hasErrored = true
    this.siblingAbortController.abort('sibling_error')
  }
}
```

> **设计洞察：选择性级联中止**
>
> 只有 BashTool 的错误会触发兄弟工具的级联中止。这基于一个实践观察：Bash 命令之间常有隐式依赖（`mkdir a && cp b a/` -- 第一个失败则第二个毫无意义），而 FileRead/WebFetch 等工具的调用通常是独立的。`siblingAbortController` 是 `toolUseContext.abortController` 的子控制器，中止它不会影响整个查询轮次。

### 3.4 用户中断处理

```typescript
// file: src/services/tools/StreamingToolExecutor.ts:233-241
private getToolInterruptBehavior(tool: TrackedTool): 'cancel' | 'block' {
  const definition = findToolByName(this.toolDefinitions, tool.block.name)
  if (!definition?.interruptBehavior) return 'block'  // 默认阻塞
  try {
    return definition.interruptBehavior()
  } catch {
    return 'block'
  }
}
```

当用户在工具执行中提交新消息时，`interruptBehavior` 决定工具是被取消（`'cancel'`）还是继续执行（`'block'`，默认）。

---

## 4. toolExecution.ts -- 单工具执行流水线

`runToolUse`（第 337-490 行）是单个工具的执行入口，它调用 `checkPermissionsAndCallTool` 完成完整的执行流水线。

### 4.1 工具查找与回退

```typescript
// file: src/services/tools/toolExecution.ts:345-355（简化）
let tool = findToolByName(toolUseContext.options.tools, toolName)
if (!tool) {
  // 回退：检查是否是已废弃工具的别名调用
  const fallbackTool = findToolByName(getAllBaseTools(), toolName)
  if (fallbackTool && fallbackTool.aliases?.includes(toolName)) {
    tool = fallbackTool
  }
}
```

### 4.2 执行流水线（checkPermissionsAndCallTool）

这个函数是整个文件的核心，长约 1150 行（第 599-1745 行）。下面是关键阶段：

**阶段 1 -- Zod 输入验证**

```typescript
// file: src/services/tools/toolExecution.ts:615-616
const parsedInput = tool.inputSchema.safeParse(input)
if (!parsedInput.success) {
  // 附加 schema-not-sent 提示（延迟工具的特殊处理）
  const schemaHint = buildSchemaNotSentHint(tool, messages, tools)
  // 返回 InputValidationError
}
```

**阶段 2 -- 工具自定义验证**

```typescript
// file: src/services/tools/toolExecution.ts:683-684
const isValidCall = await tool.validateInput?.(parsedInput.data, toolUseContext)
if (isValidCall?.result === false) { /* 返回错误 */ }
```

**阶段 3 -- 投机性分类器启动**

```typescript
// file: src/services/tools/toolExecution.ts:741-752
if (tool.name === BASH_TOOL_NAME && parsedInput.data && 'command' in parsedInput.data) {
  // 提前启动 Bash 命令的安全分类器
  // 与 PreToolUse hooks 和 deny/ask 分类器并行运行
  startSpeculativeClassifierCheck(...)
}
```

**阶段 4 -- 输入反填充（backfill）**

```typescript
// file: src/services/tools/toolExecution.ts:784-793
// 为 hooks/canUseTool 创建浅拷贝并执行 backfillObservableInput
// 但不影响 call() 收到的原始输入
let callInput = processedInput
const backfilledClone = tool.backfillObservableInput && ...
  ? ({ ...processedInput }) : null
if (backfilledClone) {
  tool.backfillObservableInput!(backfilledClone)
  processedInput = backfilledClone  // hooks 看到反填充后的输入
}
```

**阶段 5 -- PreToolUse Hooks**

```typescript
// file: src/services/tools/toolExecution.ts:800-862
for await (const result of runPreToolUseHooks(...)) {
  switch (result.type) {
    case 'hookPermissionResult': hookPermissionResult = result.hookPermissionResult; break
    case 'hookUpdatedInput': processedInput = result.updatedInput; break
    case 'preventContinuation': shouldPreventContinuation = true; break
    case 'stop': return resultingMessages  // Hook 中止了执行
  }
}
```

**阶段 6 -- 权限决策**

```typescript
// file: src/services/tools/toolExecution.ts:921-931
const resolved = await resolveHookPermissionDecision(
  hookPermissionResult, tool, processedInput,
  toolUseContext, canUseTool, assistantMessage, toolUseID,
)
const permissionDecision = resolved.decision
```

`resolveHookPermissionDecision`（定义在 `toolHooks.ts` 第 332-433 行）封装了一个关键不变量：

```
Hook 的 'allow' 不能绕过 settings.json 的 deny/ask 规则
```

具体逻辑：

```mermaid
graph TD
    A["Hook 返回 allow"] --> B{"deny/ask rule 存在?"}
    B -->|"deny rule"| C["拒绝（deny 胜出）"]
    B -->|"ask rule"| D["弹出权限对话框"]
    B -->|"无规则"| E["允许"]
    
    F["Hook 返回 deny"] --> G["直接拒绝"]
    
    H["Hook 无决策 / ask"] --> I["正常权限流程"]
    
    style C fill:#fdd
    style G fill:#fdd
    style E fill:#dfd
```

**阶段 7 -- 工具执行**

```typescript
// file: src/services/tools/toolExecution.ts:1207-1222（简化）
const result = await tool.call(
  callInput,
  { ...toolUseContext, toolUseId: toolUseID, userModified: permissionDecision.userModified ?? false },
  canUseTool,
  assistantMessage,
  progress => { onToolProgress({ toolUseID: progress.toolUseID, data: progress.data }) },
)
```

**阶段 8 -- PostToolUse Hooks**

```typescript
// file: src/services/tools/toolExecution.ts:1483-1531
for await (const hookResult of runPostToolUseHooks(
  toolUseContext, tool, toolUseID, ..., toolOutput, ...
)) {
  if ('updatedMCPToolOutput' in hookResult) {
    toolOutput = hookResult.updatedMCPToolOutput  // MCP 工具的输出可被 Hook 修改
  } else {
    resultingMessages.push(hookResult)
  }
}
```

**阶段 9 -- 错误处理与 PostToolUseFailure Hooks**

执行抛出异常时（第 1589-1738 行），引擎会：
1. 分类错误（`classifyToolError`）用于遥测
2. 处理 MCP 认证错误（`McpAuthError`）
3. 运行 `PostToolUseFailure` hooks
4. 构建错误消息返回给模型

### 4.3 进度事件桥接

`streamedCheckPermissionsAndCallTool`（第 492-570 行）用 `Stream` 类将同步的进度回调桥接到异步迭代器：

```typescript
// file: src/services/tools/toolExecution.ts:509-570（简化）
function streamedCheckPermissionsAndCallTool(...) {
  const stream = new Stream<MessageUpdateLazy>()
  checkPermissionsAndCallTool(
    ...,
    progress => {
      stream.enqueue({ message: createProgressMessage({...}) })
    },
  )
    .then(results => { for (const r of results) stream.enqueue(r) })
    .catch(error => { stream.error(error) })
    .finally(() => { stream.done() })
  return stream
}
```

---

## 5. toolHooks.ts -- Hook 运行器

### 5.1 PreToolUse Hooks

`runPreToolUseHooks`（第 435-650 行）通过 `executePreToolHooks` 执行所有注册的 PreToolUse hooks，并将结果转化为类型化的事件流：

| 事件类型 | 含义 |
|----------|------|
| `message` | Hook 产生的附件消息（进度、错误等） |
| `hookPermissionResult` | Hook 做出的权限决策 |
| `hookUpdatedInput` | Hook 修改了输入（但不做权限决策） |
| `preventContinuation` | Hook 要求工具执行后停止后续轮次 |
| `stopReason` | 停止原因文本 |
| `additionalContext` | Hook 提供的额外上下文 |
| `stop` | 立即中止工具执行 |

### 5.2 PostToolUse Hooks

`runPostToolUseHooks`（第 39-191 行）在工具执行成功后运行，支持：
- 阻止后续继续（`preventContinuation`）
- 注入额外上下文（`additionalContexts`）
- 修改 MCP 工具输出（`updatedMCPToolOutput`）
- 报告 Hook 错误

### 5.3 PostToolUseFailure Hooks

`runPostToolUseFailureHooks`（第 193-319 行）在工具执行失败后运行，结构与 PostToolUse 类似但不支持输出修改。

> **设计洞察：Hook 错误不中止工具流水线**
>
> Hook 执行中的异常被 `try/catch` 捕获并记录为 `hook_error_during_execution` 附件消息，不会导致整个工具执行失败。这确保了第三方 Hook 的 bug 不会破坏核心工具功能。但 Hook 的 `blockingError` 会导致权限拒绝 -- 这是有意为之的安全机制。

---

## 6. 结果持久化

大结果通过 `processToolResultBlock` / `processPreMappedToolResultBlock` 处理：

```typescript
// file: src/services/tools/toolExecution.ts:1403-1415（简化）
async function addToolResult(toolUseResult, preMappedBlock?) {
  const toolResultBlock = preMappedBlock
    ? await processPreMappedToolResultBlock(preMappedBlock, tool.name, tool.maxResultSizeChars)
    : await processToolResultBlock(tool, toolUseResult, toolUseID)
  // 构建 content blocks 并添加到 resultingMessages
}
```

当结果超过 `tool.maxResultSizeChars` 时，完整内容被写入临时文件，模型收到的是预览 + 文件路径。

---

## 7. 遥测与可观测性

执行流水线在关键节点记录遥测事件：

| 事件 | 触发点 | 关键字段 |
|------|--------|----------|
| `tengu_tool_use_success` | 工具执行成功 | durationMs, toolResultSizeBytes |
| `tengu_tool_use_error` | 工具执行失败 | error (分类后), errorCode |
| `tengu_tool_use_cancelled` | 工具被中止 | -- |
| `tengu_tool_use_progress` | 进度事件 | -- |
| `tengu_pre_tool_hooks_cancelled` | PreToolUse hook 被中止 | -- |
| `tengu_tool_use_can_use_tool_rejected` | 权限拒绝 | -- |
| `tengu_deferred_tool_schema_not_sent` | 延迟工具 schema 未加载 | -- |

OTel span 追踪覆盖了三个阶段：`tool_span`（整体）、`tool_blocked_on_user`（等待权限）、`tool_execution`（实际执行）。

---

## 总结

工具执行引擎的核心设计决策：

1. **分区调度**：按 `isConcurrencySafe` 将工具调用分为并发 batch 和串行 batch
2. **fail-closed 并发**：解析失败或 `isConcurrencySafe` 抛异常时保守地串行执行
3. **Hook 不能绕过 deny rule**：即使 Hook 返回 allow，settings.json 的 deny 规则仍然生效
4. **选择性级联中止**：只有 Bash 错误触发兄弟工具中止，其他工具错误互不影响
5. **进度即消息**：进度事件通过 `Stream` 桥接到消息流，与最终结果使用同一个 `AsyncGenerator` 通道

---

[上一篇: 32 -- 工具注册表](32-tool-registry.md) | [下一篇: 34 -- 核心工具详解](34-file-and-bash-tools.md)
