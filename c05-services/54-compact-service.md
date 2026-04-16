# 5.4 上下文压缩

## 涉及的文件

| 文件 | 职责 |
|------|------|
| `src/services/compact/compact.ts` | 核心压缩逻辑 -- `compactConversation()` 入口 |
| `src/services/compact/autoCompact.ts` | 自动压缩触发策略与熔断器 |
| `src/services/compact/prompt.ts` | 压缩 prompt 模板与摘要格式化 |
| `src/services/compact/grouping.ts` | 消息按 API 轮次分组 |
| `src/services/compact/microCompact.ts` | 微型压缩 -- tool_result 级别的精简 |
| `src/services/compact/apiMicrocompact.ts` | API 端微型压缩 |
| `src/services/compact/sessionMemoryCompact.ts` | Session Memory 压缩策略 |
| `src/services/compact/postCompactCleanup.ts` | 压缩后清理 |
| `src/services/compact/compactWarningHook.ts` | 上下文接近上限时的 UI 警告 |
| `src/services/compact/timeBasedMCConfig.ts` | 基于时间的微型压缩配置 |

---

## 1. 为什么需要上下文压缩

LLM 的上下文窗口是有限资源。一个典型的 Claude Code 会话可能包含数百轮工具调用、文件读取结果和代码编辑，token 消耗很快逼近上限。上下文压缩的核心目标是：**在不丢失关键信息的前提下，将对话历史压缩为一段结构化摘要，释放上下文空间继续工作。**

```mermaid
flowchart LR
    A[对话消息<br/>150K tokens] --> B{触发条件}
    B -->|自动| C[autoCompact]
    B -->|手动| D[/compact 命令]
    B -->|反应式| E[API 返回<br/>prompt_too_long]
    
    C --> F[压缩引擎]
    D --> F
    E --> F
    
    F --> G[Session Memory<br/>压缩]
    F --> H[传统全量压缩]
    F --> I[部分压缩<br/>保留近期消息]
    
    G --> J[新对话<br/>~30K tokens]
    H --> J
    I --> J
```

---

## 2. 自动压缩触发策略

`autoCompact.ts` 中的阈值计算是压缩系统的入口控制器：

```typescript
// src/services/compact/autoCompact.ts:72-91
export function getAutoCompactThreshold(model: string): number {
  const effectiveContextWindow = getEffectiveContextWindowSize(model)
  const autocompactThreshold =
    effectiveContextWindow - AUTOCOMPACT_BUFFER_TOKENS  // 13000
  // ...
  return autocompactThreshold
}
```

**关键缓冲区常量：**

| 常量 | 值 | 含义 |
|------|----|------|
| `AUTOCOMPACT_BUFFER_TOKENS` | 13,000 | 自动压缩触发缓冲 |
| `WARNING_THRESHOLD_BUFFER_TOKENS` | 20,000 | UI 警告阈值缓冲 |
| `ERROR_THRESHOLD_BUFFER_TOKENS` | 20,000 | 错误提示阈值缓冲 |
| `MANUAL_COMPACT_BUFFER_TOKENS` | 3,000 | 手动压缩阻塞限制缓冲 |
| `MAX_OUTPUT_TOKENS_FOR_SUMMARY` | 20,000 | 压缩摘要输出上限 |
| `MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES` | 3 | 熔断器阈值 |

**熔断器设计：** 连续 3 次自动压缩失败后，停止尝试。注释引用了具体数据 -- 2026年3月的分析显示 1,279 个会话累计超过 50 次连续失败（最高 3,272 次），浪费了约 25 万次 API 调用/天。

```typescript
// src/services/compact/autoCompact.ts:257-265
if (
  tracking?.consecutiveFailures !== undefined &&
  tracking.consecutiveFailures >= MAX_CONSECUTIVE_AUTOCOMPACT_FAILURES
) {
  return { wasCompacted: false }
}
```

---

## 3. 压缩策略优先级

`autoCompactIfNeeded` 按优先级尝试三种压缩策略：

```typescript
// src/services/compact/autoCompact.ts:287-309
// 1. 尝试 Session Memory 压缩
const sessionMemoryResult = await trySessionMemoryCompaction(
  messages,
  toolUseContext.agentId,
  recompactionInfo.autoCompactThreshold,
)
if (sessionMemoryResult) {
  // ...
  return { wasCompacted: true, compactionResult: sessionMemoryResult }
}

// 2. 传统全量压缩
const compactionResult = await compactConversation(
  messages,
  toolUseContext,
  cacheSafeParams,
  true,     // suppressUserQuestions
  undefined, // customInstructions
  true,     // isAutoCompact
  recompactionInfo,
)
```

Session Memory 压缩更轻量 -- 它利用已有的会话记忆系统裁剪消息，而不需要调用 LLM 生成摘要。如果 Session Memory 压缩不足以释放足够空间，才降级到传统全量压缩。

---

## 4. 消息分组策略

`grouping.ts` 将消息按 API 轮次分组，这是部分压缩（只压缩老消息、保留近期消息）的基础：

```typescript
// src/services/compact/grouping.ts:22-63
export function groupMessagesByApiRound(messages: Message[]): Message[][] {
  const groups: Message[][] = []
  let current: Message[] = []
  let lastAssistantId: string | undefined

  for (const msg of messages) {
    if (
      msg.type === 'assistant' &&
      msg.message.id !== lastAssistantId &&
      current.length > 0
    ) {
      groups.push(current)
      current = [msg]
    } else {
      current.push(msg)
    }
    if (msg.type === 'assistant') {
      lastAssistantId = msg.message.id
    }
  }
  if (current.length > 0) {
    groups.push(current)
  }
  return groups
}
```

> **设计洞察 -- 从"人类轮次"到"API 轮次"的演进**
>
> 早期版本按"真实用户消息"分组，但这对 SDK/CCR/eval 调用者来说完全失效 -- 这些场景下整个工作负载可能只有一个人类消息，数百轮工具调用都在同一个"人类轮次"内。改为 assistant message ID 边界后，分组粒度从"用户意图级别"细化到"API 请求级别"，使得反应式压缩可以逐组裁剪。

---

## 5. 压缩 Prompt 模板

`prompt.ts` 定义了两类压缩 prompt：

**全量压缩** (`BASE_COMPACT_PROMPT`) 要求模型生成包含 9 个章节的结构化摘要：
1. Primary Request and Intent
2. Key Technical Concepts
3. Files and Code Sections
4. Errors and fixes
5. Problem Solving
6. All user messages
7. Pending Tasks
8. Current Work
9. Optional Next Step

**部分压缩** (`PARTIAL_COMPACT_PROMPT`) 只总结近期消息，保留早期消息原文。另有 `PARTIAL_COMPACT_UP_TO_PROMPT` 变体用于"向上压缩"（总结前缀、保留后缀）。

所有 prompt 都以 `NO_TOOLS_PREAMBLE` 开头，严格禁止工具调用：

```typescript
// src/services/compact/prompt.ts:19-26
const NO_TOOLS_PREAMBLE = `CRITICAL: Respond with TEXT ONLY. Do NOT call any tools.

- Do NOT use Read, Bash, Grep, Glob, Edit, Write, or ANY other tool.
- You already have all the context you need in the conversation above.
- Tool calls will be REJECTED and will waste your only turn — you will fail the task.
- Your entire response must be plain text: an <analysis> block followed by a <summary> block.

`
```

> **设计洞察 -- 分析区块作为草稿本**
>
> `<analysis>` 标签是一个巧妙的 prompt 工程技巧。它让模型先进行详细分析（提高摘要质量），然后 `formatCompactSummary()` 在后处理阶段将 `<analysis>` 区块完全删除，只保留 `<summary>` 区块的内容。模型的"思考过程"在运行时被消费但不会进入上下文。

---

## 6. 摘要后处理

```typescript
// src/services/compact/prompt.ts:311-335
export function formatCompactSummary(summary: string): string {
  let formattedSummary = summary
  // 删除 analysis 区块
  formattedSummary = formattedSummary.replace(
    /<analysis>[\s\S]*?<\/analysis>/,
    '',
  )
  // 提取并格式化 summary 区块
  const summaryMatch = formattedSummary.match(/<summary>([\s\S]*?)<\/summary>/)
  if (summaryMatch) {
    const content = summaryMatch[1] || ''
    formattedSummary = formattedSummary.replace(
      /<summary>[\s\S]*?<\/summary>/,
      `Summary:\n${content.trim()}`,
    )
  }
  formattedSummary = formattedSummary.replace(/\n\n+/g, '\n\n')
  return formattedSummary.trim()
}
```

最终生成的用户消息包含：
- 摘要正文
- transcript 路径（可回溯完整历史）
- 是否保留了近期消息的指示
- 是否应跳过跟进问题（自动压缩时）

---

## 7. 递归保护

自动压缩包含多层递归保护：

```typescript
// src/services/compact/autoCompact.ts:171-183
// 递归保护：session_memory 和 compact 本身是 forked agent
if (querySource === 'session_memory' || querySource === 'compact') {
  return false
}
// marble_origami 是 ctx-agent -- 其上下文爆满时 autocompact 会破坏主线程
if (feature('CONTEXT_COLLAPSE')) {
  if (querySource === 'marble_origami') {
    return false
  }
}
```

此外，Context Collapse 模式下的自动压缩也被抑制 -- 因为 Context Collapse 系统在 90% 和 95% 阈值处有自己的管理策略，autocompact 在 93% 左右触发会与之竞争。

---

## 本章小结

上下文压缩是 Claude Code 长会话可用性的关键保障。从熔断器防止无效重试、到 Session Memory 轻量压缩优先尝试、再到 API 轮次分组支持精细化部分压缩，这个系统在每一层都追求效率与质量的平衡。`<analysis>` 草稿本技巧和多种 prompt 变体的设计则展示了 prompt 工程与系统工程的结合。

---

| 上一篇 | 目录 | 下一篇 |
|--------|------|--------|
| [5.3 认证系统](./53-auth-and-oauth.md) | [README](./README.md) | [5.5 分析与策略](./55-analytics-and-policy.md) |
