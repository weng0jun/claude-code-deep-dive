# 2.2 The Core Query Loop

## Involved Files

| File | Lines | Role |
|------|-------|------|
| `src/query.ts` | 1-1,729 | Core query loop: `query()` 和 `queryLoop()` |
| `src/query/config.ts` | 1-46 | Immutable per-query config snapshot |
| `src/query/deps.ts` | 1-40 | Dependency injection (`callModel`, `microcompact`, `autocompact`, `uuid`) |
| `src/query/tokenBudget.ts` | 1-93 | Token budget continuation logic |
| `src/query/stopHooks.ts` | 1-473 | Post-response hook execution |
| `src/services/tools/StreamingToolExecutor.ts` | -- | Streaming tool execution engine |
| `src/services/tools/toolOrchestration.ts` | -- | Traditional (non-streaming) tool execution |
| `src/utils/attachments.ts` | -- | Memory prefetch, file change attachments |

---

## 1. Architecture: Two Layers of Generators

`query()` 的实现分为两层 AsyncGenerator：

```typescript
// src/query.ts:219-239 (simplified)
export async function* query(params: QueryParams) {
  const consumedCommandUuids: string[] = []
  const terminal = yield* queryLoop(params, consumedCommandUuids)
  // Only reached on normal return (not throw/return)
  for (const uuid of consumedCommandUuids) {
    notifyCommandLifecycle(uuid, 'completed')
  }
  return terminal
}
```

外层 `query()` 负责命令生命周期通知（`notifyCommandLifecycle`）。内层 `queryLoop()` 是真正的无限循环。这种分离确保了命令完成通知只在正常返回时触发，而非在 throw 或用户中断时触发。

---

## 2. The State Machine

`queryLoop()` 的核心是一个 `while(true)` 循环，每次迭代代表一个 API 调用-响应-工具执行周期。循环通过一个显式的 `State` 对象在迭代间传递状态：

```typescript
// src/query.ts:204-217 (simplified)
type State = {
  messages: Message[]
  toolUseContext: ToolUseContext
  autoCompactTracking: AutoCompactTrackingState | undefined
  maxOutputTokensRecoveryCount: number
  hasAttemptedReactiveCompact: boolean
  maxOutputTokensOverride: number | undefined
  pendingToolUseSummary: Promise<ToolUseSummaryMessage | null> | undefined
  stopHookActive: boolean | undefined
  turnCount: number
  transition: Continue | undefined   // why the previous iteration continued
}
```

每个循环迭代结束时，通过构造一个完整的新 `State` 对象来"转移状态"：

```typescript
// src/query.ts:1715-1727 -- normal tool follow-up transition
const next: State = {
  messages: [...messagesForQuery, ...assistantMessages, ...toolResults],
  toolUseContext: toolUseContextWithQueryTracking,
  autoCompactTracking: tracking,
  turnCount: nextTurnCount,
  maxOutputTokensRecoveryCount: 0,        // reset on new turn
  hasAttemptedReactiveCompact: false,      // reset on new turn
  pendingToolUseSummary: nextPendingToolUseSummary,
  maxOutputTokensOverride: undefined,
  stopHookActive,
  transition: { reason: 'next_turn' },
}
state = next
```

> **Design Insight**: `State` 使用完整替换而非逐字段赋值。每个 `continue` 站点构造一个全新的 `State` 对象，显式列出所有 9 个字段。这避免了"忘记重置某个字段"的 bug（比如 `maxOutputTokensRecoveryCount` 在新 turn 时必须归零）。代价是代码量更大，但换来了可审查性：每个 state transition 的完整意图在一个对象字面量中可见。

---

## 3. A Single Iteration: The Complete Flow

```mermaid
flowchart TD
    START["Loop Iteration Start"] --> SNIP["Snip Compact (feature-gated)"]
    SNIP --> MC["Microcompact (tool result trimming)"]
    MC --> COLLAPSE["Context Collapse (feature-gated)"]
    COLLAPSE --> AC["Auto-Compact If Needed"]
    AC --> BLOCK{"At blocking limit?"}
    BLOCK -->|Yes| PROMPT_ERR["yield prompt-too-long error, RETURN"]
    BLOCK -->|No| API["deps.callModel() -- Streaming API Call"]
    API --> STREAM["Stream Processing Loop"]
    STREAM --> ABORT1{"Aborted during stream?"}
    ABORT1 -->|Yes| ABORT_MSG["yield interruption, RETURN"]
    ABORT1 -->|No| FOLLOW{"needsFollowUp? (tool_use blocks)"}
    FOLLOW -->|No| RECOVERY["Error Recovery Checks"]
    RECOVERY --> STOP_HOOKS["Stop Hooks"]
    STOP_HOOKS --> BUDGET["Token Budget Check"]
    BUDGET --> TERM["RETURN {reason: 'completed'}"]
    FOLLOW -->|Yes| TOOLS["Tool Execution"]
    TOOLS --> ABORT2{"Aborted during tools?"}
    ABORT2 -->|Yes| ABORT_MSG2["yield interruption, RETURN"]
    ABORT2 -->|No| ATTACH["Attachments & Prefetch Consume"]
    ATTACH --> TURNS{"maxTurns exceeded?"}
    TURNS -->|Yes| MAX_TURN["yield max_turns_reached, RETURN"]
    TURNS -->|No| NEXT["state = next; CONTINUE"]
```

### 3.1 Pre-API Processing

每次迭代开始时，消息数组要经过四道预处理：

**Step 1: Tool Result Budget** -- 对聚合的 tool_result 内容应用大小限制：

```typescript
// src/query.ts:379-394 (simplified)
messagesForQuery = await applyToolResultBudget(
  messagesForQuery,
  toolUseContext.contentReplacementState,
  persistReplacements ? records => void recordContentReplacement(...) : undefined,
  new Set(tools.filter(t => !Number.isFinite(t.maxResultSizeChars)).map(t => t.name)),
)
```

**Step 2: Snip Compact** (feature-gated `HISTORY_SNIP`) -- 裁剪过旧的历史消息，yield 一个 boundary message：

```typescript
// src/query.ts:401-409
if (feature('HISTORY_SNIP')) {
  const snipResult = snipModule!.snipCompactIfNeeded(messagesForQuery)
  messagesForQuery = snipResult.messages
  snipTokensFreed = snipResult.tokensFreed
  if (snipResult.boundaryMessage) {
    yield snipResult.boundaryMessage
  }
}
```

**Step 3: Microcompact** -- 缩小单个 tool_result 的内容（比如截断过长的文件读取输出）：

```typescript
// src/query.ts:414-425
const microcompactResult = await deps.microcompact(
  messagesForQuery, toolUseContext, querySource,
)
messagesForQuery = microcompactResult.messages
```

**Step 4: Auto-Compact** -- 如果 token 用量超过阈值，执行完整的上下文压缩（详见 2.3）：

```typescript
// src/query.ts:454-467
const { compactionResult, consecutiveFailures } = await deps.autocompact(
  messagesForQuery, toolUseContext,
  { systemPrompt, userContext, systemContext, toolUseContext, forkContextMessages: messagesForQuery },
  querySource, tracking, snipTokensFreed,
)
```

### 3.2 The Streaming API Call

API 调用通过 `deps.callModel()` 发起，返回一个 AsyncGenerator 的 streaming 消息：

```typescript
// src/query.ts:659-708 (simplified -- key parameters)
for await (const message of deps.callModel({
  messages: prependUserContext(messagesForQuery, userContext),
  systemPrompt: fullSystemPrompt,
  thinkingConfig: toolUseContext.options.thinkingConfig,
  tools: toolUseContext.options.tools,
  signal: toolUseContext.abortController.signal,
  options: {
    model: currentModel,
    fallbackModel,
    querySource,
    maxOutputTokensOverride,
    taskBudget: params.taskBudget && {
      total: params.taskBudget.total,
      ...(taskBudgetRemaining !== undefined && { remaining: taskBudgetRemaining }),
    },
    // ... 15+ other options
  },
})) {
  // Process each streamed message
}
```

在流式处理循环内部，关键操作包括：

1. **Fallback Reset** -- 如果 `streamingFallbackOccured` 被设置（模型降级），清空所有已收集的 assistantMessages、toolResults、toolUseBlocks，并 yield tombstone 消息移除孤儿消息
2. **Backfill Observable Input** -- 对 tool_use block 执行 `backfillObservableInput`，为 SDK 输出添加衍生字段（不修改原始消息以保护 prompt cache）
3. **Withhold Recoverable Errors** -- 将 prompt-too-long 和 max_output_tokens 错误"扣留"（不 yield），等到流结束后由恢复逻辑决定是否 surface

```typescript
// src/query.ts:799-825 (simplified)
let withheld = false
if (feature('CONTEXT_COLLAPSE')) {
  if (contextCollapse?.isWithheldPromptTooLong(message, ...)) {
    withheld = true
  }
}
if (reactiveCompact?.isWithheldPromptTooLong(message)) {
  withheld = true
}
if (isWithheldMaxOutputTokens(message)) {
  withheld = true
}
if (!withheld) {
  yield yieldMessage
}
```

### 3.3 Streaming Tool Execution

当 feature gate `tengu_streaming_tool_execution2` 开启时，工具在模型流式输出的同时开始执行：

```typescript
// src/query.ts:838-862 (simplified)
if (message.type === 'assistant') {
  const msgToolUseBlocks = message.message.content.filter(
    content => content.type === 'tool_use',
  ) as ToolUseBlock[]

  if (msgToolUseBlocks.length > 0) {
    toolUseBlocks.push(...msgToolUseBlocks)
    needsFollowUp = true
  }

  // Start executing tools as they arrive from the stream
  if (streamingToolExecutor) {
    for (const toolBlock of msgToolUseBlocks) {
      streamingToolExecutor.addTool(toolBlock, message)
    }
  }
}

// Yield completed results during streaming
if (streamingToolExecutor) {
  for (const result of streamingToolExecutor.getCompletedResults()) {
    if (result.message) {
      yield result.message
      toolResults.push(...)
    }
  }
}
```

如果 streaming tool execution 未启用，工具执行在流结束后由 `runTools()` 批量执行。

### 3.4 Tool Execution (Post-Stream)

流结束后，未完成的工具结果通过 `getRemainingResults()` 或 `runTools()` 收集：

```typescript
// src/query.ts:1380-1408 (simplified)
const toolUpdates = streamingToolExecutor
  ? streamingToolExecutor.getRemainingResults()
  : runTools(toolUseBlocks, assistantMessages, canUseTool, toolUseContext)

for await (const update of toolUpdates) {
  if (update.message) {
    yield update.message
    if (update.message.type === 'attachment' &&
        update.message.attachment.type === 'hook_stopped_continuation') {
      shouldPreventContinuation = true
    }
    toolResults.push(...)
  }
  if (update.newContext) {
    updatedToolUseContext = { ...update.newContext, queryTracking }
  }
}
```

工具执行的详细机制是 Chapter 3 的内容。这里需要注意 `update.newContext`：某些工具（如改变 cwd 的工具）会更新 `ToolUseContext`，这个更新通过 `newContext` 回传给查询循环。

### 3.5 Attachments and Prefetch

工具执行完成后，查询循环收集各种附件消息：

```typescript
// src/query.ts:1580-1590 (simplified)
for await (const attachment of getAttachmentMessages(
  null,
  updatedToolUseContext,
  null,
  queuedCommandsSnapshot,
  [...messagesForQuery, ...assistantMessages, ...toolResults],
  querySource,
)) {
  yield attachment
  toolResults.push(attachment)
}
```

此外还有两个预取结果的消费：

1. **Memory Prefetch** -- 在循环迭代开始时由 `startRelevantMemoryPrefetch` 发起，在此处消费（零等待，未完成则跳过）
2. **Skill Discovery Prefetch** -- `startSkillDiscoveryPrefetch` 在迭代开始时发起，在此处 await 收集

> **Design Insight**: Memory prefetch 使用了 `using` 关键字（TC39 Explicit Resource Management），通过 `Symbol.dispose` 确保在 generator 的所有退出路径（正常返回、throw、`.return()`）上都能执行 cleanup/telemetry。这是 Claude Code 中对 ES 新特性的实战应用。

---

## 4. State Transitions: All Continue Reasons

`queryLoop()` 中共有 8 个 `continue` 站点，每个都通过 `state.transition.reason` 标记原因：

| Transition Reason | Trigger Condition | Key State Changes |
|---|---|---|
| `next_turn` | 工具执行完成，需要下一轮 API 调用 | `turnCount++`, recovery counters reset |
| `max_output_tokens_recovery` | 模型输出被截断，注入恢复消息 | `maxOutputTokensRecoveryCount++` |
| `max_output_tokens_escalate` | 输出在 8k 默认限制下被截断，升级到 64k | `maxOutputTokensOverride = ESCALATED_MAX_TOKENS` |
| `reactive_compact_retry` | prompt-too-long 后执行了 reactive compact | `hasAttemptedReactiveCompact = true`, messages 替换 |
| `collapse_drain_retry` | prompt-too-long 后 drain 了 context collapses | messages 替换 |
| `stop_hook_blocking` | Stop hook 报告了 blocking error | blocking errors 追加到 messages |
| `token_budget_continuation` | 用户指定的 token budget 尚未用完 | nudge message 追加到 messages |

每个 transition 都构造一个全新的 `State` 对象，显式设置所有字段。

---

## 5. Terminal States: All Return Reasons

`queryLoop()` 的返回值是 `{ reason: string }` 对象。以下是所有终止原因：

| Return Reason | Condition |
|---|---|
| `completed` | 模型 stop_reason = end_turn，无 tool_use blocks |
| `blocking_limit` | token 用量达到阻塞限制（auto-compact 关闭时） |
| `prompt_too_long` | API 返回 prompt-too-long 且所有恢复策略失败 |
| `image_error` | 图片大小/格式错误 |
| `model_error` | API 调用抛出未预期异常 |
| `aborted_streaming` | 用户在流式传输期间中断 |
| `aborted_tools` | 用户在工具执行期间中断 |
| `hook_stopped` | PostToolUse hook 阻止了继续执行 |
| `stop_hook_prevented` | Stop hook 阻止了继续执行 |
| `max_turns` | 达到 `maxTurns` 限制 |

---

## 6. Token Budget: Auto-Continue

当用户使用 `+500k` 语法指定 token budget 时，查询循环会在模型自然停止（end_turn）后检查是否应该继续：

```typescript
// src/query/tokenBudget.ts:45-93 (simplified)
export function checkTokenBudget(
  tracker: BudgetTracker,
  agentId: string | undefined,
  budget: number | null,
  globalTurnTokens: number,
): TokenBudgetDecision {
  // Subagents and no-budget cases: always stop
  if (agentId || budget === null || budget <= 0) {
    return { action: 'stop', completionEvent: null }
  }

  const pct = Math.round((turnTokens / budget) * 100)
  const deltaSinceLastCheck = globalTurnTokens - tracker.lastGlobalTurnTokens

  // Diminishing returns detection: 3+ continuations with <500 tokens each
  const isDiminishing =
    tracker.continuationCount >= 3 &&
    deltaSinceLastCheck < DIMINISHING_THRESHOLD &&     // 500
    tracker.lastDeltaTokens < DIMINISHING_THRESHOLD    // 500

  // Continue if not diminishing and below 90% threshold
  if (!isDiminishing && turnTokens < budget * COMPLETION_THRESHOLD) {  // 0.9
    tracker.continuationCount++
    return { action: 'continue', nudgeMessage: getBudgetContinuationMessage(...) }
  }
  // ...
}
```

三个关键常量：
- `COMPLETION_THRESHOLD = 0.9` -- 达到 budget 的 90% 时停止 auto-continue
- `DIMINISHING_THRESHOLD = 500` -- 连续两次 continuation 都产出不到 500 token 时判定为收益递减
- `continuationCount >= 3` -- 至少 3 次 continuation 后才检查收益递减

---

## 7. The Fallback Model Mechanism

当主模型不可用时，查询循环支持透明降级到 fallback model：

```typescript
// src/query.ts:893-950 (simplified)
} catch (innerError) {
  if (innerError instanceof FallbackTriggeredError && fallbackModel) {
    currentModel = fallbackModel
    attemptWithFallback = true

    // Clean up orphaned messages from failed attempt
    yield* yieldMissingToolResultBlocks(assistantMessages, 'Model fallback triggered')
    assistantMessages.length = 0
    toolResults.length = 0

    // Strip thinking signatures (model-bound, would 400 on fallback)
    if (process.env.USER_TYPE === 'ant') {
      messagesForQuery = stripSignatureBlocks(messagesForQuery)
    }

    // Yield warning to user
    yield createSystemMessage(
      `Switched to ${renderModelName(innerError.fallbackModel)} due to high demand for ${renderModelName(innerError.originalModel)}`,
      'warning',
    )
    continue  // retry with fallback model
  }
  throw innerError
}
```

Fallback 触发时的关键清理步骤：
1. 为已发出的 tool_use blocks yield synthetic tool_results（防止 API 消息序列不合法）
2. 清空 assistantMessages、toolResults、toolUseBlocks
3. 丢弃 StreamingToolExecutor 中的 pending results 并创建新实例
4. 剥离 thinking signature blocks（这些是模型特定的，跨模型使用会导致 400 错误）

---

## 8. The `QueryConfig` Snapshot

`buildQueryConfig()` 在查询入口处快照一次，整个循环期间不变：

```typescript
// src/query/config.ts:29-46
export function buildQueryConfig(): QueryConfig {
  return {
    sessionId: getSessionId(),
    gates: {
      streamingToolExecution: checkStatsigFeatureGate_CACHED_MAY_BE_STALE(
        'tengu_streaming_tool_execution2',
      ),
      emitToolUseSummaries: isEnvTruthy(process.env.CLAUDE_CODE_EMIT_TOOL_USE_SUMMARIES),
      isAnt: process.env.USER_TYPE === 'ant',
      fastModeEnabled: !isEnvTruthy(process.env.CLAUDE_CODE_DISABLE_FAST_MODE),
    },
  }
}
```

注释明确指出：`feature()` 门控（bun:bundle 编译期 DCE）不放入 QueryConfig，因为它们必须保持内联以确保 tree-shaking 正确工作。QueryConfig 只包含运行时门控（环境变量、Statsig flags）。

---

## 9. Tool Use Summary: Background Generation

工具执行完成后，查询循环会异步启动一个摘要生成任务：

```typescript
// src/query.ts:1469-1481 (simplified)
nextPendingToolUseSummary = generateToolUseSummary({
  tools: toolInfoForSummary,
  signal: toolUseContext.abortController.signal,
  isNonInteractiveSession: toolUseContext.options.isNonInteractiveSession,
  lastAssistantText,
})
  .then(summary => summary ? createToolUseSummaryMessage(summary, toolUseIds) : null)
  .catch(() => null)
```

这个 Promise 被存储在 `State.pendingToolUseSummary` 中，在下一次迭代的 API 流结束后才被 await：

```typescript
// src/query.ts:1055-1060
if (pendingToolUseSummary) {
  const summary = await pendingToolUseSummary
  if (summary) {
    yield summary
  }
}
```

这利用了 API 调用（5-30 秒）远长于摘要生成（Haiku 约 1 秒）的时间差，实现了零延迟的摘要注入。

---

## Summary

`query.ts` 的核心循环是 Claude Code 最复杂的状态机。它的设计特点：

1. **显式状态** -- 所有跨迭代状态集中在 `State` 对象中，每个 transition 通过完整替换传递
2. **Withhold-then-decide** -- 可恢复错误在流式输出时被扣留，流结束后由恢复逻辑决定处置
3. **依赖注入** -- `QueryDeps` 允许测试注入 fakes，替代 module-level spy
4. **并行预取** -- memory prefetch 和 skill discovery 在 API 调用期间执行，工具摘要在下一次 API 调用期间消费
5. **优雅降级** -- fallback model、max_output_tokens 恢复、reactive compact 形成多层防线

---

- Previous: [2.1 QueryEngine Architecture](./21-query-engine-architecture.md)
- Next: [2.3 Automatic Context Compaction](./23-auto-compact.md)
