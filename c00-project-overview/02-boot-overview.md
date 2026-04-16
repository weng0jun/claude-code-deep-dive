# 0.2 启动流程概览 -- Boot Sequence Overview

> Claude Code 的启动流程通过并行预取和延迟加载优化，将多个初始化步骤重叠执行，目标是最短时间内呈现 REPL 界面。

## 涉及的文件

| 文件（完整路径） | 职责 | 规模 |
|------------------|------|------|
| `src/main.tsx` | CLI 入口，Commander.js 解析，React/Ink 渲染启动 | 4,683 行 |
| `src/entrypoints/init.ts` | 核心初始化逻辑（配置验证、环境变量、TLS、遥测） | ~400 行 |
| `src/bootstrap/state.ts` | 全局启动状态（Session ID、CWD、Agent 类型） | ~200 行 |
| `src/replLauncher.tsx` | REPL 启动器，连接 React/Ink 渲染器 | ~100 行 |
| `src/utils/startupProfiler.ts` | 启动性能打点 | ~50 行 |

## 启动流程

```mermaid
sequenceDiagram
    participant User as 用户
    participant Main as main.tsx
    participant Prefetch as 并行预取
    participant Init as init.ts
    participant REPL as REPL.tsx

    User->>Main: claude [args]
    Note over Main: profileCheckpoint('main_tsx_entry')

    par 并行预取（side-effects at import time）
        Main->>Prefetch: startMdmRawRead()
        Note over Prefetch: MDM 设置（plutil/reg query 子进程）
        Main->>Prefetch: startKeychainPrefetch()
        Note over Prefetch: macOS Keychain 读取（OAuth + API Key）
    end

    Main->>Main: Commander.js 解析 CLI 参数
    Main->>Init: init()（memoized，只执行一次）

    Note over Init: 1. enableConfigs() 验证配置
    Note over Init: 2. applySafeConfigEnvironmentVariables()
    Note over Init: 3. applyExtraCACertsFromConfig()（TLS 证书）
    Note over Init: 4. setupGracefulShutdown()
    Note over Init: 5. 并行启动 GrowthBook / Policy / RemoteSettings

    Init-->>Main: 初始化完成

    Main->>REPL: launchRepl()
    Note over REPL: React/Ink 渲染器启动
    REPL-->>User: REPL 就绪，等待输入
```

## 关键优化策略

### 1. Import-Time Side Effects

启动时最耗时的操作是模块加载（约 135ms），Claude Code 在模块顶层触发 side-effect，让 MDM 和 Keychain 读取与后续 import 并行：

```typescript
// src/main.tsx:9-20（简化版）
import { profileCheckpoint } from './utils/startupProfiler.js'
profileCheckpoint('main_tsx_entry')     // ← 第一行就打点

import { startMdmRawRead } from './utils/settings/mdm/rawRead.js'
startMdmRawRead()                       // ← 启动 MDM 子进程，与后续 import 并行

import { startKeychainPrefetch } from './utils/secureStorage/keychainPrefetch.js'
startKeychainPrefetch()                 // ← 启动 Keychain 读取，约 65ms 开销被隐藏
```

### 2. Lazy Module Loading

重型模块（OpenTelemetry ~400KB、gRPC ~700KB、analytics）通过动态 `import()` 延迟到实际使用时加载：

```typescript
// src/entrypoints/init.ts:44-46
// initializeTelemetry is loaded lazily via import() in setMeterState() to defer
// ~400KB of OpenTelemetry + protobuf modules until telemetry is actually initialized.
// gRPC exporters (~700KB via @grpc/grpc-js) are further lazy-loaded within instrumentation.ts.
```

### 3. Memoized Init

`init()` 函数用 `memoize` 包装，确保无论被多少路径触发，只执行一次：

```typescript
// src/entrypoints/init.ts:57
export const init = memoize(async (): Promise<void> => {
  // ...所有初始化逻辑
})
```

> **设计洞察 -- 启动时间是 CLI 的命脉**：CLI 工具每次调用都要启动，不像 Web 应用只启动一次。Claude Code 通过三个策略优化：（1）import-time side effects 让 I/O 与模块加载重叠；（2）lazy import 推迟不紧急的重型模块；（3）memoize 防止重复初始化。这些策略的共同目标是让用户尽快看到 REPL 提示符。

> **设计洞察 -- TLS 必须在首次握手前配置**：`applyExtraCACertsFromConfig()` 的注释明确指出"Bun caches the TLS cert store at boot via BoringSSL, so this must happen before the first TLS handshake"。这种顺序敏感的初始化是启动流程复杂性的核心来源。

> **下一节**：[0.3 查询引擎概览](./03-query-engine-overview.md)
> 返回 [Chapter 0 目录](./README.md)
