# 103 - Bridge 系统

> Bridge 是 Claude Code 的双向通信层，连接 IDE 扩展、远程控制面板（claude.ai）与本地 CLI 进程。本文深入 `src/bridge/` 的 31 个源文件，解析从 JWT 令牌管理到子进程调度的完整实现。

## 涉及的文件

| 文件 | 职责 |
|------|------|
| `src/bridge/bridgeMain.ts` | Bridge 主循环：环境注册、工作轮询、会话生命周期管理 |
| `src/bridge/bridgeMessaging.ts` | 消息传输层：WebSocket 消息解析、路由、去重 |
| `src/bridge/bridgeApi.ts` | Bridge HTTP API 客户端（环境注册、工作领取、状态上报） |
| `src/bridge/bridgeConfig.ts` | Bridge 配置读取（环境变量 + CLI 参数） |
| `src/bridge/bridgeEnabled.ts` | Bridge 功能开关检测 |
| `src/bridge/bridgeDebug.ts` | 故障注入与调试工具 |
| `src/bridge/bridgePermissionCallbacks.ts` | Bridge 侧权限回调处理 |
| `src/bridge/bridgePointer.ts` | Bridge 实例指针（用于全局引用） |
| `src/bridge/bridgeStatusUtil.ts` | 状态显示辅助工具（时长格式化等） |
| `src/bridge/bridgeUI.ts` | Bridge 日志记录器创建（结构化终端输出） |
| `src/bridge/sessionRunner.ts` | 子进程会话管理：spawn、stdio 通信、活动追踪 |
| `src/bridge/jwtUtils.ts` | JWT 解码（不验签）+ 令牌刷新调度器 |
| `src/bridge/workSecret.ts` | 工作密钥解码、SDK URL 构建、Worker 注册 |
| `src/bridge/types.ts` | Bridge 全部类型定义（协议类型、配置、状态） |
| `src/bridge/replBridge.ts` | REPL Bridge：将 CLI 交互式会话桥接到远程控制 |
| `src/bridge/replBridgeHandle.ts` | REPL Bridge 句柄管理 |
| `src/bridge/replBridgeTransport.ts` | REPL Bridge 传输抽象（V1/V2 协议） |
| `src/bridge/initReplBridge.ts` | REPL Bridge 初始化入口 |
| `src/bridge/remoteBridgeCore.ts` | 远程 Bridge 核心逻辑 |
| `src/bridge/sessionIdCompat.ts` | 会话 ID 格式兼容层（infra <-> compat） |
| `src/bridge/createSession.ts` | 会话创建逻辑 |
| `src/bridge/trustedDevice.ts` | 可信设备令牌管理 |
| `src/bridge/pollConfig.ts` | 轮询配置（interval/backoff） |
| `src/bridge/pollConfigDefaults.ts` | 轮询默认值 |
| `src/bridge/capacityWake.ts` | 容量唤醒信号（通知 Bridge 有新工作可用） |
| `src/bridge/flushGate.ts` | 消息发送前的 flush 门控 |
| `src/bridge/inboundAttachments.ts` | 入站附件处理 |
| `src/bridge/inboundMessages.ts` | 入站消息处理 |
| `src/bridge/envLessBridgeConfig.ts` | 无环境变量场景的 Bridge 配置 |
| `src/bridge/debugUtils.ts` | Axios 错误描述、HTTP 状态码提取 |

---

## 1. Bridge 架构总览

Bridge 系统有两种运行模式：

1. **Standalone Bridge** (`claude remote-control`): 独立进程，轮询 Anthropic API 获取工作，为每个会话 spawn 子 CLI 进程
2. **REPL Bridge**: 嵌入在交互式 CLI 中，将当前会话桥接到远程控制面板

```mermaid
flowchart TB
    subgraph "claude.ai Web UI"
        WEB[用户浏览器]
    end
    
    subgraph "Anthropic API"
        ENV_API[Environments API]
        SESSION_API[Sessions API]
    end
    
    subgraph "Standalone Bridge"
        BM[bridgeMain.ts<br>主循环]
        BA[bridgeApi.ts<br>HTTP Client]
        SR[sessionRunner.ts<br>子进程管理]
        JWT[jwtUtils.ts<br>令牌刷新]
        
        BM --> BA
        BM --> SR
        BM --> JWT
    end
    
    subgraph "子进程 #1"
        CLI1[claude CLI --sdk-url]
    end
    
    subgraph "子进程 #2"
        CLI2[claude CLI --sdk-url]
    end
    
    WEB -->|创建会话| SESSION_API
    ENV_API -->|轮询返回工作| BM
    SR -->|spawn| CLI1
    SR -->|spawn| CLI2
    CLI1 -->|stdout/stdin| SR
    CLI2 -->|stdout/stdin| SR
    BA -->|注册环境/ACK 工作/上报状态| ENV_API
    
    subgraph "REPL Bridge"
        RB[replBridge.ts]
        RBT[replBridgeTransport.ts]
        BMsg[bridgeMessaging.ts]
        
        RB --> RBT
        RB --> BMsg
    end
    
    RBT -->|WebSocket| SESSION_API
```

---

## 2. Standalone Bridge 主循环

### 2.1 环境注册

`bridgeMain.ts` 的 `runBridgeLoop` 是 Standalone Bridge 的入口。启动时首先注册环境：

```typescript
// bridgeMain.ts -- 环境注册
api.registerBridgeEnvironment(config)
// -> POST /v1/environments
// 请求体包含: dir, machineName, branch, gitRepoUrl, maxSessions, workerType, bridgeId
// 返回: { environment_id, environment_secret }
```

注册后获得 `environment_id` 和 `environment_secret`，用于后续所有 API 调用的身份标识。

### 2.2 工作轮询循环

注册成功后进入轮询循环，不断向 Environments API 请求新工作：

```typescript
// bridgeMain.ts -- 轮询逻辑（简化）
while (!signal.aborted) {
  const work = await api.pollForWork(environmentId, environmentSecret, signal)
  
  if (!work) {
    // 无工作可用，按退避策略等待
    await sleep(backoffDelay)
    continue
  }
  
  if (work.data.type === 'healthcheck') {
    await api.acknowledgeWork(environmentId, work.id, /* token */)
    continue
  }
  
  // work.data.type === 'session'
  const secret = decodeWorkSecret(work.secret)
  const handle = safeSpawn(spawner, { sessionId: work.data.id, secret, ... }, dir)
  // ... 管理会话生命周期
}
```

### 2.3 退避策略

轮询失败时使用指数退避：

```typescript
const DEFAULT_BACKOFF: BackoffConfig = {
  connInitialMs: 2_000,       // 连接失败初始退避
  connCapMs: 120_000,         // 连接失败最大退避 (2 分钟)
  connGiveUpMs: 600_000,      // 连接失败放弃时间 (10 分钟)
  generalInitialMs: 500,      // 一般错误初始退避
  generalCapMs: 30_000,       // 一般错误最大退避
  generalGiveUpMs: 600_000,   // 一般错误放弃时间
}
```

系统睡眠检测阈值为连接退避上限的 2 倍（240 秒），避免正常退避延迟被误判为系统休眠。

### 2.4 会话 spawn 模式

Bridge 支持三种会话目录策略：

| 模式 | 描述 | 适用场景 |
|------|------|----------|
| `single-session` | 一个会话在 CWD，结束时 Bridge 退出 | 一次性任务 |
| `worktree` | 每个会话分配独立的 git worktree | 并发开发 |
| `same-dir` | 所有会话共享 CWD | 简单场景（可能冲突） |

Multi-session spawn 通过 GrowthBook gate `tengu_ccr_bridge_multi_session` 控制，使用阻塞式 gate 检查确保冷启动不会错误拒绝。

---

## 3. Session Runner

`sessionRunner.ts` 管理子进程的完整生命周期。

### 3.1 子进程 spawn

```typescript
// sessionRunner.ts -- createSessionSpawner
const child = spawn(deps.execPath, [
  ...deps.scriptArgs,        // npm 安装时需要 script path
  '--sdk-url', sdkUrl,       // SDK 连接 URL
  '--session-id', sessionId,
  // ... 其他参数
], {
  cwd: dir,
  env: deps.env,
  stdio: ['pipe', 'pipe', 'pipe'],  // stdin/stdout/stderr 全部管道化
})
```

子进程通过 `--sdk-url` 参数接收 session-ingress 的 WebSocket URL，其中编码了认证令牌。

### 3.2 活动追踪

Session Runner 解析子进程 stdout 的 JSON 消息流，提取工具调用信息作为活动摘要：

```typescript
// sessionRunner.ts -- 工具动词映射
const TOOL_VERBS: Record<string, string> = {
  Read: 'Reading',
  Write: 'Writing',
  Edit: 'Editing',
  Bash: 'Running',
  Glob: 'Searching',
  Grep: 'Searching',
  WebFetch: 'Fetching',
  WebSearch: 'Searching',
  Task: 'Running task',
  // ...
}
```

活动追踪滑动窗口为 10 条（`MAX_ACTIVITIES`），stderr 保留最近 10 行（`MAX_STDERR_LINES`）。

### 3.3 权限请求转发

子进程可能发出 `control_request` 消息请求工具执行权限。Session Runner 将这些请求转发给 Bridge API，再由 claude.ai Web UI 展示给用户审批：

```typescript
type PermissionRequest = {
  type: 'control_request'
  request_id: string
  request: {
    subtype: 'can_use_tool'
    tool_name: string
    input: Record<string, unknown>
    tool_use_id: string
  }
}
```

---

## 4. Bridge Messaging

`bridgeMessaging.ts` 是 Bridge 消息传输的纯函数层，不持有任何状态。

### 4.1 消息类型判定

三种消息类型各有独立的 type guard：

```typescript
export function isSDKMessage(value: unknown): value is SDKMessage
export function isSDKControlResponse(value: unknown): value is SDKControlResponse
export function isSDKControlRequest(value: unknown): value is SDKControlRequest
```

### 4.2 消息路由

`handleIngressMessage` 是入站消息的路由器，处理三种路由目标：

1. **控制响应** (`control_response`): 转发给权限回调处理器
2. **控制请求** (`control_request`): 来自服务器的命令（initialize, set_model, can_use_tool）
3. **SDK 消息**: 用户/助手消息，转发给 REPL 或子进程

### 4.3 消息去重

使用两个有界 UUID 集合防止消息重复处理：

```typescript
export function handleIngressMessage(
  data: string,
  recentPostedUUIDs: BoundedUUIDSet,   // 自己发出的消息 UUID（防止回声）
  recentInboundUUIDs: BoundedUUIDSet,  // 已处理的入站消息 UUID（防止重放）
  onInboundMessage,
  onPermissionResponse,
  onControlRequest,
)
```

### 4.4 标题提取

`extractTitleText` 从首条用户消息中提取文本作为会话标题，过滤掉：非用户消息、元消息（nudges）、工具结果、compact 摘要、非人类来源（任务通知、channel 消息）、纯 display-tag 内容。

> **设计洞察**: bridgeMessaging.ts 的"纯函数"设计是一个有意识的架构选择。注释明确说明："Everything here is pure -- no closure over bridge-specific state. All collaborators (transport, sessionId, UUID sets, callbacks) are passed as params." 这使得同一套消息处理逻辑可以被 env-based core（initBridgeCore）和 env-less core（initEnvLessBridgeCore）共享，而不需要复制代码。

---

## 5. JWT 认证与令牌刷新

### 5.1 JWT 解码

`jwtUtils.ts` 提供不验签的 JWT 解码（Bridge 不需要验签，只需要读取过期时间来调度刷新）：

```typescript
export function decodeJwtPayload(token: string): unknown | null {
  // 剥离 sk-ant-si- 前缀（session-ingress 令牌格式）
  const jwt = token.startsWith('sk-ant-si-')
    ? token.slice('sk-ant-si-'.length)
    : token
  const parts = jwt.split('.')
  if (parts.length !== 3 || !parts[1]) return null
  return jsonParse(Buffer.from(parts[1], 'base64url').toString('utf8'))
}
```

### 5.2 令牌刷新调度

`createTokenRefreshScheduler` 在令牌过期前主动刷新：

```typescript
const TOKEN_REFRESH_BUFFER_MS = 5 * 60 * 1000     // 过期前 5 分钟刷新
const FALLBACK_REFRESH_INTERVAL_MS = 30 * 60 * 1000 // 未知过期时间时 30 分钟刷新
const MAX_REFRESH_FAILURES = 3                       // 最大连续失败次数
const REFRESH_RETRY_DELAY_MS = 60_000                // 获取令牌失败时重试延迟
```

刷新器的核心逻辑：
1. 从当前令牌的 `exp` claim 计算下次刷新时间
2. 在 `exp - 5min` 时触发刷新
3. 调用 `onRefresh(sessionId, oauthToken)` 回调传递新令牌
4. 连续失败 3 次后放弃刷新链

---

## 6. Work Secret 与 SDK URL

### 6.1 Work Secret 解码

每个工作项携带 base64url 编码的 JSON 密钥：

```typescript
// types.ts -- WorkSecret 结构
export type WorkSecret = {
  version: number
  session_ingress_token: string    // 会话接入令牌
  api_base_url: string             // API 基础 URL
  sources: Array<{                 // 源码来源配置
    type: string
    git_info?: { type: string; repo: string; ref?: string; token?: string }
  }>
  auth: Array<{ type: string; token: string }>
  claude_code_args?: Record<string, string> | null
  mcp_config?: unknown | null      // 会话级 MCP 配置
  environment_variables?: Record<string, string> | null
  use_code_sessions?: boolean       // CCR v2 选择器
}
```

### 6.2 SDK URL 构建

`buildSdkUrl` 和 `buildCCRv2SdkUrl` 将 Work Secret 中的信息编码为 `--sdk-url` 参数传递给子进程：

```typescript
function buildSdkUrl(secret: WorkSecret, sessionId: string): string {
  // 构建 WebSocket URL，编码 session-ingress token
  // 子进程通过这个 URL 连接到 session-ingress 服务
}
```

---

## 7. REPL Bridge

REPL Bridge 是嵌入式变体——将当前交互式 CLI 会话桥接到远程控制，而不是 spawn 子进程。

### 7.1 初始化

```typescript
// replBridge.ts -- ReplBridgeHandle 接口
export type ReplBridgeHandle = {
  bridgeSessionId: string
  environmentId: string
  sessionIngressUrl: string
  writeMessages(messages: Message[]): void      // 向远程发送消息
  writeSdkMessages(messages: SDKMessage[]): void
  sendControlRequest(request: SDKControlRequest): void
  sendControlResponse(response: SDKControlResponse): void
  sendControlCancelRequest(requestId: string): void
  sendResult(): void
  teardown(): Promise<void>
}
```

### 7.2 传输协议

REPL Bridge 支持 V1 和 V2 两种传输协议，通过 `replBridgeTransport.ts` 抽象：

```typescript
export function createV1ReplTransport(/* ... */): ReplBridgeTransport
export function createV2ReplTransport(/* ... */): ReplBridgeTransport
```

V2 使用 `HybridTransport`，可以在 WebSocket 和 HTTP 之间切换。

### 7.3 消息过滤

并非所有 REPL 消息都应该转发给 Bridge。`isEligibleBridgeMessage` 过滤规则：

```typescript
export function isEligibleBridgeMessage(m: Message): boolean {
  // 虚拟消息（REPL 内部调用）只用于显示，不转发
  if ((m.type === 'user' || m.type === 'assistant') && m.isVirtual) return false
  // 只转发：user / assistant / system(local_command)
  return m.type === 'user' || m.type === 'assistant' ||
    (m.type === 'system' && m.subtype === 'local_command')
}
```

> **设计洞察**: Bridge 系统的"双栈"设计（Standalone + REPL）通过纯函数层（bridgeMessaging.ts）和类型约束（types.ts）实现了代码复用。Standalone Bridge 和 REPL Bridge 各自实现传输层和生命周期管理，但共享消息路由、去重、标题提取等核心逻辑。这比一个"万能"Bridge 类更灵活——Standalone 模式需要子进程管理和轮询循环，REPL 模式需要与现有 UI 状态集成，两者的关注点差异大到不适合用继承建模。

---

## 8. 可信设备

`trustedDevice.ts` 管理可信设备令牌，用于 Bridge 对 Anthropic API 的身份认证。这是 OAuth 令牌之外的额外安全层，确保 Bridge 实例运行在用户授权的设备上。

---

## 9. 容量唤醒

`capacityWake.ts` 实现了一个事件信号机制：当 Bridge 有空闲容量（已完成的会话释放了 slot）时，发出唤醒信号中断轮询等待，立即检查新工作：

```typescript
export function createCapacityWake(): CapacitySignal {
  // 返回 { wake(), wait() } 接口
  // wake() 由会话完成时调用
  // wait() 被主循环的 sleep 替代，一旦被 wake 就立即返回
}
```

---

## 10. Flush Gate

`flushGate.ts` 提供消息发送前的 gate 机制。当 Bridge 正在进行传输层切换（如 WebSocket 重连）时，消息被暂存在 gate 中，传输恢复后批量 flush：

```typescript
export class FlushGate {
  open(): void    // 打开门，允许消息通过
  close(): void   // 关闭门，消息入队等待
  flush(): void   // 释放所有等待的消息
}
```

---

## 本章小结

Bridge 系统的核心设计决策：

1. **双模式架构**: Standalone（子进程 spawn）+ REPL（嵌入式），通过纯函数层共享核心逻辑
2. **指数退避**: 连接失败和一般错误使用不同的退避参数，10 分钟放弃阈值
3. **前摄式令牌刷新**: 过期前 5 分钟主动刷新，最多连续失败 3 次
4. **UUID 去重**: 有界集合防止消息回声和重放
5. **三种 spawn 模式**: single-session / worktree / same-dir，覆盖不同使用场景

---

[上一篇: 102-plugin-system.md](./102-plugin-system.md) | [下一篇: 104-remote-and-server.md](./104-remote-and-server.md)
