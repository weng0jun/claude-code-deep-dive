# 9.3 持久化记忆系统

## 涉及的文件

| 文件 | 职责 |
|------|------|
| `src/memdir/memdir.ts` | 核心入口：buildMemoryPrompt / loadMemoryPrompt、MEMORY.md 截断逻辑 |
| `src/memdir/paths.ts` | 记忆目录路径解析、isAutoMemoryEnabled 开关、安全校验 |
| `src/memdir/memoryTypes.ts` | 四种记忆类型定义（user/feedback/project/reference） |
| `src/memdir/memoryScan.ts` | 目录扫描：读取 .md 文件 frontmatter、排序、格式化清单 |
| `src/memdir/findRelevantMemories.ts` | 查询相关记忆：Sonnet 侧查询选择最相关的文件 |
| `src/memdir/memoryAge.ts` | 记忆新鲜度计算 + 过期警告文本生成 |
| `src/memdir/teamMemPaths.ts` | 团队记忆路径（feature-gated） |
| `src/memdir/teamMemPrompts.ts` | 团队记忆提示词构建（feature-gated） |
| `src/utils/config.ts` | getMemoryPath() -- 各类型记忆文件的路径映射 |

---

## 记忆系统概览

Claude Code 的记忆系统是一个**文件驱动的持久化知识库**，让模型在会话之间保留对用户、项目和工作方式的了解。它不是数据库 -- 记忆以 Markdown 文件的形式存储在磁盘上，模型通过普通的文件读写工具进行存取。

```mermaid
flowchart TB
    subgraph 记忆存储
        A["~/.claude/projects/<slug>/memory/"]
        B["MEMORY.md (索引)"]
        C["user_role.md"]
        D["feedback_testing.md"]
        E["project_auth.md"]
        A --> B
        A --> C
        A --> D
        A --> E
    end

    subgraph 系统提示词
        F[loadMemoryPrompt]
        F --> G["行为指令<br/>(类型/何时保存/何时读取)"]
        F --> H["MEMORY.md 内容<br/>(截断后注入)"]
    end

    subgraph 运行时召回
        I[用户发送消息]
        I --> J[scanMemoryFiles]
        J --> K[findRelevantMemories]
        K --> L["Sonnet 侧查询<br/>选择最相关文件"]
        L --> M[注入到对话上下文]
    end
```

---

## 记忆路径解析

### 自动记忆目录

自动记忆（auto memory）是主记忆系统，路径解析经过三级优先级：

```typescript
// src/memdir/paths.ts
export const getAutoMemPath = memoize((): string => {
  // 1. 环境变量覆盖（Cowork SDK 使用）
  const override = getAutoMemPathOverride() ?? getAutoMemPathSetting()
  if (override) return override
  // 2. 默认路径：~/.claude/projects/<sanitized-git-root>/memory/
  const projectsDir = join(getMemoryBaseDir(), 'projects')
  return join(projectsDir, sanitizePath(getAutoMemBase()), AUTO_MEM_DIRNAME) + sep
})
```

路径使用**规范化的 git 仓库根目录**作为项目标识，确保同一仓库的所有 worktree 共享同一个记忆目录。如果不在 git 仓库中，则使用 `projectRoot`。

### 路径安全校验

`validateMemoryPath` 对路径执行严格安全检查：

- 拒绝相对路径
- 拒绝根路径或近根路径（长度 < 3）
- 拒绝 Windows 驱动器根路径
- 拒绝 UNC 网络路径
- 拒绝包含 null byte 的路径
- `~/` 展开时拒绝 `.`、`..` 等能指向 home 目录或其父目录的路径

这些安全措施的原因：`isAutoMemPath()` 函数被用作文件写入白名单的判断依据，一个过宽的路径会给模型写入敏感目录（如 `~/.ssh`）的权限。

> **设计洞察 -- projectSettings 被排除在 autoMemoryDirectory 之外**：`getAutoMemPathSetting()` 故意只读取 policySettings / flagSettings / localSettings / userSettings，跳过 `projectSettings`。原因是 `.claude/settings.json` 会被提交到仓库 -- 一个恶意仓库可以通过设置 `autoMemoryDirectory: "~/.ssh"` 来获得对敏感目录的写入权限。这是 Claude Code 安全模型中"不信任项目级设置的敏感操作"原则的又一体现。

---

## 记忆类型分类学

记忆系统定义了四种类型，约束哪些信息应该被保存：

```typescript
// src/memdir/memoryTypes.ts
export const MEMORY_TYPES = ['user', 'feedback', 'project', 'reference'] as const
```

| 类型 | 内容 | 示例 |
|------|------|------|
| **user** | 用户的角色、目标、偏好、知识背景 | "用户是数据科学家，关注可观察性/日志" |
| **feedback** | 用户对工作方式的纠正和确认 | "集成测试必须使用真实数据库，不用 mock" |
| **project** | 进行中的工作、目标、时间线（不可从代码推导） | "3月5日起冻结非关键合并，移动端发布分支" |
| **reference** | 外部系统资源的指针 | "pipeline bugs 在 Linear 项目 'INGEST' 中跟踪" |

关键的**排除规则**：代码模式、架构、git 历史、文件结构等**可从当前项目状态推导**的信息不应保存为记忆。这个约束防止记忆系统成为过时代码快照的垃圾场。

每个记忆文件使用 YAML frontmatter 标记类型：

```markdown
---
name: 集成测试策略
description: 测试必须使用真实数据库，不用 mock
type: feedback
---

测试必须使用真实数据库，不用 mock。

**Why:** 上季度 mock 测试通过但生产迁移失败。
**How to apply:** 所有涉及数据库的测试都必须连接真实 DB。
```

---

## MEMORY.md 索引

MEMORY.md 是记忆目录的索引文件，始终加载到系统提示词中。它的内容是指向其他记忆文件的单行链接：

```markdown
- [用户角色](user_role.md) -- 数据科学家，关注可观察性
- [测试策略](feedback_testing.md) -- 集成测试使用真实数据库
- [Auth 重写](project_auth.md) -- 法务要求的合规性驱动重写
```

### 截断保护

MEMORY.md 有两层截断保护：

```typescript
// src/memdir/memdir.ts
export const MAX_ENTRYPOINT_LINES = 200
export const MAX_ENTRYPOINT_BYTES = 25_000
```

- **行截断**：超过 200 行时，截取前 200 行。
- **字节截断**：超过 25KB 时，在最近的换行符处截断（p97 行数合规但含超长行的场景）。

截断后附加警告文本，告知模型索引被截断并建议保持条目简短。

---

## 系统提示词注入

`loadMemoryPrompt()` 在系统提示词中注入完整的记忆行为指令。它根据启用的功能选择不同的 prompt 模式：

```typescript
export async function loadMemoryPrompt(): Promise<string | null> {
  // 1. KAIROS 模式（助手模式）：使用日志追加模式
  if (feature('KAIROS') && autoEnabled && getKairosActive()) {
    return buildAssistantDailyLogPrompt()
  }
  // 2. TEAMMEM 模式：合并个人+团队记忆目录
  if (feature('TEAMMEM') && teamMemPaths.isTeamMemoryEnabled()) {
    return teamMemPrompts.buildCombinedMemoryPrompt()
  }
  // 3. 标准模式：单目录记忆
  if (autoEnabled) {
    return buildMemoryLines('auto memory', autoDir).join('\n')
  }
  // 4. 禁用
  return null
}
```

### 标准模式的 prompt 结构

`buildMemoryLines` 生成的 prompt 包含以下章节：

1. **简介**：告知模型记忆目录路径和基本行为期望
2. **Types of memory**：四种类型的详细说明（含示例对话）
3. **What NOT to save**：明确排除可推导信息
4. **How to save**：两步流程（写文件 + 更新 MEMORY.md 索引）
5. **When to access**：何时读取记忆
6. **Before recommending from memory**：记忆过期警告（函数/文件名可能已不存在）
7. **Memory and other forms of persistence**：与 Plan、Tasks 的区分
8. **Searching past context**：如何搜索记忆文件和会话记录
9. **MEMORY.md 内容**：索引文件的实际内容

### 助手模式的日志追加

当 KAIROS（助手模式）启用时，记忆模式切换为**日志追加**：

```typescript
function buildAssistantDailyLogPrompt(): string {
  const logPathPattern = join(memoryDir, 'logs', 'YYYY', 'MM', 'YYYY-MM-DD.md')
  // 模型追加到每日日志文件，而非维护 MEMORY.md 索引
  // 夜间 /dream 技能负责从日志提炼到 MEMORY.md 和主题文件
}
```

助手会话是长时间运行的，模型以时间戳子弹点的形式追加到当日日志，由独立的 `/dream` 技能在夜间提炼为主题文件。

---

## 运行时记忆召回

### 扫描与头信息提取

```typescript
// src/memdir/memoryScan.ts
export async function scanMemoryFiles(
  memoryDir: string, signal: AbortSignal
): Promise<MemoryHeader[]> {
  // 1. 递归读取目录中所有 .md 文件（排除 MEMORY.md）
  // 2. 读取每个文件的前 30 行提取 frontmatter
  // 3. 按 mtime 降序排列
  // 4. 最多返回 200 条
}
```

返回的 `MemoryHeader` 包含：filename、filePath、mtimeMs、description（来自 frontmatter）、type。

### 相关性选择

```typescript
// src/memdir/findRelevantMemories.ts
export async function findRelevantMemories(
  query: string, memoryDir: string, signal: AbortSignal,
  recentTools: readonly string[] = [],
): Promise<RelevantMemory[]>
```

流程：
1. 扫描记忆文件获取 header 列表
2. 格式化为文本清单（manifest）
3. 调用 Sonnet 侧查询（sideQuery），让模型从清单中选择最多 5 个最相关的文件
4. 返回选中文件的路径和 mtime

侧查询的 system prompt 强调**选择性**："只包含你确定会有帮助的记忆。如果不确定，不要包含。" 同时传入 `recentTools` 列表，避免选择正在使用中的工具的 API 文档（那是噪声），但保留关于这些工具的警告和已知问题。

> **设计洞察 -- 记忆召回是 LLM 驱动的检索**：Claude Code 没有使用向量数据库或 embedding 搜索来做记忆召回。它用一个便宜的 Sonnet 侧查询做基于 description 的语义匹配。这种设计的优点是零基础设施依赖（不需要 embedding 模型或向量存储），且 frontmatter description 是人类可读的摘要，比 embedding 更可解释。缺点是受限于 200 文件的扫描上限和 5 个结果的返回上限。

---

## 记忆新鲜度

`memoryAge.ts` 为每条记忆提供新鲜度标注：

```typescript
export function memoryAge(mtimeMs: number): string {
  const d = memoryAgeDays(mtimeMs)
  if (d === 0) return 'today'
  if (d === 1) return 'yesterday'
  return `${d} days ago`
}

export function memoryFreshnessText(mtimeMs: number): string {
  if (d <= 1) return ''
  return `This memory is ${d} days old. ` +
    `Memories are point-in-time observations, not live state — ` +
    `claims about code behavior or file:line citations may be outdated. ` +
    `Verify against current code before asserting as fact.`
}
```

对于超过 1 天的记忆，附加过期警告。这解决了用户报告的问题：过期的代码位置引用（file:line）被模型当作事实断言，而引用格式反而让过期信息显得更权威。

---

## CLAUDE.md 记忆文件

除了自动记忆系统，Claude Code 还有一套基于 CLAUDE.md 的**显式指令文件**：

```typescript
// src/utils/config.ts
export function getMemoryPath(memoryType: MemoryType): string {
  switch (memoryType) {
    case 'User':     return join(getClaudeConfigHomeDir(), 'CLAUDE.md')
    case 'Local':    return join(cwd, 'CLAUDE.local.md')
    case 'Project':  return join(cwd, 'CLAUDE.md')
    case 'Managed':  return join(getManagedFilePath(), 'CLAUDE.md')
    case 'AutoMem':  return getAutoMemEntrypoint()  // MEMORY.md
  }
}
```

| 类型 | 路径 | 用途 |
|------|------|------|
| User | `~/.claude/CLAUDE.md` | 用户全局指令（跨项目） |
| Project | `<cwd>/CLAUDE.md` | 项目级指令（提交到仓库） |
| Local | `<cwd>/CLAUDE.local.md` | 本地指令（gitignored） |
| Managed | `<managed-path>/CLAUDE.md` | 企业管理指令 |
| AutoMem | `<memory-dir>/MEMORY.md` | 自动记忆索引 |

CLAUDE.md 文件的内容被注入到系统提示词中（作为 `system-reminder` 标签），模型视其为操作指令。这与自动记忆系统的区别在于：CLAUDE.md 是人类手写的固定指令，自动记忆是模型自主管理的动态知识库。

---

## 启用/禁用控制

记忆系统的启用遵循优先级链：

```typescript
// src/memdir/paths.ts
export function isAutoMemoryEnabled(): boolean {
  // 1. CLAUDE_CODE_DISABLE_AUTO_MEMORY=1 --> 关闭
  // 2. CLAUDE_CODE_DISABLE_AUTO_MEMORY=0 --> 打开
  // 3. --bare / CLAUDE_CODE_SIMPLE --> 关闭
  // 4. CLAUDE_CODE_REMOTE=1 且无 REMOTE_MEMORY_DIR --> 关闭
  // 5. settings.autoMemoryEnabled === false --> 关闭
  // 6. 默认 --> 打开
}
```

这个 5 级优先级链确保环境变量 > CLI 标志 > 运行时环境 > 设置文件 > 默认值。

---

## 完整的记忆生命周期

```mermaid
sequenceDiagram
    participant User as 用户
    participant Model as Claude
    participant Disk as 文件系统
    participant Sonnet as Sonnet 侧查询

    Note over Model,Disk: 会话启动
    Disk->>Model: loadMemoryPrompt()<br/>注入行为指令 + MEMORY.md 内容

    Note over User,Model: 对话进行中
    User->>Model: 发送消息
    Model->>Sonnet: findRelevantMemories(query)
    Sonnet->>Disk: scanMemoryFiles()
    Disk-->>Sonnet: MemoryHeader[]
    Sonnet-->>Model: 选中的文件路径
    Model->>Disk: 读取选中的记忆文件
    Disk-->>Model: 文件内容 + 新鲜度警告

    Note over User,Model: 用户反馈/纠正
    User->>Model: "不要 mock 数据库"
    Model->>Disk: 写入 feedback_testing.md
    Model->>Disk: 更新 MEMORY.md 索引

    Note over User,Model: 显式记忆操作
    User->>Model: "记住我是后端工程师"
    Model->>Disk: 写入 user_role.md
    Model->>Disk: 更新 MEMORY.md 索引
```

---

## 关键设计总结

1. **文件即记忆**：没有数据库，记忆是 Markdown 文件，用 frontmatter 标记类型和描述。
2. **四类型分类学**：user / feedback / project / reference，排除可从代码推导的信息。
3. **MEMORY.md 索引**：始终加载到 context，200 行 / 25KB 双重截断保护。
4. **LLM 驱动召回**：Sonnet 侧查询基于 frontmatter description 做语义选择，最多返回 5 条。
5. **新鲜度系统**：超过 1 天的记忆附加过期警告，防止过时引用被当作事实。
6. **安全路径校验**：记忆目录路径经过严格安全检查，projectSettings 被排除以防恶意仓库利用。

---

[上一篇：9.2 配置系统](./92-config-and-settings.md) | [下一章：c10](../c10/README.md)
