# 5.3 认证系统

## 涉及的文件

| 文件 | 职责 |
|------|------|
| `src/services/oauth/index.ts` | OAuthService 类 -- OAuth 2.0 PKCE 授权码流程编排 |
| `src/services/oauth/client.ts` | OAuth 客户端 -- URL 构建、Token 交换、Profile 获取 |
| `src/services/oauth/crypto.ts` | PKCE 密码学工具 -- code_verifier/challenge/state 生成 |
| `src/services/oauth/auth-code-listener.ts` | 本地 HTTP 服务器 -- 捕获 OAuth 回调 |
| `src/services/oauth/getOauthProfile.ts` | 从 OAuth token 获取用户 Profile |

---

## 1. PKCE 授权码流程总览

Claude Code 使用 OAuth 2.0 Authorization Code Flow with PKCE（Proof Key for Code Exchange），这是面向公开客户端（CLI 工具没有 client_secret）的标准安全实践。

```mermaid
sequenceDiagram
    participant CLI as Claude Code CLI
    participant Server as localhost HTTP
    participant Browser as 用户浏览器
    participant Auth as Anthropic OAuth
    
    CLI->>CLI: generateCodeVerifier()
    CLI->>CLI: generateCodeChallenge(verifier)
    CLI->>CLI: generateState()
    CLI->>Server: 启动 AuthCodeListener (随机端口)
    CLI->>Browser: 打开 automaticFlowUrl
    CLI-->>CLI: 显示 manualFlowUrl (备用)
    Browser->>Auth: GET /authorize?code_challenge=...
    Auth->>Auth: 用户登录/授权
    Auth->>Server: 302 /callback?code=AUTH_CODE&state=STATE
    Server->>Server: 验证 state 参数
    Server->>CLI: resolve(authorizationCode)
    CLI->>Auth: POST /token (code + code_verifier)
    Auth->>CLI: access_token + refresh_token
    CLI->>Auth: GET /api/oauth/profile
    Auth->>CLI: subscription_type + rate_limit_tier
    CLI->>Server: handleSuccessRedirect (302)
    Server->>Browser: 重定向到成功页面
```

---

## 2. PKCE 密码学实现

`crypto.ts` 实现了 PKCE 所需的三个密码学原语，全部基于 Node.js 内置 `crypto` 模块：

```typescript
// src/services/oauth/crypto.ts:1-23
function base64URLEncode(buffer: Buffer): string {
  return buffer
    .toString('base64')
    .replace(/\+/g, '-')
    .replace(/\//g, '_')
    .replace(/=/g, '')
}

export function generateCodeVerifier(): string {
  return base64URLEncode(randomBytes(32))
}

export function generateCodeChallenge(verifier: string): string {
  const hash = createHash('sha256')
  hash.update(verifier)
  return base64URLEncode(hash.digest())
}

export function generateState(): string {
  return base64URLEncode(randomBytes(32))
}
```

`code_verifier` 是 32 字节随机数的 Base64URL 编码；`code_challenge` 是对 verifier 的 SHA-256 哈希后的 Base64URL 编码。`state` 参数用于 CSRF 防护。

---

## 3. 双轨授权码获取

OAuthService 同时支持自动流程（浏览器重定向）和手动流程（用户粘贴授权码）：

```typescript
// src/services/oauth/index.ts:73-86
const authorizationCode = await this.waitForAuthorizationCode(
  state,
  async () => {
    if (options?.skipBrowserOpen) {
      await authURLHandler(manualFlowUrl, automaticFlowUrl)
    } else {
      await authURLHandler(manualFlowUrl)   // 显示手动选项
      await openBrowser(automaticFlowUrl)    // 尝试自动流程
    }
  },
)
```

`waitForAuthorizationCode` 使用 Promise + resolver 模式让两条路径竞争：

```typescript
// src/services/oauth/index.ts:134-154
private async waitForAuthorizationCode(
  state: string,
  onReady: () => Promise<void>,
): Promise<string> {
  return new Promise((resolve, reject) => {
    this.manualAuthCodeResolver = resolve
    this.authCodeListener
      ?.waitForAuthorization(state, onReady)
      .then(authorizationCode => {
        this.manualAuthCodeResolver = null
        resolve(authorizationCode)
      })
  })
}
```

当用户在终端手动粘贴授权码时，`handleManualAuthCodeInput` 直接 resolve 同一个 Promise 并关闭本地服务器。

> **设计洞察 -- 无浏览器环境的降级**
>
> `skipBrowserOpen` 选项使得 SDK 控制协议（`claude_authenticate`）可以将两个 URL 都传递给调用方，由调用方决定如何呈现。在 SSH 远程会话、Docker 容器等无桌面环境中，用户可以在任意设备上打开手动流程 URL，粘贴授权码完成认证。这种双轨设计覆盖了 CLI 工具面临的所有部署形态。

---

## 4. 授权码监听服务器

`AuthCodeListener` 是一个临时的 localhost HTTP 服务器，生命周期仅覆盖单次 OAuth 流程：

```typescript
// src/services/oauth/auth-code-listener.ts:37-52
async start(port?: number): Promise<number> {
  return new Promise((resolve, reject) => {
    this.localServer.once('error', err => {
      reject(new Error(`Failed to start OAuth callback server: ${err.message}`))
    })
    this.localServer.listen(port ?? 0, 'localhost', () => {
      const address = this.localServer.address() as AddressInfo
      this.port = address.port
      resolve(this.port)
    })
  })
}
```

**关键安全措施：**
- 端口 0 让 OS 分配可用端口，避免端口冲突
- 验证 `state` 参数防止 CSRF 攻击
- 请求处理后保持 `pendingResponse` 引用，用于后续重定向
- 生命周期结束时移除所有监听器并关闭服务器

---

## 5. Token 刷新与 Profile 缓存

`refreshOAuthToken` 不仅刷新 access token，还智能跳过不必要的 profile 请求：

```typescript
// src/services/oauth/client.ts:200-211
const haveProfileAlready =
  config.oauthAccount?.billingType !== undefined &&
  config.oauthAccount?.accountCreatedAt !== undefined &&
  config.oauthAccount?.subscriptionCreatedAt !== undefined &&
  existing?.subscriptionType != null &&
  existing?.rateLimitTier != null

const profileInfo = haveProfileAlready
  ? null
  : await fetchProfileInfo(accessToken)
```

注释中详细解释了为什么需要同时检查 globalConfig 和 secure storage -- `CLAUDE_CODE_OAUTH_REFRESH_TOKEN` 重登录路径会在我们返回后执行 `performLogout()`，清除 secure storage。如果只检查 config 字段而不检查 secure storage，订阅类型可能永久丢失。

> **设计洞察 -- 跳过 Profile 请求的规模效益**
>
> 代码注释提到这个优化"在全舰队范围减少约 700 万请求/天"。对于 CLI 工具来说，每次 token 刷新都触发 profile 请求是浪费 -- profile 信息（订阅类型、计费类型）变化频率远低于 token 刷新频率。通过缓存命中跳过网络请求，既减少了延迟，也降低了后端负载。

---

## 6. 订阅类型识别

`fetchProfileInfo` 将 API 返回的 organization_type 映射为内部枚举：

```typescript
// src/services/oauth/client.ts:370-388
switch (orgType) {
  case 'claude_max':
    subscriptionType = 'max'
    break
  case 'claude_pro':
    subscriptionType = 'pro'
    break
  case 'claude_enterprise':
    subscriptionType = 'enterprise'
    break
  case 'claude_team':
    subscriptionType = 'team'
    break
  default:
    subscriptionType = null
    break
}
```

订阅类型直接影响重试策略（Pro/Max 用户遇到 429 不重试，Enterprise 可以重试）、模型可用性（Opus 仅部分订阅可用）、以及 UI 提示文本。

---

## 7. Token 过期检测

```typescript
// src/services/oauth/client.ts:344-353
export function isOAuthTokenExpired(expiresAt: number | null): boolean {
  if (expiresAt === null) {
    return false
  }
  const bufferTime = 5 * 60 * 1000  // 5 分钟缓冲
  const now = Date.now()
  const expiresWithBuffer = now + bufferTime
  return expiresWithBuffer >= expiresAt
}
```

5 分钟缓冲确保 token 在实际过期前就被刷新，避免正在进行的 API 调用因 token 过期而失败。

---

## 认证常量参考

| 常量 | 值 | 来源 |
|------|----|------|
| `AUTH_REQUEST_TIMEOUT_MS` | 30000 | OAuth 请求超时 |
| Token exchange timeout | 15000 | `client.ts:131` |
| Token expiry buffer | 300000 (5min) | `client.ts:349` |
| Bootstrap timeout | 5000 | `bootstrap.ts:92` |

---

## 本章小结

认证系统通过 OAuth 2.0 PKCE 流程支持 Claude.ai 订阅认证，同时保持对 API Key 直连的兼容。双轨授权码获取确保了各种部署环境的可用性，智能 profile 缓存在舰队级别产生了显著的性能收益。订阅类型的识别贯穿整个应用，影响从重试策略到模型可用性的方方面面。

---

| 上一篇 | 目录 | 下一篇 |
|--------|------|--------|
| [5.2 MCP 服务器管理](./52-mcp-system.md) | [README](./README.md) | [5.4 上下文压缩](./54-compact-service.md) |
