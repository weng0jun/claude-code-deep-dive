# 9.2 配置系统

## 涉及的文件

| 文件 | 职责 |
|------|------|
| `src/utils/config.ts` | GlobalConfig / ProjectConfig 读写、信任对话框、磁盘持久化 |
| `src/utils/settings/types.ts` | SettingsJson Zod Schema 定义（统一配置格式） |
| `src/utils/settings/settings.ts` | 多来源设置加载、合并、解析、更新 |
| `src/utils/settings/constants.ts` | 设置来源常量与优先级定义 |
| `src/utils/settings/applySettingsChange.ts` | 设置变更到 AppState 的应用逻辑 |
| `src/utils/settings/mdm/settings.ts` | MDM 企业设置加载（macOS plist / Windows 注册表） |
| `src/utils/settings/managedPath.ts` | 管理设置文件路径解析 |
| `src/utils/settings/settingsCache.ts` | 设置文件的内存缓存层 |
| `src/utils/settings/validation.ts` | Zod 验证 + 错误格式化 |
| `src/utils/settings/changeDetector.ts` | 文件变更检测与通知广播 |

---

## 两套配置体系

Claude Code 同时维护两套配置体系，各有分工：

| 体系 | 存储文件 | 内容特征 | Schema |
|------|---------|---------|--------|
| **GlobalConfig** | `~/.claude.json` | 用户偏好、OAuth 账户、UI 状态、缓存值 | TypeScript 类型（无运行时验证） |
| **SettingsJson** | 多个 `settings.json` | 权限规则、Hooks、MCP 服务器、环境变量、模型覆盖 | Zod Schema（运行时验证） |

GlobalConfig 是"遗留"体系，包含大量历史字段（580+ 行类型定义）；SettingsJson 是"现代"体系，使用 Zod 验证并支持多来源合并。两者共存于同一个应用中。

---

## GlobalConfig：单文件 JSON 配置

### 存储位置与结构

GlobalConfig 存储在 `~/.claude.json`，包含全局设置和每个项目的 ProjectConfig：

```
~/.claude.json
{
  // 全局设置
  "theme": "dark",
  "verbose": false,
  "autoCompactEnabled": true,
  "editorMode": "normal",
  "oauthAccount": { ... },
  
  // 项目设置（key 是项目根路径）
  "projects": {
    "/Users/alice/myproject": {
      "allowedTools": ["Bash", "Edit"],
      "hasTrustDialogAccepted": true
    }
  }
}
```

项目路径的 key 取 **git 仓库根目录的规范化路径**（`findCanonicalGitRoot`），不在 git 仓库中时取 `originalCwd`。路径统一使用正斜杠，确保跨平台一致性。

### 读取：缓存 + 后台刷新

```typescript
export function getGlobalConfig(): GlobalConfig {
  // 快速路径：纯内存读取
  if (globalConfigCache.config) {
    configCacheHits++
    return globalConfigCache.config
  }
  // 慢速路径：启动时同步 I/O（仅执行一次）
  const config = migrateConfigFields(
    getConfig(getGlobalClaudeFile(), createDefaultGlobalConfig)
  )
  globalConfigCache = { config, mtime: stats?.mtimeMs ?? Date.now() }
  startGlobalConfigFreshnessWatcher()  // 启动后台 fs.watchFile 轮询
  return config
}
```

启动后，`getGlobalConfig()` 永远走内存路径。后台通过 `fs.watchFile` 每秒轮询 mtime，检测其他 Claude Code 实例的写入并异步更新缓存。

### 写入：锁 + 备份 + 防丢失

`saveGlobalConfig` 的写入流程包含多层保护：

```mermaid
flowchart TD
    A[saveGlobalConfig] --> B[获取文件锁]
    B --> C[重读磁盘最新配置]
    C --> D{auth 状态是否丢失?}
    D -- 是 --> E[拒绝写入<br/>记录 tengu_config_auth_loss_prevented]
    D -- 否 --> F[执行 updater]
    F --> G{updater 返回相同引用?}
    G -- 是 --> H[跳过写入]
    G -- 否 --> I[创建时间戳备份]
    I --> J[写入配置文件<br/>mode 0o600]
    J --> K[写穿缓存<br/>writeThroughGlobalConfigCache]
    K --> L[释放文件锁]
```

**auth 丢失防护**（GH #3117）：如果重读磁盘发现 `oauthAccount` 或 `hasCompletedOnboarding` 丢失（通常因为并发写入导致文件截断），则拒绝写入以防永久丢失认证信息。

**备份策略**：每次写入前创建 `~/.claude/backups/claude.json.backup.<timestamp>`，最多保留 5 份，两次备份间隔至少 60 秒（避免启动时批量写入产生大量备份）。

> **设计洞察 -- 防御性持久化**：配置文件是 CLI 工具最脆弱的资产之一。Claude Code 在 `saveGlobalConfig` 中堆叠了文件锁、auth 丢失检测、时间戳备份和写穿缓存四重保护。这不是过度工程 -- `~/.claude.json` 丢失 OAuth 令牌意味着用户需要重新登录，而配置损坏在多实例并发场景下确实发生过（GH #3117）。

---

## SettingsJson：多来源设置系统

### 5 个设置来源

```typescript
// src/utils/settings/constants.ts
export const SETTING_SOURCES = [
  'userSettings',       // ~/.claude/settings.json
  'projectSettings',    // <project>/.claude/settings.json
  'localSettings',      // <project>/.claude/settings.local.json (gitignored)
  'flagSettings',       // --settings CLI flag 或 SDK inline
  'policySettings',     // 企业管理设置（多种来源）
] as const
```

来源的优先级从低到高排列。在合并时，**后面的来源覆盖前面的**，但 `policySettings` 和 `flagSettings` 始终启用（不能被 `--setting-sources` 标志禁用）。

### 文件路径映射

| 来源 | 文件路径 |
|------|---------|
| `userSettings` | `~/.claude/settings.json`（cowork 模式下为 `cowork_settings.json`） |
| `projectSettings` | `<cwd>/.claude/settings.json` |
| `localSettings` | `<cwd>/.claude/settings.local.json` |
| `flagSettings` | `--settings` 指定的文件 + SDK inline 设置 |
| `policySettings` | 见下方"policySettings 的级联" |

### policySettings 的级联

policySettings 使用 **first-source-wins** 策略：找到第一个有内容的来源后，忽略其余来源。优先级从高到低：

```mermaid
flowchart LR
    A[Remote<br/>Managed Settings] -->|有内容?| B{是}
    B --> C[使用 Remote]
    A -->|无| D[MDM<br/>macOS plist / Win HKLM]
    D -->|有内容?| E{是}
    E --> F[使用 MDM]
    D -->|无| G[File<br/>managed-settings.json<br/>+ managed-settings.d/]
    G -->|有内容?| H{是}
    H --> I[使用 File]
    G -->|无| J[HKCU<br/>Windows 用户注册表]
    J --> K[使用 HKCU 或 null]
```

1. **Remote Managed Settings**：通过 API 从服务端拉取，缓存在 `~/.claude/remote-settings.json`。
2. **MDM (plist/HKLM)**：通过 OS 级 MDM 配置分发。macOS 读取 `com.anthropic.claudecode` preference domain；Windows 读取 `HKLM\SOFTWARE\Policies\ClaudeCode` 注册表。
3. **File-based**：`/etc/claude-code/managed-settings.json`（Linux）或相应平台路径。支持 drop-in 目录 `managed-settings.d/*.json`，文件名字典序排列，后续文件覆盖前面的。
4. **HKCU**：Windows 用户可写注册表，优先级最低。

### Zod Schema 验证

所有 settings.json 文件都通过 `SettingsSchema`（Zod v4）进行运行时验证：

```typescript
// src/utils/settings/types.ts
export const SettingsSchema = lazySchema(() =>
  z.object({
    $schema: z.literal(CLAUDE_CODE_SETTINGS_SCHEMA_URL).optional(),
    apiKeyHelper: z.string().optional(),
    env: EnvironmentVariablesSchema().optional(),
    permissions: PermissionsSchema().optional(),
    model: z.string().optional(),
    hooks: HooksSchema().optional(),
    // ... 50+ 个字段
  })
  .passthrough()   // 保留未知字段（向后兼容）
)
```

验证策略的关键决策：

- **lazySchema**：延迟创建 Schema 实例，避免启动时的计算开销。
- **.passthrough()**：未知字段不报错，保留在文件中。这确保旧版 Claude Code 不会删除新版添加的字段。
- **coerce**：`z.coerce.string()` 用于环境变量值，自动将数字转为字符串。
- **验证失败不致命**：无效的设置被跳过但保留在文件中，等用户修复。

> **设计洞察 -- 向后兼容的 Schema 演进**：`types.ts` 顶部有一段详细的兼容性规范注释，列出了"允许的变更"和"禁止的 breaking change"。配合 `.passthrough()` 和回归测试 `backward-compatibility.test.ts`，这确保了新旧版本可以安全地读写同一份 settings.json。对于需要被企业 IT 部门管理的工具来说，这种兼容性承诺是基础设施级的要求。

---

## 设置合并逻辑

多来源设置通过 `lodash.mergeWith` 合并，使用自定义 customizer：

```typescript
// 数组字段：总是替换（而非合并）
// 对象字段：递归合并
// undefined 值：从目标对象中删除该 key
```

这意味着：
- `permissions.allow` 数组在项目级完全替换用户级（而非追加）。
- `env` 记录递归合并（项目级可以添加新变量而不覆盖用户级的所有变量）。
- 设置 `model: undefined` 可以在本地设置中"取消"项目级的模型覆盖。

### getInitialSettings：获取最终合并结果

```typescript
export function getInitialSettings(): SettingsJson {
  // 按优先级从低到高合并所有启用来源的设置
  for (const source of getEnabledSettingSources()) {
    const sourceSettings = getSettingsForSource(source)
    if (sourceSettings) {
      merged = mergeWith(merged, sourceSettings, settingsMergeCustomizer)
    }
  }
  return merged
}
```

结果通过 `getInitialSettings()` 快照到 `AppState.settings`，在 React 组件中通过 `useAppState(s => s.settings)` 访问。

---

## 文件变更检测

`changeDetector.ts` 监控所有设置文件的变更：

1. 在 Provider mount 时启动文件 watcher（`useSettingsChange` hook）。
2. 检测到变更后，调用 `resetSettingsCache()` 清除所有缓存。
3. 通过 `fanOut(source)` 通知所有订阅者。
4. `applySettingsChange` 接收通知，重读磁盘并更新 AppState。

对于 MDM 设置，每 30 分钟执行一次刷新轮询（`refreshMdmSettings`）。

---

## 信任对话框

`checkHasTrustDialogAccepted()` 控制用户是否已信任当前工作目录：

```typescript
export function checkHasTrustDialogAccepted(): boolean {
  // 1. 检查 session 级信任（home 目录场景）
  if (getSessionTrustAccepted()) return true
  // 2. 检查项目路径的持久化信任
  // 3. 从当前目录向上遍历，查找任何已信任的父目录
  let currentPath = normalizePathForConfigKey(getCwd())
  while (true) {
    if (config.projects?.[currentPath]?.hasTrustDialogAccepted) return true
    const parentPath = resolve(currentPath, '..')
    if (parentPath === currentPath) break
    currentPath = parentPath
  }
  return false
}
```

信任的传递语义：接受某个目录的信任 **隐含** 信任其所有子目录。对于 home 目录，信任只在 session 内有效（不持久化到磁盘）。

---

## CLAUDE.md 与 settings.json 的关系

这两者常被混淆，但有明确分工：

| 维度 | CLAUDE.md | settings.json |
|------|-----------|---------------|
| 消费者 | 模型（system prompt 的一部分） | 应用运行时 |
| 格式 | Markdown（自由文本） | JSON（Schema 验证） |
| 内容 | 编码规范、项目说明、行为指令 | 权限规则、Hooks、MCP 配置、环境变量 |
| 位置 | 项目根目录 / `~/.claude/` | `~/.claude/` / `.claude/` 目录 |

CLAUDE.md 的加载在 c10 "系统提示词"中详述，本章聚焦 settings.json 的配置管理。

---

## 关键设计总结

1. **双轨配置**：GlobalConfig（遗留 JSON）与 SettingsJson（现代 Zod Schema）并存，各有明确职责。
2. **5 来源合并**：user < project < local < flag < policy，`policySettings` 内部 first-source-wins。
3. **防御性写入**：文件锁 + auth 丢失检测 + 时间戳备份，保护最关键的 `~/.claude.json`。
4. **Schema 向后兼容**：`.passthrough()` + `lazySchema` + 回归测试，确保新旧版本安全共存。
5. **企业管理**：MDM（plist/注册表）+ Remote Managed Settings + managed-settings.json 三层企业策略入口。

---

[上一篇：9.1 AppState 架构](./91-app-state.md) | [下一篇：9.3 持久化记忆](./93-memory-system.md) | [下一章：c10](../c10/README.md)
