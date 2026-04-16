# 5.1 Anthropic API 客户端

## 涉及的文件

| 文件 | 职责 |
|------|------|
| `src/services/api/client.ts` | SDK 客户端工厂，支持 Direct/Bedrock/Vertex/Foundry 四种后端 |
| `src/services/api/withRetry.ts` | 通用重试引擎，含指数退避、529 熔断、Fast Mode 降级 |
| `src/services/api/errors.ts` | API 错误分类与用户友好消息生成 |
| `src/services/api/errorUtils.ts` | 底层连接错误提取工具 |
| `src/services/api/claude.ts` | 高层消息发送逻辑，流式/非流式请求构建 |
| `src/services/api/bootstrap.ts` | 启动时从 `/api/claude_cli/bootstrap` 拉取客户端配置 |
| `src/services/api/usage.ts` | Token 用量跟踪 |
| `src/services/api/logging.ts` | 请求日志 |

---

## 1. 多后端客户端工厂

`getAnthropicClient()` 是整个 CLI 访问 LLM 的唯一入口。它根据环境变量动态选择四种 SDK 后端之一：

```typescript
// src/services/api/client.ts:153-298
if (isEnvTruthy(process.env.CLAUDE_CODE_USE_BEDROCK)) {
  const { AnthropicBedrock } = await import('@anthropic-ai/bedrock-sdk')
  // ...
  return new AnthropicBedrock(bedrockArgs) as unknown as Anthropic
}
if (isEnvTruthy(process.env.CLAUDE_CODE_USE_FOUNDRY)) {
  const { AnthropicFoundry } = await import('@anthropic-ai/foundry-sdk')
  // ...
  return new AnthropicFoundry(foundryArgs) as unknown as Anthropic
}
if (isEnvTruthy(process.env.CLAUDE_CODE_USE_VERTEX)) {
  // ...
  return new AnthropicVertex(vertexArgs) as unknown as Anthropic
}
return new Anthropic(clientConfig)
```

注意所有非直连后端都被 `as unknown as Anthropic` 强制统一类型 -- 这意味着上层业务代码完全不关心底层走的是哪条通道。

```mermaid
flowchart TD
    A[getAnthropicClient] --> B{USE_BEDROCK?}
    B -- Yes --> C[AnthropicBedrock]
    B -- No --> D{USE_FOUNDRY?}
    D -- Yes --> E[AnthropicFoundry]
    D -- No --> F{USE_VERTEX?}
    F -- Yes --> G[AnthropicVertex]
    F -- No --> H[Anthropic Direct]
    
    C --> I[统一 Anthropic 接口]
    E --> I
    G --> I
    H --> I
    
    I --> J[withRetry 重试引擎]
    J --> K[claude.ts 消息构建]
```

> **设计洞察 -- 延迟导入 (Lazy Import)**
>
> Bedrock/Vertex/Foundry SDK 都使用 `await import()` 而不是顶层 import。这保证了直连用户不会加载任何云厂商 SDK，显著减少冷启动时间。对于 CLI 工具来说，每次启动只走一条路径，延迟导入带来的收益是直接的。

---

## 2. 请求 ID 注入与 Fetch 包装

`buildFetch()` 在底层 fetch 之上注入 `x-client-request-id` 头部，使得即便请求超时（拿不到服务端 request-id），也能通过客户端 UUID 关联日志：

```typescript
// src/services/api/client.ts:358-389
function buildFetch(
  fetchOverride: ClientOptions['fetch'],
  source: string | undefined,
): ClientOptions['fetch'] {
  const inner = fetchOverride ?? globalThis.fetch
  const injectClientRequestId =
    getAPIProvider() === 'firstParty' && isFirstPartyAnthropicBaseUrl()
  return (input, init) => {
    const headers = new Headers(init?.headers)
    if (injectClientRequestId && !headers.has(CLIENT_REQUEST_ID_HEADER)) {
      headers.set(CLIENT_REQUEST_ID_HEADER, randomUUID())
    }
    // ...
    return inner(input, { ...init, headers })
  }
}
```

这个包装只对第一方 API 生效 -- 第三方后端（Bedrock/Vertex）可能会因为未知头部拒绝请求。

---

## 3. 重试引擎 (withRetry)

`withRetry` 是整个 API 层最关键的函数。它是一个 AsyncGenerator，在等待期间向调用者 yield `SystemAPIErrorMessage`，让 UI 层可以展示重试倒计时。

**关键常量：**

| 常量 | 值 | 说明 |
|------|----|------|
| `DEFAULT_MAX_RETRIES` | 10 | 默认最大重试次数 |
| `BASE_DELAY_MS` | 500 | 指数退避基础延迟 |
| `MAX_529_RETRIES` | 3 | 连续 529 后触发 fallback |
| `PERSISTENT_MAX_BACKOFF_MS` | 300000 (5min) | 无人值守模式最大退避 |
| `HEARTBEAT_INTERVAL_MS` | 30000 | 持久重试心跳间隔 |

**重试决策逻辑分层：**

```mermaid
flowchart TD
    E[捕获异常] --> F{是 529?}
    F -- Yes --> G{是前台查询源?}
    G -- No --> H[CannotRetryError<br/>避免级联放大]
    G -- Yes --> I{连续 529 >= 3?}
    I -- Yes --> J{有 fallbackModel?}
    J -- Yes --> K[FallbackTriggeredError]
    J -- No --> L[CannotRetryError]
    I -- No --> M[正常重试]
    
    F -- No --> N{Fast Mode 开启?}
    N -- Yes --> O{retry-after < 20s?}
    O -- Yes --> P[保持 Fast Mode 重试]
    O -- No --> Q[进入 Cooldown 降级]
    
    N -- No --> R{shouldRetry?}
    R -- Yes --> S[指数退避等待]
    R -- No --> T[CannotRetryError]
```

> **设计洞察 -- 前台/后台查询源区分**
>
> `FOREGROUND_529_RETRY_SOURCES` 是一个白名单，只有用户直接等待结果的查询源才会重试 529。后台任务（摘要、标题、分类器）遇到 529 立即放弃。这个设计在容量级联故障时非常关键 -- 每次重试对网关是 3-10 倍的放大，后台重试只会加剧拥堵。

---

## 4. 认证层适配

`getAnthropicClient` 在创建客户端前会进行 OAuth token 刷新检查：

```typescript
// src/services/api/client.ts:131-138
await checkAndRefreshOAuthTokenIfNeeded()

if (!isClaudeAISubscriber()) {
  await configureApiKeyHeaders(defaultHeaders, getIsNonInteractiveSession())
}
```

认证方式按优先级排列：
1. **Claude.ai 订阅用户** -- 使用 OAuth `authToken`
2. **API Key 用户** -- 从环境变量 `ANTHROPIC_API_KEY` 或 `apiKeyHelper` 获取
3. **Bedrock** -- AWS 凭证链（Bearer Token > STS 凭证 > 默认凭证）
4. **Vertex** -- Google Auth Library（服务账号 > ADC > GCE metadata）
5. **Foundry** -- Azure AD Token Provider 或 `ANTHROPIC_FOUNDRY_API_KEY`

在重试循环中，401/403 错误会触发凭证刷新并重建客户端实例。

---

## 5. 错误分类体系

`errors.ts` 中的 `getAssistantMessageFromError()` 将原始 API 错误转换为用户友好的 `AssistantMessage`。它按优先级匹配近 20 种错误模式：

- **超时** -- `APIConnectionTimeoutError`
- **图片/PDF 过大** -- 400 + 特定消息模式
- **Prompt 过长** -- 400/413 + "prompt is too long"
- **429 限速** -- 解析 `anthropic-ratelimit-unified-*` 头部
- **认证失败** -- 401/403，区分 CCR 模式/OAuth 撤销/组织禁用
- **模型不可用** -- 404，提供 fallback 建议

`classifyAPIError()` 则将错误映射为 Datadog 标签字符串（如 `rate_limit`、`server_overload`、`ssl_cert_error`），用于监控告警。

---

## 6. 启动引导 (Bootstrap)

`bootstrap.ts` 在启动时从 `/api/claude_cli/bootstrap` 拉取客户端配置数据：

```typescript
// src/services/api/bootstrap.ts:63-93
const endpoint = `${getOauthConfig().BASE_API_URL}/api/claude_cli/bootstrap`
return await withOAuth401Retry(async () => {
  const response = await axios.get<unknown>(endpoint, {
    headers: { ...authHeaders },
    timeout: 5000,
  })
  const parsed = bootstrapResponseSchema().safeParse(response.data)
  return parsed.data
})
```

拉取的数据包括 `client_data`（功能开关）和 `additional_model_options`（额外可用模型）。使用 `isEqual` 比较避免无变更时的磁盘写入。

---

## 本章小结

API 客户端层是 Claude Code 与 LLM 之间的桥梁。通过多后端工厂统一接口、AsyncGenerator 重试引擎实现非阻塞等待、前后台查询源分离减少级联风险，这一层在保证可靠性的同时最小化了对用户体验的影响。

---

| 上一篇 | 目录 | 下一篇 |
|--------|------|--------|
| [Chapter 4](../c04/) | [README](./README.md) | [5.2 MCP 服务器管理](./52-mcp-system.md) |
