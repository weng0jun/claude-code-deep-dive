# 0.3 查询引擎概览 -- Query Engine Overview

> 查询引擎是 Claude Code 的心脏。它将用户消息发送给 LLM，解析流式响应，执行工具调用，并在 token 超限时自动压缩上下文，形成一个自驱动的循环。

## 涉及的文件

| 文件（完整路径） | 职责 | 规模 |
|------------------|------|------|
| `src/query.ts` | 核心 Query Loop：API 调用、流式处理、工具执行、自动压缩 | 1,729 行 |
| `src/QueryEngine.ts` | 会话级查询引擎：管理消息历史、System Prompt 组装、多轮对话 | 1,295 行 |
| `src/services/tools/toolExecution.ts` | 工具执行引擎：并发控制、Hook 触发、结果收集 | ~600 行 |
| `src/services/tools/toolOrchestration.ts` | 工具编排：批量执行、依赖排序 | ~200 行 |
| `src/services/compact/autoCompact.ts` | 自动上下文压缩触发逻辑 | ~200 行 |
| `src/query/tokenBudget.ts` | Token 预算追踪和 stop_reason 判断 | ~70 行 |

## 两层架构

查询引擎分为两层：

```
QueryEngine.ts（会话层）
    ├── 管理消息历史（messages[]）
    ├── 组装 System Prompt（工具描述 + 上下文 + CLAUDE.md）
    ├── 处理用户输入（斜杠命令 vs 自然语言）
    └── 调用 query()
         │
         ▼
query.ts（请求层）
    ├── 调用 Anthropic API（流式）
    ├── 解析 streaming events
    ├── 执行工具调用（tool_use blocks）
    ├── 自动压缩（token 超限时）
    └── 循环直到 end_turn 或用户中断
```

## 核心 Query Loop

```mermaid
flowchart TD
    START[用户消息] --> PREP[组装 System Prompt + Messages]
    PREP --> API[调用 Anthropic API<br/>流式响应]
    API --> STREAM{解析 stream events}

    STREAM -->|text delta| RENDER[渲染文本到终端]
    STREAM -->|tool_use| EXEC[执行工具调用]
    STREAM -->|end_turn| DONE[返回结果]
    STREAM -->|max_tokens| RECOVER[Recovery: 重试<br/>MAX_OUTPUT_TOKENS_RECOVERY_LIMIT = 3]

    EXEC --> RESULT[收集工具结果]
    RESULT --> CHECK{Token 超限？}
    CHECK -->|是| COMPACT[自动压缩上下文]
    CHECK -->|否| API

    COMPACT --> API
    RECOVER --> API

    DONE --> END[等待下一条用户消息]

    classDef apiCall fill:#fff3e0
    classDef decision fill:#e1f5fe
    class API,EXEC apiCall
    class STREAM,CHECK decision
```

## 关键机制

### 1. 流式响应处理

`query.ts` 使用 async generator 处理 Anthropic API 的 Server-Sent Events，每个 event 被解析为 `StreamEvent` 类型并 yield 给上层：

```typescript
// src/query.ts（概念简化）
async function* query(messages, tools, systemPrompt) {
  const stream = await anthropicApi.messages.stream(...)

  for await (const event of stream) {
    if (event.type === 'content_block_delta') {
      yield { type: 'text', text: event.delta.text }    // ← 文本片段
    }
    if (event.type === 'content_block_start' && event.content_block.type === 'tool_use') {
      yield { type: 'tool_use', toolUse: event.content_block }  // ← 工具调用
    }
  }
}
```

### 2. 自动上下文压缩

当 token 使用量接近模型上限时（`NEAR_CAPACITY_PERCENT = 80`），系统自动触发压缩：

```typescript
// src/services/compact/autoCompact.ts（简化）
const NEAR_CAPACITY_PERCENT = 80

function calculateTokenWarningState(usage, limit) {
  const percentage = (usage / limit) * 100
  if (percentage >= NEAR_CAPACITY_PERCENT) {
    return 'near_capacity'  // ← 触发自动压缩
  }
}
```

### 3. Output Token Recovery

当 LLM 因 `max_tokens` 截断时，最多重试 3 次（`MAX_OUTPUT_TOKENS_RECOVERY_LIMIT = 3`，`src/query.ts:164`）。

> **设计洞察 -- Query Loop 是"引擎"而非"管道"**：传统的请求-响应模型是线性管道（发请求→收响应→完成）。Claude Code 的 Query Loop 是自驱动引擎：一次 API 调用可能触发多个工具调用，每个工具的结果又触发下一轮 API 调用，直到 LLM 认为任务完成（`end_turn`）。这个循环是 Claude Code 能够自主完成复杂任务的核心机制。

> **设计洞察 -- Token Budget 是隐形的节流阀**：`tokenBudget.ts` 中的 `COMPLETION_THRESHOLD = 0.9` 和 `DIMINISHING_THRESHOLD = 500` 决定了何时认为 LLM 在"磨洋工"（输出大量 token 但进展缓慢）。这个机制防止 LLM 在一轮中消耗过多 token，是成本控制的关键。

> **下一节**：[0.4 工具系统概览](./04-tool-system-overview.md)
> 返回 [Chapter 0 目录](./README.md)
