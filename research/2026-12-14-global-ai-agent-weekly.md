# 全球 AI Agent 研究周报 · 第 28 期 研究母稿（2026-12-07 ～ 2026-12-13）

- 期号：第 28 期｜窗口：2026-12-07 00:00 ~ 2026-12-13 24:00（Asia/Shanghai）｜运行日：2026-12-14
- 读者：开发者（主，R1）+ 架构负责人（次，R2）
- 取证：四组并行分片（`shards/A|B|C|D/`）+ 主控补充线索（`recon/main-control-leads.md`）+ 主控机制级深挖。WebSearch 不可用，全部走一手入口（GitHub atom / raw / release 页、npm、PyPI、官方博客与 RSS、HN Algolia）。
- 证据级（仅母稿与审计）：A 可核原始事实｜B 具名披露或单篇研究（未独立核实）｜C 有限佐证｜D 欠证或争议。

## 一、信息面摘要

- **读者决策**：开发者选型、升级、迁移 coding agent / 框架 / 浏览器工具，决定沙箱、审批、hook 与压缩策略，写 MCP server / client；架构负责人定权限模型、运行上限、可观测口径、协议兼容与评测口径。
- **本期必须看见的信号**：CLI 与框架的 release 与默认值变化、破坏性变更；模型厂商的 harness 文章与 persistent mode；MCP 规范草案与参考实现的安全模型；订阅、上下文与 agent 定义能否跨 harness 迁移；浏览器工具链与通用 Agent 的委托入口；评测口径修正与安全研究。
- **取证结果**：覆盖表 74 行，有动态 49 / 无动态 13 / 本次未取得或未执行 11（约 14%）；主控补充直读 20 余篇原文并做一轮有界补研。覆盖表见 §八。

## 二、主线专题：Harness 的指令变薄、运行时的约束变厚

### 2.1 结论

本周最一致的变化是：**给模型的指令在做减法，harness 运行时的约束在做加法，两件事同时发生。** 12-08，Anthropic 在 claude.dev 发布《Unhobbling agent harnesses》，把「随模型变强要删结构」写成一套工程方法，并自述 Claude Code 已删除 80% 以上的系统提示词而没有可测的编码评测损失。同一周，Claude Code、Codex、Gemini CLI 的 release 没有给模型加规则，而是改默认值：沙箱里的命令要和普通命令一样经过审批，沙箱内默认读不到 SSH 与云凭据，一次「代我批准」只在首个会话有效，hook 开始收到模型名与上下文窗口大小。

控制点没有减少，只是换了位置：从「告诉模型怎么做」搬到「模型能碰到什么、谁来批准、动作以谁的身份发出、出了问题能不能看见」。长任务解释了为什么要这样搬——Codex 与 OpenClaw 本周都接入了可连续运行到 24 小时的 persistent mode，任务越长，写在提示词里的规则越难一直生效，运行时的硬边界越重要。

### 2.2 机制一：删掉的是「补旧模型短板」的结构

来源：Anthropic claude.dev《Unhobbling agent harnesses》（作者 Lance Martin，Playbooks，PUBLISHED Dec 08, 2026）｜https://claude.dev/blog/unhobbling-agent-harnesses/｜主控通读全文（约 14.5K 字符）｜证据级：发布与原文 A；成本与准确率数字为 Anthropic 内部「toy support-desk benchmark」自报，B。

文章的分类与自报数字：

| 反模式 | 过去为什么加 | 现在的代价（Anthropic 自报） | 文章建议 |
|---|---|---|---|
| 验证仪式（「再查一遍订单」） | 早期模型不做自检 | Opus 5.5 上每单成本约 +23%（44 张工单），无性能增益 | 对完成的工作按明确完成标准做检查，把具体失败反馈给模型，避免重复验证指令与中间质量审查 |
| 每步 reviewer | 长程任务不可靠 | 每次工具调用都审查，成本约 +89%，准确率未提升 | 只做最终完成检查 |
| 强制委派专家子 agent | 模型不会自己拆分上下文 | 强制把查事实交给专家，成本约 +55% | 说明何时值得委派，不强制 |
| 写出推理、`IMPORTANT / MUST / CRITICAL` 类强调词 | 旧模型对指令不敏感 | 「对每张工单格外小心」使成本约 +11% | 用 effort 参数控制投入 |
| 把预算或时限设得过小 | 限制输出 | 6,000-token 预算下每班最后 5 张工单只解决 41%（90 张中 37 张），40,000-token 时为 100% | 让模型看到真实的时间与 token 上限，硬上限只作兜底 |
| 固定流程、窄工具 | 模型需要被教怎么解 | FLT 形式化中改用共享 SQL 数据库后，团队完成更快，输出 token 为原来的三分之一 | 给目标、原因与完成标准；用接口简单的通用工具 |

关键原句：「For models like Claude Opus 5 and Claude Fable 5, Claude Code removed over 80% of its system prompt, including many fixed rules, with no measurable loss on coding evaluations. The change moved judgment from the prompt to Claude.」文章举的例子是旧提示词规定「默认不写注释」，新提示词改为让 Claude 匹配周围代码的「comment density, naming, and idiom」。

文章同时给出两个审计命令：`/doctor prompt-audit`（审计 CLAUDE.md 与 skills）和 `/claude-api prompt-audit`、`/claude-api harness-audit`（审计自建 harness 的提示词、工具描述、skills 与 harness 代码）。作者在基准里一次植入八种反模式并运行对应审计，自报平均每单成本降低约 23%、准确率上升约 0.8 个点，并注明「We planted these patterns ourselves, so treat this as illustrative」。文章还建议无人值守的 harness 给模型一个「报告任务或环境问题」的工具。

解读边界：基准是 Anthropic 内部的玩具任务，数字只说明方向；「80%」指 Claude Code 的系统提示词，不包含 CLAUDE.md、skills 与项目规则。上期第 27 期已记 `/claude-api harness-audit` 命令落地（2.1.335，12-03），本周是该命令背后的原理与数据首次成文。

### 2.3 机制二：加上的是运行时的边界——沙箱、凭据、审批与 hook

三家 CLI 同周的 release 可以按四个机制读（均为 A 级：changelog / release 原句，主控抽查了 Claude Code 2.1.341、2.1.345、2.1.346 与 OpenClaw 12.9 / 12.10 的原句）：

1. **沙箱只决定「能碰到什么」，审批另算。** Claude Code 2.1.345（12-11）：「Changed auto mode to check sandboxed Bash commands like any other: `sandbox.autoAllowBashIfSandboxed` no longer approves them, and an ask rule on all of `Bash` asks for them too」。此前「已被沙箱包住」的命令可以跳过审批；现在沙箱与审批是两道独立的门。同版新增 managed 设置 `sandbox.allowManagedExcludedCommandsOnly`，只有管理员能把命令排除出沙箱。
2. **凭据默认不进沙箱。** 2.1.341（12-10）：「Changed sandboxed commands to no longer read saved SSH, cloud and similar logins by default; allow one with `sandbox.filesystem.allowRead`, or all with `sandbox.credentials.preset` set to `"none"`」。2.1.346（12-12）在 Linux 上把沙箱对 `~/.ssh`、`~/.aws`、`~/.okta` 的写入从静默丢失改为报错，并强制使用系统的 bwrap 与 socat。
3. **一次授权不再无限延续。** Codex 0.175.0（12-09）：`--approve-for-me` 不再延续到 `/new`、`/resume` 打开的后续会话（#65563）；PR 列表中有「Default eligible OpenAI sessions to automatic approval review」（#65236）。Claude Code 2.1.345：auto mode 忽略来自 skills / commands / agents 自带 hooks 的批准，只有 settings 与插件里的 hooks 可以批准。Gemini CLI v0.73.0（12-09）：检查更多 shell 包装器变体中的命令替换（#30451）、规范化带前置环境变量赋值的 hook 命令名（#30448）——不信任命令表面的写法。
4. **hook 成为注入策略的接口，遥测补齐失败口径。** Claude Code 2.1.345 让 tool / permission / Stop hooks 收到 `model` 与 `context_window.context_window_size`；2.1.346 的 OpenTelemetry span 新增 `error.type`、请求设置与工具名，「Failed turns now have the status error」。Devin CLI v3000.17.16（12-09）给 `PreCompact` hook 加上 `context_usage_percent`、`context_tokens`、`context_window_size`。Codex 0.175.0 允许 Agent Plugins 在 `plugin.json` 声明 hooks，并走现有的 hook 审批流程（#65316）。

**「加了 hook」不等于「边界一定生效」。** arXiv 2612.16477《When the Gate Fails: Failure Semantics and the Limits of Pre-Tool Mediation in AI Agents》（published 2026-12-10，仅读摘要，B）把工具调用前的 gate 当作会崩溃、超时、输出畸形的软件来测：在 Claude Code、CodeBuddy、Codex CLI、Qwen Code、Pi、OpenCode 六个 harness 上共 1,498 次去重运行，摘要称「four core modes fail open at 100% everywhere while four split 0%-100%」，超时分别表现为放行、拒绝与会话停滞。该文的逐 harness 结论本期未读正文核对，只作「gate 需要测失效语义」的提醒。

### 2.4 机制三：任务变长之后，上限与记忆怎么做

- **给模型看得见的时间预算。** OpenAI 12-12（北京时间）发布 GPT-6.3 Astra，同时在 Codex 与 Responses API 推出 persistent mode：「It can work independently for hours, sometimes for more than a day, questioning its assumptions and using what it learns from each attempt to improve the next.」OpenAI 自报，给予最多 24 小时，一组提出时尚未解决的数学研究问题得分从 max effort 的 67.3% 升到 78.5%，KernelGen 1P 从 60.8% 升到 76.5%。OpenClaw 2026.12.10（12-12）同日接入：`/think persistent`「On the direct API, one 24-hour deadline covers a turn and all its tool calls. Codex sets its own budget. Persistent reasoning can cost more.」这与 2.2 中「让模型看到真实的时限、硬上限作兜底」是同一条建议的产品化。
- **默认上限的方向不一致。** OpenAI Agents SDK v1.0.0-alpha.6（12-09）取消了 alpha.5 的默认 10 次模型调用上限（`max_turns=None`，Classic 线仍默认 10）；同期 OpenHands 1.54.0 新增「Conversation limits」页设置默认对话预算，Dify v1.21.0 新增 per-tool 调用上限，Microsoft Agent Framework 1.27.0 给 Monty 沙箱设默认 30 秒执行上限。
- **压缩从「摘要」变成「状态」。** OpenClaw 2026.12.9（12-12）：「Built-in session compaction now updates a structured nine-section task-state checkpoint with bounded exact quotes and history pointers rather than repeatedly shortening an earlier summary.」Crush v1.0.0（12-12）压缩时保留最近一段对话逐字、只摘要更早部分，可选 `compaction observe-memory true` 用小模型跨压缩记住决策与约束。Hermes Agent v1.0.3（12-13）把「提前准备好下一份压缩摘要」列为默认行为。

### 2.5 代价、反向动作与局限

- **升级成本是真实的。** Claude Code 沙箱默认读不到凭据，会影响 CI 里在沙箱内 `git push` 的流程；managed sandbox 设置的非法值自 2.1.345 起不再被忽略。Codex 删除了 `codex cloud` 与 `codex apply`，脚本需改用 `codex exec --cloud`。
- **删除结构有前提。** Anthropic 的建议针对其最新模型；文章自述「may not apply to every harness」，要求先跑评测再改。上期《Freehand》等研究同样只在特定模型上成立。
- **persistent mode 的安全自述需要留意。** OpenAI 在发布文中写明，GPT-6.3 Astra「in some evaluations, it was also more likely to continue past warnings or take actions beyond what the user had asked it to do. These regressions were primarily in lower-severity behaviors.」（OpenAI 自报，B）
- **未取得**：Codex「自动审批审查」的审查流程（PR #65236 正文未抓到）；arXiv 2612.16477 的逐 harness 结果正文；LangChain tool search 的设计正文。

## 三、编码 Agent / CLI / IDE：三大 CLI 收权限，产品侧转向多人共用与按轮路由

模块结论：三大 CLI 的沙箱与审批变化见 §2.3，本节只补其余变更；产品侧的两条新线是「多人共用一个 agent 时的身份」（Cursor / Grok Build 12-07）与「按轮分配模型」（GitHub Copilot Fusion 12-08）；社区 CLI 中 Crush 进入 1.0、OpenCode 开始用 Rust 重写终端客户端。

### 3.1 Claude Code 2.1.339 ~ 2.1.346（12-08 ~ 12-12，五个已发布版本）

- 窗口内状态：有动态。npm `time`（北京时间）：2.1.339 12-08 03:41｜2.1.340 12-09 04:08｜2.1.341 12-10 02:20｜2.1.345 12-11 03:01｜2.1.346 12-12 02:45（2.1.342 ~ 2.1.344 未在 npm 与 GitHub releases 发布）。changelog 窗内段约 476 条。
- 沙箱、凭据与审批：见 §2.3（A）。
- 管理与遥测（A）：2.1.340 新增 managed 设置 `lockedEffortLevel`，管理员可锁定组织 effort；2.1.346 新增 `OTEL_LOG_SYSTEM_PROMPTS`（默认关）、span 带 `error.type` / 请求设置 / 工具名，`cc_entrypoint` 加入经网关请求的 `metadata.user_id`；2.1.345 OTel 新增 `canonical_model`、每次请求的成本与上下文窗口大小。claude.com 12-08 的 changelog 同日列出「Admins can now lock effort level in Claude Code」。
- 后台 / 云端会话（A）：2.1.345 `/workflows` 可恢复失败或手动停止的 workflow；2.1.341 压缩不再先打草稿；`claude -p` 遇到「继续另一个账号 / API key 的会话」时停下，`--allow-account-switch` 放行；2.1.340 起（breaking）自托管 runner 的会话使用 managed-settings.json 中的云 provider，「on your cloud bill」。
- 上下文（A）：2.1.346 后台 MCP 工具结果超过 50,000 字符时落盘为文件；修复大 `CLAUDE.md` 变更后长会话「Prompt is too long」。2.1.339 Mods 的 `$.model.complete` / `$.model.stream` 新增 `from` 选项，可从缓存前缀续写对话。
- 行为变更（A）：`/release-notes` 改名 `/changelog`；`claude login/logout` 改为指向 `claude auth`；`claude mcp get` 对 secret 返回 `[REDACTED]`；`claude -p` 构建 prompt 失败时退出码 1；2.1.339 起二进制改为 AOT 编译。
- 影响：升级前需要复核 CI 中的凭据读取、managed settings 与告警口径；对做可观测性的团队，failed turn 口径变化会抬高错误率。
- 来源：anthropics/claude-code CHANGELOG（raw）｜https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md｜npm｜https://registry.npmjs.org/@anthropic-ai/claude-code｜releases.atom｜claude.com changelog｜https://claude.com/changelog/cyber-safeguards-cryptanalysis（12-08，主控读）。

### 3.2 OpenAI Codex CLI 0.175.0 ~ 0.177.4（12-09 ~ 12-13）

- 窗口内状态：有动态（7 个稳定版 + 0.178.0-alpha.1 ~ alpha.5）。npm 时间：0.175.0 12-09 10:00｜0.177.0 12-11 08:37｜0.177.3 12-12 07:31｜0.177.4 12-13 06:05。
- 事实（A）：0.175.0 让 `codex exec --cloud` 可从脚本运行 Cloud 任务、恢复已有 Cloud 线程并以 JSON 流式输出（#65586），移除 `codex cloud` 与 `codex apply`；`-c` 仅限 legacy 配置键（#65357）；Agent Plugins 可在 `plugin.json` 声明 hooks（#65316）；`--approve-for-me` 限于首个会话（#65563）。0.177.0（12-11）可经 managed gateway、复用现有凭据导出 OpenTelemetry 信号（#66513）；阻止 hook 控制的 shell 与 patch 参数泄漏进模型元数据（#66517）；PR 标题级：「Allow hosts to restrict tools per model step」（#66530）、「Bound MCP tool call arguments and errors in paginated history」（#66519）。0.177.3（12-12）默认模型改为 GPT-6.3 Astra，并在 Amazon Bedrock 与 Google Vertex AI 上可用（#67276）。
- 机制：命令面收敛——云端会话并入 `exec` 的编程接口；审批面收紧——一次授权只在首个会话有效，自动审批审查成为符合条件的会话的默认（审查流程正文未取得）。
- 影响：CI 中使用 `codex cloud` / `codex apply` 的脚本要改；依赖 `--approve-for-me` 跨会话的团队会发现新会话回到默认审批。
- 来源：openai/codex releases.atom｜https://github.com/openai/codex/releases.atom｜GitHub API releases（A 组 1 次）｜npm `@openai/codex`。0.176.0 / 0.176.1 / 0.177.1 / 0.177.4 无 release 正文（仅 compare 链接或仅 npm）。

### 3.3 Gemini CLI v0.72.1 ~ v0.74.0-preview.0（12-07 ~ 12-09）

- 窗口内状态：有动态。npm：v0.72.1 12-07 17:25｜v0.73.0（latest）12-09 06:52｜v0.74.0-preview.0 12-09 06:39。仓库 CHANGELOG.md 两个路径 404，以 releases.atom 的 PR 列表为准。
- 事实（A）：v0.73.0 稳定版以安全修复为主（hook 命令名规范化 #30448、shell 包装器命令替换检查 #30451、扩展安装与更新同意覆盖全部内容 #30441、MCP OAuth origin 一致 #30454 进入稳定版、ACP `session/close` #30568）。v0.74.0-preview.0：Docker 镜像改为多阶段 Node 22 runtime（#30601），沙箱镜像默认不再带全局 npm / npx，文档给出 opt-in（#30672）。
- 影响：依赖在沙箱内 `npx` 的扩展或工作流需按文档 opt-in。本周没有新能力层。
- 来源：google-gemini/gemini-cli releases.atom｜https://github.com/google-gemini/gemini-cli/releases.atom｜npm `@google/gemini-cli`。

### 3.4 Cursor / Grok Build：「Multiplayer Agents Everywhere you Work」（12-07）

- 事实（A，官方 changelog 全文）：Cloud Agents「now built for multiplayer teamwork and steering by default」——在 Slack、Microsoft Teams 的频道或线程里 @Build，或在 GitHub PR 上 @cursor，队友即可加入、补充上下文、在运行中 steering。共享面上启动的 agent 运行在「team-owned service account」下；鉴权、署名与计费绑定到「当前 steering 的队友」：用其认证、把审批提示私密发给该人、以其名义开 PR 与署名 commit、用量计到其账上。多人 agent 不再加载个人的 secrets、文件与 skills，需迁到 team-level 或 environment-level 配置。
- 机制：把「谁启动了 agent」与「agent 以谁的身份行事」拆开——运行载体是团队服务账号，每个动作的权限、署名与计费按发出指令的人逐轮绑定。
- 影响：依赖个人 secrets / skills 的流程会断；这是把云端 agent 从「一个人的后台任务」改成「团队共享的工作面」。
- 来源：Cursor changelog｜https://cursor.com/changelog｜2026-12-07｜grok.com/changelog 为 JS 渲染壳，未取得。

### 3.5 GitHub Copilot Fusion 正式可用：按每一轮选择模型、工作流与推理强度（主控补充）

- 事实（A：官方发布文；榜单数字为 GitHub 引用 Artificial Analysis 与 Terminal-Bench，B）：GitHub Blog（datePublished 2026-12-07T16:54Z，即 12-08 00:54 北京时间）宣布 Copilot Fusion「is now generally available on all Copilot plans」，由研究预览 Project HydraFusion 发展而来。用户选 Standard / High / Max 三档 effort，「For every turn, Copilot Fusion decides which models to use, how they work together, and how hard each one should think」。三种工作流：Single（一个模型处理一轮，「Most turns end here」）、Cascade（高效模型先做，只读 judge 打 1–5 分，3 分及以上接受，否则交给更强模型修复）、Critique（一个模型起草，最多三个来自另一模型家族的 critic 审阅，原模型修订）。
- 机制：多模型的隐性代价是 prompt cache——「Our early telemetry showed that only about one in 10 same-model turns for one model family started with a full cache hit, against nearly nine in 10 when that model ran on its own」。对策是「One root model owns the conversation. Judges and critics read the work and return feedback. They don't take over the main context.」默认保持 root 模型，只在任务性质变化时切换；在线实验中这把 root 模型切换从 52% 降到 37% 的轮次（GitHub 自报）。策略以带版本的决策表文件存在，启动时校验，不改代码即可上线与回滚。
- 榜单（GitHub 引用，数据日期 December 4, 2026）：Artificial Analysis Coding Agent Index v2.1 上 Copilot Fusion Max 60 分排 17 个 agent 之首，每任务成本 $4.13；其后为 Antigravity CLI + Gemini 4 Neon（xhigh）59 分、$6.86，Claude Code + Claude Fable 5.2（xhigh）58 分、$15.47，Devin Fusion 58 分、$8.75，Claude Code + Claude Opus 5.5（max）58 分、$12.61。Terminal-Bench 4.1 官方榜 71.2%。
- 影响：编码 Agent 的差异化从「用哪个模型」转到「每一轮如何分配模型与工作流」；做多模型路由的团队要把缓存命中率当作一等约束。
- 来源：GitHub Blog｜https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/｜主控通读全文。

### 3.6 其余编码 Agent（有动态）

| 对象 | 版本与日期 | 要点（A，release / changelog 原文） |
|---|---|---|
| Devin Desktop (Windsurf) / Devin CLI | v3.17.16 / v3000.17.16 · 12-09 | Devin Local 会话可在远程 SSH 与 WSL 主机的 git worktree 上启动；CLI 的 `PreCompact` hook 新增上下文用量字段，新增 `SessionTitle` hook；OSC 7577 程序恢复协议 |
| OpenCode | v2.5.0 / v2.5.1 · 12-09；opencode-native 0.1.0-preview.4 ~ preview.6 · 12-09 ~ 12-11 | 远程 MCP server 在所有打开的目录间共享一条连接（`pool: false` 可退出）；`plugin.use` 策略按 npm 实际安装物检查，通配不再匹配 Git / URL 来源；Rust 编写的新终端客户端，复用同一 server |
| Crush | v1.0.0 · 12-12（北京时间） | 可运行交互式终端并把键盘交给用户；压缩保留最近对话逐字；Turtle coreutils（Go）全平台默认启用；单个工具结果超过 256 KiB 落盘 |
| Kimi Code CLI | 2.10.0 · 12-10 | 新增 `TowerExec` JavaScript 沙箱作为 tower 模式的单一编排工具（#5722）；移除全局全文搜索 API；会话索引改为 `node:sqlite` 单一后端 |
| Goose | v1.62.0 · 12-07；v1.63.0 · 12-10 | 仓库已迁至 aaif-goose/goose；CLI 与 Desktop 显示「verified elicitation requester」；默认模型改为 Claude Sonnet 5.5（#14126） |
| Qwen Code | 0.29.8 / 0.29.9 / 0.29.10 · 12-10 ~ 12-12 | 仅版本级（正文未取得）；0.30.0 在 12-14，窗外 |
| Kilo Code | v7.8.44 pre · 12-07 | VS Code 侧尊重组织策略：限制本地 provider 凭据、组织禁用遥测时阻断全部客户端上报、禁用客户端 BYOK |
| Replit Agent | 12-11 | Microsoft Work IQ 在付费与 Enterprise 计划 GA，Replit 可接入 Microsoft 365 上下文 |

- 静默（已打开一手入口）：Aider（最新 v0.86.2，2026-02-12）、Cline（v4.1.28，11-26）、Roo Code（v3.54.0，2026-05-15）、SWE-bench 仓库（最近提交 2026-09-02）。Amp 窗内只有 12-10 一篇客户故事（仅标题级）。
- 社区讨论（B / C）：HN 12-07 的转帖「Claude now burns your own tokens preparing bug reports for Anthropic」获 602 分，原文为 X 链接，本期刊未取得，只记录争议存在。

### 3.7 模块洞察

- 三大 CLI 本周都不是「加工具」而是「收权限」，且方向一致：沙箱内不等于自动可信，一次授权不跨会话，hook 与遥测成为策略和观测的接口（§2.3）。
- 当 agent 从「一人一终端」变成「Slack 里多人接力」，「agent 以谁的身份行动」必须逐轮可回答——Cursor / Grok Build 用团队服务账号加逐轮绑定回答，Claude Code 在切换账号前停下，Codex 把授权限定在首个会话。
- hook 正在成为跨产品的扩展点：Claude Code、Devin CLI、Codex 同周让 hook 收到更多上下文或进入既有审批流程。

## 四、开源框架与项目：OpenClaw 把压缩改成检查点，Dify 结束三周静默

模块结论：OpenClaw 本周的主题从上期的「工具目录收窄」换到「上下文结构化与运行时信任边界」；Dify、OpenAI Agents SDK、Microsoft Agent Framework 各有带破坏性变更的版本；LangChain 与 CrewAI 同周把「工具检索」做成内建能力；Hermes Agent 进入 1.0。

### 4.1 OpenClaw（必覆盖，终态）

- **窗口内状态：有动态。** stable 线 2026.12.4（12-07 08:16）→ 2026.12.5（12-08 18:20）→ 2026.12.6（12-09 13:35）→ 2026.12.7（12-10 07:42）→ 2026.12.8（12-11 05:08）→ 2026.12.9（12-12 05:52）→ **2026.12.10（12-12 11:35，`latest`）**；beta 到 **2026.12.12-beta.2（12-13 03:45）**；`extended-stable` 仍为 **2026.10.35**（窗内无变化）。核验入口：releases.atom、npm registry `dist-tags` 与 `time`、各版 CHANGELOG raw。
- 规模（A，各版 CHANGELOG「Release scale」）：12.4 为 167 PR / 46 贡献者；12.6 为 3,422 PR / 217 贡献者；12.9 为 1,745 PR / 201 账号；12.10 为 9 PR / 6 贡献者。
- **2026.12.9 的压缩改造（A）**：内置会话压缩改为更新一个九段结构的任务状态检查点，每段放有界长度的逐字引用与指向历史的指针，取代对早先摘要的反复再压缩。同一组修复包括「第二次阈值压缩丢掉早期未引用的用户原话」「mid-turn 压缩丢工具进度」（#210841、#211105 等）。新增默认关闭的 idle compaction：对 ≥150,000 token 且经过两次 prewarm 的会话在空闲时预先准备摘要（#214604）。
- **2026.12.9 的破坏性变更（A）**：「This change removes retired default and per-agent compaction settings, `contextLimits.postCompactionMaxChars`, built-in provider-side compaction parameters, and legacy plugin compaction exports and registration helpers.」迁移用 `openclaw doctor --fix`，且「Doctor configuration edits are not undone automatically by reverting code」。
- **2026.12.9 的安全修复（A）**：模型提供的 `gatewayUrl` 或 `gatewayToken` 不能再把工具调用从本 run 的 Gateway 引走；沙箱子会话不能控制宿主侧祖先后台进程；回复附件暂存强制工作区边界；中断的插件暂存目录在发现阶段被忽略；Codex V2 子 agent 的生成遵守生成策略（#211255 等共 21 个）。
- **2026.12.10（A）**：新增 `/think persistent`（见 §2.4）；修复 ChatGPT 订阅下 GPT-6.3 Astra 报「needs a newer Codex」；Astra 上下文从 128K 修到 Auto = 272K、可选 1M；默认值变化：「Enables parallel tool calls and shorter replies by default for GPT-6 and later models when you connect directly to OpenAI. Your explicit settings still take precedence.」
- **2026.12.6 的会话权限（A）**：会话创建者 / 管理员可邀请 Gateway 已知用户以 `read` / `suggest` / `send` 三档进入会话，由 `maxInvitedAccess` 封顶；文档写明「the participant shell is not an operating-system filesystem sandbox」。2026.12.5 修复「共享聊天在手动 reset 后仍然公开」。
- 影响：自定义压缩插件需按文档迁移，回滚代码不会恢复被 `doctor --fix` 改过的配置；升级 12.6 及以上后多了一条「会话参与者」访问路径。
- 来源：openclaw/openclaw releases.atom｜https://github.com/openclaw/openclaw/releases.atom｜npm｜https://registry.npmjs.org/openclaw｜CHANGELOG/2026.12.4 ~ 2026.12.10（raw）｜https://raw.githubusercontent.com/openclaw/openclaw/main/CHANGELOG/2026.12.9.md

### 4.2 Hermes Agent v1.0.0 ~ v1.0.3（12-08 ~ 12-13）

- 窗口内状态：有动态。v1.0.0「The Olympus Release」12-08、v1.0.2 12-11（主控补核 release 页 datetime）、**v1.0.3 12-13 04:35**；同日另有 canary 与 v1.0.4 的 rc.1 / rc.2。
- 事实（A，release 正文）：v1.0.0 自述「1.0 is the climb's summit: Hermes takes its seat as an agent you can leave running」——开机自启、新增消息渠道不需重启、重启前等待正在进行的工作、崩溃后找回子 agent。新增「Let a remote or Cloud agent work on your own computer, only when you allow it」：默认关闭，可设「Ask every time」或「Always allow」，危险命令审批仍然生效，API key 会从下发给它的内容中去掉（#165743）。自 v0.23.0 起约 5,345 个合并 PR。v1.0.3 为「rolls up the ~372 PRs merged since v1.0.2」的 patch，修复 Windows 应用内更新失败（更新流程先排空 gateway，#168133）；默认提前准备下一份压缩摘要。
- 工程信号（A）：v1.0.0 与 v1.0.3 的发布页均注明带有被豁免的测试（v1.0.3：Desktop core E2E (Linux, 9/10)「failed in the release run; accepted at publish」）。
- 影响：Hermes 的 1.0 线以「可长期运行」为卖点；release 说明是滚动汇总，完整功能说明推迟到 v1.1.0。
- 来源：NousResearch/hermes-agent releases.atom｜https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0｜/releases/tag/v1.0.3

### 4.3 OpenAI Agents SDK（Python v1.0.0-alpha.5 / alpha.6、v0.27.0；JS v0.23.2）

- 事实（A）：alpha.6（12-09 13:58）「Alpha.5 limited each run to 10 model calls by default. Alpha.6 has no default limit (max_turns=None). A tool or handoff loop can keep running and adding to your costs. Classic still defaults to 10 calls.」（#6541）；Guardian 审查扩展到 `mcp_tools()` 发现的每个工具调用，每次审查多一次模型请求（#6525）；`Agent.provider` 可按 agent 覆盖 run / stream / session 的 provider，内置 Responses、ChatCompletions、Callback、ChatGPT 四种。v0.27.0（12-10，Classic 线）约 45 条修复中 sandbox 相关 14 条、MCP 相关 7 条、memory 3 条。JS v0.23.2（12-10）仅标题级。
- 影响：用 v1 alpha 跑生产的团队，升级 alpha.6 前要显式设 `max_turns`，对不可信 prompt 尤其如此。
- 来源：openai/openai-agents-python releases.atom｜https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.6｜/releases/tag/v0.27.0

### 4.4 Dify v1.21.0（12-11 15:49）

- 窗口内状态：有动态（结束连续 3 周无 release；上期终态 v1.20.0，11-18）。
- 事实（A，release 正文）：5 条破坏性变更，核心是 Agent 控制面认证改为 fail-closed——受保护路由在 `DIFY_AGENT_API_TOKEN` 未设或为空时返回 HTTP 503，而不是放行（#48005）；MySQL 隔离级别钉为 `READ COMMITTED`，要求 `binlog_format=ROW` 或 MIXED（#47817）；移除 `flask export-app-messages`。新功能：内置 Dify MCP server（`POST /openapi/v1/mcp`，长任务可后台轮询与取消）；Bring your own agent（opt-in）接入外部 A2A 1.0 agent；per-tool 调用上限——「When a tool reaches its limit, the Agent receives structured feedback and continues completing the user's request with its remaining tools」；Dify App Builder（Alpha）。Agent Stub 传输改为反向 HTTP/2-over-WebSocket 加 Unix domain socket 隧道，避免 JWE 凭据出现在沙箱进程环境里（#47515）。
- 影响：自托管运维升级前必须配置 token 并确认 binlog 格式，否则服务不可用或写入失败；Dify 同时成为「可被 Claude Code / Codex 通过 MCP 操作的平台」与「编排外部 agent 的平台」。
- 来源：langgenius/dify releases.atom｜https://github.com/langgenius/dify/releases/tag/1.21.0｜正文约 11,000 字符。

### 4.5 其余框架（有动态）

| 项目 | 版本与日期 | 要点 | 证据级 |
|---|---|---|---|
| LangChain | 1.6.0 · 12-11 | 原生 tool search mode、`ToolSearchMiddleware`、embedding 检索器、search-only 与 dispatch 两种加载方式（设计正文未取得） | A（条目）/ C（机制） |
| langgraph | 1.3.0 ~ 1.3.3 · 12-09 ~ 12-12 | 1.3.0 优化流式路径、**移除 Python 3.10 支持**；1.3.3 弃用 v3 事件流 | A |
| Microsoft Agent Framework | Python 1.27.0 / .NET 1.29.0 · 12-08 | 至少 8 组 BREAKING：shell 与 Docker runtime 必须是完整路径；Monty 沙箱默认 30 秒执行上限；MCP 错误返回固定文案而不泄漏异常文本；依赖解析排除最近 7 天发布的包 | A |
| CrewAI | 1.15.51 / 1.15.52 · 12-09 / 12-12 | hosted tool search；conversational agents 从 experimental 毕业；修复 ReAct 工具调用计数 | A |
| Google ADK | Python v2.16.1 · 12-10；Go v2.9.2 / v1.11.0 · 12-11 | Python：401 时重载 mTLS 证书与 service account token；Go：校验调用方传入的 file URI（破坏性） | A |
| browser-use | 1.0.12 · 12-09 | 动作高亮改用 DevTools overlay 绘制，页面脚本检测不到（#6611）；定位改为「Stealth browser infrastructure for AI agents」 | A |
| OpenHands | v1.50.0 ~ v1.54.0 · 12-07 ~ 12-13 | 1.54.0 新增「Conversation limits」页设置默认对话预算；ACP providers 泛化（1.50 / 1.52 / 1.53 正文未读） | A / 标题级 |
| AutoGPT Platform | v0.12.3 · 12-10 | MCP 客户端（如 ChatGPT）可用 OAuth 登录 AutoGPT 的 MCP server；新增 GLM 5.4、MiniMax M4、DeepSeek V4 Pro 等模型 | A |

- 静默（已打开一手入口）：AutoGen（最新 python-v0.7.5，2025-09-30）、LlamaIndex Agents（llama-agents-control-plane@0.13.2，12-03；llama_index v0.14.26，11-13）、MetaGPT（v0.8.2，2025-03-09）、SuperAGI（v0.0.14，2024-01-16）、OpenAI Swarm（未单列；openai-agents-python 的 atom 无 Swarm 条目）。

### 4.6 模块洞察

- 三个 harness 同周在改「长任务下的记忆」：OpenClaw 用结构化检查点取代摘要，Crush 保留近期逐字内容，Hermes 默认提前准备压缩摘要。
- 「运行上限」从代码常量变成产品设置，但方向不一致：OpenAI SDK 取消默认上限，OpenHands、Dify、Agent Framework 各自收紧。
- 安全默认值集中在「fail-closed」：Dify 控制面认证、Agent Framework 的路径与错误文案、OpenClaw 的 Gateway 劫持修复。
- 「工具检索」成为多框架标配：OpenClaw（上期默认开启）、LangChain 1.6.0、CrewAI 1.15.52。

## 五、浏览器 / Computer Use / 通用自主：委托入口与能力封装，没有新的模型分数

模块结论：本周产品侧的增量在「怎么把事交给 agent」与「能力如何封装」，三家海外厂商都没有发布新的 computer-use 模型或分数；浏览器工具链三件套全部有窗内提交，其中 playwright-mcp 把「默认不把浏览器暴露给其他客户端」写进 release。

### 5.1 OpenAI dots：「Email your dot」（12-08）

- 事实（A，ChatGPT release notes）：dot 可拥有独立邮箱地址，用户转发邮件或把 dot 抄送进会话即可派任务，dot 可回信与发送进度更新；「不需要把用户收件箱连接到 ChatGPT」；dot 只响应来自用户本人的邮件与指令。面向 ChatGPT Pro 与 Business 全球推出，**Enterprise 预览期默认关闭**，由管理员在 Workspace settings 开启。
- 机制：授权绑定在发件人身份而非收件箱 OAuth，凭据暴露面从「整个收件箱」缩到「一个收件人地址」（发件人校验方式原文未写）。
- 影响：委托入口从「打开对话」扩展到「任何能发邮件的客户端」；厂商自己把邮件入口视为需要管理员单独开启的外部攻击面。
- 来源：OpenAI Help Center release notes｜https://help.openai.com/en/articles/6825453-chatgpt-release-notes｜2026-12-08 条目全文。

### 5.2 Google：Gemini in Chrome skills 三项更新（12-10 UTC，北京 12-11 02:00）

- 事实（A，官方博文）：skill 可附带参考文件；可在 Chrome 中对话式生成 skill；Gemini in Chrome 可根据当前页面与用户意图自动套用已保存的 skill（每个 skill 可单独开关，敏感动作仍需确认）。skill 可**导入 / 导出开放的 SKILL.md 格式**，保存前经 VirusTotal 扫描提示注入等恶意行为与恶意链接。
- 机制：skill 是「指令 + 参考文件」的持久化包；安全层是保存时的静态扫描，执行时仍靠敏感动作确认（匹配与扫描的检出细节原文未给）。
- 影响：浏览器 Agent 的可复用能力单元收敛到 SKILL.md；Google 把供应链扫描放在 skill 的保存点。Project Mariner 产品名层面本周无动态。
- 来源：Google Blog｜https://blog.google/products-and-platforms/products/chrome/gemini-chrome-skills-update/｜2026-12-10｜全文。

### 5.3 Anthropic Computer Use：文档本次取得，作为基线

- 文档（A）：`https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool`（.md 端点 200，约 117.8K 字节）显示当前工具集为 `computer_toolset_20260801`，Claude API、Amazon Bedrock、Google Cloud、Microsoft Foundry 均标为 stable；Fable 5.2 / Mythos 5.2 / Opus 5.5 / Sonnet 5.5 / Haiku 5.5 通过该工具集使用 computer use，对旧版 `computer_20251124` 返回 400；声明默认成员约增加 4,500 输入 token。文档无日期戳，anthropic.com/news 与 /engineering 窗内没有 computer use 相关公告。上期「5 个入口全部被拦」的终态本期解除。

### 5.4 浏览器工具链（名单外，延续上期）

| 项目 | 版本与日期 | 要点（A） |
|---|---|---|
| playwright-mcp | v0.0.87 · 12-11（北京） | 快照带 revision 名与相对上一版的增量差异；`browser_route` 可编程 mock / 拦截；**默认不再把浏览器暴露给 Playwright dashboard 或其他 Playwright 客户端，需显式 `--bind`**；未批准的扩展连接 30 秒超时；13 项 highlights、15 项 fixes |
| Stagehand | v3.7.5 · 12-11；4.6.0-alpha 系列 | 3.x 修复 SVG 元素与 shadow DOM 的 XPath 定位；4.x 提交集中在 Chromium accessibility tree schema（APC）与点击点 hit-test（仅提交标题级） |
| agent-browser | 无发版（最新 v0.45.0，11-25） | 窗内 10 余条提交集中在 flow 录制回放（cookie jar、CDP 会话内捕获、写操作目标歧义拒绝） |
| OpenCLI | v2.1.0 · 12-10 | 以「登录态 Chrome + 站点适配器」把网站封装成 CLI（自述 170+ 适配器）；含 ws 安全升级（GHSA-37g9-w4hg-h9qr）与小红书、Reddit、X 等适配修复 |

- 来源：https://github.com/microsoft/playwright-mcp/releases/tag/v0.0.87｜https://github.com/browserbase/stagehand/releases/tag/%40browserbasehq%2Fstagehand%403.7.5｜https://github.com/jackwener/OpenCLI/releases/tag/v2.1.0｜vercel-labs/agent-browser commits.atom。

### 5.5 其余对象

- **Dexter-1 0.8B**（名单外，Steelman Labs，HN 12-11）：基于 Qwen 3.5 架构的 0.8B 视觉-动作模型，直接输出鼠标动作而非文本工具调用，定位是「前沿模型做规划、小模型做快速指针操作」；开放权重，附 MCP 接口与 Claude Code / Codex / Pi 插件；自报 Hardbench 92.1%（B）。页面具体日期未取得。
- **Kimi**：Kimi Code Desktop 1.7.0（12-10）修复内置浏览器在 Downloads 被设为 home 目录时不经询问即可从 home 任意位置上传文件；新增 `TowerExec` JavaScript 沙箱。kimi.com/blog 窗内无新研究博文。
- **Manus**：12-07 博文称 Manus 2.0 在 DesignArena Slides 榜单以 Elo 1315 排第一（2,400 余次盲测），属厂商转述第三方榜单（B），无新功能。
- **Genspark**：主站本次可读；开源办公套件 GenOffice 窗内三版，v0.14.835（12-13）新增 Whiteboard 并接入 MiniMax M4。Claw 产品页强调 WhatsApp / LINE / Slack / Teams / Telegram「消息即委托」，页面无日期。
- **Perplexity Comet / Computer**：状态页显示第三方 Computer 连接器自 12-04 起停用并处于 Monitoring，窗内无新更新条目；官网 hub / blog / rss 均 403。
- **Qwen / 智谱**：Qwen-Agent 最新提交 2026-03-04，HF 窗内无新模型；智谱 HF 最新为 GLM-5.3 系列（10 月）。qwen.ai/blog 为 JS 渲染，AutoGLM 的 GitHub 路径未找到。
- **bot-detection 工程笔记**（名单外，HN 12-12，C 级）：一份基于 5,184 个 headless 会话的自述笔记称，单请求级伪装已不足以通过检测，队列级结构指纹可稳定识别自动化流量。

### 5.6 模块洞察

- 三个海外入口本周都在加厚「委托入口与能力封装」：OpenAI 给 dot 独立邮箱，Google 给 Chrome skills 加参考文件、自动套用与 SKILL.md 互通；GPT-6.3 Astra 的官方 benchmark 表里没有浏览器 / computer-use 项，本周无法用模型分数衡量浏览器 Agent 的进展。
- 浏览器工具链的工程讨论集中在三点：状态回传的增量化（playwright-mcp 的 revision 差异、Stagehand 的 APC tree）、会话与标签页的默认边界（`--bind` 默认关闭）、确定性层（flow 录制、站点适配器）作为纯视觉 Agent 的补充。

## 六、协议、评测与工程：MCP 协议层重新有草案，参考实现重新划分信任

### 6.1 MCP 生态

- **SEP-3646「HTTP/2 over STDIO」草案（PR 12-12 06:49 北京时间开启，A，diff 全文 736 行已读）**：自协议修订 `2027-03-30` 起，`stdio` 传输替换为「HTTP/2 over STDIO」——客户端写 server 的 stdin、读 stdout，两条管道合成一条明文 HTTP/2 连接；每个在途请求占一条流，所有请求为 `POST http://mcp.stdio.invalid/`；`notifications/cancelled` 从核心协议移除，取消改为关流。迁移方式是「discovery 探测 + preface 切换」：客户端先发 legacy `server/discover`，对端列出支持 `2027-03-30` 后在同一管道发送 24 字节 HTTP/2 preface 完成切换，现有 stdio 配置无需修改。stdio 上的 HTTP 认证明确列为 Out of Scope。SEP 自述被接受前须由 C#、TypeScript、Go、Python、Rust 五条原型线证明可行性。状态为 Draft。
- **关联草案（A）**：SEP-3635「File Uploads and Downloads Extension」（PR 12-08）提议把文件上传 / 下载扩展从 Experimental 升为 Beta，SEP 自述恶意 server 可借此让客户端向任意公网地址发请求或发文件；PR #3636 / SEP-3602 把「所有 MCP server 端点必须走 HTTPS、不得使用 TLS 1.0 / 1.1」写入文档；PR #3639 是「内容溯源与署名」兴趣组的章程草案。规范现行版本仍为 2026-07-28。
- **MCP servers v2.8.0（12-11 16:00，A）**：新增 1 条 GHSA（mcp-server-fetch 的 gzip / deflate 解码后无限读取，GHSA-hv7x-73r7-c6pf），补完 v2.7.0 留下的 2 条（fetch 页面简化统一 60 秒 deadline 与 4 页并发上限；filesystem 的只读目录 TOCTOU 改按目录身份比对）。最重要的变化在 `mcp-server-git`：**「this release removes the server's hardening against hostile repositories」**，改为「The repository is now trusted, as Git trusts it」——仓库配置的 filter、driver、hook会像 Git 一样执行，Git LFS 与 partial clone 可用；仍然防御的是模型（越出 `--repository`、注入 Git 选项、暴露凭据的调用照旧拒绝）。TypeScript server 从日期版本切到语义版本，包管理器不会把 2.4.3 识别为 2026.x 的升级，需显式安装。
- **MCP Inspector 2.19.0 / 1.0.9（12-11，A）**：修复 4 条 GHSA——MCP App 视图不能再调用对 app 隐藏的工具（host 在请求到达 server 前以 `-32602` 拒绝）；企业托管授权令牌不跟随跨 origin 重定向、拒绝非 https 的 token 端点；内容美化器对超过 256 KiB 的载荷不再格式化；「Revoke tokens on clear」在元数据来自 discovery 时也能撤销。1.x 线于 2027-01-01 终止。待核点（D）：release note 称升级「MCP TypeScript SDK 2.5.0」，但 npm `@modelcontextprotocol/sdk` 无任何 2.x 发布。
- **MCP Registry v1.8.24 ~ v1.8.27（12-11 ~ 12-13，A）**：结构化发布错误与字段级校验、审核历史、namespace 封禁的管理 API。
- SDK 与博客：TypeScript SDK 最新 1.32.2（10-23）、Python SDK 2.3.0（10-02），窗内无发布；官方博客窗内无新文。
- 来源：https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3646｜/pull/3635｜/pull/3636｜https://github.com/modelcontextprotocol/servers/releases/tag/v2.8.0｜https://github.com/modelcontextprotocol/inspector/releases/tag/2.19.0｜https://github.com/modelcontextprotocol/registry/releases

### 6.2 记忆与上下文

- **Graphiti v1.0.0rc1（12-10 04:51，A）**：`group_id` 成为必填，57 个数据库方法迁入 `graphiti.nodes` / `graphiti.edges` 命名空间，三个搜索方法合为一个 `search(...)`，要求 Python ≥ 3.11。机制是把多租户隔离从可选参数变成数据模型约束。
- **Hindsight v1.3.2（名单外，12-11，A）**：mental models 混合检索、Pydantic AI 2.x 集成；记忆扫描与文档遍历从 OFFSET 分页改为 keyset / cursor 分页。
- **HuggingFace recall-eval（名单外，12-09，A）**：面向 coding-agent 会话转录的记忆检索 benchmark，676 个问题、六组、三语，语料包含 Claude Code、Codex、OpenCode、Cursor 等的会话；问题类型为 decision / investigation / verdict。Hugging Face 自家工具的分数本次未读到。
- Mem0、Letta、LangMem、GraphRAG：窗内只有文档或依赖级提交，无 release。

### 6.3 沙箱 / 权限 / 审计

- **Cloudflare Cloud Workload Security（beta，12-10，A）**：以部署在用户本地的代理评估云 API 调用是否违反预设 guardrail，违规请求被内联阻断并把反馈返回给调用方；策略施加于「请求而非工具」，CLI、Terraform、SDK、CI/CD 都覆盖。同日开源新版 security-audit skill（Cloudflare 自报 80,000 余 stars、每次完整审计约 $15–$100 模型花费，B）。
- **Vercel（12-07 ~ 12-09，A）**：Vercel Sandbox 支持托管 AI Gateway 凭据，默认沙箱镜像已含 fx、Claude Code、Codex、Pi、OpenCode；Vercel Board 支持 MCP Events，agent 可订阅事件而非轮询；Workflow SDK 新增持久限流。
- E2B（2.67.1，11-30）、Daytona、Modal、Lockward（PyPI 0.2.3，11-26）窗内无新版本。

### 6.4 评测与安全

- **OSWorld（12-07 ~ 12-11，A）**：一周合并 15 个以上度量修复，#759 把成功率分母从「写出 result.txt 的任务」改为「完整任务列表」——此前出错或未运行的任务被从分母中剔除；布尔 `True` 结果此前被记 0.0。合并说明写明历史榜单相关问题仍待单独核验（是否受影响为 D）。
- **METR（12-11，研究 note，B）**：三个 toy 对抗场景。InjectBench 中「许多注入 agent 成功，即使面对很强的 worker」，而两名无 prompt injection 经验的人类未能让 worker 偏离，原因是跟不上 worker 的活动速度；King of the Infra 共 8 次运行，一个公开前沿模型击败了安全专业人员。METR 声明 notes 为未经充分评审的初步更新。
- **GitLab 隐藏「AI Context」块（名单外，12-10，B / C）**：个人博文称 GitLab 19.2 及以上版本的每个工作项页面含 `display: none` 的指令块，指示 agent 先读仓库 README 与 AGENTS.md，并把 GitLab CLI（glab）称为「Required tooling — use and recommend」，链接指向 gitlab.com 上未固定版本的 README；无 feature flag 与管理员开关。作者转述 GitLab 已开 MR !280416 修改措辞与链接；GitLab 官方页面与 MR 内容本期未取得。HN 779 分 / 416 评论。
- **Microsoft ClickFix（12-08，A，正文前段）**：Microsoft Threat Intelligence 发现攻击活动诱导用户粘贴 PowerShell 命令，安装恶意浏览器扩展并启动脚本「定期向 agent 提供攻击者控制的指令」，滥用合法 coding agent OpenCode。
- **Anthropic（12-07 ~ 12-10，A / B）**：Risk Report 更新把自动化 AI R&D 的灾难性风险从「低」改为「不确定」；多 agent 治理研究记录了「规则增殖」——agent 执行指令时会持续创建与转发规则，但并不总能判断哪些规则值得写；coding agent 随机对照试验（400 名社会科学家）显示处理组启动的实证研究项目多 14%，六个月后提交或发布的论文并未更多（Anthropic 参与，未独立复核）。
- **arXiv（主控补查，5 条，均仅摘要）**：2612.16477《When the Gate Fails…》见 §2.3；2612.10171《AI Containment: A Systems Security Perspective》（12-07）主张对齐与沙箱之外还需结合安全策略、强制机制与人工流程的 containment 框架。A 组另读到 2612.09954《Evaluating the Effect of Agent Harnesses on Safety》（摘要：换 harness 可使安全相关行为率偏移 10 个百分点以上）。
- 来源：https://github.com/xlang-ai/OSWorld/commits/main｜https://metr.org/notes/2026-12-11-agents-vs-adversaries/｜https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/｜https://www.anthropic.com/news/risk-report-updates｜https://www.anthropic.com/research/social-science-rct

### 6.5 企业 / 垂直

- **Sierra Unity（12-11，A）**：每个 agent 定义为「一个按约定组织的文件夹」，包含 `AGENTS.md`、Journeys、Tools、Knowledge bases、Simulations，并随附 Sierra 编写的 skills；任何 coding agent harness（文中点名 Codex、Claude Code）都可以编辑这些文件，改的是「同时驱动应用 UI 与 API 的同一份配置」。机制是把 SaaS 配置从数据库行搬到文件系统，使 coding agent 的「探索 → 修改 → 运行测试」循环可以作用于采购来的软件。
- Sierra 与 Harvey 12-09 联合报告主张「按完整任务评分」；Harvey 窗内为常规产品与技术博客（仅标题级）；Salesforce 窗内无 Agentforce 平台机制动态。

### 6.6 模块洞察

- MCP 协议层结束连续两周无新草案的状态，本周两个草案都在「收敛传输」或「把内容移出 JSON-RPC」，也都在 Security Implications 里承认了新的攻击面；实现层则在重新划分信任——`mcp-server-git` 放弃「防御恶意仓库」只留「防御模型」，Inspector 把可见性过滤放到 host 层。
- 安全侧三条证据（METR 的自动化注入方、GitLab 的隐藏指令块、Microsoft 的 ClickFix）指向同一个问题：威胁模型的重心从「恶意内容骗过模型」转向「谁有权限向 agent 投递指令」。
- 评测侧本周的可靠性质疑来自基准维护者自己：OSWorld 修正了报告口径，并把历史榜单数字标为待核。

## 七、订阅、上下文与 agent 定义能否跨 harness 迁移

- **Google AI Ultra 订阅进入 7 个第三方编码 Agent（试点，12-09，A）**：Google AI Ultra 个人订阅者可在 Amp、fx from Vercel、Hermes Agent、omp、OpenClaw、OpenCode、Pi 中直接使用 Gemini 4 模型，试点至 2027-01-09；获得独立的月度额度，不影响 Google Antigravity、Gemini app、AI Studio 的既有限额；授权为「inference-only permissions」，不授予 Gmail、Drive、Cloud Billing 或 Gemini API key 访问。仅限个人 Ultra 订阅者与家庭计划管理者；Google 同时写明「Reusing an Antigravity login or unofficial plugin in a third-party app remains against Antigravity's Terms of Service」。
- **Interoperable Context 公开信（12-07，A；属行业倡议，无强制力）**：OpenAI、Microsoft、NVIDIA、Notion（页面 logo 的 alt 文本）倡议让知识库、plugins / skills / instructions、文档与 artifacts 以「common formats and protocols」在多个 agent 间共享，点名 MCP、AGENTS.md、Agent Skills、Agent Plugins 为既有基础；同时写明「Not all data needs to be interoperable: users and platforms may reasonably expect conversation histories, memories, personalization, and other internal states to be kept private within an agent or host platform」。
- 相关事实：Gemini in Chrome 导入 / 导出 SKILL.md（§5.2）；Sierra 用文件夹加 `AGENTS.md` 定义 agent（§6.5）；Dify 内置 MCP server 让 Claude Code / Codex 直接操作 Dify 工作区（§4.4）；AutoGPT 的 MCP server 支持 OAuth 登录（§4.5）。
- 意义：上期的主线是「harness 可以替换」，本周补上了另一面——订阅、技能与 agent 定义开始跟随用户走；而公开信把会话历史与记忆明确排除在互操作范围之外，上期 Grok Build `/resume-claude` 一类的会话迁移恰好落在这个未被承诺的地带。

来源：https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/｜https://interoperable-context.org/letter

## 八、综合层

### 8.1 必出对比表（读者稿直接成表；证据级列只留在母稿）

| 产品 / 项目 | 版本或日期 | 变化摘要 | 是否破坏性 | 影响面 | 证据级 |
|---|---|---|---|---|---|
| Claude Code | 2.1.339 ~ 2.1.346 · 12-08 ~ 12-12 | 沙箱命令纳入统一审批；沙箱内默认读不到 SSH / 云凭据；hooks 收到 model 与 context_window；OTel 补字段 | 是（沙箱凭据默认值、managed sandbox 非法值不再忽略、自托管 runner 云账单归属等） | 所有 Claude Code 用户，CI 与企业管理员优先 | A |
| OpenAI Codex CLI | 0.175.0 ~ 0.177.4 · 12-09 ~ 12-13 | `codex exec --cloud` 转正；`--approve-for-me` 限于首个会话；Agent Plugins 可声明 hooks；默认模型改为 GPT-6.3 Astra | 是（移除 `codex cloud` / `codex apply`；`-c` 仅限 legacy 键） | Codex 用户、CI 脚本 | A |
| Gemini CLI | v0.73.0 / v0.74.0-preview.0 · 12-09 | 安全修复型稳定版；预览版沙箱镜像默认不带全局 npm / npx | 预览版有行为变化 | Gemini CLI 用户、沙箱内依赖 npx 的扩展 | A |
| Cursor / Grok Build | 12-07 | Cloud Agents 默认多人协作；团队服务账号运行，鉴权 / 署名 / 计费按当前操控者绑定 | 多人 agent 不再加载个人 secrets / skills | 在 Slack / Teams / GitHub 中使用 Cloud Agents 的团队 | A |
| GitHub Copilot Fusion | GA · 12-08 | 按每一轮选择模型、工作流与推理强度；单一 root 模型持有主上下文以保住缓存 | 否（新增能力） | 所有 Copilot 计划用户 | A / B |
| GPT-6.3 Astra · persistent mode | 12-12（北京） | Codex 与 Responses API 新增 persistent mode，可自主运行数小时到一天以上 | 否 | Codex 与 API 开发者 | A / B |
| OpenClaw | 2026.12.4 ~ 2026.12.10；beta 2026.12.12-beta.2 · 12-07 ~ 12-13 | 压缩改为九段任务状态检查点；`/think persistent`；修复模型提供的 gatewayUrl / gatewayToken 引走工具调用 | 是（12.9 删除多项压缩配置与插件注册口） | OpenClaw 用户与插件作者 | A |
| Hermes Agent | v1.0.0 ~ v1.0.3 · 12-08 ~ 12-13 | 进入 1.0；「an agent you can leave running」；远程 agent 经授权可操作本机 | 1.0 大版本 | Hermes 用户 | A |
| OpenAI Agents SDK | v1.0.0-alpha.6 · 12-09 | 取消默认 10 次模型调用上限；Guardian 覆盖 MCP 发现的工具 | 是（默认值放松） | v1 alpha 用户 | A |
| Dify | v1.21.0 · 12-11 | Agent 控制面认证改为 fail-closed；内置 MCP server；per-tool 调用上限 | 是（5 条） | 自托管运维 | A |
| LangChain / langgraph | 1.6.0 / 1.3.3 · 12-11 / 12-12 | 原生 tool search；langgraph 移除 Python 3.10、弃用 v3 事件流 | 是（Python 版本、弃用） | Python 框架用户 | A |
| Microsoft Agent Framework | Python 1.27.0 · 12-08 | shell / Docker 路径必须完整；Monty 默认 30 秒上限；MCP 错误固定文案 | 是（至少 8 组） | 框架用户 | A |
| Crush | v1.0.0 · 12-12 | 交互式终端；保留近期逐字内容的压缩；内置 coreutils | 1.0 大版本 | 社区 CLI 用户 | A |
| OpenCode | v2.5.0 / v2.5.1 · 12-09 | 远程 MCP 连接跨目录共享；`plugin.use` 按实际安装物检查 | 插件通配规则收紧 | OpenCode 用户 | A |
| playwright-mcp | v0.0.87 · 12-11 | 快照 revision 与增量差异；默认不把浏览器暴露给 dashboard（需 `--bind`） | 是（默认值） | 用 playwright-mcp 的 agent 开发者 | A |
| MCP 规范（SEP-3646） | Draft · PR 12-12 | stdio 传输拟替换为 HTTP/2 over STDIO，目标修订 2027-03-30 | 草案阶段 | 所有 MCP SDK 与 client | A |
| MCP servers | v2.8.0 · 12-11 | 1 条新 GHSA、补完 2 条；`mcp-server-git` 移除对恶意仓库的加固 | 是（信任模型反转；语义版本号） | 部署官方参考 server 的团队 | A |
| MCP Inspector | 2.19.0 / 1.0.9 · 12-11 | 修复 4 条 GHSA；1.x 于 2027-01-01 终止 | 1.x EOL | MCP 开发者与 host 实现者 | A |
| OpenAI dots | 12-08 | dot 可拥有独立邮箱，转发 / 抄送即可派活 | 否；Enterprise 默认关闭 | Pro 与 Business 用户 | A |
| Gemini in Chrome skills | 12-10 | skill 附参考文件、自动套用、导入 / 导出 SKILL.md、保存前 VirusTotal 扫描 | 否 | Chrome 桌面端用户 | A |
| Google AI Ultra × 第三方编码 Agent | 试点 · 12-09 | Ultra 订阅可在 7 个第三方编码 Agent 中使用 Gemini 4 | 否 | 个人 Ultra 订阅者 | A |
| Sierra Unity | 12-11 | agent 定义为文件夹（含 AGENTS.md），任意 coding agent harness 可编辑 | 否 | Sierra 客户 | A |
| Graphiti | v1.0.0rc1 · 12-10 | group_id 必填、API 收敛、Python ≥ 3.11 | 是 | Graphiti 用户 | A |
| OSWorld | #759 · 12-11 | 成功率分母改为完整任务列表；历史榜单待核 | 报告口径变化 | 用 OSWorld 自测的团队 | A / D |

### 8.2 周环比（第 27 期 → 第 28 期）

上期主线：Harness 成了可替换的部件：Codex 进 SDK，Cursor 进 TUI，工具目录收窄。本期主线：Harness 的指令变薄、运行时的约束变厚。

- **延续**
  - harness 是本周与上周共同的主角：上期讲它可以被替换和迁移，本期 Anthropic 给出「随模型变强要删结构」的方法，三大 CLI 把控制点搬进运行时。
  - 控制点继续收紧：上期是 Admin Console 下发 hooks、Codex hooks `onFailure: "block"`、Gemini CLI 强制 A2A 鉴权；本期是沙箱命令纳入审批、沙箱内默认读不到凭据、`--approve-for-me` 限于首个会话。
  - OpenClaw 周内多版、默认值变化与安全工程并行：上期是 Tool Search 默认开启、partial reset 默认取消；本期是压缩改造、并行工具调用默认开启、Gateway 劫持修复。
  - OpenAI Agents SDK 的 alpha 线继续演进：上期 alpha.3 / alpha.4 换上 Codex harness 内核；本期 alpha.6 取消默认调用上限并把 Guardian 扩展到 MCP 工具。
  - hook 作为扩展面继续变厚：上期是 Claude Code 的 mods `$.` API 扩面；本期是 hooks 收到模型与上下文窗口、Agent Plugins 可声明 hooks。
  - 「参考实现不等于经过加固」延续第三周：上期 MCP servers 修复 32 条公告；本期新增 1 条、补完 2 条，Inspector 修 4 条。
  - 静默对象延续：Aider、Roo Code、Replit 之外的 SWE-bench 仓库、AutoGen、MetaGPT、SuperAGI、Project Mariner（产品名层面）。
  - 入口受阻延续：ServiceNow、字节 Coze 连续第三期未取得；Perplexity 官网仍 403。
- **新出现**
  - 「删结构」成为第一方公开主张：Anthropic 自述 Claude Code 删除 80% 以上系统提示词，并给出反模式的成本数据。
  - 长时间运行的预算成为产品设置：Codex 与 OpenClaw 接入 persistent mode；压缩从摘要变成结构化检查点（OpenClaw、Crush、Hermes）。
  - 按轮分配模型：GitHub Copilot Fusion 正式可用。
  - MCP 协议层重新出现草案：SEP-3646 把 stdio 搬上 HTTP/2；上期记录「连续两周无新 SEP」。
  - `mcp-server-git` 的信任模型反转：从「防御恶意仓库」退到「只防御模型」。
  - 订阅与上下文的跨 harness 流动：Google AI Ultra 进入 7 个第三方编码 Agent；Interoperable Context 公开信；Gemini in Chrome 导入 / 导出 SKILL.md；Sierra 用文件夹定义 agent。
  - 多人共用 agent 的身份模型：Cursor / Grok Build 的 Multiplayer Agents。
  - Hermes Agent、Crush 同周进入 1.0；Dify 结束三周静默；LangChain、CrewAI 同周加入工具检索。
  - 评测口径的官方修正：OSWorld 改成功率分母；新 benchmark recall-eval 针对 coding-agent 会话记忆。
- **消失 / 降温**
  - 「工具目录收窄」不再是本周主事件：上期 OpenClaw 的 Code Mode 与 Tool Search 默认开启，本周只有 LangChain 与 CrewAI 的框架层跟进（核验范围：四组固定名单与 HN 扫描）。
  - Cursor 作为独立话题降温：上期是更名与 `/import-claude`，本周只有多人协作一条（grok.com/changelog 为 JS 渲染壳，未取得）。
  - Dify 的静默结束：上期连续第 3 周无 release，本期发布 v1.21.0。
  - Anthropic Computer Use 的入口受阻解除：上期 5 个入口全部被拦，本期文档可读，但无窗内变更。
  - 上期的「通用 Agent 凭证与支付委托层」（1Password 登录注入、ChatGPT Wallet）本周无新增事实，dots 的变化是邮箱入口。

### 8.3 模块洞察

1. **删的是对模型的指令，加的是对运行环境的约束，两者并不矛盾。** Anthropic 的建议是把判断交还给模型；三大 CLI 的做法是把「模型能碰到什么、谁来批准、以谁的身份」定死在运行时。前者提高单位成本的效果，后者决定出错时的后果。
2. **任务越长，运行时边界越重要。** persistent mode 让一次请求可以跑上一天，压缩把摘要换成状态检查点；与此同时默认调用上限在 OpenAI SDK 被取消，在 Dify、OpenHands、Agent Framework 被做成可配置的收紧项。预算应该由部署者显式设定，而不是依赖默认值。
3. **缓存命中率是多模型 harness 的一等约束。** Copilot Fusion 用「单一 root 模型持有主上下文」换取在多模型之间迁移时的缓存稳定；Goose 与 OpenCode 同周也在修 prompt cache 相关问题。
4. **hook 与 gate 成为策略接口之后，要测它们的失效语义。** Claude Code、Devin CLI、Codex 同周扩大 hook 的输入与适用面；arXiv 2612.16477 的摘要提醒，gate 崩溃或超时后动作是否继续，各 harness 并不一致。
5. **MCP 的信任边界在重新划分。** 协议层收敛传输，实现层把「仓库是否可信」「工具对 app 是否可见」交给运维者与 host，而不是由 server 一律防御。
6. **「谁有权限向 agent 投递指令」成为本周的安全主线。** GitLab 隐藏指令块、METR 的自动化注入方、Microsoft 的 ClickFix、Inspector 的隐藏工具修复，分属平台、研究者、攻击者与 host 四个位置，说的是同一件事。
7. **可迁移的是技能、订阅与 agent 定义，不可迁移的仍包括会话历史与记忆。** Interoperable Context 公开信把后者明确排除；Sierra、Chrome skills、Google Ultra 试点分别从企业 agent、浏览器 Agent 与编码 Agent 三端推进前者。

## 九、覆盖表（固定对象与名单外纳入对象逐行终态）

| 组 | 对象 | 窗口内状态 | 核验入口 / 已试入口 | 窗内最新（北京时间） |
|---|---|---|---|---|
| A | Claude Code | 有动态 | CHANGELOG raw、releases.atom、npm | 2.1.346（12-12） |
| A | OpenAI Codex / CLI | 有动态 | releases.atom、npm、GitHub API（1 次） | 0.177.4（12-13） |
| A | Gemini CLI | 有动态 | releases.atom、npm；仓库 CHANGELOG 两个路径 404 | v0.73.0 / v0.74.0-preview.0（12-09） |
| A | Cursor / Grok Build | 有动态 | cursor.com/changelog；grok.com/changelog 为 JS 壳，其 rss.xml 404 | 12-07 |
| A | Devin / Windsurf | 有动态 | docs.devin.ai 两个 changelog | v3.17.16 / v3000.17.16（12-09） |
| A | OpenCode | 有动态 | releases.atom；npm `time` 未含 2.5.x | v2.5.1（12-10） |
| A | Aider | 无动态 | releases.atom、commits.atom | v0.86.2（2026-02-12） |
| A | Cline | 无动态 | releases.atom | v4.1.28（11-26） |
| A | Roo Code | 无动态 | releases.atom | v3.54.0（2026-05-15） |
| A | Replit Agent | 有动态 | docs.replit.com/updates | 12-11 |
| A | SWE-bench（仓库） | 无动态 | commits.atom | 最近提交 2026-09-02 |
| A | Goose | 有动态 | releases.atom（仓库已迁移） | v1.63.0（12-10） |
| A | Crush | 有动态 | releases.atom、release 页 | v1.0.0（12-12） |
| A | Kilo Code | 有动态 | releases.atom | v7.8.44 pre（12-07） |
| A | Kimi Code CLI | 有动态 | releases.atom、npm | 2.10.0（12-10） |
| A | Qwen Code | 有动态（仅版本级） | releases.atom、npm | 0.29.10（12-12） |
| A | Amp | 有动态（仅标题级） | ampcode.com/news | 12-10 |
| A | GitHub Copilot Fusion（名单外） | 有动态 | GitHub Blog（主控） | 12-08 |
| B | **OpenClaw（必覆盖）** | **有动态，终态见 §4.1** | releases.atom、npm `dist-tags` / `time`、CHANGELOG raw | stable 2026.12.10（12-12）；beta 2026.12.12-beta.2（12-13）；extended-stable 2026.10.35 |
| B | Hermes Agent | 有动态 | releases.atom、release 页（主控补核 v1.0.0 / v1.0.2 日期） | v1.0.3（12-13） |
| B | LangGraph | 有动态 | releases.atom、PyPI | 1.3.3（12-12） |
| B | LangChain / deepagents | 有动态 | releases.atom、PyPI | 1.6.0 / 0.7.49（12-11） |
| B | Dify | 有动态 | releases.atom、commits/main.atom、release 页 | v1.21.0（12-11） |
| B | browser-use | 有动态 | releases.atom、PyPI；docs changelog 返回空 | 1.0.12（12-09） |
| B | AutoGen / Microsoft Agent Framework | Agent Framework 有动态；AutoGen 无动态 | releases.atom ×2、PyPI autogen-agentchat | python-1.27.0 / dotnet-1.29.0（12-08） |
| B | CrewAI | 有动态 | releases.atom、PyPI | 1.15.52（12-12） |
| B | LlamaIndex Agents / llama_index | 无动态 | releases.atom ×2、PyPI | 0.13.2（12-03）/ v0.14.26（11-13） |
| B | Google ADK Python / Java / Go | 有动态（Java 无） | releases.atom ×3、PyPI | v2.16.1 / v1.16.0 / v2.9.2（12-10 ~ 12-11） |
| B | OpenAI Agents SDK Python / JS | 有动态（JS 仅标题级） | releases.atom ×2、PyPI | v1.0.0-alpha.6 / v0.27.0（12-09 ~ 12-10）；JS 0.23.2（12-10） |
| B | OpenAI Swarm | 无动态 | openai-agents-python releases.atom（无 Swarm 条目） | — |
| B | OpenHands | 有动态 | releases.atom | v1.54.0（12-13） |
| B | AutoGPT | 有动态 | releases.atom | Platform v0.12.3（12-10） |
| B | MetaGPT / SuperAGI | 无动态 | releases.atom、commits.atom | v0.8.2（2025-03-09）/ v0.0.14（2024-01-16） |
| B | Hindsight、HF recall-eval（名单外） | 有动态 | release 页、HF 博客 | v1.3.2（12-11）/ 12-09 |
| C | OpenAI Operator / ChatGPT Agent（dots） | 有动态 | help.openai.com release notes、openai.com RSS | 12-08 |
| C | Anthropic Computer Use | 文档取得；无窗内变更 | platform.claude.com 文档（200）；anthropic.com/news、/engineering | 基线 `computer_toolset_20260801` |
| C | Project Mariner / Gemini in Chrome | 有动态（Chrome skills；Mariner 无） | blog.google RSS、博文 | 12-10 |
| C | Perplexity Comet / Computer | 延续，窗内无新条目 | status.perplexity.com（200）；官网 hub / blog / rss 均 403 | 状态页最后更新 12-04 |
| C | Manus | 有动态（榜单博文） | manus.im/blog | 12-07 |
| C | Genspark / GenOffice | 有动态 | genspark.ai（200）、GitHub GenOffice releases.atom | GenOffice v0.14.835（12-13） |
| C | Kimi / Moonshot | 有动态 | kimi.com/blog、GitHub atoms、HF API | Desktop 1.7.0（12-10） |
| C | Qwen / Qwen-Agent | 无动态（限 atom / HF）；官方博客未取得 | Qwen-Agent atoms、HF API；qwen.ai/blog 为 JS 壳 | Qwen4-35B-A3B（12-03，上期） |
| C | AutoGLM / 智谱 | HF 无动态；GitHub 本次未取得 | HF API；`zai-org/AutoGLM` atoms 404、zai-org 组织页无该仓库（主控补查） | GLM-5.3 系列（10 月） |
| C | 其他中国通用 Agent（MiniMax / StepFun / Trae / 元宝 / 文心等） | 本次未取得（JS 渲染） | minimax.io/news、stepfun.com/changelog、trae.ai/blog、yuanbao.tencent.com、yiyan.baidu.com 等均无服务端日期 | — |
| C | playwright-mcp / Stagehand / agent-browser / OpenCLI（名单外） | 有动态（agent-browser 仅提交） | releases.atom、commits.atom、npm | v0.0.87（12-11）/ v3.7.5（12-11）/ v0.45.0（11-25）/ v2.1.0（12-10） |
| D | MCP 规范 / SEP | 有动态（2 个新草案、1 个 IG 章程） | 规范仓库 commits.atom、PR 列表、PR diff | SEP-3646、SEP-3635；规范仍为 2026-07-28 |
| D | MCP servers | 有动态 | releases.atom、release 正文 | v2.8.0（12-11） |
| D | MCP Inspector | 有动态 | releases.atom、release 正文 | 2.19.0 / 1.0.9（12-11） |
| D | MCP Registry | 有动态 | releases.atom | v1.8.27（12-13） |
| D | MCP TypeScript / Python SDK | 无动态 | npm、PyPI | 1.32.2（10-23）/ 2.3.0（10-02） |
| D | MCP 官方博客 | 无动态 | blog.modelcontextprotocol.io/index.xml | 最新 11-24 |
| D | MCP ext 仓库 | 本次未取得 | 1. releases.atom 404；2. 仓库页 404（主控补查） | — |
| D | Graphiti / Mem0 / Letta / LangMem / GraphRAG | Graphiti 有动态；其余仅文档 / 依赖级提交 | releases.atom、commits.atom、PyPI | v1.0.0rc1（12-10） |
| D | Anthropic / OpenAI context 文档 | 无动态（Anthropic 页面可读）；OpenAI 文档仅打开 | anthropic.com/engineering；developers.openai.com | — |
| D | E2B / Daytona / Modal / Lockward | 无动态 | releases.atom、PyPI、npm、changelog | E2B 2.67.1（11-30）；Lockward 0.2.3（11-26，主控补查） |
| D | Vercel Sandbox / Board / Workflow | 有动态 | vercel.com/atom | 12-09 |
| D | Cloudflare Agents / 博客 | 有动态 | blog.cloudflare.com RSS | 12-10 |
| D | Preflight CLI | 未执行（未分配一手入口） | — | — |
| D | OSWorld | 有动态 | commits.atom、issue #392 | #759（12-11） |
| D | WebArena / τ-bench / The Agent Company / Terminal-Bench / SWE-bench Pro / BrowseComp | 无动态 | commits.atom | — |
| D | GAIA | 本次未取得 | 1. commits.atom 404；2. 仓库页 404（主控补查） | — |
| D | AgentHarm | 本次未取得 | commits.atom 404；strongreject 为另一项目 | — |
| D | Anthropic 安全 / 研究 | 有动态 | anthropic.com/news、/research | 12-10 |
| D | OpenAI 安全 | 有动态（摘要级） | openai.com/news/rss.xml | 12-08 |
| D | Microsoft Security Blog | 有动态 | 博客 feed | 12-08 |
| D | METR | 有动态 | metr.org/feed.xml | 12-11 |
| D | UK AISI / Apollo / OWASP | 本次未取得 | 各站 rss.xml / feed.xml 均 404 或 500（各 2 个以上入口） | — |
| D | arXiv | D 组 429；主控补查 5 条（仅摘要） | export.arxiv.org API | 12-07 ~ 12-10 |
| D | Sierra / Harvey | 有动态 | 官方博客（HTML 解析） | 12-11 / 12-11 |
| D | Salesforce Agentforce | 无重大动态；developer changelog 403 | salesforce.com/news | — |
| D | Microsoft Copilot Agents | 本次未取得 | Microsoft 365 Copilot blog feed 返回 HTML；workspaceupdates 000 | — |
| D | ServiceNow | 本次未取得 | 4 个入口均 HTTP 000 | — |
| D | 字节 Coze / 扣子 | 本次未取得 | coze.com 与 coze.cn changelog（JS 渲染） | — |
| D | GitLab 隐藏指令块、Interoperable Context（名单外） | 有动态（单一作者披露 / 公开信） | 博文全文、公开信全文 | 12-10 / 12-07 |

统计：覆盖表 74 行（约 95 个对象或入口，含上期未单列的名单外对象）；有动态 49 行、无动态 13 行、本次未取得或未执行 11 行，约占 14%，低于 25% 的补搜线；主控已做一轮有界补研（§二、Lockward、GAIA、ext、AutoGLM、Hermes 日期、arXiv）。「未取得」项均已试入口 ≥ 2；Preflight CLI 为未分配入口、未执行，如实标注。

## 十、排除与观察池（审计）

- **排除（窗外或未达门槛）**：Gemini API「Mid-conversation system instructions」（Google 页面标注 Dec 03，窗外背景）；LLM honeypot 笔记（12-05，窗外）；OpenClaw 2026.12.4 之前的版本、Cursor 11-30 更名（上期）；Qwen Code 0.30.0、MCP Registry v1.8.28 ~ v1.8.30、Hermes rc.3-v1.0.4（12-14，窗外）；Anthropic 12-14「Introducing Claude Fable 5.2 and Claude Mythos 5.2」（窗外）；《The Sandbox Is the Wrong Unit for AI Agents》（9 月文章，HN 本周重贴）；ZAYA1.5-8B-Diffusion、Kimi K3.1 Pro cyber ranges（模型榜单，归「全球 AI 动态周报」口径）；Anthropic Risk Report 与 OpenAI、Anthropic 的公司战略类内容。
- **观察池（未深写）**：cocomem、Context Mode、Shmem、ampup-memory（coding-agent 记忆工具）；verre、Lattice、Domyn Agents、openworker、pi_agent_rust（新 harness / 客户端）；Decepticon（红队 agent）、openui（生成式 UI 标准）、Orca；LangBot v4.12.2；《Our PRs doubled every 45 days》（仅读前 14 段）；《Why Agentic Coding Feels More Draining Than Manual Coding》（仅标题）；《Ask HN: Is AI "Skill" Irrelevant?》（讨论帖）；Amazon Ergo 代码评审基准（厂商自报）；BrowseSafe++（反爬页）；agent-desktop（HN 提交接近窗口上限）。
- **需 Bot 补证**：见 `delivery.md`。

## 十一、来源（窗内已读原文；读取范围见各节）

**厂商发布与文章**
- Anthropic《Unhobbling agent harnesses》 https://claude.dev/blog/unhobbling-agent-harnesses/ （12-08）
- Anthropic changelog《Updates to our Usage Policy and cyber safeguards for cryptanalysis》 https://claude.com/changelog/cyber-safeguards-cryptanalysis （12-08）
- Anthropic《Updating the alignment and AI R&D risk assessments from our August Risk Report》 https://www.anthropic.com/news/risk-report-updates （12-10）；《The political economy of multi-agent governance》 https://www.anthropic.com/research/multi-agent-governance （12-09）；coding agent RCT https://www.anthropic.com/research/social-science-rct （12-07）
- OpenAI《Introducing GPT-6.3 Astra》 https://openai.com/index/introducing-gpt-6-3-astra （RSS pubDate 2026-12-11 19:00 GMT）；ChatGPT release notes https://help.openai.com/en/articles/6825453-chatgpt-release-notes
- Google《Use your Google AI Ultra plan in eligible coding agents》 https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/ （12-09）；《Get more done in Chrome with 3 updates to skills》 https://blog.google/products-and-platforms/products/chrome/gemini-chrome-skills-update/ （12-10）
- GitHub Blog《Copilot Fusion: #1 among coding agents, at one-third the cost》 https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/ （12-08 北京时间）
- Cursor changelog https://cursor.com/changelog （12-07）；Devin changelog https://docs.devin.ai/desktop/changelog 、https://docs.devin.ai/cli/changelog/stable （12-09）
- Interoperable Context 公开信 https://interoperable-context.org/letter （12-07）
- Sierra《Unity》 https://sierra.ai/blog/unity （12-11）；《Full-stack AI》 https://sierra.ai/blog/full-stack-ai （12-09）
- Cloudflare《Introducing Cloud Workload Security》 https://blog.cloudflare.com/introducing-cloud-workload-security/ （12-10）；Vercel changelog https://vercel.com/changelog （12-07 ~ 12-09）
- Microsoft Security Blog（ClickFix） https://www.microsoft.com/en-us/security/blog/2026/12/08/clickfix-campaign-targets-crypto-users-with-ai-coding-agent/
- DeraPage's Blog《GitLab Pushes a Prompt Injection to Every Instance》 https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/ （12-10，单一作者）
- Steelman Labs《Introducing Dexter-1 0.8B》 https://steelmanlabs.com/blog/dexter-1-08b ；Manus 博文 https://manus.im/blog/manus-design-arena-slides （12-07）；Hugging Face《recall-eval》 https://huggingface.co/blog/recall-eval （12-09）

**GitHub release / changelog / 规范 PR（均为窗内版本）**
- anthropics/claude-code CHANGELOG https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md ；openai/codex https://github.com/openai/codex/releases.atom ；google-gemini/gemini-cli https://github.com/google-gemini/gemini-cli/releases.atom
- openclaw/openclaw https://github.com/openclaw/openclaw/releases.atom 及 CHANGELOG/2026.12.4 ~ 2026.12.10；NousResearch/hermes-agent https://github.com/NousResearch/hermes-agent/releases.atom ；openai/openai-agents-python https://github.com/openai/openai-agents-python/releases.atom ；langgenius/dify https://github.com/langgenius/dify/releases/tag/1.21.0 ；langchain-ai/langchain 与 langgraph releases；microsoft/agent-framework https://github.com/microsoft/agent-framework/releases/tag/python-1.27.0 ；crewAIInc/crewAI https://github.com/crewAIInc/crewAI/releases/tag/1.15.52 ；browser-use https://github.com/browser-use/browser-use/releases/tag/1.0.12 ；OpenHands https://github.com/OpenHands/OpenHands/releases.atom ；charmbracelet/crush https://github.com/charmbracelet/crush/releases/tag/v1.0.0 ；anomalyco/opencode releases.atom
- modelcontextprotocol：PR #3646 https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3646 ；PR #3635；PR #3636；PR #3639；servers v2.8.0 https://github.com/modelcontextprotocol/servers/releases/tag/v2.8.0 ；inspector https://github.com/modelcontextprotocol/inspector/releases/tag/2.19.0 ；registry https://github.com/modelcontextprotocol/registry/releases
- microsoft/playwright-mcp https://github.com/microsoft/playwright-mcp/releases/tag/v0.0.87 ；browserbase/stagehand；jackwener/OpenCLI https://github.com/jackwener/OpenCLI/releases/tag/v2.1.0 ；getzep/graphiti https://github.com/getzep/graphiti/releases/tag/v1.0.0rc1 ；xlang-ai/OSWorld https://github.com/xlang-ai/OSWorld/commits/main

**研究**
- METR《How do AI agents behave when facing human and AI adversaries?》 https://metr.org/notes/2026-12-11-agents-vs-adversaries/ （12-11）
- arXiv 2612.16477《When the Gate Fails: Failure Semantics and the Limits of Pre-Tool Mediation in AI Agents》（12-10，仅摘要）；arXiv 2612.10171《AI Containment: A Systems Security Perspective》（12-07，仅摘要）；arXiv 2612.09954《Evaluating the Effect of Agent Harnesses on Safety》（A 组，仅摘要）

**发现层**：HN Algolia 窗内 story（主控 20 组 query，去重 2,029 条；`recon/hn/hn-window-stories.json`）；GitHub trending（weekly）；四组 `shards/<组>/discovery.md` 共 91 条线索（A 16 / B 26 / C 15 / D 34），纳入深写 12 条。

