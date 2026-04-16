# 11.1 编译期与运行时的分层控制 -- Compile-Time vs Runtime Layered Control

> Claude Code 用三层 gate 机制管理功能变体：编译期 DCE 消除死代码、运行时环境变量控制行为、动态 Feature Flag 远程切换。这三层协同工作，让一个代码库同时服务内部版和外部版、实验功能和稳定功能。

## 涉及的文件

| 文件（完整路径） | 职责 | 规模 |
|------------------|------|------|
| `src/tools.ts` | 工具注册表中的 Feature Gate 示例 | 389 行 |
| `src/commands.ts` | 命令注册表中的 Feature Gate 示例 | 754 行 |
| `src/query.ts` | Query Loop 中的多层 Feature Gate | 1,729 行 |
| `src/services/analytics/growthbook.ts` | GrowthBook Feature Flag 客户端 | ~300 行 |
| `src/utils/envUtils.ts` | 环境变量工具函数 | ~50 行 |

## 三层 Gate 机制

```mermaid
graph LR
    subgraph "Layer 1: 编译期 DCE"
        F["feature('VOICE_MODE')"]
        BUN["Bun bundler"]
        F -->|false| BUN
        BUN -->|"删除整个代码分支"| DEAD["Dead Code Eliminated"]
    end

    subgraph "Layer 2: 运行时环境变量"
        ENV["process.env.USER_TYPE"]
        CHECK["=== 'ant' ?"]
        ENV --> CHECK
        CHECK -->|yes| ANT["加载内部工具"]
        CHECK -->|no| EXT["跳过"]
    end

    subgraph "Layer 3: 动态 Feature Flag"
        GB["GrowthBook"]
        REMOTE["远程配置"]
        GB -->|"API 拉取"| REMOTE
        REMOTE -->|"用户维度"| ROLLOUT["灰度发布"]
    end

    style DEAD fill:#ffcdd2
    style ANT fill:#c8e6c9
    style ROLLOUT fill:#bbdefb
```

## Layer 1: 编译期 Dead Code Elimination

Bun 的 `bun:bundle` 提供 `feature()` 函数，在编译时被替换为 `true` 或 `false`。当结果为 `false` 时，整个条件分支（包括 `require()` 引入的模块）被 bundler 完全删除，不会出现在最终产物中。

```typescript
// src/tools.ts:26-28（简化）
import { feature } from 'bun:bundle'

const SleepTool =
  feature('PROACTIVE') || feature('KAIROS')    // ← 编译期求值
    ? require('./tools/SleepTool/SleepTool.js').SleepTool
    : null                                       // ← 如果 false，整个 require 被 DCE
```

这种模式在 Claude Code 中至少出现 15 次，控制着：

| Feature Gate | 控制的功能 | 涉及文件 |
|-------------|-----------|---------|
| `PROACTIVE` | Proactive 模式、SleepTool | tools.ts, commands.ts |
| `KAIROS` | Assistant 模式、Brief、PushNotification | tools.ts, commands.ts, memdir/ |
| `BRIDGE_MODE` | IDE Bridge 系统 | commands.ts, main.tsx |
| `VOICE_MODE` | 语音输入 | commands.ts |
| `COORDINATOR_MODE` | 多 Agent 协调器 | tools.ts, query.ts |
| `AGENT_TRIGGERS` | Cron 定时工具 | tools.ts |
| `CONTEXT_COLLAPSE` | 上下文折叠 | query.ts |
| `HISTORY_SNIP` | 历史裁剪 | query.ts, commands.ts |
| `WORKFLOW_SCRIPTS` | 工作流脚本 | tools.ts, commands.ts |
| `WEB_BROWSER_TOOL` | 浏览器工具 | tools.ts |
| `EXPERIMENTAL_SKILL_SEARCH` | 技能搜索 | query.ts, commands.ts |
| `REACTIVE_COMPACT` | 响应式压缩 | query.ts |
| `TOKEN_BUDGET` | Token 预算 | query.ts |
| `UDS_INBOX` | Unix Socket 通信 | tools.ts, commands.ts |
| `BUDDY` | 伴侣精灵 | commands.ts |

## Layer 2: 运行时环境变量

编译期无法控制的运行时差异（如内部 vs 外部用户）通过环境变量实现：

```typescript
// src/tools.ts:214
...(process.env.USER_TYPE === 'ant' ? [ConfigTool] : []),

// src/commands.ts:343-345
...(process.env.USER_TYPE === 'ant' && !process.env.IS_DEMO
  ? INTERNAL_ONLY_COMMANDS    // ← 26 个内部命令
  : []),
```

关键环境变量：

| 变量 | 用途 |
|------|------|
| `USER_TYPE` | `'ant'` 表示内部用户，启用额外工具和命令 |
| `CLAUDE_CODE_SIMPLE` | 极简模式，只保留 Bash/Read/Edit |
| `ENABLE_LSP_TOOL` | 启用 LSP 工具 |
| `CLAUDE_CODE_VERIFY_PLAN` | 启用 Plan 验证工具 |
| `CLAUDE_CODE_REMOTE` | 远程模式 |

## Layer 3: 动态 Feature Flag（GrowthBook）

运行时从远程获取的 Feature Flag，支持按用户维度灰度：

```typescript
// src/services/analytics/growthbook.ts（概念简化）
await initializeGrowthBook()  // ← 启动时拉取远程配置

// 使用时
const value = getFeatureValue_CACHED_MAY_BE_STALE('feature_name', defaultValue)
```

GrowthBook 的初始化是异步的（网络请求），所以有两个阶段：
1. **启动时**：从本地缓存读取上次的 Feature Flag 值（`_CACHED_MAY_BE_STALE` 后缀表明）
2. **认证后**：刷新远程配置（`refreshGrowthBookAfterAuthChange`），获取最新值

## 三层协同的决策树

```
功能是否可用？
  ├── feature('FLAG') === false → 编译时已删除，不可能可用
  ├── feature('FLAG') === true
  │   ├── process.env 检查不通过 → 运行时禁用
  │   ├── process.env 检查通过
  │   │   ├── GrowthBook 灰度不命中 → 远程禁用
  │   │   └── GrowthBook 灰度命中 → 功能可用
  │   └── 无 process.env 检查
  │       ├── GrowthBook 检查 → 同上
  │       └── 无 GrowthBook 检查 → 功能可用
  └── 无 feature() 检查 → 由后两层控制
```

> **设计洞察 -- 三层 Gate 的分工原则**：编译期 Gate 控制"产品变体"（内部版 vs 外部版的功能集合），运行时环境变量控制"部署环境"（内部用户 vs 外部用户），动态 Feature Flag 控制"发布节奏"（灰度百分比、A/B 测试）。三层各有不可替代的价值：编译期减小包体积、运行时不需要重新编译、动态 Flag 不需要重新部署。

> **设计洞察 -- `_CACHED_MAY_BE_STALE` 后缀是工程诚实**：GrowthBook 的值可能是上次缓存的（网络请求未完成时），函数名通过后缀显式告知调用者"这个值可能过期"。这种命名约定比文档注释更可靠——函数名在每次调用时都可见，而注释可能被忽略。

> **设计洞察 -- Lazy Require 是 Feature Gate 的副产品**：`feature()` 返回 `false` 时，`require()` 整个被删除。但 `feature()` 返回 `true` 时，`require()` 变成普通的同步加载。Claude Code 选择在 Feature Gate 分支中用 `require()` 而非 `import()`，因为 `require()` 是同步的——模块加载时就能确定工具列表，不需要 async 等待。

> **下一节**：[11.2 安全默认与信任边界](./112-safety-defaults.md)
> 返回 [Chapter 11 目录](./README.md) | 返回 [全局总览](../c00-project-overview/README.md)
