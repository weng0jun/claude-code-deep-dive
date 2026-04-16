# 101 - MCP 协议深度解析

> c05 从系统架构层面介绍了 MCP 的角色定位，本文深入 `src/services/mcp/` 的 23 个源文件，逐层拆解连接管理、工具发现与注册、资源读取、OAuth/XAA 认证、以及 Channel Allowlist 的完整实现。

## 涉及的文件

| 文件 | 职责 |
|------|------|
| `src/services/mcp/types.ts` | Zod schema 定义所有 MCP 配置类型（stdio/sse/http/ws/sdk/claudeai-proxy） |
| `src/services/mcp/config.ts` | 多作用域配置加载、合并、策略过滤、去重、启用/禁用管理 |
| `src/services/mcp/client.ts` | 核心连接引擎：传输创建、工具/命令/资源获取、工具调用执行 |
| `src/services/mcp/MCPConnectionManager.tsx` | React Context 封装，暴露 reconnect/toggle 给 UI 层 |
| `src/services/mcp/useManageMCPConnections.ts` | React Hook：批量连接管理、通知订阅、动态重连 |
| `src/services/mcp/auth.ts` | OAuth 认证提供者（ClaudeAuthProvider）、浏览器授权流、令牌存储 |
| `src/services/mcp/xaa.ts` | Cross-App Access (XAA) 四层架构：PRM 发现 / AS 发现 / Token Exchange / JWT Bearer |
| `src/services/mcp/xaaIdpLogin.ts` | XAA IdP 侧 OIDC 登录、id_token 缓存管理 |
| `src/services/mcp/channelAllowlist.ts` | Channel 插件白名单（GrowthBook 远程配置） |
| `src/services/mcp/channelNotification.ts` | Channel 消息通知协议的网关逻辑 |
| `src/services/mcp/channelPermissions.ts` | Channel 权限回调的创建与中继 |
| `src/services/mcp/claudeai.ts` | claude.ai 组织级 MCP 连接器的获取与去重 |
| `src/services/mcp/normalization.ts` | 服务器/工具名称规范化 |
| `src/services/mcp/mcpStringUtils.ts` | `mcp__<server>__<tool>` 命名构建工具 |
| `src/services/mcp/envExpansion.ts` | 配置中环境变量 `${VAR}` 的展开 |
| `src/services/mcp/headersHelper.ts` | 动态 Headers 加载（headersHelper 外部脚本执行） |
| `src/services/mcp/elicitationHandler.ts` | MCP Elicitation 请求/响应处理 |
| `src/services/mcp/InProcessTransport.ts` | 进程内 MCP 传输（用于内置 MCP Server） |
| `src/services/mcp/SdkControlTransport.ts` | SDK 控制传输（Agent SDK 回调通道） |
| `src/services/mcp/officialRegistry.ts` | 官方 MCP Server 注册表查询 |
| `src/services/mcp/oauthPort.ts` | OAuth 回调端口发现与 redirect URI 构建 |
| `src/services/mcp/utils.ts` | 辅助工具：项目级 MCP 审批状态、日志安全 URL 提取 |
| `src/services/mcp/vscodeSdkMcp.ts` | VS Code SDK MCP 专用集成 |

---

## 1. 配置类型体系

MCP 配置的核心是 `types.ts` 中用 Zod v4 定义的 discriminated union。Claude Code 支持 8 种传输类型：

```typescript
// types.ts -- McpServerConfigSchema 是以下 8 种的 union
McpStdioServerConfigSchema      // type: 'stdio' (或 undefined，向后兼容)
McpSSEServerConfigSchema        // type: 'sse'
McpSSEIDEServerConfigSchema     // type: 'sse-ide' (IDE 专用，内部)
McpWebSocketIDEServerConfigSchema // type: 'ws-ide' (IDE 专用，内部)
McpHTTPServerConfigSchema       // type: 'http' (Streamable HTTP)
McpWebSocketServerConfigSchema  // type: 'ws'
McpSdkServerConfigSchema        // type: 'sdk' (Agent SDK 回调通道)
McpClaudeAIProxyServerConfigSchema // type: 'claudeai-proxy' (claude.ai 连接器)
```

每种配置类型的 Zod schema 只接受与该传输相关的字段。`ScopedMcpServerConfig` 在基础配置上扩展了 `scope`（来源作用域）和可选的 `pluginSource`（提供该配置的插件标识）：

```typescript
export type ScopedMcpServerConfig = McpServerConfig & {
  scope: ConfigScope  // 'local' | 'user' | 'project' | 'dynamic' | 'enterprise' | 'claudeai' | 'managed'
  pluginSource?: string
}
```

连接状态则用另一组 discriminated union 表达，覆盖连接生命周期的所有阶段：

```typescript
export type MCPServerConnection =
  | ConnectedMCPServer   // type: 'connected' -- 持有 Client 实例和 capabilities
  | FailedMCPServer      // type: 'failed'
  | NeedsAuthMCPServer   // type: 'needs-auth'
  | PendingMCPServer     // type: 'pending' -- 含重连尝试计数
  | DisabledMCPServer    // type: 'disabled'
```

> **设计洞察**: 将传输类型和连接状态都建模为 discriminated union 而非枚举+可选字段，使得 TypeScript 编译器能在每个 switch 分支内提供精确的类型窄化。这是 Claude Code 中类型驱动设计的典型体现：在 `connectToServer` 函数内，每个 `if (serverRef.type === 'sse')` 分支自动获得 `McpSSEServerConfig` 的字段访问权，无需任何类型断言。

---

## 2. 多作用域配置加载与合并

`config.ts` 是 MCP 配置系统的心脏，承担从 7 个来源加载配置、验证、去重、策略过滤的全部工作。

### 2.1 配置来源优先级

配置合并使用 `Object.assign` 实现覆盖语义，低优先级的键会被高优先级的同名键覆盖：

```
plugin < claudeai < user < project(approved) < local < dynamic < enterprise
```

`getClaudeCodeMcpConfigs()` 函数（不含 claude.ai）和 `getAllMcpConfigs()` 函数（含 claude.ai）是两个主要入口：

```typescript
// config.ts -- getClaudeCodeMcpConfigs 核心逻辑（简化）
const configs = Object.assign(
  {},
  dedupedPluginServers,    // 去重后的插件服务器
  userServers,             // ~/.claude.json 中的 mcpServers
  approvedProjectServers,  // .mcp.json 中已审批的
  localServers,            // .claude/settings.local.json 中的
)
```

### 2.2 项目级 .mcp.json 的目录遍历

`getMcpConfigsByScope('project')` 从 CWD 向上遍历到文件系统根目录，收集所有 `.mcp.json` 文件，然后从根向 CWD 方向合并（近 CWD 的文件优先级更高）：

```typescript
// config.ts -- 目录遍历逻辑
const dirs: string[] = []
let currentDir = getCwd()
while (currentDir !== parse(currentDir).root) {
  dirs.push(currentDir)
  currentDir = dirname(currentDir)
}
// 从根向 CWD 处理，近处覆盖远处
for (const dir of dirs.reverse()) {
  const mcpJsonPath = join(dir, '.mcp.json')
  // ... parseMcpConfigFromFilePath + Object.assign
}
```

### 2.3 Enterprise 独占模式

当 `managed-mcp.json` 存在时，企业配置拥有排他控制权——所有其他来源（user/project/local/plugin）的配置被完全忽略：

```typescript
if (doesEnterpriseMcpConfigExist()) {
  // 只返回 enterprise 配置，其他全部跳过
  return { servers: filtered, errors: [] }
}
```

### 2.4 配置写入的原子性

`writeMcpjsonFile` 使用 temp-file + datasync + rename 模式确保写入的原子性，同时保留原始文件权限：

```typescript
// config.ts -- 原子写入
const tempPath = `${mcpJsonPath}.tmp.${process.pid}.${Date.now()}`
const handle = await open(tempPath, 'w', existingMode ?? 0o644)
await handle.writeFile(jsonStringify(config, null, 2), { encoding: 'utf8' })
await handle.datasync()   // 确保数据到达磁盘
await handle.close()
if (existingMode !== undefined) {
  await chmod(tempPath, existingMode)  // 恢复原权限
}
await rename(tempPath, mcpJsonPath)    // 原子替换
```

---

## 3. 插件服务器去重

当插件提供的 MCP 服务器与手动配置的服务器实际指向同一进程或 URL 时，`dedupPluginMcpServers` 使用基于内容的签名进行去重：

```typescript
// config.ts -- 签名计算
export function getMcpServerSignature(config: McpServerConfig): string | null {
  const cmd = getServerCommandArray(config)
  if (cmd) return `stdio:${jsonStringify(cmd)}`  // 命令+参数序列化
  const url = getServerUrl(config)
  if (url) return `url:${unwrapCcrProxyUrl(url)}`  // URL（解包 CCR 代理）
  return null  // sdk 类型无签名
}
```

去重规则遵循三层优先级：
1. 手动配置胜过插件配置
2. 先加载的插件胜过后加载的插件
3. 被禁用的服务器不参与去重竞争（避免已禁用的手动配置压制正常的插件配置）

CCR 代理 URL 的解包（`unwrapCcrProxyUrl`）是一个精巧的细节：远程会话中 claude.ai 连接器的 URL 被重写为 session-ingress 代理路径，但原始厂商 URL 保存在 `mcp_url` 查询参数中，解包后才能与插件的原始 URL 正确匹配。

> **设计洞察**: 去重逻辑的键空间设计体现了"命名空间隔离 + 内容去重"的双层策略。插件服务器的键名被命名空间化为 `plugin:<name>:<server>`，保证与手动配置永远不会键冲突。但键不冲突不意味着不重复——两个不同名字的配置可能启动同一个进程。内容签名弥补了这个语义间隙。

---

## 4. 策略过滤（Allowlist / Denylist）

企业环境下，MCP 服务器受 allowlist 和 denylist 双重策略约束。策略支持三种匹配维度：

| 匹配维度 | Allowlist 行为 | Denylist 行为 |
|----------|---------------|---------------|
| `serverName` | 按名称允许 | 按名称拒绝 |
| `serverCommand` | 按 stdio 命令数组精确匹配 | 同上 |
| `serverUrl` | 按 URL 通配符匹配 | 同上 |

Denylist 绝对优先于 Allowlist：

```typescript
function isMcpServerAllowedByPolicy(serverName, config): boolean {
  if (isMcpServerDenied(serverName, config)) return false  // Denylist 先检查
  // ... Allowlist 逻辑
}
```

URL 通配符使用正则转换实现：`https://*.example.com/*` 会被转换为 `^https://.*\.example\.com/.*$`。

当 `allowManagedMcpServersOnly` 设置为 true 时，Allowlist 仅从 policySettings 读取（忽略用户配置），但 Denylist 始终合并所有来源——用户可以拒绝更多服务器，但不能绕过策略允许未授权的服务器。

---

## 5. 连接引擎

`client.ts` 中的 `connectToServer` 是一个 memoized 异步函数，根据配置类型创建对应的传输层并建立 MCP 客户端连接。

### 5.1 传输类型矩阵

```mermaid
graph TD
    CS[connectToServer] --> |type=stdio| STDIO[StdioClientTransport]
    CS --> |type=sse| SSE[SSEClientTransport]
    CS --> |type=http| HTTP[StreamableHTTPClientTransport]
    CS --> |type=ws| WS[WebSocketTransport]
    CS --> |type=sse-ide| SSEIDE[SSEClientTransport 无认证]
    CS --> |type=ws-ide| WSIDE[WebSocketTransport IDE]
    CS --> |type=sdk| SDK[SdkControlClientTransport]
    CS --> |type=claudeai-proxy| CAP[StreamableHTTPClientTransport + OAuth]
    
    STDIO --> CLIENT[MCP Client.connect]
    SSE --> CLIENT
    HTTP --> CLIENT
    WS --> CLIENT
    SSEIDE --> CLIENT
    WSIDE --> CLIENT
    SDK --> CLIENT
    CAP --> CLIENT
    
    CLIENT --> |成功| CONNECTED[ConnectedMCPServer]
    CLIENT --> |401| NEEDSAUTH[NeedsAuthMCPServer]
    CLIENT --> |异常| FAILED[FailedMCPServer]
```

### 5.2 批量连接的并发控制

`getMcpToolsCommandsAndResources` 将服务器分为本地（stdio/sdk）和远程两组，使用不同的并发度（`pMap`）：

```typescript
const localServers = configEntries.filter(([_, config]) => isLocalMcpServer(config))
const remoteServers = configEntries.filter(([_, config]) => !isLocalMcpServer(config))

// 本地服务器：低并发（默认 3），避免进程风暴
await pMap(localServers, processServer, { concurrency: getMcpServerConnectionBatchSize() })
// 远程服务器：高并发（默认 20），网络请求不受 CPU 限制
await pMap(remoteServers, processServer, { concurrency: getRemoteMcpServerConnectionBatchSize() })
```

### 5.3 Fetch 包装链

远程连接的 fetch 函数经过多层包装，每层负责一个关注点：

```
baseFetch (runtime fetch)
  -> wrapFetchWithTimeout (60s 超时，GET 除外)
    -> wrapFetchWithStepUpDetection (403 检测)
      -> createFetchWithInit (合并 requestInit)
        -> SSEClientTransport / StreamableHTTPClientTransport
```

其中 `wrapFetchWithTimeout` 对 GET 请求豁免——因为 MCP 传输中的 GET 是长期存活的 SSE 流，不应受超时限制。

### 5.4 Session Expired 重连

当 HTTP 传输返回 404 + JSON-RPC `-32001` 错误码时，`isMcpSessionExpiredError` 判定会话过期。调用方清除 memoized 连接缓存并自动重连：

```typescript
export function isMcpSessionExpiredError(error: Error): boolean {
  const httpStatus = 'code' in error ? (error as Error & { code?: number }).code : undefined
  if (httpStatus !== 404) return false
  return error.message.includes('"code":-32001') || error.message.includes('"code": -32001')
}
```

---

## 6. 工具发现与注册

连接成功后，`fetchToolsForClient` 通过 `tools/list` MCP 方法获取服务器提供的工具列表，并将每个 MCP 工具映射为 Claude Code 的 `Tool` 接口：

```typescript
// client.ts -- 工具映射核心
const fullyQualifiedName = buildMcpToolName(client.name, tool.name)
// 最终名称格式: mcp__<server>__<tool>
return {
  ...MCPTool,                                // 继承 MCPTool 的 execute/render 逻辑
  name: skipPrefix ? tool.name : fullyQualifiedName,
  mcpInfo: { serverName: client.name, toolName: tool.name },
  isMcp: true,
  searchHint: tool._meta?.['anthropic/searchHint'],  // 延迟加载提示
  alwaysLoad: tool._meta?.['anthropic/alwaysLoad'],   // 强制加载标记
  // description 通过 async getter 延迟提供
}
```

工具描述被截断到 `MAX_MCP_DESCRIPTION_LENGTH`（2048 字符），防止 OpenAPI 生成的 MCP 服务器注入过长文档消耗模型上下文。

SDK 类型的 MCP 服务器可以通过 `CLAUDE_AGENT_SDK_MCP_NO_PREFIX` 环境变量跳过 `mcp__` 前缀，使 SDK 工具能够覆盖同名内置工具。

---

## 7. 资源读取

当连接的服务器声明 `capabilities.resources` 时，系统自动注入两个全局资源工具：

- `ListMcpResourcesTool` -- 列出所有 MCP 服务器的资源
- `ReadMcpResourceTool` -- 读取指定 URI 的资源内容

资源获取通过 `fetchResourcesForClient` 调用 `resources/list` MCP 方法，返回的每个资源附加 `server` 字段标识来源。

---

## 8. OAuth 认证流程

`auth.ts` 实现了完整的 MCP OAuth 2.0 认证流程，核心是 `ClaudeAuthProvider` 类，它实现了 MCP SDK 的 `OAuthClientProvider` 接口。

### 8.1 认证状态机

```mermaid
stateDiagram-v2
    [*] --> CheckTokens: 首次连接
    CheckTokens --> Connected: 有效令牌
    CheckTokens --> TryXAA: xaa 已启用
    CheckTokens --> BrowserAuth: 需要浏览器授权
    
    TryXAA --> Connected: XAA 成功
    TryXAA --> BrowserAuth: XAA 失败
    
    BrowserAuth --> WaitCallback: 启动 HTTP 服务器
    WaitCallback --> ExchangeCode: 收到回调
    ExchangeCode --> Connected: 令牌获取成功
    ExchangeCode --> NeedsAuth: 令牌获取失败
    
    Connected --> RefreshToken: 令牌过期
    RefreshToken --> Connected: 刷新成功
    RefreshToken --> NeedsAuth: 刷新失败
```

### 8.2 令牌存储

OAuth 令牌存储在系统安全存储中（macOS Keychain / Linux Secret Service），通过 `getSecureStorage()` 抽象访问。缓存键基于 MCP 服务器 URL 的 origin 部分。

### 8.3 needs-auth 缓存

为避免每次启动都对需要认证的服务器发起探测请求（15 分钟 TTL 过后重新探测），`client.ts` 引入了 `mcp-needs-auth-cache.json` 文件缓存：

```typescript
const MCP_AUTH_CACHE_TTL_MS = 15 * 60 * 1000  // 15 分钟
// 缓存写入通过 Promise chain 串行化，防止并发 read-modify-write 竞争
let writeChain = Promise.resolve()
```

---

## 9. XAA 认证（Cross-App Access）

`xaa.ts` 实现了 SEP-990 规范定义的企业级免浏览器认证流程，四层架构清晰对应四个 RFC：

### 9.1 四层架构

| 层 | 函数 | RFC | 作用 |
|----|------|-----|------|
| L2 Discovery | `discoverProtectedResource` | RFC 9728 | PRM 发现，获取资源和 AS 列表 |
| L2 Discovery | `discoverAuthorizationServer` | RFC 8414 | AS 元数据发现，获取 token_endpoint |
| L2 Exchange | `requestJwtAuthorizationGrant` | RFC 8693 | IdP Token Exchange: id_token -> ID-JAG |
| L2 Exchange | `exchangeJwtAuthGrant` | RFC 7523 | AS JWT Bearer Grant: ID-JAG -> access_token |
| L3 | `performCrossAppAccess` | 组合上述四步 | 完整 XAA 编排 |

### 9.2 完整流程

```
Client (Claude Code)      IdP (企业身份提供者)      AS (MCP 服务器的授权服务器)
     |                           |                         |
     |-- PRM Discovery -------->|                         |
     |<-- resource, AS URL -----|                         |
     |                           |                         |
     |-- AS Metadata Discovery --|----------------------->|
     |<-- token_endpoint --------|------------------------|
     |                           |                         |
     |-- Token Exchange -------->|                         |
     |   (id_token + audience)   |                         |
     |<-- ID-JAG ----------------|                         |
     |                           |                         |
     |-- JWT Bearer Grant -------|----------------------->|
     |   (ID-JAG + client_secret)|                         |
     |<-- access_token ----------|------------------------|
```

### 9.3 安全细节

- **issuer 校验**: PRM 和 AS 的 issuer 与请求 URL 做规范化比较（RFC 8414 3.3），防止混淆攻击
- **HTTPS 强制**: 拒绝非 HTTPS 的 token_endpoint
- **令牌脱敏**: 所有日志输出通过 `redactTokens` 正则替换敏感字段
- **错误分类**: `XaaTokenExchangeError` 携带 `shouldClearIdToken` 标记，4xx 错误清除缓存的 id_token，5xx 保留（IdP 宕机但令牌可能仍然有效）

```typescript
// xaa.ts -- 敏感字段脱敏
const SENSITIVE_TOKEN_RE =
  /"(access_token|refresh_token|id_token|assertion|subject_token|client_secret)"\s*:\s*"[^"]*"/g

function redactTokens(raw: unknown): string {
  const s = typeof raw === 'string' ? raw : jsonStringify(raw)
  return s.replace(SENSITIVE_TOKEN_RE, (_, k) => `"${k}":"[REDACTED]"`)
}
```

---

## 10. Channel Allowlist

Channel 是 Claude Code 的插件消息推送机制。`channelAllowlist.ts` 维护一个由 GrowthBook 远程控制的白名单：

```typescript
// channelAllowlist.ts
export type ChannelAllowlistEntry = {
  marketplace: string  // 插件市场标识
  plugin: string       // 插件名称
}

export function getChannelAllowlist(): ChannelAllowlistEntry[] {
  const raw = getFeatureValue_CACHED_MAY_BE_STALE('tengu_harbor_ledger', [])
  const parsed = ChannelAllowlistSchema().safeParse(raw)
  return parsed.success ? parsed.data : []
}
```

白名单检查遵循 `{marketplace, plugin}` 二元组匹配：

1. **全局开关**: `isChannelsEnabled()` 读取 `tengu_harbor` feature flag
2. **插件粒度**: 如果插件在白名单中，其所有 Channel Server 都被允许
3. **开发模式**: `--dangerously-load-development-channels` 绕过白名单

`isChannelAllowlisted` 是一个纯 UI 预过滤函数（IDE 只显示会通过 gate 的服务器），不是安全边界——`channel_enable` 仍然执行完整的 gate 检查。

---

## 11. claude.ai 连接器

`claudeai.ts` 负责从 claude.ai 组织配置中获取 MCP 服务器列表：

```typescript
// claudeai.ts -- 获取并缓存（session 生命周期内 memoized）
export const fetchClaudeAIMcpConfigsIfEligible = memoize(async () => {
  // 前置检查：环境变量禁用 / 无 OAuth token / 缺少 user:mcp_servers scope
  const tokens = getClaudeAIOAuthTokens()
  if (!tokens?.scopes?.includes('user:mcp_servers')) return {}
  
  // 通过 v1/mcp_servers API 获取
  const url = `${baseUrl}/v1/mcp_servers?limit=1000`
  // ...
})
```

获取到的连接器使用 `claudeai-proxy` 传输类型，通过 `createClaudeAiProxyFetch` 附加 OAuth Bearer token，并在 401 时自动重试一次（force-refresh）。

claude.ai 连接器与手动配置之间同样需要去重。`dedupClaudeAiMcpServers` 与插件去重类似，但只对已启用的手动服务器做去重目标——已禁用的手动服务器不应压制其 claude.ai 连接器双胞胎。

---

## 12. React 层集成

### MCPConnectionManager

`MCPConnectionManager.tsx` 是一个 React Context Provider，通过 `useManageMCPConnections` hook 管理所有 MCP 连接。使用了 React Compiler 的 `_c` 运行时进行手动 memoization：

```typescript
export function MCPConnectionManager({ children, dynamicMcpConfig, isStrictMcpConfig }) {
  const { reconnectMcpServer, toggleMcpServer } = useManageMCPConnections(
    dynamicMcpConfig,
    isStrictMcpConfig,
  )
  // Context value 被 memoized，避免不必要的消费者重渲染
}
```

### useManageMCPConnections

这个 hook 是 MCP 连接生命周期的主循环：
- 启动时调用 `getMcpToolsCommandsAndResources` 批量连接
- 订阅 MCP 通知（`ToolListChanged`, `ResourceListChanged`, `PromptListChanged`）
- 提供 `reconnectMcpServer`（单服务器重连）和 `toggleMcpServer`（启用/禁用切换）
- 使用指数退避自动重连失败的服务器（最多 5 次，初始 1s，最大 30s）

---

## 本章小结

MCP 子系统是 Claude Code 最复杂的扩展点之一，涵盖了从配置解析到认证授权的完整链路。核心设计决策包括：

1. **类型安全的配置体系**: Zod discriminated union + TypeScript 类型窄化
2. **多层去重策略**: 命名空间隔离 + 内容签名，覆盖手动/插件/claude.ai 三方
3. **分离的策略引擎**: Allowlist/Denylist 双独立，支持名称/命令/URL 三维匹配
4. **四层 XAA 架构**: 每个 RFC 对应一个纯函数，L3 编排器做薄组合
5. **并发控制的双速模式**: 本地低并发、远程高并发

---

[上一篇: c09 最后一篇](../c09-xxx/xxx.md) | [下一篇: 102-plugin-system.md](./102-plugin-system.md)
