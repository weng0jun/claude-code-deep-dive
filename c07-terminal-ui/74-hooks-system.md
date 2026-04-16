# 7.4 React Hooks 体系: useCanUseTool、useVirtualScroll、useTextInput 等核心 Hooks

Claude Code 的 `src/hooks/` 目录包含 104 个 hook 文件，加上 `src/ink/hooks/` 中的 12 个内部 hook，共同构建了整个应用的状态管理和副作用处理层。本篇按功能域分析核心 hooks 的设计。

## 涉及的文件

| 文件 | 行数 | 职责 |
|------|------|------|
| `src/hooks/useCanUseTool.tsx` | 203 | 工具使用权限决策 |
| `src/hooks/toolPermission/PermissionContext.ts` | — | 权限上下文工厂 |
| `src/hooks/toolPermission/handlers/interactiveHandler.ts` | — | 交互式权限处理 |
| `src/hooks/toolPermission/handlers/swarmWorkerHandler.ts` | — | Swarm 工作者权限处理 |
| `src/hooks/toolPermission/handlers/coordinatorHandler.ts` | — | 协调者权限处理 |
| `src/hooks/toolPermission/permissionLogging.ts` | — | 权限决策日志 |
| `src/hooks/useVirtualScroll.ts` | 721 | 虚拟滚动引擎 |
| `src/hooks/useTextInput.ts` | 529 | 文本编辑输入处理 |
| `src/hooks/useInputBuffer.ts` | 132 | 输入缓冲区（防抖合并） |
| `src/hooks/useTerminalSize.ts` | 15 | 终端尺寸上下文消费 |
| `src/hooks/useLogMessages.ts` | 119 | 消息日志持久化 |
| `src/hooks/useExitOnCtrlCD.ts` | 95 | Ctrl+C/D 退出检测 |
| `src/hooks/useGlobalKeybindings.tsx` | — | 全局键绑定注册 |
| `src/hooks/useCommandKeybindings.tsx` | — | 命令键绑定注册 |
| `src/hooks/useArrowKeyHistory.tsx` | — | 方向键历史导航 |
| `src/hooks/useHistorySearch.ts` | — | 历史搜索 (Ctrl+R) |
| `src/hooks/useSettings.ts` | — | 设置读取 |
| `src/hooks/useDiffData.ts` | — | Diff 数据获取 |
| `src/hooks/useElapsedTime.ts` | — | 经过时间计算 |
| `src/hooks/useBlink.ts` | — | 闪烁动画 |
| `src/ink/hooks/use-input.ts` | — | 键盘输入分发 |
| `src/ink/hooks/use-declared-cursor.ts` | — | 原生光标位置声明 |
| `src/ink/hooks/use-animation-frame.ts` | — | 动画帧 |
| `src/ink/hooks/use-search-highlight.ts` | — | 搜索高亮 |
| `src/ink/hooks/use-selection.ts` | — | 文本选择 |
| `src/ink/hooks/use-terminal-viewport.ts` | — | 终端视口 |
| `src/ink/hooks/use-tab-status.ts` | — | 标签页状态 |

## Hook 功能域分布

```mermaid
pie title "104 个 Hook 文件的功能分布"
    "UI/输入" : 22
    "权限/工具" : 8
    "会话/状态" : 15
    "IDE 集成" : 8
    "通知" : 14
    "MCP/插件" : 7
    "Swarm/Agent" : 6
    "其他" : 24
```

## 1. useCanUseTool -- 权限决策引擎

`useCanUseTool` 是连接工具执行与权限 UI 的核心 hook。它返回一个 `CanUseToolFn`，在每次工具调用前被调用。

### 决策流程

```mermaid
flowchart TD
    A["工具请求<br/>canUseTool(tool, input)"] --> B{"hasPermissionsToUseTool()"}
    B -->|"allow"| C["立即返回 allow<br/>+ 记录日志"]
    B -->|"deny"| D["直接拒绝<br/>+ 拒绝消息"]
    B -->|"ask"| E{"运行模式?"}
    E -->|"交互式"| F["interactiveHandler<br/>弹窗等待用户决策"]
    E -->|"Swarm worker"| G["swarmWorkerHandler<br/>发送到 Leader 等待"]
    E -->|"Coordinator"| H["coordinatorHandler<br/>协调者逻辑"]
    F --> I["resolve(decision)"]
    G --> I
    H --> I
```

### 权限上下文构建

```typescript
// toolPermission/PermissionContext.ts -- 构建权限上下文（教学化简化）
export function createPermissionContext(
  tool: Tool, input: Record<string, unknown>,
  toolUseContext: ToolUseContext, assistantMessage: AssistantMessage,
  toolUseID: string, setToolPermissionContext: Setter,
  queueOps: PermissionQueueOps
) {
  return {
    tool, input, toolUseContext,
    messageId: assistantMessage.message.id,
    toolUseID,

    resolveIfAborted(resolve: ResolveFn): boolean {
      if (toolUseContext.abortController.signal.aborted) {
        resolve({ behavior: 'deny', reason: 'aborted' });
        return true;
      }
      return false;
    },

    logDecision(decision: PermissionLogEntry) {
      logPermissionDecision({ tool, input, toolUseContext, messageId, toolUseID }, decision);
    },

    buildAllow(updatedInput, options) {
      return { behavior: 'allow', updatedInput, ...options };
    },
  };
}
```

### 交互式处理器

`interactiveHandler` 将权限请求推入 `toolUseConfirmQueue`，然后等待用户通过 UI 组件响应：

```typescript
// handlers/interactiveHandler.ts -- 核心逻辑（简化）
export async function handleInteractivePermission(ctx, description, resolve) {
  // 将 confirm 回调推入队列
  ctx.queueOps.push({
    tool: ctx.tool,
    input: ctx.input,
    description,
    onAllow: (updatedInput) => {
      ctx.logDecision({ decision: 'accept', source: 'user' });
      resolve(ctx.buildAllow(updatedInput ?? ctx.input));
    },
    onDeny: (reason) => {
      ctx.logDecision({ decision: 'reject', source: 'user' });
      resolve({ behavior: 'deny', reason });
    },
  });
  // Promise 在 onAllow/onDeny 回调时 resolve
}
```

> **设计洞察**: `useCanUseTool` 返回的不是一个状态值，而是一个函数。这个函数在工具执行时被调用，返回一个 Promise。Promise 内部通过将回调推入 React state（`toolUseConfirmQueue`）来桥接异步的工具执行流和同步的 React 渲染流。这种 "Promise + state callback" 模式在 Claude Code 中多处出现，是 React 世界与 async/await 世界的标准桥接方式。

## 2. useVirtualScroll -- 虚拟滚动引擎

`useVirtualScroll`（721 行）是全屏模式下消息列表性能的核心。它管理哪些消息被实际挂载到 React 树中。

### 核心参数

```typescript
// useVirtualScroll.ts -- 关键常量
const DEFAULT_ESTIMATE = 3;     // 未测量项的预估高度（行）
const OVERSCAN_ROWS = 80;       // 视口上下预渲染缓冲行数
const COLD_START_COUNT = 30;    // ScrollBox 首次布局前的渲染数
const SCROLL_QUANTUM = 40;      // scrollTop 量化步长
const PESSIMISTIC_HEIGHT = 1;   // 计算覆盖范围时的最坏假设高度
const MAX_MOUNTED_ITEMS = 300;  // 挂载项上限
const SLIDE_STEP = 25;          // 单次提交最大新增挂载数
```

### 工作原理

```mermaid
flowchart LR
    subgraph "虚拟化逻辑"
        ST["scrollTop<br/>(量化后)"] --> CR["计算可见范围<br/>startIdx ~ endIdx"]
        CR --> MR["已测量高度表<br/>measuredHeights"]
        MR --> RG["输出挂载范围<br/>mountStart ~ mountEnd"]
    end

    subgraph "React 渲染"
        RG --> VML["VirtualMessageList<br/>只渲染范围内的消息"]
        VML --> SB["ScrollBox<br/>Spacer(top) + items + Spacer(bottom)"]
    end

    SB -->|"滚动事件"| ST
```

### 量化策略

```typescript
// useVirtualScroll.ts -- scrollTop 量化
const SCROLL_QUANTUM = OVERSCAN_ROWS >> 1; // 40

// useSyncExternalStore 的 getSnapshot
const getSnapshot = () => {
  const raw = scrollRef.current?.getScrollTop() ?? 0;
  return Math.floor(raw / SCROLL_QUANTUM) * SCROLL_QUANTUM;
};
```

scrollTop 被量化为 40 行一档。这意味着每个鼠标滚轮 tick（通常移动 3-5 行）不会触发 React 重渲染。只有当滚动累计超过 40 行时，React 才重新计算挂载范围。视觉平滑性由 `ScrollBox.forceRender`（每次 scrollBy 都触发 Ink 重渲染）保证。

### 渐进式挂载

当快速滚动到新区域时，`SLIDE_STEP = 25` 限制每次 React commit 新增的挂载项数：

```typescript
// useVirtualScroll.ts -- 渐进式滑动（简化）
if (newMountEnd - currentMountEnd > SLIDE_STEP) {
  // 不一次跳到目标，每次最多多挂载 25 项
  newMountEnd = currentMountEnd + SLIDE_STEP;
}
```

配合 `scrollClampMin/Max`，渲染器会将 scrollTop 钳位到已挂载内容的边界——用户看到的是已挂载内容的边缘而非空白，React 在下一帧追赶。

> **设计洞察**: `PESSIMISTIC_HEIGHT = 1` 是一个看似反直觉的选择。预估高度为 1 行意味着计算覆盖范围时会大量"过度挂载"，但这保证了视口底部永远有内容。由于消息的实际高度变化巨大（1 行的简短回复到 100+ 行的代码块），高估（如 `DEFAULT_ESTIMATE = 3`）会导致视口底部出现空白。低估代价是多挂载几个消息——被 `MAX_MOUNTED_ITEMS = 300` 和 `OVERSCAN_ROWS = 80` 的缓冲区安全吸收。

## 3. useTextInput -- 文本编辑处理

`useTextInput`（529 行）实现了一个完整的终端文本编辑器，支持 Emacs 风格快捷键、Vim 模式、多行编辑。

### 编辑操作映射

Hook 使用 `mapInput()` 工厂将键序列映射到编辑操作：

```typescript
// useTextInput.ts -- 输入映射（教学化示例）
const inputMap = mapInput([
  ['\x01', () => cursor.moveToLineStart()],   // Ctrl+A
  ['\x05', () => cursor.moveToLineEnd()],     // Ctrl+E
  ['\x0B', () => cursor.killToLineEnd()],     // Ctrl+K
  ['\x15', () => cursor.killToLineStart()],   // Ctrl+U
  ['\x19', () => cursor.yank()],              // Ctrl+Y
  ['\x17', () => cursor.deleteWord()],        // Ctrl+W
  // ...
]);
```

### Cursor 工具类

`Cursor`（`src/utils/Cursor.ts`）是一个不可变的光标操作类，每次操作返回新的 Cursor 实例：

```typescript
// 用法示例
const newCursor = cursor
  .moveToLineEnd()
  .killToLineEnd()   // 删除到行尾并放入 kill ring
  .yank();           // 粘贴 kill ring 内容
```

支持的编辑功能：

| 类别 | 功能 |
|------|------|
| 移动 | 字符/单词/行首/行尾/文档首尾 |
| 删除 | 前删/后删/删词/删至行首/删至行尾 |
| Kill ring | 剪切/粘贴/Yank pop（循环粘贴） |
| 选区 | 按住 Shift 移动建立选区 |
| 多行 | 上下行移动、换行（Shift+Enter 或 `\` + Enter） |

### 输入缓冲区

`useInputBuffer` hook 对快速输入进行批处理：

```typescript
// useInputBuffer.ts -- 将多次快速键入合并为一次 onChange
export function useInputBuffer(onChange: (value: string) => void) {
  // 在 requestAnimationFrame 窗口内积累输入
  // 一次性应用所有变更
}
```

这避免了快速打字时每个字符触发一次完整的 React 重渲染 -> Yoga 布局 -> Ink 渲染管线。

## 4. Ink 内部 Hooks

`src/ink/hooks/` 中的 12 个 hook 是渲染引擎级别的低层 hook：

### use-input

```typescript
// ink/hooks/use-input.ts
// 订阅 stdin 事件，调用 handler(input, key)
export function useInput(handler: (input: string, key: Key) => void): void;
```

这是最基础的键盘输入 hook，被 `useTextInput`、`useArrowKeyHistory` 等高层 hook 间接使用。

### use-declared-cursor

```typescript
// ink/hooks/use-declared-cursor.ts
// 声明组件想要的物理终端光标位置
export function useDeclaredCursor(): CursorDeclarationSetter;
```

终端的物理光标位置影响 IME 输入法的定位和屏幕阅读器的焦点。`useDeclaredCursor` 让组件（主要是 PromptInput）声明光标应在哪个 (x, y) 位置，Ink 的 `onRender` 阶段会将物理光标移动到该位置。

### use-animation-frame

```typescript
// ink/hooks/use-animation-frame.ts
// 以 FRAME_INTERVAL_MS 驱动动画
export function useAnimationFrame(callback: () => void): void;
```

用于 Spinner 动画、shimmer 效果等周期性视觉更新。

### use-search-highlight

```typescript
// ink/hooks/use-search-highlight.ts
// 设置搜索高亮查询
export function useSearchHighlight(): {
  setQuery: (query: string) => void;
  clearQuery: () => void;
};
```

通过 Ink 实例的 `searchHighlightQuery` 属性工作，在 `onRender` 阶段对 Screen 缓冲区执行 `applySearchHighlight()`，反色渲染匹配的 Cell。

## 5. 通知 Hooks

`src/hooks/notifs/` 目录包含 14 个通知相关 hook，每个负责一种特定通知：

| Hook | 通知内容 |
|------|---------|
| `useInstallMessages` | 安装/更新消息 |
| `useSettingsErrors` | 配置文件错误 |
| `useMcpConnectivityStatus` | MCP 连接状态 |
| `useRateLimitWarningNotification` | API 限流警告 |
| `useDeprecationWarningNotification` | 弃用警告 |
| `useIDEStatusIndicator` | IDE 连接状态 |
| `useModelMigrationNotifications` | 模型迁移提示 |
| `usePluginInstallationStatus` | 插件安装状态 |
| `usePluginAutoupdateNotification` | 插件自动更新 |
| `useFastModeNotification` | Fast 模式通知 |
| `useAutoModeUnavailableNotification` | Auto 模式不可用 |
| `useLspInitializationNotification` | LSP 初始化状态 |
| `useAntOrgWarningNotification` | 组织警告（内部） |
| `useTeammateLifecycleNotification` | Teammate 生命周期 |

所有通知 hook 通过 `useNotifications()` context 的 `addNotification()` API 注册通知，由 REPL 统一展示。

## 6. 会话与状态 Hooks

| Hook | 行数 | 职责 |
|------|------|------|
| `useAssistantHistory` | — | 延迟加载历史会话消息 |
| `useSessionBackgrounding` | — | 会话后台化管理 |
| `useLogMessages` | 119 | 消息持久化到文件 |
| `useSettings` | — | 读取用户设置 |
| `useSettingsChange` | — | 监听设置变更 |
| `useMainLoopModel` | — | 当前模型选择 |
| `useDynamicConfig` | — | 动态配置加载 |

`useLogMessages` 在每次消息变更时将新消息追加到会话日志文件，实现 `--resume` 恢复的基础数据。

## 7. IDE 集成 Hooks

| Hook | 职责 |
|------|------|
| `useIDEIntegration` | IDE 扩展通信主 hook |
| `useIdeSelection` | 获取 IDE 中的选中文本 |
| `useIdeAtMentioned` | IDE 中的 @ mention |
| `useIdeLogging` | IDE 调试日志 |
| `useIdeConnectionStatus` | IDE 连接状态 |
| `useDiffInIDE` | 在 IDE 中打开 diff |
| `useLspPluginRecommendation` | LSP 插件推荐 |
| `useClaudeCodeHintRecommendation` | Claude Code hint 推荐 |

## Hook 依赖拓扑

核心 hooks 之间形成了清晰的依赖层次：

```mermaid
flowchart BT
    subgraph "Ink 层 (src/ink/hooks/)"
        UI["use-input"]
        DC["use-declared-cursor"]
        AF["use-animation-frame"]
        SH["use-search-highlight"]
    end

    subgraph "基础 Hook 层"
        TS["useTerminalSize"]
        ST["useSettings"]
        IB["useInputBuffer"]
    end

    subgraph "功能 Hook 层"
        TI["useTextInput"]
        AH["useArrowKeyHistory"]
        HS["useHistorySearch"]
        VS["useVirtualScroll"]
        CT["useCanUseTool"]
        LM["useLogMessages"]
    end

    subgraph "组合 Hook 层 (REPL)"
        REPL["REPL.tsx<br/>消费所有 hooks"]
    end

    UI --> TI
    IB --> TI
    TS --> VS
    TI --> REPL
    AH --> REPL
    HS --> REPL
    VS --> REPL
    CT --> REPL
    LM --> REPL
    ST --> REPL
    AF --> REPL
    SH --> REPL
    DC --> REPL
```

所有功能 hooks 最终汇聚到 REPL 组件。REPL 不自行实现复杂逻辑——它是一个 hook 编排器，通过组合 50+ 个 hooks 构建完整的交互体验。

---

**上一篇**: [7.3 核心组件](73-key-components.md)
**下一篇**: [8.1 权限系统](../c08/README.md)
