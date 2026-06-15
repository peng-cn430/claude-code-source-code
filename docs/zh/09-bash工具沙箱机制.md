# Claude Code v2.1.88 — Bash 工具的沙箱机制

> 本文基于对 `@anthropic-ai/claude-code` **2.1.88** 反编译源码的研读整理，
> 用于技术研究与学习参考。所有源码版权归 Anthropic 与 Claude 所有。

核心文件：
- `src/tools/BashTool/shouldUseSandbox.ts` — 是否沙箱化的决策
- `src/utils/sandbox/sandbox-adapter.ts` — 适配层（包裹外部沙箱引擎）
- `src/utils/Shell.ts` — 执行时包裹命令
- `src/tools/BashTool/bashPermissions.ts` — 沙箱与权限系统的配合

---

## 一、Bash 是否使用沙箱

**会，但默认关闭，是可选 opt-in 的安全层。**

- 由设置 `sandbox.enabled` 开启。
- 只在 **macOS / Linux / WSL2** 上支持（WSL1 不支持）。
- 判断入口 `shouldUseSandbox()`（`shouldUseSandbox.ts:130`），满足以下**全部**才沙箱化：
  1. `SandboxManager.isSandboxingEnabled()` 为真（设置开了 + 平台支持 + 依赖齐全）
  2. 没有显式 `dangerouslyDisableSandbox`，或策略不允许非沙箱命令
  3. 命令非空
  4. 命令不在 `excludedCommands` 排除名单里

### 底层引擎

底层不是 Claude Code 自己实现的，而是外部 npm 包 **`@anthropic-ai/sandbox-runtime`**。
`sandbox-adapter.ts` 是适配层，把 Claude 的 settings 翻译成沙箱配置后转发给它。

底层 OS 机制（依赖检查见 `src/components/sandbox/SandboxDependenciesTab.tsx`）：

| 平台 | 隔离机制 | 依赖 |
|------|---------|------|
| macOS | Seatbelt（`sandbox-exec`） | 系统内置 |
| Linux / WSL2 | bubblewrap（`bwrap`）命名空间隔离 + `socat` 网络代理 + seccomp filter | `apt install bubblewrap socat` + seccomp BPF |

> seccomp filter 用于拦截 unix domain socket（防止绕过网络隔离）；
> 其 BPF 文件需从 sandbox-runtime 的 `vendor/seccomp/*` 获取。

---

## 二、沙箱如何"加载"

1. **初始化**（`sandbox-adapter.ts:730` `initialize()`）：
   启动时若 `sandbox.enabled`，构建 `SandboxRuntimeConfig`（`convertToSandboxRuntimeConfig()`），
   调 `BaseSandboxManager.initialize()`。同时订阅 settings 变化，实现配置热更新
   （`settingsChangeDetector.subscribe` → `updateConfig`）。

2. **包裹命令**（执行时，`Shell.ts:259`）：
   若 `shouldUseSandbox` 为真，用 `SandboxManager.wrapWithSandbox(command, binShell, …)`
   把原始命令字符串**包进沙箱启动器**（如 `bwrap … -- /bin/sh -c '<cmd>'`），再 spawn。
   - 沙箱化的 PowerShell 特殊处理：传 `/bin/sh` 作为内层 shell（`Shell.ts:256`）。

3. **命令后清理**（`Shell.ts:391` → `cleanupAfterCommand()`）：
   - 清掉 bwrap 在 cwd 留下的 0 字节挂载点幽灵文件。
   - `scrubBareGitRepoFiles()` 删除攻击者可能种下的伪 git 仓库文件。

---

## 三、沙箱如何"屏蔽内容"

配置由 `convertToSandboxRuntimeConfig()`（`sandbox-adapter.ts:172`）从 settings + 权限规则推导，
分文件系统与网络两大维度。

### 3.1 文件系统隔离

- **`allowWrite`**：默认含 `.`（cwd）、Claude 临时目录、`--add-dir` 目录、worktree 主仓库、
  Edit 允许规则的路径、`sandbox.filesystem.allowWrite`。
- **`denyWrite` / `denyRead`**：来自 Edit/Read 的 deny 规则、`sandbox.filesystem.denyWrite/denyRead`。
- **强制默认拒写（防沙箱逃逸，硬编码）**：
  - 所有 `settings.json` / `settings.local.json`（含 managed drop-in 目录）——
    防止改设置扩大自身权限。
  - `.claude/skills/`（与 commands/agents 同特权级，自动发现自动加载，需同等 OS 级保护）。
  - **伪 bare git 仓库文件**（HEAD / objects / refs / hooks / config）——
    防止攻击者植入这些 + `core.fsmonitor`，让 Claude 后续的非沙箱 git 调用执行任意命令
    （anthropics/claude-code#29316）。存在的文件 denyWrite，不存在的命令后 scrub。

路径前缀的 Claude 特有约定（`resolvePathPatternForSandbox`）：
- `//path` → 根绝对路径（`//.aws/**` → `/.aws/**`）
- `/path` → 相对 settings 文件目录
- `~/path` / `./path` / `path` → 透传给 sandbox-runtime

### 3.2 网络隔离

- **`allowedDomains` / `deniedDomains`**：从 WebFetch 的 `domain:` 权限规则
  和 `sandbox.network.allowedDomains` 提取。
- 通过 **HTTP/SOCKS 代理**（`httpProxyPort` / `socksProxyPort`，Linux 上走 socat unix socket）
  拦截出站流量；seccomp 拦截 unix domain socket 绕过。
- 策略 `allowManagedDomainsOnly` 时只认 policy 设置里的域名，回调直接拒绝其他主机。
- 命中未授权域名时通过 `SandboxAskCallback` 询问用户（受 `allowManagedDomainsOnly` 约束）。

### 3.3 与权限系统的配合（关键设计）

沙箱不只是隔离，还能**自动免审批**：

- 当 `autoAllowBashIfSandboxed`（默认 true）开启时，沙箱化的 Bash 命令走
  `checkSandboxAutoAllow()`（`bashPermissions.ts:1270`）——**无需弹权限框直接放行**
  （仍尊重显式 deny/ask 规则）。逻辑："既然关在牢里跑，就不用每条都问你"。

逃生与豁免口：

- `dangerouslyDisableSandbox: true`（Bash 工具参数）+ 策略允许 → 不沙箱化。
- `excludedCommands`（`sandbox.excludedCommands`）→ 便利性豁免。
  **源码注释明确：这不是安全边界**，真正的安全控制是会弹窗的权限系统。
  排除匹配会拆分复合命令（`a && b`）、剥离 env 前缀和包装器（`timeout`、`FOO=bar`）逐个比对。
- 违规时 `annotateStderrWithSandboxFailures()`（`BashTool.tsx:710`）把沙箱拦截信息
  标注进输出，让模型知道是被沙箱挡了而非命令本身失败。

---

## 四、核心技术：本地 OS 级隔离原语

**沙箱完全在用户本地启动**——跑在与 Claude Code 同一台机器、同一进程树里，
只是把每条 Bash 命令用本地操作系统的隔离原语包一层再执行，没有任何东西上云。
`@anthropic-ai/sandbox-runtime` 不发明新机制，而是组合调用各平台**内核自带的进程隔离能力**。

### 4.1 Linux / WSL2 —— bubblewrap + seccomp + socat

对应 `SandboxDependenciesTab.tsx` 检查的三个依赖：

1. **bubblewrap（`bwrap`）** —— 主力隔离器，基于 Linux 内核的
   **unprivileged user namespaces（非特权用户命名空间）**，无需 root：
   - **mount namespace**：重建文件系统视图，用 bind-mount 把 `allowWrite` 目录可写挂入、
     其余只读或挂 `/dev/null` 挡掉。前面的 denyWrite 列表就是这么落地的——
     内核级 ro-bind，不是应用层检查。
   - **PID / IPC / network namespace**：进程、IPC、网络栈隔离。
   - 命令最终形如 `bwrap <一堆 --ro-bind/--bind/--unshare> -- /bin/sh -c '<cmd>'`。

2. **seccomp-bpf filter** —— 系统调用过滤。依赖检查写明
   "required to block unix domain sockets"：光靠 network namespace 仍可能通过
   unix domain socket 与宿主进程通信绕过隔离，所以加载一段 BPF 过滤器在 syscall 层拦掉。
   BPF 文件来自该包的 `vendor/seccomp/*`，经 `sandbox.seccomp.bpfPath` / `applyPath` 配置。

3. **socat** —— 网络代理桥。沙箱内网络被 namespace 切断后，出站流量导到本地
   **HTTP / SOCKS 代理**（`httpProxyPort` / `socksProxyPort`），由代理按
   `allowedDomains` / `deniedDomains` 白黑名单放行或拒绝；socat 负责在 namespace 边界
   用 unix socket 转发（`getLinuxHttpSocketPath` / `getLinuxSocksSocketPath`）。

### 4.2 macOS —— Seatbelt

- 用系统内置的 **Seatbelt（`sandbox-exec`）**，即 macOS 内核级 App Sandbox / TrustedBSD MAC 框架。
- 通过生成 **`.sb` sandbox profile**（Scheme 语法策略文件）声明允许/禁止的文件读写路径、
  网络访问，由内核强制执行。
- 无需额外依赖（依赖检查显示 `seatbelt: built-in`），网络限制配合 log monitor 自动启用。

### 4.3 佐证它是"本地、内核级"的细节

- `setup.ts` 探测当前是否本身就跑在沙箱里：`getIsBubblewrapSandbox()`
  （读 `CLAUDE_CODE_BUBBLEWRAP` / `IS_SANDBOX`）——`--dangerously-skip-permissions`
  只允许在 Docker/bubblewrap 这类无网容器中使用。
- 文件拒写靠 bwrap **挂载**实现（注释提到 bwrap 在宿主 cwd 留 0 字节挂载点幽灵文件，
  需事后清理）——这是 mount namespace 的副作用，证明是真·内核挂载而非应用层拦截。
- 两个降级开关：`enableWeakerNestedSandbox`（嵌套沙箱场景，如已在容器内再开沙箱、
  user namespace 嵌套受限时降级）、`enableWeakerNetworkIsolation`。

> **一句话**：它是本地无需 root 的 OS 级沙箱——Linux/WSL2 用
> **bubblewrap（用户+mount+network 命名空间）+ seccomp-bpf（拦 syscall）+ socat/本地代理（域名白名单）**；
> macOS 用 **Seatbelt（sandbox-exec + .sb profile）**。本质是借内核的命名空间、MAC 策略
> 和 syscall 过滤来限制文件读写与网络，而不是在 JS 层做检查。

---

## 五、要点

- 沙箱**默认关闭**，opt-in；底层是外部包 `@anthropic-ai/sandbox-runtime`，
  macOS 用 Seatbelt、Linux/WSL2 用 bubblewrap + socat + seccomp。
- "加载"= 启动时按 settings 构建配置 → 执行时 `wrapWithSandbox` 包裹命令 → 命令后清理幽灵文件。
- "屏蔽"= 文件系统 allow/deny 列表（含硬编码的 settings.json / .claude/skills / 伪 git 仓库防逃逸）
  + 网络域名白/黑名单（HTTP/SOCKS 代理 + seccomp）。
- 沙箱与权限系统协同：沙箱化命令可 `autoAllowBashIfSandboxed` 自动放行，
  换取"隔离环境内免逐条审批"的体验。
- 底层引擎源码不在本仓库（npm 依赖），仅有适配层。
