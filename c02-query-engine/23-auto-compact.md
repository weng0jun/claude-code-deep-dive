# 2.3 Automatic Context Compaction

## Involved Files

| File | Lines | Role |
|------|-------|------|
| `src/services/compact/autoCompact.ts` | 1-351 | Auto-compact threshold logic, circuit breaker, `autoCompactIfNeeded()` |
| `src/services/compact/compact.ts` | ~800 | `compactConversation()` -- 执行实际的压缩（forked agent） |
| `src/services/compact/microCompact.ts` | ~200 | `microcompactMessages()` -- per-tool-result content trimming |
| `src/services/compact/postCompactCleanup.ts` | -- | Post-compact state reset |
| `src/services/compact/sessionMemoryCompact.ts` | -- | Session memory compaction strategy |
| `src/query.ts` | 400-535 | Compaction pipeline orchestration in query loop |
| `src/utils/tokens.ts` | -- | `tokenCountWithEstimation()` -- token counting |
| `src/utils/context.ts` | -- | `getContextWindowForModel()` -- context window size |
| `src/utils/contextSuggestions.ts` | 1-200 | Context health diagnostics |

---

## 1. The Three-Layer Compaction Architecture

Claude Code 采用三层递进的上下文压缩策略，在每次查询循环迭代中按顺序执行：

```mermaid
flowchart TD
    INPUT["messagesForQuery"] --> SNIP["Layer 1: Snip Compact<br/>(feature-gated HISTORY_SNIP)<br/>Remove oldest messages"]
    SNIP --> MC["Layer 2: Microcompact<br/>(always active)<br/>Trim individual tool results"]
    MC --> COLLAPSE["Layer 2.5: Context Collapse<br/>(feature-gated CONTEXT_COLLAPSE)<br/>Read-time projection"]
    COLLAPSE --> AC{"Layer 3: Auto-Compact<br/>Token count > threshold?"}
    AC -->|No| API["Proceed to API call"]
    AC -->|Yes| COMPACT["compactConversation()<br/>Full summarization via forked agent"]
    COMPACT --> API
```

每一层操作不同粒度的内容，且按设计可以共存（"not mutually exclusive"）：snip 可能释放了部分 token，但 token 用量仍超过 auto-compact 阈值，此时 auto-compact 仍会触发。

---

## 2. Layer 1: Snip Compact

Snip compact 是最轻量的压缩层，整体被 `HISTORY_SNIP` feature gate 保护：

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

Snip 的核心思想是移除最旧的消息段落（不需要 LLM 总结），并通过 `snipTokensFreed` 告知后续层有多少 token 被释放。这个值被传递给 `autoCompactIfNeeded` 的 `snipTokensFreed` 参数，用于修正 token 计数（因为 `tokenCountWithEstimation` 使用的是最后一条 assistant message 的 API 报告的 usage，该 usage 反映的是 snip 之前的上下文大小）。

---

## 3. Layer 2: Microcompact

Microcompact 对单个 tool_result 的内容进行裁剪，而非对整个对话进行压缩：

```typescript
// src/services/compact/microCompact.ts:41-50 (tool whitelist)
const COMPACTABLE_TOOLS = new Set<string>([
  FILE_READ_TOOL_NAME,
  ...SHELL_TOOL_NAMES,        // Bash 和其他 shell 工具
  GREP_TOOL_NAME,
  GLOB_TOOL_NAME,
  WEB_SEARCH_TOOL_NAME,
  WEB_FETCH_TOOL_NAME,
  FILE_EDIT_TOOL_NAME,
  FILE_WRITE_TOOL_NAME,
])
```

只有白名单中的工具结果会被 microcompact 处理。Microcompact 有两种实现模式：

1. **标准 Microcompact** -- 基于 token 估算截断过大的 tool result 内容
2. **Cached Microcompact** (feature-gated `CACHED_MICROCOMPACT`) -- 利用 API 的 cache editing 能力，发送 cache deletion 指令而非直接修改消息内容

Cached microcompact 的边界消息（boundary message）被延迟到 API 响应之后才 yield，因为需要使用 API 返回的 `cache_deleted_input_tokens` 实际值而非客户端估算值：

```typescript
// src/query.ts:870-892
if (feature('CACHED_MICROCOMPACT') && pendingCacheEdits) {
  const usage = lastAssistant?.message.usage
  const cumulativeDeleted = usage
    ? ((usage as unknown as Record<string, number>).cache_deleted_input_tokens ?? 0)
    : 0
  const deletedTokens = Math.max(0, cumulativeDeleted - pendingCacheEdits.baselineCacheDeletedTokens)
  if (deletedTokens > 0) {
    yield createMicrocompactBoundaryMessage(
      pendingCacheEdits.trigger,
      0, deletedTokens,
      pendingCacheEdits.deletedToolIds,
      [],
    )
  }
}
```

---

## 4. Layer 3: Auto-Compact -- Threshold Calculation

Auto-compact 的触发取决于一个精确的 token 阈值计算链：

```mermaid
flowchart LR
    CW["Context Window Size<br/>(model-specific)"] --> ECW["Effective Context Window<br/>= CW - min(maxOutputTokens, 20,000)"]
    ECW --> ACT["Auto-Compact Threshold<br/>= ECW - 13,000"]
    ECW --> WT["Warning Threshold<br/>= ECW - 20,000"]
    ECW --> BL["Blocking Limit<br/>= ECW - 3,000"]
```

具体实现：

```typescript
// src/services/compact/autoCompact.ts:28-48 (simplified)
const MAX_OUTPUT_TOKENS_FOR_SUMMARY = 20_000

export function getEffectiveContextWindowSize(model: string): number {
  const reservedTokensForSummary = Math.min(
    getMaxOutputTokensForModel(model),
    MAX_OUTPUT_TOKENS_FOR_SUMMARY,
  )
  let contextWindow = getContextWindowForModel(model, getSdkBetas())

  // Allow override via CLAUDE_CODE_AUTO_COMPACT_WINDOW
  const autoCompactWindow = process.env.CLAUDE_CODE_AUTO_COMPACT_WINDOW
  if (autoCompactWindow) {
    const parsed = parseInt(autoCompactWindow, 10)
    if (!isNaN(parsed) && parsed > 0) {
      contextWindow = Math.min(contextWindow, parsed)
    }
  }

  return contextWindow - reservedTokensForSummary
}
```

四个关键的 buffer 常量：

| Constant | Value | Purpose |
|----------|-------|---------|
| `MAX_OUTPUT_TOKENS_FOR_SUMMARY` | 20,000 | 为压缩摘要的输出预留空间（基于 p99.99 = 17,387） |
| `AUTOCOMPACT_BUFFER_TOKENS` | 13,000 | Auto-compact 触发缓冲区 |
| `WARNING_THRESHOLD_BUFFER_TOKENS` | 20,000 | 上下文接近满的警告阈值 |
| `MANUAL_COMPACT_BUFFER_TOKENS` | 3,000 | 阻塞限制缓冲区（为手动 /compact 保留空间） |

以 200k context window 的模型为例：
- Effective context window = 200,000 - 20,000 = 180,000
- Auto-compact threshold = 180,000 - 13,000 = 167,000
- Blocking limit = 180,000 - 3,000 = 177,000

> **Design Insight**: Auto-compact 阈值和 blocking limit 之间有 10,000 token 的间隙（177,000 - 167,000）。这个间隙的存在是因为 auto-compact 需要时间执行（forked agent 需要调用 API），期间模型可能继续产生输出。如果 auto-compact 失败（比如网络问题），用户仍有约 10,000 token 的空间来手动执行 `/compact`。

---

## 5. Auto-Compact: Execution Flow

```typescript
// src/services/compact/autoCompact.ts:241-351 (simplified)
export async function autoCompactIfNeeded(
  messages, toolUseContext, cacheSafeParams,
  querySource, tracking, snipTokensFreed,
) {
  // Guard: disabled by env/config
  if (isEnvTruthy(process.env.DISABLE_COMPACT)) return { wasCompacted: false }

  // Guard: circuit breaker (3 consecutive failures)
  if (tracking?.consecutiveFailures >= MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES) {
    return { wasCompacted: false }
  }

  // Guard: should we compact?
  const shouldCompact = await shouldAutoCompact(messages, model, querySource, snipTokensFreed)
  if (!shouldCompact) return { wasCompacted: false }

  // Strategy 1: Session memory compaction (experiment)
  const sessionMemoryResult = await trySessionMemoryCompaction(
    messages, toolUseContext.agentId, autoCompactThreshold,
  )
  if (sessionMemoryResult) {
    runPostCompactCleanup(querySource)
    return { wasCompacted: true, compactionResult: sessionMemoryResult }
  }

  // Strategy 2: Traditional compaction (forked agent)
  try {
    const compactionResult = await compactConversation(
      messages, toolUseContext, cacheSafeParams,
      true,       // suppressUserQuestions
      undefined,  // no custom instructions
      true,       // isAutoCompact
      recompactionInfo,
    )
    runPostCompactCleanup(querySource)
    return { wasCompacted: true, compactionResult, consecutiveFailures: 0 }
  } catch (error) {
    const nextFailures = (tracking?.consecutiveFailures ?? 0) + 1
    return { wasCompacted: false, consecutiveFailures: nextFailures }
  }
}
```

### Circuit Breaker Pattern

```typescript
// src/services/compact/autoCompact.ts:67-69
const MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES = 3
```

注释引用了具体的数据：2026 年 3 月 10 日的分析显示 1,279 个会话有 50 次以上的连续失败（最高达 3,272 次），每天浪费约 250,000 次 API 调用。Circuit breaker 在 3 次连续失败后停止重试，失败计数通过 `AutoCompactTrackingState.consecutiveFailures` 在查询循环迭代间传递，成功时重置为 0。

### Recursion Guards

`shouldAutoCompact()` 中有多个递归保护，防止特定查询源触发 auto-compact：

```typescript
// src/services/compact/autoCompact.ts:170-184 (simplified)
// compact 和 session_memory 是 forked agents，会死锁
if (querySource === 'session_memory' || querySource === 'compact') return false

// context-collapse agent 共享模块级状态，compact 会破坏 main thread 的 committed log
if (feature('CONTEXT_COLLAPSE')) {
  if (querySource === 'marble_origami') return false
}
```

### Compaction Strategy Hierarchy

Auto-compact 尝试两种策略，按优先级排列：

1. **Session Memory Compaction** -- 利用已有的 session memory 作为压缩摘要，避免额外的 API 调用
2. **Traditional Compaction** -- 通过 `compactConversation()` 发起一个 forked agent 调用，让 LLM 生成完整的对话摘要

> **Design Insight**: Auto-compact 不是简单地"丢弃旧消息"。它通过一个完整的 LLM 调用（forked agent）来生成对话摘要，确保关键上下文被保留。这是一个昂贵但高质量的操作：基于 p99.99 的数据，摘要输出最多可达 17,387 token（因此预留了 20,000 token 的空间）。

---

## 6. shouldAutoCompact(): The Guard Chain

`shouldAutoCompact` 函数包含一个长链的 guard 条件，每个 guard 都有详细的原因注释：

```typescript
// src/services/compact/autoCompact.ts:160-238 (guards chain)
export async function shouldAutoCompact(messages, model, querySource, snipTokensFreed) {
  // 1. Recursion guard: compact/session_memory agents
  if (querySource === 'session_memory' || querySource === 'compact') return false

  // 2. Recursion guard: context-collapse agent (feature-gated)
  if (feature('CONTEXT_COLLAPSE')) {
    if (querySource === 'marble_origami') return false
  }

  // 3. Config check: user/env disabled
  if (!isAutoCompactEnabled()) return false

  // 4. Reactive-only mode (feature-gated): let API 413 trigger reactive compact
  if (feature('REACTIVE_COMPACT')) {
    if (getFeatureValue_CACHED_MAY_BE_STALE('tengu_cobalt_raccoon', false)) return false
  }

  // 5. Context-collapse mode: collapse owns headroom management
  if (feature('CONTEXT_COLLAPSE')) {
    if (isContextCollapseEnabled()) return false
  }

  // 6. Token count check
  const tokenCount = tokenCountWithEstimation(messages) - snipTokensFreed
  const { isAboveAutoCompactThreshold } = calculateTokenWarningState(tokenCount, model)
  return isAboveAutoCompactThreshold
}
```

Guard 5 的注释特别值得注意：Context Collapse 在 90% 容量时 commit collapses，95% 时执行 blocking spawn。Auto-compact 阈值（约 93%）恰好落在这两个点之间，如果不禁用会与 Context Collapse 竞争并通常获胜，破坏 collapse 保留的细粒度上下文。

---

## 7. Post-Compact: Message Reconstruction

Auto-compact 成功后，查询循环用压缩后的消息替换当前消息，并重置跟踪状态：

```typescript
// src/query.ts:470-543 (simplified)
if (compactionResult) {
  // Reset tracking for new compact boundary
  tracking = {
    compacted: true,
    turnId: deps.uuid(),
    turnCounter: 0,
    consecutiveFailures: 0,
  }

  const postCompactMessages = buildPostCompactMessages(compactionResult)
  for (const message of postCompactMessages) {
    yield message   // yield compact boundary + summary messages
  }
  messagesForQuery = postCompactMessages

  // task_budget: capture pre-compact context for remaining budget
  if (params.taskBudget) {
    const preCompactContext = finalContextTokensFromLastResponse(messagesForQuery)
    taskBudgetRemaining = Math.max(
      0,
      (taskBudgetRemaining ?? params.taskBudget.total) - preCompactContext,
    )
  }
}
```

`buildPostCompactMessages()` 返回的消息数组通常包含：
1. 一条 compact_boundary 系统消息（标记压缩边界）
2. 一条包含对话摘要的用户消息
3. 保留的 attachment 消息（文件变更、hook 结果等）

---

## 8. Token Warning States

`calculateTokenWarningState()` 计算四个分层的警告状态：

```typescript
// src/services/compact/autoCompact.ts:93-145 (simplified)
export function calculateTokenWarningState(tokenUsage, model) {
  const autoCompactThreshold = getAutoCompactThreshold(model)
  const threshold = isAutoCompactEnabled()
    ? autoCompactThreshold
    : getEffectiveContextWindowSize(model)

  const percentLeft = Math.max(0,
    Math.round(((threshold - tokenUsage) / threshold) * 100),
  )

  return {
    percentLeft,
    isAboveWarningThreshold: tokenUsage >= threshold - 20_000,
    isAboveErrorThreshold:   tokenUsage >= threshold - 20_000,
    isAboveAutoCompactThreshold: isAutoCompactEnabled() && tokenUsage >= autoCompactThreshold,
    isAtBlockingLimit: tokenUsage >= actualContextWindow - 3_000,
  }
}
```

`percentLeft` 的含义取决于 auto-compact 是否启用：
- 启用时：相对于 auto-compact 阈值的剩余百分比
- 禁用时：相对于 effective context window 的剩余百分比

这个值在 UI 中显示为上下文使用条（context bar），由 `src/utils/contextSuggestions.ts` 中的 `NEAR_CAPACITY_PERCENT = 80` 用于触发"接近满"的建议。

---

## 9. Blocking Limit: The Last Defense

当 auto-compact 关闭（或所有恢复策略都不适用）时，query loop 在 API 调用前检查 blocking limit：

```typescript
// src/query.ts:628-648 (simplified)
if (
  !compactionResult &&                    // compaction didn't just run
  querySource !== 'compact' &&            // not the compact agent itself
  querySource !== 'session_memory' &&     // not session memory agent
  !(reactiveCompact?.isReactiveCompactEnabled() && isAutoCompactEnabled()) &&
  !collapseOwnsIt                         // context-collapse not active
) {
  const { isAtBlockingLimit } = calculateTokenWarningState(
    tokenCountWithEstimation(messagesForQuery) - snipTokensFreed,
    model,
  )
  if (isAtBlockingLimit) {
    yield createAssistantAPIErrorMessage({
      content: PROMPT_TOO_LONG_ERROR_MESSAGE,
      error: 'invalid_request',
    })
    return { reason: 'blocking_limit' }
  }
}
```

这段代码有多个条件确保不误报：
- 刚执行完 compaction 后跳过（compaction 结果已经过验证）
- compact/session_memory agent 自身跳过（否则会死锁）
- reactive compact 或 context collapse 激活时跳过（它们有自己的恢复策略）

---

## 10. Configuration and Overrides

Auto-compact 系统提供了丰富的配置选项：

| Environment Variable | Purpose |
|---------------------|---------|
| `DISABLE_COMPACT` | 完全禁用所有压缩（包括手动 /compact） |
| `DISABLE_AUTO_COMPACT` | 仅禁用自动压缩（保留手动 /compact） |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | 覆盖 context window 大小上限 |
| `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` | 以百分比覆盖 auto-compact 阈值 |
| `CLAUDE_CODE_BLOCKING_LIMIT_OVERRIDE` | 覆盖 blocking limit 值 |

用户配置通过 `getGlobalConfig().autoCompactEnabled` 控制，默认为 `true`。

---

## Summary

Claude Code 的上下文压缩是一个多层递进系统：

1. **Snip** -- 最轻量，直接移除旧消息段，不需要 LLM 调用
2. **Microcompact** -- 中等粒度，裁剪单个 tool result，保持消息结构完整
3. **Context Collapse** -- 读时投影，将多个消息折叠为摘要视图
4. **Auto-Compact** -- 最重量级，通过 forked agent LLM 调用生成完整摘要
5. **Reactive Compact** -- 应急策略，在 API 返回 prompt-too-long 后触发（详见 2.4）

这些层按设计可以共存、互补，每层解决不同规模的上下文压力。Circuit breaker（3 次失败上限）和精确的 guard chain 确保了系统在异常情况下不会进入无限重试循环。

---

- Previous: [2.2 The Core Query Loop](./22-query-loop.md)
- Next: [2.4 Error Recovery Mechanisms](./24-error-recovery.md)
