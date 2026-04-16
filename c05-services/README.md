# Chapter 5: 服务层

本章深入分析 Claude Code `src/services/` 目录下的核心服务模块。这些服务构成了 CLI 工具的基础设施层，负责 LLM 通信、外部工具集成、用户认证、上下文管理和可观测性。

## 文章列表

| 编号 | 标题 | 核心模块 | 关键主题 |
|------|------|----------|----------|
| 5.1 | [Anthropic API 客户端](./51-api-client.md) | `services/api/` | 多后端工厂、重试引擎、错误分类、Fast Mode 降级 |
| 5.2 | [MCP 服务器管理](./52-mcp-system.md) | `services/mcp/` | 多层配置合并、企业策略、插件去重、传输抽象 |
| 5.3 | [认证系统](./53-auth-and-oauth.md) | `services/oauth/` | OAuth 2.0 PKCE、双轨授权码、Token 刷新优化 |
| 5.4 | [上下文压缩](./54-compact-service.md) | `services/compact/` | 自动压缩触发、分组策略、prompt 工程、熔断器 |
| 5.5 | [分析与策略](./55-analytics-and-policy.md) | `services/analytics/`, `services/policyLimits/` | 事件队列、PII 双通道、fail-open 策略、ETag 缓存 |

## 架构总览

```mermaid
flowchart TB
    subgraph "应用层"
        UI[React/Ink UI]
        CMD[命令处理]
        TOOL[工具执行]
    end
    
    subgraph "服务层 (Chapter 5)"
        API[API Client<br/>5.1]
        MCP[MCP System<br/>5.2]
        AUTH[OAuth<br/>5.3]
        COMPACT[Compact<br/>5.4]
        ANALYTICS[Analytics<br/>5.5]
        POLICY[Policy Limits<br/>5.5]
    end
    
    subgraph "基础设施"
        SDK[Anthropic SDK]
        MCPSDK[MCP SDK]
        DD[Datadog]
        BACKEND[Anthropic Backend]
    end
    
    UI --> API
    CMD --> COMPACT
    TOOL --> MCP
    
    API --> AUTH
    API --> SDK
    MCP --> MCPSDK
    ANALYTICS --> DD
    POLICY --> BACKEND
    AUTH --> BACKEND
    
    API --> ANALYTICS
    MCP --> ANALYTICS
    COMPACT --> API
```

## 关键常量速查

| 常量 | 值 | 所属服务 | 说明 |
|------|----|----------|------|
| `AUTH_REQUEST_TIMEOUT_MS` | 30000 | OAuth | OAuth 请求超时 |
| `FETCH_TIMEOUT_MS` | 10000 | Policy Limits | 策略获取超时 |
| `DEFAULT_MAX_RETRIES` | 5 | Policy Limits | 策略获取最大重试 |
| `TEAM_MEMORY_SYNC_TIMEOUT_MS` | 30000 | Team Memory | 团队记忆同步超时 |
| `DEFAULT_MAX_RETRIES` (API) | 10 | API Client | API 最大重试 |
| `BASE_DELAY_MS` | 500 | API Client | 重试基础延迟 |
| `MAX_529_RETRIES` | 3 | API Client | 529 连续触发后降级 |
| `AUTOCOMPACT_BUFFER_TOKENS` | 13000 | Compact | 自动压缩缓冲 |
| `POLLING_INTERVAL_MS` | 3600000 | Policy Limits | 后台轮询间隔 |

## 设计主题

贯穿本章的几个关键设计主题：

1. **Fail-Open vs Fail-Closed** -- 策略限制默认允许（fail-open），但 HIPAA 场景例外。API 重试在后台查询源遇到 529 时立即放弃（不放大级联故障）。

2. **延迟初始化** -- 分析 Sink 延迟绑定、Bedrock/Vertex SDK 延迟导入、策略限制延迟加载，都是为了最小化冷启动时间。

3. **类型系统作为安全屏障** -- `AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS` 类型标记、Zod schema 验证配置、discriminated union 约束传输类型。

4. **双轨/多轨降级** -- OAuth 自动+手动流程、Session Memory+传统压缩、Fast Mode 短等待+长冷却。

## 导航

| 上一章 | 下一章 |
|--------|--------|
| [Chapter 4](../c04/) | [Chapter 6](../c06/) |
