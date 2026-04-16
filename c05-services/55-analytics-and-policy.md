# 5.5 分析与策略

## 涉及的文件

| 文件 | 职责 |
|------|------|
| `src/services/analytics/index.ts` | 分析服务公共 API -- 事件队列与 Sink 接口 |
| `src/services/analytics/sink.ts` | Sink 实现 -- Datadog + 1P 事件路由 |
| `src/services/analytics/datadog.ts` | Datadog 事件追踪 |
| `src/services/analytics/firstPartyEventLogger.ts` | 第一方事件日志 |
| `src/services/analytics/firstPartyEventLoggingExporter.ts` | 1P 事件导出器 |
| `src/services/analytics/growthbook.ts` | GrowthBook 功能开关 |
| `src/services/analytics/metadata.ts` | 事件元数据丰富 |
| `src/services/analytics/config.ts` | 分析配置 |
| `src/services/analytics/sinkKillswitch.ts` | Sink 紧急关停开关 |
| `src/services/policyLimits/index.ts` | 组织级策略限制 -- 获取、缓存、后台轮询 |
| `src/services/policyLimits/types.ts` | 策略响应 Zod schema |

---

## 1. 分析服务架构

分析服务采用"生产者-消费者"模式，通过事件队列解耦事件产生和事件路由：

```mermaid
flowchart TB
    subgraph "生产者（应用各层）"
        A[API 层] -->|logEvent| Q
        B[工具层] -->|logEvent| Q
        C[MCP 层] -->|logEvent| Q
        D[认证层] -->|logEvent| Q
    end
    
    Q[事件队列<br/>index.ts] -->|attachAnalyticsSink| S[Sink]
    
    subgraph "消费者（Sink 实现）"
        S -->|采样过滤| F{shouldSampleEvent}
        F -->|通过| G[Datadog<br/>datadog.ts]
        F -->|通过| H[1P Logger<br/>firstPartyEventLogger.ts]
        F -->|丢弃| I[/dev/null]
    end
    
    G -->|stripProtoFields| G
    H -->|保留 _PROTO_*| H
```

**核心设计原则：index.ts 零依赖。** 文件头注释明确说明：

```typescript
// src/services/analytics/index.ts:1-8
/**
 * DESIGN: This module has NO dependencies to avoid import cycles.
 * Events are queued until attachAnalyticsSink() is called during app initialization.
 * The sink handles routing to Datadog and 1P event logging.
 */
```

这使得任何模块都可以安全地 `import { logEvent }` 而不触发循环依赖。

---

## 2. 事件队列与延迟绑定

在应用启动的早期阶段，Sink 尚未初始化。此时产生的事件被暂存在内存队列中：

```typescript
// src/services/analytics/index.ts:133-144
export function logEvent(
  eventName: string,
  metadata: LogEventMetadata,
): void {
  if (sink === null) {
    eventQueue.push({ eventName, metadata, async: false })
    return
  }
  sink.logEvent(eventName, metadata)
}
```

当 Sink 就绪时，队列被异步排空：

```typescript
// src/services/analytics/index.ts:95-123
export function attachAnalyticsSink(newSink: AnalyticsSink): void {
  if (sink !== null) {
    return  // 幂等
  }
  sink = newSink
  if (eventQueue.length > 0) {
    const queuedEvents = [...eventQueue]
    eventQueue.length = 0
    queueMicrotask(() => {
      for (const event of queuedEvents) {
        // ...
      }
    })
  }
}
```

使用 `queueMicrotask` 而非同步排空，避免在启动路径上增加延迟。

> **设计洞察 -- 类型系统作为安全屏障**
>
> `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` 是一个 `never` 类型别名，不能直接赋值，必须通过 `as` 断言。这迫使开发者在传入字符串时显式声明"我已验证这不包含代码或文件路径"。虽然这只是一个约定级别的保护，但它作为代码审查的检查点非常有效 -- 每个 `as AnalyticsMetadata_I_VERIFIED_...` 都是一个值得仔细审视的位置。

---

## 3. PII 数据的双通道处理

1P（第一方）事件日志支持 PII 标记列：

```typescript
// src/services/analytics/index.ts:44-58
export function stripProtoFields<V>(
  metadata: Record<string, V>,
): Record<string, V> {
  let result: Record<string, V> | undefined
  for (const key in metadata) {
    if (key.startsWith('_PROTO_')) {
      if (result === undefined) {
        result = { ...metadata }
      }
      delete result[key]
    }
  }
  return result ?? metadata
}
```

以 `_PROTO_` 前缀的键包含未脱敏的 PII 数据。Datadog 作为通用访问后端，在 Sink 层通过 `stripProtoFields` 统一过滤；1P 导出器保留这些键并将其路由到具有特权访问控制的 BQ 列。单一过滤点（Sink 层）确保不存在遗漏。

---

## 4. Sink 实现与 Feature Gate

```typescript
// src/services/analytics/sink.ts:48-72
function logEventImpl(eventName: string, metadata: LogEventMetadata): void {
  const sampleResult = shouldSampleEvent(eventName)
  if (sampleResult === 0) {
    return
  }
  const metadataWithSampleRate =
    sampleResult !== null
      ? { ...metadata, sample_rate: sampleResult }
      : metadata

  if (shouldTrackDatadog()) {
    void trackDatadogEvent(eventName, stripProtoFields(metadataWithSampleRate))
  }
  logEventTo1P(eventName, metadataWithSampleRate)
}
```

Datadog 追踪受 GrowthBook feature gate `tengu_log_datadog_events` 控制。启动早期使用上一次会话的缓存值，避免数据丢失：

```typescript
// src/services/analytics/sink.ts:29-43
function shouldTrackDatadog(): boolean {
  if (isSinkKilled('datadog')) {
    return false
  }
  if (isDatadogGateEnabled !== undefined) {
    return isDatadogGateEnabled
  }
  try {
    return checkStatsigFeatureGate_CACHED_MAY_BE_STALE(DATADOG_GATE_NAME)
  } catch {
    return false
  }
}
```

`sinkKillswitch` 提供了紧急关停能力 -- 当后端出现问题时可以在不发版的情况下切断数据流。

---

## 5. 策略限制服务

`policyLimits` 服务从 `/api/claude_code/policy_limits` 端点获取组织级策略限制，用于禁用特定 CLI 功能（如远程会话、产品反馈等）。

```mermaid
flowchart TB
    A[启动] --> B{isPolicyLimitsEligible?}
    B -- No --> C[跳过]
    B -- Yes --> D[读取磁盘缓存]
    D --> E[fetchWithRetry<br/>带 ETag]
    
    E -->|200| F[更新缓存 + sessionCache]
    E -->|304| G[缓存有效]
    E -->|404| H[无限制，删除缓存文件]
    E -->|失败| I[使用过期缓存<br/>fail open]
    
    F --> J[启动后台轮询<br/>每小时]
    G --> J
    H --> J
    I --> J
    
    J -->|isPolicyAllowed| K[功能开关检查]
```

**关键常量：**

| 常量 | 值 | 说明 |
|------|----|------|
| `FETCH_TIMEOUT_MS` | 10000 | 请求超时 |
| `DEFAULT_MAX_RETRIES` | 5 | 最大重试次数 |
| `POLLING_INTERVAL_MS` | 3600000 (1h) | 后台轮询间隔 |
| `LOADING_PROMISE_TIMEOUT_MS` | 30000 | 加载承诺超时防死锁 |

---

## 6. Fail-Open 策略与例外

策略服务的核心原则是 **fail open** -- 如果获取失败或缓存不可用，默认允许所有功能：

```typescript
// src/services/policyLimits/index.ts:510-526
export function isPolicyAllowed(policy: string): boolean {
  const restrictions = getRestrictionsFromCache()
  if (!restrictions) {
    if (
      isEssentialTrafficOnly() &&
      ESSENTIAL_TRAFFIC_DENY_ON_MISS.has(policy)
    ) {
      return false
    }
    return true // fail open
  }
  const restriction = restrictions[policy]
  if (!restriction) {
    return true // unknown policy = allowed
  }
  return restriction.allowed
}
```

但有一个重要例外：当 `isEssentialTrafficOnly()` 模式激活时（HIPAA 合规组织），`ESSENTIAL_TRAFFIC_DENY_ON_MISS` 中列出的策略在缓存缺失时默认拒绝。目前只有 `allow_product_feedback` 在这个集合中 -- 对于医疗保健等严监管行业，即便网络超时也不能意外开启反馈数据收集。

> **设计洞察 -- ETag 缓存与内容哈希**
>
> 策略服务不使用服务端返回的 ETag，而是自行计算内容的 SHA-256 哈希作为缓存标识。`computeChecksum` 先对 restrictions 对象的所有键递归排序（`sortKeysDeep`），再序列化后哈希 -- 这确保了即使 JSON 字段顺序不同，相同内容也产生相同的 checksum。这个自计算方案使得客户端可以在没有服务端 ETag 支持的情况下实现 304 语义。

---

## 7. 资格检查与认证

策略限制仅对符合条件的用户生效：

```typescript
// src/services/policyLimits/index.ts:167-211
export function isPolicyLimitsEligible(): boolean {
  if (getAPIProvider() !== 'firstParty') return false
  if (!isFirstPartyAnthropicBaseUrl()) return false
  
  // Console 用户（API Key）直接通过
  const { key: apiKey } = getAnthropicApiKeyWithSource(...)
  if (apiKey) return true
  
  // OAuth 用户需要 Claude.ai 推理 scope + Team/Enterprise 订阅
  if (tokens.subscriptionType !== 'enterprise' &&
      tokens.subscriptionType !== 'team') {
    return false
  }
  return true
}
```

**重要约束**：这个函数不能调用 `getSettings()` -- 因为 settings 加载本身依赖策略限制的结果，会形成循环。

认证支持双模式：
- **API Key** -- 通过 `x-api-key` 头部
- **OAuth** -- 通过 `Bearer` token + `anthropic-beta` 头部

---

## 8. 后台轮询与清理

后台轮询每小时检查一次策略变更：

```typescript
// src/services/policyLimits/index.ts:635-653
export function startBackgroundPolling(): void {
  if (pollingIntervalId !== null) return
  if (!isPolicyLimitsEligible()) return

  pollingIntervalId = setInterval(() => {
    void pollPolicyLimits()
  }, POLLING_INTERVAL_MS)
  pollingIntervalId.unref()  // 不阻止进程退出

  if (!cleanupRegistered) {
    cleanupRegistered = true
    registerCleanup(async () => stopBackgroundPolling())
  }
}
```

`unref()` 确保轮询定时器不会阻止 CLI 进程正常退出。通过 `registerCleanup` 注册清理函数，保证进程退出时停止轮询。

---

## 本章小结

分析服务通过零依赖的事件队列、延迟绑定的 Sink 模式和类型标记的安全屏障，在不引入循环依赖的前提下为整个应用提供了统一的遥测能力。策略限制服务则展示了 fail-open 设计的微妙平衡 -- 默认允许保证可用性，但在 HIPAA 等合规场景下仍能正确拒绝。两者共同构成了 Claude Code 可观测性和治理能力的基础。

---

| 上一篇 | 目录 | 下一篇 |
|--------|------|--------|
| [5.4 上下文压缩](./54-compact-service.md) | [README](./README.md) | [Chapter 6](../c06/) |
