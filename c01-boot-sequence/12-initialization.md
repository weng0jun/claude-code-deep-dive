# 1.2 init() 初始化流程

## 涉及的文件

| 文件路径 | 职责 | 行数 |
|----------|------|------|
| `src/entrypoints/init.ts` | memoized 初始化函数：配置验证、网络、遥测 | 340 |
| `src/utils/managedEnv.ts` | 从 settings 读取并应用环境变量 | 199 |
| `src/utils/mtls.ts` | 全局 mTLS 配置（客户端证书） | 179 |
| `src/utils/proxy.ts` | 全局 HTTP 代理配置 | 426 |
| `src/utils/apiPreconnect.ts` | Anthropic API TCP+TLS 预连接 | 71 |
| `src/utils/caCertsConfig.ts` | 从 settings.json 读取 NODE_EXTRA_CA_CERTS | - |
| `src/utils/config.ts` | 全局配置读写（enableConfigs, recordFirstStartTime） | - |
| `src/utils/gracefulShutdown.ts` | 进程退出清理注册 | - |
| `src/services/analytics/growthbook.ts` | GrowthBook Feature Flag 客户端 | 1,155 |
| `src/services/remoteManagedSettings/index.ts` | 企业远程托管配置 | - |
| `src/services/policyLimits/index.ts` | 策略限制加载 | - |
| `src/utils/telemetry/instrumentation.ts` | OpenTelemetry 延迟初始化（~400KB） | - |
| `src/main.tsx` | preAction hook 中调用 init()，后续流程 | 4,683 |

## 总览

`init()` 是一个被 `lodash/memoize` 包裹的 async 函数，保证在进程生命周期内只执行一次。它在 Commander.js 的 `preAction` hook 中被 `await`，完成从配置验证到网络栈设置的全部"重型"初始化。

`init()` 的设计核心是**安全分层**：它将环境变量应用分为 "safe"（在 trust dialog 之前）和 "full"（在 trust dialog 之后）两步，因为 settings.json 中的 `env` 字段可能来自攻击者控制的项目配置。

## 1. init() 内部时序

```mermaid
sequenceDiagram
    participant PA as preAction Hook
    participant INIT as init()
    participant CONFIG as Config System
    participant NET as Network Stack
    participant TEL as Telemetry
    participant ASYNC as Async (fire-and-forget)

    PA->>PA: await ensureMdmSettingsLoaded()
    PA->>PA: await ensureKeychainPrefetchCompleted()
    PA->>INIT: await init()

    INIT->>CONFIG: enableConfigs()
    Note right of CONFIG: 验证 JSON 格式<br/>首次启用配置读取

    INIT->>CONFIG: applySafeConfigEnvironmentVariables()
    Note right of CONFIG: 只应用安全的 env<br/>不含 LD_PRELOAD/PATH

    INIT->>CONFIG: applyExtraCACertsFromConfig()
    Note right of CONFIG: NODE_EXTRA_CA_CERTS<br/>必须在首次 TLS 握手前

    INIT->>INIT: setupGracefulShutdown()

    INIT->>ASYNC: initialize1PEventLogging()
    INIT->>ASYNC: populateOAuthAccountInfoIfNeeded()
    INIT->>ASYNC: initJetBrainsDetection()
    INIT->>ASYNC: detectCurrentRepository()

    INIT->>INIT: initializeRemoteManagedSettingsLoadingPromise()
    INIT->>INIT: initializePolicyLimitsLoadingPromise()
    INIT->>INIT: recordFirstStartTime()

    INIT->>NET: configureGlobalMTLS()
    INIT->>NET: configureGlobalAgents()
    INIT->>NET: preconnectAnthropicApi()

    INIT->>INIT: setShellIfWindows()
    INIT->>INIT: registerCleanup(shutdownLspServerManager)
    INIT->>INIT: registerCleanup(cleanupSessionTeams)

    opt isScratchpadEnabled()
        INIT->>INIT: await ensureScratchpadDir()
    end

    INIT-->>PA: init() 完成
    PA->>PA: initSinks()
    PA->>PA: runMigrations()
    PA->>ASYNC: loadRemoteManagedSettings()
    PA->>ASYNC: loadPolicyLimits()
```

## 2. 配置验证与安全环境变量

### 2.1 enableConfigs()

`init()` 的第一步是激活配置系统：

```typescript
// file: src/entrypoints/init.ts:63-69
const configsStart = Date.now()
enableConfigs()
logForDiagnosticsNoPII('info', 'init_configs_enabled', {
  duration_ms: Date.now() - configsStart,
})
profileCheckpoint('init_configs_enabled')
```

`enableConfigs()` 验证全局配置文件（`~/.claude/config.json`）和项目配置文件的 JSON 格式。如果解析失败，抛出 `ConfigParseError`，在 `init()` 的 catch 块中被捕获并展示一个 Ink 对话框（交互模式）或写入 stderr 后退出（非交互模式）：

```typescript
// file: src/entrypoints/init.ts:215-237（简化）
catch (error) {
  if (error instanceof ConfigParseError) {
    if (getIsNonInteractiveSession()) {
      process.stderr.write(
        `Configuration error in ${error.filePath}: ${error.message}\n`
      );
      gracefulShutdownSync(1);
      return;
    }
    // 交互模式：动态 import 避免在 init 阶段加载 React
    return import('../components/InvalidConfigDialog.js')
      .then(m => m.showInvalidConfigDialog({ error }));
  }
  throw error;
}
```

### 2.2 Safe vs Full 环境变量

settings.json 中的 `env` 字段允许配置环境变量（如 `ANTHROPIC_API_KEY`、`HTTP_PROXY`）。但在 trust dialog 完成之前，不能信任项目级 settings：

```typescript
// file: src/entrypoints/init.ts:72-83
// 在 trust dialog 之前只应用安全的环境变量
applySafeConfigEnvironmentVariables()

// NODE_EXTRA_CA_CERTS 必须在任何 TLS 连接之前设置
// Bun 通过 BoringSSL 在启动时缓存 TLS 证书存储
applyExtraCACertsFromConfig()
```

`applySafeConfigEnvironmentVariables()` 只应用来自用户级 settings 的变量。完整的 `applyConfigEnvironmentVariables()`（包括项目级 `LD_PRELOAD`、`PATH` 等危险变量）要等到 `showSetupScreens()` 中 trust dialog 通过后才调用（见 [1.3 节](./13-repl-launch.md)）。

> **设计洞察 -- Trust-Gated Environment Variables**
>
> Claude Code 面临一个独特的安全挑战：项目目录中的 `.claude/settings.json` 可能被恶意仓库的攻击者控制，其中的 `env` 字段能设置 `LD_PRELOAD`、`PATH` 等危险变量。解决方案是将环境变量应用分为两步：init() 中只应用用户级（safe）变量；trust dialog 之后才应用项目级（full）变量。这个分层在 `managedEnv.ts` 中实现，同一个函数 `applyConfigEnvironmentVariables()` 在不同时机被调用，行为由当时已加载的 settings source 决定。

## 3. 网络栈配置

网络配置是 init() 中最有序依赖的部分：mTLS -> Proxy -> Preconnect，每一步都依赖前一步的结果。

### 3.1 mTLS 配置

```typescript
// file: src/entrypoints/init.ts:135-141
const mtlsStart = Date.now()
configureGlobalMTLS()
logForDiagnosticsNoPII('info', 'init_mtls_configured', {
  duration_ms: Date.now() - mtlsStart,
})
```

`configureGlobalMTLS()` 从环境变量 `CLAUDE_CODE_CLIENT_CERT` 和 `CLAUDE_CODE_CLIENT_KEY` 读取客户端证书，配置到全局 HTTPS agent。

### 3.2 Proxy 配置

```typescript
// file: src/entrypoints/init.ts:144-150
const proxyStart = Date.now()
configureGlobalAgents()
logForDiagnosticsNoPII('info', 'init_proxy_configured', {
  duration_ms: Date.now() - proxyStart,
})
```

`configureGlobalAgents()` 处理 `HTTP_PROXY`、`HTTPS_PROXY`、`NO_PROXY` 环境变量，以及 mTLS 证书注入到代理连接中。

### 3.3 API 预连接

```typescript
// file: src/entrypoints/init.ts:158-159
// TCP+TLS 握手 (~100-200ms) 与 action handler 的 ~100ms 工作重叠
// 在 CA 证书 + 代理配置之后，确保使用正确的传输层
preconnectAnthropicApi()
```

`preconnectAnthropicApi()` 向 Anthropic API 端点发起一个 TCP+TLS 连接但不发送请求，让后续的 API 调用复用已建立的连接。这个函数是 fire-and-forget 的，对于 proxy/mTLS/unix socket/云提供商等场景会跳过（因为 SDK 的 dispatcher 不会复用全局池）。

### 3.4 CCR Upstream Proxy（条件加载）

对于 Claude Code Remote (CCR) 环境，init() 还会启动一个本地 CONNECT relay：

```typescript
// file: src/entrypoints/init.ts:167-183（简化）
if (isEnvTruthy(process.env.CLAUDE_CODE_REMOTE)) {
  const { initUpstreamProxy, getUpstreamProxyEnv } = await import(
    '../upstreamproxy/upstreamproxy.js'
  )
  const { registerUpstreamProxyEnvFn } = await import(
    '../utils/subprocessEnv.js'
  )
  registerUpstreamProxyEnvFn(getUpstreamProxyEnv)
  await initUpstreamProxy()
}
```

这段代码使用动态 import 避免非 CCR 场景的模块加载开销。

## 4. 异步 Fire-and-Forget 任务

init() 中有多个 `void` 前缀的 Promise 调用，它们不会阻塞初始化完成：

| 任务 | 目的 | 位置 |
|------|------|------|
| `initialize1PEventLogging()` | 初始化第一方事件日志（OpenTelemetry） | init.ts:94-105 |
| `populateOAuthAccountInfoIfNeeded()` | 补充 OAuth 账户信息缓存 | init.ts:110 |
| `initJetBrainsDetection()` | 检测 JetBrains IDE 环境 | init.ts:114 |
| `detectCurrentRepository()` | 检测 GitHub 仓库（用于 PR 链接） | init.ts:118 |

> **设计洞察 -- Memoized Init 与幂等性**
>
> `init` 使用 `lodash/memoize` 包裹，这意味着多次调用返回同一个 Promise。这在 Agent SDK 场景中很重要：SDK 可能从不同入口点触发初始化，memoize 保证只执行一次。但 memoize 的 catch 行为需要注意 -- 如果第一次调用中的某个 await 失败但被内部 catch 处理了（如 ConfigParseError 展示对话框），memoize 缓存的是那个已 resolve 的 Promise，后续调用不会重试。`doInitializeTelemetry()` 对此做了防御：它用独立的 `telemetryInitialized` flag 而不是 memoize，以便失败时可以重试。

## 5. 遥测初始化（Post-Trust）

遥测初始化被有意延迟到 trust dialog 之后。`initializeTelemetryAfterTrust()` 在 `showSetupScreens()` 中通过 `setImmediate()` 调用，确保 OpenTelemetry 的 ~400KB 动态 import 不阻塞首次渲染：

```typescript
// file: src/entrypoints/init.ts:247-286（简化）
export function initializeTelemetryAfterTrust(): void {
  if (isEligibleForRemoteManagedSettings()) {
    // 等待远程 settings 加载完成后，重新应用 env vars 再初始化遥测
    void waitForRemoteManagedSettingsToLoad()
      .then(async () => {
        applyConfigEnvironmentVariables()
        await doInitializeTelemetry()
      })
  } else {
    void doInitializeTelemetry()
  }
}

async function doInitializeTelemetry(): Promise<void> {
  if (telemetryInitialized) return
  telemetryInitialized = true
  try {
    await setMeterState()
  } catch (error) {
    telemetryInitialized = false  // 失败时允许重试
    throw error
  }
}

async function setMeterState(): Promise<void> {
  // 延迟加载 ~400KB 的 OpenTelemetry + protobuf
  const { initializeTelemetry } = await import(
    '../utils/telemetry/instrumentation.js'
  )
  const meter = await initializeTelemetry()
  if (meter) {
    setMeter(meter, createAttributedCounter)
    getSessionCounter()?.add(1)
  }
}
```

对于远程托管 settings 的企业用户，遥测初始化要等待远程配置加载完成（通常几百毫秒），因为远程配置可能包含 OTLP 端点地址。

## 6. preAction Hook 中的后续步骤

`init()` 返回后，preAction hook 继续执行：

```typescript
// file: src/main.tsx:928-966（简化）
// 1. 挂载日志 sink（子命令 action 也能使用 logEvent）
const { initSinks } = await import('./utils/sinks.js');
initSinks();

// 2. 处理 --plugin-dir
const pluginDir = thisCommand.getOptionValue('pluginDir');
if (Array.isArray(pluginDir) && pluginDir.length > 0) {
  setInlinePlugins(pluginDir);
  clearPluginCache('preAction: --plugin-dir inline plugins');
}

// 3. 运行同步迁移（版本号驱动，仅在版本变化时执行）
runMigrations();

// 4. 企业远程配置（非阻塞，fail-open）
void loadRemoteManagedSettings();
void loadPolicyLimits();

// 5. 用户设置上传（条件编译）
if (feature('UPLOAD_USER_SETTINGS')) {
  void import('./services/settingsSync/index.js')
    .then(m => m.uploadUserSettingsInBackground());
}
```

## 7. GrowthBook Feature Flag 初始化

GrowthBook 的初始化在启动流程中有两个时机：

1. **首次初始化**（init 之前或期间）：由 `hasGrowthBookEnvOverride` 或首次 feature flag 检查触发。此时可能没有 auth headers（trust dialog 未完成）。
2. **Trust 后重初始化**：在 `showSetupScreens()` 中 trust dialog 完成后，`resetGrowthBook()` + `initializeGrowthBook()` 用新的 auth headers 重建客户端。

```typescript
// file: src/services/analytics/growthbook.ts:622-664（简化）
export const initializeGrowthBook = memoize(async () => {
  let clientWrapper = getGrowthBookClient()
  if (!clientWrapper) return null

  // 如果 trust 已建立但初次创建时没有 auth，重建客户端
  if (!clientCreatedWithAuth) {
    const hasTrust = checkHasTrustDialogAccepted()
                  || getSessionTrustAccepted()
                  || getIsNonInteractiveSession()
    if (hasTrust) {
      const currentAuth = getAuthHeaders()
      if (!currentAuth.error) {
        resetGrowthBook()
        clientWrapper = getGrowthBookClient()
        if (!clientWrapper) return null
      }
    }
  }

  await clientWrapper.initialized
  setupPeriodicGrowthBookRefresh()
  return clientWrapper.client
})
```

GrowthBook 的 `initializeGrowthBook` 也使用 `memoize`，但 `resetGrowthBook()` 会清除 memoize 缓存，允许重新初始化。

## 完整初始化时序摘要

| 阶段 | 时机 | 阻塞? | 关键操作 |
|------|------|-------|----------|
| MDM prefetch | module load | 否 | plutil/reg query 子进程 |
| Keychain prefetch | module load | 否 | macOS keychain spawn |
| eager settings | main() | 是 | --settings / --setting-sources 解析 |
| MDM/Keychain await | preAction | 是 | 等待 module-level 子进程（几乎零成本） |
| init() | preAction | 是 | 配置验证、CA certs、mTLS、proxy |
| API preconnect | init() 内 | 否 | TCP+TLS 握手（fire-and-forget） |
| sinks + migrations | preAction | 是 | 日志挂载、配置迁移 |
| remote settings | preAction | 否 | 企业远程配置（fire-and-forget） |
| GrowthBook (1st) | 首次 gate 检查 | 条件 | 无 auth headers 的 feature flag |
| trust dialog | showSetupScreens | 是 | 用户交互 |
| full env vars | post-trust | 是 | 含项目级危险变量 |
| GrowthBook (2nd) | post-trust | 否 | 带 auth 的 feature flag 重建 |
| telemetry | post-trust (setImmediate) | 否 | OpenTelemetry ~400KB 动态加载 |

---

> 下一节：[1.3 REPL 启动与 React/Ink 渲染器初始化](./13-repl-launch.md) |
> 返回：[章节目录](./README.md) |
> 总览：[架构总览](../c00-overview/)
