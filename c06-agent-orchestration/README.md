# Chapter 6: Agent 编排与协调

## 核心问题

子 Agent 如何生成、通信和协调？Claude Code 提供了三种递进的多 Agent 编排模式：单个子 Agent 委派、Swarm 团队协作、Coordinator 纯编排。本章深入分析每种模式的实现机制、消息流和设计取舍。

## 文章列表

| # | 文件 | 标题 | 核心内容 |
|---|------|------|----------|
| 6.1 | [61-agent-tool.md](61-agent-tool.md) | AgentTool 深度解析 | Agent 定义体系、类型路由、同步/异步执行、Fork 子 Agent、Worktree 隔离、工具池组装 |
| 6.2 | [62-team-and-swarm.md](62-team-and-swarm.md) | Team 和 Swarm 模式 | TeamCreate/TeamDelete 生命周期、三种后端（Tmux/iTerm2/InProcess）、Teammate 生成、mailbox 通信、SendMessage 路由 |
| 6.3 | [63-coordinator-mode.md](63-coordinator-mode.md) | Coordinator 模式 | 纯编排主体、工具限制、System Prompt 编排策略、Worker Context、权限处理、Scratchpad 共享 |

## 关键目录

```
src/
  tools/
    AgentTool/              # 核心 Agent 工具（1397 行主文件）
      AgentTool.tsx         # 调度、生命周期、前后台切换
      runAgent.ts           # Agent 执行引擎
      loadAgentsDir.ts      # Agent 定义加载
      builtInAgents.ts      # 内置 Agent 注册
      forkSubagent.ts       # Fork 子 Agent 实验
      built-in/             # 内置 Agent 定义
        generalPurposeAgent.ts
        exploreAgent.ts
        planAgent.ts
        verificationAgent.ts
      constants.ts          # One-shot Agent 集合
      prompt.ts             # Agent 工具提示词
    TeamCreateTool/         # 创建 Team
    TeamDeleteTool/         # 解散 Team
    SendMessageTool/        # Agent 间消息传递
    shared/
      spawnMultiAgent.ts    # Teammate 生成引擎（1094 行）
  coordinator/
    coordinatorMode.ts      # Coordinator 核心模块
  utils/
    swarm/
      backends/
        registry.ts         # 后端检测注册中心
        TmuxBackend.ts      # Tmux 后端
        ITermBackend.ts     # iTerm2 后端
        InProcessBackend.ts # 进程内后端
      teamHelpers.ts        # Team 文件管理
      inProcessRunner.ts    # 进程内执行循环
      teammateLayoutManager.ts  # 面板布局
      constants.ts          # Swarm 常量
    agentSwarmsEnabled.ts   # Swarm Feature Gate
    teammate.ts             # Teammate 身份检测
    teammateMailbox.ts      # Mailbox 通信
    worktree.ts             # Worktree 隔离
  constants/
    tools.ts                # Agent 工具白名单/黑名单
```

## 三种编排模式对比

```
                  单个子 Agent          Swarm / Team          Coordinator
                  -----------          ------------          -----------
主体工具集         全部（42 个目录）     全部                   仅 4 个编排工具
Worker 持久性     单次执行              持久可寻址              异步可续接
通信方式          tool_result 返回      文件 mailbox           task-notification XML
并行能力          可选后台              原生并行               强制异步并行
隔离能力          Worktree 可选         Worktree 可选          Worker 独立
Feature Gate      始终可用              AGENT_SWARMS           COORDINATOR_MODE
```

## 章间关联

- **c03 工具系统** -- AgentTool 作为工具的基本定义（`buildTool` 注册、schema 定义、权限检查）在 c03 中已覆盖。本章聚焦于 Agent 的编排和协调机制。
- **c07 UI 层** -- Agent 进度展示（BackgroundHint、task pill、subagent panel）属于 UI 层范畴。本章仅在涉及 `onProgress` 回调和 `emitTaskProgress` 时简要提及。
- **c04 权限系统** -- Coordinator worker 的权限处理（`coordinatorHandler.ts`）在本章讨论，其底层权限框架参见 c04。

## 设计主题

本章涉及的核心设计主题：

1. **Feature Gate DCE** -- Coordinator 模式整体受 `feature('COORDINATOR_MODE')` 控制，外部构建中代码被完全消除
2. **Lazy Require** -- `builtInAgents.ts` 中的 `require('../../coordinator/workerAgent.js')` 避免了循环依赖
3. **Registry Pattern** -- 后端检测注册中心（`registry.ts`）通过延迟导入和 self-registration 解决循环依赖
4. **Schema 条件裁剪** -- AgentTool 的输入 schema 根据 Feature Gate 动态 `.omit()` 字段，与 DCE 协同
5. **文件作为 IPC** -- Team File 和 Mailbox 使用磁盘文件作为进程间通信的媒介，兼容面板和进程内两种 Teammate
