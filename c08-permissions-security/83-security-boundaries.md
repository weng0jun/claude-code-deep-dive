# 83 -- 安全边界

## 涉及的文件

| 文件 | 职责 |
|------|------|
| `src/utils/sandbox/sandbox-adapter.ts` | Sandbox 运行时适配器，将 Claude Code 设置转换为沙箱配置 |
| `src/tools/BashTool/shouldUseSandbox.ts` | 判断命令是否应在沙箱中执行 |
| `src/utils/permissions/filesystem.ts` | 文件系统路径安全检查、危险目录定义 |
| `src/utils/permissions/pathValidation.ts` | 路径约束验证（工作目录边界、输出重定向） |
| `src/tools/BashTool/bashPermissions.ts` | Shell 命令安全（AST 解析、包装命令剥离、环境变量白名单） |
| `src/tools/BashTool/readOnlyValidation.ts` | 只读命令判定 |
| `src/tools/BashTool/bashSecurity.ts` | 命令注入检测（legacy 路径） |
| `src/utils/permissions/dangerousPatterns.ts` | 危险命令模式定义 |
| `src/services/mcp/mcpStringUtils.ts` | MCP 工具名称解析与权限匹配 |

---

## 1. Sandbox 模式

Claude Code 的 Sandbox 是基于 `@anthropic-ai/sandbox-runtime` 包的操作系统级隔离，它在 Bash 命令执行层提供了**最后一道防线**。Sandbox 在权限系统之下独立运行 -- 即使权限系统允许了一个命令，Sandbox 仍然限制该命令能访问的文件系统和网络资源。

### 1.1 Sandbox 启用判定

`shouldUseSandbox` 函数决定一个命令是否应在沙箱中执行：

```typescript
// src/tools/BashTool/shouldUseSandbox.ts

export function shouldUseSandbox(input: Partial<SandboxInput>): boolean {
  // 沙箱功能未开启
  if (!SandboxManager.isSandboxingEnabled()) return false

  // 用户显式禁用且策略允许
  if (input.dangerouslyDisableSandbox && SandboxManager.areUnsandboxedCommandsAllowed()) {
    return false
  }

  if (!input.command) return false

  // 命令匹配用户配置的排除列表
  if (containsExcludedCommand(input.command)) return false

  return true
}
```

排除命令（`excludedCommands`）的匹配支持三种语法：

- 前缀匹配：`docker:*` 匹配 `docker ps`、`docker build` 等
- 精确匹配：`docker compose up` 仅匹配这个完整命令
- 通配符：`docker *compose*` 匹配包含 compose 的 docker 命令

源代码注释中明确指出：**excludedCommands 不是安全边界**。它是用户便利功能，权限弹窗才是实际的安全控制。

### 1.2 Sandbox 配置转换

`convertToSandboxRuntimeConfig` 将 Claude Code 的 `settings.json` 转换为沙箱运行时配置。关键的安全决策包括：

**文件系统写保护**：

| 路径 | 保护策略 |
|------|----------|
| `settings.json` 文件（所有来源） | 始终拒绝写入 |
| `.claude/skills/` | 始终拒绝写入 |
| 裸 Git 仓库文件（HEAD、objects、refs、hooks、config） | 存在则拒绝写入，不存在则执行后清理 |
| managed settings drop-in 目录 | 始终拒绝写入 |

**网络域名控制**：
- 从 `WebFetch` 工具的 allow 规则中提取允许的域名（`domain:` 前缀）
- 从 deny 规则中提取拒绝的域名
- `policySettings` 支持 `allowManagedDomainsOnly` 模式，仅使用策略级域名

**路径解析**：Claude Code 使用特殊的路径前缀语法：

```
//path  -> 绝对路径（去掉第一个 /）：//.aws/** -> /.aws/**
/path   -> 相对于设置文件目录：/foo/** -> ${SETTINGS_DIR}/foo/**
~/path  -> 传递给沙箱运行时处理
./path  -> 传递给沙箱运行时处理
```

> **设计洞察 -- 裸 Git 仓库攻击防护**
>
> Sandbox 显式保护 `HEAD`、`objects`、`refs`、`hooks`、`config` 这 5 个文件/目录。原因是 Git 的 `is_git_directory()` 检查：如果当前工作目录包含这些文件，Git 会将其视为裸仓库。攻击者可以植入这些文件并在 `config` 中设置 `core.fsmonitor`，当未沙箱化的 `git` 命令执行时就会触发任意代码执行。对于已存在的文件，Sandbox 通过只读绑定挂载保护；对于不存在的文件，通过 `scrubBareGitRepoFiles()` 在命令执行后清理可能被植入的文件。

### 1.3 autoAllowBashIfSandboxed

当 Sandbox 和 `autoAllowBashIfSandboxed` 同时启用时，在 Sandbox 内运行的命令可以自动获得权限，无需用户确认。但这个自动允许仍然受 deny/ask 规则约束：

```typescript
// bashPermissions.ts: checkSandboxAutoAllow

function checkSandboxAutoAllow(input, toolPermissionContext): PermissionResult {
  // 先检查全命令的 deny/ask 规则
  const { matchingDenyRules, matchingAskRules } = matchingRulesForInput(input, toolPermissionContext, 'prefix')

  if (matchingDenyRules[0]) return { behavior: 'deny', ... }

  // 再检查复合命令的每个子命令
  const subcommands = splitCommand(command)
  if (subcommands.length > 1) {
    for (const sub of subcommands) {
      const subResult = matchingRulesForInput({ command: sub }, ...)
      if (subResult.matchingDenyRules[0]) return { behavior: 'deny', ... }
    }
  }

  if (matchingAskRules[0]) return { behavior: 'ask', ... }

  // 无显式规则 -> 自动允许（Sandbox 提供保护）
  return { behavior: 'allow', decisionReason: { type: 'other', reason: 'Auto-allowed with sandbox' } }
}
```

---

## 2. 文件系统访问控制

### 2.1 危险目录

系统定义了 4 个"危险目录"，对这些目录的写操作始终需要额外确认：

```typescript
// src/utils/permissions/filesystem.ts

export const DANGEROUS_DIRECTORIES = [
  '.git',
  '.vscode',
  '.idea',
  '.claude',
] as const
```

`checkPathSafetyForAutoEdit` 函数在文件写入前检查路径安全性。它的返回值包含 `classifierApprovable` 字段，区分两类敏感路径：

| 路径类型 | classifierApprovable | 含义 |
|----------|---------------------|------|
| Windows 路径模式攻击 | `false` | auto 模式分类器也不能自动审批，必须交互确认 |
| Claude 配置文件 | `true` | auto 模式分类器可以看到上下文后决定 |
| shell 配置文件（.bashrc 等） | `true` | 分类器可以审批 |
| 危险目录下的文件 | `true` | 分类器可以审批 |

大小写规范化是安全检查的重要部分：

```typescript
export function normalizeCaseForComparison(path: string): string {
  return path.toLowerCase()
}
```

这防止了在大小写不敏感的文件系统（macOS/Windows）上通过 `.cLauDe/Settings.locaL.json` 绕过路径检查。

### 2.2 工作目录边界

Claude Code 默认将文件操作限制在工作目录（`cwd`）及其子目录内。用户可以通过以下方式扩展边界：

- CLI 参数 `--add-dir`
- 会话中使用 `/add-dir` 命令
- `settings.json` 的 `permissions.additionalDirectories`

路径约束检查在 `checkPathConstraints`（`pathValidation.ts`）中实现，它检查 Bash 命令中的：

- 文件参数路径
- 输出重定向目标（`>`, `>>` 操作符后的路径）
- `cd` + 其他命令的复合操作

```mermaid
graph TD
    CMD[Bash 命令] --> PARSE[解析文件参数和重定向]
    PARSE --> CWD{路径在<br/>工作目录内?}
    CWD -->|是| SAFE{安全路径检查}
    CWD -->|否| ADD{在额外目录内?}
    ADD -->|是| SAFE
    ADD -->|否| ASK[需要用户确认<br/>+ 建议添加目录]
    SAFE -->|危险目录| SAFETY[safetyCheck:<br/>需要确认]
    SAFE -->|正常目录| PASS[passthrough]

    CMD --> CD{包含 cd?}
    CD -->|是 + git| BLOCK[阻止:<br/>裸仓库攻击防护]
    CD -->|是 + 写操作| WARN[需要确认:<br/>cd 改变上下文]
```

---

## 3. Shell 命令安全

### 3.1 AST 解析（tree-sitter）

Claude Code 使用 tree-sitter 的 WASM 绑定来解析 Bash 命令，这是比 legacy 正则表达式方法更可靠的安全检查路径：

```typescript
// bashPermissions.ts: bashToolHasPermission

// 阶段 0: AST 安全解析
let astRoot = await parseCommandRaw(input.command)
let astResult = parseForSecurityFromAst(input.command, astRoot)
```

AST 解析结果分为三种：

| 结果 | 含义 | 后续处理 |
|------|------|----------|
| `simple` | 纯命令列表，无危险结构 | 进入子命令逐一检查 |
| `too-complex` | 包含命令替换、控制流、shell 展开等 | 检查 deny 规则后返回 ask |
| `parse-unavailable` | tree-sitter 不可用 | 回退到 legacy 正则检查 |

对于 `simple` 结果，`checkSemantics` 进一步检查语义级危险：

```typescript
if (astResult.kind === 'simple') {
  const sem = checkSemantics(astResult.commands)
  if (!sem.ok) {
    // 语义危险（zsh builtins、eval、source 等）-> 先检查 deny，再 ask
    const earlyExit = checkSemanticsDeny(input, appState.toolPermissionContext, astResult.commands)
    if (earlyExit !== null) return earlyExit
    return { behavior: 'ask', ... }
  }
}
```

### 3.2 安全包装命令剥离

`stripSafeWrappers` 在权限规则匹配前剥离安全的命令前缀，使 `timeout 10 npm install foo` 能匹配 `Bash(npm install:*)` 规则：

```typescript
// 安全包装命令列表
const SAFE_WRAPPER_PATTERNS = [
  /^timeout[ \t]+.../,      // timeout N cmd
  /^time[ \t]+.../,          // time cmd
  /^nice(?:[ \t]+-n...)?/,   // nice [-n N] cmd
  /^stdbuf(?:[ \t]+-[ioe]...)+/, // stdbuf -o0 cmd
  /^nohup[ \t]+.../,         // nohup cmd
]
```

剥离分为两个阶段：

1. **Phase 1**：只剥离安全环境变量（`NODE_ENV`、`RUST_LOG` 等白名单变量）和注释
2. **Phase 2**：只剥离安全包装命令和注释，**不再剥离环境变量**

阶段分离是安全关键：包装命令后的环境变量不是 shell 赋值，而是**被执行的命令**。`nohup FOO=bar cmd` 中 `FOO=bar` 是传递给 cmd 的，但 `nohup` 使用 `execvp` 执行参数，不做 shell 赋值 -- HackerOne #3543050 报告指出了这个漏洞。

### 3.3 环境变量白名单

环境变量白名单是安全敏感的，分为两个层级：

**通用白名单（SAFE_ENV_VARS）** -- 所有用户生效：

| 类别 | 变量示例 |
|------|---------|
| 构建配置 | `GOEXPERIMENT`, `GOOS`, `CGO_ENABLED`, `GO111MODULE` |
| 日志/调试 | `RUST_BACKTRACE`, `RUST_LOG` |
| 运行时环境 | `NODE_ENV`, `PYTHONUNBUFFERED` |
| 本地化 | `LANG`, `LC_ALL`, `TZ` |
| 终端 | `TERM`, `NO_COLOR`, `FORCE_COLOR` |
| API 密钥 | `ANTHROPIC_API_KEY` |

**员工专用白名单（ANT_ONLY_SAFE_ENV_VARS）** -- 仅 `USER_TYPE === 'ant'` 时生效：

| 类别 | 变量示例 |
|------|---------|
| 容器/K8s | `KUBECONFIG`, `DOCKER_HOST` |
| 云平台 | `AWS_PROFILE`, `CLOUDSDK_CORE_PROJECT` |
| GPU | `CUDA_VISIBLE_DEVICES` |
| 内部工具 | `COO_CLUSTER`, `ANT_ENVIRONMENT` |

源代码注释明确标注了**绝对不能加入白名单**的变量：

```
// SECURITY: 以下变量绝不能加入白名单：
// - PATH, LD_PRELOAD, LD_LIBRARY_PATH, DYLD_*（执行/库加载）
// - PYTHONPATH, NODE_PATH, CLASSPATH, RUBYLIB（模块加载）
// - GOFLAGS, RUSTFLAGS, NODE_OPTIONS（可包含代码执行标志）
// - HOME, TMPDIR, SHELL, BASH_ENV（影响系统行为）
```

> **设计洞察 -- deny 规则的不对称剥离**
>
> allow 规则匹配使用 `stripSafeWrappers`（仅剥离白名单变量），而 deny/ask 规则匹配使用 `stripAllLeadingEnvVars`（剥离所有环境变量前缀）。这种不对称确保：`DOCKER_HOST=evil.com docker ps` 不会被 `Bash(docker ps:*)` allow 规则自动允许（因为 DOCKER_HOST 不在白名单中），但 `FOO=bar rm -rf /` 会被 `Bash(rm:*)` deny 规则正确拦截（因为 deny 剥离一切前缀）。安全设计的核心原则：**allow 要精确，deny 要宽泛**。

### 3.4 复合命令安全

复合命令（使用 `&&`、`||`、`;`、`|` 连接的命令）需要特殊处理：

1. **cd + git 阻断**：包含 `cd` 和 `git` 的复合命令直接要求确认，防止 `cd /malicious/dir && git status` 触发裸仓库的 `core.fsmonitor` 执行

2. **前缀规则不匹配复合命令**：`Bash(cd:*)` 不会匹配 `cd /path && python3 evil.py`，因为 `filterRulesByContentsMatchingInput` 在前缀匹配模式下会检测复合命令并返回 false

3. **子命令扇出上限**：最多 50 个子命令（`MAX_SUBCOMMANDS_FOR_SECURITY_CHECK`），超过则直接 ask

4. **规则建议上限**：复合命令最多建议 5 条规则（`MAX_SUGGESTED_RULES_FOR_COMPOUND`）

### 3.5 裸 shell 前缀阻断

`BARE_SHELL_PREFIXES` 定义了不允许生成前缀建议规则的命令 -- 因为 `Bash(sh:*)` 等于 `Bash(*)`：

```typescript
const BARE_SHELL_PREFIXES = new Set([
  'sh', 'bash', 'zsh', 'fish', 'csh', 'tcsh', 'ksh', 'dash',
  'cmd', 'powershell', 'pwsh',
  'env', 'xargs',          // 执行参数作为命令
  'nice', 'stdbuf', 'nohup', 'timeout', 'time',  // 包装器
  'sudo', 'doas', 'pkexec', // 权限提升
])
```

---

## 4. MCP 工具权限

MCP（Model Context Protocol）工具的权限通过完全限定名称（fully qualified name）进行匹配：

```
mcp__<serverName>__<toolName>
```

权限规则支持三个粒度级别：

| 规则 | 匹配范围 |
|------|----------|
| `mcp__server1__tool1` | 精确匹配单个工具 |
| `mcp__server1` | 匹配 server1 下所有工具 |
| `mcp__server1__*` | 同上（通配符语法） |

匹配逻辑在 `toolMatchesRule` 中实现：

```typescript
// src/utils/permissions/permissions.ts

function toolMatchesRule(tool, rule): boolean {
  if (rule.ruleValue.ruleContent !== undefined) return false  // 有内容限定的不做工具级匹配

  const nameForRuleMatch = getToolNameForPermissionCheck(tool)

  // 直接名称匹配
  if (rule.ruleValue.toolName === nameForRuleMatch) return true

  // MCP 服务器级匹配
  const ruleInfo = mcpInfoFromString(rule.ruleValue.toolName)
  const toolInfo = mcpInfoFromString(nameForRuleMatch)

  return (
    ruleInfo !== null && toolInfo !== null &&
    (ruleInfo.toolName === undefined || ruleInfo.toolName === '*') &&
    ruleInfo.serverName === toolInfo.serverName
  )
}
```

在 skip-prefix 模式（`CLAUDE_AGENT_SDK_MCP_NO_PREFIX`）下，MCP 工具使用不带前缀的显示名称（如 `Write`），但权限匹配仍使用完全限定名称。这防止了与内置工具名称的冲突。

---

## 5. 权限决策的完整数据流

将前两篇的内容汇总，完整的权限决策数据流如下：

```mermaid
sequenceDiagram
    participant M as Model
    participant E as toolExecution
    participant H as PreToolUse Hooks
    participant R as resolveHookPermission
    participant P as hasPermissionsToUseTool
    participant T as tool.checkPermissions
    participant C as YOLO Classifier
    participant U as User (权限弹窗)

    M->>E: tool_use block
    E->>H: 执行 PreToolUse hooks
    alt hook 返回 allow
        H->>R: hookPermissionResult = allow
        R->>R: checkRuleBasedPermissions
        alt deny 规则命中
            R->>E: deny
        else 无规则阻拦
            R->>E: allow (hook 生效)
        end
    else hook 返回 deny
        H->>E: deny
    else 无决策
        H->>E: 进入正常流程
    end

    E->>P: canUseTool(tool, input, context)
    P->>P: 步骤 1a: deny 规则检查
    P->>P: 步骤 1b: ask 规则检查
    P->>T: 步骤 1c: tool.checkPermissions
    T->>P: PermissionResult
    P->>P: 步骤 1d-1g: 不可绕过检查
    P->>P: 步骤 2a: bypassPermissions?
    P->>P: 步骤 2b: allow 规则?
    P->>P: 步骤 3: passthrough -> ask

    alt mode = dontAsk
        P->>E: deny (ask 自动转 deny)
    else mode = auto
        P->>C: 运行分类器
        alt 分类器允许
            C->>E: allow
        else 分类器阻止
            C->>E: deny + 原因
        end
    else mode = default
        P->>U: 显示权限弹窗
        U->>E: allow/deny + 可选规则更新
    end
```

---

## 6. 安全不变量总结

基于源代码分析，Claude Code 权限系统维护以下安全不变量：

| 不变量 | 保障机制 |
|--------|----------|
| deny 规则不可覆盖 | 步骤 1a 在所有其他检查之前执行；hook allow 后仍执行 checkRuleBasedPermissions |
| 敏感路径写入始终需要确认 | safetyCheck（步骤 1g）在 bypassPermissions 之前执行 |
| auto 模式不能被危险规则绕过 | 进入 auto 时 stripDangerousPermissionsForAutoMode 移除 Bash(*)、python:* 等规则 |
| 复合命令中的 deny 不被降级 | 子命令 deny 检查在复合命令级 ask 返回之前执行 |
| Sandbox 设置文件写保护 | settings.json 路径始终在 denyWrite 列表中 |
| 裸 Git 仓库攻击防护 | HEAD/objects/refs/hooks/config 文件写保护 + 执行后清理 |
| 环境变量不绕过 deny | deny 规则使用 stripAllLeadingEnvVars（剥离所有前缀） |
| headless agent 不静默允许 | shouldAvoidPermissionPrompts 时 ask 自动转 deny |

---

## 导航

| 上一篇 | 当前 | 下一篇 |
|--------|------|--------|
| [82 - 权限检查流程](./82-permission-check-flow.md) | **83 - 安全边界** | [c09 - 下一章] |
