# Chapter 1: 启动流程与引导 (Boot Sequence)

> 核心问题：从用户键入 `claude` 到 REPL 就绪接受输入，经历了什么？

## 本章结构

| 编号 | 文件 | 主题 | 关键词 |
|------|------|------|--------|
| 1.1 | [11-cli-parsing.md](./11-cli-parsing.md) | CLI 参数解析与 Commander.js 配置 | Commander.js, eagerParseCliFlag, preAction hook |
| 1.2 | [12-initialization.md](./12-initialization.md) | init() 初始化流程 | 配置验证, mTLS, Proxy, GrowthBook, 遥测, MDM prefetch |
| 1.3 | [13-repl-launch.md](./13-repl-launch.md) | REPL 启动与 React/Ink 渲染器初始化 | Ink createRoot, showSetupScreens, launchRepl, deferred prefetches |

## 前置知识

- TypeScript 异步编程（async/await, Promise.all）
- Commander.js CLI 框架基础
- React 组件模型（Provider 嵌套、条件渲染）
- Node.js 进程生命周期（process.argv, process.exit, signal handling）

## 关键数字

| 指标 | 值 | 来源 |
|------|-----|------|
| main.tsx 总行数 | 4,683 行 | 整个 CLI 入口 + action handler |
| init.ts 行数 | 340 行 | 初始化逻辑（memoized） |
| bootstrap/state.ts 行数 | 1,758 行 | 全局进程级状态容器 |
| REPL.tsx 行数 | 5,005 行 | 交互式 REPL 屏幕组件 |
| 模块导入耗时（注释值） | ~135ms | main.tsx 文件头注释 |
| Keychain prefetch 节省 | ~65ms | macOS 串行 keychain 读取 |
| 同步迁移版本号 | 11 | CURRENT_MIGRATION_VERSION |
| Startup profiler 采样率 | 0.5%（外部）/ 100%（内部） | startupProfiler.ts |

## 涉及的核心文件

```
src/
  main.tsx                           -- 4,683 行，CLI 入口 + Commander 配置 + action handler
  entrypoints/init.ts                -- 340 行，memoized 初始化（配置/网络/遥测）
  bootstrap/state.ts                 -- 1,758 行，进程级全局状态（DO NOT ADD MORE STATE）
  setup.ts                           -- 477 行，session 级设置（cwd/worktree/hooks）
  replLauncher.tsx                   -- 22 行，延迟加载 App + REPL 并渲染
  interactiveHelpers.tsx             -- 365 行，setup screens + renderAndRun
  ink.ts                             -- 85 行，Ink 渲染器封装（ThemeProvider 注入）
  components/App.tsx                 -- 55 行，顶层 Provider 嵌套
  screens/REPL.tsx                   -- 5,005 行，交互式 REPL 屏幕
  utils/startupProfiler.ts           -- 194 行，启动性能 profiling
  utils/cliArgs.ts                   -- 60 行，eager CLI flag 解析
  utils/secureStorage/keychainPrefetch.ts -- 116 行，macOS keychain 并行预读
  utils/settings/mdm/rawRead.ts      -- 130 行，MDM plutil/reg 子进程预读
  utils/apiPreconnect.ts             -- 71 行，TCP+TLS 预连接
  services/analytics/growthbook.ts   -- 1,155 行，Feature Flag 客户端
```

## 邻章导航

| 方向 | 章节 |
|------|------|
| 上一章 | c00 -- 架构总览 |
| 下一章 | [c02 -- 查询引擎与对话循环](../c02-query-engine/) |
