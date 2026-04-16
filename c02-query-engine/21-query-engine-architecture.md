# 2.1 QueryEngine Architecture

## Involved Files

| File | Lines | Role |
|------|-------|------|
| `src/QueryEngine.ts` | 1-1,295 | Session-level orchestrator, `submitMessage()` generator |
| `src/utils/queryContext.ts` | 1-100 | System prompt parts assembly (`fetchSystemPromptParts`) |
| `src/utils/systemPromptType.ts` | -- | `asSystemPrompt()` combinator |
| `src/utils/processUserInput/processUserInput.ts` | -- | Slash command parsing, attachment generation |
| `src/utils/messages/systemInit.ts` | -- | SDK system init message builder |
| `src/components/MessageSelector.ts` | -- | Lazy-loaded message filtering (React/Ink) |

---

## 1. QueryEngine: One Instance Per Conversation

`QueryEngine` is the session-level class that owns the conversation lifecycle. Each conversation (whether interactive REPL, headless SDK, or one-shot `-p` mode) gets exactly one `QueryEngine` instance. State persists across multiple `submitMessage()` calls within the same conversation.

```typescript
// src/QueryEngine.ts:184-207 (simplified)
export class QueryEngine {
  private config: QueryEngineConfig
  private mutableMessages: Message[]         // the conversation history
  private abortController: AbortController   // cancellation handle
  private permissionDenials: SDKPermissionDenial[]
  private totalUsage: NonNullableUsage       // cumulative API usage
  private readFileState: FileStateCache      // tracks files already read
  private discoveredSkillNames = new Set<string>()

  constructor(config: QueryEngineConfig) {
    this.mutableMessages = config.initialMessages ?? []
    this.abortController = config.abortController ?? createAbortController()
    this.totalUsage = EMPTY_USAGE
    // ...
  }
}
```

关键设计：`mutableMessages` 数组在整个会话生命周期内持续累积。每次 `submitMessage()` 调用会向其中追加新的用户消息、助手消息和工具结果。当 auto-compact 触发时，这个数组会被截断（splice）到 compact boundary 之后的部分，释放旧消息让 GC 回收。

> **Design Insight**: QueryEngine 故意将 `mutableMessages` 设计为可变数组而非不可变结构。这是一个经过深思熟虑的权衡：长会话中消息数组可能达到数千条，如果每次追加都创建新数组，GC 压力会非常大。compact 时通过 `splice(0, boundaryIdx)` 原地截断，而非复制，实现了 O(1) 的内存释放。

---

## 2. submitMessage(): The Turn Lifecycle

`submitMessage()` 是一个 `AsyncGenerator`，它通过 `yield` 逐步向调用方（SDK/REPL）推送事件。整个方法可以分为五个阶段：

```mermaid
flowchart TD
    A["submitMessage(prompt)"] --> B["Phase 1: System Prompt Assembly"]
    B --> C["Phase 2: User Input Processing"]
    C --> D{"shouldQuery?"}
    D -->|No| E["Return local command result"]
    D -->|Yes| F["Phase 3: Transcript Persistence"]
    F --> G["Phase 4: yield* query() - Core Loop"]
    G --> H["Phase 5: Result Extraction & Yield"]
```

### Phase 1: System Prompt Assembly

系统提示词由三个独立的部分并行获取后拼接：

```typescript
// src/QueryEngine.ts:292-308 (simplified)
const {
  defaultSystemPrompt,    // getSystemPrompt() -- tools, model capabilities
  userContext: baseUserContext,  // getUserContext() -- CLAUDE.md, memory files
  systemContext,           // getSystemContext() -- cwd, git status, etc.
} = await fetchSystemPromptParts({
  tools,
  mainLoopModel: initialMainLoopModel,
  additionalWorkingDirectories,
  mcpClients,
  customSystemPrompt: customPrompt,
})

// Coordinator mode injects additional context
const userContext = {
  ...baseUserContext,
  ...getCoordinatorUserContext(mcpClients, scratchpadDir),
}
```

最终的 `systemPrompt` 由三层叠加组成：

```typescript
// src/QueryEngine.ts:321-325
const systemPrompt = asSystemPrompt([
  ...(customPrompt !== undefined ? [customPrompt] : defaultSystemPrompt),
  ...(memoryMechanicsPrompt ? [memoryMechanicsPrompt] : []),
  ...(appendSystemPrompt ? [appendSystemPrompt] : []),
])
```

当 SDK 调用方提供了 `customSystemPrompt` 时，默认的系统提示词被完全替换，只保留可选的 memory mechanics prompt 和 appendSystemPrompt。这是关键的 SDK 扩展点。

> **Design Insight**: `userContext` 和 `systemContext` 在架构上被刻意分离。`userContext` 通过 `prependUserContext()` 添加到消息数组的第一条用户消息中（在 API cache key 的稳定前缀区域），而 `systemContext` 通过 `appendSystemContext()` 附加到 system prompt 末尾。这种分离确保了 CLAUDE.md 等用户上下文的变化不会破坏 API 端的 prompt cache，因为它位于前缀位置。

### Phase 2: User Input Processing

```typescript
// src/QueryEngine.ts:410-428 (simplified)
const {
  messages: messagesFromUserInput,
  shouldQuery,          // false for local slash commands like /help
  allowedTools,         // tools permitted by slash command flags
  model: modelFromUserInput,  // model override from /model command
  resultText,
} = await processUserInput({
  input: prompt,
  mode: 'prompt',
  context: processUserInputContext,
  messages: this.mutableMessages,
})

this.mutableMessages.push(...messagesFromUserInput)
```

`processUserInput` 的返回值 `shouldQuery` 决定了分支：如果用户输入的是 `/help`、`/compact`、`/model` 等本地命令，`shouldQuery` 为 `false`，`submitMessage()` 直接 yield 命令输出然后返回，不发起 API 调用。

### Phase 3: Transcript Persistence

在进入核心循环之前，用户消息被持久化到 transcript 文件：

```typescript
// src/QueryEngine.ts:450-463 (simplified)
if (persistSession && messagesFromUserInput.length > 0) {
  const transcriptPromise = recordTranscript(messages)
  if (isBareMode()) {
    void transcriptPromise   // fire-and-forget for scripted calls
  } else {
    await transcriptPromise  // blocking for interactive sessions
  }
}
```

这段代码的注释（原文第439-449行）解释了为什么要在 API 调用之前写入 transcript：如果进程在 API 响应到达之前被杀死（比如用户在 cowork 中点击 Stop），transcript 中至少保留了用户消息，使得 `--resume` 能够恢复会话。

### Phase 4: Core Loop Delegation

```typescript
// src/QueryEngine.ts:675-686 (simplified)
for await (const message of query({
  messages,
  systemPrompt,
  userContext,
  systemContext,
  canUseTool: wrappedCanUseTool,
  toolUseContext: processUserInputContext,
  fallbackModel,
  querySource: 'sdk',
  maxTurns,
  taskBudget,
})) {
  // message dispatch switch (see below)
}
```

`query()` 返回的 `AsyncGenerator` 会持续 yield 消息，直到模型完成（end_turn）、达到最大轮数、预算耗尽或被中断。QueryEngine 在 `for await` 循环中将这些消息分发到不同处理路径。

### Phase 5: Message Dispatch

`submitMessage()` 内部的消息分发是一个庞大的 switch 语句，处理七种消息类型：

| 消息类型 | 处理逻辑 |
|---------|---------|
| `assistant` | 推送到 `mutableMessages`，通过 `normalizeMessage` yield 给 SDK |
| `progress` | 推送到 `mutableMessages`，fire-and-forget 写入 transcript |
| `user` | 推送并 yield（包含 tool_result 的用户消息） |
| `stream_event` | 累计 usage 统计，可选地 yield 给 SDK（`includePartialMessages`） |
| `attachment` | 处理 structured_output、max_turns_reached 等特殊 attachment |
| `system` | compact_boundary 时截断旧消息；api_error 时 yield 重试信息 |
| `tombstone` | 控制信号，跳过不处理 |

---

## 3. The `ask()` Convenience Wrapper

对于一次性调用场景（headless `-p` 模式、SDK 单次调用），`ask()` 函数提供了一个方便的包装：

```typescript
// src/QueryEngine.ts:1249-1295 (simplified)
export async function* ask(params) {
  const engine = new QueryEngine({
    ...params,
    initialMessages: mutableMessages,
    readFileCache: cloneFileStateCache(getReadFileCache()),
    // Feature-gated snip replay injection
    ...(feature('HISTORY_SNIP') ? {
      snipReplay: (yielded, store) => {
        if (!snipProjection.isSnipBoundaryMessage(yielded)) return undefined
        return snipModule.snipCompactIfNeeded(store, { force: true })
      },
    } : {}),
  })

  try {
    yield* engine.submitMessage(prompt, { uuid: promptUuid, isMeta })
  } finally {
    setReadFileCache(engine.getReadFileState())  // persist file state back
  }
}
```

`ask()` 的关键职责是在 `finally` 块中将 `readFileState` 写回给调用方。这确保了即使查询异常终止，文件读取缓存也能被保存，避免后续查询重复读取已知文件。

---

## 4. Feature Gate Patterns in QueryEngine

QueryEngine 文件中展示了 Claude Code 的两种核心 Feature Gate 模式：

### Dead Code Elimination (DCE) via `feature()`

```typescript
// src/QueryEngine.ts:112-118
const getCoordinatorUserContext = feature('COORDINATOR_MODE')
  ? require('./coordinator/coordinatorMode.js').getCoordinatorUserContext
  : () => ({})
```

当 `COORDINATOR_MODE` feature flag 关闭时，bundler 在编译期将整个 `require()` 调用和其依赖树从最终产物中移除。替代函数 `() => ({})` 确保调用点无需条件判断。

### Lazy Require (Ink/React 隔离)

```typescript
// src/QueryEngine.ts:87-89
const messageSelector =
  (): typeof import('src/components/MessageSelector.js') =>
    require('src/components/MessageSelector.js')
```

`MessageSelector` 依赖 React/Ink 组件树。通过包装成函数延迟 require，headless 模式下如果不调用 `messageSelector()` 就不会加载整个 React 运行时。这是 Lazy Require 模式的典型应用。

---

## 5. Budget and Limit Guards

QueryEngine 在 `for await` 循环中检查三种预算限制：

```typescript
// USD budget check -- src/QueryEngine.ts:972
if (maxBudgetUsd !== undefined && getTotalCost() >= maxBudgetUsd) {
  yield { type: 'result', subtype: 'error_max_budget_usd', ... }
  return
}

// Structured output retry limit -- src/QueryEngine.ts:1005-1015
if (message.type === 'user' && jsonSchema) {
  const callsThisQuery = currentCalls - initialStructuredOutputCalls
  const maxRetries = parseInt(process.env.MAX_STRUCTURED_OUTPUT_RETRIES || '5', 10)
  if (callsThisQuery >= maxRetries) {
    yield { type: 'result', subtype: 'error_max_structured_output_retries', ... }
    return
  }
}
```

第三种限制是 `maxTurns`，在 `query()` 内部检查（详见 2.2）。

---

## 6. Usage Tracking: Stream Events to Cumulative Stats

API 使用量通过 stream events 逐步累积：

```typescript
// src/QueryEngine.ts:789-816 (simplified)
case 'stream_event':
  if (message.event.type === 'message_start') {
    currentMessageUsage = EMPTY_USAGE
    currentMessageUsage = updateUsage(currentMessageUsage, message.event.message.usage)
  }
  if (message.event.type === 'message_delta') {
    currentMessageUsage = updateUsage(currentMessageUsage, message.event.usage)
    if (message.event.delta.stop_reason != null) {
      lastStopReason = message.event.delta.stop_reason
    }
  }
  if (message.event.type === 'message_stop') {
    this.totalUsage = accumulateUsage(this.totalUsage, currentMessageUsage)
  }
```

每个 API 请求（一次 `message_start` 到 `message_stop`）的 usage 在 `message_stop` 时被累加到 `totalUsage`。`lastStopReason` 从 `message_delta` 中捕获，因为 assistant message 在 `content_block_stop` 时 yield 时 `stop_reason` 还是 `null`，真实值要等到 `message_delta` 事件。

---

## Summary

QueryEngine 是一个会话级别的状态容器和事件路由器。它不直接处理 API 调用或工具执行（这些是 `query()` 的职责），而是负责：

1. **System Prompt 组装** -- 三层叠加结构，支持 SDK 自定义替换
2. **用户输入预处理** -- slash command 分流，attachment 生成
3. **消息持久化** -- transcript 写入时机的精确控制
4. **事件分发** -- 七种消息类型到 SDK 输出格式的映射
5. **预算守卫** -- USD 预算、结构化输出重试、turns 上限
6. **Usage 累积** -- 从 stream events 到累积统计

---

- Previous: [Chapter 1: Bootstrap and Startup](../c01-bootstrap/)
- Next: [2.2 The Core Query Loop](./22-query-loop.md)
