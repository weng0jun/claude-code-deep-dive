# Chapter 10: Extension Systems

> 核心问题：外部扩展点如何接入 Claude Code 系统？

Claude Code 的核心能力之外，还有大量功能通过外部扩展机制接入。本章深入剖析四大扩展子系统的完整实现细节，从 MCP 协议的传输层到插件的生命周期管理，从 Bridge 的双向通信到 Remote/Server 模式的会话调度。

## 文章列表

| 序号 | 文件 | 主题 | 关键模块 |
|------|------|------|----------|
| 101 | [101-mcp-deep-dive.md](./101-mcp-deep-dive.md) | MCP 协议深度解析 | `src/services/mcp/` (23 files) |
| 102 | [102-plugin-system.md](./102-plugin-system.md) | 插件系统 | `src/plugins/`, `src/utils/plugins/` |
| 103 | [103-bridge-system.md](./103-bridge-system.md) | Bridge 系统 | `src/bridge/` (31 files) |
| 104 | [104-remote-and-server.md](./104-remote-and-server.md) | Remote 与 Server 模式 | `src/remote/`, `src/server/` |

## 与其他章节的关系

- **c05 (系统级 MCP 概述)**: c05 从架构层面介绍 MCP 在 Claude Code 中的角色定位；本章深入到每个函数、每条传输路径的实现细节
- **c04 (技能与命令系统)**: c04 覆盖了 Skill/Command 的注册机制；本章聚焦 MCP 工具如何通过 `MCPTool` 映射为系统工具、插件命令如何通过 `loadPluginCommands` 注入
- **c03 (工具系统)**: 本章的 MCP 工具最终通过 c03 的 Tool 抽象进入执行管线

## 阅读建议

1. 如果关注 MCP 协议集成，从 101 开始
2. 如果关注第三方扩展接入，读 102 (Plugin) 后再回到 101 的 Plugin MCP 部分
3. 如果关注 IDE 集成或远程控制，先读 103 (Bridge)，再读 104 (Remote/Server)
4. 四篇文章的内容相互交叉但各有侧重，建议按序完整阅读
