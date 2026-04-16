# 4.3 技能系统

> **核心问题**：bundled skills、用户 skills、dynamic skills 和 MCP skills 各自如何加载？SkillTool 如何将它们暴露给模型？

## 涉及的文件

| 文件 | 行数 | 职责 |
|------|------|------|
| `src/skills/loadSkillsDir.ts` | 1086 | 文件系统技能加载、动态发现、条件激活 |
| `src/skills/bundledSkills.ts` | 220 | 内置技能注册表与文件提取 |
| `src/skills/bundled/index.ts` | 79 | 内置技能初始化调度 |
| `src/skills/bundled/simplify.ts` | 69 | 内置技能典型实现 |
| `src/skills/mcpSkillBuilders.ts` | 44 | MCP 技能构建器的写入一次注册表 |
| `src/tools/SkillTool/SkillTool.ts` | 1108 | SkillTool 工具实现 |
| `src/tools/SkillTool/prompt.ts` | 241 | SkillTool 的模型提示词与列表生成 |

---

## 技能的四种来源

Claude Code 的技能系统是命令系统的子集 -- 所有技能都是 `type: 'prompt'` 的命令。但技能从四个不同渠道进入系统：

```mermaid
graph LR
    subgraph "加载时机：启动时"
        BUNDLED["Bundled Skills<br/>编译进二进制"]
        FILE["File Skills<br/>~/.claude/skills/<br/>.claude/skills/"]
        LEGACY["Legacy Commands<br/>~/.claude/commands/"]
    end
    
    subgraph "加载时机：运行时"
        DYNAMIC["Dynamic Skills<br/>文件操作时发现"]
        CONDITIONAL["Conditional Skills<br/>路径匹配时激活"]
        MCP["MCP Skills<br/>MCP 服务器连接后"]
    end
    
    BUNDLED --> REGISTRY["getCommands()"]
    FILE --> REGISTRY
    LEGACY --> REGISTRY
    DYNAMIC --> REGISTRY
    CONDITIONAL --> DYNAMIC
    MCP --> REGISTRY
    
    style BUNDLED fill:#e6ffe6
    style FILE fill:#e6f3ff
    style DYNAMIC fill:#fff3e6
    style MCP fill:#ffe6e6
```

---

## 1. Bundled Skills：编译进二进制的内置技能

Bundled Skills 是随 CLI 一起发布的技能，通过 `registerBundledSkill` API 注册：

```typescript
// src/skills/bundledSkills.ts
const bundledSkills: Command[] = []

export function registerBundledSkill(definition: BundledSkillDefinition): void {
  const command: Command = {
    type: 'prompt',
    name: definition.name,
    description: definition.description,
    source: 'bundled',
    loadedFrom: 'bundled',
    // ... 填充其余字段
    getPromptForCommand: definition.getPromptForCommand,
  }
  bundledSkills.push(command)
}

export function getBundledSkills(): Command[] {
  return [...bundledSkills]  // 返回副本防止外部修改
}
```

初始化在 `src/skills/bundled/index.ts` 中集中调度：

```typescript
export function initBundledSkills(): void {
  registerUpdateConfigSkill()
  registerKeybindingsSkill()
  registerVerifySkill()
  registerDebugSkill()
  registerLoremIpsumSkill()
  registerSkillifySkill()
  registerRememberSkill()
  registerSimplifySkill()
  registerBatchSkill()
  registerStuckSkill()
  
  // Feature-gated 技能
  if (feature('KAIROS') || feature('KAIROS_DREAM')) {
    const { registerDreamSkill } = require('./dream.js')
    registerDreamSkill()
  }
  if (feature('BUILDING_CLAUDE_APPS')) {
    const { registerClaudeApiSkill } = require('./claudeApi.js')
    registerClaudeApiSkill()
  }
  // ... 更多 feature-gated 技能
}
```

**`/simplify` 的实现示例**：

```typescript
// src/skills/bundled/simplify.ts
export function registerSimplifySkill(): void {
  registerBundledSkill({
    name: 'simplify',
    description: 'Review changed code for reuse, quality, and efficiency, '
      + 'then fix any issues found.',
    userInvocable: true,
    async getPromptForCommand(args) {
      let prompt = SIMPLIFY_PROMPT   // 一段详细的代码审查指令
      if (args) {
        prompt += `\n\n## Additional Focus\n\n${args}`
      }
      return [{ type: 'text', text: prompt }]
    },
  })
}
```

### Bundled Skill 的文件提取机制

某些 bundled skill 需要附带参考文件（schema、模板等）。这些文件在编译时内联到二进制中，首次调用时提取到磁盘：

```typescript
// src/skills/bundledSkills.ts
if (files && Object.keys(files).length > 0) {
  skillRoot = getBundledSkillExtractDir(definition.name)
  let extractionPromise: Promise<string | null> | undefined
  const inner = definition.getPromptForCommand
  
  getPromptForCommand = async (args, ctx) => {
    // Memoize the promise（不是结果），并发调用等待同一次提取
    extractionPromise ??= extractBundledSkillFiles(definition.name, files)
    const extractedDir = await extractionPromise
    const blocks = await inner(args, ctx)
    if (extractedDir === null) return blocks
    return prependBaseDir(blocks, extractedDir)
  }
}
```

文件写入使用了安全措施：`O_NOFOLLOW | O_EXCL` 防止符号链接攻击，`0o700/0o600` 权限限制只有 owner 可访问。

---

## 2. File Skills：文件系统中的用户技能

用户可以在三个层级放置技能文件：

| 层级 | 路径 | SettingSource |
|------|------|------|
| 策略（企业管理） | `<managed>/.claude/skills/` | `policySettings` |
| 用户全局 | `~/.claude/skills/` | `userSettings` |
| 项目本地 | `.claude/skills/` | `projectSettings` |

技能文件的格式是 **目录 + SKILL.md**：

```
.claude/skills/
  deploy/
    SKILL.md          ← 技能定义（frontmatter + markdown）
    schemas/
      config.json     ← 附属资源
  lint/
    SKILL.md
```

### 加载流程

`loadSkillsFromSkillsDir` 扫描技能目录：

```typescript
async function loadSkillsFromSkillsDir(
  basePath: string,
  source: SettingSource,
): Promise<SkillWithPath[]> {
  const entries = await fs.readdir(basePath)
  
  const results = await Promise.all(
    entries.map(async (entry): Promise<SkillWithPath | null> => {
      // 只支持目录格式
      if (!entry.isDirectory() && !entry.isSymbolicLink()) return null
      
      const skillFilePath = join(entry.name, 'SKILL.md')
      const content = await fs.readFile(skillFilePath, { encoding: 'utf-8' })
      
      const { frontmatter, content: markdownContent } = parseFrontmatter(content)
      const parsed = parseSkillFrontmatterFields(frontmatter, markdownContent, entry.name)
      
      return {
        skill: createSkillCommand({ ...parsed, skillName: entry.name, source, loadedFrom: 'skills' }),
        filePath: skillFilePath,
      }
    }),
  )
  
  return results.filter(Boolean)
}
```

### Frontmatter 字段

SKILL.md 的 YAML frontmatter 支持丰富的配置：

```yaml
---
name: deploy               # 可选，默认取目录名
description: Deploy to prod # 技能描述
when_to_use: "When user asks to deploy"  # 模型可见的使用场景
allowed-tools:              # 此技能可以使用的工具
  - Bash
  - Read
model: opus                 # 模型覆盖
context: fork               # inline（默认）或 fork
agent: general-purpose      # fork 模式下使用的 agent 类型
effort: high                # 推理努力程度
disable-model-invocation: false  # 禁止模型自动调用
user-invocable: true        # 用户可以输入 /deploy
argument-hint: "<env>"      # 参数提示
arguments: [env, region]    # 命名参数
paths:                      # 条件激活路径
  - "src/deploy/**"
hooks:                      # 技能专属 hooks
  PostToolUse:
    - matcher: Bash
      hooks:
        - command: "npm run lint"
shell: bash                 # 内联 shell 命令的解释器
---

# Deploy Skill

Deploy the application to ${env} in ${region}.

!`echo "Deploying..."`
```

> **设计洞察：frontmatter 既是元数据又是安全边界**  
> `allowed-tools` 字段不仅控制技能可以使用的工具，还会在运行时注入到 `toolPermissionContext.alwaysAllowRules` 中，跳过权限确认弹窗。而 `disable-model-invocation` 字段让技能只能由用户手动触发（`/skill-name`），模型无法通过 SkillTool 自动调用。这两个字段合在一起定义了技能的信任级别。

### createSkillCommand：统一的命令构造器

无论技能来自文件系统、MCP 还是内置注册，最终都通过 `createSkillCommand` 构造为 `Command` 对象。其中 `getPromptForCommand` 方法执行了关键的内容处理：

```typescript
async getPromptForCommand(args, toolUseContext) {
  // 1. 注入基目录前缀
  let finalContent = baseDir
    ? `Base directory for this skill: ${baseDir}\n\n${markdownContent}`
    : markdownContent
  
  // 2. 替换命名参数 ${env}, ${region} 等
  finalContent = substituteArguments(finalContent, args, true, argumentNames)
  
  // 3. 替换 ${CLAUDE_SKILL_DIR} 和 ${CLAUDE_SESSION_ID}
  if (baseDir) {
    finalContent = finalContent.replace(/\$\{CLAUDE_SKILL_DIR\}/g, skillDir)
  }
  finalContent = finalContent.replace(/\$\{CLAUDE_SESSION_ID\}/g, getSessionId())
  
  // 4. 执行内联 shell 命令 !`...`（MCP 技能跳过此步）
  if (loadedFrom !== 'mcp') {
    finalContent = await executeShellCommandsInPrompt(finalContent, ...)
  }
  
  return [{ type: 'text', text: finalContent }]
}
```

注意第 4 步对 MCP 技能的安全保护：MCP 技能来自远程不可信源，禁止执行内联 shell 命令。

---

## 3. Dynamic Skills：运行时发现

当模型通过 Read/Write/Edit 等工具操作文件时，系统会检查该文件路径附近是否存在 `.claude/skills/` 目录：

```typescript
export async function discoverSkillDirsForPaths(
  filePaths: string[],
  cwd: string,
): Promise<string[]> {
  const newDirs: string[] = []
  
  for (const filePath of filePaths) {
    let currentDir = dirname(filePath)
    
    // 从文件位置向上遍历到 cwd（不包含 cwd 本身）
    while (currentDir.startsWith(resolvedCwd + pathSep)) {
      const skillDir = join(currentDir, '.claude', 'skills')
      
      if (!dynamicSkillDirs.has(skillDir)) {
        dynamicSkillDirs.add(skillDir)
        try {
          await fs.stat(skillDir)
          // 检查是否被 .gitignore 排除
          if (await isPathGitignored(currentDir, resolvedCwd)) continue
          newDirs.push(skillDir)
        } catch { /* 目录不存在 */ }
      }
      currentDir = dirname(currentDir)
    }
  }
  
  // 深度优先排序：更接近文件的技能优先
  return newDirs.sort((a, b) => b.split(pathSep).length - a.split(pathSep).length)
}
```

发现新目录后，`addSkillDirectories` 加载技能并触发信号：

```typescript
export async function addSkillDirectories(dirs: string[]): Promise<void> {
  const loadedSkills = await Promise.all(
    dirs.map(dir => loadSkillsFromSkillsDir(dir, 'projectSettings')),
  )
  
  // 逆序处理：浅目录先处理，深目录后处理（后者覆盖前者）
  for (let i = loadedSkills.length - 1; i >= 0; i--) {
    for (const { skill } of loadedSkills[i] ?? []) {
      dynamicSkills.set(skill.name, skill)
    }
  }
  
  // 通知监听者清除缓存
  skillsLoaded.emit()
}
```

### Conditional Skills：路径匹配激活

技能可以声明 `paths` frontmatter，只在模型操作匹配路径的文件时才可见：

```typescript
export function activateConditionalSkillsForPaths(
  filePaths: string[],
  cwd: string,
): string[] {
  const activated: string[] = []
  
  for (const [name, skill] of conditionalSkills) {
    const skillIgnore = ignore().add(skill.paths)  // gitignore 风格匹配
    
    for (const filePath of filePaths) {
      const relativePath = relative(cwd, filePath)
      if (skillIgnore.ignores(relativePath)) {
        dynamicSkills.set(name, skill)       // 移入动态技能池
        conditionalSkills.delete(name)        // 从待激活池移除
        activatedConditionalSkillNames.add(name)
        activated.push(name)
        break
      }
    }
  }
  
  if (activated.length > 0) {
    skillsLoaded.emit()  // 通知缓存失效
  }
  
  return activated
}
```

---

## 4. MCP Skills：来自 MCP 服务器的技能

MCP 技能通过一个写入一次（write-once）的注册表避免循环依赖：

```typescript
// src/skills/mcpSkillBuilders.ts
let builders: MCPSkillBuilders | null = null

export function registerMCPSkillBuilders(b: MCPSkillBuilders): void {
  builders = b
}

export function getMCPSkillBuilders(): MCPSkillBuilders {
  if (!builders) {
    throw new Error('MCP skill builders not registered')
  }
  return builders
}
```

注册发生在 `loadSkillsDir.ts` 的模块初始化末尾：

```typescript
// src/skills/loadSkillsDir.ts 末尾
registerMCPSkillBuilders({
  createSkillCommand,
  parseSkillFrontmatterFields,
})
```

> **设计洞察：写入一次注册表解决循环依赖**  
> MCP 技能的发现代码（`mcpSkills.ts`）需要调用 `createSkillCommand`，而 `createSkillCommand` 定义在 `loadSkillsDir.ts` 中。直接 import 会形成 `client.ts -> mcpSkills.ts -> loadSkillsDir.ts -> ... -> client.ts` 的循环。源码注释详细解释：动态 import 在 Bun 打包的二进制中会失败（路径解析指向 `/$bunfs/root/...`），而字面量动态 import 虽然可工作但会被 dep-cruiser 跟踪，引入大量新的循环违规。写入一次注册表是唯一可行的方案。

MCP 技能在 `getCommands` 流程之外单独管理，通过 `getMcpSkillCommands` 过滤：

```typescript
export function getMcpSkillCommands(
  mcpCommands: readonly Command[],
): readonly Command[] {
  if (feature('MCP_SKILLS')) {
    return mcpCommands.filter(
      cmd => cmd.type === 'prompt'
        && cmd.loadedFrom === 'mcp'
        && !cmd.disableModelInvocation,
    )
  }
  return []
}
```

---

## SkillTool：技能的模型调用接口

SkillTool 是一个标准的 Claude Code Tool，让模型可以主动调用技能。其核心字段：

```typescript
export const SkillTool = buildTool({
  name: 'Skill',
  inputSchema: z.object({
    skill: z.string().describe('The skill name'),
    args: z.string().optional().describe('Optional arguments'),
  }),
  
  // 验证：技能存在、类型为 prompt、未禁用模型调用
  async validateInput({ skill }, context) { ... },
  
  // 权限：检查 deny/allow 规则，安全属性自动放行
  async checkPermissions({ skill, args }, context) { ... },
  
  // 执行：inline 或 fork
  async call({ skill, args }, context, canUseTool, parentMessage, onProgress?) { ... },
})
```

### 两种执行模式

```mermaid
graph TD
    CALL["SkillTool.call()"] --> CHECK{command.context?}
    
    CHECK -->|"inline（默认）"| INLINE["processPromptSlashCommand"]
    INLINE --> INJECT["注入提示词到当前对话"]
    INJECT --> MODIFIER["contextModifier 修改工具/模型"]
    
    CHECK -->|fork| FORKED["executeForkedSkill"]
    FORKED --> PREPARE["prepareForkedCommandContext"]
    PREPARE --> AGENT["runAgent() 子 agent"]
    AGENT --> EXTRACT["extractResultText"]
    EXTRACT --> RETURN["返回结果文本"]
    
    style INLINE fill:#e6ffe6,stroke:#333
    style FORKED fill:#e6f3ff,stroke:#333
```

**inline 模式**（默认）：技能内容直接注入当前对话上下文，模型在原有对话中处理。通过 `contextModifier` 修改后续的 allowed tools 和 model override。

**fork 模式**：技能在一个独立的子 agent 中执行，拥有独立的 token 预算。适合重量级技能（如 `/simplify` 的三路并行 agent 分析）。

### 安全属性自动放行

SkillTool 维护了一个安全属性白名单。如果技能只使用这些属性，则自动放行无需用户确认：

```typescript
const SAFE_SKILL_PROPERTIES = new Set([
  'type', 'progressMessage', 'contentLength', 'argNames',
  'model', 'effort', 'source', 'name', 'description',
  // ... 其他安全属性
])

function skillHasOnlySafeProperties(command: Command): boolean {
  for (const key of Object.keys(command)) {
    if (SAFE_SKILL_PROPERTIES.has(key)) continue
    const value = (command as Record<string, unknown>)[key]
    if (value === undefined || value === null) continue
    if (Array.isArray(value) && value.length === 0) continue
    return false
  }
  return true
}
```

拥有 `allowedTools`、`hooks` 等敏感属性的技能需要用户显式授权。

---

## 技能列表的 Token 预算控制

SkillTool 的系统提示词中包含可用技能列表，但列表大小受到 token 预算控制：

```typescript
// src/tools/SkillTool/prompt.ts
export const SKILL_BUDGET_CONTEXT_PERCENT = 0.01  // 上下文窗口的 1%
export const CHARS_PER_TOKEN = 4
export const DEFAULT_CHAR_BUDGET = 8_000          // 200K 窗口的 1%

export const MAX_LISTING_DESC_CHARS = 250         // 单条描述上限
```

当技能数量过多超出预算时，`formatCommandsWithinBudget` 采用分级截断：

1. 先尝试完整描述
2. 如果超预算，bundled skills 保留完整描述，其余技能截断描述
3. 如果仍超预算，非 bundled 技能只保留名称

```typescript
export function formatCommandsWithinBudget(
  commands: Command[],
  contextWindowTokens?: number,
): string {
  const budget = getCharBudget(contextWindowTokens)
  
  // 尝试完整描述
  const fullTotal = fullEntries.reduce(...)
  if (fullTotal <= budget) return fullEntries.map(e => e.full).join('\n')
  
  // Bundled skills 保留完整描述，其余截断
  const maxDescLen = Math.floor(availableForDescs / restCommands.length)
  if (maxDescLen < MIN_DESC_LENGTH) {
    // 极端情况：非 bundled 只保留名称
    return commands.map((cmd, i) =>
      bundledIndices.has(i) ? fullEntries[i]!.full : `- ${cmd.name}`
    ).join('\n')
  }
  
  // 正常截断
  return commands.map((cmd, i) => {
    if (bundledIndices.has(i)) return fullEntries[i]!.full
    return `- ${cmd.name}: ${truncate(description, maxDescLen)}`
  }).join('\n')
}
```

---

## 去重策略

文件系统技能可能通过不同路径（如符号链接、重叠的父目录）加载同一个文件。系统使用 `realpath` 解析规范路径进行去重：

```typescript
async function getFileIdentity(filePath: string): Promise<string | null> {
  try {
    return await realpath(filePath)
  } catch {
    return null
  }
}
```

源码注释解释了为何不使用 inode：某些文件系统（虚拟/容器/NFS）报告不可靠的 inode 值（如始终返回 0），而 ExFAT 存在精度问题。`realpath` 是跨文件系统最可靠的方案。

---

## 本章小结

技能系统的设计体现了 Claude Code 对扩展性的深度思考：

- **四种来源**（bundled/file/dynamic/MCP）覆盖了从"编译期内置"到"运行时远程发现"的全部场景
- **条件激活**让路径特定的技能只在需要时出现，避免模型被不相关的技能列表分散注意力
- **token 预算控制**确保技能列表不会过度消耗宝贵的上下文窗口
- **写入一次注册表**优雅地解决了 MCP 技能的循环依赖问题，同时兼容 Bun bundler 的约束

---

[上一篇：4.2 命令注册与加载](./42-command-registry.md) | [下一篇：4.4 命令可用性与过滤](./44-command-availability.md)
