# 102 - 插件系统

> 插件是 Claude Code 的第三方扩展单元，能够提供自定义命令、AI Agent、Hook、MCP 服务器等组件。本文深入分析插件的发现、加载、生命周期管理以及与 MCP 子系统的集成方式。

## 涉及的文件

| 文件 | 职责 |
|------|------|
| `src/plugins/builtinPlugins.ts` | 内置插件注册表：注册、查询、enabled/disabled 状态管理 |
| `src/plugins/bundled/index.ts` | 内置插件初始化入口（目前为空 scaffold） |
| `src/utils/plugins/pluginLoader.ts` | 核心加载器：发现、验证、状态管理、缓存 |
| `src/utils/plugins/schemas.ts` | 插件清单 Zod 验证 schema |
| `src/utils/plugins/pluginDirectories.ts` | 插件存储目录管理 |
| `src/utils/plugins/pluginInstallationHelpers.ts` | 安装辅助：路径验证、复制 |
| `src/utils/plugins/installedPluginsManager.ts` | 已安装插件的内存索引 |
| `src/utils/plugins/mcpPluginIntegration.ts` | 插件 MCP 服务器加载与转换 |
| `src/utils/plugins/mcpbHandler.ts` | MCPB（MCP Bundle）格式处理：下载、解压、DXT 清单转换 |
| `src/utils/plugins/pluginOptionsStorage.ts` | 插件配置持久化与变量替换 |
| `src/utils/plugins/loadPluginCommands.ts` | 从插件 `commands/` 目录加载 slash 命令 |
| `src/utils/plugins/loadPluginAgents.ts` | 从插件 `agents/` 目录加载 AI Agent |
| `src/utils/plugins/loadPluginHooks.ts` | 从插件 `hooks/` 目录加载 Hook 配置 |
| `src/utils/plugins/loadPluginOutputStyles.ts` | 加载插件自定义输出样式 |
| `src/utils/plugins/marketplaceHelpers.ts` | 市场来源验证与策略过滤 |
| `src/utils/plugins/marketplaceManager.ts` | 市场元数据缓存与查询 |
| `src/utils/plugins/pluginBlocklist.ts` | 插件黑名单 |
| `src/utils/plugins/dependencyResolver.ts` | 插件依赖解析与降级 |
| `src/utils/plugins/refresh.ts` | 插件版本刷新 |
| `src/utils/plugins/validatePlugin.ts` | 插件完整性验证 |
| `src/utils/plugins/headlessPluginInstall.ts` | 非交互式安装 |
| `src/utils/plugins/performStartupChecks.tsx` | 启动时插件健康检查 |
| `src/types/plugin.ts` | 插件类型定义 |

---

## 1. 插件标识与来源

每个插件由 `{name}@{marketplace}` 格式的标识符唯一标识。三种来源类型：

| 来源类型 | 格式 | 示例 | 特点 |
|----------|------|------|------|
| 市场插件 | `name@marketplace` | `slack@anthropic` | 需要下载安装 |
| 内置插件 | `name@builtin` | `computer-use@builtin` | 随 CLI 分发 |
| 会话插件 | 路径 | `--plugin-dir /path/to/plugin` | 仅当前会话有效 |

`parsePluginIdentifier` 负责从字符串解析出 `{ name, marketplace }` 元组。

---

## 2. 插件目录结构

标准插件遵循以下目录布局：

```
my-plugin/
  plugin.json          # 可选清单文件
  commands/            # 自定义 slash 命令（.md 文件）
    build.md
    deploy.md
  agents/              # AI Agent 定义（.md 文件）
    test-runner.md
  hooks/               # Hook 配置
    hooks.json
  mcp/                 # MCP 服务器配置
    mcp.json           # 或 .mcpb 文件（MCP Bundle 格式）
```

`plugin.json` 清单文件的 schema（由 `PluginManifestSchema` 定义）包含 `name`、`description`、`version` 等元数据。清单是可选的——目录本身就是一个有效插件，缺失清单时使用目录名作为名称。

---

## 3. 加载流程

### 3.1 整体流程

```mermaid
flowchart TD
    STARTUP[CLI 启动] --> INIT[initBuiltinPlugins]
    STARTUP --> LOAD[loadAllPluginsCacheOnly]
    
    LOAD --> BUILTIN[getBuiltinPlugins]
    LOAD --> MARKET[从市场目录加载已安装插件]
    LOAD --> SESSION[加载会话插件 --plugin-dir]
    LOAD --> INLINE[加载内联插件 SDK plugins]
    
    BUILTIN --> MERGE[合并 enabled/disabled 列表]
    MARKET --> VALIDATE[验证清单 + 策略检查]
    SESSION --> VALIDATE
    INLINE --> VALIDATE
    
    VALIDATE --> |通过| MERGE
    VALIDATE --> |失败| ERRORS[收集错误]
    
    MERGE --> RESULT[PluginLoadResult]
    ERRORS --> RESULT
    
    RESULT --> COMMANDS[loadPluginCommands]
    RESULT --> AGENTS[loadPluginAgents]
    RESULT --> HOOKS[loadPluginHooks]
    RESULT --> MCP[getPluginMcpServers]
```

### 3.2 loadAllPluginsCacheOnly

这是插件加载的主入口，使用 `memoize` 确保每个 session 只执行一次：

```typescript
// pluginLoader.ts -- 核心加载逻辑（简化）
export const loadAllPluginsCacheOnly = memoize(async (): Promise<PluginLoadResult> => {
  const result: PluginLoadResult = { enabled: [], disabled: [], errors: [] }
  
  // 1. 内置插件
  const builtins = getBuiltinPlugins()
  result.enabled.push(...builtins.enabled)
  result.disabled.push(...builtins.disabled)
  
  // 2. 市场安装的插件
  const installed = getInMemoryInstalledPlugins()
  for (const plugin of installed) {
    // 验证清单、检查策略、检查黑名单
    // ...
  }
  
  // 3. 会话插件（--plugin-dir）
  const sessionDirs = getPluginSeedDirs()
  // ...
  
  // 4. 内联插件（SDK plugins option）
  const inlinePlugins = getInlinePlugins()
  // ...
  
  return result
})
```

### 3.3 策略检查

每个非内置插件都需要通过策略检查：

```typescript
// marketplaceHelpers.ts
function isSourceAllowedByPolicy(source: string): boolean {
  // 检查是否在严格已知市场列表中
  // 检查是否在黑名单中
  // 检查市场是否被企业策略阻止
}
```

黑名单（`pluginBlocklist.ts`）和被阻止的市场（`getBlockedMarketplaces`）都通过 GrowthBook feature flags 远程管理。

---

## 4. 内置插件系统

`builtinPlugins.ts` 管理与 CLI 一起分发的内置插件。与外部插件不同，内置插件：

- 在 `/plugin` UI 的 "Built-in" 区域显示
- 用户可以启用/禁用（持久化到 user settings）
- 可以提供多个组件（skills + hooks + MCP servers）

```typescript
// builtinPlugins.ts -- 插件定义接口
export type BuiltinPluginDefinition = {
  name: string
  description: string
  version: string
  defaultEnabled?: boolean        // 默认是否启用，缺省为 true
  isAvailable?: () => boolean     // 运行时可用性检查
  skills?: BundledSkillDefinition[]
  hooks?: HooksSettings
  mcpServers?: Record<string, McpServerConfig>
}
```

`getBuiltinPlugins` 将定义转换为 `LoadedPlugin` 对象，enabled/disabled 状态由用户设置 (`settings.enabledPlugins[pluginId]`) 和 `defaultEnabled` 共同决定：

```typescript
const isEnabled =
  userSetting !== undefined
    ? userSetting === true
    : (definition.defaultEnabled ?? true)
```

> **设计洞察**: 内置插件使用 `path: BUILTIN_MARKETPLACE_NAME`（字符串 `"builtin"`）作为哨兵值而非文件系统路径。这是因为内置插件的代码随 CLI 分发，不需要独立的文件系统位置。`source` 字段使用 `{name}@builtin` 格式，使其在所有插件标识体系中有唯一身份。技能命令的 `source` 字段设为 `'bundled'` 而非 `'builtin'`——因为 `'builtin'` 在 Command 系统中表示硬编码的 slash 命令（/help, /clear），使用 `'bundled'` 保持技能在 Skill tool 列表和分析日志中的正常展示。

---

## 5. 插件组件加载

### 5.1 命令加载（loadPluginCommands）

从插件 `commands/` 目录加载 `.md` 文件，每个文件成为一个 slash 命令：

```
commands/
  build.md     -> /build 命令
  deploy.md    -> /deploy 命令
```

命令文件的 frontmatter 支持元数据（description、allowedTools 等），正文作为 prompt 模板。

### 5.2 Agent 加载（loadPluginAgents）

从 `agents/` 目录加载 AI Agent 定义，结构类似命令但提供 Agent 模式的配置（模型选择、上下文注入等）。

### 5.3 Hook 加载（loadPluginHooks）

从 `hooks/hooks.json` 加载 Hook 配置，支持 PreToolUse / PostToolUse / Stop 三种类型。Hook 配置中的 `$PLUGIN_DIR` 变量会被展开为插件实际路径。

### 5.4 输出样式（loadPluginOutputStyles）

插件可以自定义其工具输出的渲染方式。

---

## 6. 插件 MCP 集成

`mcpPluginIntegration.ts` 是插件系统与 MCP 子系统的桥梁。

### 6.1 MCP 配置加载

插件可以通过两种方式提供 MCP 服务器：

1. **plugin.json 内联**: 清单文件直接包含 `mcpServers` 字段
2. **mcp.json 文件**: 插件目录下的独立 MCP 配置文件
3. **MCPB 文件**: DXT 格式的 MCP Bundle（`.mcpb`），需要下载和解压

```typescript
// mcpPluginIntegration.ts -- 加载逻辑
export async function getPluginMcpServers(
  plugin: LoadedPlugin,
  errors: PluginError[],
): Promise<Record<string, ScopedMcpServerConfig> | null> {
  // 1. 检查 plugin.mcpServers（来自清单或内置定义）
  // 2. 检查 mcp/mcp.json 文件
  // 3. 检查 .mcpb 文件
  // 4. 应用变量替换和环境变量展开
  // 5. 添加 plugin scope 和命名空间前缀
}
```

### 6.2 命名空间

插件 MCP 服务器的键名被加上 `plugin:<pluginName>:<serverName>` 前缀，确保与手动配置不会键冲突：

```typescript
function addPluginScopeToServers(
  servers: Record<string, McpServerConfig>,
  pluginName: string,
  pluginSource: string,
): Record<string, ScopedMcpServerConfig> {
  const result: Record<string, ScopedMcpServerConfig> = {}
  for (const [name, config] of Object.entries(servers)) {
    result[`plugin:${pluginName}:${name}`] = {
      ...config,
      scope: 'project',  // 插件 MCP 使用 project scope
      pluginSource,
    }
  }
  return result
}
```

### 6.3 MCPB 处理

MCPB (MCP Bundle) 是一种打包格式，包含 DXT 清单和可执行文件。`mcpbHandler.ts` 处理：

1. 下载 `.mcpb` 文件（如果是远程引用）
2. 解压到插件数据目录
3. 解析 DXT 清单获取服务器配置
4. 处理用户配置需求（某些 MCPB 需要用户提供 API key 等）

当 MCPB 需要用户配置但尚未配置时，返回 `{ status: 'needs-config' }` 而非报错——用户可以稍后通过 `/plugin` UI 配置。

### 6.4 变量替换

插件 MCP 配置支持变量替换：

```typescript
// pluginOptionsStorage.ts
function substitutePluginVariables(
  config: McpServerConfig,
  plugin: LoadedPlugin,
): McpServerConfig {
  // $PLUGIN_DIR -> 插件实际路径
  // $PLUGIN_DATA_DIR -> 插件数据目录
  // 环境变量 ${VAR} 也会被展开
}
```

---

## 7. 插件生命周期

```mermaid
stateDiagram-v2
    [*] --> Discovered: CLI 启动 / 用户安装
    Discovered --> Validated: 清单验证通过
    Validated --> PolicyChecked: 策略检查通过
    PolicyChecked --> Enabled: 用户启用 或 默认启用
    PolicyChecked --> Disabled: 用户禁用
    
    Enabled --> ComponentsLoaded: 加载 commands/agents/hooks/mcp
    ComponentsLoaded --> Active: 组件注入到系统
    
    Active --> Disabled: 用户通过 /plugin 禁用
    Disabled --> Enabled: 用户通过 /plugin 启用
    
    Active --> Refreshed: 版本更新
    Refreshed --> ComponentsLoaded: 重新加载组件
    
    Active --> Removed: 用户卸载
    Removed --> [*]
```

关键生命周期事件：

1. **发现**: 启动时扫描市场目录 + 解析 `--plugin-dir` + 获取内联插件
2. **验证**: Zod schema 验证清单、路径安全检查（`validatePathWithinBase` 防止路径穿越）
3. **策略检查**: 市场来源白名单 + 黑名单 + 企业策略
4. **状态恢复**: 从 `settings.enabledPlugins` 读取上次的启用/禁用状态
5. **组件加载**: 并行加载 commands/agents/hooks/mcp-servers
6. **MCP 去重**: 通过 `dedupPluginMcpServers` 与手动配置去重
7. **刷新**: `refresh.ts` 定期检查版本更新

---

## 8. 错误处理

插件系统使用类型化的 `PluginError` union 精确分类每种错误：

```typescript
// types/plugin.ts
export type PluginError =
  | { type: 'manifest-missing'; source: string; plugin: string }
  | { type: 'manifest-invalid'; source: string; plugin: string; details: string }
  | { type: 'mcp-config-invalid'; source: string; plugin: string; details: string }
  | { type: 'mcpb-download-failed'; source: string; plugin: string; url: string }
  | { type: 'mcpb-extract-failed'; source: string; plugin: string }
  | { type: 'mcpb-invalid-manifest'; source: string; plugin: string }
  | { type: 'mcp-server-suppressed-duplicate'; source: string; plugin: string; serverName: string; duplicateOf: string }
  | { type: 'policy-blocked'; source: string; plugin: string }
  // ... 更多错误类型
```

MCP 相关的插件错误会被传播到 `/plugin` UI，让用户看到哪些服务器被去重压制、哪些需要配置。非 MCP 错误（如清单缺失）仅记录到调试日志，因为该插件可能根本不提供 MCP 服务器。

> **设计洞察**: 插件错误采用"信息级去重压制"而非"错误级失败"。当插件 MCP 服务器因为与手动配置重复而被跳过时，`mcp-server-suppressed-duplicate` 错误类型被推入 `mcpErrors` 数组但不记入 `logError`——它们是信息性的，在 `/plugin` UI 中展示给用户，让用户了解为什么某个插件服务器没有出现在 MCP 列表中。

---

## 9. 安全边界

### 9.1 路径安全

```typescript
// pluginInstallationHelpers.ts
function validatePathWithinBase(path: string, base: string): void {
  const resolved = resolve(path)
  if (!resolved.startsWith(resolve(base) + sep)) {
    throw new Error(`Path traversal detected: ${path}`)
  }
}
```

### 9.2 市场来源验证

严格已知市场（`getStrictKnownMarketplaces`）是硬编码的信任列表。未知市场的插件被默认拒绝，除非企业策略明确允许。

### 9.3 ZIP 缓存

为避免重复解压开销，插件系统支持 ZIP 缓存（`zipCacheAdapters.ts`）。缓存的完整性通过版本哈希验证。

---

## 本章小结

Claude Code 的插件系统设计遵循几个关键原则：

1. **渐进式扩展**: 内置 -> 市场 -> 会话 -> SDK 内联，四种来源覆盖从简单到复杂的扩展需求
2. **命名空间隔离**: `{name}@{marketplace}` 标识符 + `plugin:<name>:<server>` MCP 键名前缀
3. **缓存优先**: `loadAllPluginsCacheOnly` 名称已经暗示——启动路径只用缓存，避免阻塞
4. **优雅降级**: 配置缺失返回 `needs-config`，加载失败记录错误但不阻止其他插件

---

[上一篇: 101-mcp-deep-dive.md](./101-mcp-deep-dive.md) | [下一篇: 103-bridge-system.md](./103-bridge-system.md)
