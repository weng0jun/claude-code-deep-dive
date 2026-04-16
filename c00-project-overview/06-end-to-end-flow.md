# 0.6 端到端数据流 -- End-to-End Data Flow

> 本节追踪一次完整的用户交互：从输入"帮我修改 README.md"到文件被修改并显示结果，数据如何在 Claude Code 的各层之间流转。

## 涉及的文件

| 文件（完整路径） | 职责 | 规模 |
|------------------|------|------|
| `src/screens/REPL.tsx` | 主交互界面，接收用户输入 | ~800 行 |
| `src/QueryEngine.ts` | 会话查询引擎，组装 prompt 并发起查询 | 1,295 行 |
| `src/query.ts` | 核心 Query Loop | 1,729 行 |
| `src/services/api/claude.ts` | Anthropic API 客户端 | ~400 行 |
| `src/services/tools/toolExecution.ts` | 工具执行 | ~600 行 |
| `src/hooks/toolPermission/` | 权限检查 | ~10 文件 |
| `src/tools/FileReadTool/` | 文件读取工具 | ~200 行 |
| `src/tools/FileEditTool/` | 文件编辑工具 | ~300 行 |

## 完整数据流

```mermaid
sequenceDiagram
    participant User as 用户终端
    participant REPL as REPL.tsx
    participant QE as QueryEngine.ts
    participant Q as query.ts
    participant API as Anthropic API
    participant Perm as 权限系统
    participant Tool as FileEditTool

    User->>REPL: 输入 "帮我修改 README.md 的标题"
    REPL->>QE: processUserInput(message)

    Note over QE: 1. 检查是否是斜杠命令（不是）
    Note over QE: 2. 组装 System Prompt
    Note over QE: 3. 收集上下文（CLAUDE.md, git 状态）

    QE->>Q: query(messages, tools, systemPrompt)

    loop Query Loop
        Q->>API: messages.create（流式）
        API-->>Q: stream: text_delta "我来读取..."
        Q-->>REPL: yield 文本 → 渲染到终端

        API-->>Q: stream: tool_use {name: "Read", args: {file: "README.md"}}
        Q->>Perm: checkPermission("Read", args)
        Perm-->>Q: allowed（Read 是只读工具，自动允许）
        Q->>Tool: FileReadTool.call({file: "README.md"})
        Tool-->>Q: {content: "# Old Title\n..."}

        Note over Q: 将工具结果追加到 messages[]
        Q->>API: messages.create（含工具结果）

        API-->>Q: stream: text_delta "我来修改标题..."
        API-->>Q: stream: tool_use {name: "Edit", args: {file, old, new}}
        Q->>Perm: checkPermission("Edit", args)
        Perm->>User: "Allow Edit to README.md?" [Y/n]
        User-->>Perm: Y
        Perm-->>Q: allowed
        Q->>Tool: FileEditTool.call({file, old_string, new_string})
        Tool-->>Q: {success: true}

        Q->>API: messages.create（含编辑结果）
        API-->>Q: stream: text_delta "已完成修改"
        API-->>Q: stream: end_turn
    end

    Q-->>QE: 返回最终消息
    QE-->>REPL: 更新消息历史
    REPL-->>User: 显示完成信息
```

## 数据流关键节点

### 1. 用户输入处理

用户输入先经过 `processUserInput()` 判断类型：

```
用户输入
  ├── 以 "/" 开头 → 斜杠命令处理（不走 LLM）
  ├── 以 "!" 开头 → 直接执行 Shell 命令
  └── 其他文本   → 构造 UserMessage → 进入 Query Loop
```

### 2. System Prompt 组装

每次查询前，System Prompt 由多个来源拼接：

```
System Prompt =
  ├── 核心指令（身份、行为准则、安全规则）
  ├── 工具描述（42 个工具的 JSON Schema）
  ├── 用户上下文（CLAUDE.md 内容）
  ├── 系统上下文（git 状态、日期）
  ├── 技能列表（可用的 Skills 描述）
  └── 记忆文件（auto memory 内容）
```

### 3. 权限检查

每次工具调用前都经过权限系统：

| 工具属性 | 权限行为 |
|----------|---------|
| `isReadOnly() = true` | 自动允许（如 FileReadTool、GlobTool） |
| `isReadOnly() = false` | 需要用户确认或匹配允许规则 |
| 被 deny rule 匹配 | 直接拒绝 |
| `auto` 权限模式 | 按 CLAUDE.md 中的 allowedTools 配置自动决策 |

### 4. 工具执行与并发

当 LLM 一次返回多个 `tool_use` block 时，工具执行引擎根据 `isConcurrencySafe()` 决定是否并行：

```
多个 tool_use blocks
  ├── 全部 isConcurrencySafe = true → 并行执行
  ├── 混合 → 并发安全的并行，不安全的串行
  └── 全部 isConcurrencySafe = false → 串行执行
```

> **设计洞察 -- Query Loop 是"事件驱动"的**：Query Loop 不是简单的请求-响应，而是一个事件驱动循环。API 返回的每个 stream event 都可能触发不同的动作（渲染文本、执行工具、触发压缩）。这种设计让 Claude Code 能在单次用户交互中完成复杂的多步骤任务。

> **设计洞察 -- 权限是"可学习"的**：用户对权限请求的允许/拒绝会被记录。在 `auto` 模式下，系统会学习用户的偏好，逐步减少不必要的权限弹窗。这是 CLI 工具"越用越顺手"的关键。

> 返回 [Chapter 0 目录](./README.md) | 返回 [全局总览](./README.md)
