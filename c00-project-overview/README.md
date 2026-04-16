# Chapter 0: 全局架构总览 -- Project Overview

> Claude Code 是 Anthropic 官方的 CLI 工具，让开发者在终端中与 Claude 交互完成软件工程任务。本章是全书的缩略版，读完即可建立对整个系统的心智模型。

## 本章结构

| 节 | 主题 | 核心问题 |
|---|------|---------|
| [0.1 架构全景](./01-architecture-panorama.md) | 分层架构与模块关系 | 系统由哪些层组成？它们如何协作？ |
| [0.2 启动流程概览](./02-boot-overview.md) | 从命令行到 REPL 就绪 | 程序启动时做了什么？ |
| [0.3 查询引擎概览](./03-query-engine-overview.md) | 核心 Query Loop | 用户消息如何驱动 LLM 调用和工具执行？ |
| [0.4 工具系统概览](./04-tool-system-overview.md) | 42 个工具的注册与调度 | 工具如何定义、过滤和执行？ |
| [0.5 命令与扩展概览](./05-commands-extensions-overview.md) | 命令、技能、插件、MCP | 用户交互和外部扩展如何接入？ |
| [0.6 端到端数据流](./06-end-to-end-flow.md) | 从用户输入到最终输出 | 一次完整交互的数据如何流转？ |

## 关键数字

- **1,884 个 TypeScript 源文件**，约 512,000+ 行代码
- **42 个工具目录**（`src/tools/`）
- **86 个命令目录**（`src/commands/`）
- **389 个组件文件**（`src/components/`）
- **20 个服务目录**（`src/services/`）
- **运行时**：Bun + React + Ink（终端 UI）
- **核心引擎文件**：`query.ts`（1,729 行）、`QueryEngine.ts`（1,295 行）、`main.tsx`（4,683 行）
