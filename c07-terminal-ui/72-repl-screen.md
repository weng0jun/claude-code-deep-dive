# 7.2 REPL 主界面: 输入框、消息列表与状态栏

`REPL.tsx` 是 Claude Code 的核心界面，一个 5005 行的 React 组件。它编排了消息历史展示、用户输入、权限弹窗、工具执行状态、会话管理等所有交互功能。本篇解析这个巨型组件的结构分层和关键子系统。

## 涉及的文件

| 文件 | 行数 | 职责 |
|------|------|------|
| `src/screens/REPL.tsx` | 5005 | REPL 主界面组件 |
| `src/screens/Doctor.tsx` | — | 诊断屏幕 |
| `src/screens/ResumeConversation.tsx` | — | 会话恢复屏幕 |
| `src/components/FullscreenLayout.tsx` | 636 | 全屏布局框架（ScrollBox + bottom slot） |
| `src/components/Messages.tsx` | 833 | 消息列表渲染 |
| `src/components/PromptInput/PromptInput.tsx` | ~600 | 输入框组件 |
| `src/components/VirtualMessageList.tsx` | — | 虚拟滚动消息列表 |
| `src/ink/components/AlternateScreen.tsx` | — | Alt screen 包装器 |
| `src/ink/components/ScrollBox.tsx` | — | 滚动容器 |

## 屏幕拓扑

Claude Code 有 3 个屏幕（screen），由 `App.tsx` 顶层路由：

```
App
 +-- Doctor       -- 诊断/健康检查
 +-- ResumeConversation -- 恢复已有会话
 +-- REPL         -- 主交互界面（本篇焦点）
```

REPL 本身根据 `isFullscreenEnvEnabled()` 决定是否包裹 `<AlternateScreen>`：

```typescript
// REPL.tsx 尾部
if (isFullscreenEnvEnabled()) {
  return (
    <AlternateScreen mouseTracking={isMouseTrackingEnabled()}>
      {mainReturn}
    </AlternateScreen>
  );
}
return mainReturn;
```

## FullscreenLayout 分区模型

全屏模式下，`FullscreenLayout` 将终端划分为 3 个纵向区域：

```mermaid
flowchart TB
    subgraph "FullscreenLayout"
        direction TB
        S["scrollable 区域<br/>(Messages + 工具输出)<br/>flexGrow=1, overflow=scroll"]
        O["overlay 区域<br/>(PermissionRequest)<br/>在 ScrollBox 内部尾部"]
        B["bottom 区域<br/>(Spinner / PromptInput / 状态栏)<br/>固定高度"]
    end
    S --> O
    O --> B
```

```typescript
// FullscreenLayout.tsx -- Props 结构
type Props = {
  scrollable: ReactNode;   // 消息列表
  bottom: ReactNode;       // 输入框 + spinner
  overlay?: ReactNode;     // 权限请求（在 scrollbox 内部）
  modal?: ReactNode;       // 斜杠命令对话框（绝对定位）
  bottomFloat?: ReactNode; // Companion 气泡浮层
  scrollRef?: RefObject<ScrollBoxHandle | null>;
  dividerYRef?: RefObject<number | null>;
};
```

`scrollable` 区域使用 `ScrollBox`（`src/ink/components/ScrollBox.tsx`）实现滚动，支持 `stickyScroll`（自动跟随底部）和手动滚动。`overlay` 渲染在 ScrollBox 内容尾部，这样用户可以在查看权限弹窗时向上滚动查看上下文。

> **设计洞察**: `FullscreenLayout` 将权限弹窗 (`overlay`) 放在 ScrollBox **内部**而非作为浮层覆盖，是一个关键的 UX 决策。终端没有浮动窗口，如果权限弹窗遮挡消息区，用户无法回溯上下文来做出决策。内部渲染让弹窗成为可滚动内容的一部分，用户可以自由翻阅历史。

## REPL 组件内部分层

REPL 的 5005 行代码可以按功能划分为 6 个逻辑层：

### 层 1: 状态声明（~行 300-800）

REPL 声明了大量 state 和 ref，驱动整个界面：

```typescript
// REPL.tsx -- 核心状态（教学化简化）
const [messages, setMessages] = useState<MessageType[]>([]);
const [inputValue, setInputValue] = useState('');
const [inputMode, setInputMode] = useState<PromptInputMode>('normal');
const [isLoading, setIsLoading] = useState(false);
const [toolUseConfirmQueue, setToolUseConfirmQueue] = useState<ToolUseConfirm[]>([]);
const [toolPermissionContext, setToolPermissionContext] = useState<ToolPermissionContext>(...);
const [isMessageSelectorVisible, setIsMessageSelectorVisible] = useState(false);
const [vimMode, setVimMode] = useState<VimMode>('insert');
```

### 层 2: Hook 编排（~行 800-1500）

REPL 调用了超过 50 个 hooks，覆盖功能包括：

| Hook 类别 | 代表性 Hooks | 作用 |
|-----------|-------------|------|
| 权限 | `useCanUseTool` | 工具使用权限决策 |
| 输入 | `useArrowKeyHistory`, `useHistorySearch` | 历史导航 |
| 显示 | `useLogMessages`, `useTerminalSize` | 消息日志、终端尺寸 |
| 会话 | `useAssistantHistory`, `useSessionBackgrounding` | 历史加载、后台会话 |
| IDE | `useIDEIntegration`, `useIdeSelection` | IDE 联动 |
| 通知 | `useNotifications`, `useTerminalNotification` | 通知管理 |
| MCP | `useMergedClients`, `useMergedTools` | MCP 客户端/工具合并 |
| 键绑定 | `useGlobalKeybindings`, `useCommandKeybindings` | 快捷键处理 |
| 反馈 | `useFeedbackSurvey`, `useSkillImprovementSurvey` | 反馈收集 |

### 层 3: 查询主循环（~行 1500-2500）

`onSubmit` 函数是 REPL 的核心——它组装上下文、调用 `query()` 发起 API 请求、处理流式响应：

```typescript
// REPL.tsx -- onSubmit 骨架（极度简化）
const onSubmit = useCallback(async (input: string) => {
  // 1. 准备消息
  const userMessage = createUserMessage(input);
  setMessages(prev => [...prev, userMessage]);

  // 2. 组装工具上下文
  const abortController = createAbortController();
  const context = getToolUseContext(messages, tools, abortController, model);

  // 3. 构建系统提示
  const systemPrompt = buildEffectiveSystemPrompt({ ... });

  // 4. 流式查询
  const stream = query({ messages, systemPrompt, tools, ... });
  for await (const event of stream) {
    handleMessageFromStream(event, setMessages, ...);
  }
}, [messages, tools, ...]);
```

### 层 4: 焦点管理与对话框路由（~行 2500-3500）

REPL 有一个 `focusedInputDialog` 状态，管理当前激活的对话框：

```typescript
// focusedInputDialog 的可能取值
type FocusedDialog =
  | null                  // 正常输入模式
  | 'message-selector'    // 消息选择器
  | 'ide-onboarding'      // IDE 引导
  | 'model-switch'        // 模型切换
  | 'effort-callout'      // Effort 提示
  | 'remote-callout'      // 远程模式提示
  | 'plugin-hint'         // 插件推荐
  | 'lsp-recommendation'  // LSP 推荐
  | 'desktop-upsell'      // 桌面版推广
  | 'cost-threshold'      // 费用阈值
  // ...
```

每个对话框独占焦点——其他对话框和 PromptInput 被抑制。

### 层 5: 底部区域渲染（~行 3500-4900）

bottom slot 的内容依据当前状态动态选择：

```mermaid
flowchart TD
    S{状态} -->|isLoading + 无 toolUseConfirm| SP["SpinnerWithVerb<br/>加载动画 + 动词"]
    S -->|toolUseConfirm 队列非空| PR["PermissionRequest<br/>权限弹窗"]
    S -->|hookPrompt 非空| PD["PromptDialog<br/>Hook 提示"]
    S -->|elicitation 非空| ED["ElicitationDialog<br/>MCP 交互"]
    S -->|workerPending 非空| WP["WorkerPendingPermission<br/>Swarm 工作者权限"]
    S -->|空闲 + 无对话框| PI["PromptInput<br/>用户输入框"]
    S -->|isExiting| EF["ExitFlow<br/>退出流程"]
```

### 层 6: 组装与返回（~行 4900-5005）

最终将所有区域组装为 `FullscreenLayout` 或直接 `Box` 布局：

```typescript
// REPL.tsx -- 组装结构（教学化简化）
const mainReturn = (
  <KeybindingSetup>
    <MCPConnectionManager>
      <FullscreenLayout
        scrollable={<Messages messages={messages} tools={tools} ... />}
        overlay={permissionOverlay}
        bottom={
          <Box flexDirection="column">
            {spinnerOrPermission}
            {promptInputOrDialog}
            {messageSelector}
          </Box>
        }
        modal={commandDialog}
        scrollRef={scrollRef}
      />
    </MCPConnectionManager>
  </KeybindingSetup>
);
```

## 消息列表渲染

`Messages.tsx`（833 行）将 `MessageType[]` 转换为可视消息行：

1. **消息规范化**: `normalizeMessages()` 将原始消息流转为 `NormalizedMessage[]`，合并流式分块
2. **折叠分组**: `collapseReadSearchGroups()` / `collapseHookSummaries()` 将连续的同类工具调用合并显示
3. **UI 重排**: `reorderMessagesInUI()` 确保视觉顺序合理（如 hook 结果紧跟触发消息）
4. **虚拟列表**: 全屏模式下使用 `VirtualMessageList`，通过 `useVirtualScroll` 只渲染视口内的消息行

消息组件头部使用 `React.memo` 包裹的 `LogoHeader`：

```typescript
// Messages.tsx -- Memo 优化
const LogoHeader = React.memo(function LogoHeader({ agentDefinitions }) {
  return (
    <OffscreenFreeze>
      <Box flexDirection="column" gap={1}>
        <LogoV2 />
        <StatusNotices agentDefinitions={agentDefinitions} />
      </Box>
    </OffscreenFreeze>
  );
});
```

> **设计洞察**: `LogoHeader` 被 `React.memo` 严格隔离，原因是：在长会话中（~2800 条消息），如果 Logo 节点在每次 Messages 重渲染时变脏，`render-node-to-output.ts` 的 `seenDirtyChild` 级联会禁用后续所有兄弟节点的 blit 优化，导致每帧 15 万+ 次 Cell 写入。这是一个实际遇到并修复的性能问题。

## 输入框子系统

`PromptInput` 组件（`src/components/PromptInput/PromptInput.tsx`）是一个复杂的受控输入框，支持：

| 功能 | 实现方式 |
|------|---------|
| 多行编辑 | `useTextInput` hook + Cursor 工具类 |
| 历史导航 | `useArrowKeyHistory` + `useHistorySearch` |
| 补全 | `useTypeahead` + `usePromptSuggestion` |
| Vim 模式 | `useVimInput` hook，normal/insert/visual 模式 |
| 图片粘贴 | `usePasteHandler` + `useClipboardImageHint` |
| 命令队列 | `useCommandQueue` + `PromptInputQueuedCommands` |
| 光标声明 | `useDeclaredCursor` 将逻辑光标映射到物理终端光标 |

输入流程：

```
键盘事件 -> App.tsx stdin handler -> parseMultipleKeypresses()
  -> useInput() 分发 -> useTextInput 处理编辑操作
  -> onChange(newValue) -> REPL setInputValue
  -> onSubmit(value) -> REPL onSubmit
```

## 状态栏与通知

底部区域除了输入框外，还包含多层通知和状态信息：

1. **Spinner**: `SpinnerWithVerb` 显示加载动画、当前动词（"Reading...", "Editing..."）、已用时间、token 计数
2. **反馈调查**: `FeedbackSurvey` 在对话结束后显示（不同条件触发不同调查）
3. **成本阈值**: `CostThresholdDialog` 在费用超过设定值时弹出
4. **空闲返回**: `IdleReturnDialog` 在长时间空闲后显示
5. **会话后台**: `SessionBackgroundHint` 提示后台会话选项
6. **AWS 认证**: `AwsAuthStatusBox` 显示 AWS Bedrock 认证状态

## Transcript 模式

按 `Ctrl+O` 切换 Transcript 模式，显示完整会话历史（包括被折叠的工具调用细节）。此模式下：

- `TranscriptModeFooter` 显示在底部，提供导航提示
- 支持 `n/N` 搜索导航
- `Ctrl+E` 切换"显示全部"/"折叠"
- 方向键滚动
- 虚拟滚动确保长会话的性能

```typescript
// REPL.tsx -- TranscriptModeFooter
function TranscriptModeFooter({ showAllInTranscript, virtualScroll, searchBadge }) {
  const toggleShortcut = useShortcutDisplay("app:toggleTranscript", "Global", "ctrl+o");
  return (
    <Text dimColor>
      Showing detailed transcript · {toggleShortcut} to toggle
      {virtualScroll ? ` · up/down scroll · home/end top/bottom` : ''}
    </Text>
  );
}
```

## 会话生命周期

REPL 管理完整的会话生命周期：

```
新建/恢复 -> 初始化(hooks + session start hooks)
  -> 主循环(输入 -> 查询 -> 工具执行 -> 显示)
  -> 退出(ExitFlow -> session end hooks -> unmount)
```

会话切换通过 `switchSession()` + `setMessages([])` 实现，保持同一个 REPL 实例。`useAssistantHistory` 处理历史会话的延迟加载。

---

**上一篇**: [7.1 Ink 渲染器](71-ink-renderer.md)
**下一篇**: [7.3 核心组件](73-key-components.md)
