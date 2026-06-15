# Claude Code v2.1.88 — 上下文构成、Tool 描述加载与 Skills 加载机制

> 本文基于对 `@anthropic-ai/claude-code` **2.1.88** 反编译源码的研读整理，
> 用于技术研究与学习参考。所有源码版权归 Anthropic 与 Claude 所有。

本文回答三个问题：发给 Claude API 的请求里到底有什么、工具（tool）的描述怎么加载、
skills（技能）怎么加载并注入上下文。

---

## 一、一个 API 请求里到底有什么

发给 Claude API 的请求结构上分三大块：`system`（系统提示，文本块数组）、
`messages`（对话历史）、`tools`（工具定义）。

### 1.1 system 块的组成（按拼接顺序）

系统提示在 `src/constants/prompts.ts:444` 的 `getSystemPrompt()` 里组装成一个**字符串数组**，
关键是中间有一条**动态边界**（`SYSTEM_PROMPT_DYNAMIC_BOUNDARY`, `prompts.ts:114`）
把它分成静态 / 动态两半：

**静态部分（边界之前，可长缓存）**：

1. Attribution header（计费指纹头）+ CLI 身份前缀（"You are Claude Code…"）— `src/constants/system.ts`
2. 基础身份 `getSimpleIntroSection()`
3. 系统行为规则 `getSimpleSystemSection()`（权限模式、标签说明）
4. 写代码指南 `getSimpleDoingTasksSection()`
5. 操作谨慎性 `getActionsSection()`
6. 工具使用指南 `getUsingYourToolsSection()`（Read/Edit/Bash 怎么用）
7. 语气风格 `getSimpleToneAndStyleSection()`（file:line 引用格式等）
8. 输出效率 `getOutputEfficiencySection()`

**—— 动态边界 ——**

**动态部分（边界之后，不缓存或短缓存）**（`prompts.ts:491-555`，
都通过 `systemPromptSection(name, compute)` 注册）：

9. 会话指导 `session_guidance`（Agent 工具、技能发现、fork 子代理）
10. **记忆 `memory`** → `loadMemoryPrompt()`（MEMORY.md 内容）
11. 环境信息 `env_info_simple`（cwd、git 状态、平台、OS、模型名、knowledge cutoff）
12. 语言偏好 `language`
13. 输出风格 `output_style`
14. **MCP 指令 `mcp_instructions`**（用 `DANGEROUS_uncachedSystemPromptSection`，MCP 连/断时主动破坏缓存）
15. 暂存盘、函数结果清理说明、token 预算等若干小节

### 1.2 messages 块

- **第一条 user 消息**是注入的"上下文提醒"（`src/utils/api.ts:449` `prependUserContext`），
  用 `<system-reminder>` 包裹，内含 **CLAUDE.md 内容 + 当前日期**，标为 `isMeta: true`。
- 注意分工：**CLAUDE.md / 日期放第一条 user 消息**；
  **git 状态放在 system**（`appendSystemContext`）。
- 之后是真正的对话历史（user / assistant / tool_result）。

### 1.3 prompt caching 缓存断点

每个 system 文本块带可选 `cache_control`（`src/utils/api.ts:321` `buildSystemPromptBlocks`）。规则大致：

- attribution / CLI 前缀 → `cacheScope: null`（不参与全局缓存）
- 边界**之前**的静态内容 → `cacheScope: 'global'`，符合资格时 `ttl: '1h'`
- 边界**之后**的动态内容 → `null`
- 有 MCP 工具时会切到 `'org'` scope。1h TTL 资格由用户类型（ant / 订阅者）和
  GrowthBook 白名单决定（`src/services/api/claude.ts:393`）。

设计意图：**把稳定不变的内容堆在前面长缓存，把每轮会变的内容（记忆、环境、MCP）放后面**，
最大化缓存命中。

---

## 二、Tool 描述怎么加载进去

### 2.1 Tool 对象结构（关键：描述是动态函数，不是静态字符串）

`src/Tool.ts` 定义的 Tool，描述来自一个 **async 函数** `prompt()`（不是常量）：

```ts
{
  name: 'Read',
  async prompt(options) { ... }      // 返回工具描述文本（可含动态内容）
  inputSchema: ZodSchema             // Zod schema，需转 JSON Schema
  inputJSONSchema?: {...}            // MCP 工具直接给 JSON Schema，跳过转换
  isMcp?, shouldDefer?, strict? ...
}
```

描述里**确实含动态内容**，例如：

- FileReadTool 把"文件超过 X 字节会报错"的阈值算进描述（`tools/FileReadTool/prompt.ts`）
- BashTool 把超时上限、后台任务说明、commit/PR 指令（ant vs 外部不同）拼进描述
  （`tools/BashTool/prompt.ts:275`）

### 2.2 加载与过滤流程

1. **注册**：`getAllBaseTools()`（`src/tools.ts:193`）列出所有内置工具，
   很多带 feature gate（`feature('KAIROS')`、`USER_TYPE==='ant'` 等）逐个开关。
2. **过滤**：`filterToolsByDenyRules()`（按权限 deny 规则）+ `isEnabled()` + REPL 模式过滤。
3. **组装**：`assembleToolPool()`（`tools.ts:345`）合并内置工具 + MCP 工具，
   **按名称排序、内置优先**——这是为了**提示缓存稳定性**（顺序固定才不破坏缓存）。

### 2.3 Schema 转换 + 缓存 + 发送

核心在 `toolToAPISchema()`（`src/utils/api.ts:119`）：

```
Zod inputSchema  --zodToJsonSchema()-->  JSON Schema
tool.prompt()    --首次调用-->            description 文本
       ↓
缓存 base = { name, description, input_schema }  到会话级缓存
（cache key = tool.name，MCP 工具加上 inputJSONSchema 哈希）
```

- **会话级 schema 缓存**（`src/utils/toolSchemaCache.ts`）：首次渲染时锁定
  name/description/input_schema，后续请求**不再重复调用 `prompt()`**，
  防止 GrowthBook 翻转或动态内容变化打破系统提示缓存。
- **每请求覆盖**的字段：`defer_loading`（工具搜索时延迟加载）、`cache_control`。
- 在 `claude.ts:1235` 用 `Promise.all` 并行把所有工具转成 schema，作为 API 的 `tools` 参数发送。
- **工具搜索（tool search）模式**下，被标记 `shouldDefer` 的工具一开始只发名字，
  模型用 ToolSearch 发现后才注入完整 schema——这本身也是一种渐进式披露。

---

## 三、Skills 怎么加载进去

skills 用的是**渐进式披露（progressive disclosure）三层注入**——这是和 tool 最大的不同。
核心代码在 `src/skills/loadSkillsDir.ts`。

### 3.1 SKILL.md 结构

`skill-name/SKILL.md` = YAML frontmatter + Markdown 正文：

```yaml
---
name, description（必需）, when_to_use
model, effort, allowed-tools
context: inline | fork        # 内联执行还是 fork 子代理
paths: ["src/**"]             # 条件激活：匹配文件路径才出现
user-invocable, disable-model-invocation
---
# 正文（支持 ${ARGUMENTS}、!`bash` 嵌入命令、${CLAUDE_SKILL_DIR} 宏）
```

### 3.2 发现（扫描哪些目录）

启动时 `getSkillDirCommands()` 并行扫三层（`loadSkillsDir.ts:638`），按 realpath 去重：

| 来源 | 路径 | 优先级 |
|------|------|------|
| Managed | `$MANAGED/.claude/skills` | 最高 |
| User | `~/.claude/skills` | 中 |
| Project | `.claude/skills` + `--add-dir` | 低 |
| Legacy | `.claude/commands/*.md` | 最低 |

还有**动态 / 条件发现**：运行中 Read/Write/Edit 某文件时，
向上遍历目录找 `.claude/skills`（`discoverSkillDirsForPaths`）；
带 `paths:` 的 skill 只有当操作的文件匹配其 glob 时才被激活（`activateConditionalSkillsForPaths`）。

### 3.3 三层注入（关键）

**第 1 层 — Skill 列表（轻量，每轮）**：

- `getSkillListingAttachments()` → `skill_listing` 附件（`src/utils/attachments.ts:2661`）
- **只放 frontmatter 的 name + description**，每个约 50–200 token，按预算截断。
- 用 `sentSkillNames` Map 做 **delta**——只有新出现的 skill 才追加，不重复发。

**第 2 层 — Skill Discovery（按需，ant-only experimental）**：

- `skill_discovery` 附件，后台异步预取（AKI 后端），在工具调用完成后注入（`query.ts:1617`）。
  feature-gated，外部版没有。

**第 3 层 — 完整正文（调用时才加载）**：

- 模型调用 `SkillTool` → `getPromptForCommand()` 从磁盘读完整 SKILL.md，
  替换 `${ARGUMENTS}`、执行嵌入 shell 命令，返回正文（~5–20K token）。
- 两种执行模式（看 `context:` frontmatter）：
  - **inline**（默认）：正文作为 user 消息注入当前会话
  - **fork**：`executeForkedSkill()` 起一个独立子代理跑，只把结果带回
- 调用记录进 `STATE.invokedSkills`（`src/bootstrap/state.ts`），供压缩后重注入用。

### 3.4 压缩后的 skill 重注入

`createSkillAttachmentIfNeeded()`（`src/services/compact/compact.ts:1494`）：
压缩后若本会话调用过 skill，按**最近调用优先**重新注入 `invoked_skills` 附件——

- 单 skill 截断到 5K token（`POST_COMPACT_MAX_TOKENS_PER_SKILL`，保留头部 setup 部分）
- 总预算 25K token（`POST_COMPACT_SKILLS_TOKEN_BUDGET`），超了就丢最旧的。

---

## 四、三者差异一览

| | 何时进上下文 | 粒度 |
|---|---|---|
| **Tool** | 一开始就全量进 `tools` 参数（除非 tool search 延迟） | 完整 schema + 描述 |
| **Skill** | 渐进式：先只给名字+描述，调用时才加载正文 | 三层披露 |
| **Memory/CLAUDE.md** | 每轮注入 system 动态段 + 第一条 user 消息 | 全文（受截断上限） |

核心思想是一致的：**用 prompt cache 友好的顺序组织上下文（稳定的在前、易变的在后），
对昂贵的内容（skill 正文）做渐进式按需加载，避免在 token 预算里浪费未使用的内容。**
