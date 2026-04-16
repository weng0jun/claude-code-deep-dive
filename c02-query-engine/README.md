# Chapter 2: Query Engine and Core Loop (c02-query-engine)

## Overview

This chapter explores how a user message is transformed into an LLM API call, how the streaming response is processed, how tool execution is orchestrated within a loop, and how the system manages context window pressure through automatic compaction and error recovery.

The chapter picks up where Chapter 1 (startup) leaves off: a `QueryEngine` instance has been created and is ready to receive user input. It ends at the boundary of Chapter 3 (tool system), treating tool execution as a black box that produces `tool_result` messages.

## Articles

| # | File | Title | Key Topic |
|---|------|-------|-----------|
| 1 | [21-query-engine-architecture.md](./21-query-engine-architecture.md) | QueryEngine Architecture | Session lifecycle, system prompt assembly, message management |
| 2 | [22-query-loop.md](./22-query-loop.md) | The Core Query Loop | API call, streaming, tool execution loop, state transitions |
| 3 | [23-auto-compact.md](./23-auto-compact.md) | Automatic Context Compaction | Token threshold, compaction strategies, microcompact, snip |
| 4 | [24-error-recovery.md](./24-error-recovery.md) | Error Recovery Mechanisms | API retry, max_output_tokens recovery, prompt-too-long, reactive compact |

## Key Source Files

| File | Lines | Role |
|------|-------|------|
| `src/QueryEngine.ts` | 1,295 | Session-level orchestrator, wraps `query()` for SDK/headless use |
| `src/query.ts` | 1,729 | Core query loop: API call, streaming, tool execution, state transitions |
| `src/query/tokenBudget.ts` | 93 | Token budget continuation logic (COMPLETION_THRESHOLD = 0.9) |
| `src/query/config.ts` | 46 | Immutable per-query config snapshot |
| `src/query/deps.ts` | 40 | Dependency injection for testability |
| `src/query/stopHooks.ts` | 473 | Stop hook execution after model response |
| `src/services/compact/autoCompact.ts` | 351 | Auto-compaction trigger, threshold calculation, circuit breaker |
| `src/services/compact/compact.ts` | ~800 | Compaction execution (forked agent) |
| `src/services/compact/microCompact.ts` | ~200 | Per-tool-result content trimming |
| `src/services/api/withRetry.ts` | ~400 | API retry with exponential backoff |
| `src/services/api/errors.ts` | ~200 | Error classification, prompt-too-long detection |
| `src/utils/queryContext.ts` | ~100 | System prompt and context assembly |
| `src/utils/contextSuggestions.ts` | ~200 | Context health diagnostics |

## Architecture Summary

```
User Message
    |
    v
QueryEngine.submitMessage()      -- session orchestrator
    |
    +-- processUserInput()        -- slash commands, attachments
    +-- fetchSystemPromptParts()  -- system prompt + user/system context
    |
    v
query()                           -- core loop entry
    |
    v
queryLoop() [while(true)]        -- the agentic loop
    |
    +-- snipCompact               -- trim old history (feature-gated)
    +-- microcompact              -- shrink individual tool results
    +-- autoCompactIfNeeded       -- full context summarization
    +-- deps.callModel()          -- API call with streaming
    +-- tool execution            -- Chapter 3 territory
    +-- attachments/prefetch      -- memory, skills, queued commands
    +-- stopHooks                 -- post-response hooks
    +-- state transition          -- continue or terminate
```

## Navigation

- Previous: [Chapter 1: Bootstrap and Startup](../c01-bootstrap/)
- Next: [Chapter 3: Tool System](../c03-tools/)
