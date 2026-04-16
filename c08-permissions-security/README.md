# Chapter 8: 权限与安全模型 (c08-permissions-security)

本章深入解析 Claude Code 的工具执行权限系统 -- 从权限模式定义、检查流程到安全边界的完整技术细节。

## 核心问题

> 工具执行的权限检查如何工作？

Claude Code 采用 **fail-closed** 默认策略：工具默认 `isConcurrencySafe=false`、`isReadOnly=false`，权限系统在没有明确放行证据时一律要求用户确认。本章覆盖权限系统的三个层面。

## 文章列表

| 序号 | 文件 | 标题 | 关键内容 |
|------|------|------|----------|
| 81 | [81-permission-model.md](./81-permission-model.md) | 权限模型 | PermissionMode 类型体系、7 种权限模式、3 层规则（allow/deny/ask）、规则来源与优先级 |
| 82 | [82-permission-check-flow.md](./82-permission-check-flow.md) | 权限检查流程 | PreToolUse hook 链、hasPermissionsToUseTool 决策管线、auto 模式分类器、Bash 子命令拆分检查 |
| 83 | [83-security-boundaries.md](./83-security-boundaries.md) | 安全边界 | Sandbox 模式、文件系统路径约束、Shell 命令安全（AST 解析 + 语义检查）、MCP 工具权限 |

## 与邻章的关系

- **c03（工具系统）** 已覆盖工具的 `isReadOnly` / `isConcurrencySafe` 属性定义，本章聚焦权限检查的完整逻辑管线
- **c07（UI 组件）** 覆盖了权限弹窗的 React/Ink 组件，本章聚焦后端决策逻辑

## 关键目录

```
src/types/permissions.ts          -- 纯类型定义（打破循环依赖）
src/utils/permissions/
  PermissionMode.ts               -- 模式枚举与配置
  permissions.ts                  -- 核心权限检查函数
  permissionSetup.ts              -- 权限初始化与模式转换
  getNextPermissionMode.ts        -- Shift+Tab 循环切换逻辑
  PermissionUpdateSchema.ts       -- 权限更新 Zod schema
  permissionRuleParser.ts         -- 规则解析（Bash(prefix:*) 语法）
  bashClassifier.ts               -- Bash prompt 级分类器
  yoloClassifier.ts               -- auto 模式转录分类器
  denialTracking.ts               -- 连续拒绝追踪与降级
  pathValidation.ts               -- 文件系统路径约束
src/tools/BashTool/
  bashPermissions.ts              -- Bash 命令权限检查
  modeValidation.ts               -- 模式级别命令白名单
  shouldUseSandbox.ts             -- Sandbox 启用判定
  readOnlyValidation.ts           -- 只读命令判定
src/utils/sandbox/
  sandbox-adapter.ts              -- Sandbox 运行时适配器
src/services/tools/
  toolHooks.ts                    -- PreToolUse / PostToolUse hook 执行
```
