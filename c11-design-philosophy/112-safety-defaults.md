# 11.2 安全默认与信任边界 -- Safety Defaults & Trust Boundaries

> Claude Code 面临一个独特的挑战：它是一个 AI 驱动的工具，能读写文件、执行命令、访问网络。如何让它足够强大以完成复杂任务，同时防止意外或恶意行为？答案是 fail-closed 设计哲学——默认拒绝一切，逐步授予信任。

## 涉及的文件

| 文件（完整路径） | 职责 | 规模 |
|------------------|------|------|
| `src/Tool.ts` | 工具接口，定义 fail-closed 默认值 | 792 行 |
| `src/tools.ts` | 工具注册表，deny rule 过滤 | 389 行 |
| `src/hooks/toolPermission/` | 权限检查 Hook 链 | ~10 文件 |
| `src/utils/permissions/permissions.ts` | 权限规则匹配 | ~300 行 |
| `src/types/permissions.ts` | 权限类型定义（7 种 PermissionMode） | ~100 行 |

## fail-closed 原则

Claude Code 的安全模型基于一个核心原则：**不声明安全就默认不安全**。

### 工具级 fail-closed

每个工具通过两个属性声明自己的安全等级：

```typescript
// src/Tool.ts（概念简化）
interface Tool {
  isConcurrencySafe(): boolean  // 默认 false → 不并行执行
  isReadOnly(): boolean          // 默认 false → 需要权限确认
}
```

`buildTool()` 工厂函数的默认值：

```typescript
// src/Tool.ts（简化）
function buildTool(config) {
  return {
    isConcurrencySafe: config.isConcurrencySafe ?? (() => false),  // ← fail-closed
    isReadOnly: config.isReadOnly ?? (() => false),                  // ← fail-closed
    // ...
  }
}
```

**效果**：如果开发者忘记声明 `isConcurrencySafe`，工具不会被并行执行（慢但安全）。如果忘记声明 `isReadOnly`，工具每次执行都需要用户确认（烦但安全）。

| 遗忘的声明 | 最坏后果 | 如果默认相反 |
|-----------|---------|-------------|
| `isConcurrencySafe` 未声明 | 工具串行执行，速度慢 | 并行执行可能导致竞态条件 |
| `isReadOnly` 未声明 | 每次都弹权限确认 | 悄悄修改文件系统 |

### 权限级 fail-closed

7 种权限模式中，大多数默认行为是"问用户"：

```
PermissionMode:
  default     → 每次工具调用都问用户（最安全）
  plan        → 只允许只读工具，其他都问
  auto        → 按 CLAUDE.md 配置自动决策，未配置的问用户
  bypassPermissions → 绕过用户确认，但 deny rule 和 safetyCheck 仍生效
```

即使在最宽松的 `bypassPermissions` 模式下，deny rule 也不会被绕过：

```typescript
// 概念简化：bypassPermissions 不是真正的"绕过一切"
if (denyRule) return 'deny'           // ← deny rule 始终生效
if (safetyCheck) return 'ask_user'    // ← 安全检查始终生效
if (mode === 'bypassPermissions') return 'allow'  // ← 才到这一步
```

## 信任边界

Claude Code 的信任模型划分了明确的边界：

```mermaid
graph TB
    subgraph "完全信任"
        SYS["System Prompt<br/>（Anthropic 控制）"]
    end

    subgraph "有条件信任"
        CLAUDE_MD["CLAUDE.md<br/>（用户/项目控制）"]
        USER["用户输入<br/>（交互式确认）"]
    end

    subgraph "不信任"
        LLM["LLM 输出<br/>（每个工具调用都检查权限）"]
        MCP["MCP 工具<br/>（外部服务器提供）"]
        WEB["Web 内容<br/>（可能包含 prompt injection）"]
    end

    SYS -->|"安全指令"| LLM
    CLAUDE_MD -->|"允许规则"| LLM
    USER -->|"逐次确认"| LLM

    classDef trust fill:#c8e6c9
    classDef conditional fill:#fff9c4
    classDef untrust fill:#ffcdd2

    class SYS trust
    class CLAUDE_MD,USER conditional
    class LLM,MCP,WEB untrust
```

### 信任层级

| 来源 | 信任级别 | 能做什么 |
|------|---------|---------|
| System Prompt | 完全信任 | 定义安全规则和行为准则 |
| CLAUDE.md | 有条件信任 | 配置 allowedTools、deny rules |
| 用户交互 | 有条件信任 | 逐次确认工具执行 |
| LLM 输出 | 不信任 | 每个 tool_use 都经过权限检查 |
| MCP 工具 | 不信任 | 同样经过权限检查 + deny rule 过滤 |
| Web 内容 | 不信任 | 工具结果可能包含 prompt injection，系统有检测机制 |

### deny rule 的不对称设计

allow 规则需要精确匹配（工具名 + 参数模式），deny 规则支持宽泛匹配：

```
allow: "Edit" + { file_path: "src/**" }     → 只允许编辑 src/ 下的文件
deny:  "mcp__server"                          → 禁用该 MCP 服务器的所有工具
```

**原理**：allow 的过度宽泛会导致意外的权限泄露。deny 的过度宽泛最多导致功能不可用。安全性优先于便利性。

## Sandbox 模式

当启用 Sandbox 时，BashTool 的命令在受限环境中执行：

- 文件系统：只能访问项目目录
- 网络：受限或禁用
- 进程：不能执行特权操作

Sandbox 的启用判定也遵循 fail-closed：

```
是否启用 Sandbox？
  ├── 用户显式设置 → 按设置执行
  ├── 检测到支持的沙箱运行时 → 自动启用
  └── 无法确定 → 当作未沙箱化，权限检查更严格
```

> **设计洞察 -- "遗忘即安全"原则**：fail-closed 的核心价值不在于"正确的代码更安全"，而在于"遗忘的代码也安全"。每个新工具的开发者不需要记住设置安全属性——默认值已经是最安全的。这把安全性从"每个开发者的责任"变成了"框架的保证"。

> **设计洞察 -- 权限是"减法"而非"加法"**：系统默认拒绝一切，然后通过 allow 规则逐步开放。这与传统的 RBAC（默认允许，通过 deny 限制）相反。减法模型意味着新功能上线时天然受限，不会因为忘记添加 deny 规则而暴露。

> **设计洞察 -- 决策框架优于规则清单**：Claude Code 的 System Prompt 不是穷举禁止的命令（`rm -rf`、`git push --force`），而是教 LLM 评估"可逆性"和"影响范围"。规则总有遗漏，但框架可以覆盖未知场景。这种方法在 LLM 安全领域是独特的——利用 LLM 自身的推理能力来判断安全性。

> **下一节**：[11.3 性能工程](./113-performance-engineering.md)
> 返回 [Chapter 11 目录](./README.md) | 返回 [全局总览](../c00-project-overview/README.md)
