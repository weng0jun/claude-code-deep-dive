# Chapter 4: 命令与技能系统

> 斜杠命令和 Skill 如何加载和执行？

本章剖析 Claude Code 的命令注册表与技能系统。从 `src/commands.ts`（754 行）出发，深入 86 个命令目录和 17 个 bundled skill 文件，揭示命令从注册到可见、从匹配到执行的完整生命周期。

---

## 文章索引

| # | 文件 | 标题 | 核心内容 |
|---|------|------|----------|
| 4.1 | [41-command-types.md](./41-command-types.md) | 命令类型与接口 | local / local-jsx / prompt 三种类型，Command 接口定义，CommandBase 公共基座 |
| 4.2 | [42-command-registry.md](./42-command-registry.md) | 命令注册与加载 | COMMANDS() memoize，Feature Gate DCE，loadAllCommands 聚合，缓存失效策略 |
| 4.3 | [43-skill-system.md](./43-skill-system.md) | 技能系统 | bundled / file / dynamic / MCP 四种技能来源，SkillTool 调用流程，token 预算控制 |
| 4.4 | [44-command-availability.md](./44-command-availability.md) | 命令可用性与过滤 | meetsAvailabilityRequirement，REMOTE_SAFE_COMMANDS，BRIDGE_SAFE_COMMANDS |

---

## 关键文件速查

| 文件路径 | 行数 | 角色 |
|----------|------|------|
| `src/commands.ts` | 754 | 命令注册表主文件 |
| `src/types/command.ts` | 217 | Command 类型系统集中定义 |
| `src/skills/loadSkillsDir.ts` | 1086 | 文件系统技能加载与动态发现 |
| `src/skills/bundledSkills.ts` | 220 | 内置技能注册表 |
| `src/skills/bundled/index.ts` | 79 | 内置技能初始化调度 |
| `src/skills/mcpSkillBuilders.ts` | 44 | MCP 技能构建器注册表 |
| `src/tools/SkillTool/SkillTool.ts` | 1108 | SkillTool 工具实现 |
| `src/tools/SkillTool/prompt.ts` | 241 | 技能列表生成与 token 预算 |
| `src/commands/` | 86 个目录 + 15 个独立文件 | 命令实现 |
| `src/skills/bundled/` | 17 个文件 | 内置技能实现 |

---

## 本章设计主题

- **Registry Pattern**：命令和技能通过集中注册表管理，支持多来源合并与优先级排序
- **Feature Gate DCE**：`bun:bundle` 的 `feature()` 在编译期消除不需要的命令代码
- **Lazy Require**：三层懒加载（编译期 / 首次调用 / 用户触发）最小化启动开销
- **memoize 缓存**：lodash memoize 缓存磁盘 I/O 密集的加载结果，但过滤逻辑保持无缓存以响应运行时状态变更

---

## 与相邻章节的关系

- **c03 工具系统**：SkillTool 作为一个标准 Tool 在 c03 的工具注册表中注册；本章从 SkillTool 的视角深入技能的加载与调用逻辑
- **c05 服务层**：MCP Skills 的 SKILL.md 内容通过 MCP 服务连接获取，具体的 MCP 协议细节在 c05 覆盖

---

## 推荐阅读顺序

1. 先读 [4.1 命令类型与接口](./41-command-types.md) 建立类型系统的心智模型
2. 再读 [4.2 命令注册与加载](./42-command-registry.md) 理解命令如何汇聚
3. 然后读 [4.3 技能系统](./43-skill-system.md) 深入技能的四种来源
4. 最后读 [4.4 命令可用性与过滤](./44-command-availability.md) 理解过滤与安全边界
