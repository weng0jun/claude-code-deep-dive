# 34 -- 核心工具详解：FileRead / FileEdit / FileWrite / Bash

## 涉及的文件

| 文件 | 行数 | 角色 |
|------|------|------|
| `src/tools/FileReadTool/FileReadTool.ts` | ~800 | 文件读取：文本、图片、PDF、Notebook |
| `src/tools/FileReadTool/prompt.ts` | ~100 | FileRead 的系统提示词 |
| `src/tools/FileReadTool/limits.ts` | ~40 | Token/字节限制配置 |
| `src/tools/FileEditTool/FileEditTool.ts` | ~400 | 精确字符串替换编辑 |
| `src/tools/FileEditTool/types.ts` | ~60 | 输入/输出 schema |
| `src/tools/FileEditTool/utils.ts` | ~200 | diff 生成、字符串匹配 |
| `src/tools/FileWriteTool/FileWriteTool.ts` | ~400 | 完整文件写入 |
| `src/tools/BashTool/BashTool.tsx` | ~1200 | Shell 命令执行 |
| `src/tools/BashTool/bashPermissions.ts` | ~400 | Bash 命令权限分析 |
| `src/tools/BashTool/commandSemantics.ts` | ~150 | 命令语义分析 |
| `src/tools/BashTool/sedEditParser.ts` | ~200 | sed 命令解析 |

---

## 1. FileReadTool -- 万能文件读取器

FileReadTool 不只是简单的 `cat` 命令，它是一个能处理文本、图片、PDF、Jupyter Notebook 的多格式读取器。

### 1.1 输入 Schema

```typescript
// 从 prompt.ts 和 FileReadTool.ts 综合
inputSchema: z.strictObject({
  file_path: z.string(),       // 绝对路径
  offset: z.number().optional(), // 起始行号（0-based）
  limit: z.number().optional(),  // 读取行数
  pages: z.string().optional(),  // PDF 页码范围，如 "1-5"
})
```

### 1.2 格式分发逻辑

FileReadTool 的 `call` 方法根据文件扩展名和内容分发到不同的处理路径：

```mermaid
graph TD
    A["file_path"] --> B{"扩展名判断"}
    B -->|".ipynb"| C["readNotebook()"]
    B -->|".pdf"| D["readPDF() / extractPDFPages()"]
    B -->|"图片扩展名"| E["图片处理<br/>resize + base64"]
    B -->|"二进制扩展名"| F["拒绝：Binary file"]
    B -->|"其他"| G["文本读取"]
    
    G --> H{"文件大小检查"}
    H -->|"超过限制"| I["截断 + 提示"]
    H -->|"正常"| J["addLineNumbers()"]
    
    E --> K{"Token 限制"}
    K -->|"超过"| L["compressImageBuffer()"]
    K -->|"正常"| M["base64 ImageSource"]
```

### 1.3 关键安全措施

```typescript
// file: src/tools/FileReadTool/FileReadTool.ts:98-104
const BLOCKED_DEVICE_PATHS = new Set([
  '/dev/zero',    // 无限输出
  '/dev/random', '/dev/urandom',  // 同上
  '/dev/stdin', '/dev/fd/0',      // 阻塞输入
])
```

### 1.4 并发安全与权限

```typescript
isReadOnly: () => true           // 只读操作
isConcurrencySafe: () => true    // 可并发执行
maxResultSizeChars: Infinity     // 结果永不持久化（避免 Read -> file -> Read 循环）
```

> **设计洞察：maxResultSizeChars = Infinity 的原因**
>
> FileReadTool 将 `maxResultSizeChars` 设为 `Infinity`，看似危险但有充分理由：如果大结果被持久化到临时文件，模型可能用 FileReadTool 再去读那个文件，形成无限循环。FileReadTool 自身通过 `limits.ts` 中的 Token/字节限制来控制输出大小。

### 1.5 FileState 缓存

FileReadTool 在每次读取后更新 `readFileState` 缓存：

```typescript
// 简化伪代码
context.readFileState.set(filePath, {
  content: fileContent,
  modTime: lastModified,
  lineCount: lines.length,
})
```

这个缓存被 FileEditTool 用来检测文件是否在 Claude 读取后被外部修改（`FILE_UNEXPECTEDLY_MODIFIED_ERROR`）。

---

## 2. FileEditTool -- 精确字符串替换

FileEditTool 是 Claude Code 的核心编辑工具，基于精确字符串匹配（而非行号或 diff 补丁）进行文件修改。

### 2.1 输入 Schema

```typescript
// file: src/tools/FileEditTool/types.ts
export const inputSchema = lazySchema(() =>
  z.strictObject({
    file_path: z.string().describe('The absolute path to the file to modify'),
    old_string: z.string().describe('The text to replace'),
    new_string: z.string().describe('The text to replace it with (must be different)'),
    replace_all: z.boolean().default(false).describe('Replace all occurrences'),
  })
)
```

### 2.2 核心执行逻辑

```mermaid
sequenceDiagram
    participant M as Model
    participant E as FileEditTool
    participant F as Filesystem
    participant C as FileState Cache

    M->>E: { file_path, old_string, new_string }
    E->>F: readFileSyncWithMetadata(file_path)
    E->>C: 检查 modTime 是否变化
    
    alt 文件被外部修改
        E-->>M: FILE_UNEXPECTEDLY_MODIFIED_ERROR
    end
    
    E->>E: findActualString(content, old_string)
    
    alt old_string 不唯一
        E-->>M: "old_string must be unique"
    end
    
    E->>E: content.replace(old_string, new_string)
    E->>F: writeTextContent(file_path, newContent)
    E->>E: getPatchForEdit() -- 生成 diff
    E->>C: 更新 readFileState
    E-->>M: { diff, snippet }
```

### 2.3 字符串匹配的健壮性

`findActualString`（`utils.ts`）不做简单的 `indexOf`，它处理了引号风格差异：

```typescript
// file: src/tools/FileEditTool/utils.ts（简化）
export function findActualString(content: string, target: string): string | null {
  // 1. 精确匹配
  if (content.includes(target)) return target
  // 2. 尝试引号风格转换（单引号/双引号/反引号互换）
  const preserved = preserveQuoteStyle(content, target)
  if (preserved && content.includes(preserved)) return preserved
  return null
}
```

`preserveQuoteStyle` 处理了一个常见问题：模型生成的 `old_string` 可能使用了与文件中不同的引号风格。

### 2.4 并发修改检测

```typescript
// file: src/tools/FileEditTool/constants.ts
export const FILE_UNEXPECTEDLY_MODIFIED_ERROR =
  'File has been modified since it was last read'
```

当 `readFileState` 缓存中的 modTime 与磁盘上的不一致时，FileEditTool 拒绝执行编辑，要求模型先重新读取文件。

> **设计洞察：乐观并发控制**
>
> FileEditTool 使用文件修改时间实现乐观并发控制。与传统的悲观锁不同，它不阻止读取，而是在写入时检测冲突。这对 Claude Code 的场景非常合适：用户可能在 Claude 编辑的间隙手动修改文件，乐观检测能发现这种冲突。

### 2.5 LSP 通知

编辑成功后，FileEditTool 通知 LSP 服务器和 VS Code：

```typescript
// 简化
clearDeliveredDiagnosticsForFile(expandedPath)  // 清除旧诊断
getLspServerManager()?.notifyDidChange(expandedPath)  // 通知 LSP
notifyVscodeFileUpdated(expandedPath)  // 通知 VS Code MCP
```

---

## 3. FileWriteTool -- 完整文件写入

FileWriteTool 用于创建新文件或完全重写现有文件。

### 3.1 与 FileEditTool 的分工

| 特性 | FileEditTool | FileWriteTool |
|------|-------------|--------------|
| 用途 | 修改现有文件的部分内容 | 创建新文件或完全重写 |
| 输入 | old_string + new_string | content（完整内容） |
| 并发修改检测 | 有 | 有（写入前也检查 modTime） |
| 权限 | 写权限 | 写权限 |
| isDestructive | false | false |

### 3.2 输入 Schema

```typescript
// file: src/tools/FileWriteTool/FileWriteTool.ts:56-60（简化）
const inputSchema = lazySchema(() =>
  z.strictObject({
    file_path: z.string().describe('The absolute path to the file'),
    content: z.string().describe('The content to write to the file'),
  })
)
```

### 3.3 文件写入安全

FileWriteTool 同样检查文件是否被外部修改，并且在写入前创建目录（如果不存在）：

```typescript
// 简化伪代码
// 1. 检查现有文件的 modTime
// 2. 确保父目录存在
// 3. 写入文件内容（保持原有行尾格式）
// 4. 生成 diff 用于 UI 显示
// 5. 更新 readFileState 缓存
// 6. 通知 LSP / VS Code
```

---

## 4. BashTool -- Shell 命令执行引擎

BashTool 是 42 个工具中最复杂的一个（~1200 行），因为 Shell 命令的安全性和语义分析需要大量逻辑。

### 4.1 输入 Schema

```typescript
// 简化，从 BashTool.tsx 提取
inputSchema: z.strictObject({
  command: z.string().describe('The bash command to run'),
  timeout: z.number().optional().describe('Timeout in milliseconds'),
  description: z.string().optional().describe('Description of what the command does'),
  run_in_background: z.boolean().optional().describe('Run in background'),
  dangerouslyDisableSandbox: z.boolean().optional(),
})
```

注意 `_simulatedSedEdit` 字段不在 schema 中 -- 它是 `strictObject` 显式排除的内部字段，只能由权限系统注入。

### 4.2 并发安全性判断

BashTool 的 `isConcurrencySafe` 分析命令内容来决定：

```typescript
// 简化伪代码
isConcurrencySafe(input) {
  // 1. 解析命令为 AST
  // 2. 检查所有子命令是否为只读操作
  // 3. 检查是否包含 cd（改变工作目录 -> 不安全）
  // 4. 只有确认全部只读才返回 true
  return isReadOnly(input)
}
```

### 4.3 命令语义分类

`isSearchOrReadBashCommand`（第 95-120 行）将 Bash 命令分类为搜索/读取/列表操作，用于 UI 折叠显示：

```typescript
// file: src/tools/BashTool/BashTool.tsx:60-78
const BASH_SEARCH_COMMANDS = new Set([
  'find', 'grep', 'rg', 'ag', 'ack', 'locate', 'which', 'whereis'
])
const BASH_READ_COMMANDS = new Set([
  'cat', 'head', 'tail', 'less', 'more',
  'wc', 'stat', 'file', 'strings',
  'jq', 'awk', 'cut', 'sort', 'uniq', 'tr'
])
const BASH_LIST_COMMANDS = new Set(['ls', 'tree', 'du'])
const BASH_SEMANTIC_NEUTRAL_COMMANDS = new Set([
  'echo', 'printf', 'true', 'false', ':'  // bash no-op
])
```

管道中所有部分（排除语义中性命令后）都必须是搜索/读取命令，整个命令才被视为可折叠：

```
ls | grep foo       -> isList=true (ls 被 grep 覆盖为 search)
cat f | jq .data    -> isRead=true
cat f | rm foo      -> false (rm 不是读取命令)
ls && echo "---"    -> isList=true (echo 是中性的)
```

### 4.4 权限系统

BashTool 有整个工具集中最复杂的权限逻辑，分布在 `bashPermissions.ts`：

```mermaid
graph TD
    A["Bash 命令"] --> B{"AST 解析"}
    B --> C["逐命令检查"]
    C --> D{"匹配 allow 规则?"}
    D -->|"命中 prefix rule"| E["允许"]
    D -->|"未命中"| F{"匹配 deny 规则?"}
    F -->|"命中"| G["拒绝"]
    F -->|"未命中"| H{"分类器判断"}
    H -->|"安全"| I["允许"]
    H -->|"不安全"| J["询问用户"]
    
    style E fill:#dfd
    style G fill:#fdd
```

关键函数 `bashToolHasPermission` 支持通配符模式匹配：

```typescript
// settings.json 中的规则示例
{
  "allowedTools": ["Bash(git *)"],    // 允许所有 git 子命令
  "deniedTools": ["Bash(rm -rf *)"]   // 禁止 rm -rf
}
```

`preparePermissionMatcher` 解析命令 AST，对每个子命令提取前缀，然后与模式进行通配符匹配。

### 4.5 sed 命令特殊处理

`sedEditParser.ts` 将 `sed -i` 命令转换为结构化的编辑操作：

```typescript
// file: src/tools/BashTool/sedEditParser.ts（概念）
// 输入: sed -i 's/old/new/g' file.txt
// 输出: { filePath: 'file.txt', oldString: 'old', newString: 'new', isGlobal: true }
```

这使得 `sed` 编辑可以走与 FileEditTool 相同的权限检查路径（`SedEditPermissionRequest`），并在 UI 中显示 diff 预览。

### 4.6 后台执行

BashTool 支持 `run_in_background` 参数，将长时间运行的命令转为后台任务：

```typescript
// file: src/tools/BashTool/BashTool.tsx:56-57
const PROGRESS_THRESHOLD_MS = 2000       // 2 秒后显示进度
const ASSISTANT_BLOCKING_BUDGET_MS = 15_000  // 助手模式下 15 秒自动后台化
```

> **设计洞察：进度阈值与自动后台化**
>
> BashTool 不会在命令启动时立即显示进度信息。`PROGRESS_THRESHOLD_MS = 2000` 意味着只有运行超过 2 秒的命令才显示进度条。这避免了快速命令（`ls`, `cat`）产生不必要的进度闪烁。在助手模式（KAIROS）下，超过 15 秒的阻塞命令会被自动转入后台。

### 4.7 沙箱支持

```typescript
// file: src/tools/BashTool/shouldUseSandbox.ts
export function shouldUseSandbox(): boolean {
  // 检查是否启用了沙箱模式
  // 沙箱通过 SandboxManager 管理
}
```

当沙箱启用时，BashTool 的命令在隔离环境中执行，防止对主机系统的意外修改。

### 4.8 输出处理

BashTool 的输出处理包括：
- 截断超长输出（使用 `EndTruncatingAccumulator`）
- 图片输出检测与 resize（`isImageOutput` + `resizeShellImageOutput`）
- 空行压缩（`stripEmptyLines`）
- 工作目录异常时的自动重置（`resetCwdIfOutsideProject`）

---

## 5. 四个核心工具的对比

| 特性 | FileRead | FileEdit | FileWrite | Bash |
|------|----------|----------|-----------|------|
| isReadOnly | true | false | false | 取决于命令 |
| isConcurrencySafe | true | false | false | 取决于命令 |
| isDestructive | false | false | false | 取决于命令 |
| maxResultSizeChars | Infinity | 100,000 | 100,000 | 100,000 |
| shouldDefer | false | false | false | false |
| 修改检测 | -- | modTime | modTime | -- |
| LSP 通知 | -- | 有 | 有 | -- |
| 权限复杂度 | 低（只读） | 中（写权限） | 中（写权限） | 高（命令分析） |
| 源文件行数 | ~800 | ~400 | ~400 | ~1200 |

> **设计洞察：FileEdit 的 strict: true**
>
> FileEditTool 设置了 `strict: true`，这使得 API 端启用严格模式，更严格地遵循工具指令和参数 schema。这对于编辑工具尤其重要 -- `old_string` 和 `new_string` 必须精确无误，任何额外字段或格式偏差都可能导致错误的编辑。

---

## 总结

四个核心工具体现了 Claude Code 工具设计的不同面向：

1. **FileReadTool** -- 多格式读取的统一接口，通过 `maxResultSizeChars = Infinity` 避免结果持久化循环
2. **FileEditTool** -- 精确字符串替换，乐观并发控制，引号风格自适应
3. **FileWriteTool** -- 完整文件写入，与 FileEditTool 共享安全机制
4. **BashTool** -- 最复杂的工具，命令语义分析、通配符权限匹配、sed 解析、沙箱、后台执行

---

[上一篇: 33 -- 工具执行引擎](33-tool-execution.md) | [下一篇: 35 -- Agent 协作工具和特殊工具](35-agent-and-special-tools.md)
