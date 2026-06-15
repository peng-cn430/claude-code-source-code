# Claude Code v2.1.88 — 内置 Tools 与 Skills 清单及描述

> 本文基于对 `@anthropic-ai/claude-code` **2.1.88** 反编译源码的研读整理，
> 用于技术研究与学习参考。所有源码版权归 Anthropic 与 Claude 所有。

数据来源：工具注册表 `getAllBaseTools()`（`src/tools.ts:193`），
内置技能注册 `src/skills/bundled/index.ts`，以及各工具的 `prompt.ts` / `DESCRIPTION` 常量。

---

## 一、内置 Tools

### 1.1 默认就加载（外部用户都有）

| 工具名 | 目录 | 作用 |
|--------|------|------|
| **Bash** | BashTool | 执行 bash 命令并返回输出 |
| **Read** | FileReadTool | 读本地文件 |
| **Edit** | FileEditTool | 文件内精确字符串替换 |
| **Write** | FileWriteTool | 写本地文件 |
| **Glob** | GlobTool | 快速文件名 glob 匹配（无内嵌搜索时） |
| **Grep** | GrepTool | 基于 ripgrep 的内容搜索（无内嵌搜索时） |
| **NotebookEdit** | NotebookEditTool | 编辑 Jupyter notebook |
| **WebFetch** | WebFetchTool | 抓取 URL 内容并用小模型处理 |
| **WebSearch** | WebSearchTool | 联网搜索（突破知识截止） |
| **TodoWrite** | TodoWriteTool | 维护结构化任务清单 |
| **Task / Agent** | AgentTool | 启动子代理处理复杂多步任务 |
| **TaskOutput / TaskStop** | TaskOutputTool / TaskStopTool | 读取/停止后台任务 |
| **AskUserQuestion** | AskUserQuestionTool | 向用户提问做决策 |
| **Skill** | SkillTool | 在主会话内执行一个 skill |
| **EnterPlanMode / ExitPlanMode** | EnterPlanModeTool / ExitPlanModeV2Tool | 进入/退出计划模式 |
| **SendMessage** | SendMessageTool | 给已生成的子代理发消息 |
| **Brief** | BriefTool | 简报输出 |
| **ListMcpResources / ReadMcpResource** | — | 列出/读取 MCP 资源 |
| **ToolSearch** | ToolSearchTool | 工具搜索（启用延迟加载时） |

### 1.2 条件加载（feature gate / ant-only / 环境变量）

| 工具 | 门控条件 |
|------|---------|
| `Config` | `USER_TYPE === 'ant'` |
| `Tungsten` | `USER_TYPE === 'ant'`（内部性能监控） |
| `REPL` | `USER_TYPE === 'ant'`（VM 沙箱交互式 REPL） |
| `SuggestBackgroundPR` / `SendUserFile` / `PushNotification` / `SubscribePR` | KAIROS 系列 |
| `WebBrowser` | `WEB_BROWSER_TOOL` |
| `TaskCreate / TaskGet / TaskUpdate / TaskList` | Todo v2 |
| `LSP` | 环境变量 `ENABLE_LSP_TOOL` |
| `EnterWorktree / ExitWorktree` | worktree 模式 |
| `TeamCreate / TeamDelete` | agent swarms |
| `ListPeers` | `UDS_INBOX` |
| `Workflow` | `WORKFLOW_SCRIPTS` |
| `Sleep` | `PROACTIVE` / `KAIROS` |
| `ScheduleCron` 等 cron 工具 | `AGENT_TRIGGERS` |
| `RemoteTrigger` | `AGENT_TRIGGERS_REMOTE` |
| `Monitor` | `MONITOR_TOOL` |
| `PowerShell` | Windows |
| `Snip` | `HISTORY_SNIP` |
| `CtxInspect` | `CONTEXT_COLLAPSE` |
| `TerminalCapture` | `TERMINAL_PANEL` |
| `OverflowTest` | `OVERFLOW_TEST_TOOL` |
| `VerifyPlanExecution` | `CLAUDE_CODE_VERIFY_PLAN` |

> **注意**：很多 ant-only / feature-gated 工具（REPL、Snip、Monitor、KAIROS 系列）的
> **实现并未随 npm 包发布**（被死代码消除移除），源码里只剩注册接线——
> 这就是 README 里说的 108 个缺失模块的一部分。

---

## 二、内置 Skills（bundled）

定义在 `src/skills/bundled/`，由 `initBundledSkills()`（`index.ts`）在启动时注册。
这是随 CLI 出厂的内置技能；用户还能在 `.claude/skills/`、`~/.claude/skills/` 放自定义 skill。

### 2.1 无条件注册

| skill | 描述 |
|-------|------|
| **update-config** | 通过 settings.json 配置 harness：钩子、权限、环境变量。"from now on when X / 每次 X" 这类自动行为必须靠 hooks 实现（harness 执行，不是 Claude） |
| **keybindings-help** | 自定义键盘快捷键 / 改 `~/.claude/keybindings.json` |
| **verify** | 运行 app、观察行为，验证代码改动是否真的生效 |
| **debug** | 读会话 debug 日志排查问题（ant 版含完整事件日志） |
| **skillify** | 把本次会话的可复用流程固化成一个 skill |
| **remember** | 审查自动记忆条目，建议提升到 CLAUDE.md / CLAUDE.local.md / 共享记忆，检测过时/冲突/重复 |
| **simplify** | 审查改动代码的复用、质量、效率并修复 |
| **batch** | 规划大规模改动，在 5–30 个隔离 worktree 代理里并行执行、各自开 PR |
| **lorem-ipsum** | 生成填充文本测长上下文（ant-only） |
| **stuck** | 排查卡死/缓慢的 Claude Code 会话并发诊断报告（ant-only） |

### 2.2 Feature-gated 注册

| skill | 门控 | 描述 |
|-------|------|------|
| **loop** | AGENT_TRIGGERS | 按周期重复运行 prompt/命令（如 `/loop 5m /foo`，默认 10m） |
| **claude-api** | BUILDING_CLAUDE_APPS | 用 Claude API / Anthropic SDK 构建应用 |
| **claude-in-chrome** | 自动启用 | 自动化 Chrome 浏览器（点击、填表、截图、读 console、导航） |
| **schedule-remote-agents** | AGENT_TRIGGERS_REMOTE | 调度远程代理 |
| **dream** | KAIROS / KAIROS_DREAM | 后台记忆整理（即 autoDream） |
| **hunter** | REVIEW_ARTIFACT | 评审产物 |
| **run-skill-generator** | RUN_SKILL_GENERATOR | 生成 run skill |

---

## 三、Tool 描述原文（从源码提取）

工具描述都来自动态 `prompt()` / `getDescription()` / `DESCRIPTION` 常量，含动态内容
（cwd、可用命令、超时上限、用户类型差异），并被会话级 schema 缓存锁定。以下为核心要点：

### Bash（BashTool）
> `Executes a given bash command and returns its output.`

动态拼接：超时上限（`getMaxTimeoutMs()`）、默认超时、后台任务说明、commit/PR 指令
（ant 与外部用户不同）、以及"优先用 Read/Glob/Grep 而非 cat/find/grep"的引导。

### Read（FileReadTool）
> `Read a file from the local filesystem.`

动态追加：文件大小上限提示（超过会报错）、offset/limit 范围读取提示。

### Edit（FileEditTool）
> `Performs exact string replacements in files.`

### Write（FileWriteTool）
> `Write a file to the local filesystem.`

### Glob（GlobTool）
```
- Fast file pattern matching tool that works with any codebase size
- Supports glob patterns like "**/*.js" or "src/**/*.ts"
- Returns matching file paths sorted by modification time
- Use this tool when you need to find files by name patterns
- When you are doing an open ended search that may require multiple rounds of
  globbing and grepping, use the Agent tool instead
```

### Grep（GrepTool）
```
A powerful search tool built on ripgrep

Usage:
- ALWAYS use Grep for search tasks. NEVER invoke `grep` or `rg` as a Bash command.
- Supports full regex syntax (e.g., "log.*Error", "function\s+\w+")
- Filter files with glob parameter (e.g., "*.js") or type parameter (e.g., "js", "py", "rust")
- Output modes: "content" / "files_with_matches"(default) / "count"
- Use Agent tool for open-ended searches requiring multiple rounds
- Pattern syntax: ripgrep (not grep) - literal braces need escaping
- Multiline matching: use `multiline: true` for cross-line patterns
```

### WebFetch（WebFetchTool）
```
- Fetches content from a specified URL and processes it using an AI model
- Takes a URL and a prompt as input
- Fetches the URL content, converts HTML to markdown
- Processes the content with the prompt using a small, fast model
- Returns the model's response about the content

Usage notes:
- 若有 MCP 提供的 web fetch 工具，优先用那个
- URL 必须完整有效；HTTP 自动升级为 HTTPS
- 只读、不改文件；内容过大会被摘要
- 自带 15 分钟自清理缓存
- URL 跨主机重定向时会提示，需用新 URL 再次请求
- GitHub URL 优先用 gh CLI（gh pr view / gh issue view / gh api）
```

### WebSearch（WebSearchTool）
```
- Allows Claude to search the web and use the results to inform responses
- Provides up-to-date information for current events and recent data
- Returns search result blocks, including links as markdown hyperlinks
- Use this tool for accessing information beyond Claude's knowledge cutoff
- Searches are performed automatically within a single API call

CRITICAL：回答后必须在结尾加 "Sources:" 段落列出来源。
```

### TodoWrite（TodoWriteTool）
> `Use this tool to create and manage a structured task list for your current coding session. This helps you track progress, organize complex tasks, and demonstrate thoroughness to the user.`

### Task / Agent（AgentTool）
> `Launch a new agent to handle complex, multi-step tasks autonomously.`

动态把当前可用的 subagent 类型（及其说明、可用工具）列进描述。

### AskUserQuestion（AskUserQuestionTool）
> `Use this tool when you need to ask the user questions during execution…`

### Skill（SkillTool）
> `Execute a skill within the main conversation`

### NotebookEdit（NotebookEditTool）
> `Edit Notebook`

### ExitPlanMode（ExitPlanModeV2Tool）
> `Use this tool when you are in plan mode and have finished writing your plan to the plan file and are ready for user approval.`

---

## 四、要点

- 工具分**默认全量加载**与**条件加载**两类；条件加载受 feature gate / `USER_TYPE` / 环境变量控制。
- 不少实验性工具只有注册接线、**实现未随发布版编译**（DCE 移除）。
- 描述是**运行时动态生成**的（非静态常量），含 cwd、超时、用户类型等动态内容，
  首次渲染后被会话级 schema 缓存锁定，以保持 prompt cache 稳定。
- 内置 skills 走渐进式披露：初始只暴露 name + description，调用时才加载完整正文。
