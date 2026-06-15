# Claude Code v2.1.88 — 架构概览：Loop / Memory / Context 与 Snip 压缩

> 本文基于对 `@anthropic-ai/claude-code` **2.1.88** 反编译源码的研读整理，
> 用于技术研究与学习参考。所有源码版权归 Anthropic 与 Claude 所有。

---

## 一、这个项目是什么

这是 **Claude Code v2.1.88 的反编译源码**，从 npm 包 `@anthropic-ai/claude-code` 解包出来的
TypeScript 源码（发布包本身只是一个打包后的 ~12MB `cli.js`）。

- **规模**：~1,884 个 `.ts/.tsx` 文件，~51 万行代码，最大单文件是 `src/query.ts`（~785KB，即主循环）
- **运行时**：Bun 编译，最终产物只需 Node.js >= 18
- **不完整**：108 个被 `feature()` 编译期门控的模块（守护进程、KAIROS 自主代理、上下文折叠等）
  在发布包里被死代码消除（DCE），源码里有引用但没实现
- **docs/** 里还有 5 篇中英双语深度分析（遥测、模型代号、卧底模式、远程控制、未来路线图）

核心思想其实很简单，就是一个**最小代理循环**：

```
用户 → messages[] → Claude API → 响应
                                  │
                        stop_reason == "tool_use"?
                       /                          \
                     是                           否
                  执行工具                      返回文本
              追加 tool_result
              循环回到 messages[]
```

整个 Claude Code 就是在这个循环外面包了一层生产级线束：权限、流式、并发、压缩、子代理、持久化、MCP。

---

## 二、Loop —— 代理循环

**核心调用链**：`QueryEngine.submitMessage()`（SDK 入口）→ `query()` → `queryLoop()`
（`src/query.ts:241`，一个 `while(true)` 无限循环）。

每一轮循环（turn）做 6 件事：

1. **消息准备 & 压缩**：依次应用 snip 压缩、microcompact、context collapse、autoCompact（`query.ts:401-543`）
2. **调用 API + 流式处理**：`deps.callModel()` 流式拉取响应，解析
   `message_start / content_block_delta / message_delta / message_stop` 事件
3. **判断是否继续**：靠布尔量 `needsFollowUp`（`query.ts:558`）。只要响应里出现 `tool_use` 块就置为 `true`
4. **执行工具**（如果 `needsFollowUp`）
5. **附件/记忆注入**：加载队列命令、记忆预取附件、技能发现
6. **状态转换**：把 `assistantMessages + toolResults` 拼进新 `messages[]`，`continue` 回到循环顶部

**工具执行有两套执行器**：

- **`StreamingToolExecutor`**（边流边执行）：模型还在输出时就开始跑工具。根据工具的
  `isConcurrencySafe` 决定并发——并发安全的可以并行，不安全的（如 Bash）独占阻塞
- **`runTools`**（备用，关闭流式时用）：按并发安全性分批，并发批默认并发度 10
  （`CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY`），串行批逐个跑

**`stop_reason` 决策**（`query.ts:1062`）：

- `tool_use` → 继续循环执行工具
- `end_turn` → 正常结束，跑 stop hooks（这里会触发记忆自动提取）
- `max_tokens` → 触发恢复（升到 64k 输出 token 或重试）
- `413 / prompt_too_long` → 触发 reactive compact

---

## 三、Memory —— 跨会话记忆系统

存储位置：`~/.claude/projects/<git-root>/memory/`，核心代码在 `src/memdir/`。

**文件结构**：

```
memory/
├── MEMORY.md          # 索引（最多 200 行 / 25KB，超出截断）
├── user_*.md          # 4 种闭合类型：user / feedback / project / reference
├── logs/YYYY/MM/...   # KAIROS 助手模式的日志
└── team/MEMORY.md     # 团队共享记忆（需 TEAMMEM 特性）
```

每个记忆文件带 YAML frontmatter（`name / description / type`）。最多 200 个文件，按 mtime 倒序。

**加载层级**（从低到高优先级，都进系统提示）：

1. Managed `/etc/claude-code/CLAUDE.md`（管理员）
2. User `~/.claude/CLAUDE.md`
3. Project `CLAUDE.md` / `.claude/CLAUDE.md` / `.claude/rules/*.md`
4. Local `CLAUDE.local.md`
5. AutoMem `memory/MEMORY.md`
6. TeamMem `memory/team/MEMORY.md`

CLAUDE.md 支持 `@include` 引入其他文件（`src/utils/claudemd.ts:getMemoryFiles()`）。

**读写更新机制**：

- **读取**：MEMORY.md 直接进系统提示；查询时 `findRelevantMemories()` 用 Sonnet 扫描目录头部，
  语义挑出最相关的 5 个文件注入。>1 天的记忆会标"可能过时"警告
- **写入**：两步提交——先写具体记忆文件，再在 MEMORY.md 加一行指针（<150 字符）
- **自动提取**（`extractMemories.ts`）：每轮循环结束（end_turn）时由 stop hook 触发，
  fork 一个子代理分析会话、抽取值得保留的事实
- **自动整理**（`autoDream.ts`，可选）：后台定时（≥24h 且 ≥5 个新会话日志）把 logs 蒸馏进 MEMORY.md
- `/memory` 命令：手动编辑对话框

`memoryShapeTelemetry`（feature gate，默认不编译进发布版）只是用来统计记忆系统的使用形态——
召回命中率、写入大小增长、私有 vs 团队比例等。

---

## 四、Context —— 上下文管理与压缩

**上下文 4 层组装**（`src/context.ts` + `src/utils/api.ts`）：

- 系统层：`systemPrompt` + `systemContext`（git 状态、缓存破坏信号）
- 用户上下文层：CLAUDE.md 内容 + 当前日期，作为第一条 user 消息用 `<system-reminder>` 包裹
- 历史消息层：`src/history.ts`
- 工具结果层：嵌在 user 消息里的 `tool_result`

**自动压缩 AutoCompact**（`src/services/compact/autoCompact.ts`）：

- 有效窗口 = 上下文窗口 − 20K（给摘要输出留的）
- 触发阈值 = 有效窗口 − **13K 缓冲**；`tokenCount ≥ 阈值` 就触发
- 上下文窗口默认 200K，带 `[1m]` 后缀或 1M beta 时为 1M
- 连续失败 3 次熔断，避免空烧 API

**压缩过程**（`compactConversation()`）：剥离图像（换成 `[image]`）→ 调 `streamCompactSummary()`
生成文本摘要 → 建立压缩边界标记 → **后压缩重注入**：恢复最近 5 个文件（预算 50K，单文件 ≤5K）、
重新声明工具 schema、重注入最近用过的 skills（总预算 25K）。
保留摘要后的最近消息，丢弃压缩前的主体对话。

**MicroCompact 微压缩**（与普通压缩的关键区别）：

| | 普通压缩 | 微压缩 |
|---|---|---|
| 对象 | 整个对话 | 仅工具结果 |
| 方式 | 生成文本摘要、完全替换 | 把旧工具结果换成 `[Old tool result content cleared]` 或用 cache_edits 删除 |
| 频率 | ~每 13K tokens | 一轮可多次 |
| 成本 | 高 | 低 |

可压缩的工具结果：Read / Bash / Grep / Glob / WebSearch / WebFetch / Edit / Write。

**Token 计数**（`src/utils/tokens.ts`）用混合法：最后一条 API 响应取**真实** usage，
之后的消息用**估算**，相加得到总量。

---

## 五、Snip 压缩的实现逻辑

> **重要前提**：snip 压缩的真正实现源码并不在仓库里。
> `snipCompact.js`、`snipProjection.js` 和 `SnipTool` 都被 `feature('HISTORY_SNIP')` 编译期门控，
> 属于那 108 个被 DCE 移除的模块。本节是基于调用方接线代码与注释反推出的设计原理。

确认证据：

```ts
// src/query.ts:115
const snipModule = feature('HISTORY_SNIP')
  ? (require('./services/compact/snipCompact.js') as ...)   // ← 文件不存在
  : null
// src/tools.ts:123
const SnipTool = feature('HISTORY_SNIP')
  ? require('./tools/SnipTool/SnipTool.js').SnipTool          // ← 目录不存在
  : null
```

`src/services/compact/` 里没有 `snipCompact.ts`，`src/tools/SnipTool/` 目录也不存在。

### 5.1 snip 在循环里的位置

在 `queryLoop` 每轮的"消息准备"阶段，三种上下文管理手段**按顺序、且不互斥**地跑（`src/query.ts:396`）：

```
snip  →  microcompact  →  context collapse  →  autocompact
```

```ts
// src/query.ts:400-410
let snipTokensFreed = 0
if (feature('HISTORY_SNIP')) {
  const snipResult = snipModule!.snipCompactIfNeeded(messagesForQuery)
  messagesForQuery   = snipResult.messages       // 替换为裁剪后的消息数组
  snipTokensFreed    = snipResult.tokensFreed     // 估算省下的 token
  if (snipResult.boundaryMessage)
    yield snipResult.boundaryMessage              // 发一条边界标记消息
}
```

接口签名：`snipCompactIfNeeded(messages) → { messages, tokensFreed, boundaryMessage }`。

### 5.2 核心原理：裁剪（删除消息），不是总结

snip = "剪掉"。它的本质是**直接从消息数组里移除较早的消息，保留近期的"受保护尾部"
（protected tail）**，并投射出一个裁剪后的历史视图（这就是 `snipProjection.js` 的含义）。
和另外两种手段的区别：

| 手段 | 做什么 | 消息去留 |
|------|--------|---------|
| **snip** | 把早期消息整条**删除**，保留尾部 | 删除消息 |
| **microcompact** | 把旧工具结果**内容**换成占位符，消息壳还在 | 保留消息、清空内容 |
| **compact** | 用模型把历史**总结成文本摘要** | 替换为摘要 |

snip 是三者里最"廉价"的——既不调模型（不像 compact），也比 microcompact 更彻底（删整条而非清空 content）。

### 5.3 最精妙的一点：`tokensFreed` 为什么要单独算并往下传

这是注释里反复强调的设计难点（`query.ts:397-399`、`autoCompact.ts:164-167`）：

> snip 删掉了消息，但**幸存下来的那条"受保护尾部" assistant 消息的 `usage` 字段，
> 反映的仍然是裁剪前的上下文大小**。而 `tokenCountWithEstimation()` 恰恰是从这条 assistant
> 消息的 usage 读真实 token 数的——所以它**看不见 snip 省下的量**。

也就是说：API 返回的 token 用量挂在某条 assistant 消息上，snip 把它前面的消息删了，
但这条消息自己携带的 usage 数字不会变小。于是 token 计数器会"以为"上下文还是那么大。

解决办法：snip 自己用粗略估算算出删掉了多少 token（`tokensFreed`），然后一路 plumb 给下游：

```ts
// autoCompact.ts:225  —— 阈值判断时减掉
const tokenCount = tokenCountWithEstimation(messages) - snipTokensFreed

// query.ts:638  —— 阻塞限制判断时也减掉
calculateTokenWarningState(
  tokenCountWithEstimation(messagesForQuery) - snipTokensFreed, ...)
```

注释还点出了一个具体 bug 窗口（`query.ts:597-600`）：如果不减 `snipTokensFreed`，
会出现"snip 已经把上下文降到 autocompact 阈值以下、但陈旧的 usage 数字仍高于阻塞上限"的状态，
导致**错误地阻塞**会话——这个窗口在引入 snip 之前根本不存在（因为以前 autocompact 总是会基于陈旧计数先开火）。

### 5.4 SnipTool —— 让模型自己裁剪

除了循环里自动跑的 `snipCompactIfNeeded`，还有一个 `SnipTool`（`tools.ts:123,243`），
是一个**模型可调用的工具**，让 Claude 自己主动裁掉它认为不再需要的上下文。
同样被 `HISTORY_SNIP` 门控。

### 5.5 小结

- **是什么**：一种轻量级上下文管理手段，通过**整条删除早期消息、保留近期尾部**来释放上下文
  （区别于 microcompact 的清空内容、compact 的总结）。
- **怎么触发**：每轮循环开头，在 microcompact / autocompact 之前自动运行；
  也可由模型通过 SnipTool 主动调用。
- **关键工程难点**：删消息不会改变幸存 assistant 消息携带的 usage，所以必须自己估算
  `tokensFreed` 并传给 autocompact / 阻塞判断，否则 token 会计会失真、误触发压缩或误阻塞。
- **状态**：`HISTORY_SNIP` 是 Anthropic 内部实验特性，**实现源码未随 npm 包发布**，
  本仓库只能看到接线和注释。
