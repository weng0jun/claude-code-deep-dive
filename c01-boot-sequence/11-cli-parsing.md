# 1.1 CLI 参数解析与 Commander.js 配置

## 涉及的文件

| 文件路径 | 职责 | 行数 |
|----------|------|------|
| `src/main.tsx` | CLI 入口；Commander 程序定义；action handler | 4,683 |
| `src/utils/cliArgs.ts` | eager flag 解析（在 Commander 之前运行） | 60 |
| `src/bootstrap/state.ts` | 进程级全局状态容器 | 1,758 |
| `src/utils/startupProfiler.ts` | 启动性能打点 | 194 |
| `src/utils/earlyInput.ts` | 非交互模式下的早期 stdin 捕获 | 191 |
| `src/utils/secureStorage/keychainPrefetch.ts` | macOS keychain OAuth/API-key 并行预读 | 116 |
| `src/utils/settings/mdm/rawRead.ts` | MDM 配置子进程预读（plutil/reg query） | 130 |

## 总览

Claude Code 的 CLI 入口是 `src/main.tsx`。从进程启动到 Commander.js 的 `.action()` 回调被执行，代码经历了三个阶段：

1. **Module-level Side Effects** -- 在所有 import 语句求值之前发起并行子进程
2. **`main()` 函数** -- 进程安全设置、argv 重写、交互性判定
3. **`run()` 函数** -- Commander.js 程序构建、preAction hook、option/subcommand 注册

这三个阶段共同完成了 CLI 参数解析的全部工作，其中最精妙的设计在于"在 import 时就开始做事"。

## 1. Module-Level Side Effects：import 时的并行预取

`main.tsx` 的前 20 行是整个启动流程中最有性能意识的代码。它利用 ES module 的求值顺序保证，在 import 链的最前面启动三个并行子进程：

```typescript
// file: src/main.tsx:1-20
// 第一个 checkpoint -- 标记进入点
import { profileCheckpoint } from './utils/startupProfiler.js';
profileCheckpoint('main_tsx_entry');

// 第二个 side effect -- 启动 MDM 子进程（plutil/reg query）
import { startMdmRawRead } from './utils/settings/mdm/rawRead.js';
startMdmRawRead();

// 第三个 side effect -- 启动 macOS keychain 读取
import { startKeychainPrefetch } from './utils/secureStorage/keychainPrefetch.js';
startKeychainPrefetch();
```

此后是正常的 import 声明块（约 200 行），加载 Commander.js、chalk、React 等依赖。文件头注释明确说明：

> 这些 side-effect 必须在所有其他 import 之前运行：MDM 子进程在剩余 ~135ms 的 import 期间并行执行；keychain prefetch 将两次 macOS keychain 读取并行化（否则在 `applySafeConfigEnvironmentVariables()` 中串行执行，每次启动多花 ~65ms）。

在所有 import 完成后，第 209 行打下 checkpoint：

```typescript
// file: src/main.tsx:209
profileCheckpoint('main_tsx_imports_loaded');
```

> **设计洞察 -- Parallel Prefetch at Import Time**
>
> 传统做法是在 `main()` 函数中显式启动子进程。Claude Code 选择在 module evaluation 阶段就启动，利用了 ES module 求值的确定性顺序。这让子进程在剩余 ~135ms 的 import 链期间"免费"执行。代价是每个 side effect 都需要 `eslint-disable custom-rules/no-top-level-side-effects` 注释，表明团队有自定义 lint 规则禁止此类做法 -- 这里是有意为之的例外。

## 2. main() 函数：进程安全与 argv 重写

`main()` 函数（第 585 行起）在 Commander.js 之前运行，负责进程级的安全设置和 argv 预处理。

### 2.1 安全初始化

```typescript
// file: src/main.tsx:590-591
// 防止 Windows 从当前目录执行命令（PATH 劫持攻击）
process.env.NoDefaultCurrentDirectoryInExePath = '1';
```

紧接着注册 warning handler 和信号处理器：

```typescript
// file: src/main.tsx:593-606
initializeWarningHandler();
process.on('exit', () => { resetCursor(); });
process.on('SIGINT', () => {
  // print 模式有自己的 SIGINT handler（abort 查询 + gracefulShutdown）
  if (process.argv.includes('-p') || process.argv.includes('--print')) {
    return;
  }
  process.exit(0);
});
```

### 2.2 反调试检查

第 266 行有一个反调试门卫（仅限 external build）：

```typescript
// file: src/main.tsx:266-271
if ("external" !== 'ant' && isBeingDebugged()) {
  process.exit(1);
}
```

`isBeingDebugged()` 检查 `--inspect` / `--debug` 参数、`NODE_OPTIONS` 环境变量、以及 Node.js inspector API。编译时常量 `"external"` 通过 `bun:bundle` 的 DCE 机制，在 ant（内部）构建中直接消除这段代码。

### 2.3 argv 重写：子命令消歧

`main()` 中最复杂的部分是处理 `cc://`（Direct Connect）、`claude assistant`、`claude ssh` 等子命令。这些命令需要完整的交互式 TUI，因此不能作为 Commander.js 的子命令处理。解决方案是 **argv 重写**：

```typescript
// file: src/main.tsx:612-642（简化）
if (feature('DIRECT_CONNECT')) {
  const ccIdx = rawCliArgs.findIndex(a =>
    a.startsWith('cc://') || a.startsWith('cc+unix://'));
  if (ccIdx !== -1 && _pendingConnect) {
    const parsed = parseConnectUrl(rawCliArgs[ccIdx]!);
    // 交互模式：剥离 cc:// URL，设置 _pendingConnect 状态
    _pendingConnect.url = parsed.serverUrl;
    _pendingConnect.authToken = parsed.authToken;
    // 重写 argv，让默认 action handler 接管
    process.argv = [process.argv[0]!, process.argv[1]!, ...stripped];
  }
}
```

`_pendingConnect`、`_pendingSSH`、`_pendingAssistantChat` 是模块级的可变状态对象，由 feature gate 在编译时决定是否分配。argv 重写后，Commander.js 的默认 action handler 检查这些对象来决定启动哪种 REPL 模式。

> **设计洞察 -- Feature Gate 与编译期消除**
>
> `feature('DIRECT_CONNECT')` 调用在构建时被 `bun:bundle` 替换为 `true` 或 `false` 字面量。当结果为 `false` 时，整个 if 块及其闭包引用的 `_pendingConnect` 对象都会被 DCE（Dead Code Elimination）移除。这意味着 external 用户的二进制文件中完全不包含 Direct Connect 的代码路径。同样的模式应用于 `_pendingSSH`（SSH Remote）和 `_pendingAssistantChat`（Kairos Assistant）。

### 2.4 交互性判定

在所有 argv 重写完成后，`main()` 确定本次会话是否为交互模式：

```typescript
// file: src/main.tsx:799-813
const cliArgs = process.argv.slice(2);
const hasPrintFlag = cliArgs.includes('-p') || cliArgs.includes('--print');
const hasInitOnlyFlag = cliArgs.includes('--init-only');
const hasSdkUrl = cliArgs.some(arg => arg.startsWith('--sdk-url'));
const isNonInteractive = hasPrintFlag || hasInitOnlyFlag
                       || hasSdkUrl || !process.stdout.isTTY;

setIsInteractive(!isNonInteractive);
```

这个判定发生在 Commander.js 解析之前，因为后续的 entrypoint 设置和 telemetry 初始化都依赖它。

### 2.5 Eager Settings 加载

最后，`main()` 调用 `eagerLoadSettings()` 解析 `--settings` 和 `--setting-sources` 标志：

```typescript
// file: src/main.tsx:502-516
function eagerLoadSettings(): void {
  profileCheckpoint('eagerLoadSettings_start');
  const settingsFile = eagerParseCliFlag('--settings');
  if (settingsFile) {
    loadSettingsFromFlag(settingsFile);
  }
  const settingSourcesArg = eagerParseCliFlag('--setting-sources');
  if (settingSourcesArg !== undefined) {
    loadSettingSourcesFromFlag(settingSourcesArg);
  }
  profileCheckpoint('eagerLoadSettings_end');
}
```

`eagerParseCliFlag` 不依赖 Commander.js，而是直接遍历 `process.argv` 寻找匹配的 flag。这是因为 settings 必须在 `init()` 之前加载，而 `init()` 在 Commander 的 `preAction` hook 中运行。

## 3. run() 函数：Commander.js 程序构建

`run()`（第 884 行）构建完整的 Commander.js 程序。

### 3.1 程序创建与 Help 配置

```typescript
// file: src/main.tsx:902
const program = new CommanderCommand()
  .configureHelp(createSortedHelpConfig())
  .enablePositionalOptions();
```

`createSortedHelpConfig()` 使用 `Object.assign` 注入了 `compareOptions` 回调，因为 `@commander-js/extra-typings` 的类型定义不包含它。Help 输出按 option 的 long name 字母排序。

### 3.2 preAction Hook：延迟初始化

Commander.js 的 `preAction` hook 是整个启动流程的关键枢纽。它确保 `init()` 只在实际执行命令时运行，不在 `--help` 输出时运行：

```typescript
// file: src/main.tsx:907-967（简化）
program.hook('preAction', async (thisCommand) => {
  // 1. 等待 module-level 预取完成（几乎零成本 -- 子进程在 import 期间已完成）
  await Promise.all([
    ensureMdmSettingsLoaded(),
    ensureKeychainPrefetchCompleted(),
  ]);

  // 2. 核心初始化
  await init();

  // 3. 设置进程标题
  process.title = 'claude';

  // 4. 挂载日志 sink
  const { initSinks } = await import('./utils/sinks.js');
  initSinks();

  // 5. 处理 --plugin-dir
  const pluginDir = thisCommand.getOptionValue('pluginDir');
  if (Array.isArray(pluginDir) && pluginDir.length > 0) {
    setInlinePlugins(pluginDir);
    clearPluginCache('preAction: --plugin-dir inline plugins');
  }

  // 6. 运行同步迁移
  runMigrations();

  // 7. 启动远程配置加载（非阻塞）
  void loadRemoteManagedSettings();
  void loadPolicyLimits();
});
```

### 3.3 Option 注册

默认命令（即无子命令调用时的 `claude` 本身）注册了约 60 个 option。按功能分为几组：

| 组别 | 代表性 Option | 说明 |
|------|--------------|------|
| 输出控制 | `-p/--print`, `--output-format`, `--json-schema` | 非交互模式与结构化输出 |
| 权限 | `--dangerously-skip-permissions`, `--permission-mode` | 沙箱与权限模式 |
| 模型 | `--model`, `--effort`, `--thinking`, `--fallback-model` | 模型选择与推理配置 |
| 会话 | `-c/--continue`, `-r/--resume`, `--session-id`, `-n/--name` | 会话恢复与标识 |
| MCP | `--mcp-config`, `--strict-mcp-config` | MCP 服务器配置 |
| 工具 | `--allowed-tools`, `--disallowed-tools`, `--tools` | 工具过滤 |
| 扩展 | `--settings`, `--add-dir`, `--plugin-dir`, `--agents` | 配置与插件 |
| Feature-gated | `--worktree`, `--proactive`, `--brief`, `--channels` | 编译时条件包含 |

许多 option 使用 `.addOption(new Option(...).hideHelp())` 来对用户隐藏，但仍可通过 CLI 传入。Feature-gated option 只在对应 feature flag 为 true 的构建中注册：

```typescript
// file: src/main.tsx:3832-3834
if (feature('PROACTIVE') || feature('KAIROS')) {
  program.addOption(new Option('--proactive', 'Start in proactive autonomous mode'));
}
```

### 3.4 子命令注册

子命令（`mcp`, `plugin`, `auth`, `doctor` 等）在 `program` 对象上注册，继承 preAction hook。子命令的 action handler 独立于默认命令的巨型 action handler。

## 整体流程图

```mermaid
flowchart TD
    A["进程启动"] --> B["Module Evaluation<br/>profileCheckpoint('main_tsx_entry')"]
    B --> C["startMdmRawRead()<br/>启动 plutil/reg 子进程"]
    C --> D["startKeychainPrefetch()<br/>启动 keychain 并行读取"]
    D --> E["~200 行 import 语句<br/>(~135ms)"]
    E --> F["profileCheckpoint('main_tsx_imports_loaded')"]
    F --> G["main() 调用"]

    G --> G1["安全初始化<br/>NoDefaultCurrentDirectoryInExePath"]
    G1 --> G2["Warning/Signal Handler"]
    G2 --> G3{"isBeingDebugged()?<br/>(external only)"}
    G3 -->|是| EXIT["process.exit(1)"]
    G3 -->|否| G4["argv 重写<br/>cc:// / ssh / assistant"]
    G4 --> G5["交互性判定<br/>setIsInteractive()"]
    G5 --> G6["initializeEntrypoint()"]
    G6 --> G7["eagerLoadSettings()<br/>--settings / --setting-sources"]
    G7 --> H["run() 调用"]

    H --> H1["Commander.js 程序创建<br/>createSortedHelpConfig()"]
    H1 --> H2["preAction Hook 注册"]
    H2 --> H3["~60 个 option 注册"]
    H3 --> H4["子命令注册"]
    H4 --> H5["program.parseAsync(process.argv)"]

    H5 -->|"--help"| HELP["输出帮助文本<br/>(不触发 preAction)"]
    H5 -->|命令执行| PA["preAction Hook"]
    PA --> PA1["await MDM + Keychain"]
    PA1 --> PA2["await init()"]
    PA2 --> PA3["initSinks()"]
    PA3 --> PA4["runMigrations()"]
    PA4 --> PA5["loadRemoteManagedSettings()"]
    PA5 --> ACTION[".action() handler"]
```

## 迁移系统

`runMigrations()` 在 preAction hook 中运行，使用版本号防止重复执行：

```typescript
// file: src/main.tsx:325-352（简化）
const CURRENT_MIGRATION_VERSION = 11;

function runMigrations(): void {
  if (getGlobalConfig().migrationVersion !== CURRENT_MIGRATION_VERSION) {
    migrateAutoUpdatesToSettings();
    migrateSonnet45ToSonnet46();
    migrateOpusToOpus1m();
    // ... 共 10 个同步迁移
    saveGlobalConfig(prev => ({
      ...prev,
      migrationVersion: CURRENT_MIGRATION_VERSION,
    }));
  }
  // 异步迁移 -- fire and forget
  migrateChangelogFromConfig().catch(() => {});
}
```

迁移函数按照模型发布节奏演进（`migrateSonnet1mToSonnet45` -> `migrateSonnet45ToSonnet46` -> `migrateOpusToOpus1m`），文件头有注释标记 `@[MODEL LAUNCH]` 提醒在新模型发布时添加迁移。

---

> 下一节：[1.2 init() 初始化流程](./12-initialization.md) |
> 返回：[章节目录](./README.md) |
> 总览：[架构总览](../c00-overview/)
