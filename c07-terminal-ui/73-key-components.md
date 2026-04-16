# 7.3 核心组件: Permission 弹窗、Spinner、Diff 展示、Agent 进度、Markdown 渲染

Claude Code 的 389 个组件文件中，有一组核心组件承担了最关键的交互职责。本篇深入分析 5 类核心组件的设计与实现。

## 涉及的文件

| 文件 | 行数 | 职责 |
|------|------|------|
| `src/components/permissions/PermissionRequest.tsx` | ~200 | 权限请求路由器 |
| `src/components/permissions/PermissionDialog.tsx` | — | 通用权限对话框框架 |
| `src/components/permissions/BashPermissionRequest/` | — | Bash 命令权限弹窗 |
| `src/components/permissions/FileEditPermissionRequest/` | — | 文件编辑权限弹窗 |
| `src/components/permissions/FallbackPermissionRequest.tsx` | — | 通用回退权限弹窗 |
| `src/components/Spinner.tsx` | 561 | 加载动画 + 状态显示 |
| `src/components/Spinner/SpinnerAnimationRow.tsx` | — | 动画行渲染 |
| `src/components/Spinner/TeammateSpinnerTree.tsx` | — | 多 Agent 进度树 |
| `src/components/diff/DiffDialog.tsx` | — | Diff 对话框 |
| `src/components/diff/DiffDetailView.tsx` | — | Diff 详细视图 |
| `src/components/diff/DiffFileList.tsx` | — | Diff 文件列表 |
| `src/components/FileEditToolDiff.tsx` | — | 文件编辑 Diff 展示 |
| `src/components/AgentProgressLine.tsx` | ~100 | 单个 Agent 进度行 |
| `src/components/Markdown.tsx` | 235 | Markdown 流式渲染 |
| `src/components/MarkdownTable.tsx` | — | Markdown 表格渲染 |

## 1. Permission 弹窗系统

### 1.1 路由机制

`PermissionRequest.tsx` 是权限弹窗的路由器。它根据 `tool` 实例匹配对应的权限组件：

```typescript
// PermissionRequest.tsx -- 工具到权限组件的映射（教学化简化）
function permissionComponentForTool(tool: Tool): React.ComponentType<PermissionRequestProps> {
  switch (tool) {
    case FileEditTool:     return FileEditPermissionRequest;
    case FileWriteTool:    return FileWritePermissionRequest;
    case BashTool:         return BashPermissionRequest;
    case PowerShellTool:   return PowerShellPermissionRequest;
    case WebFetchTool:     return WebFetchPermissionRequest;
    case NotebookEditTool: return NotebookEditPermissionRequest;
    case ExitPlanModeV2Tool: return ExitPlanModePermissionRequest;
    case EnterPlanModeTool:  return EnterPlanModePermissionRequest;
    case SkillTool:        return SkillPermissionRequest;
    case AskUserQuestionTool: return AskUserQuestionPermissionRequest;
    case GlobTool:
    case GrepTool:
    case FileReadTool:     return FilesystemPermissionRequest;
    default:               return FallbackPermissionRequest;
  }
}
```

当前支持 13 种专用权限组件 + 1 个通用回退组件，共 14 种权限 UI 路径。

### 1.2 权限请求类型

每个权限弹窗接收标准化的 Props：

```typescript
// PermissionRequest.tsx -- 通用 Props
export type PermissionRequestProps = {
  tool: Tool;
  input: AnyObject;
  toolUseContext: ToolUseContext;
  assistantMessage: AssistantMessage;
  toolUseID: string;
  onAllow: (updatedInput?: AnyObject) => void;
  onDeny: (reason?: string) => void;
  onAlwaysAllow: (permissionUpdate: PermissionUpdate) => void;
  // Worker 模式下的标记
  workerBadgeProps?: WorkerBadgeProps;
};
```

### 1.3 权限确认队列

REPL 维护一个 `toolUseConfirmQueue` 队列。当多个工具同时请求权限时，弹窗按队列顺序展示，一次只显示一个：

```typescript
// REPL 中的队列消费（简化）
const currentConfirm = toolUseConfirmQueue[0];
if (currentConfirm) {
  const Component = permissionComponentForTool(currentConfirm.tool);
  return <Component {...currentConfirm} />;
}
```

用户可以通过以下方式响应：

| 操作 | 键绑定 | 效果 |
|------|--------|------|
| Allow | `y` / Enter | 允许本次 |
| Deny | `n` / Esc | 拒绝本次 |
| Always Allow | `a` | 持久化允许规则（写入配置） |
| Allow for session | 取决于组件 | 会话级允许 |

> **设计洞察**: 权限弹窗放在 `FullscreenLayout` 的 `overlay` slot 而非 `bottom` slot，这意味着它渲染在 ScrollBox 内部的尾部。用户在面对权限决策时可以向上滚动查看 Claude 的推理过程和之前的上下文，而不是被一个覆盖整个屏幕的模态框阻断。这对于 Bash 命令权限审批尤为重要——用户需要确认命令与前文描述一致。

### 1.4 Bash 权限弹窗

`BashPermissionRequest` 是最复杂的权限组件，因为它需要：

1. 展示待执行的 shell 命令（语法高亮）
2. 显示命令的工作目录
3. 提供 "Allow for this directory" 等粒度选项
4. 与 auto-mode classifier 集成（自动批准低风险命令）
5. 权限超时通知（`useNotifyAfterTimeout`）

## 2. Spinner 加载状态

### 2.1 组件结构

`SpinnerWithVerb` 是加载状态的主组件，它根据上下文选择不同的渲染模式：

```mermaid
flowchart TD
    SWV["SpinnerWithVerb"] -->|isBriefOnly| BS["BriefSpinner<br/>极简模式"]
    SWV -->|正常| SWI["SpinnerWithVerbInner<br/>完整模式"]
    SWI --> SAR["SpinnerAnimationRow<br/>动画字符行"]
    SWI --> TST["TeammateSpinnerTree<br/>多 Agent 进度树"]
    SWI --> TL["TaskListV2<br/>任务清单"]
    SWI --> MR["MessageResponse<br/>流式响应预览"]
```

### 2.2 动画实现

Spinner 使用一组字符帧实现旋转动画：

```typescript
// Spinner.tsx
const DEFAULT_CHARACTERS = getDefaultCharacters();
const SPINNER_FRAMES = [...DEFAULT_CHARACTERS, ...[...DEFAULT_CHARACTERS].reverse()];
// 产生一个先正序再反序的"呼吸"动画
```

动画由 `useAnimationFrame` hook 驱动，以 `SHIMMER_INTERVAL_MS` 间隔更新。Shimmer 效果使用 `computeShimmerSegments()` 将一段文本分割为高亮/非高亮段。

### 2.3 状态信息

Spinner 显示丰富的实时信息：

```typescript
// Spinner.tsx -- Props
type Props = {
  mode: SpinnerMode;                    // 动画模式
  loadingStartTimeRef: RefObject<number>; // 加载开始时间
  totalPausedMsRef: RefObject<number>;  // 总暂停时间
  spinnerTip?: string;                  // 提示文本（如 tips）
  responseLengthRef: RefObject<number>; // 响应长度
  verbose: boolean;                     // 是否显示详细信息
  hasActiveTools?: boolean;             // 是否有工具在执行
  leaderIsIdle?: boolean;               // Leader 是否空闲
};
```

完整模式下，Spinner 行包含：
- 旋转动画字符
- 当前动词（"Thinking", "Reading files", "Editing"...）
- 已用时间
- Token 使用量
- Effort 级别后缀
- 模型名称（verbose 模式）

### 2.4 Agent 进度树

当 Claude 使用 Agent 工具（子代理）时，`TeammateSpinnerTree` 展示树形进度：

```
Thinking (12s, 3.2K tokens)
+-- agent:code-reviewer -- Reviewing auth module (5 tools, 1.2K tokens)
+-- agent:test-writer -- Writing tests (3 tools, 800 tokens) -- Done
```

## 3. Diff 展示系统

### 3.1 文件编辑 Diff

`FileEditToolDiff.tsx` 在 Claude 编辑文件后展示变更内容。它支持两种渲染模式：

| 模式 | 触发条件 | 展示方式 |
|------|---------|---------|
| 内联 Diff | 文件变更较小 | 直接在消息流中显示 +/- 行 |
| 详细视图 | 用户按 `v` 展开 | `DiffDetailView` 全屏展示 |

### 3.2 Diff 组件族

```
diff/
+-- DiffDialog.tsx      -- 对话框容器（全屏模式下作为 modal）
+-- DiffDetailView.tsx  -- 详细 diff 视图（side-by-side 或 unified）
+-- DiffFileList.tsx    -- 多文件变更列表
```

`useDiffData` hook 负责获取 diff 数据：读取文件的 before/after 版本，计算差异。`useDiffInIDE` hook 支持将 diff 发送到 IDE 展示。

## 4. Agent 进度行

`AgentProgressLine` 是一个紧凑的进度指示组件，用于展示子 Agent 的执行状态：

```typescript
// AgentProgressLine.tsx -- Props
type Props = {
  agentType: string;         // Agent 类型标识
  description?: string;      // 任务描述
  name?: string;             // Agent 名称
  toolUseCount: number;      // 已执行工具数
  tokens: number | null;     // Token 消耗
  isLast: boolean;           // 是否为列表最后一项（影响树形字符）
  isResolved: boolean;       // 是否已完成
  isError: boolean;          // 是否出错
  isAsync?: boolean;         // 是否异步执行
  lastToolInfo?: string | null; // 最后执行的工具信息
};
```

渲染格式：

```
+-- code-reviewer -- Reviewing changes (5 tools, 1.2K tokens)
L-- test-writer -- Done (3 tools, 800 tokens)
```

树形连接符使用 Unicode box-drawing 字符：`isLast ? "\u2514\u2500" : "\u251C\u2500"`。

状态文本的决定逻辑：

```typescript
// AgentProgressLine.tsx -- 状态文本
const statusText = () => {
  if (!isResolved) return lastToolInfo || "Initializing...";
  if (isBackgrounded) return taskDescription ?? "Running in the background";
  return "Done";
};
```

## 5. Markdown 渲染

### 5.1 流式 Markdown

`StreamingMarkdown` 是 Claude 响应文本的主要渲染组件。它将 Markdown 文本解析为 token 树，然后用 Ink 的 `<Box>` 和 `<Text>` 组件渲染到终端。

```typescript
// Markdown.tsx -- 核心结构
export function StreamingMarkdown({ children, dimColor }: Props) {
  const tokens = cachedLexer(children);
  // 对每个 token 调用 formatToken() 转为 React 元素
  return <Box flexDirection="column">{formatted}</Box>;
}
```

### 5.2 解析优化

Markdown 解析（`marked.lexer`）是性能热点（长内容约 3ms），因此有 3 层优化：

**快速路径检测**:
```typescript
// Markdown.tsx -- 快速路径
const MD_SYNTAX_RE = /[#*`|[>\-_~]|\n\n|^\d+\. |\n\d+\. /;
function hasMarkdownSyntax(s: string): boolean {
  // 只检查前 500 字符
  return MD_SYNTAX_RE.test(s.length > 500 ? s.slice(0, 500) : s);
}
```

如果内容不包含 Markdown 语法字符，直接返回单个 paragraph token，跳过完整的 GFM 解析。

**模块级缓存**:
```typescript
// Markdown.tsx -- Token 缓存
const TOKEN_CACHE_MAX = 500;
const tokenCache = new Map<string, Token[]>();

function cachedLexer(content: string): Token[] {
  if (!hasMarkdownSyntax(content)) {
    // 快速路径：直接构造 paragraph token
    return [{ type: 'paragraph', raw: content, text: content, tokens: [...] }];
  }
  const key = hashContent(content);
  const hit = tokenCache.get(key);
  if (hit) {
    // MRU 提升：避免 FIFO 驱逐正在查看的消息
    tokenCache.delete(key);
    tokenCache.set(key, hit);
    return hit;
  }
  // ... 解析并缓存
}
```

> **设计洞察**: Token 缓存使用内容哈希而非完整字符串作为 key。这是因为一个实际的 RSS 回归（#24180）：早期版本用完整内容做 key，在 turn 50 到 turn 99 的长会话中，缓存同时持有 key（完整内容）和 value（tokens 中的 raw/text 也含完整内容），导致每条消息占用约 4 倍内存。切换到哈希 key 后，内存占用大幅下降。

**useMemo 与模块缓存的互补**: React 的 `useMemo` 在组件卸载后失效，而虚拟滚动会频繁卸载/重挂载消息组件。模块级的 `tokenCache` 跨挂载周期持久化，避免了滚动回到之前消息时的重复解析。

### 5.3 代码块语法高亮

代码块渲染使用 `@anthropic/cli-highlight` 进行语法高亮，通过 `Suspense` 实现异步加载：

```typescript
// Markdown.tsx -- 代码块（教学化简化）
const highlight = use(getCliHighlightPromise());
const highlighted = highlight(code, { language });
return <Ansi>{highlighted}</Ansi>;
```

`<Ansi>` 组件是 `src/ink/Ansi.tsx` 提供的 ANSI 转义码透传组件，直接将 highlight 库输出的 ANSI 颜色码渲染到终端。

### 5.4 Markdown 表格

`MarkdownTable` 处理 GFM 表格的终端渲染，需要解决列宽对齐问题——终端中 CJK 字符占 2 列宽，需要使用 `stringWidth()` 而非 `.length` 计算。

## 组件间的数据流

```mermaid
flowchart TB
    REPL["REPL.tsx"] -->|messages| MSG["Messages.tsx"]
    REPL -->|toolUseConfirmQueue| PR["PermissionRequest"]
    REPL -->|isLoading + refs| SP["SpinnerWithVerb"]
    REPL -->|inputValue| PI["PromptInput"]

    MSG -->|NormalizedMessage| MR["MessageRow"]
    MR -->|assistant text| MD["StreamingMarkdown"]
    MR -->|tool result| DIFF["FileEditToolDiff"]
    MR -->|agent status| APL["AgentProgressLine"]

    PR -->|onAllow/onDeny| REPL
    PI -->|onSubmit| REPL
```

所有核心组件通过 REPL 的 state/props 单向流动，没有跨组件的直接通信。权限决策结果通过回调函数上报，REPL 据此更新 `toolUseConfirmQueue` 并恢复工具执行。

---

**上一篇**: [7.2 REPL 主界面](72-repl-screen.md)
**下一篇**: [7.4 React Hooks 体系](74-hooks-system.md)
