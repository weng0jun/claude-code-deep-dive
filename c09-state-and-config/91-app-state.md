# 9.1 AppState 架构

## 涉及的文件

| 文件 | 职责 |
|------|------|
| `src/state/store.ts` | 极简 Store 实现：getState / setState / subscribe |
| `src/state/AppStateStore.ts` | AppState 类型定义 + getDefaultAppState() 工厂 |
| `src/state/AppState.tsx` | React Context Provider + useAppState / useSetAppState Hooks |
| `src/state/selectors.ts` | 纯函数选择器（getViewedTeammateTask 等） |
| `src/state/onChangeAppState.ts` | 状态变更副作用：同步 CCR、持久化 GlobalConfig |
| `src/state/teammateViewHelpers.ts` | Agent 视图切换的状态操作辅助函数 |
| `src/bootstrap/state.ts` | 进程级全局状态（非 React，模块单例） |

---

## Store 的极简设计

Claude Code 没有使用 Redux、Zustand 或任何第三方状态管理库。`store.ts` 全文 34 行，实现了一个"够用即可"的 Store：

```typescript
// src/state/store.ts
export type Store<T> = {
  getState: () => T
  setState: (updater: (prev: T) => T) => void
  subscribe: (listener: Listener) => () => void
}

export function createStore<T>(
  initialState: T,
  onChange?: OnChange<T>,
): Store<T> {
  let state = initialState
  const listeners = new Set<Listener>()
  return {
    getState: () => state,
    setState: (updater) => {
      const prev = state
      const next = updater(prev)
      if (Object.is(next, prev)) return   // 引用相等则跳过
      state = next
      onChange?.({ newState: next, oldState: prev })
      for (const listener of listeners) listener()
    },
    subscribe: (listener) => {
      listeners.add(listener)
      return () => listeners.delete(listener)
    },
  }
}
```

关键设计点：

1. **纯函数 updater**：`setState` 接收 `(prev: T) => T`，而不是直接传入新状态。这确保了不可变更新语义。
2. **Object.is 短路**：如果 updater 返回相同引用，则完全跳过通知，避免不必要的重渲染。
3. **onChange 回调**：在 listeners 之前触发，用于副作用同步（见 `onChangeAppState`）。
4. **Set-based listeners**：订阅/取消订阅都是 O(1) 操作。

> **设计洞察 -- 不依赖第三方状态库**：Claude Code 故意避免了 Redux/Zustand 等库。原因很清晰：CLI 工具的状态更新频率远低于典型 Web 应用，34 行代码足以覆盖所有需求。这种"最小化依赖"的哲学贯穿整个项目 -- 同时也意味着 Store 的语义由项目完全控制，不受上游库 breaking change 的影响。

---

## AppState 类型结构

`AppStateStore.ts` 定义了 `AppState` 类型，这是 Claude Code 运行时的全局状态树。该类型超过 450 行，分为两个区域：

### 不可变区域（DeepImmutable 包裹）

```typescript
export type AppState = DeepImmutable<{
  settings: SettingsJson           // 合并后的设置快照
  verbose: boolean                 // 详细输出模式
  mainLoopModel: ModelSetting      // 当前主循环模型
  toolPermissionContext: ToolPermissionContext  // 权限上下文
  thinkingEnabled: boolean | undefined  // 是否启用思考模式
  kairosEnabled: boolean           // 助手模式是否启用
  // ...Bridge 状态、UI 状态等
}> & {
  // 可变区域 -- 包含函数类型或复杂引用
  tasks: { [taskId: string]: TaskState }
  mcp: { clients: MCPServerConnection[]; tools: Tool[]; ... }
  plugins: { enabled: LoadedPlugin[]; ... }
  // ...
}
```

`DeepImmutable<T>` 包裹的字段在类型层面是只读的；排除在外的字段（如 `tasks`、`mcp`）因包含函数类型或 `Map`/`Set` 而无法使用 DeepImmutable。

### 默认状态工厂

`getDefaultAppState()` 返回一个完整的默认 AppState。关键值包括：

| 字段 | 默认值 | 说明 |
|------|--------|------|
| `settings` | `getInitialSettings()` | 从磁盘读取的合并设置 |
| `mainLoopModel` | `null` | null 表示使用默认模型 |
| `toolPermissionContext.mode` | `'default'` 或 `'plan'` | teammate 可能从 plan 模式启动 |
| `thinkingEnabled` | `shouldEnableThinkingByDefault()` | 由 GrowthBook 特性门控决定 |
| `fileHistory.snapshots` | `[]` | 文件快照为空 |

---

## React 集成：Context + useSyncExternalStore

`AppState.tsx` 通过 React Context 将 Store 注入组件树：

```
AppStateProvider
  └── HasAppStateContext.Provider (防止嵌套)
       └── AppStoreContext.Provider (传递 Store 引用)
            └── MailboxProvider
                 └── VoiceProvider (条件性加载)
                      └── children
```

### Provider 只创建一次 Store

```typescript
// Store 通过 useState 的初始化函数创建 -- 只运行一次
const [store] = useState(() =>
  createStore(initialState ?? getDefaultAppState(), onChangeAppState)
)
```

Provider 的 Context value 是 Store 引用本身（而非状态），因此 Provider **永远不触发 re-render**。消费者通过 `useSyncExternalStore` 订阅状态切片。

### useAppState -- 选择器模式

```typescript
export function useAppState<T>(selector: (state: AppState) => T): T {
  const store = useAppStore()
  const get = () => selector(store.getState())
  return useSyncExternalStore(store.subscribe, get, get)
}
```

使用方式：

```typescript
// 只在 verbose 变化时重渲染
const verbose = useAppState(s => s.verbose)
// 只在 model 变化时重渲染
const model = useAppState(s => s.mainLoopModel)
```

**注意事项**：选择器不能返回新对象（Object.is 会认为它总是变化），应返回已有的子对象引用：

```typescript
// 正确：返回已有引用
const { text, promptId } = useAppState(s => s.promptSuggestion)
// 错误：每次创建新对象
const obj = useAppState(s => ({ text: s.promptSuggestion.text }))
```

### 其他 Hooks

| Hook | 用途 |
|------|------|
| `useSetAppState()` | 获取 setState，不订阅任何状态（永不 re-render） |
| `useAppStateStore()` | 获取完整 Store（用于传给非 React 代码） |
| `useAppStateMaybeOutsideOfProvider()` | 安全版本，Provider 外返回 undefined |

> **设计洞察 -- useSyncExternalStore 的精确订阅**：Claude Code 使用 React 18 的 `useSyncExternalStore` 而非 `useContext + useSelector`。这避免了 Context value 变化导致所有消费者 re-render 的经典问题。每个 `useAppState(selector)` 调用独立订阅 Store，只在 `Object.is(prev, next)` 不等时触发当前组件的 re-render。对 TUI 应用来说，这种精确控制比 Web 应用更关键 -- 终端渲染的帧预算远比浏览器少。

---

## 状态变更数据流

```mermaid
flowchart TD
    A["setAppState(updater)"] --> B{Object.is?}
    B -- 相同引用 --> C[跳过，无通知]
    B -- 不同引用 --> D["onChange(newState, oldState)"]
    D --> E[onChangeAppState]
    E --> F[同步权限模式到 CCR/SDK]
    E --> G[持久化 model/verbose 到 GlobalConfig]
    E --> H[清除 auth 缓存<br/>重新应用环境变量]
    D --> I[通知所有 listeners]
    I --> J["useSyncExternalStore<br/>触发 re-render"]
```

### onChangeAppState 的副作用

`onChangeAppState.ts` 是所有状态变更的**统一副作用入口**。它对比新旧状态的差异，触发外部同步：

1. **权限模式同步**：如果 `toolPermissionContext.mode` 变化，通知 CCR（via `notifySessionMetadataChanged`）和 SDK 状态流（via `notifyPermissionModeChanged`）。
2. **模型持久化**：如果 `mainLoopModel` 变化，写入 settings 和 bootstrap state。
3. **UI 偏好持久化**：`expandedView`、`verbose`、`tungstenPanelVisible` 变化时写入 GlobalConfig。
4. **设置缓存刷新**：当 `settings` 变化时，清除 API key helper 缓存、AWS/GCP 凭据缓存，并重新应用环境变量。

---

## 外部设置变更的反向同步

当用户在磁盘上修改 `settings.json`（或 MDM/Remote 设置变化）时，变更通过以下路径流入 AppState：

```mermaid
sequenceDiagram
    participant Disk as 磁盘文件
    participant Watcher as changeDetector
    participant Apply as applySettingsChange
    participant Store as AppState Store
    participant UI as React 组件

    Disk->>Watcher: 文件变化事件
    Watcher->>Watcher: resetSettingsCache()
    Watcher->>Apply: fanOut(source)
    Apply->>Apply: getInitialSettings() [重读磁盘]
    Apply->>Apply: loadAllPermissionRulesFromDisk()
    Apply->>Store: setAppState(prev => newState)
    Store->>UI: listener notification
    UI->>UI: useSyncExternalStore re-render
```

在 React 路径中，`AppStateProvider` 通过 `useSettingsChange` 订阅文件变更通知；在 headless/SDK 路径中，`print.ts` 直接订阅同一事件。两条路径共享 `applySettingsChange` 函数，确保行为一致。

---

## Bootstrap State -- 进程级全局状态

除了 React 驱动的 AppState，`src/bootstrap/state.ts` 维护了一个模块级单例 `STATE`，存储**进程生命周期**的全局变量。这两个 State 有明确的分工：

| 维度 | AppState (React) | Bootstrap State (模块单例) |
|------|-------------------|---------------------------|
| 作用域 | React 组件树内 | 整个进程 |
| 生命周期 | 随 Provider 创建/销毁 | 随进程启动/退出 |
| 访问方式 | `useAppState(selector)` | `getSessionId()` 等 getter 函数 |
| 典型内容 | UI 状态、设置快照、权限上下文 | Session ID、CWD、Token 计数、OTel 计数器 |
| 可变性 | 不可变更新 | 直接修改单例 |

Bootstrap State 的代码文件顶部有两处警告注释：

```typescript
// DO NOT ADD MORE STATE HERE - BE JUDICIOUS WITH GLOBAL STATE
// ALSO HERE - THINK THRICE BEFORE MODIFYING
// AND ESPECIALLY HERE
```

这反映了团队对全局可变状态的审慎态度。Bootstrap State 包含 90+ 个字段，涵盖 Session 管理、Telemetry 计数器、模型使用统计、权限标志等。

---

## 选择器层

`selectors.ts` 提供纯函数选择器，从 AppState 派生计算状态：

```typescript
// 获取当前正在查看的 teammate task
export function getViewedTeammateTask(
  appState: Pick<AppState, 'viewingAgentTaskId' | 'tasks'>,
): InProcessTeammateTaskState | undefined

// 确定用户输入应路由到哪个 agent
export function getActiveAgentForInput(
  appState: AppState,
): ActiveAgentForInput
```

选择器使用 `Pick<AppState, ...>` 声明最小依赖，而非接收完整 AppState。这不仅提高了可测试性，也明确表达了选择器的数据需求。

---

## 关键设计总结

1. **Store 零依赖**：34 行实现，无第三方库，完全可控。
2. **Provider 不触发 re-render**：Context value 是稳定的 Store 引用，不是变化的状态。
3. **useSyncExternalStore 精确订阅**：每个组件只响应自己关心的状态切片。
4. **onChange 统一副作用**：所有外部同步（CCR、GlobalConfig、缓存）在一个 choke point 完成。
5. **双层状态**：React AppState 负责 UI 状态，Bootstrap State 负责进程级全局量，职责清晰。

---

[上一章：c08 权限系统](../c08-permissions/README.md) | [下一篇：9.2 配置系统](./92-config-and-settings.md) | [下一章：c10](../c10/README.md)
