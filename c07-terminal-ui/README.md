# Chapter 7: 终端 UI 与渲染

Claude Code 使用 React + 自研 Ink fork 在终端中构建了一套完整的交互界面。本章从渲染引擎的底层管线到顶层 REPL 组件，逐层解析这套终端 UI 的设计与实现。

## 核心问题

**React + Ink 如何在终端中渲染交互界面?**

终端不是浏览器——没有 DOM、没有 CSS 引擎、没有像素。Claude Code 通过一条自研管线将 React 组件树转化为终端字符矩阵：React reconciler -> 自定义 DOM -> Yoga flexbox 布局 -> Screen 缓冲区 -> 差量 Diff -> ANSI 转义码输出。

## 关键数字

| 指标 | 数值 |
|------|------|
| 组件文件数 (`src/components/`) | 389 |
| Hook 文件数 (`src/hooks/`) | 104 |
| Ink 引擎文件数 (`src/ink/`) | 96 |
| REPL 主界面行数 | 5005 |
| Ink 主类行数 | 1722 |
| 帧间隔 | 16ms (~60fps) |
| DOM 节点类型 | 7 |
| 权限弹窗变体 | 14 |
| 虚拟滚动最大挂载项 | 300 |

## 文章列表

| 编号 | 文章 | 内容 |
|------|------|------|
| 7.1 | [Ink 渲染器](71-ink-renderer.md) | 自研 Ink fork 的渲染管线：React reconciler 适配、Yoga 布局、双缓冲 Screen、差量 Diff、帧调度、Alt Screen 管理 |
| 7.2 | [REPL 主界面](72-repl-screen.md) | 5005 行主组件的分层结构：FullscreenLayout 分区、消息列表、输入框、焦点管理、查询主循环、Transcript 模式 |
| 7.3 | [核心组件](73-key-components.md) | Permission 弹窗路由与队列机制、Spinner 动画与状态展示、Diff 展示系统、Agent 进度行、Markdown 流式渲染与缓存优化 |
| 7.4 | [React Hooks 体系](74-hooks-system.md) | useCanUseTool 权限决策引擎、useVirtualScroll 虚拟滚动、useTextInput 文本编辑、Ink 内部 hooks、通知/IDE/会话 hooks |

## 阅读路径

**从底层向上**: 7.1 (渲染引擎) -> 7.2 (界面结构) -> 7.3 (核心组件) -> 7.4 (Hooks 体系)

**从交互向下**: 7.2 (用户看到什么) -> 7.3 (组件如何工作) -> 7.4 (状态如何管理) -> 7.1 (如何渲染到终端)

## 与其他章节的关系

| 相关章节 | 关系 |
|---------|------|
| c02 查询引擎 | REPL 的 `onSubmit` 调用 `query()` 发起请求，本章聚焦 UI 如何展示查询结果 |
| c08 权限系统 | 本章对权限弹窗做组件级描述（7.3），c08 深入权限决策逻辑和持久化 |
| c06 工具系统 | 工具执行触发权限弹窗和 Spinner 状态变化，本章描述这些状态的 UI 呈现 |

## 架构概览

```mermaid
flowchart TB
    subgraph "React 层"
        REPL["REPL.tsx<br/>5005 行主组件"]
        MSG["Messages.tsx"]
        PI["PromptInput"]
        PR["PermissionRequest"]
        SP["Spinner"]
        MD["Markdown"]
    end

    subgraph "Hook 层"
        H1["useCanUseTool"]
        H2["useVirtualScroll"]
        H3["useTextInput"]
        H4["104 个 hooks"]
    end

    subgraph "Ink 渲染引擎"
        REC["reconciler.ts<br/>React Fiber 适配"]
        DOM["dom.ts<br/>自定义 DOM"]
        YG["Yoga Layout<br/>flexbox 计算"]
        SCR["screen.ts<br/>Cell 矩阵"]
        LU["log-update.ts<br/>差量 Diff"]
        TM["terminal.ts<br/>ANSI 输出"]
    end

    REPL --> MSG & PI & PR & SP
    MSG --> MD
    REPL --> H1 & H2 & H3 & H4

    REC --> DOM --> YG --> SCR --> LU --> TM
```
