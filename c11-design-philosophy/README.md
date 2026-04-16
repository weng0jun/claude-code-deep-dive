# Chapter 11: 设计哲学 -- Design Philosophy

> 本章提炼贯穿 Claude Code 全仓库的跨模块设计模式。这些不是某个子系统的细节，而是系统级的架构决策和工程策略，理解它们能让你在自己的项目中复用这些思想。

## 本章结构

| 节 | 主题 | 核心问题 |
|---|------|---------|
| [11.1 编译期与运行时的分层控制](./111-compile-vs-runtime.md) | Feature Gate、DCE、Lazy Loading | 如何在一个代码库中管理多个产品变体？ |
| [11.2 安全默认与信任边界](./112-safety-defaults.md) | fail-closed、权限模型、沙箱 | 如何在"强大"和"安全"之间取得平衡？ |
| [11.3 性能工程：启动、缓存与流式](./113-performance-engineering.md) | 并行预取、Prompt Cache、AsyncGenerator | CLI 工具如何做到"秒级响应"？ |

## 前置知识

本章假设你已阅读 [c00: 全局架构总览](../c00-project-overview/README.md)，并对以下章节有基本了解：
- [c01: 启动流程](../c01-boot-sequence/README.md) -- 并行预取和初始化
- [c02: 查询引擎](../c02-query-engine/README.md) -- Query Loop 和流式处理
- [c03: 工具系统](../c03-tool-system/README.md) -- 工具注册和 fail-closed 默认值
- [c08: 权限与安全](../c08-permissions-security/README.md) -- 权限模型

## 关键数字

- **15+ 个 Feature Gate**（编译期 DCE，通过 `bun:bundle` 的 `feature()` 实现）
- **7 种权限模式**（default, plan, auto, bypassPermissions 等）
- **3 层启动优化**（import-time side effects, lazy import, memoized init）
- **42 个工具**全部默认 `isConcurrencySafe=false, isReadOnly=false`（fail-closed）
