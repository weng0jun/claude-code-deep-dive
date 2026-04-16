# 1.3 REPL 启动与 React/Ink 渲染器初始化

## 涉及的文件

| 文件路径 | 职责 | 行数 |
|----------|------|------|
| `src/main.tsx` | action handler：工具/命令加载、setup()、创建 Ink root、showSetupScreens、launchRepl | 4,683 |
| `src/setup.ts` | session 级设置：cwd、worktree、hooks snapshot、UDS messaging | 477 |
| `src/interactiveHelpers.tsx` | getRenderContext、showSetupScreens（Onboarding/Trust/API Key）、renderAndRun | 365 |
| `src/ink.ts` | Ink 渲染器封装：createRoot + ThemeProvider 注入 | 85 |
| `src/replLauncher.tsx` | 延迟加载 App + REPL 并渲染（22 行胶水代码） | 22 |
| `src/components/App.tsx` | 顶层 Provider 嵌套：FpsMetrics + Stats + AppState | 55 |
| `src/screens/REPL.tsx` | 交互式 REPL 屏幕（prompt input、消息列表、查询循环） | 5,005 |
| `src/state/AppStateStore.ts` | AppState 类型定义与默认值 | - |
| `src/utils/fpsTracker.ts` | FPS 指标收集器 | - |
| `src/context/stats.ts` | StatsStore 创建与 Provider | - |

## 总览

从 preAction hook 完成到用户看到 REPL 输入框，代码经历了三个阶段：

1. **Action Handler 前半段** -- 工具注册、命令加载、setup()、MCP 配置解析
2. **Setup Screens** -- Ink root 创建、Onboarding、Trust Dialog、权限确认等一系列对话框
3. **REPL Launch** -- 延迟加载 App + REPL 组件、渲染、启动 deferred prefetches

本节重点覆盖阶段 2 和 3。阶段 1 中与 CLI 相关的内容已在 [1.1 节](./11-cli-parsing.md) 覆盖。

## 1. Action Handler：从 init() 到 Ink Root

Commander.js 的 `.action()` 回调（第 1007 行起）是一个超过 2,800 行的 async 函数。在 preAction hook 完成 init() 之后，action handler 执行以下关键步骤：

### 1.1 工具与命令加载

```typescript
// file: src/main.tsx:1868-1878（简化）
// 工具加载（受 permission context 和 feature gate 过滤）
let tools = getTools(toolPermissionContext);

// Coordinator 模式工具过滤（headless 路径）
if (feature('COORDINATOR_MODE')
    && isEnvTruthy(process.env.CLAUDE_CODE_COORDINATOR_MODE)) {
  const { applyCoordinatorToolFilter } = await import('./utils/toolPool.js');
  tools = applyCoordinatorToolFilter(tools);
}
```

### 1.2 setup() 调用（并行化）

`setup()` 负责 session 级别的初始化。它与命令/代理定义加载并行执行：

```typescript
// file: src/main.tsx:1918-1935（简化）
// 注册内置 plugins 和 skills（纯内存操作，<1ms）
initBuiltinPlugins();
initBundledSkills();

// 并行启动 setup() 和文件系统读取
const setupPromise = setup(preSetupCwd, permissionMode, ...);
const commandsPromise = worktreeEnabled ? null : getCommands(preSetupCwd);
const agentDefsPromise = worktreeEnabled ? null : getAgentDefinitionsWithOverrides(preSetupCwd);

// 抑制瞬态 unhandledRejection
commandsPromise?.catch(() => {});
agentDefsPromise?.catch(() => {});

await setupPromise; // ~28ms（主要是 UDS socket bind ~20ms）
```

`setup()` 内部的关键操作：

1. 设置 cwd（`setCwd(cwd)`）
2. 捕获 hooks 配置快照（`captureHooksConfigSnapshot()`）
3. 初始化 FileChanged hook watcher
4. 处理 worktree 创建（如果 `--worktree` 启用）
5. 启动 UDS messaging server（如果 feature gate 通过）
6. 捕获 teammate mode snapshot（如果 agent swarms 启用）

### 1.3 MCP 配置解析（并行化）

MCP 配置的文件 I/O 在 setup() 之前就已启动，与 trust dialog 工作重叠：

```typescript
// file: src/main.tsx:1804-1814（简化）
const mcpConfigStart = Date.now();
const mcpConfigPromise = strictMcpConfig || isBareMode()
  ? Promise.resolve({ servers: {} })
  : getClaudeCodeMcpConfigs(dynamicMcpConfig);
```

实际的 MCP server 连接（`prefetchAllMcpResources`）被延迟到 trust dialog 之后，因为连接 MCP server 涉及代码执行。

## 2. Ink Root 创建与 Setup Screens

### 2.1 getRenderContext()

在创建 Ink root 之前，action handler 调用 `getRenderContext()` 获取渲染配置：

```typescript
// file: src/interactiveHelpers.tsx:299-365（简化）
export function getRenderContext(exitOnCtrlC: boolean) {
  const baseOptions = getBaseRenderOptions(exitOnCtrlC);
  const fpsTracker = new FpsTracker();
  const stats = createStatsStore();
  setStatsStore(stats);

  return {
    getFpsMetrics: () => fpsTracker.getMetrics(),
    stats,
    renderOptions: {
      ...baseOptions,
      onFrame: event => {
        fpsTracker.record(event.durationMs);
        stats.observe('frame_duration_ms', event.durationMs);
        // flicker 检测（对支持 synchronized output 的终端跳过）
        if (!isSynchronizedOutputSupported()) {
          for (const flicker of event.flickers) { /* ... */ }
        }
      },
    },
  };
}
```

`FpsTracker` 在每帧回调中记录渲染耗时，`StatsStore` 用于收集运行时指标。两者都通过 React Context 注入到组件树中。

### 2.2 createRoot()

```typescript
// file: src/main.tsx:2226-2229
const { createRoot } = await import('./ink.js');
root = await createRoot(ctx.renderOptions);
```

`ink.ts` 中的 `createRoot` 封装了 Ink 原生的 `createRoot`，并注入 `ThemeProvider`：

```typescript
// file: src/ink.ts:25-31
export async function createRoot(options?: RenderOptions): Promise<Root> {
  const root = await inkCreateRoot(options)
  return {
    ...root,
    render: node => root.render(withTheme(node)),
  }
}

function withTheme(node: ReactNode): ReactNode {
  return createElement(ThemeProvider, null, node)
}
```

每次 `root.render()` 都会自动包裹 `ThemeProvider`，确保 `ThemedBox`/`ThemedText` 在任何渲染路径下都能工作。

> **设计洞察 -- Root-Level Theme 注入**
>
> Ink 本身不关心主题。Claude Code 的方案是在 root 层拦截 `render` 方法，自动注入 `ThemeProvider`。这避免了每个 `showDialog` / `showSetupDialog` 调用都要手动添加 Provider。但这意味着 Ink 的组件树始终多一层 `ThemeProvider` -- 这是一个有意的权衡：统一性优先于零开销。

### 2.3 showSetupScreens()

`showSetupScreens()` 是一组串行对话框的流水线。每个对话框都通过 `showSetupDialog` 渲染（自动包裹 `AppStateProvider` + `KeybindingSetup`）：

```mermaid
flowchart TD
    START["showSetupScreens()"] --> CHK_TEST{"测试/demo 模式?"}
    CHK_TEST -->|是| SKIP["return false"]
    CHK_TEST -->|否| CHK_OB{"首次使用?<br/>(!config.theme || !hasCompletedOnboarding)"}

    CHK_OB -->|是| OB["Onboarding Dialog<br/>主题选择 + 欢迎"]
    CHK_OB -->|否| TRUST_CHECK

    OB --> TRUST_CHECK{"已信任当前目录?<br/>checkHasTrustDialogAccepted()"}
    TRUST_CHECK -->|是| POST_TRUST["跳过 Trust Dialog"]
    TRUST_CHECK -->|否| TRUST["Trust Dialog<br/>工作区信任确认"]

    TRUST --> POST_TRUST
    POST_TRUST --> SET_TRUST["setSessionTrustAccepted(true)"]
    SET_TRUST --> RESET_GB["resetGrowthBook()<br/>+ initializeGrowthBook()"]
    RESET_GB --> SYS_CTX["void getSystemContext()<br/>（trust 后才安全执行 git）"]
    SYS_CTX --> MCP_APPROVAL["handleMcpjsonServerApprovals()"]
    MCP_APPROVAL --> CLAUDE_MD["检查 CLAUDE.md 外部 includes"]

    CLAUDE_MD --> APPLY_ENV["applyConfigEnvironmentVariables()<br/>（完整版，含项目级）"]
    APPLY_ENV --> TEL["setImmediate(() =><br/>initializeTelemetryAfterTrust())"]

    TEL --> GROVE{"isQualifiedForGrove()?"}
    GROVE -->|是| GROVE_DLG["Grove Policy Dialog"]
    GROVE -->|否| API_KEY

    GROVE_DLG --> API_KEY{"自定义 API Key?"}
    API_KEY -->|新 key| APPROVE["ApproveApiKey Dialog"]
    API_KEY -->|否| BYPASS

    APPROVE --> BYPASS{"bypass/allow-skip?"}
    BYPASS -->|是| BYPASS_DLG["BypassPermissionsMode Dialog"]
    BYPASS -->|否| AUTO_MODE

    BYPASS_DLG --> AUTO_MODE{"auto 模式 + 未 opt-in?"}
    AUTO_MODE -->|是| AUTO_DLG["AutoModeOptIn Dialog"]
    AUTO_MODE -->|否| CHROME

    AUTO_DLG --> CHROME{"Claude in Chrome 首次?"}
    CHROME -->|是| CHROME_DLG["ClaudeInChrome Onboarding"]
    CHROME -->|否| DONE

    CHROME_DLG --> DONE["return onboardingShown"]
```

关键的安全边界在 `POST_TRUST` 之后：此时 `applyConfigEnvironmentVariables()` 才会应用完整的环境变量（包含项目级 `PATH`、`LD_PRELOAD` 等）。

### 2.4 Trust 后的并行初始化

trust dialog 通过后，action handler 启动一批并行的后台任务：

```typescript
// file: src/main.tsx:2338-2378（简化）
// 配额检查、fast mode、passes eligibility、bootstrap data -- 并行
checkQuotaStatus().catch(error => logError(error));
void fetchBootstrapData();
void prefetchPassesEligibility();
void prefetchFastModeStatus();

// MCP 资源预取（本地 + Claude.ai）
const localMcpPromise = prefetchAllMcpResources(regularMcpConfigs);
const claudeaiMcpPromise = claudeaiConfigPromise
  .then(configs => prefetchAllMcpResources(configs));
```

## 3. launchRepl()：延迟加载与渲染

经过所有 setup screens 和配置解析后，代码最终到达 REPL 启动。这是启动流程的最后一步。

### 3.1 replLauncher.tsx

`replLauncher.tsx` 是一个只有 22 行的胶水文件，但它的设计意图很明确 -- **延迟加载 App 和 REPL 组件**：

```typescript
// file: src/replLauncher.tsx:12-22
export async function launchRepl(
  root: Root,
  appProps: AppWrapperProps,
  replProps: REPLProps,
  renderAndRun: (root: Root, element: React.ReactNode) => Promise<void>,
): Promise<void> {
  // 延迟 import -- App.tsx 和 REPL.tsx 只在真正需要时加载
  const { App } = await import('./components/App.js');
  const { REPL } = await import('./screens/REPL.js');

  await renderAndRun(root,
    <App {...appProps}>
      <REPL {...replProps} />
    </App>
  );
}
```

`App.tsx` 和 `REPL.tsx` 通过动态 import 加载。`REPL.tsx` 是一个 5,005 行的巨型组件，包含 ~80 个 import 和大量 hooks -- 延迟加载避免了在子命令（`claude mcp serve`）或非交互模式（`claude -p`）中白白解析这些代码。

### 3.2 renderAndRun()

`renderAndRun()` 是 `launchRepl` 的最后一个参数，定义在 `interactiveHelpers.tsx` 中：

```typescript
// file: src/interactiveHelpers.tsx:98-103
export async function renderAndRun(
  root: Root,
  element: React.ReactNode,
): Promise<void> {
  root.render(element);
  startDeferredPrefetches();
  await root.waitUntilExit();
  await gracefulShutdown(0);
}
```

三个步骤：

1. **`root.render(element)`** -- 将 React 元素树挂载到 Ink root（首次渲染）
2. **`startDeferredPrefetches()`** -- 启动所有延迟的后台工作
3. **`root.waitUntilExit()`** -- 阻塞等待 Ink 卸载（用户退出 REPL）

### 3.3 React 组件树结构

渲染后的组件嵌套关系：

```
ThemeProvider           -- ink.ts createRoot 自动注入
  FpsMetricsProvider    -- App.tsx
    StatsProvider       -- App.tsx
      AppStateProvider  -- App.tsx (with onChangeAppState callback)
        REPL            -- screens/REPL.tsx (5,005 行)
```

> **设计洞察 -- Callback-Driven State Sync**
>
> `AppStateProvider` 接受一个 `onChangeAppState` 回调，在每次 state 变化时被调用。这个回调定义在 `state/onChangeAppState.ts` 中，负责将 React 树内的状态变化同步到树外的 bootstrap/state.ts 全局状态。这是一个双向桥接：React 组件通过 Provider 读取状态，通过 dispatch 修改状态，`onChangeAppState` 回调将变化反向传播到进程级全局状态。这个模式避免了 REPL.tsx 的 5,005 行代码直接依赖 bootstrap/state.ts 的 setter 函数。

## 4. Deferred Prefetches：首次渲染后的后台工作

`startDeferredPrefetches()` 在首次渲染完成后运行。它启动的所有工作都不影响 REPL 的首屏显示，而是利用"用户正在打字"的时间窗口预热缓存：

```typescript
// file: src/main.tsx:388-431（简化）
export function startDeferredPrefetches(): void {
  // 性能测量模式或 --bare 模式下跳过所有 prefetch
  if (isEnvTruthy(process.env.CLAUDE_CODE_EXIT_AFTER_FIRST_RENDER)
      || isBareMode()) {
    return;
  }

  // 进程级预取（在用户发送第一条消息前完成）
  void initUser();
  void getUserContext();
  prefetchSystemContextIfSafe();       // git status/log（需 trust）
  void getRelevantTips();
  void countFilesRoundedRg(getCwd(), AbortSignal.timeout(3000), []);

  // 云提供商凭证预取（条件性）
  if (isEnvTruthy(process.env.CLAUDE_CODE_USE_BEDROCK)) {
    void prefetchAwsCredentialsAndBedRockInfoIfSafe();
  }
  if (isEnvTruthy(process.env.CLAUDE_CODE_USE_VERTEX)) {
    void prefetchGcpCredentialsIfSafe();
  }

  // 分析与 feature flag
  void initializeAnalyticsGates();
  void prefetchOfficialMcpUrls();
  void refreshModelCapabilities();

  // 文件变更检测器（从 init() 延迟到此处以解除首渲染阻塞）
  void settingsChangeDetector.initialize();
  void skillChangeDetector.initialize();
}
```

`prefetchSystemContextIfSafe()` 有一个重要的安全检查：在交互模式下，只有当 trust dialog 已被接受时才预取 git 信息（因为 git hooks 可能执行任意代码）：

```typescript
// file: src/main.tsx:360-380
function prefetchSystemContextIfSafe(): void {
  if (getIsNonInteractiveSession()) {
    // -p 模式：trust 是隐含的
    void getSystemContext();
    return;
  }
  if (checkHasTrustDialogAccepted()) {
    void getSystemContext();
  }
  // 否则不预取 -- 等待 trust 建立后再执行
}
```

## 5. 多路径 REPL 启动

action handler 根据不同的会话模式调用 `launchRepl` 的不同变体。整个 action handler 的后半部分（约 1,500 行）是一个大的 if-else 链：

| 条件 | 模式 | launchRepl 位置 |
|------|------|-----------------|
| `options.continue` | 继续上一次对话 | main.tsx:3134 |
| `_pendingConnect?.url` | Direct Connect（远程服务器） | main.tsx:3176 |
| `_pendingSSH?.host` | SSH Remote | main.tsx:3242 |
| `_pendingAssistantChat` | Assistant 模式 | main.tsx:3338 |
| `options.resume` | 恢复指定会话 | main.tsx:3487 |
| `options.fromPr` | PR 关联会话 | main.tsx:3733 |
| else（默认） | 新建交互式会话 | main.tsx:3798 |

默认路径（新建会话）的调用最简洁：

```typescript
// file: src/main.tsx:3798-3807（简化）
await launchRepl(root, {
  getFpsMetrics,
  stats,
  initialState
}, {
  ...sessionConfig,
  initialMessages,          // hook 消息 + deep link banner
  pendingHookMessages       // 未完成的 SessionStart hooks（REPL 内异步注入）
}, renderAndRun);
```

`pendingHookMessages` 是一个 Promise，REPL 可以在首屏渲染后 await 它。这让用户在 hooks 执行期间就能看到 UI，而不是对着空白屏幕等待 ~500ms。

## 完整启动时序

```mermaid
flowchart TD
    subgraph "Phase 1: Action Handler 前半段"
        A1["action() 回调开始"] --> A2["工具加载<br/>getTools(permissionContext)"]
        A2 --> A3["setup() + getCommands() 并行"]
        A3 --> A4["MCP 配置解析<br/>（已在前面启动，此处等待结果）"]
    end

    subgraph "Phase 2: Setup Screens"
        A4 --> B1["getRenderContext()<br/>FpsTracker + StatsStore"]
        B1 --> B2["createRoot(renderOptions)<br/>Ink root + ThemeProvider"]
        B2 --> B3["logEvent('tengu_timer', startup)"]
        B3 --> B4["showSetupScreens()<br/>Onboarding / Trust / API Key / ..."]
        B4 --> B5["post-trust 并行初始化<br/>quota / bootstrap / MCP prefetch"]
    end

    subgraph "Phase 3: REPL Launch"
        B5 --> C1["launchRepl()"]
        C1 --> C2["await import App + REPL<br/>（延迟加载 ~5000 行）"]
        C2 --> C3["root.render(<br/>App > REPL<br/>)"]
        C3 --> C4["startDeferredPrefetches()<br/>git / user / tips / files / ..."]
        C4 --> C5["await root.waitUntilExit()"]
        C5 --> C6["gracefulShutdown(0)"]
    end

    style A1 fill:#e1f5fe
    style B4 fill:#fff3e0
    style C3 fill:#e8f5e9
```

## Startup Profiler 检查点

整个启动流程中散布着 `profileCheckpoint()` 调用。Startup profiler 将这些点记录为 performance marks，在 `CLAUDE_CODE_PROFILE_STARTUP=1` 时输出详细报告。关键检查点：

| 检查点名称 | 位置 | 含义 |
|------------|------|------|
| `cli_entry` | profiler 初始化 | 进程入口 |
| `main_tsx_entry` | main.tsx:12 | main.tsx 模块求值开始 |
| `main_tsx_imports_loaded` | main.tsx:209 | 所有 import 完成 |
| `main_function_start` | main.tsx:586 | main() 函数开始 |
| `preAction_start` | main.tsx:908 | Commander preAction hook |
| `preAction_after_init` | main.tsx:917 | init() 完成 |
| `action_handler_start` | main.tsx:1007 | action handler 开始 |
| `action_tools_loaded` | main.tsx:1878 | getTools() 完成 |
| `action_after_setup` | main.tsx:1936 | setup() 完成 |
| `action_mcp_configs_loaded` | main.tsx:2402 | MCP 配置解析完成 |
| `action_after_hooks` | main.tsx:3766 | SessionStart hooks 完成 |

Statsig 采样（0.5% 外部用户，100% 内部用户）会自动将以下四个阶段的耗时上报：

```typescript
// file: src/utils/startupProfiler.ts:49-54
const PHASE_DEFINITIONS = {
  import_time: ['cli_entry', 'main_tsx_imports_loaded'],
  init_time: ['init_function_start', 'init_function_end'],
  settings_time: ['eagerLoadSettings_start', 'eagerLoadSettings_end'],
  total_time: ['cli_entry', 'main_after_run'],
}
```

---

> 返回：[章节目录](./README.md) |
> 下一章：[c02 -- 查询引擎与对话循环](../c02-query-engine/) |
> 总览：[架构总览](../c00-overview/)
