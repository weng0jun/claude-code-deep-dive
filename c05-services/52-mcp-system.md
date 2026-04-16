# 5.2 MCP 服务器管理

## 涉及的文件

| 文件 | 职责 |
|------|------|
| `src/services/mcp/types.ts` | MCP 配置与连接状态的 Zod schema 及 TypeScript 类型 |
| `src/services/mcp/config.ts` | 多层配置合并、企业策略过滤、插件去重 |
| `src/services/mcp/client.ts` | 传输层初始化、工具注册、资源发现 |
| `src/services/mcp/MCPConnectionManager.tsx` | React 上下文，提供 reconnect/toggle 能力 |
| `src/services/mcp/useManageMCPConnections.ts` | 连接生命周期 Hook |
| `src/services/mcp/auth.ts` | MCP OAuth 认证提供者 |
| `src/services/mcp/normalization.ts` | 工具名规范化 |
| `src/services/mcp/envExpansion.ts` | 配置中的环境变量展开 |
| `src/services/mcp/channelPermissions.ts` | 通道权限控制 |
| `src/services/mcp/claudeai.ts` | claude.ai 连接器获取 |

---

## 1. 配置类型体系

MCP 支持 8 种服务器传输类型，通过 Zod discriminated union 定义：

```typescript
// src/services/mcp/types.ts:124-135
export const McpServerConfigSchema = lazySchema(() =>
  z.union([
    McpStdioServerConfigSchema(),   // 本地进程 (stdio)
    McpSSEServerConfigSchema(),     // Server-Sent Events
    McpSSEIDEServerConfigSchema(),  // IDE 专用 SSE
    McpWebSocketIDEServerConfigSchema(), // IDE 专用 WebSocket
    McpHTTPServerConfigSchema(),    // Streamable HTTP
    McpWebSocketServerConfigSchema(), // WebSocket
    McpSdkServerConfigSchema(),     // SDK 控制传输
    McpClaudeAIProxyServerConfigSchema(), // claude.ai 代理
  ]),
)
```

每个连接都有生命周期状态，形成一个状态机：

```mermaid
stateDiagram-v2
    [*] --> pending: 配置加载
    pending --> connected: 握手成功
    pending --> failed: 连接失败
    pending --> needs_auth: OAuth 未授权
    connected --> failed: 运行时错误
    connected --> needs_auth: Token 过期
    failed --> pending: 重连
    needs_auth --> pending: 授权完成
    [*] --> disabled: 用户禁用
    disabled --> pending: 用户启用
```

> **设计洞察 -- 类型驱动的配置安全**
>
> 所有 MCP 配置都经过 Zod schema 验证后才进入运行时。`McpServerConfigSchema` 不仅校验结构，还通过 `lazySchema()` 延迟实例化避免循环依赖。Stdio 服务器要求 `command` 非空，远程服务器的 `authServerMetadataUrl` 必须是 `https://` -- 这些约束在配置解析阶段就被拦截，而不是等到连接失败时才发现。

---

## 2. 多层配置合并

`config.ts` 中的 `getClaudeCodeMcpConfigs()` 实现了六层配置源的合并：

```mermaid
flowchart TB
    subgraph "配置源（优先级从低到高）"
        A[plugin 插件] --> M[合并]
        B[user 用户全局] --> M
        C[project .mcp.json] --> M
        D[local 本地项目] --> M
    end
    
    E[enterprise 企业管理] -->|独占模式| F[仅使用企业配置]
    G[claudeai 连接器] -->|最低优先级| M
    
    M --> H[策略过滤<br/>allowedMcpServers<br/>deniedMcpServers]
    H --> I[去重]
    I --> J[最终配置]
```

**企业独占模式**是一个硬性控制点：

```typescript
// src/services/mcp/config.ts:1080-1096
if (doesEnterpriseMcpConfigExist()) {
  // Apply policy filtering to enterprise servers
  const filtered: Record<string, ScopedMcpServerConfig> = {}
  for (const [name, serverConfig] of Object.entries(enterpriseServers)) {
    if (!isMcpServerAllowedByPolicy(name, serverConfig)) {
      continue
    }
    filtered[name] = serverConfig
  }
  return { servers: filtered, errors: [] }
}
```

当 `managed-mcp.json` 存在时，用户/项目/插件的所有 MCP 配置都被忽略。

---

## 3. 策略过滤机制

策略过滤支持三种匹配维度：

1. **名称匹配** -- `serverName` 精确匹配
2. **命令匹配** -- `serverCommand` 数组精确匹配（stdio 服务器）
3. **URL 模式匹配** -- 支持通配符（`https://*.example.com/*`）

```typescript
// src/services/mcp/config.ts:320-326
function urlPatternToRegex(pattern: string): RegExp {
  const escaped = pattern.replace(/[.+?^${}()|[\]\\]/g, '\\$&')
  const regexStr = escaped.replace(/\*/g, '.*')
  return new RegExp(`^${regexStr}$`)
}
```

Denylist 拥有绝对优先权 -- 即便 allowlist 明确允许，denylist 中的服务器也不会被加载。

---

## 4. 插件与连接器去重

当用户手动配置了一个 MCP 服务器，同时插件也提供了指向同一进程/URL 的服务器时，需要去重。去重通过"签名"实现：

```typescript
// src/services/mcp/config.ts:202-212
export function getMcpServerSignature(config: McpServerConfig): string | null {
  const cmd = getServerCommandArray(config)
  if (cmd) {
    return `stdio:${jsonStringify(cmd)}`
  }
  const url = getServerUrl(config)
  if (url) {
    return `url:${unwrapCcrProxyUrl(url)}`
  }
  return null
}
```

`unwrapCcrProxyUrl` 处理了 CCR（Claude Code Remote）场景下的代理 URL 解包 -- 连接器的 URL 被改写为 CCR 代理路径，但原始厂商 URL 保留在 `mcp_url` 查询参数中，去重时需要提取出来比对。

> **设计洞察 -- 禁用状态参与去重**
>
> 只有已启用的手动服务器才作为去重目标。如果一个手动服务器被禁用了，它不应该阻止同签名的插件服务器运行 -- 否则两个都不工作，用户无法察觉原因。这个微妙的不变量在代码注释中有明确说明（config.ts:1175-1179）。

---

## 5. 环境变量展开

MCP 配置中的字符串值支持 `${VAR_NAME}` 语法引用环境变量：

```typescript
// src/services/mcp/config.ts:556-616
function expandEnvVars(config: McpServerConfig): {
  expanded: McpServerConfig
  missingVars: string[]
} {
  // ...
  switch (config.type) {
    case undefined:
    case 'stdio': {
      expanded = {
        ...stdioConfig,
        command: expandString(stdioConfig.command),
        args: stdioConfig.args.map(expandString),
        env: stdioConfig.env ? mapValues(stdioConfig.env, expandString) : undefined,
      }
      break
    }
    case 'sse':
    case 'http':
    case 'ws': {
      expanded = {
        ...remoteConfig,
        url: expandString(remoteConfig.url),
        headers: remoteConfig.headers
          ? mapValues(remoteConfig.headers, expandString)
          : undefined,
      }
      break
    }
  }
}
```

缺失的环境变量不会阻止配置加载，而是作为 `warning` 级别的 `ValidationError` 返回给调用者。

---

## 6. 项目配置的目录遍历

`.mcp.json` 文件支持从 CWD 向上遍历到根目录，靠近 CWD 的文件覆盖父目录的配置：

```typescript
// src/services/mcp/config.ts:915-951
// Process from root downward to CWD (so closer files have higher priority)
for (const dir of dirs.reverse()) {
  const mcpJsonPath = join(dir, '.mcp.json')
  const { config, errors } = parseMcpConfigFromFilePath({
    filePath: mcpJsonPath,
    expandVars: true,
    scope: 'project',
  })
  if (config.mcpServers) {
    Object.assign(allServers, addScopeToServers(config.mcpServers, scope))
  }
}
```

这使得 monorepo 中不同子项目可以有各自的 MCP 配置，同时共享仓库根目录的公共配置。

---

## 7. React 连接管理

`MCPConnectionManager.tsx` 是一个 React 上下文组件，向子树提供 `reconnectMcpServer` 和 `toggleMcpServer` 方法：

```typescript
// src/services/mcp/MCPConnectionManager.tsx:38-72
export function MCPConnectionManager({ children, dynamicMcpConfig, isStrictMcpConfig }) {
  const { reconnectMcpServer, toggleMcpServer } = useManageMCPConnections(
    dynamicMcpConfig,
    isStrictMcpConfig,
  )
  // ...
  return (
    <MCPConnectionContext.Provider value={value}>
      {children}
    </MCPConnectionContext.Provider>
  )
}
```

实际的连接管理逻辑在 `useManageMCPConnections` Hook 中，它负责初始连接、断线重连、工具注册更新等。

---

## 本章小结

MCP 服务器管理是 Claude Code 扩展性的基石。通过六层配置合并、基于签名的智能去重、通配符策略过滤、以及企业独占模式，它在灵活性和可控性之间找到了平衡点。传输类型的多样性（stdio/SSE/HTTP/WebSocket/SDK）使得从本地进程到云端服务的所有 MCP 实现都能接入。

---

| 上一篇 | 目录 | 下一篇 |
|--------|------|--------|
| [5.1 Anthropic API 客户端](./51-api-client.md) | [README](./README.md) | [5.3 认证系统](./53-auth-and-oauth.md) |
