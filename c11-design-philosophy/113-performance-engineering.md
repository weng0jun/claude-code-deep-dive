# 11.3 性能工程：启动、缓存与流式 -- Performance Engineering

> CLI 工具的性能有三个关键维度：启动速度（用户感知的延迟）、API 效率（token 消耗和缓存命中率）、流式响应（首字节时间）。Claude Code 在每个维度都有精心设计的优化策略。

## 涉及的文件

| 文件（完整路径） | 职责 | 规模 |
|------------------|------|------|
| `src/main.tsx` | 启动优化：import-time side effects | 4,683 行 |
| `src/entrypoints/init.ts` | 初始化优化：memoized init、lazy import | ~400 行 |
| `src/tools.ts` | Prompt Cache 优化：工具排序策略 | 389 行 |
| `src/query.ts` | 流式处理：AsyncGenerator Query Loop | 1,729 行 |
| `src/services/compact/autoCompact.ts` | 上下文压缩：token 节省 | ~200 行 |
| `src/utils/startupProfiler.ts` | 启动性能打点 | ~50 行 |

## 维度 1: 启动速度

### 并行预取（Parallel Prefetch）

Claude Code 在 `main.tsx` 的 import 阶段（模块加载的 ~135ms 期间）同时启动 I/O 操作：

```typescript
// src/main.tsx:9-20
// 这三行在 import 级别执行，与后续 135ms 的模块加载并行
profileCheckpoint('main_tsx_entry')    // ← 打点
startMdmRawRead()                       // ← 启动 MDM 子进程（plutil/reg query）
startKeychainPrefetch()                 // ← 启动 Keychain 读取（~65ms）
// 后续 import 继续加载...此时 MDM 和 Keychain 已经在并行执行
```

**效果**：Keychain 读取的 65ms 被完全隐藏在模块加载时间中。

### 延迟加载重型模块

OpenTelemetry（~400KB）和 gRPC（~700KB）延迟到实际使用时才加载：

```typescript
// src/entrypoints/init.ts:44-46（注释原文）
// initializeTelemetry is loaded lazily via import() in setMeterState() to defer
// ~400KB of OpenTelemetry + protobuf modules until telemetry is actually initialized.
// gRPC exporters (~700KB via @grpc/grpc-js) are further lazy-loaded within instrumentation.ts.
```

### Memoized Init

`init()` 用 lodash `memoize` 确保只执行一次，即使被多个路径触发：

```typescript
// src/entrypoints/init.ts:57
export const init = memoize(async (): Promise<void> => { /* ... */ })
```

```mermaid
gantt
    title Claude Code 启动时序（概念示意）
    dateFormat X
    axisFormat %L ms

    section 并行 I/O
    MDM 子进程        :0, 50
    Keychain 读取     :0, 65
    GrowthBook 初始化 :50, 100

    section 模块加载
    import 链          :0, 135

    section 初始化
    enableConfigs     :135, 145
    env vars          :145, 155
    TLS certs         :155, 160

    section 渲染
    React/Ink 启动    :160, 200
    REPL 就绪         :200, 210
```

## 维度 2: API 效率（Prompt Cache）

### 工具排序策略

Anthropic API 支持 Prompt Caching——如果两次请求的 System Prompt 前缀相同，缓存的 KV cache 可以复用。Claude Code 通过精心的工具排序最大化缓存命中：

```typescript
// src/tools.ts:354-366（简化）
export function assembleToolPool(permissionContext, mcpTools) {
  const builtInTools = getTools(permissionContext)
  const allowedMcpTools = filterToolsByDenyRules(mcpTools, permissionContext)

  // 关键：分区排序，built-in 在前，MCP 在后
  const byName = (a, b) => a.name.localeCompare(b.name)
  return uniqBy(
    [...builtInTools].sort(byName)           // ← built-in 工具按名称排序（稳定前缀）
      .concat(allowedMcpTools.sort(byName)), // ← MCP 工具追加在后面
    'name',
  )
}
```

**为什么不统一排序？** 注释解释了（`src/tools.ts:355-359`）：

> The server's `claude_code_system_cache_policy` places a global cache breakpoint after the last prefix-matched built-in tool; a flat sort would interleave MCP tools into built-ins and invalidate all downstream cache keys whenever an MCP tool sorts between existing built-ins.

翻译：服务端在最后一个 built-in 工具之后放置 cache breakpoint。如果 MCP 工具插入到 built-in 工具之间，会破坏所有下游 cache key。

### 上下文压缩节省 Token

自动压缩在 token 使用量接近上限时触发（`NEAR_CAPACITY_PERCENT = 80`），将历史消息摘要化：

| 策略 | 触发条件 | 节省量 |
|------|---------|-------|
| History Snip | `feature('HISTORY_SNIP')` 启用 | 删除旧消息，保留摘要 |
| Micro Compact | Token 接近上限 | 压缩图片和长输出 |
| Auto Compact | `NEAR_CAPACITY_PERCENT = 80` | 全量历史压缩 |
| Reactive Compact | `feature('REACTIVE_COMPACT')` | 响应式增量压缩 |

## 维度 3: 流式响应

### AsyncGenerator 流控

Query Loop 使用 AsyncGenerator 实现流式处理，让文本 delta 能立即渲染到终端，不需要等待整个响应完成：

```typescript
// src/query.ts（概念简化）
async function* queryLoop(state) {
  for await (const event of apiStream) {
    if (event.type === 'text_delta') {
      yield { type: 'assistant', text: event.text }  // ← 立即 yield，终端立即渲染
    }
    if (event.type === 'tool_use') {
      // 执行工具，收集结果
      const result = await executeTool(event)
      yield { type: 'tool_result', result }
    }
  }
}
```

**关键设计**：`yield` 的粒度是单个 stream event（通常几十个字符），不是等待完整的 content block。这意味着用户在 LLM 生成第一个 token 后几毫秒就能看到文字出现。

### 工具并行执行

当 LLM 一次返回多个 `tool_use` 时，并发安全的工具被并行执行：

```typescript
// src/services/tools/toolOrchestration.ts（概念简化）
function partitionToolCalls(toolCalls) {
  const safe = toolCalls.filter(t => t.isConcurrencySafe())     // ← 并行组
  const unsafe = toolCalls.filter(t => !t.isConcurrencySafe())  // ← 串行组
  return { safe, unsafe }
}

// 并行组同时执行，最大并发度 10
// 串行组按顺序执行
```

**效果**：当 LLM 要求同时读 5 个文件（FileReadTool，`isConcurrencySafe = true`），它们会并行执行，总耗时约等于最慢的那个，而不是 5 个之和。

## 性能工程的哲学

```
性能优化的优先级：

1. 不做无用功（Feature Gate DCE，不加载不需要的模块）
2. 并行做必要的工作（Parallel Prefetch，工具并行执行）
3. 延迟做非紧急的工作（Lazy Import，延迟遥测初始化）
4. 缓存做重复的工作（Memoize，Prompt Cache）
5. 压缩做过量的工作（Auto Compact，Token Budget）
```

> **设计洞察 -- "不做"优于"快做"**：Feature Gate DCE 是最极致的优化——被删除的代码不需要加载、不需要解析、不需要执行。这比任何运行时优化都彻底。Claude Code 有 15+ 个 Feature Gate，意味着外部发布版比内部版少加载数十个模块。

> **设计洞察 -- Prompt Cache 是"系统级"优化**：传统的缓存优化在本地（内存缓存、磁盘缓存），Prompt Cache 跨越了客户端和服务端。工具排序看起来是个微小的细节，但在 Claude Code 的规模下（每次请求都带 42 个工具描述），缓存命中率的差异直接影响每次 API 调用的延迟和成本。

> **设计洞察 -- AsyncGenerator 是"流式系统"的最佳抽象**：Query Loop 的每一层（API 流、工具执行、UI 渲染）都通过 `yield` 连接。这种 pull-based 的流控天然具有背压（backpressure）——如果终端渲染慢了，`yield` 会暂停，不会积压消息。相比 callback 或 event emitter，AsyncGenerator 的代码更线性、更易理解。

> 返回 [Chapter 11 目录](./README.md) | 返回 [全局总览](../c00-project-overview/README.md)
