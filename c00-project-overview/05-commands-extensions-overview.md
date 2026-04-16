# 0.5 命令与扩展概览 -- Commands & Extensions Overview

> 用户通过斜杠命令（`/compact`、`/commit`）与 Claude Code 交互，LLM 通过 SkillTool 调用技能。命令系统之上还有插件、MCP 和 Bridge 三种扩展机制，构成一个多层扩展架构。

## 涉及的文件

| 文件（完整路径） | 职责 | 规模 |
|------------------|------|------|
| `src/commands.ts` | 命令注册表：加载、过滤、查找 | 754 行 |
| `src/commands/` | 86 个命令目录 | ~86 目录 |
| `src/skills/` | 技能系统：bundled skills + 用户自定义 skills | ~20 文件 |
| `src/plugins/` | 插件系统：内置插件 + 第三方插件 | ~10 文件 |
| `src/services/mcp/` | MCP 服务器管理：连接、工具发现、资源读取 | ~20 文件 |
| `src/bridge/` | Bridge 系统：IDE 扩展（VS Code/JetBrains）双向通信 | ~10 文件 |

## 命令分类

Claude Code 的命令分为三种类型：

| 类型 | 说明 | 示例 |
|------|------|------|
| `local` | 本地执行，返回文本结果 | `/compact`, `/cost`, `/clear` |
| `local-jsx` | 本地执行，渲染 Ink UI | `/doctor`, `/config`, `/mcp` |
| `prompt` | 展开为 prompt 文本发送给 LLM | `/commit`, `/review`, 所有 Skills |

## 命令加载管线

命令来自 5 个来源，按优先级合并：

```
1. Bundled Skills     → getBundledSkills()        → 内置技能（remember, loop, simplify...）
2. Built-in Plugins   → getBuiltinPluginSkillCommands() → 内置插件的技能
3. Skill Dir          → getSkillDirCommands(cwd)  → ~/.claude/skills/ 用户自定义技能
4. Workflow Commands   → getWorkflowCommands(cwd) → feature('WORKFLOW_SCRIPTS') 工作流
5. Plugin Commands    → getPluginCommands()       → 第三方插件注册的命令
6. Built-in Commands  → COMMANDS()                → 86 个内置命令
```

```typescript
// src/commands.ts:449-468（简化）
const loadAllCommands = memoize(async (cwd: string): Promise<Command[]> => {
  const [skills, pluginCommands, workflowCommands] = await Promise.all([
    getSkills(cwd),              // ← 并行加载
    getPluginCommands(),
    getWorkflowCommands?.(cwd),
  ])

  return [
    ...bundledSkills,            // ← 优先级最高
    ...builtinPluginSkills,
    ...skillDirCommands,
    ...workflowCommands,
    ...pluginCommands,
    ...pluginSkills,
    ...COMMANDS(),               // ← 内置命令最后
  ]
})
```

## 四种扩展机制对比

| 机制 | 接入方式 | 工具/命令 | 适用场景 |
|------|---------|----------|---------|
| **Skills** | Markdown 文件放入 `~/.claude/skills/` | 注册为 `prompt` 类型命令，LLM 通过 SkillTool 调用 | 可复用的工作流模板（代码审查、提交规范等） |
| **Plugins** | npm 包，实现插件接口 | 注册命令 + 工具 | 重型扩展（需要代码逻辑的功能） |
| **MCP** | MCP 服务器配置（stdio/SSE） | 注册为 MCPTool，与内置工具平等对待 | 外部系统集成（数据库、API、IDE） |
| **Bridge** | IDE 扩展（VS Code/JetBrains） | 双向消息通道，不注册工具 | IDE 内嵌 Claude Code 面板 |

## Feature Gate 对命令的影响

约 15 个命令通过 `feature()` gate 控制，编译时决定是否包含：

```typescript
// src/commands.ts（示例）
const voiceCommand = feature('VOICE_MODE')
  ? require('./commands/voice/index.js').default
  : null                // ← 编译期被 Bun DCE 消除

const bridge = feature('BRIDGE_MODE')
  ? require('./commands/bridge/index.js').default
  : null
```

> **设计洞察 -- 命令的"可用性"是动态的**：`meetsAvailabilityRequirement()` 在每次 `getCommands()` 调用时重新评估（不 memoize），因为用户可能在会话中执行 `/login` 改变认证状态。重型加载（磁盘 I/O、动态 import）是 memoize 的，但可用性检查是实时的。

> **设计洞察 -- 技能发现是渐进式的**：除了启动时加载的静态技能，`getDynamicSkills()` 还能在文件操作过程中发现新技能（比如读到一个包含 `SKILL.md` 的目录）。这些动态技能被插入到插件技能和内置命令之间。

> **下一节**：[0.6 端到端数据流](./06-end-to-end-flow.md)
> 返回 [Chapter 0 目录](./README.md)
