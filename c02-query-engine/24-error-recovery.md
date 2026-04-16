# 2.4 Error Recovery Mechanisms

## Involved Files

| File | Lines | Role |
|------|-------|------|
| `src/query.ts` | 164, 653-997, 1062-1256 | Error recovery state machine (max_output_tokens, prompt-too-long, fallback) |
| `src/services/api/withRetry.ts` | 1-400 | API retry with exponential backoff, 529/429 handling |
| `src/services/api/errors.ts` | 1-200 | Error classification, `isPromptTooLongMessage()` |
| `src/services/compact/autoCompact.ts` | 260-351 | Circuit breaker for auto-compact failures |
| `src/utils/context.ts` | -- | `ESCALATED_MAX_TOKENS` constant |
| `src/query/stopHooks.ts` | -- | Stop hook error paths |

---

## 1. Error Recovery Landscape

Claude Code 的错误恢复系统是一个多层防御架构，每种错误类型有独立的恢复策略。以下是完整的错误分类及其恢复路径：

```mermaid
flowchart TD
    ERR["API Error"] --> TYPE{"Error Type?"}
    TYPE -->|429/529| RETRY["withRetry: Exponential Backoff"]
    TYPE -->|prompt-too-long| PTL["Three-stage PTL Recovery"]
    TYPE -->|max_output_tokens| MOT["Escalate + Multi-turn Recovery"]
    TYPE -->|image/media size| MEDIA["Reactive Compact (strip media)"]
    TYPE -->|FallbackTriggered| FB["Model Fallback"]
    TYPE -->|Connection/Auth| SURFACE["Surface Error to User"]

    PTL --> PTL1["Stage 1: Context Collapse Drain"]
    PTL1 -->|"failed"| PTL2["Stage 2: Reactive Compact"]
    PTL2 -->|"failed"| PTL3["Stage 3: Surface Error"]

    MOT --> MOT1["Step 1: Escalate 8k -> 64k"]
    MOT1 -->|"still truncated"| MOT2["Step 2: Multi-turn Recovery (max 3)"]
    MOT2 -->|"exhausted"| MOT3["Step 3: Surface Error"]

    RETRY --> RETRY1{"Attempt < max?"}
    RETRY1 -->|Yes| WAIT["Sleep with backoff"]
    RETRY1 -->|No| SURFACE
```

---

## 2. API Retry: withRetry

`withRetry.ts` 实现了 API 调用的自动重试机制。

### 基本参数

```typescript
// src/services/api/withRetry.ts:52-55
const DEFAULT_MAX_RETRIES = 10
const FLOOR_OUTPUT_TOKENS = 3000
const MAX_529_RETRIES = 3
export const BASE_DELAY_MS = 500
```

### 529 Error Handling (Overloaded)

529 错误表示 API 过载。重试策略基于查询来源分类：

```typescript
// src/services/api/withRetry.ts:62-89 (simplified)
const FOREGROUND_529_RETRY_SOURCES = new Set<QuerySource>([
  'repl_main_thread',
  'sdk',
  'agent:custom', 'agent:default', 'agent:builtin',
  'compact',
  'hook_agent', 'hook_prompt',
  'auto_mode',
  // ... other foreground sources
])

function shouldRetry529(querySource: QuerySource | undefined): boolean {
  return querySource === undefined || FOREGROUND_529_RETRY_SOURCES.has(querySource)
}
```

只有前台查询源（用户正在等待结果的请求）才会重试 529。后台任务（摘要生成、标题建议、分类器）在 529 时立即失败，因为"during a capacity cascade each retry is 3-10x gateway amplification, and the user never sees those fail anyway"。529 最多重试 3 次（`MAX_529_RETRIES`）。

### Persistent Retry Mode

对于无人值守的长时间运行会话（`CLAUDE_CODE_UNATTENDED_RETRY` 环境变量），使用特殊的持久重试策略：

```typescript
// src/services/api/withRetry.ts:96-103
const PERSISTENT_MAX_BACKOFF_MS = 5 * 60 * 1000      // 5 minutes max backoff
const PERSISTENT_RESET_CAP_MS = 6 * 60 * 60 * 1000   // 6 hours total
const HEARTBEAT_INTERVAL_MS = 30_000                   // 30s heartbeat

function isPersistentRetryEnabled(): boolean {
  return feature('UNATTENDED_RETRY')
    ? isEnvTruthy(process.env.CLAUDE_CODE_UNATTENDED_RETRY)
    : false
}
```

持久重试模式下，429/529 错误会无限重试（最长 6 小时），每 30 秒发送心跳消息防止宿主环境将会话标记为空闲。

### Stale Connection Detection

```typescript
// src/services/api/withRetry.ts:112-118
function isStaleConnectionError(error: unknown): boolean {
  if (!(error instanceof APIConnectionError)) return false
  const details = extractConnectionErrorDetails(error)
  return details?.code === 'ECONNRESET' || details?.code === 'EPIPE'
}
```

ECONNRESET 和 EPIPE 被识别为 stale connection 错误，触发自动重试（而非 surface 给用户）。

---

## 3. Prompt-Too-Long Recovery: The Three-Stage Pipeline

当 API 返回 prompt-too-long 错误时，查询循环有三级恢复策略。关键的设计要求是：错误消息在流式输出期间被"扣留"（withheld），直到所有恢复策略都失败后才 surface。

### Withholding Mechanism

```typescript
// src/query.ts:799-825 (simplified, in streaming loop)
let withheld = false
if (feature('CONTEXT_COLLAPSE')) {
  if (contextCollapse?.isWithheldPromptTooLong(message, isPromptTooLongMessage, querySource)) {
    withheld = true
  }
}
if (reactiveCompact?.isWithheldPromptTooLong(message)) {
  withheld = true
}
if (!withheld) {
  yield yieldMessage
}
```

被 withhold 的消息仍然被 push 到 `assistantMessages` 数组中，以便后续的恢复逻辑能找到它们。

### Stage 1: Context Collapse Drain

```typescript
// src/query.ts:1089-1117 (simplified)
if (feature('CONTEXT_COLLAPSE') && contextCollapse &&
    state.transition?.reason !== 'collapse_drain_retry') {
  const drained = contextCollapse.recoverFromOverflow(messagesForQuery, querySource)
  if (drained.committed > 0) {
    state = {
      messages: drained.messages,
      // ... other fields
      transition: { reason: 'collapse_drain_retry', committed: drained.committed },
    }
    continue  // retry API call with collapsed context
  }
}
```

Context Collapse 将 staged collapses（已准备好但尚未 commit 的折叠操作）全部提交，释放上下文空间。如果已经在上一次迭代做过 drain（`state.transition?.reason !== 'collapse_drain_retry'`），则跳过这个阶段，避免无限循环。

### Stage 2: Reactive Compact

```typescript
// src/query.ts:1119-1166 (simplified)
if ((isWithheld413 || isWithheldMedia) && reactiveCompact) {
  const compacted = await reactiveCompact.tryReactiveCompact({
    hasAttempted: hasAttemptedReactiveCompact,
    querySource,
    aborted: toolUseContext.abortController.signal.aborted,
    messages: messagesForQuery,
    cacheSafeParams: {
      systemPrompt, userContext, systemContext,
      toolUseContext, forkContextMessages: messagesForQuery,
    },
  })

  if (compacted) {
    const postCompactMessages = buildPostCompactMessages(compacted)
    for (const msg of postCompactMessages) yield msg
    state = {
      messages: postCompactMessages,
      hasAttemptedReactiveCompact: true,
      transition: { reason: 'reactive_compact_retry' },
      // ...
    }
    continue  // retry with compacted context
  }

  // No recovery -- surface the withheld error
  yield lastMessage
  return { reason: isWithheldMedia ? 'image_error' : 'prompt_too_long' }
}
```

Reactive compact 与 proactive auto-compact 使用相同的 `compactConversation()` 引擎，但触发时机不同：auto-compact 在 API 调用前主动触发，reactive compact 在收到 413 错误后被动触发。`hasAttemptedReactiveCompact` 标志确保每次 prompt-too-long 只尝试一次 reactive compact。

### Stage 3: Surface Error

如果所有恢复策略都失败，被 withhold 的错误消息被 yield 出去，查询循环终止：

```typescript
// src/query.ts:1173-1175
yield lastMessage
void executeStopFailureHooks(lastMessage, toolUseContext)
return { reason: 'prompt_too_long' }
```

> **Design Insight**: 恢复失败时，查询循环有意跳过 stop hooks 的正常执行（不调用 `handleStopHooks`，而是调用 `executeStopFailureHooks`）。注释解释了原因：模型从未产生有效响应，hooks 评估它会导致死亡螺旋 -- error leads to hook blocking, which leads to retry, which leads to error again。

---

## 4. Max Output Tokens Recovery

当模型输出达到 `max_output_tokens` 限制时（输出被截断），查询循环实施两级恢复：

### Level 1: Token Limit Escalation

```typescript
// src/query.ts:1195-1221 (simplified)
const capEnabled = getFeatureValue_CACHED_MAY_BE_STALE('tengu_otk_slot_v1', false)
if (capEnabled && maxOutputTokensOverride === undefined &&
    !process.env.CLAUDE_CODE_MAX_OUTPUT_TOKENS) {
  state = {
    messages: messagesForQuery,
    maxOutputTokensOverride: ESCALATED_MAX_TOKENS,  // 8k -> 64k
    transition: { reason: 'max_output_tokens_escalate' },
    // ...
  }
  continue  // retry same request at higher limit
}
```

如果默认使用的是较低的 8k output token cap（由 `tengu_otk_slot_v1` feature flag 控制），第一次截断时自动升级到 `ESCALATED_MAX_TOKENS`（64k），重新发送相同的请求。这次升级只发生一次（通过 `maxOutputTokensOverride === undefined` 判断）。

### Level 2: Multi-Turn Recovery

```typescript
// src/query.ts:164
const MAX_OUTPUT_TOKENS_RECOVERY_LIMIT = 3
```

如果 escalation 后仍然截断（或 escalation 未启用），进入 multi-turn recovery：

```typescript
// src/query.ts:1223-1252 (simplified)
if (maxOutputTokensRecoveryCount < MAX_OUTPUT_TOKENS_RECOVERY_LIMIT) {  // < 3
  const recoveryMessage = createUserMessage({
    content: `Output token limit hit. Resume directly -- no apology, no recap of what you were doing. ` +
      `Pick up mid-thought if that is where the cut happened. Break remaining work into smaller pieces.`,
    isMeta: true,
  })

  state = {
    messages: [...messagesForQuery, ...assistantMessages, recoveryMessage],
    maxOutputTokensRecoveryCount: maxOutputTokensRecoveryCount + 1,
    transition: {
      reason: 'max_output_tokens_recovery',
      attempt: maxOutputTokensRecoveryCount + 1,
    },
    // ...
  }
  continue  // new API call with recovery prompt
}

// Recovery exhausted -- surface the withheld error
yield lastMessage
```

恢复消息的措辞经过精心设计："Resume directly -- no apology, no recap"。这避免了模型浪费宝贵的 output token 在道歉和重述上。

### Withholding During Stream

max_output_tokens 错误同样使用 withhold 机制：

```typescript
// src/query.ts:164-178
const MAX_OUTPUT_TOKENS_RECOVERY_LIMIT = 3

function isWithheldMaxOutputTokens(msg) {
  return msg?.type === 'assistant' && msg.apiError === 'max_output_tokens'
}
```

被 withhold 的 max_output_tokens 消息在流式循环中不被 yield，但仍被加入 `assistantMessages`。只有当所有恢复尝试（escalation + 3 次 multi-turn）都失败后，才被 yield 给 SDK。

> **Design Insight**: `isWithheldMaxOutputTokens` 的注释明确提到了"mirrors reactiveCompact.isWithheldPromptTooLong"的设计。两个系统独立工作、互不依赖，但使用相同的 withhold-then-decide 模式。关闭任一系统不会影响另一个的恢复路径。这是一种防御性解耦设计。

---

## 5. Model Fallback

当 `FallbackTriggeredError` 被抛出时（通常由 withRetry 在主模型持续不可用时触发），查询循环切换到 fallback model：

```typescript
// src/query.ts:893-950 (simplified)
} catch (innerError) {
  if (innerError instanceof FallbackTriggeredError && fallbackModel) {
    currentModel = fallbackModel
    attemptWithFallback = true

    // Step 1: Generate synthetic tool_results for orphaned tool_use blocks
    yield* yieldMissingToolResultBlocks(assistantMessages, 'Model fallback triggered')

    // Step 2: Clean slate
    assistantMessages.length = 0
    toolResults.length = 0
    toolUseBlocks.length = 0

    // Step 3: Discard streaming tool executor state
    if (streamingToolExecutor) {
      streamingToolExecutor.discard()
      streamingToolExecutor = new StreamingToolExecutor(tools, canUseTool, toolUseContext)
    }

    // Step 4: Strip thinking signatures (model-bound)
    if (process.env.USER_TYPE === 'ant') {
      messagesForQuery = stripSignatureBlocks(messagesForQuery)
    }

    // Step 5: Notify user
    yield createSystemMessage(
      `Switched to ${renderModelName(fallbackModel)} due to high demand for ${renderModelName(originalModel)}`,
      'warning',
    )

    continue  // retry entire request with fallback model
  }
  throw innerError
}
```

Fallback 的五步清理流程确保了干净的状态切换：
1. 为孤儿 tool_use blocks 生成 synthetic error tool_results
2. 清空所有累积的消息和工具状态
3. 丢弃 streaming tool executor 中的 pending results
4. 移除 thinking signature blocks（这些是模型特定的加密签名，跨模型使用会导致 400 错误）
5. 向用户发出降级通知

---

## 6. Streaming Fallback (In-Flight)

不同于上面的异常触发 fallback，streaming fallback 发生在模型已经开始输出后的中途切换：

```typescript
// src/query.ts:711-741 (simplified)
if (streamingFallbackOccured) {
  // Yield tombstones for orphaned assistant messages
  for (const msg of assistantMessages) {
    yield { type: 'tombstone' as const, message: msg }
  }

  // Reset all state
  assistantMessages.length = 0
  toolResults.length = 0
  toolUseBlocks.length = 0
  needsFollowUp = false

  // Fresh executor
  if (streamingToolExecutor) {
    streamingToolExecutor.discard()
    streamingToolExecutor = new StreamingToolExecutor(tools, canUseTool, toolUseContext)
  }
}
```

Tombstone 消息是一种特殊的控制信号，告诉 UI 层和 transcript 系统移除对应的助手消息。这避免了部分消息（特别是包含无效 thinking signature 的 thinking blocks）残留在对话中。

---

## 7. General Error Handler

所有上述特定恢复机制之外的错误由通用 catch 块处理：

```typescript
// src/query.ts:955-997 (simplified)
} catch (error) {
  logError(error)

  // Special case: image errors get user-friendly messages
  if (error instanceof ImageSizeError || error instanceof ImageResizeError) {
    yield createAssistantAPIErrorMessage({ content: error.message })
    return { reason: 'image_error' }
  }

  // Generate synthetic tool_results for any orphaned tool_use blocks
  yield* yieldMissingToolResultBlocks(assistantMessages, errorMessage)

  // Surface the real error (not a misleading "Request interrupted by user")
  yield createAssistantAPIErrorMessage({ content: errorMessage })

  return { reason: 'model_error', error }
}
```

注释（原文第 988-991 行）提到了一个具体的 bug 历史：SDK 消费者曾看到虚假的"Request interrupted by user"消息，实际原因是 Node 18 缺少 `Array.prototype.with()`。修复方法是 surface 真实的错误消息。

---

## 8. Abort Handling

用户中断在两个时间点被检查：

### During Streaming

```typescript
// src/query.ts:1015-1051 (simplified)
if (toolUseContext.abortController.signal.aborted) {
  if (streamingToolExecutor) {
    // Consume remaining -- executor generates synthetic tool_results for aborted tools
    for await (const update of streamingToolExecutor.getRemainingResults()) {
      if (update.message) yield update.message
    }
  } else {
    yield* yieldMissingToolResultBlocks(assistantMessages, 'Interrupted by user')
  }

  // Skip interruption message for submit-interrupts (queued message provides context)
  if (toolUseContext.abortController.signal.reason !== 'interrupt') {
    yield createUserInterruptionMessage({ toolUse: false })
  }
  return { reason: 'aborted_streaming' }
}
```

### During Tool Execution

```typescript
// src/query.ts:1484-1515 (simplified)
if (toolUseContext.abortController.signal.aborted) {
  if (toolUseContext.abortController.signal.reason !== 'interrupt') {
    yield createUserInterruptionMessage({ toolUse: true })
  }
  // Check maxTurns even on abort
  const nextTurnCountOnAbort = turnCount + 1
  if (maxTurns && nextTurnCountOnAbort > maxTurns) {
    yield createAttachmentMessage({ type: 'max_turns_reached', maxTurns, turnCount: nextTurnCountOnAbort })
  }
  return { reason: 'aborted_tools' }
}
```

`signal.reason === 'interrupt'` 是 submit-interrupt 的特殊标记：用户在模型运行时提交了新消息（而非点击"停止"），此时不需要显示"Interrupted by user"消息，因为排队的用户消息本身就提供了足够的上下文。

---

## 9. Stop Hook Error Recovery

Stop hooks 是在模型响应完成后执行的检查钩子。当 stop hook 报告 blocking error 时，查询循环会重新发起 API 调用：

```typescript
// src/query.ts:1282-1306 (simplified)
if (stopHookResult.blockingErrors.length > 0) {
  state = {
    messages: [
      ...messagesForQuery,
      ...assistantMessages,
      ...stopHookResult.blockingErrors,
    ],
    // Preserve hasAttemptedReactiveCompact -- resetting to false here
    // caused an infinite loop: compact -> still too long -> error ->
    // stop hook blocking -> compact -> ...
    hasAttemptedReactiveCompact,
    stopHookActive: true,
    transition: { reason: 'stop_hook_blocking' },
    // ...
  }
  continue
}
```

注释中记录了一个重要的 bug 修复：`hasAttemptedReactiveCompact` 不能在 stop hook blocking 时重置为 `false`。如果重置，会导致这样的死亡螺旋：compact --> 仍然 too long --> error --> stop hook blocking --> compact --> ...（无限循环，消耗大量 API 调用）。

---

## 10. Error Recovery Summary Table

| Error Type | Recovery Strategy | Max Attempts | State Impact |
|---|---|---|---|
| 429 Rate Limit | Exponential backoff | 10 | 透明重试，用户不可见 |
| 529 Overloaded | Exponential backoff（仅前台） | 3 | yield api_retry 系统消息 |
| prompt-too-long | Collapse drain -> Reactive compact -> Surface | 1 + 1 | 可能替换整个 messages 数组 |
| max_output_tokens | Escalate 8k->64k -> Multi-turn recovery -> Surface | 1 + 3 | 追加 recovery message |
| Image/Media size | Reactive compact (strip media) | 1 | 可能替换整个 messages 数组 |
| Model unavailable | FallbackTriggeredError -> Fallback model | 1 | 切换模型，清空累积状态 |
| Streaming fallback | Tombstone + reset | 1 | 清空累积状态，重新开始 |
| Auto-compact failure | Circuit breaker | 3 consecutive | 停止尝试 auto-compact |
| Connection (ECONNRESET) | Automatic retry | per withRetry | 透明重试 |
| General error | Surface error message | 0 | 生成 synthetic tool_results 后终止 |

> **Design Insight**: 整个错误恢复系统遵循一个统一的原则：**withhold-then-decide**。可恢复的错误在流式输出期间被扣留，不立即暴露给 SDK 调用方。只有当所有恢复策略都失败后，错误才被 surface。这避免了 SDK 消费者（如 Claude Desktop）在看到中间错误时过早终止会话，同时恢复循环仍在后台工作。

---

- Previous: [2.3 Automatic Context Compaction](./23-auto-compact.md)
- Next: [Chapter 3: Tool System](../c03-tools/)
