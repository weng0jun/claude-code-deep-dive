# 7.1 Ink 渲染器: React 到终端的桥接

Claude Code 没有使用标准的 Ink 库，而是维护了一份深度定制的 fork，位于 `src/ink/` 目录。这套渲染引擎实现了从 React 虚拟 DOM 到终端字符矩阵的完整转换管线，包含自研的 DOM 树、Yoga 布局、双缓冲 Screen、差量 Diff 输出等机制。

## 涉及的文件

| 文件 | 行数 | 职责 |
|------|------|------|
| `src/ink/reconciler.ts` | 512 | React Fiber reconciler 适配层 |
| `src/ink/ink.tsx` | 1722 | Ink 主类：帧调度、渲染循环、终端 I/O |
| `src/ink/renderer.ts` | 178 | DOM 树 -> Screen 缓冲区的渲染器工厂 |
| `src/ink/dom.ts` | 484 | 自定义 DOM 节点（ink-box, ink-text 等） |
| `src/ink/output.ts` | 797 | 操作队列收集器，write/blit/clip/clear |
| `src/ink/render-node-to-output.ts` | 1462 | DOM 树遍历，生成 Output 操作 |
| `src/ink/log-update.ts` | 773 | Screen 差量 Diff，生成终端 Patch 序列 |
| `src/ink/screen.ts` | 1486 | Screen 缓冲区（Cell 矩阵 + 池化内存） |
| `src/ink/optimizer.ts` | ~80 | Patch 序列合并/去重优化 |
| `src/ink/frame.ts` | ~70 | Frame 类型定义与空帧工厂 |
| `src/ink/root.ts` | 184 | render() / createRoot() 入口 API |
| `src/ink/constants.ts` | 2 | FRAME_INTERVAL_MS = 16 |
| `src/ink/layout/node.ts` | ~100 | 布局引擎抽象接口（Yoga 适配） |
| `src/ink/layout/engine.ts` | 7 | createLayoutNode 工厂 |

## 整体架构

Claude Code 的终端渲染是一条 6 阶段管线，每帧依次执行：

```mermaid
flowchart LR
    A["React Commit<br/>(reconciler.ts)"] --> B["Yoga Layout<br/>(ink.tsx onComputeLayout)"]
    B --> C["DOM->Output<br/>(render-node-to-output.ts)"]
    C --> D["Output->Screen<br/>(output.ts / screen.ts)"]
    D --> E["Screen Diff<br/>(log-update.ts)"]
    E --> F["Patch->Terminal<br/>(terminal.ts)"]
```

整条管线的节拍由 `FRAME_INTERVAL_MS = 16` 控制，对应约 60fps 的刷新率。

## 1. React Reconciler 适配层

`reconciler.ts` 使用 `react-reconciler` 库创建了一个自定义的 React 渲染器，桥接 React 的虚拟 DOM 操作与 Ink 的自定义 DOM 树。

核心 host config 方法：

```typescript
// reconciler.ts -- 关键节点操作
const reconciler = createReconciler<
  ElementNames,  // 'ink-root' | 'ink-box' | 'ink-text' | ...
  Props,
  DOMElement,
  DOMElement,
  TextNode,
  // ...
>({
  createInstance(originalType, newProps, _root, hostContext) {
    // ink-text 在 ink-text 内部自动降级为 ink-virtual-text
    const type = originalType === 'ink-text' && hostContext.isInsideText
      ? 'ink-virtual-text'
      : originalType;
    const node = createNode(type);
    for (const [key, value] of Object.entries(newProps)) {
      applyProp(node, key, value);
    }
    return node;
  },

  createTextInstance(text, _root, hostContext) {
    if (!hostContext.isInsideText) {
      throw new Error(`Text string "${text}" must be rendered inside <Text>`);
    }
    return createTextNode(text);
  },

  resetAfterCommit(rootNode) {
    // 每次 React 提交后触发布局计算和渲染
    rootNode.onComputeLayout?.();
    rootNode.onRender?.();
  },

  commitUpdate(node, _type, oldProps, newProps) {
    // React 19: 直接比较 old/new props，不再使用 updatePayload
    const props = diff(oldProps, newProps);
    if (props) {
      for (const [key, value] of Object.entries(props)) {
        if (key === 'style') { setStyle(node, value); continue; }
        if (EVENT_HANDLER_PROPS.has(key)) { setEventHandler(node, key, value); continue; }
        setAttribute(node, key, value);
      }
    }
  },
});
```

reconciler 支持 7 种 DOM 节点类型，定义在 `dom.ts`：

| 节点类型 | 对应 JSX | 语义 |
|---------|---------|------|
| `ink-root` | (内部) | 文档根节点 |
| `ink-box` | `<Box>` | flexbox 容器 |
| `ink-text` | `<Text>` | 文本容器 |
| `ink-virtual-text` | (自动) | 嵌套文本节点 |
| `ink-link` | `<Link>` | OSC 8 超链接 |
| `ink-progress` | `<Progress>` | 进度条 |
| `ink-raw-ansi` | `<RawAnsi>` | 原始 ANSI 透传 |

> **设计洞察**: reconciler 采用 React 19 的 ConcurrentRoot 模式，并在 `commitUpdate` 中直接比较新旧 Props（而非 React 18 的 prepareUpdate + updatePayload 两阶段模式）。这简化了更新路径，但要求 diff 函数足够高效——实现中通过浅比较 + 快速路径（`before === after` 提前返回）保证了这一点。

## 2. 自定义 DOM 与 Yoga 布局

每个 `DOMElement` 节点持有一个 `yogaNode`（来自 Yoga 布局引擎），由 `layout/engine.ts` 工厂创建。Yoga 使用 flexbox 模型计算每个节点在终端字符网格中的位置和尺寸。

布局计算发生在 React commit 阶段的 `onComputeLayout` 回调中：

```typescript
// ink.tsx -- Ink 类构造函数中注册的布局回调
this.rootNode.onComputeLayout = () => {
  if (this.isUnmounted) return;
  if (this.rootNode.yogaNode) {
    const t0 = performance.now();
    this.rootNode.yogaNode.setWidth(this.terminalColumns);
    this.rootNode.yogaNode.calculateLayout(this.terminalColumns);
    const ms = performance.now() - t0;
    recordYogaMs(ms);
  }
};
```

布局接口定义在 `layout/node.ts`，提供了与 CSS flexbox 对齐的抽象：

- `LayoutDisplay`: Flex / None
- `LayoutFlexDirection`: Row / Column / RowReverse / ColumnReverse
- `LayoutAlign`: FlexStart / Center / FlexEnd / Stretch
- `LayoutOverflow`: Visible / Hidden / Scroll

`DOMElement` 的 `scrollTop`、`pendingScrollDelta`、`scrollClampMin/Max` 等字段实现了滚动容器语义，由 `ScrollBox` 组件和渲染管线协同维护。

## 3. DOM -> Screen 渲染管线

### 3.1 Renderer 工厂

`renderer.ts` 的 `createRenderer()` 接收根节点，返回一个帧渲染函数。该函数读取 Yoga 计算结果，通过 `renderNodeToOutput()` 遍历 DOM 树，将可见内容写入 `Output` 队列，最终 flush 到 `Screen` 缓冲区。

```typescript
// renderer.ts -- 核心渲染循环
export default function createRenderer(node: DOMElement, stylePool: StylePool): Renderer {
  let output: Output | undefined;
  return options => {
    const { frontFrame, backFrame, terminalWidth, terminalRows } = options;
    const width = Math.floor(node.yogaNode.getComputedWidth());
    const height = options.altScreen ? terminalRows : Math.floor(node.yogaNode.getComputedHeight());

    if (output) { output.reset(width, height, screen); }
    else { output = new Output({ width, height, stylePool, screen }); }

    renderNodeToOutput(node, output, {
      prevScreen: options.prevFrameContaminated ? undefined : prevScreen,
    });

    return {
      screen: output.get(),
      viewport: { width: terminalWidth, height: terminalRows },
      cursor: { x: 0, y: screen.height, visible: !isTTY || screen.height === 0 },
    };
  };
}
```

### 3.2 Screen 缓冲区与池化

`screen.ts` 中的 `Screen` 是一个二维 Cell 矩阵，每个 Cell 存储字符 ID、样式 ID、超链接 ID、宽度标记。关键优化是三个共享池：

```typescript
// screen.ts -- 字符池：字符串驻留（intern）
export class CharPool {
  private strings: string[] = [' ', ''];
  private ascii: Int32Array = initCharAscii(); // ASCII 快速路径

  intern(char: string): number {
    if (char.length === 1) {
      const code = char.charCodeAt(0);
      if (code < 128) {
        const cached = this.ascii[code]!;
        if (cached !== -1) return cached;
        // ...
      }
    }
    // Map 路径处理多字节字符
  }
}
```

| 池 | 作用 | 生命周期 |
|---|------|---------|
| `StylePool` | ANSI 样式码驻留 | 会话级（不重置） |
| `CharPool` | 字符/字素簇驻留 | 5 分钟代际重置 |
| `HyperlinkPool` | OSC 8 超链接驻留 | 5 分钟代际重置 |

> **设计洞察**: Screen 采用结构体数组（SoA）而非数组结构体（AoS）布局，Cell 的 char/style/hyperlink 各存为独立的 typed array。这使得 `diffEach()` 比较两帧时可以在紧凑的内存上顺序扫描，大幅提升 CPU cache 命中率。同时，池化的 intern ID 使得 Cell 比较是整数比较而非字符串比较，是差量渲染高性能的关键。

## 4. 双缓冲与差量 Diff

Ink 类维护 `frontFrame`（上一帧已显示）和 `backFrame`（当前帧渲染目标）两个帧缓冲区：

```mermaid
flowchart TB
    subgraph "双缓冲"
        F["frontFrame<br/>(已显示)"]
        B["backFrame<br/>(渲染目标)"]
    end
    R["renderer()"] --> B
    B -->|"diff"| LU["LogUpdate"]
    LU -->|"patches"| T["Terminal stdout"]
    T --> F
    F -->|"swap"| B
```

`LogUpdate.render()` 比较 frontFrame.screen 和 backFrame.screen，对每个发生变化的 Cell 生成终端操作 Patch：

- `stdout`: 写入 ANSI 编码的文本
- `cursorMove`: 移动光标
- `cursorShow` / `cursorHide`: 光标可见性
- `clear`: 擦除行内容
- `carriageReturn` / `newline`: 光标控制

`optimizer.ts` 对 Patch 序列执行单遍优化：

1. 移除空 `stdout` Patch
2. 合并连续 `cursorMove`
3. 消除零偏移 `cursorMove(0,0)`
4. 拼接相邻样式 Patch
5. 去重连续相同超链接
6. 抵消 `cursorHide` + `cursorShow` 对
7. 移除 count=0 的 `clear`

## 5. 帧调度与节流

`Ink` 类的 `scheduleRender` 使用 lodash `throttle` 实现帧节流：

```typescript
// ink.tsx -- 帧调度
const deferredRender = (): void => queueMicrotask(this.onRender);
this.scheduleRender = throttle(deferredRender, FRAME_INTERVAL_MS, {
  leading: true,
  trailing: true,
});
```

调度时序：

1. React 的 `resetAfterCommit` 调用 `rootNode.onRender`（即 `scheduleRender`）
2. `throttle` 确保最小 16ms 间隔
3. `deferredRender` 通过 `queueMicrotask` 延迟到微任务队列——确保 React layout effects（`useLayoutEffect`）已执行完毕
4. `onRender()` 执行完整渲染管线

这种设计保证了 `useDeclaredCursor` 等 layout effect 设置的光标位置能在当前帧反映出来，不会出现一帧延迟。

## 6. Alt Screen 与终端管理

当 fullscreen 模式启用时，Ink 进入 alt screen（`\x1b[?1049h`），此时：

- Screen 高度固定为 `terminalRows`（renderer.ts 中 `height = options.altScreen ? terminalRows : yogaHeight`）
- 每帧以 `CSI H`（cursor home）开头，不依赖相对光标移动
- 支持鼠标事件（通过 `ENABLE_MOUSE_TRACKING` / mode 1003）
- 支持文本选择叠加层（selection overlay）和搜索高亮

关键的终端生命周期事件处理：

| 事件 | 处理方式 |
|------|---------|
| Resize | 同步更新尺寸，重置帧缓冲，触发 React 重渲染 |
| SIGCONT | Alt screen: 重入 alt screen + 鼠标追踪；Main screen: 重置帧缓冲 |
| 外部编辑器 | `enterAlternateScreen()` 暂停 Ink，`exitAlternateScreen()` 恢复 |
| Unmount | 退出 alt screen，恢复终端状态，显示光标 |

## 7. 帧事件与性能剖析

每帧完成后，`FrameEvent` 记录各阶段耗时：

```typescript
// frame.ts -- 帧事件结构
export type FrameEvent = {
  durationMs: number;
  phases?: {
    renderer: number;     // DOM -> Screen
    diff: number;         // Screen diff
    optimize: number;     // Patch 优化
    write: number;        // 写入终端
    patches: number;      // Patch 数量
    yoga: number;         // Yoga 布局
    commit: number;       // React reconcile
    yogaVisited: number;  // Yoga 节点访问数
    yogaMeasured: number; // Yoga 测量函数调用数
  };
};
```

环境变量 `CLAUDE_CODE_COMMIT_LOG` 可开启详细的帧日志，记录每帧的 gap、reconcile 时间和 create 数量，用于定位性能瓶颈。`CLAUDE_CODE_DEBUG_REPAINTS` 可追踪每个节点的 React 组件归属链。

## 入口 API

`root.ts` 提供两种入口：

```typescript
// 传统方式：render + 立即挂载
const { rerender, unmount, waitUntilExit } = await render(<App />);

// createRoot 方式：分离创建与挂载（类似 react-dom 18+）
const root = await createRoot({ stdout, stdin });
root.render(<Screen1 />);
// 稍后切换
root.render(<Screen2 />);
```

`createRoot` 方式允许同一个 Ink 实例渲染多个连续的屏幕（如从 Doctor 屏幕切换到 REPL 屏幕），避免重复创建终端绑定。

---

**上一篇**: [6.x 查询引擎](../c06/README.md)
**下一篇**: [7.2 REPL 主界面](72-repl-screen.md)
