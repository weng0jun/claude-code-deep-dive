# 104 - Remote 与 Server 模式

> Claude Code 不仅可以作为本地 CLI 运行，还支持 Remote 模式（连接到云端 CCR 会话）和 Server 模式（作为 HTTP 服务器暴露会话管理 API）。本文深入 `src/remote/` 和 `src/server/` 的实现。

## 涉及的文件

| 文件 | 职责 |
|------|------|
| `src/remote/SessionsWebSocket.ts` | WebSocket 客户端：连接 CCR 会话订阅端点 |
| `src/remote/RemoteSessionManager.ts` | 远程会话管理器：消息路由、权限流、用户消息发送 |
| `src/remote/sdkMessageAdapter.ts` | SDK 消息到内部 Message 类型的适配 |
| `src/remote/remotePermissionBridge.ts` | 远程权限请求的 UI 桥接 |
| `src/server/directConnectManager.ts` | Direct Connect 会话管理器：WebSocket 客户端 |
| `src/server/createDirectConnectSession.ts` | Direct Connect 会话创建（HTTP POST） |
| `src/server/types.ts` | Server 模式类型定义：会话状态、索引、配置 |

---

## 1. Remote 模式架构

Remote 模式让 Claude Code CLI 作为"瘦客户端"连接到 Anthropic 云端的 CCR (Claude Code Remote) 会话。代码执行发生在远端容器中，本地 CLI 只负责消息展示和用户交互。

```mermaid
sequenceDiagram
    participant User as 用户 (本地 CLI)
    participant RSM as RemoteSessionManager
    participant WS as SessionsWebSocket
    participant API as Anthropic Sessions API
    participant CCR as CCR 容器 (远端 claude)
    
    User->>RSM: connect()
    RSM->>WS: new SessionsWebSocket(sessionId, orgUuid)
    WS->>API: WebSocket 连接<br>wss://.../v1/sessions/ws/{id}/subscribe
    API-->>WS: connection opened
    WS-->>RSM: onConnected
    
    CCR->>API: assistant 消息
    API->>WS: SDKMessage
    WS->>RSM: handleMessage
    RSM->>User: onMessage(SDKMessage)
    
    CCR->>API: permission request
    API->>WS: control_request
    WS->>RSM: handleMessage
    RSM->>User: onPermissionRequest
    
    User->>RSM: respondToPermission(allow)
    RSM->>WS: sendControlResponse
    WS->>API: control_response
    API->>CCR: 权限决定
    
    User->>RSM: sendMessage("fix the bug")
    RSM->>API: POST /v1/sessions/{id}/events
```

---

## 2. SessionsWebSocket

`SessionsWebSocket.ts` 是 Remote 模式的传输核心——一个带有自动重连和心跳的 WebSocket 客户端。

### 2.1 连接协议

```typescript
// SessionsWebSocket.ts -- 连接建立
const baseUrl = getOauthConfig().BASE_API_URL.replace('https://', 'wss://')
const url = `${baseUrl}/v1/sessions/ws/${this.sessionId}/subscribe?organization_uuid=${this.orgUuid}`

// 认证通过 HTTP 头而非 WebSocket 子协议
const headers = {
  Authorization: `Bearer ${accessToken}`,
  'anthropic-version': '2023-06-01',
}
```

连接使用 Headers 认证而非消息认证——OAuth Bearer token 直接放在 WebSocket 升级请求的 HTTP 头中。

### 2.2 双运行时支持

WebSocket 创建区分 Bun 和 Node.js 环境：

```typescript
if (typeof Bun !== 'undefined') {
  // Bun 的 WebSocket 支持 headers/proxy 选项但 DOM 类型不包含
  const ws = new globalThis.WebSocket(url, { headers, proxy, tls } as unknown as string[])
  // 使用 addEventListener API
} else {
  const { default: WS } = await import('ws')
  const ws = new WS(url, { headers, agent, ...tlsOptions })
  // 使用 .on() API
}
```

### 2.3 重连策略

```typescript
const RECONNECT_DELAY_MS = 2000
const MAX_RECONNECT_ATTEMPTS = 5
const PING_INTERVAL_MS = 30000
const MAX_SESSION_NOT_FOUND_RETRIES = 3

// 永久关闭码：立即停止重连
const PERMANENT_CLOSE_CODES = new Set([
  4003, // unauthorized
])
```

重连策略基于 close code 分类处理：

| Close Code | 处理方式 |
|------------|----------|
| 4003 (unauthorized) | 永久关闭，不重连 |
| 4001 (session not found) | 有限重试 3 次（compaction 期间可能暂时 stale） |
| 其他 (1006 等) | 标准重连，最多 5 次 |

4001 错误的特殊处理值得注意：在 compaction 期间，服务器可能短暂认为会话不存在（CLI worker 正忙于调用 compaction API，没有发送事件）。通过 3 次有限重试（延迟递增），大多数瞬态 4001 可以自然恢复。

### 2.4 心跳机制

每 30 秒发送一次 ping：

```typescript
private startPingInterval(): void {
  this.pingInterval = setInterval(() => {
    if (this.ws && this.state === 'connected') {
      try {
        this.ws.ping?.()
      } catch {
        // ping 失败忽略，close handler 会处理连接问题
      }
    }
  }, PING_INTERVAL_MS)
}
```

### 2.5 控制消息发送

SessionsWebSocket 暴露两个发送方法：

```typescript
sendControlResponse(response: SDKControlResponse): void  // 权限决定
sendControlRequest(request: SDKControlRequestInner): void // 中断等控制命令
```

`sendControlRequest` 自动生成 UUID 并包装为标准 `SDKControlRequest` 格式。

> **设计洞察**: SessionsWebSocket 的消息类型接受使用了宽松策略——`isSessionsMessage` 只检查 `value` 是否有字符串类型的 `type` 字段，不硬编码允许的类型列表。注释明确说明原因："A hardcoded allowlist here would silently drop new message types the backend starts sending before the client is updated." 这是一个前瞻性的协议演进设计：新增消息类型不需要客户端升级就能通过传输层到达业务处理器。

---

## 3. RemoteSessionManager

`RemoteSessionManager.ts` 是 Remote 模式的业务层，协调 WebSocket 订阅、HTTP 消息发送和权限流。

### 3.1 配置

```typescript
export type RemoteSessionConfig = {
  sessionId: string
  getAccessToken: () => string    // 令牌获取器（支持刷新）
  orgUuid: string
  hasInitialPrompt?: boolean      // 是否有正在处理的初始 prompt
  viewerOnly?: boolean            // 纯查看模式（assistant 子命令）
}
```

`viewerOnly` 模式用于 `claude assistant` 命令——纯查看器不发送中断、不更新标题、不设置重连超时。

### 3.2 消息分发

```typescript
private handleMessage(message) {
  if (isSDKMessage(message)) {
    // 用户/助手消息 -> 回调给 UI 渲染
    this.callbacks.onMessage(message)
  } else if (message.type === 'control_request') {
    if (message.request.subtype === 'can_use_tool') {
      // 权限请求 -> 缓存到 pendingPermissionRequests + 回调给 UI
      this.pendingPermissionRequests.set(message.request_id, message.request)
      this.callbacks.onPermissionRequest(message.request, message.request_id)
    }
  } else if (message.type === 'control_cancel_request') {
    // 服务器取消待定权限 -> 从缓存移除 + 回调给 UI
    this.pendingPermissionRequests.delete(message.request_id)
    this.callbacks.onPermissionCancelled?.(message.request_id, ...)
  }
}
```

### 3.3 权限流

权限请求-响应流程：

1. CCR 容器执行到需要权限的工具 -> 发出 `control_request (can_use_tool)`
2. `RemoteSessionManager` 缓存请求并回调 UI
3. 用户在本地 CLI 审批/拒绝 -> 调用 `respondToPermission`
4. 响应通过 WebSocket 的 `sendControlResponse` 发回
5. CCR 容器收到权限决定，继续执行

```typescript
export type RemotePermissionResponse =
  | { behavior: 'allow'; updatedInput: Record<string, unknown> }
  | { behavior: 'deny'; message: string }
```

### 3.4 消息发送

用户输入的消息通过 HTTP POST 发送到 Sessions API：

```typescript
// 通过 teleport API 发送事件
sendEventToRemoteSession(sessionId, content)
// -> POST /v1/sessions/{sessionId}/events
```

这是一个有意的设计选择：WebSocket 只用于订阅（接收），HTTP POST 用于发送。这避免了 WebSocket 断连期间消息丢失的问题——HTTP POST 有明确的成功/失败响应。

---

## 4. Server 模式（Direct Connect）

Server 模式让 Claude Code 作为 HTTP 服务器运行，通过 REST API 暴露会话管理能力。

### 4.1 会话创建

`createDirectConnectSession.ts` 封装了会话创建的 HTTP 请求：

```typescript
// createDirectConnectSession.ts
export async function createDirectConnectSession({
  serverUrl,
  authToken,
  cwd,
  dangerouslySkipPermissions,
}): Promise<{ config: DirectConnectConfig; workDir?: string }> {
  const resp = await fetch(`${serverUrl}/sessions`, {
    method: 'POST',
    headers: {
      'content-type': 'application/json',
      ...(authToken && { authorization: `Bearer ${authToken}` }),
    },
    body: jsonStringify({
      cwd,
      ...(dangerouslySkipPermissions && { dangerously_skip_permissions: true }),
    }),
  })
  
  // 响应 schema 验证
  const result = connectResponseSchema().safeParse(await resp.json())
  return {
    config: { serverUrl, sessionId: data.session_id, wsUrl: data.ws_url, authToken },
    workDir: data.work_dir,
  }
}
```

响应格式通过 Zod schema 严格验证：

```typescript
// types.ts
export const connectResponseSchema = lazySchema(() =>
  z.object({
    session_id: z.string(),
    ws_url: z.string(),
    work_dir: z.string().optional(),
  }),
)
```

### 4.2 DirectConnectSessionManager

`directConnectManager.ts` 管理与 Server 模式实例的 WebSocket 连接：

```typescript
export class DirectConnectSessionManager {
  connect(): void {
    // 通过 WebSocket 连接到 wsUrl
    this.ws = new WebSocket(this.config.wsUrl, {
      headers: { authorization: `Bearer ${this.config.authToken}` },
    })
    
    // 消息处理：解析 NDJSON 行
    this.ws.addEventListener('message', event => {
      const lines = data.split('\n').filter(l => l.trim())
      for (const line of lines) {
        const parsed = jsonParse(line)
        if (isStdoutMessage(parsed)) {
          // 分发到回调
        }
      }
    })
  }
}
```

与 SessionsWebSocket 不同，DirectConnectSessionManager 使用 NDJSON 协议（每行一个 JSON 消息），而非单个 JSON 消息。

### 4.3 Server 配置

```typescript
// types.ts
export type ServerConfig = {
  port: number
  host: string
  authToken: string
  unix?: string               // Unix socket 路径（替代 TCP）
  idleTimeoutMs?: number      // 空闲超时（0 = 永不过期）
  maxSessions?: number        // 最大并发会话数
  workspace?: string          // 默认工作目录
}
```

### 4.4 会话状态机

```mermaid
stateDiagram-v2
    [*] --> starting: POST /sessions
    starting --> running: 进程就绪
    running --> detached: 客户端断开
    detached --> running: 客户端重连
    detached --> stopped: 空闲超时
    running --> stopping: 会话结束/强制停止
    stopping --> stopped: 进程退出
    stopped --> [*]
```

### 4.5 会话持久化

Server 模式支持会话持久化和跨重启恢复。`SessionIndex` 保存到 `~/.claude/server-sessions.json`：

```typescript
export type SessionIndexEntry = {
  sessionId: string              // 服务器分配的会话 ID
  transcriptSessionId: string    // 用于 --resume 的转录会话 ID
  cwd: string
  permissionMode?: string
  createdAt: number
  lastActiveAt: number
}

export type SessionIndex = Record<string, SessionIndexEntry>
```

`sessionKey` 是稳定的索引键（由工作目录和配置唯一确定），使得服务器重启后可以通过 `--resume` 恢复之前的会话。

> **设计洞察**: Server 模式的 `SessionState` 状态机包含 `detached` 状态——客户端断开但会话进程仍在运行。这个设计支持"断点续传"场景：用户关闭终端后再重新连接，会话从上次离开的地方继续。空闲超时（`idleTimeoutMs`）确保无人认领的 detached 会话最终被清理。

---

## 5. Remote 与 Server 模式对比

| 维度 | Remote 模式 | Server 模式 |
|------|------------|-------------|
| 代码执行位置 | Anthropic 云端 (CCR) | 用户自有服务器 |
| 连接协议 | WebSocket (CCR Sessions API) | WebSocket (Direct Connect) |
| 认证方式 | OAuth Bearer (claude.ai) | 自定义 authToken |
| 消息格式 | 单 JSON 消息 | NDJSON (每行一个) |
| 会话创建 | 通过 claude.ai Web UI 或 API | POST /sessions |
| 权限处理 | 本地 CLI 审批 | 由服务器策略决定 |
| 会话持久化 | 云端管理 | server-sessions.json |
| 典型场景 | claude.ai Remote Control | 自部署 CI/CD、IDE 集成 |

---

## 6. 与 Bridge 系统的关系

Remote 模式和 Bridge 系统在 CCR 生态中扮演互补角色：

```
                    +-----------------+
                    | claude.ai       |
                    | Web UI          |
                    +--------+--------+
                             |
                    +--------v--------+
                    | Anthropic API   |
                    | Sessions API    |
                    +--------+--------+
                             |
               +-------------+-------------+
               |                           |
    +----------v----------+     +----------v----------+
    | Bridge (103)        |     | Remote Mode (104)   |
    | Standalone/REPL     |     | SessionsWebSocket   |
    | spawn 子进程        |     | 纯客户端            |
    | 服务端角色          |     | 观察者角色          |
    +---------------------+     +---------------------+
```

- **Bridge**: 运行在服务端，接收工作、spawn 子进程、管理执行
- **Remote**: 运行在客户端，订阅消息流、展示输出、转发用户输入

两者通过同一个 Sessions API 交互：Bridge 发布会话事件，Remote 订阅接收。

---

## 本章小结

Remote 与 Server 模式的核心设计决策：

1. **读写分离**: WebSocket 订阅（只读）+ HTTP POST 发送（写入），避免 WS 断连丢消息
2. **运行时自适应**: Bun/Node.js WebSocket 双栈支持，透明切换
3. **渐进式重连**: 4001 有限重试（瞬态 compaction）、4003 立即放弃（永久拒绝）
4. **断点续传**: Server 模式的 detached 状态 + 会话索引持久化
5. **宽松协议解析**: 消息类型不硬编码白名单，为后端协议演进留空间

---

[上一篇: 103-bridge-system.md](./103-bridge-system.md) | [下一章: c11](../c11-xxx/README.md)
