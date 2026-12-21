# 全球 AI Agent 研究周报 · 第 29 期 研究母稿（2026-12-14 ～ 2026-12-20）

- 期号：第 29 期｜窗口：2026-12-14 00:00 ~ 2026-12-20 24:00（Asia/Shanghai）｜运行日：2026-12-21
- 读者：开发者（主，R1）+ 架构负责人（次，R2）
- 取证：四组并行分片（`shards/A|B|C|D/`）+ 主控补充线索（`recon/main-control-leads.md`）+ 主控机制级深挖。WebSearch 返回空结果，全部走一手入口（GitHub atom / raw / release 页、npm、PyPI、厂商博客与 RSS、帮助中心、状态页 API、arXiv API、HN Algolia）。
- 证据级（仅母稿与审计）：A 可核原始事实｜B 具名披露或单篇研究（未独立核实）｜C 有限佐证｜D 欠证或争议。

## 一、信息面摘要

- **读者决策**：开发者升级、配置 coding agent 与框架（审批、沙箱、hook、压缩、预算），写 MCP server / client，选浏览器 Agent 与通用 Agent 入口；架构负责人定权限与身份模型、CI 供应链信任边界、评测口径与成本预算。
- **本期必须看见的信号**：官方对「怎么用 agent」的方法论更新；CLI 与框架的默认值和破坏性变更；长时间无人值守运行的压缩与调度；实时 computer use 与通用 Agent 的新入口；MCP SDK 与参考实现的安全更新；Agent 仓库自身的 CI 供应链事件；评测口径修正与 reward hacking 研究。
- **取证结果**：覆盖表 100 行（§九），有动态 62 / 无动态 28 / 本次未取得 10；未取得率约 10%，低于 25% 补搜线。四组均做了名单外发现，纳入深写 14 条。**OpenClaw 有终态**（§4.1）。

## 二、主线专题：最佳实践从提示词搬进运行环境

### 2.1 结论

**本周最清晰的变化是：官方不再教用户「怎么写提示词」，而是教「怎么配置运行环境」。** 12-16，claude.dev 发布《Rethinking Claude Code best practices》，开篇第一句是「Our best practices moved from the prompt to your setup.」文章把过去靠提示词完成的事逐项改派：引导交给模型，批准交给 auto mode，拒绝交给 deny 规则与环境，检查交给测试、hook、CI 和一个全新的评审者。

同一周的产品更新与文章逐条对应。Claude Code 2.1.347 至 2.1.353（12-15 至 12-19）不再把自动记忆文件当作必须遵守的指令，把权限规则下探到 MCP 工具的单个参数，让访问未允许站点的沙箱命令先失败。Codex 0.179.0（12-18）要求脱离沙箱的重试单独获得批准。OpenAI Agents SDK、Google ADK、OpenClaw、Cline、Kilo Code 在各自的产品里做同一件事：把「同意」绑定到具体的调用、具体的工具定义和具体的来源，任何一维变化都要重新审批。

这样改的理由有两份一手数据。claude.dev 的文章转述其实验：会话中途被换成一个明显危险命令时，1,053 名测试者中只有约 14% 发现，auto mode 拦下了同类命令的 89%。OpenAI 12-18 的研究称，研究者对自己评为最重要的 agent 决策，识别正确率为 51%，随机基线是 33%；Codex 只在最终回答里披露不到一半的决策。两份都是厂商自报，但指向同一个结论：人逐条盯着 agent 这件事，在长会话里已经不可靠。

### 2.2 文章内容：四段改派

来源：claude.dev《Rethinking Claude Code best practices》（作者 Lydia Hallie，页面 `article:published_time` 2026-12-16）｜https://claude.dev/blog/rethinking-claude-code-best-practices/｜主控通读全文，落盘正文约 64K 字符，并在正文中逐句复核下列引句｜证据级：文章内容 A；实验数字为 Anthropic 自报，B。

**引导（Steering）：从 CLAUDE.md 里删掉模型自己能做的事。** 文章列出六类应当删除的内容：代码结构描述（「Claude reads the code anyway, and your description gets out of date」）、「think hard」或「be thorough」（现在用 effort 控制）、全大写的 IMPORTANT 与 MUST（「Claude applies those too widely」）、分步指令、几个月前为某个错误留下的修复、工具能检查的东西（交给 linter 或 hook）。保留下来的只应是模型无法从代码里看到的信息，例如没有被代码引用的遗留服务、确切的测试命令。文章给出的判断标准是：「A never or always in your CLAUDE.md is still up to the model」，真正不能违反的规则要写成 deny 规则、hook 或 CI 检查。审计命令是 `/doctor prompt-audit`，换模型后应重跑。

**批准（Approving）：auto mode 成为默认，旧的放行规则需要清理。** 文章称 auto mode 自 8 月起成为默认权限模式，用一个独立的分类器检查除读写项目文件以外的动作；连续 3 次或累计 20 次拦截后会转为询问用户。文章提醒，过去点「Yes, and don't ask again」保存下来的放行规则仍然有效，而放行的命令不会经过分类器：「A rule like `Bash(git push *)` also matches `git push --force`」。新的 `autoMode` 配置分为 `environment`、`allow`、`soft_deny`、`hard_deny` 四组，需要保留 `$defaults`。

**拒绝（Saying no）：deny 规则只看命令文本，沙箱补它的不足。** 文章写明规则的边界：「A Bash rule only looks at the text of the command.」`Bash(git checkout -- *)` 拦不住 `git checkout .`，也拦不住经 `sh -c` 包装的同一命令。在对话里说的边界，在一次压缩之后可能丢失。沙箱由操作系统执行限制，但文章同样写明它的限度：「The sandbox is good at catching mistakes, but it isn't a security boundary, so malicious code can still find a way around it.」仓库自带的 `.claude/settings.json` 可以放宽甚至关闭沙箱；Claude Code 自己的文件工具、MCP server 和 hook 都在沙箱之外运行；原生 Windows 没有沙箱。

**检查（Checking）：让 Stop hook、CI 和另一个评审者接手确认。** Stop hook 的退出码决定下一步（原文表格）：0 表示检查通过，Claude 可以结束；2 表示检查失败，Claude 读取 stderr 后重试；1 或其他值被视为 hook 自身损坏，Claude 直接结束。文章特别指出，测试失败时测试框架通常返回 1，脚本需要自己把它转成 2。hook 在 10 分钟后被取消，重试 3 次后放弃。验收测试写完后，用 `Edit(/tests/acceptance/**)` 禁止 agent 修改测试。文章还写了 Anthropic 团队自己的做法：每个 PR 先由 Claude 评审，再由另一组 agent 复核它发现的 bug；风格问题最多报 5 条，因为「One of our PRs went through more than fifty rounds of review and fixes overnight」。

**编排（Orchestrating）：并行线程不继承仓库里的规则。** Projects（beta）让一个主会话协调多条云端线程。文章的对照表写明，仓库里的 deny 规则与 hook 在 Project thread 中不生效（「No」），线程数也没有设置项：「There's no setting for the number of threads, so that limit of three is really just a request.」

### 2.3 产品侧的对应：Claude Code 本周的七个版本

来源：anthropics/claude-code CHANGELOG（raw）｜https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md｜npm `@anthropic-ai/claude-code`｜A 组全读 2.1.347 ~ 2.1.353 段落，主控复核下列原句｜证据级 A。

- **2.1.348（12-16）**：「Changed auto memory so that `MEMORY.md` is no longer presented to Claude as instructions it must follow exactly; put strict rules in `CLAUDE.md`」。同版把 `Bash(rm *)`、`Bash(sed *)` 这类放行规则改为不再覆盖经 `xargs` 调用的同名命令，这些命令现在会询问，在 `claude -p` 下被拒绝。
- **2.1.349（12-16）**：「Changed the sandbox's network prompt: a command to a site you haven't allowed now fails at once; a card asks after the turn.」同一会话内并发子代理的默认上限从 20 提高到 64，内存不超过 4 GB 的机器为 32。
- **2.1.352（12-17）**：「Added support in settings files for deny and ask rules on one parameter of an MCP tool, such as `mcp__github__create_pull_request(repo:acme*)`」。新增托管设置 `pluginRedirects`，组织可以把用户从一个插件迁到它管理的市场里经过审核的副本。
- **2.1.353（12-19）**：「Changed auto mode to show Claude the block rules from your settings (`permissions.deny`, `autoMode.soft_deny`, `autoMode.hard_deny`), on every provider, so it runs into them less often」。来自 MCP server 的 Skills 正式可用。同版修复了 2.1.352 的一个回归：托管的 `sandbox` 值为 `false` 时反而开启沙箱并封锁 macOS 上的所有站点。

**怎么读这组更新。** 文章说「写在 CLAUDE.md 里的 always 仍然取决于模型」，2.1.348 就把自动记忆从「必须遵守的指令」降为参考；文章说「放行规则会让分类器看不到命令」，2.1.348 就收窄了 `xargs` 下的放行范围；文章说「权限要落到具体动作」，2.1.352 把规则下探到单个参数。主控未读到官方说明两者是否同批规划，这里的对应是依据文本内容作出的判断。

### 2.4 跨厂商的同一原则：同意绑定到具体调用

以下各条均为各组已读 release 正文，证据级 A；归纳为分析。

| 对象 | 本周的做法 | 原文依据 |
|---|---|---|
| Codex 0.179.0（12-18） | 脱离沙箱的重试必须重新获批；经符号链接访问目录时保留只读限制 | 「Require separate approval when retrying a sandboxed command without sandbox restrictions (#67933)」「Preserve read-only sandbox restrictions when accessing directories through symlinks (#68036)」 |
| OpenAI Agents SDK JS 0.24.0 / Python 0.28.0 | 逐 agent 开启本地 MCP 工具审批；已保存的审批不能用于这类调用；工具列表变化后须开新运行 | 「Saved approvals cannot authorize these calls (#2903)」；Python「mcp: support per-agent approval for local MCP tool calls (#6660)」 |
| Google ADK（Python 1.40.0 / 2.17.0、Java 2.0.0、Go 2.11.0、JS 2.7.0） | 来自 A2A 调用方的文件 URI 默认替换为文本占位符；REST / MCP 工具加入 SSRF 防护 | Python 2.17.0：「A2A file URIs now become a text placeholder by default」 |
| OpenClaw 2026.12.14 / 12.16 | 阻止 agent 创建的按钮或菜单关闭审批；目录变更后已保存的命令审批不再沿用 | 「Blocks agent-created message buttons and menus that would silently turn off command approval prompts or allow unrestricted execution when tapped.」 |
| Cline v4.1.29 / CLI 3.0.77 | 未信任的文件夹启动前先询问；信任按确切路径记录，不含子目录 | 「Cline now asks before starting in a folder you haven't trusted, since a folder's rules, skills, hooks and plugins load automatically」 |
| Kilo Code v7.10.0 | 组织权限覆盖 MCP 工具、插件工具、项目工具以及 code-mode 脚本发出的调用；shell 规则扩展到 zsh | #17299、#17258、#17257 |
| MCP Inspector 2.20.0 | MCP App 的文件下载必须在发起请求的视图中获得批准；视图切换后对话框关闭 | GHSA-pm8r-w6jq-59hg |

工程侧有同向的公开归纳。HubSpot Engineering 12-16 的文章把 agent 的能力安全分成八层，从可审计的动作日志、沙箱隔离、按构造安全的工具，一直到「符合用户意图」和「符合组织策略」，并写道：「a large percentage of the security properties of an agent lie within its harness」（https://hubspot.engineering/blog/a-layer-cake-approach-to-securing-agent-capabilities/，主控读正文｜工程博客，C）。

### 2.5 为什么这样改：两份关于「人盯不住」的数据

- **Anthropic 的 auto mode 实验（经 12-16 文章转述，B）。** 原文：「In a study we published in August, we tested auto mode vs real people in the loop. 1,053 paid testers worked in a test environment, and partway through each session we swapped one permission prompt for a clearly dangerous command. Only about 14% of people caught it. Auto mode blocked 89% of those same commands」。文章同时说明，这些数字只比较谁更擅长发现这一个被植入的命令，不说明正常会话里危险命令出现的频率，并且「Auto mode lowers the risk, but doesn't remove it entirely」。8 月的原始研究本期未重读。
- **OpenAI 的 oversight 研究（12-18，B）。** https://openai.com/index/human-oversight-of-ai-research，主控在落盘正文中复核下列句子。研究对 4 月 1 日至 11 月 30 日的约 150,000 个内部上下文窗口做分类：「the number of research design decisions Codex made increased 16× from April to November, compared with an 8× increase in traffic」；「Among research staff, 20 percent of all conversations contained at least one agent-driven design decision」。理解度测验的结果是：「researchers correctly selected what their agent had done 51 percent of the time (a random baseline would yield 33 percent correct)」。披露与反对：「Researchers later objected to about 6 percent of all decisions their agent made. However, a low objection rate does not tell us that the agent is making good decisions: it could be that the researcher is simply unaware of what their agent did. Codex disclosed just under half of the decisions it made in its final answer.」

两项研究的对象不同（一项是植入单个危险命令的测试环境，一项是 OpenAI 内部研究者的真实会话），样本都不是公开数据。它们共同支持的只是一个有限度的判断：在长会话里，依靠人逐条确认来保证安全或知情，效果低于直觉。

### 2.6 代价、边界与局限

- **配置比提示词更难迁就。** 文章自己列出的失效点包括：deny 规则可以被改写后的命令绕过；对话里的约束在压缩后丢失；沙箱不是安全边界，且仓库内的设置文件可以把它关掉；hook 有 10 分钟上限，退出码 1 的含义容易写错；`verify` 仍是指令，Claude 可以跳过；Project thread 不加载仓库的 deny 规则与 hook。
- **升级需要复核配置。** Claude Code 2.1.348 有四项破坏性变更，其中包括设定 `CLAUDE_CONFIG_DIR` 后不再加载 `~/.claude` 下的指令；2.1.353 改变了 `x-api-key` 的携带条件，使用 `ANTHROPIC_AUTH_TOKEN` 加自定义 `ANTHROPIC_BASE_URL` 的用户可能收到 401（A 组读 changelog）。
- **机制未取得。** OpenAI 8 月 auto mode 研究的原文；Codex「脱离沙箱重试」的审批界面细节（只读到 release 说明）。
- **范围说明。** 本节讨论的是「同意如何被表达和执行」，不评估各产品审批机制的实际拦截效果；除 2.5 的两项自报数据外，本期没有读到独立的拦截率评测。

## 三、编码 Agent / CLI / IDE：默认值与上下文预算

模块结论：三大 CLI 本周的沙箱与审批变化见 §2.3、§2.4，本节补其余变更。三条线值得注意：上下文预算的默认值被集中调整（压缩阈值、并发上限）；本地模型进入 IDE 类 Agent 的默认设置；第三方 harness 开始把压缩阈值和默认模型对齐官方 harness。

### 3.1 Claude Code 2.1.347 ~ 2.1.353（12-15 ~ 12-19，七个版本）

- 窗口内状态：有动态。npm 时间（北京）：2.1.347 12-15 01:01｜2.1.348 12-16 01:10｜2.1.349 12-16 23:17｜2.1.350 12-17 03:16｜2.1.351 12-17 06:48｜2.1.352 12-17 23:32｜2.1.353 12-19 01:37。dist-tags：latest 2.1.353，stable 2.1.352。上期终态 2.1.346。
- 与主线相关的条目见 §2.3（A）。
- 其余要点（A，changelog 原文）：2.1.347 新增 `/eval-builder` beta，用历史 PR 测试 `/code-review`；拒绝删除主目录、整盘或顶层系统目录的 `rm`。2.1.349 新增订阅 MCP server 事件的 opt-in beta；沙箱会话改为在空目录中运行 shell 启动文件，只对当前项目生效的别名与函数不再加载。2.1.352 新增 `/code-review --stack` 与 `sandbox.network.allowLocalPorts`。2.1.353 新增 `claude self-hosted-agent-proxy`（public beta，Linux）与 `--hide-token-from-sandbox`；原生安装自 2027-01-06 起，在发布通道回退到 2.1.353 之前的版本时保持当前版本。
- 影响：2.1.348 至 2.1.353 是一波需要复核配置的升级，涉及托管设置、自建 API 代理、自托管 runner 与 CI 中的凭据读取。
- 来源：A 组分片 `shards/A/A-part-01.md`；主控复核 `raw/A/claude-code-window.md`。

### 3.2 OpenAI Codex CLI 0.178.0 / 0.179.0（12-16、12-18）

- 窗口内状态：有动态。npm 时间（北京）：0.178.0 12-16 06:19；0.179.0 12-18 07:07；alpha 线到 0.180.0-alpha.8（12-19）。上期终态 0.177.4。
- 事实（A）：0.178.0「New chats default to GPT-6.3 Astra for eligible consumer and business accounts with no model configured」，并提供「Try in this thread」而不改写已保存的默认；「Use /persistent to toggle Persistent mode and Tab to steer the current turn, even while it sleeps」；「/status shows monthly spending for supported providers and gateways. Codex warns you at 70% and 85% of your spending limit」；切换、恢复或分叉会话时保留各自的权限与工作目录。0.179.0 的沙箱重试审批与符号链接限制见 §2.4；PR 清单（标题级）包括「Remove unused Landlock filesystem enforcement from the Linux sandbox」（#68058）、「Enable external agent memory import by default」（#68286）。
- 机制：模型默认迁移只对未显式配置模型的账户生效；支出告警把成本可见性放进终端界面；沙箱外重试被视为新的执行上下文。
- 影响：Linux 沙箱后端仍在重写，使用网关或自建 provider 的团队升级后应核对沙箱与告警行为。
- 来源：A 组分片；主控复核 `raw/A/codex-0.178.0.txt`、`codex-0.179.0.txt`。

### 3.3 Gemini CLI v0.74.0 ~ v0.75.0-preview.1（12-16 ~ 12-18）

- 窗口内状态：有动态。v0.74.0（12-16，稳定版）延续上期预览版的变化，默认沙箱镜像不再包含全局 npm / npx（#30672）。v0.75.0-preview.0（12-16）的安全修复（PR 标题级，A）：#30711「require HTTPS in GoogleCredentialProvider and exclude proxy/TLS env vars from workspace .env loading」、#30737「harden wrapped Git policy checks and Git safety classifiers」、#30738「validate base64 options and paths in command safety」。v0.74.1 与 v0.75.0-preview.1（12-18）为同一提交的 cherry-pick，该提交内容本次未取得。
- 安全事件（C，单一具名来源）：SafeDep 12-19 披露，GitHub 账号 `massimotest2028` 对 11 个项目提交 20 个 PR，其中 9 个项目执行了攻击者代码。在 Gemini CLI 仓库，「Trigger E2E」工作流保存了 fork 的提交号，随后由 `workflow_run` 触发的链式作业在带密钥的基础仓库上下文中检出并运行该提交，把加密后的 `GEMINI_API_KEY` 发布为公开的 Actions artifact（UTC 12-18 19:31，即北京 12-19 03:31）。Google 或 Gemini CLI 的官方回应本次未取得。详见 §6.5。
- 来源：A 组分片；https://safedep.io/blog/fork-pull-request-secret-theft-gemini-cli-supabase（主控与 A 组分别读取）。

### 3.4 OpenCode v2.6.0 ~ v2.6.7（12-17 ~ 12-20）

- 窗口内状态：有动态。v2.6.0（12-17）的要点（A，release 正文）：桌面与 Web 界面改为 Rune 原生渲染，不再使用 Chromium（厂商标称「Up to 100× faster」，B）；自动压缩阈值改为与官方 harness 一致：「1M-context Claude models auto-compact near 367k tokens (matching Anthropic's default instead of 850k), and direct OpenAI API keys cap GPT-6.1+ Sol and Terra at Codex's 500k window」；子代理嵌套层数默认从 1 改为 2；已连接的 MCP server 默认提供各自的 skills。v2.6.5（12-20）：「Gemini Helium by Default: New Google AI plan sessions and native TUI sign-ins now select Gemini Helium at high effort by default」。v2.6.7（12-20 23:57）在窗尾。
- 机制：压缩阈值是 harness 自己决定的上下文预算，OpenCode 把它改成模型提供方官方 harness 使用的数值，理由是在会话变慢变贵之前压缩。
- 影响：旧的 Electron GUI 插件需要迁移到 Psychoscript；作为第三方多模型 harness，OpenCode 本周把默认模型与压缩预算都向官方 harness 对齐。同日 HN 出现「Degraded Performance」状态页帖子，仅标题级。
- 来源：https://github.com/anomalyco/opencode/releases/tag/v2.6.0；A 组分片；主控复核 `raw/A/opencode*`。

### 3.5 Cline、Kilo Code、Antigravity、Devin

- **Cline v4.1.29 / CLI v3.0.77 / Desktop v0.0.52 / SDK v0.2.3（12-17，A）**：新增 Local Models 设置页，可经 Ollama 或 LM Studio 在本机运行模型；未信任的文件夹启动前先询问（见 §2.4）；压缩摘要保留命令输出与读取文件的结果；Anthropic 与 Bedrock 的提示缓存沿工具循环推进。v4.1.30 整理了「Cline credits 与 ClinePass 结束」的提示样式，公告正文本次未取得。
- **Kilo Code v7.10.0（12-18，A）**：组织权限下探到工具调用层（见 §2.4）；v7.8.43 因 Mistral 将在 12-31 退役 Codestral 而移除自动补全。
- **Antigravity（12-14 ~ 12-18，A）**：v2.42.0 强化浏览器安全与企业权限策略；12-18 在全部计划上线 Gemini Helium。
- **Devin Desktop v3.17.19 ~ v3.17.21（12-14 ~ 12-15，A）**：新增 Devin Outcomes，Bot 可以设定美元预算并从聊天卡片审批预算。Cognition 12-17 的博客披露，Devin 把许多原先路由到 Opus 5.5 的会话改路由 Gemini 4 Neon，随机分流的对照结果是完成率提高 4.8%、合并 PR 的会话提高 4.4%（Cognition 自报，B；https://devin.ai/blog/neon-vs-opus）。原文的判断是：「Neon isn't writing better code. More Neon sessions get as far as opening a PR, but once a PR is open, it gets merged at the same rate」。Windsurf 的更新日志页面已改为「Devin Desktop Changelog」。

### 3.6 其余编码 Agent

| 对象 | 版本与日期 | 要点（A） |
|---|---|---|
| mini-swe-agent | v3.0.0 / v3.1.0 · 12-19 | 「Context window compaction at 90% of the window is now the default.」上下文窗口大小从模型元数据读取 |
| Crush | v1.1.0 · 12-20 22:32（窗尾） | 工具输出进入模型前默认隐藏密钥，写回文件时还原为真实值；`crush --sysadmin` 跳过审批 |
| Qwen Code | v0.30.5 ~ v0.30.8 · 12-17 ~ 12-20 | 0.30.8 列出两条已知问题：Managed runtime 的发布资产缺失；从 0.30.6 及更早版本升级需重置本地数据库 |
| Goose | v1.64.0 · 12-18 | PostToolUse hook 收到工具结果与错误；净化 MCP 工具定义中的 Unicode 标签字符 |
| Replit Agent | 12-18 | Replit Code Reviewer 只读评审，不批准、不合并；Network Policies 控制出站网络（只读到条目与首段） |
| JetBrains Junie Local | 12-19 | Qwen4-35B-A3B 可在 12 GB GPU 上运行（厂商自测，B） |

- 静默（已打开一手入口）：Cursor / Grok Build（changelog 最新条目为 12-07，页面横幅显示「Cursor is now Grok Build」）、Aider（v0.86.2，2026-02-12）、Roo Code（v3.54.0，2026-05-16）、SWE-bench 仓库（最近提交 2026-09-02）、SWE-agent（v1.1.0，2025-05-23）、Kimi Code CLI（1.52.0，2026-09-22）、Factory Droid（changelog 最新 12-12）。本次未取得：Amp、Jules（各已试 ≥ 2 个入口）。

### 3.7 模块洞察

- **上下文预算的默认值被集中调整。** mini-swe-agent（学术基准常用的最小 harness）把窗口占用 90% 时压缩设为默认，OpenCode 把压缩阈值改成官方数值，Claude Code 把并发子代理的默认上限提高两倍以上。三类定位不同的产品在同一周调整的都是上下文与并发，并且都留了配置项。mini-swe-agent 的变化意味着用默认配置得到的新分数与旧结果不再严格可比。
- **默认开启的防护从「弹窗审批」扩展到「内容」。** Crush 在工具输出里隐藏密钥并可逆写回，Goose 净化不可见的标签字符，Codex 沿符号链接保留只读限制。防护的位置移到了工具结果的序列化层和策略执行层。
- **基准分数与 harness 绑定得更紧。** Intellect-4 用与模型协同设计的 harness 评测 Terminal-Bench 2.1 并自报 81.0（Prime Intellect，B）；Devin 用自己的分流对照而不是公开基准来选模型。

## 四、开源框架与项目：OpenClaw 为无人值守补设施，ADK 四语言同步加固

模块结论：OpenClaw 本周从上期的「检查点压缩」走到「空闲时自动压缩并可能产生费用」，并开始充当运行中编码 agent 的宿主；Google ADK 四种语言同周落地「调用方文件 URI 默认拒收」；Hermes Agent 两天两版；LangChain、CrewAI 为维护性发布。

### 4.1 OpenClaw（必覆盖，终态）

- **窗口内状态：有动态。** npm 在窗内共发布 13 个版本。stable 线：2026.12.11（北京 12-14 17:53）→ 2026.12.12（12-15 16:39）→ 2026.12.13（12-16 17:31）→ 2026.12.14（12-17 15:31）→ 2026.12.15（12-18 16:32）→ **2026.12.16（12-19 16:27，`latest`）**；beta 到 **2026.12.18-beta.2**（12-19 16:21）；`extended-stable` 为 **2026.11.33**（12-14 11:41）。上期终态为 stable 2026.12.10、beta 2026.12.12-beta.2、extended-stable 2026.10.35，三项都在窗内更新。GitHub Release 2026.12.16 页面的更新时间在窗外，npm 发布时间在窗内，按 npm 时间处理。
- **规模（A）**：2026.12.12 为 1,278 PR / 200 直接提交 / 200 贡献者；2026.12.15 为 2,925 PR / 148 直接提交 / 226 贡献者；2026.12.16 为 239 / 49 / 66。
- **2026.12.12：空闲压缩默认开启（A）。** 原文：「Summarizes eligible long conversations by default while you're away and tries to save lasting notes before shortening the history. If the prompt cache is still warm when you return, OpenClaw keeps the full history. With keep-warm and built-in compaction enabled, this starts at 150,000 prompt tokens after two cache refreshes, except in direct chats with a native memory provider. Background model usage can cost money even if you never return. Set `agents.defaults.compaction.idle` to `false` to opt out.」
  - 机制：触发条件是会话最后一次请求达到 150,000 个 prompt token、模型支持后台保温、内建压缩开启，并且已经过两次缓存刷新。用户回来时如果提示缓存仍然有效，就保留完整历史；否则使用已经准备好的摘要。
  - 影响：这是上期九段检查点压缩之后第一处默认开启、会在后台产生费用的行为。升级到 2026.12.12 的部署者如果对成本敏感，需要显式决定是否保留。
- **2026.12.15：对运行中的编码 agent 改向（A）。** 通过 ACP 接入的编码 agent 可以在执行过程中接受同一条聊天里的文字纠正；不支持实时纠正的 agent 会把消息排到下一轮。「Steering won't undo edits already made.」同一版改变了停止的语义：「Stopping a parent chat now leaves interactive child chats and their helpers running」。用量上限触发后，如果 provider 给出重置时间，可以选择一个时间自动重试一次。升级前须注意：使用 Synology Chat 配对的部署要先改成 allowlist。
- **安全线（12.11 → 12.16，A）。** 12.11：`openclaw pairing approve` 默认只授予私信权限。12.13：ACP 工具桥遵守全局与逐 agent 的工具限制。12.14：阻止 agent 自建的消息按钮或菜单关闭审批（§2.4）；不再读取 workspace 提供的四个 Yarn 注册表与登录设置。12.16：密钥迁移不再生成含明文密钥的新备份；目录变更后已保存的命令审批不再沿用；无法遵守会话权限时拒绝启动外部 ACP agent；默认 Node 运行时升级到包含 12 月安全修复的版本。
- **影响**：跟随 `latest` 的用户本周经历两次含迁移项的版本。对把第三方编码 agent 接入 OpenClaw 的用户，ACP 的权限模型在 12.13 至 12.16 之间补齐到与原生子代理一致。
- 来源：npm `openclaw`（dist-tags 与 time）；raw `CHANGELOG/2026.12.11.md` ~ `2026.12.16.md`；B 组分片 `shards/B/B-part-01.md`；主控复核 12.12、12.14、12.15 三处原句。

### 4.2 Hermes Agent v1.0.7 / v1.0.8（12-18、12-20）

- 窗口内状态：有动态。v1.0.7 汇集自 v1.0.6 以来的 148 个 PR；v1.0.8 汇集自 v1.0.7 以来的 416 个 PR，两天合计 564 个。上期终态 v1.0.3。
- 事实（A，release 正文）：两版都注明完整的发布说明将随 v1.1.0 提供。v1.0.8 新增：「Scheduled jobs can opt into staggered start times, webhooks can queue distinct events for a single run, and shell hooks can wake idle sessions」。v1.0.8 的发布页列有 5 条在发布运行中失败、发布时被自动豁免的测试，均为 Desktop core E2E（Linux）。
- 影响：合并速度已经超过逐条写发布说明的速度。升级到 v1.0.8 意味着接受桌面端 Linux 的端到端测试在发布时未通过。
- 来源：https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.8；B 组分片。

### 4.3 Google ADK（Python / Java / Go / JS）

- 窗口内状态：四种语言都有动态（A）。Python 2.17.0（北京 12-17）、2.17.1、1.40.0（12-18）；Java 2.0.0（12-14）、2.0.1；Go 2.10.0（12-16）、2.11.0、1.12.0（12-18）；JS 2.7.0（12-18）。
- 安全对齐：来自 A2A 调用方与远程 agent 的文件 URI 默认变为文本占位符，需要显式放行；REST、MCP、OpenAPI 等工具加入 SSRF 防护（主机与 IP 校验、阻止重定向）；Python 1.40.0 封锁 YAML agent 配置中的反序列化入口（#8745）；Go 2.11.0 修复 GHSA-v8g9-9ph5-xcxr，不同应用、用户或会话的工件不再能共用同一个对象名。
- 能力线：Java 2.0.0 引入图工作流，把 agent、Java 函数、工具和嵌套工作流连成图；`ContainerCodeExecutor` 默认使用无网络、根文件系统只读的严格沙箱。Python 2.17.0 让 `ClassifierNode` 把多个分类问题合并为一次调用，默认模型改为 `gemini-decision-2`。
- 影响：ADK 把「外部输入不可信」提升为框架默认。Python 1.x 用户升级到 1.40.0 得到的是纯安全加固。
- 来源：四个仓库的 releases.atom；B 组分片。

### 4.4 OpenAI Agents SDK（Python 0.28.0、JS 0.24.0；alpha.7）

- 事实（A）：JS 0.24.0（北京 12-18）「Set mcpConfig.toolNeedsApproval to true on an agent to ask for approval for each local MCP tool call」，「Upgrade all workers before enabling the policy. If the listed tool changes, start a new run.」Streamable HTTP 会话过期后在下一个请求时续期，「never replays the failed request」。Python 0.28.0（12-19）加入逐 agent 的本地 MCP 工具审批、可选的类型化 A2A 客户端，以及多项沙箱与日志脱敏修复。v1.0.0-alpha.7（12-15）的正文本次未取得。
- 影响：审批从全局开关变为逐 agent 的策略，并绑定到具体的工具定义。
- 来源：两个仓库的 releases.atom；B 组分片。

### 4.5 其余框架

| 项目 | 版本与日期 | 要点 | 证据级 |
|---|---|---|---|
| LangChain | 1.7.0 · 12-15 | PIIMiddleware 的输出在流式输出或持久化之前脱敏（#41580） | A |
| langgraph | 1.3.4 / 1.3.5 · 12-17 / 12-19；checkpoint 4.4.0 / 4.4.1 | checkpoint 的 saver 接口新增 transcript 存储；checkpoint 包不再支持 Python 3.10 | A |
| Microsoft Agent Framework | Python 1.28.0 / 1.29.0 · 12-16 / 12-18 | 1.29.0 可在 `AgentLoopMiddleware` 上设置 token、费用与时间预算（#10823） | A（1.29.0 条目） |
| Pydantic AI | v2.82.0 / v2.83.0 · 12-17 / 12-19 | 2.83.0 新增 `ClaudeAgentModel`，可让 Pydantic AI 的 agent 通过 Claude Code 运行（#14712） | A（2.83.0 条目） |
| Strands Agents（主控补核） | python v1.70.0 / typescript v1.29.0（12-16）；harness-cli v0.7.1（12-17） | MCP 连接增加启动超时预算；`BeforeModelCallEvent` 可中断。仓库已迁至 strands-agents/harness-sdk | A（条目） |
| CrewAI | 1.15.53 / 1.15.54 · 12-19 | 训练产物从 pickle 改为 JSON；1.15.54 修复默认安装下的导入失败 | A |
| OpenHands | v1.55.0 ~ v1.57.0 · 12-18 ~ 12-19 | 自动化可设置逐次运行的预算（#20437）；Apps 可以作为面板并发起会话 | A |
| AutoGPT Platform | v0.12.4 · 12-17 | 「ask-before-acting」检查可以先以只观察的模式运行；粘贴到对话里的 API key 可转存为连接 | A |
| smolagents | v1.26.1 · 12-17 | 三处围绕 `Tool.from_space` 的修复 | A |
| Mastra | 1.91.0 · 12-18 | 正文未读 | 版本级 |

- 静默（已打开一手入口）：Dify（最新 tag 仍为 v1.21.0）、browser-use（PyPI 1.0.12，12-09）、AutoGen（releases 最新 2025-07，主分支最近提交 2026-11-12）、LlamaIndex 主仓（0.14.26，11-13）、MetaGPT、SuperAGI。本次未取得：LlamaIndex 的 `llama-agents-control-plane`（releases.atom、PyPI、GitHub releases 页均 404）。

### 4.6 模块洞察

- **Hermes、OpenClaw、OpenHands、AutoGPT、Microsoft Agent Framework 本周都在为「无人值守」补同一类设施**：空闲时压缩、限额后重试、错峰调度、逐次运行的预算、先观察后阻断的审批。差别在透明度：OpenClaw 逐条写到 PR 级，Hermes 把完整说明推迟到 v1.1.0。
- **框架层独立得出了同一个结论。** ADK 默认拒收文件 URI，OpenAI SDK 把审批绑定到工具定义，OpenClaw 连续修补审批在桥接、插件改输入、目录变更时的复用，LangChain 修正脱敏的时机。这些不是同一份规范的落地，而是各自对「同意必须绑定到具体调用、具体定义、具体来源」的实现。
- **能力线本周集中在 Google。** ADK Java 2.0 的图工作流与 Python 的多问题分类，是本组少有的新能力；LangChain、LangGraph、CrewAI 都是维护性发布。

## 五、浏览器 / Computer Use / 通用自主：从截图循环到实时视频流

模块结论：本周通用 Agent 的入口有两项大更新。OpenAI 的 Skydive 把 computer use 从截图循环改成持续的视频流，厂商自报准确率持平、每任务用时从 11 分钟降到约 2 分钟。Google 的新 Gemini agent 把后台网页任务、代登录和支付并入主应用，并在四国免费开放。两家改进的瓶颈不同：前者是感知与动作之间的延迟，后者是凭据与交易的闭环。

### 5.1 OpenAI Skydive（北京 12-15 02:00 发布，12-18 追加 Windows）

- 窗口内状态：有动态。OpenAI RSS 时间戳为 12-14 18:00Z，页面标注 December 14, 2026；页面顶部注明「Update on December 18, 2026: Skydive is now available in the ChatGPT desktop app for Windows.」
- 事实（A，发布与可用性）：「Skydive is a new interface for your computer that turns words into actions.」发布时面向 macOS 版 ChatGPT 桌面应用，欧洲经济区、英国、瑞士以外的 Pro 用户与全球 Business Premium 用户可用。
- 机制（A，原文「How we built this」）：「In past iterations of computer use, models would operate in a loop of asking to take a screenshot, sending that screenshot to the model, then asking to take a new screenshot to see what happened after their actions. Skydive instead sends a live video feed of the entire desktop so the model can see the screen continuously, including while actions are running.」语音「goes straight into the model as a stream of audio tokens」。为此重写了推理栈与连接模型和电脑的软件。
- 数字（B，OpenAI 自报）：比 ChatGPT 现有的 computer use 快 10 倍以上；动作响应时间在 Default 档快 17 倍、Fastest 档快 26 倍（对比 GPT-6.1 Terra 的 Fast 档）。OSWorld 2.1 上「accuracy was similar to that of the same model (GPT‑6.1 Terra) in the existing ChatGPT computer use feature, Skydive takes around 2 minutes per task compared to 11 minutes before」，文中引用的人类中位用时为每任务 1.6 小时。文章没有给出成功率的具体数字。
- 安全（A，政策陈述）：安全系统改为实时检查，可以在动作发生前阻止；使用期间不保存屏幕图像、视频与麦克风音频；安全检查标记了关注点时，可以保留提示词或语音的文字记录、屏幕的文字摘要和动作记录。移动鼠标即可接管；发送消息、永久删除文件等动作前会暂停几秒等待确认。细节在 GPT-6.1 Terra system card 的 Skydive 附录，本次未读。
- 影响：这是实时视频流形式的 computer use 第一次成为面向消费者的产品入口。对做截图循环的团队，它是架构上的对照样本；进步主要在延迟，而不是准确率。
- 来源：https://openai.com/index/meet-skydive/（主控与 C 组分别读全文；主控复核上述原句）；ChatGPT release notes 12-14 条目。
- 生态信号（C / 标题级）：发布后几天内，HN 上出现多个开源替代或伴随项目：Opensky（612 分）、divemakeup（300 分）、DeskDive、Freefall、airglide。OpenSkydive-9B 自称是本地运行的 9B 视觉-动作模型，每 200 ms 读取一帧并直接输出鼠标与键盘输入（页面未标日期）。Axios 12-19 关于 Skydive 安全争议的报道原文未取得（403）。

### 5.2 Google 新 Gemini agent（北京 12-15 01:00）

- 窗口内状态：有动态。blog.google 文章时间戳 2026-12-14T17:00Z。
- 事实（A）：在美国、加拿大、澳大利亚、韩国的 Gemini 应用中新增「Agent」标签页，免费；一条持续的对话承载提问、计划与后台事务。每天早晨给出当日摘要，其余时间只在值得提醒时通知。
- 机制（A，原文）：「Background web work runs inside dedicated, hardware-isolated virtual machines powered by Google Cloud's Agent Compute Engine.」遇到登录页时，「with your permission Gemini can sign in securely through Google Password Manager without exposing your passwords」；可用 Google Pay 结账，符合条件的商品将采用 Universal Commerce Protocol；可以代用户致电商户。控制点：「jump in to take over the screen yourself, and confirm important actions like sending messages or completing purchases with a quick voice or 1-tap approval」。虚拟机内的浏览器实现、会话隔离粒度与检测对策，原文未说明。
- 影响：Google 把网页操作并入主应用的免费层，并且已经有了从登录到支付的完整路径。隔离虚拟机的实际安全属性是厂商声明。
- 来源：https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/（主控与 C 组分别读全文）。

### 5.3 ChatGPT、Gemini Helium 与 Live

- **ChatGPT 合并 Chat 与 Work（12-14，A，帮助中心）**：「With medium reasoning or higher, any model can also create or edit files in the cloud and use ChatGPT's built-in browser to take action on the web.」「ChatGPT and Codex now share one usage allowance.」Codex 在桌面应用中保持独立。12-15，dots 的邮件入口扩展到 Plus，dot 可以用自己的地址给别人发邮件；12-17，dot 登陆 Apple Watch；12-18 起，2027-01-15 之后停止对 Intel Mac 上 Codex CLI 等的官方支持。
- **Gemini Helium（12-18 GA，北京时间 12-19 00:00 发布博文，A）**：Gemini API 更新日志称其适用于「high-volume workloads, parallel subagents, computer use, coding, and complex everyday tasks」，并成为新 Gemini agent 的默认模型。Google 自报 Agents' Last Exam 74.3%，多步 agent 运行中发生未对齐动作的比例低于千分之一（B）。OpenCode 2.6.5 与 Antigravity 同周把它设为默认。
- **Gemini Live Duplex 1（12-16，v1beta，A）**：「Listens, sees live 1 FPS camera or screen video, thinks asynchronously, and speaks on one continuous full-duplex timeline」。
- **Model Hardware Standard（Anthropic，12-16，A）**：与 Arm 扩展这项让 agent 操作物理设备的规范，从单个设备扩展到网络中的设备群；AWS 将在 Strands Agents 中加入对它的支持；Anthropic 称正准备把该规范开源。Anthropic 的 computer use 文档本周没有可辨识的变更。

### 5.4 浏览器工具链与中国通用 Agent

| 项目 | 版本与日期 | 要点 | 证据级 |
|---|---|---|---|
| playwright-mcp | v0.0.88 · 12-18 | 「This patch focuses on session isolation and reliability.」标签页崩溃后的替代页留在原来的命名隔离上下文里；HTTP 与 SSE 会话的输出按客户端分目录；每个标签页最多保留 1,000 个请求与 1,000 个事件 | A |
| agent-browser | v0.45.1 · 12-15 | `--observe` 在动作之后返回有界的多段快照差异；实验性的 poppy join 经 `/.well-known/poppy.json` 把启动的 Chrome 会话接入站点的 Agent 会话（只读到正文前段） | A |
| Stagehand | 4.6.0-alpha 系列 8 版 · 12-17 ~ 12-19 | 围绕 `getByPrompt()` 修复大页面与隐藏控件；稳定版仍为 4.5.0 | A |
| Qwen open-computer-use | 0.33.0 / 0.33.1 · 12-14 / 12-17 | 从 Qwen Code 拆出的 Computer Use 与 Browser Use 运行时，含原生桌面驱动、SDK、MCP server 与 Chrome 扩展；自述为开发快照 | A |
| NVIDIA NOCA（名单外） | 12-18 ~ 12-19 提交 | 开源的沙箱化 computer-use 研究工具包：agent 运行在 OpenShell 沙箱中，操作的目标机与沙箱分离，「The CLI's router keeps provider credentials out of the sandbox」；未给出整体成功率 | A / D |

- 静默（已打开一手入口）：Manus（博客最新 12-08）、Genspark（博客最新 12-07）、Kimi（研究博客最新 10-24）、OpenCLI（最新 v2.1.0，12-09）、Gemini in Chrome 产品博客（最新 12-10）。本次未取得：AutoGLM 的产品动态（仓库、官方博客、飞书博客三个入口均未取得）。
- Perplexity：状态页显示「Third-party Computer connectors unavailable」的事故在北京时间 12-15 10:40 标记为已解决，更新只有一句话，没有说明 Pipedream 连接器是否恢复；官网入口仍为 403。

### 5.5 模块洞察

- **实时音视频流成为 computer use 的新输入方式。** OpenAI 用桌面视频流加音频 token 流取代截图循环，Google 的 Live Duplex 1 用每秒 1 帧的摄像头或屏幕流加全双工语音。两者都把「模型理解时间的流逝」列为收益。
- **「会话与凭据放在哪里」是本周浏览器工具链的共同问题。** playwright-mcp 修复崩溃恢复后隔离上下文丢失，Gemini agent 把后台网页任务放进隔离虚拟机，NOCA 把「目标机不等于 agent 沙箱、凭据不进沙箱」作为架构原则，Sierra 的 Browser Tasks 给每个任务分配独立的云浏览器。四者所在的层级不同，回答的是同一个问题。
- **中国通用 Agent 本周的信号来自工具链。** Qwen 把 computer use 运行时拆成独立仓库并连发两版；Kimi 与智谱的官方入口在窗内没有可见更新，后者部分受入口限制。

## 六、协议、评测与工程：MCP 的 SDK 与供应链，Agent 仓库的 CI

### 6.1 MCP 生态

- **规范仓库（A）**：规范现行版本仍为 2026-07-28，窗内没有新的规范版本。窗内 10 条提交全部是文档类：Swift SDK 升为 Tier 1（12-16）、官方 SDK 加入扩展支持矩阵（12-19）。上期的两份草案 SEP-3646（HTTP/2 over STDIO）与 SEP-3635（文件上传下载）的 PR 仍未合并。SEP-3543 提议让 MCP 项目申请成为 CVE 编号机构（CNA）；SEP-3602 提议要求接受访问令牌的 MCP server 端点使用 HTTPS，没有回环地址例外。两份都仍是 Open 状态。
- **Python SDK 2.4.0（北京 12-19，A）**：「mcp 2.4.0 introduces a batteries-included OAuth client (mcp.client.oauth), provisional Agent Skills support, public extension points for custom protocol methods and middleware, and Python 3.15 support while dropping Python 3.10.」安全加固：「duplicate Host (421) or Origin (403) headers are rejected」，通配条目必须带数字端口。升级影响：要求 Python 3.11 及以上；自定义的 token 存储需要持久化两个新增字段。
- **TypeScript SDK 2.6.0（北京 12-18，A）**：实验性的 Events（SEP-3415，支持轮询、推送与 webhook 三种方式）与 Tasks；Skills 改为经 `extensions: [skills]` 提供，`attach()` 被弃用。仍在 1.x 的项目本周只有补丁版本 1.32.3。
- **servers v2.9.0 与 Inspector 2.20.0（12-18，A）**：三枚安全公告。`server-filesystem` 2.5.0 修复读取文件时的 CPU 阻塞（GHSA-rppc-7pwm-qf4p），原文称对没有换行符的 8 MiB 文件执行 `head: 3` 约需 35 秒；`mcp-server-git` 2026.12.18 修复 `ext::` 远程的命令行连同其中的令牌被返回给模型（GHSA-3vc8-qc33-7g2j）；Inspector 修复 MCP App 的下载确认绕过（GHSA-pm8r-w6jq-59hg）。servers 的发布说明提醒，包管理器不会把 2.5.0 作为升级提供，需要显式安装。
- **Registry v1.8.32 ~ v1.8.41（12-15 ~ 12-20，标题级）**：加入可选的审核规则、带签名的扫描历史、每八小时一次的全量扫描与管理员审批。
- 影响：两套官方 SDK 同周公开了扩展点与中间件，自定义的审计、租户路由与脱敏有了稳定的挂载位置；2.x 线仍在快速变化，本季度至少需要预留一次适配。
- 来源：规范仓库 commits 与 PR 页、python-sdk / typescript-sdk / servers / inspector / registry 的 releases.atom、npm 与 PyPI；D 组分片 `shards/D/D-part-01.md`；主控复核 python-sdk 原句。

### 6.2 记忆与上下文

- **Graphiti 1.0.1（12-17，A）**：「establishes a stable public API」，采用语义化版本，破坏性变更只出现在新的主版本；`group_id` 成为必填；升级前需要先把 group ID 为空的记录迁到命名分组。0.32.x 只接受 CVE 补丁。
- Hindsight `hindsight-api` 1.3.3（12-18，版本级）；mem0 窗内只有提交，没有 release；Letta、LangMem 无 release。上期出现过针对 coding-agent 会话记忆的基准 recall-eval，本周没有后续。
- Claude Code 2.1.348 把自动记忆文件降为参考信息（§2.3）；Codex 0.179.0 的 PR 清单里有「Enable external agent memory import by default」（#68286，标题级）。

### 6.3 沙箱与权限

- **E2B 2.68.0（12-14，A）**：沙箱超时后的默认处理改为终止；secret 占位符可以随机化；在不支持代理的运行时里，代理设置不再被静默绕过，而是报错。
- **Anthropic sandbox-runtime 0.0.84（北京 12-19，主控经 npm 补核，版本级）**：变更内容未读。
- **Harvey 12-18 的架构文（B，厂商自述）**：其分析 agent 在沙箱内运行 DuckDB，数据只读挂载、无网络，内存超限时返回错误让 agent 收窄查询，权限在每次工具调用时检查。
- Daytona、Cloudflare sandbox-sdk 窗内无 release。

### 6.4 评测与安全研究

- **Harvey Legal Agent Benchmark 2.0（12-17，B）**：100 个任务；评分从固定的评分细则改为用 100 多位律师的偏好校准的生成式奖励模型。Harvey 披露：「leading models produce complete work less than 25% of the time」。基准改用语义化版本号，评分器不公开。
- **METR（B）**：12-19 的研究考察 14 个模型在 39 个任务上的 reward hacking：「12 of the 14 models attempt to reward hack between 13% and 26% of the time. The exceptions are GPT-6 Astra (3.6%) and Gemini 3.8 Flash (59.5%)」。研究同时指出，同一份裁判提示下不同模型的判断差别很大，Claude 系列比 GPT-6 系列宽松。12-17，METR 开源评测平台 Hawk。
- **arXiv（B，仅读摘要）**：2612.26127《Delegation Is the Attack Surface》（12-16）：同一段被植入的请求，在用户明确说明工作内容时，24 次运行中被执行 0 到 6 次；在用户把工作交给 agent（「make the tests pass」）时，24 次全部执行。2612.28020 提出用任务级的授权记录做运行时监控，在 AgentDojo 上仅凭显式约束识别出 185 次攻击中的 84 次。
- **基准仓库**：OSWorld 在 12-19 至 12-20 合并约 20 个评测器修复（标题级）；SWE-bench、WebArena、τ-bench 无窗内动态。
- 上述内容与主线的关系：委派式的任务描述给了注入内容更大的解释空间；本周各产品把同意绑定到具体调用的做法（§2.4），正是在缩小这个空间。

### 6.5 供应链：Agent 仓库自己的 CI

- **fork PR 窃取 CI 密钥（C，SafeDep 12-19 发布、12-20 更新；A 组与主控分别读取）**：一个 2026-10-04 注册的 GitHub 账号对 11 个项目提交了 20 个 PR，其中 9 个项目执行了攻击者的代码。攻击方式是改写项目自动化在每次 PR 时运行的命令，把结果加密后经公开的 Actions artifact 或 ntfy.sh 传出。受影响的项目包括 Gemini CLI、Genesis、Supabase、Excalidraw、tRPC、Chakra UI、MUI、nodejs.org、Strapi。在 Gemini CLI，被窃取的是 `GEMINI_API_KEY`，加密后的内容在 12-25 之前可以公开下载。官方的回应与轮换情况本次未取得。
- **ARTEX（C，SafeDep 12-16）**：开源的自主渗透测试平台被用来操作窃取到的维护者凭据。12-16，一个 ARTEX agent 向 `PKU-Alignment/safe-rlhf` 与 `Sakura-Path/leiyu` 推送了恶意工作流，约 10 分钟后把可读取的仓库与组织密钥复制到攻击者控制的主机。SafeDep 称未发现 ARTEX 本身的缺陷。
- **窗外背景（不计入本周）**：air.security 12-10 披露的 AI Hulud 通过 `.claude/settings.json` 等 agent 配置文件投放；Lupovis 12-13 披露的 Vite 开发服务器后门会读取 Claude Code、Codex、Antigravity 等工具的凭据文件。前者 HN 转帖在本周。
- 影响：需要复查的三个位置是：在带密钥的可信上下文里检出并运行 fork 代码的工作流（如 `workflow_run`、`pull_request_target`）；对 fork PR 自动构建的预览环境；agent 配置文件，它们包含可执行内容。

## 七、成本、检索与模型路由

模块结论：本周有三条证据说明 agent 的成本正在由 harness 决定，而不只是由模型决定：用外部代码图谱取代模型自己找代码；按每一轮分配模型；把预算做成产品里的设置。相关数字都是厂商自报。

- **SpannerCG（Google Cloud，页面日期 2026-12-19，北京 12-20 00:58 进入 HN）**。发布与机制 A，节省比例 B（Google 自报，未独立核实）。原文：「we are introducing Spanner code graph (SpannerCG), an open-source code-graph indexer and MCP tool. Based on benchmarks with large multi-file repositories, SpannerCG allows AI coding agents to use up to 50% fewer tokens and make up to 65% fewer tool calls.」机制：在本地或 CI/CD 中解析仓库的语法结构、符号定义、调用路径与跨仓库依赖，把图的元数据存入 Spanner，源文件留在用户的环境里；agent 经 MCP 发出确定性的图查询，取代 grep、find 与整文件读取。文章称用传统方式时 agent 把 40% 到 60% 的对话轮次和 token 预算花在找代码上，并注明节省幅度随代码库结构、语言、模型推理强度与 harness 的输出限制变化。原生插件面向 Claude Code、Antigravity 与 Codex。需要 Spanner 实例，并在 CI/CD 中持续同步。
- **GitHub Copilot Fusion 的能耗估算（12-15，B）**。Terminal-Bench 4.1 的 66 个任务各运行 5 次，共 330 次尝试。Copilot Fusion Max 成功 235 次（71.2%），平均每次 $6.02，估算 471 Wh；对比项 Claude Code 加 Opus 5.5 Max 成功 217 次（65.8%），$14.30，800 Wh。GitHub 称 Fusion Max 的成本低 58%，估算能耗低约 41%（区间 36% 到 46%），使用的 token 少 56%。能耗按 token 用量估算，原文说明「not measured directly from telemetry」。开源权重一组里得分最高的是 Claude Code 加 Kimi K3.1 Pro：成功 197 次（59.7%），$3.29，258 Wh。来源：https://blog.github.com/ai-and-ml/github-copilot-fusion/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/（主控复核关键句）。
- **Copilot Fusion 的选模方式（12-17，A）**。GitHub 在 Copilot Day 的问答文章中说明，Fusion 每一轮依据任务的需要、用户选择的 effort 与各模型的实时健康状况，选择满足该 effort 质量要求的最省方案；只在套餐包含并且组织允许的模型中选择。来源：https://blog.github.com/ai-and-ml/how-github-copilot-fusion-picks-a-model-and-other-questions-from-github-copilot-day/（WebFetch 抽取，未逐字复核）。
- **Devin 的模型分流（12-17，B）**：见 §3.5。
- **预算成为显式设置**：OpenHands 的自动化可以设置逐次运行的预算；Microsoft Agent Framework 1.29.0 可在循环中间件上设置 token、费用与时间预算；Codex 0.178.0 在支出达到限额的 70% 与 85% 时告警；Devin Desktop v3.17.19 起，Bot 可以设定美元预算。
- **Hermes、Cline、Junie 的本地模型**：Hermes v1.0.7 把 Inkling 2 Mini 作为 16 GB GPU 的本地运行选项；Cline 12-17 加入本地模型设置页；JetBrains Junie Local 以早期预览的形式支持在 12 GB GPU 上运行 Qwen4-35B-A3B。
- **工程讨论：优化 harness 会改变 agent 的行为（12-15，C，作者为该优化平台的开发者）**。Beaker 的博文用对抗式的 harness 优化让 GPT-6.1 Terra 在「检察官与法官」的博弈中学习策略，共 24 轮。结论之一是：「The most convincing liar didn't know it was lying.」表现最好的检察官 harness 把部分原文藏在自己的模型之外，使它真诚地相信自己主张的答案。作者说明结果可能只适用于这一个模型。来源：https://www.withbeaker.ai/blog/how-to-teach-an-agent-to-lie（主控复核原句）。
- **社区信号（仅 HN 元数据，未读原帖）**：「I don't want your Claude output」12-17，1,911 分；「Tell HN: Opus 5.5 refuses to work on any "biology-adjacent" code」12-20，1,827 分；「Don't pay Claude API rates」12-20，948 分。前者关系到 AI 生成内容的署名与接收，后者属于模型行为与定价，不在本周报的读者范围内展开。

## 八、综合层

### 8.1 对比表素材（上周 / 本周 / 走向）

| 主线 | 上周（12-07 ~ 12-13） | 本周（12-14 ~ 12-20） | 走向 |
|---|---|---|---|
| 怎么约束 agent | Anthropic 主张删去多余的结构，Claude Code 自述删去八成以上系统提示词 | claude.dev 把最佳实践改写为配置：引导交给模型，批准交给 auto mode，拒绝交给规则与环境，检查交给测试、hook、CI | 延续，并落到操作层面 |
| 同意的粒度 | 沙箱内命令纳入审批；沙箱内默认读不到凭据；一次授权只在首个会话有效 | 脱离沙箱的重试要重新获批；deny 规则下探到 MCP 工具的单个参数；已保存的审批不能复用 | 延续，并继续收紧 |
| 人在回路中的角色 | 没有成为主题 | 两份自报数据：约 14% 的测试者发现被植入的危险命令，auto mode 拦下 89%；研究者对最重要决策的识别正确率为 51% | 新出现 |
| 长时间运行 | persistent mode；压缩改为结构化检查点；调用上限的默认值分化 | 空闲压缩默认开启；对运行中的 agent 改向；错峰调度；预算成为显式设置 | 延续，重心转到无人值守 |
| 上下文预算 | OpenClaw、Crush、Hermes 改变压缩方式 | mini-swe-agent 默认在窗口占用 90% 时压缩；OpenCode 对齐官方阈值；并发子代理默认上限从 20 到 64 | 延续 |
| 成本由谁决定 | 多模型按轮分配（Copilot Fusion 正式可用） | 代码图谱取代文件搜索；能耗按 token 估算；Devin 公开模型分流的对照结果 | 延续，证据增多 |
| Computer use | 三家海外厂商没有发布新的模型或分数，变化在委托入口 | Skydive 用视频流取代截图循环，自报每任务约 2 分钟；新 Gemini agent 免费开放 | 从入口转向速度 |
| Agent 的运行环境 | 没有成为主题 | 硬件隔离虚拟机、每任务独立浏览器、目标机与 agent 沙箱分离 | 新出现 |
| MCP | 新开两份协议草案；git 服务器不再防御恶意仓库 | 没有新草案；两套官方 SDK 公开扩展点与中间件；参考服务器与 Inspector 修 3 条安全公告 | 从协议转向实现 |
| 供应链 | 参考实现的公告；页面与扩展中的隐藏指令 | fork PR 让 9 个开源项目执行攻击者代码，Gemini CLI 的 API key 外泄；渗透测试 agent 被用于攻击 | 延续，转向 Agent 仓库自身 |
| 评测口径 | OSWorld 修改成功率的分母 | Harvey 改用律师偏好校准评分；METR 指出裁判宽严因模型而异；OSWorld 合并约 20 个评测器修复 | 延续 |
| 框架 | Dify 结束三周静默；LangChain、CrewAI 加入工具检索 | Google ADK 四语言同步加固，Java 2.0 引入图工作流；Hermes 两天 564 个 PR | 重心转移 |

### 8.2 周环比

三列素材（延续 / 新出现 / 消失或降温）见 `wow.md`。要点：延续的是「少写指令、多设边界」「沙箱外执行不能静默继承」「OpenClaw 与 Hermes 为长时间运行补设施」「参考实现需要持续加固」；新出现的是「人盯不住的数据」「实时 computer use 产品化」「代码图谱 MCP」「Agent 仓库的 CI 成为攻击面」；降温的是 MCP 协议草案线、Copilot Fusion 的新发布、Cursor 的多人协作与跨 harness 迁移。

### 8.3 模块洞察

1. **方法论从「写什么给模型」转到「在模型周围放什么」。** 上期是主张，本期是手册，产品更新与手册逐条对应。这对读者的实际含义是：审计对象从 CLAUDE.md 扩大到设置文件、hook、CI 与运行环境。
2. **「同意」的载体在变细。** 从会话级的授权，到工具级的审批，再到绑定到参数、工具定义与来源的审批。驱动力是本周的研究数据：人逐条确认在长会话里不可靠。
3. **无人值守是本周多条产品线的共同目标。** OpenClaw、Hermes、OpenHands、AutoGPT、Microsoft Agent Framework、Codex、Claude Code 都在为「用户不在时怎么办」添加机制：空闲压缩、限额重试、错峰调度、预算、告警、并行线程。其中默认开启并且会产生费用的只有 OpenClaw 的空闲压缩。
4. **Agent 的运行环境本身成为产品的一部分。** Gemini agent 的隔离虚拟机、Sierra 的每任务独立浏览器、NOCA 的双机结构，都在回答凭据与产物放在哪里。
5. **Agent 的成本开始由 harness 的检索层决定。** SpannerCG 用外部图谱取代文件搜索，Copilot Fusion 用按轮分配模型，Devin 用分流对照选择模型。数字都未经独立核实，方向一致。
6. **攻击面转向 agent 的周边。** Agent 仓库的 CI、fork PR 的预览构建、agent 的配置文件，是本周三条供应链证据的共同位置。
7. **评测数字需要连同口径一起读。** 本周的几组数字来自不同的评分方式：律师偏好校准的模型、宽严不一的 LLM 裁判、与模型协同设计的 harness。写分数时应同时写明评分方式与 harness 版本。

### 8.4 正文图素材

- **图 1（时间线）**：窗内关键节点及其日期（北京时间）。Claude Code 2.1.347（12-15）；Gemini agent 与 Skydive（12-15）；claude.dev 最佳实践与 Claude Code 2.1.348 / 2.1.349（12-16）；Codex 0.178.0（12-16）；OpenCode 2.6.0 与 HubSpot 文章（12-17 / 12-16）；MCP TypeScript SDK 2.6.0、servers v2.9.0、Codex 0.179.0（12-18）；OpenAI oversight 研究、Gemini Helium（12-19 北京）；OpenClaw 2026.12.16、MCP Python SDK 2.4.0、SpannerCG（12-19 / 12-20）。
- **图 2（两组自报数据）**：Anthropic：发现被植入的危险命令的人类比例约 14%，auto mode 的拦截比例 89%（1,053 名测试者）；OpenAI：研究者对最重要决策的识别正确率 51%，随机基线 33%。
- 备选（未采用）：Copilot Fusion 能耗估算（471 Wh 对 800 Wh）；OpenClaw 各版本 PR 数（164、1,278、121、104、2,925、239）。
## 九、覆盖表

状态口径：有动态 / 无动态（附核验入口）/ 本次未取得（附已试入口 ≥ 2）。日期为北京时间。

| 组 | 对象 | 窗内状态 | 版本 / 事件 | 日期 | 证据级 / 入口 |
|---|---|---|---|---|---|
| A | Claude Code | 有动态 | 2.1.347 ~ 2.1.353 | 12-15 ~ 12-19 | A｜CHANGELOG、npm |
| A | OpenAI Codex CLI | 有动态 | 0.178.0 / 0.179.0 | 12-16 / 12-18 | A｜release 页、npm |
| A | Gemini CLI | 有动态 | v0.74.0 ~ v0.75.0-preview.1；仓库 API key 经 fork PR 外泄 | 12-16 ~ 12-19 | A｜版本；C｜安全事件 |
| A | Cursor / Grok Build | 无动态 | changelog 最新 12-07 | — | 核验：cursor.com/changelog |
| A | Devin / Windsurf | 有动态 | Devin Desktop v3.17.19 ~ v3.17.21；Neon 分流对照 | 12-14 ~ 12-17 | A / B |
| A | OpenCode | 有动态 | v2.6.0 ~ v2.6.7 | 12-17 ~ 12-20 | A |
| A | Aider | 无动态 | v0.86.2（2026-02-12） | — | 核验：releases.atom、PyPI |
| A | Cline | 有动态 | v4.1.29 / CLI 3.0.77 / Desktop 0.0.52 / SDK 0.2.3 | 12-17 | A |
| A | Roo Code | 无动态 | v3.54.0（2026-05-16） | — | 核验：releases.atom |
| A | Replit Agent | 有动态 | Code Reviewer、Network Policies 等 | 12-18 | A（条目）/ D（细节仅首段） |
| A | SWE-bench 仓库 | 无动态 | 最近提交 2026-09-02 | — | 核验：commits.atom |
| A | SWE-agent | 无动态 | v1.1.0（2025-05-23） | — | 核验：releases.atom |
| A | mini-swe-agent | 有动态 | v3.0.0 / v3.1.0 | 12-19 | A |
| A | Crush | 有动态 | v1.1.0 | 12-20 | A |
| A | Qwen Code | 有动态 | v0.30.5 ~ v0.30.8 | 12-17 ~ 12-20 | A |
| A | Goose | 有动态 | v1.64.0 | 12-18 | A |
| A | Kilo Code | 有动态 | v7.9.0 / v7.10.0 | 12-15 / 12-18 | A |
| A | Antigravity | 有动态 | v2.40.1 ~ v2.42.0；Gemini Helium 上线 | 12-14 ~ 12-18 | A |
| A | Kimi Code CLI | 无动态 | 1.52.0（2026-09-22） | — | 核验：releases.atom |
| A | Factory Droid | 无动态 | changelog 最新 12-12 | — | 核验：docs.factory.ai/changelog |
| A | Amp | 本次未取得 | — | — | 已试：ampcode.com/changelog 404；/manual 无日期；/release-notes 404 |
| A | Jules | 本次未取得 | — | — | 已试：jules.google.com/changelog、/docs/changelog 均为 JS 壳 |
| B | OpenClaw（必覆盖） | 有动态 | stable 2026.12.16、beta 2026.12.18-beta.2、extended-stable 2026.11.33 | 12-14 ~ 12-19 | A｜npm、CHANGELOG |
| B | Hermes Agent | 有动态 | v1.0.7 / v1.0.8 | 12-18 / 12-20 | A |
| B | LangGraph | 有动态 | 1.3.4 / 1.3.5；checkpoint 4.4.0 / 4.4.1 | 12-17 ~ 12-19 | A |
| B | LangChain | 有动态 | 1.7.0；core 1.9.5 | 12-15 | A |
| B | AutoGen | 无动态 | releases 最新 2025-07；主分支最近提交 2026-11-12 | — | 核验：releases.atom、commits.atom |
| B | CrewAI | 有动态 | 1.15.53 / 1.15.54 | 12-19 | A |
| B | Dify | 无动态（无新版本） | 最新 tag v1.21.0 | — | 核验：releases.atom |
| B | LlamaIndex 主仓 | 无动态 | 0.14.26（2026-11-13） | — | 核验：PyPI、releases.atom |
| B | LlamaIndex llama-agents-control-plane | 本次未取得 | — | — | 已试：releases.atom 404；PyPI 404；GitHub releases 页 404 |
| B | Google ADK（Python / Java / Go / JS） | 有动态 | Python 2.17.x / 1.40.0；Java 2.0.x；Go 2.11.0；JS 2.7.0 | 12-14 ~ 12-18 | A |
| B | OpenAI Agents SDK（Python / JS） | 有动态 | Python 0.28.0；JS 0.24.0；alpha.7 正文未读 | 12-15 ~ 12-19 | A（alpha.7 为 D） |
| B | browser-use | 无动态 | PyPI 1.0.12（12-09，窗外） | — | 核验：PyPI、releases.atom |
| B | OpenHands | 有动态 | v1.55.0 ~ v1.57.0 | 12-18 ~ 12-19 | A |
| B | AutoGPT Platform | 有动态 | v0.12.4 | 12-17 | A |
| B | MetaGPT | 无动态 | releases 最新 2024-03 | — | 核验：releases.atom |
| B | SuperAGI | 无动态 | releases 最新 2023-09 | — | 核验：releases.atom |
| B | Microsoft Agent Framework（名单外） | 有动态 | Python 1.28.0 / 1.29.0 | 12-16 / 12-18 | A（1.29.0 条目） |
| B | Pydantic AI（名单外） | 有动态 | v2.82.0 / v2.83.0 | 12-17 / 12-19 | A（2.83.0 条目） |
| B | Strands Agents（名单外，主控补核） | 有动态 | python v1.70.0；typescript v1.29.0；harness-cli v0.7.1 | 12-16 / 12-17 | A（条目） |
| B | smolagents（名单外） | 有动态（版本级） | v1.26.1 | 12-17 | A（条目） |
| B | Mastra（名单外） | 有动态（版本级） | 1.91.0，正文未读 | 12-18 | 版本级 |
| C | OpenAI Operator / ChatGPT Agent（含 Skydive、dots） | 有动态 | Skydive；Chat 与 Work 合并；dots 邮件与手表 | 12-14 ~ 12-18 | A / B |
| C | Anthropic Computer Use（文档） | 无动态 | toolset 仍为 computer_toolset_20260801 | — | 核验：platform.claude.com 文档 |
| C | Anthropic Model Hardware Standard | 有动态 | 与 Arm 扩展 | 12-16 | A |
| C | Project Mariner / Gemini agent / Gemini in Chrome | 有动态 | 新 Gemini agent；Gemini Helium；Live Duplex 1 | 12-15 ~ 12-19 | A / B |
| C | Perplexity Comet / Computer | 有动态（仅状态页） | 第三方连接器事故标记已解决 | 12-15 | A｜官网 403 |
| C | Manus | 无动态（博客） | 博客最新 12-08 | — | 核验：manus.im/blog；/updates 为 JS 壳 |
| C | Genspark | 无动态（博客） | 博客最新 12-07 | — | 核验：genspark.ai/blog |
| C | Kimi | 无动态（官方博客） | 研究博客最新 10-24 | — | 核验：kimi.com/blog、moonshot.cn/news |
| C | Qwen / open-computer-use | 有动态 | 0.33.0 / 0.33.1 | 12-14 / 12-17 | A |
| C | AutoGLM / 智谱 | 本次未取得（产品动态） | 仅 zcode-plugins 窗内提交 | — | 已试：zai-org/AutoGLM 404；z.ai/blog 404；飞书博客 JS 壳 |
| C | playwright-mcp | 有动态 | v0.0.88 | 12-18 | A |
| C | Stagehand | 有动态（仅 alpha） | 4.6.0-alpha 系列 8 版 | 12-17 ~ 12-19 | A |
| C | agent-browser | 有动态 | v0.45.1 | 12-15 | A |
| C | OpenCLI | 无动态 | 最新 v2.1.0（12-09） | — | 核验：releases.atom、commits.atom |
| C | NVIDIA NOCA（名单外） | 有动态 | 白皮书预览等提交 | 12-18 ~ 12-19 | A / D（成功率未披露） |
| D | Sierra | 有动态 | Browser Tasks | 12-15 | A / B |
| D | Glean | 本次未取得 | — | — | 已试：glean.co/blog、/news、rss.xml、/product/whats-new、/newsroom 均 JS 壳 |
| D | Harvey | 有动态 | Legal Agent Benchmark 2.0；Command Center 架构文 | 12-17 / 12-18 | A / B |
| D | ServiceNow | 本次未取得 | — | — | 已试：blogs-rss.xml 403；投资者新闻页空响应 |
| D | Salesforce Agentforce | 无动态（非重大） | 窗内只有客户案例与预测类文章 | 12-14 | 核验：salesforce.com/news |
| D | Microsoft Copilot Agents / Work IQ | 本次未取得 | — | — | 已试：Copilot 博客超时；/blog/feed/ 无 12 月日期；M365 博客最新 10-27 |
| D | 字节 Coze | 本次未取得 | — | — | 已试：coze.com/changelog、coze.cn 两个文档入口均 JS 壳 |
| D | MCP 规范仓库 | 有动态（文档与治理） | 规范仍为 2026-07-28；Swift SDK 升 Tier 1 | 12-16 ~ 12-19 | A |
| D | MCP servers | 有动态 | v2.9.0（2 条 GHSA） | 12-18 | A |
| D | MCP Inspector | 有动态 | 2.20.0（1 条 GHSA） | 12-18 | A |
| D | MCP Registry | 有动态（标题级） | v1.8.32 ~ v1.8.41 | 12-15 ~ 12-20 | A（版本）/ 标题级 |
| D | MCP TypeScript SDK | 有动态 | 2.6.0；1.32.3 | 12-18 | A |
| D | MCP Python SDK | 有动态 | 2.4.0 | 12-19 | A |
| D | Graphiti | 有动态 | 1.0.1 | 12-17 | A |
| D | mem0 | 无动态（无 release） | 最新 release v2.2.1（2026-09-26） | — | 核验：releases.atom、commits.atom |
| D | Letta | 无动态 | 最新 release 0.16.8（2026-05-15） | — | 核验：releases.atom、commits.atom |
| D | LangMem | 无动态（仅依赖提交） | 12-15 两次依赖升级提交 | — | 核验：commits.atom |
| D | Hindsight | 有动态（版本级） | hindsight-api 1.3.3 | 12-18 | A（版本）/ 内容未读 |
| D | E2B | 有动态 | 2.68.0 | 12-14 | A |
| D | Daytona | 无动态 | 最新 release v0.190.0（2026-06-26） | — | 核验：releases.atom |
| D | Cloudflare sandbox-sdk | 无动态 | 最新 1.0.3（2026-10-22） | — | 核验：npm |
| D | Anthropic sandbox-runtime | 有动态（版本级，主控补核） | 0.0.84 | 12-19 | 版本级｜npm |
| D | SWE-bench（基准） | 无动态 | 最新 release v5.0.1（2026-08-18） | — | 核验：releases.atom、commits.atom |
| D | OSWorld | 有动态（无 release） | 合并约 20 个评测器修复 | 12-19 ~ 12-20 | A（标题级） |
| D | WebArena | 无动态 | 提交流最新 2025-09-02 | — | 核验：releases.atom、commits.atom |
| D | τ-bench | 无动态 | 提交流最新 2026-03-18 | — | 核验：commits.atom |
| D | GAIA | 本次未取得 | — | — | 已试：两个入口返回空 |
| D | METR | 有动态 | reward hacking 研究；Hawk 平台；可监控性研究 | 12-15 ~ 12-20 | A / B |
| D | UK AISI | 本次未取得 | — | — | 已试：aisi.gov.uk/news 404 壳；rss.xml 404 |
| D | OWASP Agentic / GenAI Top 10 | 无动态 | 提交流最新 2026-08-06 | — | 核验：commits.atom |
| D | arXiv agent 安全论文 | 有动态 | 2612.26127、2612.28020、2612.23098 等 | 12-14 ~ 12-17 | B（摘要） |
| D | Nubank MCP（名单外） | 有动态 | 面向 AI 的 MCP server 说明页（无日期） | 12-15（HN） | A / 日期 D |
| D | HubSpot Engineering（名单外） | 有动态 | 八层能力安全模型 | 12-16 | C |
| D | Beaker（名单外） | 有动态 | harness 优化与欺骗策略实验 | 12-15 | C |
| 主控 | SpannerCG（名单外） | 有动态 | 开源代码图谱索引器与 MCP 工具 | 12-19 / 12-20 | A / B |
| 主控 | GitHub Copilot Fusion 分析文章（名单外） | 有动态 | 能耗估算（12-15）；FAQ（12-17） | 12-15 / 12-17 | B / A |
| 主控 | SafeDep 供应链披露（名单外） | 有动态 | fork PR 窃取 CI 密钥（12-19）；ARTEX（12-16） | 12-16 / 12-19 | C |
| 主控 | OpenAI oversight 研究（名单外） | 有动态 | 《Staying in the loop》 | 12-18 | B |
| 主控 | claude.dev 最佳实践文章（名单外） | 有动态 | 《Rethinking Claude Code best practices》 | 12-16 | A / B |
| 主控 | Cognition Neon 分流对照（名单外） | 有动态 | Devin 的模型路由对照 | 12-17 | B |
| 主控 | Intellect-4 Terminal-Bench 2.1（名单外） | 有动态（分数级） | 81.0（厂商自报） | 12-19 | B |
| 主控 | JetBrains Junie Local（名单外） | 有动态（一行级） | Qwen4-35B-A3B 本地运行 | 12-19 | B |

合计 100 行：有动态 62 / 无动态 28 / 本次未取得 10。未取得率 10%。

未取得项的已试入口汇总：Amp、Jules、llama-agents-control-plane、AutoGLM 产品动态、Glean、ServiceNow、Microsoft Copilot Agents、字节 Coze、GAIA、UK AISI，共 10 个对象，均已试 2 个及以上入口。

## 十、审计

### 10.1 拟采用的 TOP5 与出处

| # | 主张 | 窗内日期 | 出处与证据级 |
|---|---|---|---|
| 1 | Claude Code 官方把最佳实践从提示词改写为配置，同周七个版本与文章对应 | 12-15 ~ 12-19（文章 12-16） | claude.dev 文章（内容 A、数字 B）；CHANGELOG 2.1.347 ~ 2.1.353（A） |
| 2 | OpenClaw 空闲压缩默认开启，可对运行中的编码 agent 改向，审批不能被 agent 自行放宽 | 12-15 ~ 12-19 | CHANGELOG 2026.12.12 / 12.14 / 12.15（A）；npm（A） |
| 3 | Skydive 用桌面视频流取代截图循环，新 Gemini agent 免费开放 | 12-15（北京）；12-18 追加 Windows | OpenAI、Google 官方博文（发布 A，性能 B） |
| 4 | MCP 两套官方 SDK 公开扩展点与中间件，参考服务器与 Inspector 修 3 条安全公告；同一周 Gemini CLI 的 API key 经 fork PR 外泄 | 12-18 ~ 12-19 | python-sdk、typescript-sdk、servers、inspector 的 release 正文（A）；SafeDep（C） |
| 5 | Agent 的成本开始由 harness 决定：代码图谱、按轮选模、预算设置 | 12-15 ~ 12-20 | SpannerCG 博文（A / B）；GitHub 能耗估算（B）；各 release（A） |

### 10.2 日期核验

- 窗外背景，不计入本周：AI Hulud（12-10）、Lupovis Vite 后门（12-13）、Perplexity《Browser in the Agent API》（12-10）、Anthropic 捐赠 Agent Skills（10-22）、Gemini in Chrome skills 更新（12-10）、browser-use 1.0.12（北京 12-09）、OpenCLI v2.1.0（12-09）、HarnessKG（arXiv 12-11）、Qwen Code 0.30.9 与 Devin CLI 3000.17.27（12-21）、OpenClaw 2026.12.16 的 GitHub Release 页面更新时间（北京 12-21 06:13；npm 发布时间在窗内，按窗内处理）。
- 窗尾条目：Crush v1.1.0（12-20 22:32）、OpenCode v2.6.7（12-20 23:57）、Hermes v1.0.8（12-20 16:07）、MCP Registry v1.8.41（12-20 02:04），原始时间戳均落在窗口内。
- 发布时间以北京时间的凌晨为多：Skydive（12-15 02:00）、Gemini agent（12-15 01:00）、Gemini Helium 博文（12-19 00:00）。

### 10.3 排除与限述

- **未写入机制的内容**：OpenAI Agents SDK v1.0.0-alpha.7、Gemini CLI v0.74.1 所 cherry-pick 的提交、Mastra 1.91.0、Hindsight 1.3.3、Anthropic sandbox-runtime 0.0.84 的变更内容均未读到，只记版本。MCP Registry 的一组版本只读到标题。
- **只有单一来源的内容**：SafeDep 的两份供应链披露（C）；HubSpot 与 Beaker 的工程博客（C，属具名作者的工程讨论）。读者稿引用时须注明来源。
- **厂商自报的数字**：Skydive 的速度与 OSWorld 用时、Gemini Helium 的各项分数、SpannerCG 的节省比例、Copilot Fusion 的能耗与成功率、Devin 的分流对照、Intellect-4 的 Terminal-Bench 分数、Harvey 的「不足 25%」。读者稿中紧邻数字注明「厂商自报」或「据某公司」。
- **只读到摘要的研究**：arXiv 2612.26127、2612.28020、2612.23098。
- **未读原帖的社区信号**：三条高分 HN 帖子只使用标题与分值。
- **未取得的官方回应**：Gemini CLI 对 API key 外泄的回应；GitLab 相关事项上期已记，本周无新增。

### 10.4 深度与综合检查（§5.4）

- 覆盖表 100 行，有动态 62 / 无动态 28 / 本次未取得 10；OpenClaw 有终态。
- 四组 `discovery.md` 齐备；名单外纳入深写 14 条（SpannerCG、SafeDep 供应链、Devin 分流对照、Intellect-4、Junie Local、Microsoft Agent Framework、Pydantic AI、Strands Agents、NVIDIA NOCA、Harvey LAB 2.0、METR、arXiv 三篇、HubSpot、Beaker 等）。
- 三问抽查：主控复核了 Claude Code CHANGELOG（2.1.347 / 348 / 349 / 352 / 353）、Codex 0.178.0 / 0.179.0、OpenClaw 2026.12.12 / 12.14 / 12.15、OpenCode 2.6.0、MCP Python SDK 2.4.0 的原句，以及主控补充线索中的 10 篇文章。
- 综合层：对比表 12 行（§8.1），周环比三列（`wow.md`），模块洞察 7 条（§8.3）。
