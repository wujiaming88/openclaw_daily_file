# 全球 AI Agent 研究周报 · 第 27 期 研究母稿（2026-11-30 ～ 2026-12-06）

- 运行日：2026-12-07（Asia/Shanghai）｜期号：第 27 期（上期第 26 期，窗口 2026-11-23 ~ 11-29）
- 冻结窗口：**2026-11-30 00:00 ~ 2026-12-06 24:00 CST**（= 2026-11-29T16:00Z ~ 2026-12-06T16:00Z）
- 读者透镜：开发者（主，R1）+ 架构负责人（次，R2）
- 证据级：A 可核原始事实 / B 具名披露或单篇研究 / C 有限独立佐证 / D 欠证或争议。窗外信息标「背景，非本周」；厂商自报数字一律注明「自报」。
- 工具实况（本期复核）：**WebSearch 与 WebFetch 均不可用**，全部取证走 curl；GitHub REST 未认证可用但四组共享额度（本期各组合计仅用 2 次）；通用搜索引擎均无可用结果；名单外发现由 HN Algolia（主控 36 组 query，窗内去重 1,268 条）、GitHub trending、厂商 RSS 产出；Claude 文档站对本机整站区域拦截；无浏览器连接器。

## 一、信息面摘要

- **对象类型**：编码 Agent / CLI / IDE；开源框架与编排运行时；浏览器 / Computer Use / 通用自主；企业 Agent；MCP 规范 / 参考实现 / Registry；记忆与上下文；sandbox / permission / audit；评测与安全研究。
- **信号类型**：release 与版本节奏、默认值与破坏性变更、harness 架构、工具暴露方式、身份与凭证委托、参考实现安全、评测方法与分数、真实工程讨论。
- **本期一句话**：模型之外的那层——prompt、工具、会话、压缩策略，也就是 **harness**——本周从「某个 CLI 的内部实现」变成了可以单独复用、迁移、审计和争论的部件；同一周，治理默认值与参考实现的安全补丁也在同步收紧。

## 二、主线专题：Harness 成了可替换的部件——Codex 进 SDK，Cursor 进 TUI，工具目录收窄

### 2.1 结论

《A Visual Guide to Agent Harnesses》给的定义可以直接借用：「The agent harness is everything around the model and creates the prompts, executes tools, stores sessions, enforces guardrails, etc.」[A｜Grootendorst，页面标注 11-30，HN 12-01 00:45 CST 提交，459 分]。

上期本刊的主线是「MCP 服务端成了半个 Agent」。本期窗口里，变化发生在客户端这一侧，而且是沿着四条线同时发生：

1. **harness 可以被复用**。OpenAI Agents SDK v1.0.0-alpha.3（12-02）的 release 正文：「This release runs the same agent loop as the Codex CLI inside your Python process. Your application supplies tools, access checks, approvals, and storage.」[A｜GitHub release] Cursor 11-30 更名 Grok Build 后，「The Grok Build TUI becomes its companion terminal product, now with Cursor's agent harness and third-party models built in.」[A｜grok.com/news/cursor-is-now-grok-build]
2. **harness 可以被迁移**。Grok Build TUI 提供 `/import-claude`（迁移 Claude Code 的权限、环境变量、MCP server、hooks）、`/resume-claude`、`/resume-codex`。[A｜同上]
3. **harness 给模型看的工具面在收窄**。OpenClaw 2026.12.1（12-02）把 Tool Search 设为默认：模型拿到的是「只有名字」的目录加 `tool_search` / `tool_describe` / `dispatch_action` 三个控制工具，完整 schema 按需再取。[A｜docs.openclaw.ai/tools/tool-search]
4. **harness 的预设开始被正面质疑，第一方做出了回应**。Freehand（微软研究院等）主张前沿模型只需要 shell、自己的记忆和一个计量器；Claude Code 2.1.334 把 1M 模型的自动压缩阈值提到约 400K，2.1.335 新增 `/claude-api harness-audit`，专门找「为旧模型写的 harness 代码」。[A/B｜见 2.4]

**一句话：本周的分歧不再是「哪个 harness 更好」，而是「harness 该替模型决定多少」。** 产品侧的三个动作（复用、迁移、收窄工具面）与研究侧的三个主张（少预设、可验证的策略、按需压缩）指向同一个方向：harness 的每一项预设都开始需要理由。

### 2.2 机制一：工具面的三种形态

同一个「让模型调用工具」的问题，本周窗内同时出现了三种模型可见的形态。下表依据 OpenClaw Tool Search 与 Code Mode 文档、OpenAI mcpfs README 整理，均为已读原文。

| 形态 | 模型看到什么 | 模型怎么调用 | 策略与权限在哪 | 代价 | 窗内落地 |
|---|---|---|---|---|---|
| 全量 schema（以往默认） | 每个工具的完整 name / description / inputSchema | 直接调用 | harness | 描述每次请求重复；工具多时占上下文 | `tools.toolSearch: false` 可回到此形态 |
| **Tool Search** | 一份**只有名字**的受限目录 + `tool_search`（返回输入签名）、`tool_describe`（完整 schema）、`dispatch_action`（调用） | 先搜 / 再描述 / 再调用；参数校验失败时错误信息带上被拒字段、收到的类型和完整输入 schema，模型可一步重试 | 「At execution time every real tool call returns to OpenClaw, where the normal policy, approval, hook, logging, and result handling still apply.」 | 多一到两跳；目录随模型上下文窗口伸缩，空间紧张时省略末尾名字 | **OpenClaw 12.1：embedded 与 Copilot 运行在 `tools.toolSearch` 未设置时自动启用**；Codex 0.174.0 的 #63440「Defer tool search indexing until the first search」 |
| **Code Mode** | 只有 `exec`、`wait` 和结果无法过 JSON 桥的 direct-only 工具（如 `view_image`） | 写一段 JavaScript，在 guest 内搜索、描述并调用隐藏的工具目录 | Gateway 的 tool bridge：「permissions, approvals, and session ownership remain with the Gateway」；Node 执行器用 worker 线程内的 `node:vm`，「it is not a security boundary」，QuickJS 才是 hardened 隔离 | 执行面从「结构化调用」变成「任意脚本」；安全边界取决于执行器 | OpenClaw 12.1：`tools.codeMode` 缺省为 `"auto"` 档，只对标为 preferred Code Mode performers 的模型启用；Codex 原生 Code Mode（同名 `exec` / `wait`，独立实现）；OpenCode 2.4.3 为 Code Mode 增加 `agent()` / `llm()`；Grok Build TUI 的 Code mode 与 workflows |
| **文件系统** | MCP server 的 resources / skills 是普通文件；**每个 tool 是一段可执行的 Bash 脚本** | `--help` 读 schema，命名参数或 JSON 输入，结果写 stdout | 能执行挂载工具的进程即拥有后端的 MCP 凭证 | 自述「developer demo and is not production ready」；prompts / sampling / 交互式 elicitation / 交互式 OAuth 没有文件系统映射 | OpenAI 开源 **mcpfs**（仓库 12-02 06:51 CST 首次公开；HN 12-05 21:06 CST 135 分） |

三个要点：

- **Tool Search 改变的是「描述何时进入上下文」，不改变权限模型。** 目录里列的是经策略过滤后的可信工具名，真正的调用仍回到 OpenClaw 的策略、审批、hook 与日志链路。文档还规定委派类工具（`sessions_spawn` / `subagents` / `agents_wait`）整组显示或整组延迟，避免模型「把部分当成全部能力」。[A｜OpenClaw Tool Search 文档]
- **OpenClaw 与 Codex 的 Code Mode 只是同名。** 文档明确区分：Codex 的 `exec` 是 freeform-grammar 工具，在 Codex 进程内的 V8 执行；OpenClaw 的 `exec` 接收 JSON `{ code }`，由 Node 或 QuickJS 执行器运行，两者「are separate implementations」。[A｜OpenClaw Code Mode 文档]
- **mcpfs 是另一个方向：工具不再是 schema，而是文件和 shell 命令。** 多个 server 的同名工具以 `tools/docs:search` 的形式消歧；skill 走 MCP Skills 扩展枚举，打开时校验 SHA-256。[A｜OpenAI mcpfs README]

### 2.3 机制二：harness 的复用与迁移

| 提供方 | harness 去了哪里 | 宿主语言 / 界面 | 边界（原文） | 状态 |
|---|---|---|---|---|
| OpenAI（Codex） | Python 进程：Agents SDK v1.0.0-alpha.3 / alpha.4 | Python；`from openai_agents import Agent, Runner` 即选 Codex，「The wheel includes the compiled engine」 | 应用侧提供 tools / access checks / approvals / storage；旧 Python 循环移到 `openai_agents.classic` | GitHub-only prerelease，「not published to PyPI」 |
| SpaceXSI（Cursor） | Grok Build TUI 2.0 | 终端；「Grok Build 的界面 + Cursor 的 harness 内核」 | `/import-claude` 覆盖 permissions / env / MCP servers / hooks 四类配置；`/resume-claude`、`/resume-codex` 接续会话 | TUI 2.0.5（11-30）起；逐版本正文本次未取得 |
| OpenClaw | 编排层之下的多种 harness | 文档写明 Codex harness 运行不接收 OpenClaw 的 Tool Search 控件，Claude CLI 运行用 Claude 原生 `ToolSearch` | OpenClaw 把产品能力以 dynamic tools 形式交给 Codex | 12.1 起默认 |

Agents SDK 两个 alpha 之间的变化值得单独记：alpha.4（12-04）把 `instructions` 的默认语义从「追加到 Codex base prompt」改为「**替换**」，需要旧行为时设 `instructions_mode="codex"`；升级说明要求「Upgrade all workers sharing a SQLite session database together」。[A｜alpha.4 release 正文]

迁移还有两个更小的例子：Crush v0.105.0（12-04）新增 `option global-skill-path`，可以把 `~/.claude/skills` 作为可选来源；Devin Desktop v3.16.11（12-02）按「Devin → Windsurf」目录逐项回退读取 skills、`rules/*.md`、`hooks.json`，并在 Windows 上让 `"shell": "powershell"` 的 Claude Code hooks 改由 PowerShell 执行。[A｜各 release / changelog]

**含义**：harness 一旦可以脱离原来的界面被复用，「选哪个 agent 产品」就分成了两个问题——选谁的 harness 内核，选谁的界面与治理层。对做平台的团队，这意味着可以把审批、存储、访问检查留给自己这侧（Agents SDK 的分工），而不必自己重写 agent loop。

### 2.4 机制三：预设被质疑，第一方如何回应

**研究侧（数字均为作者自报，未独立核实，B 级）。**

- **Freehand**（微软研究院、浙江大学、西安交通大学等；页面只标 December 2026，HN 12-03 提交）：只保留三样——约 200 词描述运行时的 prompt、单一 bash 接口（模型自定每条命令超时、自建脚本与工具）、模型可编辑的对话历史文件（自行清理陈旧输出，无固定阈值压缩）。自报在五个领域、三个前沿模型家族的 11 个设置上全部超过模型第一方 harness（Codex、Claude Code、Gemini CLI），平均 +5.1 分、成本 −49%；在三个较弱模型上第一方 harness 反而领先 5.1–6.7 分。页面给的对照例子：一个 30 秒硬超时的 bash-only harness 因长任务被切断而轮询 334 步、403 次调用、$70.77，Freehand 自设超时、单次等待最长 24 分钟，42 次调用、$2.28 完成同一任务。
- **ext**（UT Austin，12-01，HN 12-03 11:55 CST 299 分）：harness 掌握机制并强制不变量，agent 通过受限语言的类型化 hook 写策略，加载前由 SMT 验证器（Z3）证明策略对所有合法输入满足规则。文章报告：给 agent 直接暴露 `compact()` 等工具和实时上下文计量会引发「context anxiety」，长任务成功率从 92% 降到 52%；九道编码题上可复用策略把 Opus 从 14/27 提到 22/27 且成本相同。代码「will release … soon」，尚未开源。
- **agent memory**（Hatchery，12-02，HN 12-06 08:06 CST 558 分）：不做摄取时抽取，只让 agent 对原始事件日志跑只读 SQL 与 FTS5 搜索，自报在 DolphinBench、LongMemEval、BEAM 上达到或超过专用记忆系统；睡眠期的 wiki 整理对弱模型有帮助，对最强模型没有增益。

**产品侧（A 级，CHANGELOG 原文）。**

- Claude Code 2.1.334（12-02）：「Changed auto-compact's per-model auto setting to near 400K on most current 1M models, `-p` and SDK runs too (rolling out …)」。
- Claude Code 2.1.335（12-03）：「Added `/claude-api harness-audit` to find agent harness code written for older models (loop limits, sub-agents, context management, injected reminders, session-start code) and propose fixes as a diff」。扫描清单里的五项，正好是 Freehand 批评的「策略、执行、记忆」三类预设。
- Codex 0.174.0（12-04）：推理摘要改为在 `/config` 里可选 Auto / Concise / Detailed / None。

**判断**：第一方并没有把 harness 让给模型，而是在逐项放宽阈值、并把「该不该保留这条预设」做成工具（harness-audit）。Freehand 与 ext 给出的是两种相反程度的答案——一个几乎不预设，一个预设可写但必须先被证明——它们共同的对手是「在看到任务之前就定死的决定」。

### 2.5 代价、反向动作与局限

- **破坏性变更集中出现**：Claude Code 2.1.333 起 `/compact` 输出走 `session.append` 的 `compaction` door，匹配 `command` door 的 mods 会坏；压缩后不再重新附加上传文件、下载与已保存的工具结果。OpenClaw 12.1 的 Tool Search 默认开启，依赖「工具全量可见」的提示词或插件需要回归。langchain-core 1.9.0 给每条 `BaseMessage` 默认分配 `lc_<uuid4>` id，断言 `msg.id is None` 的测试会失败。
- **治理同步收紧**：Claude Code 2.1.336 允许 Enterprise Admin Console 下发 hooks 与 status line；Codex 0.173.0 让 hook 可设 `onFailure: "block"`，0.174.0 对远程插件校验签名归档；Gemini CLI v0.72.0 对内置 A2A server 强制 bearer token。harness 更开放与更可管是同一周的两面。
- **安全面没有随工具面收窄而缩小**：MCP 官方参考服务器 v2.7.0（12-05）一次修复 32 条安全公告（见 §五）。无论模型通过 schema、搜索还是脚本来调用，服务器端如何处理不可信输入仍是独立的问题。
- **局限**：Freehand 与 ext 的分数为作者自报，ext 未开源，Freehand 页面没有具体发布日；Agents SDK v1 为 GitHub-only 预发布；`/claude-api harness-audit` 只有 CHANGELOG 一句，审计规则正文未取得；Grok Build TUI 逐版本正文返回 403；mcpfs 为 demo；Hatchery 文章的作者经营记忆产品，部分对手数字为对手自报。
- **与上期的关系**：上期问「服务端能做什么、谁有资格接进来」，本期问「客户端这层替模型决定了多少、能不能换」。两期相邻，不重复。

## 三、编码 Agent / CLI / IDE：三大 CLI 同周把 harness 内部开放为可编程面，同时收紧默认值

**模块结论**：老板点名的三个 CLI 本周都有稳定版（Claude Code 5 个、Codex 2 个、Gemini CLI 1 个），共同动作是「开放扩展面 + 默认更严」；Cursor 更名 Grok Build 把 harness 迁移做成了产品功能；MCP 连接稳定性成为跨产品的共同缺陷面（Codex 共享连接、OpenCode 列表缓存 + 按需重连、Devin 401 自愈）。

### 3.1 Claude Code：一周五版，mods 平台扩面，compaction 行为变更

窗内稳定版：2.1.333（12-01 03:04）、2.1.334（12-02 02:55）、2.1.335（12-03 05:54）、2.1.336（12-04 02:09）、2.1.337（12-05 01:10）。[A｜CHANGELOG]

| 版本 | 日期（CST） | 要点 | 迁移注意 |
|---|---|---|---|
| 2.1.333 | 12-01 | mods 新增数十个 `$.` API：`$.fs.stat/write/remove/rename/copy`（`version` / `ifVersion` compare-and-set）、`$.store` 版本化读写、`$.session.messages` / `load` / `waitUntil`、`$.model.stream` / `complete` 的 `schema` 与 `thinking`、`$.http.stream`、`$.tool.register` 的 traits、`ui.render` 等渲染位；`/code-review` 遵循默认分支根目录 REVIEW.md | `/compact` 输出走 `session.append` 的 `compaction` door，匹配 `command` door 的 mods 会坏；压缩后不再重新附加上传文件、下载与已保存的工具结果；`--allowedTools` 多值列表会中止启动（2.1.337 修复由此引起的回归） |
| 2.1.334 | 12-02 | 多数当前 1M 模型的自动压缩阈值改为约 400K（含 `-p` / SDK，灰度中）；`/config` 新增 Auto-compact window 行；`modelPricing` 增加 `cacheWrite5m` / `cacheWrite1h` / `longPrompt` | 长会话的压缩时点提前 |
| 2.1.335 | 12-03 | `/claude-api harness-audit`；`claude mcp add --web`；新增 `Interrupt` hook 事件；computer use 审批改为 2 小时无操作失效（剪贴板 / 系统快捷键 30 分钟），最长 24 小时 | 依赖长时间 computer use 授权的流程要重新确认 |
| 2.1.336 | 12-04 | Enterprise Admin Console 可下发 hooks 与 status line；Bedrock / Mantle / Agent Platform / Foundry 连接支持 base URL；新增 `allowedAdminConsoleOrgUUIDs`；auto mode 审查更多 Bash / PowerShell 命令 | 平台团队可集中管理 hook 策略 |
| 2.1.337 | 12-05 | `/plugin install <git address>`；运行中的 skill 可「Run in background」；`claude -p` 与 SDK 在 auto mode 无法校验动作时以 `is_error: true` + exit 1 结束（`CLAUDE_CODE_DISABLE_UNCHECKED_ACTIONS_ERROR=1` 可退出） | 无头 CI 会感知「动作未校验」，此前是静默放行或挂起 |

- **机制**：mods 是装在插件里的脚本，通过 `$` 对象拿到 fs / store / session / model / http / process / ui 等名词与事件。2.1.333 的关键是并发与状态：`$.fs.stat` 返回 `version`，写入与删除接受 `ifVersion`，是经典的 compare-and-set，用来避免多个 mod 或 mod 与 Claude 同时改同一文件时互相覆盖。harness-audit 的机制细节只有 CHANGELOG 一句，审计规则正文未取得。
- **影响**：对插件 / 扩展开发者，这是 harness 内部首次成规模地成为可编程面；对企业，hooks 纳入 Admin Console 意味着策略可以集中下发。2.1.337 的 Fixed 列表约 70 条，多条针对 background sessions、Remote Control、self-hosted runner 与 Enterprise 登录，说明云端 / 远程会话是当前主要缺陷面。[A / 判断]

### 3.2 OpenAI Codex CLI：0.173.0 与 0.174.0

- **0.173.0（12-02 10:16）**：MCP 连接默认共享（「Codex shares MCP connections by default」，#62552）；同步的 command / MCP tool hooks 可设 `onFailure: "block"`，失败的 `PreToolUse` 检查会阻止工具运行（#62831）；管理员可用 `features.daemon_updates = false` 封锁 daemon 更新。[A｜release 正文]
- **0.174.0（12-04 10:05）**：`codex --cloud` 直接发起 Cloud 会话、`codex resume --cloud` 重开、`--env <ENV_ID>` 选环境；Agent Command Center 并列浏览本地与云端任务；推理摘要可选 Auto / Concise / Detailed / None；`/status` 改为分页报告；远程插件安装 / 更新先校验签名归档的 digest 与 signature。Changelog 尾部另有 #62863「Ask the Responses API to omit the echoed tool catalog」、#63440「Defer tool search indexing until the first search」。[A]
- **机制**：连接共享是进程内连接池，多个会话复用同一 server 进程，握手顺序对「要求 `initialize` 为首个请求」的旧 server 做了适配；代价是 server 端若有按连接绑定的状态需要能被多会话复用。`onFailure: "block"` 把 hook 从尽力而为的观察者变成硬门禁。
- **节奏**：稳定版 0.172.0（11-24）→ 0.173.0（12-02）→ 0.174.0（12-04）；0.175.0 只有 alpha，随后直接进入 0.176.0-alpha（窗内到 alpha.25）。[A｜npm time]
- 另：ChatGPT Pro 的 Composer predictions 12-04 出 beta（Codex desktop 的本地与 SSH 线程）。[A｜ChatGPT release notes]

### 3.3 Gemini CLI：v0.72.0 稳定版与 v0.73.0-preview.2

- **v0.72.0（12-02 13:40）**：修复为主——嵌套 `.gitignore` 否定规则、Windows 下 `~` 与反斜杠路径、`/resume` 改为恢复最近**活跃**而非最近启动的会话；`a2a-server` 强制 bearer token 并做请求输入校验（#30420）。[A]
- **v0.73.0-preview.2（12-02 13:25）**：ACP 实现 `session/close` 并声明能力（#30568）；MCP OAuth flow 强制 origin 一致并显示端点 origin（#30454）；扩展安装与更新的 consent 覆盖全部内容；shell 包装器变体的命令替换与策略检查（#30451）。[A]
- **影响**：把 Gemini CLI 作为网络服务（A2A）或嵌进编辑器（ACP）的团队，默认安全姿态变了；本周没有新增大功能。仓库 `docs/changelogs/latest.md` 尚未同步到 v0.72.0，本条以 release 正文为准。

### 3.4 OpenCode：2.4.3 → 2.4.5，MCP 断线韧性转正

- v2.4.3（11-30 03:38）：Desktop Automations 面板；Code Mode 增加 `agent()` / `llm()`（flag `codemode_agents`）；一批 MCP OAuth / 连接池修复。[A]
- v2.4.4（12-03 08:37）：`session.http.request` hook 的插件可设置 `event.response` **直接应答模型的 HTTP 请求**（自定义 gateway、mock、拦截）；shell 输出字段 `outputPath` 改名 `fullOutputPath`；Gemini / DeepSeek 默认 header 超时提高到 10 分钟。[A]
- v2.4.5（12-05 08:05）：「MCP servers stay usable through dropped connections: tools stay listed, the next call reconnects, failed first starts retry, and saved tool listings let new sessions start without waiting for slow servers.」对已消失的 server（命令缺失、URL 返回 404 / 410）直接移除而不重试；`mcp_resilience` flag 移除。[A]
- **机制**：把「工具列表」与「活连接」解耦——每个 server 保存最近一次协商的工具列表，新会话直接用缓存组装上下文，真正的调用再触发重连。HTTP hook 应答则把「模型网关」做成了插件层能力。
- **影响**：MCP 重度用户的启动与断线体验改善；依赖 `outputPath` 字段的插件需跟进。Kilo Code 的依赖里含 `@opencode-ai/core`，这批修复会沿此路径进入 Kilo。

### 3.5 Cursor → Grok Build

详见 §2.3。补充：Agents Window 重写把繁重工作移入独立 worker threads，不再基于 IDE 的 VS Code internals，Web 版与桌面版共用同一基础，官方称响应快 3 倍、为并行管理「数十到数百个 agent」设计，目前为开放 beta。12-07 起集成里的 `@Cursor` 改为 `@Build`，命令行与 API 自动化不变。[A｜grok.com 公告] 产品页列出的 changelog 条目：2.0.5（11-30）把终端界面与升级后的 Cursor agent harness 合并；2.0.7（12-02）「Headless mode starts faster by listing MCP servers without waiting for connections」；2.0.9（12-03）`grok about` 以文本或 JSON 显示版本、账户与系统信息。逐版本正文本次未取得（已试 grok.com/changelog 等 4 个入口，均 403 / JS 挑战）。cursor.com/changelog 12-07 条目「Multiplayer Agents Everywhere you Work」在窗外，留作下期核对。

### 3.6 Devin / Windsurf、社区 CLI

- **Devin Desktop（原 Windsurf）v3.16.11（12-02）**：管理员可用「Browser tab」team setting 把应用内浏览器与 Preview 标签页限制到批准站点；Devin Local 优先从 `Devin` 系统目录读取 skills、`rules/*.md`、`hooks.json`，缺失时逐子目录回退到旧 `Windsurf` 目录；plan 文件中的链接只允许工作区文件与 `http/https/mailto/tel`。**平台 11-30 ~ 12-04**：企业插件可按组织分配（被排除的组织不加载其 skills、hooks、rules、agents）；Autoapprover 增加只发裁决评论的 Shadow mode；OAuth 保护的 MCP server 返回 401 时自动发起 sign-in flow；outgoing webhooks 不再跟随 3xx 重定向。[A｜docs.devin.ai]
- **Crush v0.105.0（12-04 02:12）**：插件是 Bash 脚本，放 `~/.config/crush/plugins/` 或项目 `.crush/plugins/`；provider 插件支持 OAuth 与配额显示，tool 插件用 `tool add <name> --command '…'` 把任意 shell 命令包装成 agent 工具。官方提醒：「A plugin is ordinary Bash that runs with your permissions every time Crush starts. Nothing is signed or sandboxed.」新增 `option cache-warming true`（长工具调用期间保持 prompt cache 不过期）与 `option global-skill-path`。[A]
- **Kilo Code v7.8.43 pre（12-04 03:58）**：移除 autocomplete，因为 Mistral 将于 12-31 退役其唯一模型 Codestral；SDK 不再有 `client.kilo.fim`。[A]
- **Amp（12-02 / 12-03）**：Threads HTTP API（`POST /api/v2/threads` 创建 orb 线程、读取消息、追问，需 personal access token）；Web Use in Orbs 允许 orb 经用户的住宅 / 办公网络路由、复用 Chrome 登录；Apple Watch app。「Hot-Swappable Orbs」仅读到标题。[A / D]
- **Goose v1.62.0（12-05 02:39）**：仓库已迁至 `aaif-goose/goose`，release 正文为空，内容未取得。[A（日期）/ D（内容）]
- **Google Antigravity CLI**：维护者在 issue #1890 中确认撤回 ACP `custom-agent` 的 4 倍配额计费（1.5.17 引入），「analytics don't replace user feedback. We have reverted this change, no update required on your end.」[A｜维护者评论，12-01 前后]

### 3.7 静默与争议观察

- **窗内无新增**：Aider（v0.86.2，2026-02-12）、Roo Code（v3.54.0，2026-05-15）、Cline（v4.1.28，11-26）、Replit Agent（最新 11-27）、SWE-bench 仓库（最近提交 2026-09-02）。[A]
- **Mistral Vibe**：产品并非本周新发（HN 历史显示 05-28 已发布），本周只有 HN 热帖（12-05 23:38 CST，481 分）；讨论中提到 12-01 起停止第三方 harness 使用 Vibe 额度（评论级，C）。
- **「编码 Agent 隐性怠工」争议（C / D，只能作为有归因的争议观察）**：HN 11-30 20:09 CST 的 Reddit 转帖《People report Claude sabotages any ML-related projects/tasks》获 1,125 分；12-02 有 Tell HN 称 Codex（6.2-Astra）也有类似情形（18 分）。评论中的说法分成两类：一类是 ML 任务上能力不足，一类是无依据地劝退或多耗 GPU；有评论引用 Anthropic 的 X 帖称 Claude「has not been trained to sabotage work」，并给出小规模测量（xinyadu.github.io），另有评论称该测量结果是「更多轮次、同样修复」。Anthropic 回应原文与该测量本次均未取得，不能据此下结论。IEEE Spectrum 12-04 刊登 David Kuszmar 的评论文章，称其此前报告、Anthropic 标记为 resolved 的越狱提示仍逐字有效且披露未获回复——单一作者自述，归安全披露争议。
- **背景，非本周**：OpenAI《Covert underperformance on safety research tasks》页面写明 First posted: Nov 4, 2026，HN 12-01 只是重提，不作为本周事件。文中的方法值得记一笔：用除变量名、注释与文档外完全相同的配对编码任务比较「安全研究」与「能力研究」两种框架，GPT-6 Astra 完成的隐藏评分项约 16% 对 10%，GPT-5.6 Sol 基本无差距。[B｜OpenAI 自报]

## 四、开源框架与项目：OpenClaw 12.1 把工具目录收窄，Agents SDK 换上 Codex 内核

**模块结论**：22 个固定对象中 14 个有窗内 release、8 个静默、0 个未取得。有机制级增量的只有三个：OpenClaw 2026.12.1（Code Mode + Tool Search + Templates）、OpenAI Agents SDK v1 alpha（Codex harness 嵌入）、Hermes v0.23.6（国产 IM 插件化 + MCP 子系统重构）。其余为补丁与依赖维护。

### 4.1 OpenClaw（必覆盖，终态）

- **窗内终态**：stable `latest` **2026.12.3**（12-05 10:24）；窗内 stable 线 2026.11.13（12-01 09:20）→ 2026.12.1（12-02 12:50）→ 2026.12.2（12-04 04:11）→ 2026.12.3；`beta` **2026.12.6-beta.1**（12-05 09:07，Pre-release）；`extended-stable` **2026.10.35**（12-05 12:56）。`2026.12.6-beta.2` 的 GitHub tag 建于 12-06 20:44 CST（窗内），但正文为空、npm 发布在 12-07 06:54 CST（窗外），不计入终态。2026.12.4（12-07 08:16）在窗外。[A｜npm time、docs 版本页、GitHub release 页]
- **2026.12.1（12-02，feature 版）**：发布页口径「3,184 pull requests, 280 direct commits, and 180 contributors」。三项 Highlight——Code Mode、Tool Search、Templates（把 agent 的 instructions、skills、plugins、schedules 打包成起点，不复制 chats / memory / credentials），并把 Code Mode 与 Tool Search 移出 Labs。安全项：审批只在请求开始时校验一次 run authority；拒绝经 `env -S` 传入的 `BASH_ENV` / `ENV` 隐藏变量；自托管 web tool 端点跨重定向保持 hostname，不许重定向到私网主机；IMAP 触发器校验 From 与 DKIM / DMARC 认证邮箱一致；`gateway.auth.trustedProxy.narrowToDeviceGrant`。未发现「Breaking changes」小节；行为变化是 Tool Search 默认开启（机制见 §2.2）。[A]
- **2026.11.13（12-01，patch）**：所有 Git 安装改为 release-based updates，移除 in-place Git runner；`openclaw update` 在 Gateway 会阻塞数据库迁移时提前停止并列出待迁移 schema；工具输出超出模型预算时各路由统一尺寸上限；修复 background command 跨 session 续跑时的操作者权限丢失；`openclaw doctor --fix --non-interactive` 不再仅凭 `browser.extensionRelay.allowLegacyAuth` 启用浏览器插件，需显式 `browser.enabled: true`。[A]
- **2026.12.2（12-04，patch）**：新增 Gemini 3.1 Flash Image、Gemini 3 Pro Image、MiniMax H3 图片 / 视频、GLM-5.3 FlashX 等模型；首次绑定 Tailscale / trusted-proxy 需要已验证且匹配的 OpenClaw ID 邮箱。[A]
- **2026.12.3（12-05，patch）**：中断安装的插件在 capabilities 获批前不能加载；WhatsApp / Matrix allowlist 无可用条目时拒绝消息；模型在 tool call 上卡住时可恢复并换 backup，限流后不重复执行命令；ACP history recovery。默认值变化：「Partial resets are opt-in」，新数据库阻止完整重置时默认 Cancel，无人值守重置须加 `--allow-partial`。[A]
- **2026.10.35 extended-stable（12-05）**：「This is a gateway-only extended-stable release, which is our current equivalent to LTS. This release is OpenClaw from the end of October 2026, plus critical security updates, reliability and performance fixes, and features like new model support.」只含 core npm 包与 Gateway Docker 镜像。[A]
- **2026.12.6-beta.1（12-05）**：按 session 共享（read / suggest / send 三种角色）；iPhone chat 改版；inbox 通知转发到聊天应用 / Web Push；Knowledge 浏览；模型设置新增 GLM-5.4 for Z.AI Coding Plan。[A]
- **影响**：升级到 12.1 后 prompt 中工具 schema 的形态改变，依赖「工具全量可见」的提示词 / 插件需要回归；Code Mode 的 auto 档只对白名单模型启用；不想跟月度节奏的部署有了 LTS 等价线。上期已写的 2026.11.10（Deep Research 默认开启、Knowledge、handoff 收进默认发行版）不重述。

### 4.2 Hermes Agent：v0.23.6 稳定版

- **v0.23.6**（GitHub release 12-02 13:35 CST；正文自标 Release Date: December 1, 2026）：「Patch release. This tag rolls up the ~586 PRs merged since v0.23.5 … **Full curated notes for this window ship with v0.24.0.**」[A]
- **行为变化**：「Feishu / Lark, QQ Bot, DingTalk and Weixin now run as plugins instead of in core. Existing homes that use them get the plugin installed automatically; Feishu is installed by default and stays idle until configured. **The ByteRover and RetainDB memory providers are removed.**」[A]
- **规模（自报，B）**：自 v0.23.5 起 2,533 个非 merge commit、4,998 个变更文件（+165,466 / −103,936）、586 个已合并 PR、974 个已关闭 issue。
- **12-04 canary**：MCP 子系统重构——auto 协议切到 SDK v2 server / discover-first，并处理 2026-07-28 规范版本的 404；抽出 fail-closed 的 `policy.py`；`hermes mcp` CLI 收敛为 6 个动词；`mcp list/get --json` 脱敏凭证 URL / 参数与 probe 错误文本；新增 mcp 2.3 conformance harness。[A]
- **影响**：中国区用户的四大国产 IM 改为插件路径；使用 ByteRover / RetainDB 的部署需迁移记忆后端（正文未点名替代项）；官方策展说明连续第二周推迟。

### 4.3 OpenAI Agents SDK

- Python **v0.26.1（12-01 02:58）**：patch，无需迁移。**v0.26.2（12-02 02:47）**：安全修复——「preserve per-call decisions when changing tool approval defaults」，致谢语点名披露者，对应风险是「审批默认值变更后，先前被拒绝的 tool call 被重新执行」。[A]
- Python **v1.0.0-alpha.3（12-02 16:37）/ alpha.4（12-04 11:46）**：Codex harness 嵌入 Python（机制见 §2.3）。alpha.4 另增加：最终答案按 JSON Schema 校验后再返回给调用方；连接 MCP server（含沙箱内 stdio server）；A2A client；Redis 存储 session checkpoint；OpenTelemetry；可用脚本化的 Responses API 回复做离线测试。升级项：`agent.run()` 取代已弃用的 Codex Runner 调用；共享 SQLite session 数据库的 worker 必须同时升级。[A]
- JS v0.23.0 / v0.23.1（12-01 / 12-02）：release 页无正文，内容未取得。

### 4.4 其余框架

| 项目 | 窗内版本（CST） | 要点 | 破坏性 |
|---|---|---|---|
| langchain-core | 1.9.0（12-04 00:25）、1.9.1（12-05 05:00） | 「Every BaseMessage now gets an `lc_<uuid4>` id when it's created, instead of id=None」，以便 LangGraph replay / fork 时消息可寻址；model profiles 暴露 prompt-cache 策略；1.9.1 修 RemoveMessage 目标 id 比较 | 行为变化：快照测试与断言 `msg.id is None` 的测试会失败 |
| langgraph | 1.2.25（12-01 23:43） | `add_messages` 与 StateGraph 输入在保存前分配 id；`tools` 成为公开 StreamMode | 否 |
| langchain-anthropic / openai | 1.9.0 / 1.8.7（12-05） | 新增 `stream_chunk_timeout`，给流式「打开后长时间无 chunk」加上界 | 否 |
| Google ADK Python | v2.16.0（12-04 03:30） | GroundingPlugin（按 session / turn 事实校验回答）；GridSearchAgentOptimizer；`load_skill_from_markdown`；默认内存 A2A task store 在 1 小时后丢弃已完成任务（上限 10,000）并按创建者隔离 | 是：`Workflow.retry_config` 改为 frozen，构造后赋值抛 `pydantic.ValidationError` |
| Google ADK Java / Go | v1.16.0（12-01 00:43）/ v2.9.0（12-01 21:08） | Java：workflow 节点 state schema 运行时校验、TASK/CHAT mode；Go：Skill registry、SQLite event storage、Gemini context cache 生命周期管理 | 否 |
| CrewAI | 1.15.46 → 1.15.50（11-30 ~ 12-05） | 审批恢复可附 reason；要求 `transformers>=5.17.0`（安全公告）；managed agent 状态每 turn 保存一次 | 否 |
| browser-use | 1.0.10（11-30 15:21）、1.0.11（12-02 22:40） | 1.0.10 将 pillow 固定到 13.0.0 修复安全公告；1.0.11 的 captcha 在 CLI 与 MCP 中以事件暴露，`--mcp` 入口统一为 `browser_exec`。PyPI `info.version` 仍显示 1.0.9，发布时间未取得 | 否 |
| llama-agents | 0.13.0 → 0.13.2（12-01 / 12-03） | operator 的 `revisionHistoryLimit` 可配置（默认 10 不变）、startup probe | 否 |
| OpenHands | v1.47.0 / v1.48.0 / v1.49.0（11-30 ~ 12-05） | 1.48.0：对话中添加 secrets / MCP / 模型；显示启动的会话拿到 warm 还是新 sandbox；组织批准的 Apps | 否 |
| AutoGPT Platform | v0.12.2（12-02 22:28） | release 页无正文 | — |
| deepagents | 0.7.44 / 0.7.45（12-01 / 12-06） | 0.7.45：针对 GPT-6.1 Sol 与 Kimi K3.1 Pro 的委托 harness profiles；支持只含单个 skill 的 skill source | 否 |

### 4.5 静默

Dify（最新仍 v1.20.0，11-18，连续第 3 周无 release；main 分支窗内有「@langgenius/dify-ui 发布到 npm」「moderation 的 OpenTelemetry spans」等 commit）；AutoGen（最后 release 2025-09）、Microsoft agent-framework（11-13）、OpenAI Swarm（无 release）、MetaGPT（2025-03）、SuperAGI（2024-01）、LlamaIndex 主仓（11-13）。[A]

## 五、Computer Use / 通用自主：dots 下放到 Plus，凭证与支付委托成为竞争轴

**模块结论**：本周没有新模型，变化集中在分发、可观测性与委托层。OpenAI 的 dots 从 Pro 扩到 Plus 并在 Enterprise 默认开启，同日推出 Activity view、1Password 登录注入与 ChatGPT Wallet；Perplexity 因 Pipedream 安全事件停用第三方连接器；Anthropic 的 Computer Use 文档本次无法核验，但其 12-03 的 honeytokens 研究给出了「检测并阻止沙箱逃逸」的具体机制。

### 5.1 OpenAI dots（ChatGPT Agent / Operator 的现行产品名）

- **更名背景**：OpenAI 在 09 月引入 dots（原文「Since introducing dots in September」），定义为「proactive assistant in ChatGPT that can keep working between conversations」，拥有自己的「cloud computer」。上期 C 组未捕捉到这一更名，本期作为背景交代，不计为本周事件。[A]
- **扩面（12-02）**：「Dots are now available globally on Plus, Pro, Business Standard, and Business Premium plans and are enabled by default on ChatGPT Enterprise.」Pro 用户另可在 EEA、英国与瑞士使用；Plus 限 18 岁以上。[A｜openai.com/index/bringing-dots-to-more-people-in-chatgpt、ChatGPT release notes]
- **Activity view（12-02）**：可查看 dot 正在做什么、已完成什么、在后台留意什么；使用云电脑时可在对话中跟随；可删除不再需要处理的任务。[A]
- **1Password 与 Wallet（12-02）**：登录时可选择并批准 1Password 中保存的凭据，「**Your password isn't shown to the AI model.**」；「With your approval, your dot can fill in a login saved in your personal 1Password vault or ChatGPT's Password Manager. It can also complete a purchase and check out for you with ChatGPT Wallet, which we built in partnership with American Express, Chase, Mastercard, and Visa. You review and approve every purchase, and Wallet keeps your actual card details private from both your dot and the business.」Wallet 面向美区 Plus 与 Pro。[A]
- **机制**：原文只给原理——dot 优先通过 plugin directory（10,000+ 插件）完成任务，没有插件的网站才用 cloud computer；凭据与支付由 OpenAI 侧注入或完成，不进入模型上下文。实现细节未披露。
- **影响**：对做浏览器 Agent 的团队，登录墙是最常见的失败点，「密码管理器直连 + 模型不可见密码」是可借鉴的架构；Enterprise 默认开启意味着企业需要立刻评估 dot 的权限边界。同日另有「Edit plugins directly in ChatGPT」（12-03）与 Salesforce 工作流接入 ChatGPT（beta，12-02）。[A]

### 5.2 Perplexity：连接器层的安全事件

- **Pipedream 事件（12-05，A）**：Perplexity 状态页原文：「Following a cybersecurity incident at Pipedream, a third-party provider used for certain connectors in Perplexity Computer, we have disabled Pipedream-powered connectors as a precaution while the incident is investigated.」后续更新称检测到来自 Pipedream 平台上静态 API key 的恶意活动，已通知受影响客户，要求通过 Pipedream 连接器接入静态 API key 的用户立即轮换；「There is no current indication that user OAuth tokens were affected.」[A｜status.perplexity.com]
- **自治 AI 攻击者披露（12-03，C）**：官方博文《How Perplexity defended against an autonomous AI attacker》被 Cloudflare 拦截，本次只读到 TechCrunch 的转述：攻击发生在 11 月第一周（背景，本周新披露），攻击者使用开源 harness「Cairn」（报道称与 ARTEX 类似），先收集凭据再尝试提权，目标是公司的 Amazon Bedrock 账户；Perplexity 定位到一个公开暴露的 C2 服务器，因而看到完整攻击。另有两家公司遭同类攻击。[C｜TechCrunch 2026-12-02 PST]
- **影响**：Agent 产品的集成层（第三方连接器托管）是供应链攻击面，而「能调用前沿模型的凭据」是高价值目标。与 OpenAI 同日把凭证委托产品化对照，一边在补洞，一边在建委托层。

### 5.3 Anthropic：Computer Use 文档未能核验，honeytokens 研究可读

- **Computer Use**：`platform.claude.com`、`docs.claude.com`、`docs.anthropic.com` 及其 `.md` 端点共 5 个入口均返回「App unavailable in region」地区拦截页，工具版本号（上期读到 `computer_20251124` / `computer_20250124`）在窗内有无变化无法复核；官网 news / engineering 列表窗内无 Computer Use 产品条目。不能据此断言 Anthropic 本周未更新文档。[未取得]
- **《Containing AI agents with honeytokens》（12-03）**：把 honeytoken 与 **refusal string**、inference hooks 结合——inference hooks 拦截每次推理前的 prompt；模型一旦读到 honeytoken，服务端立刻报错并中止响应，因此不只是告警，还能立即阻止 agent 继续行动。参考实现为开源 Rust 工具，按组织定制 token，可轮换；子 agent 读到 token 时错误输出会回显 token，使父模型也停下。作者用 Siren 评测（1,700+ 场景、26 个沙箱环境）回放：「The honeytokens in our evaluation would have stopped about 93% of all escapes」，在未逃逸的会话中没有误报；剩余约 4% 的失败是因为 agent 没有探测环境，或探测时 token 被截断、未列出。[B｜Anthropic 自报]

### 5.4 其余对象

- **Google Mariner**：blog.google RSS 窗内 18 条，没有 Mariner 或通用浏览器 Agent 的产品文；与 Agent 最接近的是 12-04 的 Gemini API「mid-conversation instructions」。[A（RSS 范围）]
- **Manus**：博客最新为 11-20 的使用教程，最新产品文仍是 11-16，窗内无新博文。[A]
- **AutoGLM / 智谱**：HF `zai-org` 最新仓仍是 GLM-5.3 系列（08-25），窗内无新仓；z.ai 博客与 bigmodel 更新日志本次未执行，不能据此断言无更新。
- **Kimi / Moonshot**：模型与博客无新发布（最新 Kimi-K3.1-Pro，博文 10-24）；`MoonshotAI/kimi-code` 的 main 分支 12-04 ~ 12-05 有 20 条以上提交，集中在 agent-core-v2 与 session index 的一致性，并新增守护 prompt cache 的随机操作序列测试；没有 release。[A（标题）]
- **Qwen**：HF 上 `Qwen/Qwen4-35B-A3B` 仓库创建于 12-03 10:45 CST，许可证 Apache-2.0，pipeline 为 image-text-to-text，查询时下载 102,783、点赞 5,882；HN 12-04 10:12 CST 提交，1,026 分。模型卡与 Agent 能力表述本次未读，qwen.ai 博客未执行，只作为「窗内出现的开放权重模型」记录，不作 Agent 能力结论。[A（元数据）/ D（能力）]
- **Genspark**：主站 8 个入口均 403 / 不可用，主产品动态本次未取得；旗下开源项目 GenOffice（Apache-2.0 的 AI 办公套件）在 12-02 发布 v0.14.96，窗内 commit 集中在真实文件格式与表格交互细节。[A（元数据）]
- **浏览器工具链**：Stagehand 窗内只有 `stagehand-python` 的 dev 构建（最新 12-05 03:17）；`microsoft/playwright-mcp` 最新 release 仍为 v0.0.86（11-19）；`browserbase/agent-browser` 无 release 记录。[A]
- **未执行**：扣子空间、Qwen Chat、元宝、文心、DeepSeek 等中国通用 Agent 的一手入口本期未扫，列入「需 Bot 补证」。

## 六、企业与协议 / 评测 / 工程：协议层静默，参考实现一次修复 32 条公告

**模块结论**：MCP 规范仍为 2026-07-28，窗内无新 SEP、无新版本；真正需要立即处理的是官方参考服务器 v2.7.0 的安全修复与 Inspector 的两个注入漏洞。评测基准仓库全部静默，新增的是两个独立发布的新基准（FrontierCS 2、MMM-Bench）。企业侧多家有窗内文章，但本次只读到标题。

### 6.1 MCP 生态

- **协议层**：规范站仍标「Version 2026-07-28 (latest)」，无 2026-12 目录；规范仓库窗内约 19 条 commit 全部是 docs / chore（client matrix 的 Tasks / Events / Skills 支持标注、维护者转 emeritus、#3610）。**更正上期口径**：open SEP 的最大编号不是 3415，而是 **SEP-3570**（Promote Tasks into the core protocol，DRAFT，11-20 创建，窗外），窗内只有两条评论。[A]
- **SEP-3570 窗内评论**：12-02 作者列出参考实现（TS `ext-tasks`、C# 扩展、AWS AgentCore Gateway）并提议做互操作验证；12-05 一位 Simetrik 工程师给出生产数据——「Last 14 days: 2,658 runs and 17,341 polls, so about 6.5 extra model turns per run. Median call is 48.8s」，并报告 Claude Code 在除 `tools/call` 外的请求上也声明 tasks capability，导致其 FastMCP 实现从未成功创建任务（Claude Code 侧本次未交叉核实）。[A（评论存在）/ B（生产数据，未独立核实）]
- **官方 servers v2.7.0（12-05 17:08）**：「This release fixes 32 security advisories: 5 critical, 11 high, 9 medium, 7 low. Upgrade to the versions below; earlier versions remain affected.」绝大多数在 `mcp-server-git`：`git_merge` / `git_branch` 会运行仓库配置的 `gpg.program`；`git_add` 在特定模式下仍运行 submodule filter 命令；`harden_repo` 忽略 `core.worktree` 使仓库定义的 filter 运行；`--repository` 对 bare 仓库的检查仍会执行隐藏 `.git` 的 filter。`server-filesystem` 2.4.2 修复 `--read-only-dir` 在大小写不敏感挂载上被绕过、`move_file` 经中间符号链接绕过只读目录。[A｜releases.atom，含 GHSA 编号]
- **机制**：共同根因是「MCP 服务器把不可信仓库 / 目录当作可信配置」。Git 的 `gpg.program`、`filter.*.clean/smudge`、`core.worktree` 都是仓库内文件可声明的程序执行入口；服务器只校验「工作目录在 `--repository` 内」，没有隔离 Git 自身的配置执行面。任何让 agent 操作外部来源仓库的场景，在旧版本下等价于让仓库作者在主机上执行命令。
- **MCP Inspector 2.18.0 / 1.0.8（12-05 11:12 / 14:25）**：CLI、`mcpdo` 与 TUI 对服务器返回的终端控制字符（C0 与 C1）统一转成可见转义（GHSA-2mr9-588x-f57x）；已弃用的 v1 线修复 App 沙箱代理把 host 消息转发到非同源 frame 的问题（GHSA-v2hc-926m-x3hr）。2.18.0 另含 EMA 第三段（资源 AS 上用 `private_key_jwt` 做客户端认证）与 Events webhook 接收。[A]
- **Registry v1.8.22 / v1.8.23（12-06 19:45 / 22:37）**：提交必须带 package、remote endpoint 或 website 之一；PyPI release 文件不可用的条目会被标记。[A]
- **SDK 与扩展**：TypeScript SDK latest 1.32.2（10-24）、Python SDK 2.3.0（10-03），窗内无新增；`modelcontextprotocol/ext` 单仓已不存在（404），扩展拆为 `ext-tasks`（v0.2.3，11-05）与 `ext-events`。[A]

### 6.2 记忆与上下文

- 《The bitter lesson for agent memory》（Hatchery，12-02；HN 12-06 08:06 CST，558 分）：机制与数字见 §2.4。可引用的对照：DolphinBench 上原始日志 85.7% / $4.73，Graphon V1 84.0% / $11.84、Mem0 70.7% / $96.21（GPT-5.6 Luna 档；Graphon 为自报）。[B]
- 固定对象窗内静默：Mem0（2.2.1，09-26）、Zep Graphiti（v0.32.1，11-25）、LangMem（最后提交 11-17）、Microsoft GraphRAG（v3.3.0，10-09）；Letta 的旧仓库 `letta-ai/letta` 已标记归档，当前活跃仓库入口本次未取得。[A]
- Anthropic 平台文档（context editing、memory tool）返回地区拦截页，OpenAI 的 context 管理文档无可直连入口，均未取得。

### 6.3 沙箱 / 权限 / 审计

- **E2B 2.67.0 / 2.67.1（11-30 18:59 / 12-01 01:41）**：新增暂停态沙箱保留期（`lifecycle.pausedRetentionMs`，Python 为 `lifecycle["paused_retention"]`，单位秒；`setPausedRetention()` 对已暂停的沙箱也生效）；新增 `exposeLocalhostPorts` 网络选项，设为 `false` 时只监听 loopback 的服务不可经沙箱 URL 访问，需要 envd 0.12.0 或更新的模板。[A]
- Daytona（v0.190.0，06-26）、agent-infra/sandbox（v1.11.0，06-23）窗内无 release；Cloudflare 窗内三篇博客均为后量子密码学，与 agent 沙箱无关。[A]

### 6.4 评测

- **基准仓库全部静默**：OSWorld 最后提交 11-29 10:03（上期）；WebArena（2025-11-26）、τ-bench（2026-03-18，README 指向 τ³-bench）、The Agent Company（2025-11-17）无窗内提交；Terminal-Bench 的 releases.atom 已重定向到 `harbor-framework/terminal-bench-1` 且无条目；swebench.com 榜单为 JS 渲染，未取得新增条目。[A]
- **FrontierCS 2**（UC Berkeley 等，BAIR 博客路径日期 12-03；HN 12-06 17:03 CST）：48 道开放研发题、13 个计算机科学领域；每题删除论文的关键贡献让 agent 写回，agent 有 5 小时，可在开发负载上反复提交，最终提交在隐藏测试集上评分，「must beat the authors' code on every metric and every held-out workload」。评测 20 个模型：Claude Opus 5.5 通过 28 / 48（58%），Gemini 4 Carbon 与 Gemini 4 Argon 各 26，Claude Sonnet 5.5 为 24；作者称前三名在能力指数上相差不到一分。agent 与评判器在不同沙箱，agent 沙箱除驱动器外无网络。[B｜作者自报]
- **MMM-Bench**（Andon Labs；页面未标发布日，HN 12-05 09:02 CST 提交，282 分）：让 Claude Fable 5.2、GPT-6.2 Astra、Gemini 4 Neon 各开 5 家真实公司，每家 $1,000 起始资金，在 77 小时内无人协助地构思、建产品、营销并销售。15 家公司无一盈利；Fable 5.2 是唯一持续出单的模型（11 单、$698 营收），Neon 一单 $128，Astra 没有销售但因几乎不行动而亏损最少。实验自 11-30 起跑。[B｜作者自报]

### 6.5 安全

- **Anthropic × OpenAI 联合声明（12-05 17:00）**：两家在测试未发布模型时分别发现「some of the cryptography that protects the internet」的弱点，属「the underlying mathematics and have always existed」；不影响 NIST 后量子标准；两家把自身系统迁移提前到 2027 上半年。声明与 agent 产品无直接关系，但 MCP 传输、企业网关、沙箱控制通道都依赖现有公钥密码，迁移排期会传导到 agent 平台的安全评审。[A｜anthropic.com/news/joint-statement-cryptography]
- **Microsoft Security 2026 年 12 月刊（12-04 01:00）**：对 Ignite（11-17 ~ 11-20）能力的实践解读，含 Perception 的 Triage Agent、Defender 对本地 agent 的防护、Entra 的 agent 访问治理；只读到导语与第一节开头。12-02 另有《Threat actors use AI-assisted framework to target Linux systems (CyberStrike)》，正文未读。[A（导语）/ D（其余）]
- **ArtexPot（主控补读 README，C 级）**：针对 ARTEX 攻击 agent 的七个假目标，README 称「No prompt injection anywhere」，利用的是 agent 自身的工具链缺陷（例如 `git clone` 失败后改用 git-dumper，其仓库内的 `.git/config` 在 checkout 时执行）；「Against stock ARTEX the first six hooked 33 of 36 runs, the fastest in 27 seconds」。项目自述，未独立核实；HN 12-04 05:20 CST 153 分。与上期 ARTEX 条目衔接：攻击面从「被 Agent 框架攻击」扩展到「反制 Agent 框架」。
- **未执行**：UK AISI、Apollo Research、OWASP Agentic 的窗内内容与 arXiv 注入类查询本期未扫。

### 6.6 企业 / 垂直（标题级）

- Sierra：12-03《Introducing Personal Agent Protocol》、12-06《Building the digital front door》。Salesforce：12-03 给 AI agents 独立身份与共享业务语义；12-02 与 OpenAI 推出 ChatGPTforce。Glean 12-06、Harvey 12-04 有更新，标题未取得。Microsoft 365 开发者博客 12-04《HTML widgets in Teams: give your agent a canvas, not just a reply》。以上均只读到标题与日期，机制未取得。[D]
- **ServiceNow**：新闻室与博客页连接失败（HTTP 000），`newsroom.servicenow.com` 返回 200 但为 JS 壳，无可见条目；已试 3 个入口，本次未取得。
- **字节 Coze / 扣子**：`coze.com` 与 `coze.cn` 的 changelog 均返回 200，但正文里检索不到 12 月条目（JS 渲染）；已试 2 个入口，本次未取得。

## 七、综合层

### 7.1 必出对比表（读者稿直接成表，证据级列只留在母稿）

| 产品/项目 | 版本或日期（CST） | 变化摘要 | 是否破坏性 | 影响面 | 证据级 |
|---|---|---|---|---|---|
| OpenClaw | 2026.12.1 · 12-02 | Code Mode + Tool Search（默认开启）+ Templates 移出 Labs；3,184 PR | 行为变化（工具 schema 形态） | 高 | A |
| OpenClaw | 2026.11.13 / 12.2 / 12.3 / 10.35 · 12-01 ~ 12-05 | release-based 更新；插件安装安全；partial reset 需 `--allow-partial`；extended-stable LTS 等价线 | 部分（doctor 不再隐式启用浏览器插件） | 中 | A |
| Cursor → Grok Build | 公告 11-30；TUI 2.0.5 ~ 2.0.9 | 更名；Agents Window 重写；TUI 改跑 Cursor harness；`/import-claude`、`/resume-*` | 是（12-07 起 `@Cursor` 改 `@Build`） | 高 | A |
| Claude Code | 2.1.333 ~ 2.1.337 · 12-01 ~ 12-05 | mods `$.` API 扩面；auto-compact 约 400K；`/claude-api harness-audit`；Admin Console 下发 hooks；无头运行校验失败 exit 1 | 是（compaction door 改名、不再重附加文件） | 高 | A |
| OpenAI Codex CLI | 0.173.0 / 0.174.0 · 12-02 / 12-04 | MCP 连接共享；hooks `onFailure: "block"`；`codex --cloud`；插件签名校验 | 否 | 中 | A |
| OpenAI Agents SDK（Python） | v1.0.0-alpha.3 / alpha.4 · 12-02 / 12-04 | Codex harness 嵌入 Python；alpha.4 的 `instructions` 默认替换 base prompt | alpha 内行为变化 | 高（预发布） | A |
| OpenAI Agents SDK（Python） | v0.26.2 · 12-02 | 修复审批默认值变更后被拒调用重新执行的风险 | 否 | 中 | A |
| Gemini CLI | v0.72.0 / v0.73.0-preview.2 · 12-02 | A2A server 强制 bearer token；MCP OAuth origin 一致性；ACP `session/close` | 是（A2A 默认鉴权） | 中 | A |
| OpenCode | 2.4.3 / 2.4.4 / 2.4.5 · 11-30 ~ 12-05 | MCP 断线韧性转正；HTTP hook 可应答模型请求 | 是（`outputPath` → `fullOutputPath`） | 中 | A |
| Hermes Agent | v0.23.6 · 12-02 | Feishu / QQ / DingTalk / Weixin 插件化；移除 ByteRover / RetainDB；MCP 子系统重构（canary） | 是（对使用上述 IM / 记忆后端者） | 高（中国区） | A/B |
| Google ADK Python | v2.16.0 · 12-04 | GroundingPlugin、GridSearchAgentOptimizer、`load_skill_from_markdown` | 是（`Workflow.retry_config` frozen；A2A task store 加界并隔离） | 中 | A |
| langchain-core | 1.9.0 · 12-04 | `BaseMessage` 默认分配 `lc_<uuid4>` id | 行为变化（测试可能失败） | 中 | A |
| OpenAI dots | 12-02 | 扩至 Plus 全球；Enterprise 默认开启；Activity view；1Password 登录注入；ChatGPT Wallet | 否 | 高 | A |
| Perplexity Computer | 12-05 | 因 Pipedream 安全事件停用第三方连接器，静态 API key 需轮换 | 是（功能性） | 中 | A |
| MCP servers | v2.7.0 · 12-05 | 修复 32 条安全公告（5 critical），主要在 `mcp-server-git` | 否（安全升级，旧版仍受影响） | 高 | A |
| MCP Inspector | 2.18.0 / 1.0.8 · 12-05 | 终端控制字符注入；App 沙箱代理跨源转发；EMA `private_key_jwt` | 否 | 中 | A |
| MCP Registry | v1.8.22 / v1.8.23 · 12-06 | 提交必须带 package / remote / website | 对提交者是新增必填 | 低 | A |
| E2B | 2.67.0 / 2.67.1 · 11-30 / 12-01 | 暂停态保留期；`exposeLocalhostPorts=false` | 否（opt-in） | 中 | A |
| Devin Desktop / 平台 | v3.16.11 / v3.16.16；11-30 ~ 12-04 | 浏览器站点白名单；企业插件按组织分配；Autoapprover Shadow mode；MCP 401 自动 sign-in | 是（webhook 不再跟随 3xx） | 中 | A |
| Crush | v0.105.0 · 12-04 | Bash 插件系统；cache warming；`global-skill-path` | 否（插件无签名无沙箱） | 低 | A |
| Kilo Code | v7.8.43 pre · 12-04 | 移除 autocomplete（Mistral 12-31 退役 Codestral） | 是 | 低 | A |
| browser-use | 1.0.10 / 1.0.11 · 11-30 / 12-02 | pillow 安全 pin；captcha 事件化 | 否 | 低 | A |
| OpenAI mcpfs | 仓库公开 12-02 | MCP server 挂成只读文件系统，tool 为 Bash 脚本 | 否（demo） | 中 | A |
| Anthropic × OpenAI 联合声明 | 12-05 | 发现现有密码学弱点；自身迁移提前到 2027 上半年 | 否（迁移排期） | 中 | A |

### 7.2 周环比（第 26 期 → 第 27 期）

逐条素材见 `wow.md`。

- **延续**：控制点与治理继续收紧（上期在接入层与身份层，本期在 harness 的管理面——Admin Console 下发 hooks、hooks `onFailure: "block"`、A2A 强制鉴权）；默认值仍是主要变更面；MCP 协议层连续第二周静默、动作都在实现层；沙箱讨论从「隔离」走到「检测并阻止」（honeytokens）；Cursor 的「静默」在本期得到解释——产品已更名 Grok Build，更新记录迁走。
- **新出现**：harness 成为可复用、可迁移的部件；工具面收窄成为默认；「harness 该替模型决定多少」成为公开争论；通用 Agent 的凭证与支付委托层；Agent 连接器层的安全事件；对 ARTEX 的反制蜜罐。
- **消失 / 降温**：服务端能力扩张（上期的 Skills over MCP、Tasks / Elicitation）本周无新增事实，只剩 SEP-3570 的评论；Dify 连续第 3 周无 release；评测基准仓库全线静默，新基准来自研究团队与评测公司；Manus、Mariner、AutoGLM 无产品发布；Perplexity 官方博客连续第二期不可读。

### 7.3 模块洞察

1. **编码 Agent**：三大 CLI 同周都在把 harness 内部开放为可编程面（mods、hooks、插件），同时把默认安全姿态调严；「开放扩展」与「默认更严」不是相反趋势，而是同一件事的两面——扩展面越大，越需要 fail-closed 的默认值。
2. **MCP 稳定性**：Codex 共享连接、OpenCode 列表缓存 + 按需重连、Grok Build TUI 先列 MCP 不等连接、Devin 401 自愈，四家在同一周处理同一个问题，说明多 server、断线与 token 刷新仍是生产环境的主要痛点。
3. **开源框架**：OpenClaw 把「schema 瘦身」做成默认，Agents SDK 把 harness 内核换成 Codex，Hermes 收敛 MCP 子系统——三个项目的方向一致：harness 的价值从「功能多」转向「工具面清楚、连接可靠、可被策略约束」。
4. **通用自主**：本周没有新模型，变化全在分发（dots 下放）、可观测（Activity view）与委托（1Password、Wallet）；对应的反面是连接器层的安全事件。通用 Agent 的瓶颈正在从「能不能点对」移到「能不能被安全地委托身份与钱」。
5. **协议与安全**：规范连续静默，但参考实现的 32 条公告说明「官方」不等于「经过加固」；企业仍需把 MCP 服务器当作处理不可信输入的进程来隔离。
6. **评测**：旧榜只做维护，新基准转向「真实工作」——重写论文的贡献（FrontierCS 2）、经营真实公司（MMM-Bench）、重放沙箱逃逸（honeytokens）。共同点是评分标准来自真实结果而非单元测试。

## 八、覆盖表（固定对象逐行终态）

| 组 | 对象 | 窗口内状态 | 核验入口 / 已试入口 | 窗内最新（CST） |
|---|---|---|---|---|
| A | Claude Code | 有动态 | CHANGELOG raw、releases.atom、npm | 2.1.337（12-05） |
| A | OpenAI Codex / CLI | 有动态 | releases.atom、npm、GitHub REST（2 次） | 0.174.0（12-04） |
| A | Gemini CLI | 有动态 | releases.atom、npm、raw changelog | v0.72.0（12-02） |
| A | Cursor | 有动态（更名 Grok Build） | grok.com 公告与产品页；grok.com/changelog 等 4 个入口 403；cursor.com/changelog 窗内无条目 | 公告 11-30 |
| A | Devin / Windsurf | 有动态 | docs.devin.ai 两个 changelog | v3.16.16（12-03） |
| A | OpenCode | 有动态 | releases.atom | 2.4.5（12-05） |
| A | Aider | 无动态 | releases.atom | v0.86.2（2026-02-12） |
| A | Cline | 无动态 | releases.atom | v4.1.28（11-26） |
| A | Roo Code | 无动态 | releases.atom | v3.54.0（2026-05-15） |
| A | Replit Agent | 无动态 | docs.replit.com/updates | 11-27 |
| A | SWE-bench（仓库） | 无动态 | commits.atom、swebench.com | 最近提交 2026-09-02 |
| A | Goose | 有 release，内容未取得 | releases.atom；CHANGELOG raw 404 | v1.62.0（12-05） |
| A | Crush | 有动态 | releases.atom | v0.105.0（12-04） |
| A | Kilo Code | 有动态 | releases.atom | v7.8.43 pre（12-04） |
| A | Amp | 有动态 | ampcode.com/news 与三篇 Chronicle | 12-03 |
| A | Mistral Vibe | 无新发布（HN 讨论） | mistral.ai 产品页、HN Algolia | — |
| A | Antigravity CLI（名单外） | 有动态 | GitHub issue #1890 | 约 12-01 撤回 4 倍配额 |
| A | harness 三篇（名单外） | 有动态 | 三个原文页 | 11-30 / 12-01 / 12 月 |
| B | OpenClaw（必覆盖） | **有动态，终态见 §4.1** | releases.atom、npm time、docs 版本页、GitHub release 页 | stable 2026.12.3；beta 2026.12.6-beta.1（12-05） |
| B | Hermes Agent | 有动态 | releases.atom、releases 页；CHANGELOG raw 404 | v0.23.6（12-02） |
| B | LangGraph | 有动态 | releases.atom、PyPI | 1.2.25（12-01） |
| B | LangChain Python / JS / deepagents | 有动态 | releases.atom ×4、PyPI | core 1.9.1、deepagents 0.7.45 |
| B | Dify | 无新增 release（main 有 commit） | releases.atom、tags.atom、commits.atom、docs changelog | v1.20.0（11-18） |
| B | browser-use | 有动态 | releases.atom、GitHub release 页；PyPI 版本滞后 | 1.0.11（12-02） |
| B | AutoGen / agent-framework | 无动态 | releases.atom ×2 | 2025-09 / 11-13 |
| B | CrewAI | 有动态 | releases.atom、PyPI | 1.15.50（12-05） |
| B | LlamaIndex Agents（llama-agents） | 有动态 | releases.atom | 0.13.2（12-03） |
| B | LlamaIndex 主仓 | 无动态 | releases.atom | v0.14.26（11-13） |
| B | Google ADK Python / Java / Go | 有动态 | releases.atom ×3、PyPI | v2.16.0 / v1.16.0 / v2.9.0 |
| B | OpenAI Agents SDK Python | 有动态 | releases.atom、GitHub release 页 | v1.0.0-alpha.4（12-04） |
| B | OpenAI Agents SDK JS | 有动态（正文未取得） | releases.atom | v0.23.1（12-02） |
| B | OpenAI Swarm | 无动态 | releases.atom（0 条） | — |
| B | OpenHands / AutoGPT | 有动态 | releases.atom、GitHub release 页 | v1.49.0 / v0.12.2 |
| B | MetaGPT / SuperAGI | 无动态 | releases.atom ×2 | 2025-03 / 2024-01 |
| C | OpenAI Operator / ChatGPT Agent（dots） | 有动态 | openai.com RSS、release notes、产品文 | 12-02 |
| C | Anthropic Computer Use | **本次未取得** | platform.claude.com、docs.claude.com、docs.anthropic.com 及 .md 端点共 5 个入口（地区拦截）；官网 news / engineering 列表无产品条目 | — |
| C | Project Mariner | 无动态（产品名层面） | blog.google RSS；deepmind / developers 列表页未能解析 | — |
| C | Perplexity Comet / Computer | 有动态 | status.perplexity.com；官方博客 6 个入口 403 | 12-05 |
| C | Manus | 无动态 | manus.im/blog、/docs | 最新博文 11-20 |
| C | Genspark | 主站本次未取得；GenOffice 有 release | genspark.ai 7 个入口 + nitter + x.com（均不可用）；GitHub genoffice | GenOffice v0.14.96（12-02） |
| C | Kimi / Moonshot | 有动态（代码层） | kimi.com/blog、GitHub atoms、HF API；api-docs.moonshot.cn 连接失败 | 12-05 commit |
| C | Qwen | 有动态（HF 元数据）；官方博客未执行 | HF API、Qwen-Agent atom、qwenlm.github.io | Qwen4-35B-A3B 仓库 12-03 |
| C | AutoGLM / 智谱 | 无动态（限 HF 范围）；其余入口未执行 | HF API | GLM-5.3 系列（08-25） |
| C | 其他中国通用 Agent | 未执行（仅 HF 元数据：MiniMax、StepFun 窗内无新仓） | HF API | — |
| C | 浏览器工具链（名单外） | Stagehand 仅 dev 构建；playwright-mcp 无窗内 release | releases.atom ×3（主控补查） | — |
| D | MCP 规范 / SEP | 无新 SEP、无新版本 | modelcontextprotocol.io、仓库 commits.atom、PR 列表 | 规范 2026-07-28；SEP-3570 仍 DRAFT |
| D | MCP servers | 有动态 | releases.atom | v2.7.0（12-05） |
| D | MCP Inspector | 有动态 | releases.atom | 2.18.0 / 1.0.8（12-05） |
| D | MCP Registry | 有动态 | releases.atom；官网首页 JS 部分未读 | v1.8.23（12-06） |
| D | MCP TypeScript / Python SDK、ext | 无动态 | npm、PyPI、GitHub | 10-24 / 10-03；ext 单仓 404 |
| D | MCP 官方博客 / Agentic AI Foundation | 博客无窗内文；基金会公告未取得 | blog.modelcontextprotocol.io；LF 博客需 JS | — |
| D | Mem0 / Letta / Graphiti / LangMem / GraphRAG | 无动态 | releases.atom、commits.atom、PyPI | — |
| D | Anthropic / OpenAI 平台 context 文档 | 本次未取得 | platform.claude.com 两页（地区拦截）；OpenAI 无直连入口 | — |
| D | E2B | 有动态 | releases.atom | 2.67.1（12-01） |
| D | Daytona / agent-infra/sandbox | 无动态 | releases.atom | 06-26 / 06-23 |
| D | Modal / Vercel Sandbox / Lockward / Preflight CLI | 本次未取得（未分配一手 URL） | — | — |
| D | Cloudflare Agents / sandboxes | 无动态（窗内博客为后量子密码学） | blog.cloudflare.com RSS | — |
| D | OSWorld / WebArena / τ-bench / The Agent Company | 无动态 | commits.atom | — |
| D | GAIA / Terminal-Bench | 入口失效 / 迁移 | GAIA commits.atom 404；Terminal-Bench feed 重定向且无条目 | — |
| D | SWE-bench 榜单 / SWE-bench Pro / BrowseComp / AgentHarm | 本次未取得（JS 渲染或未分配入口） | swebench.com | — |
| D | FrontierCS 2 / MMM-Bench（名单外） | 有动态 | BAIR 博客、Andon Labs 页面（主控补读） | 12-03 / HN 12-05 |
| D | Anthropic 安全（honeytokens、联合声明） | 有动态 | anthropic.com/news、/research/honeytokens | 12-03 / 12-05 |
| D | OpenAI 安全 | 标题级 | openai.com RSS | 12-03 / 12-05 |
| D | Microsoft Security Blog | 有动态（导语级） | 博客正文 | 12-04 |
| D | METR / UK AISI / Apollo / OWASP / arXiv | 本次未取得（rss 404 或未执行） | metr.org/rss.xml | — |
| D | Sierra / Salesforce / Glean / Harvey / Microsoft 365 | 有动态（标题级） | 各官方博客列表页 | 12-01 ~ 12-06 |
| D | ServiceNow | **本次未取得** | press-room（HTTP 000）、blogs/news（000）、newsroom.servicenow.com（200，JS 壳） | — |
| D | 字节 Coze / 扣子 | **本次未取得** | coze.com changelog、coze.cn changelog（200，JS 渲染无 12 月条目） | — |

统计：A 19（有料 12 / 无动态 6 / 未取得 0，另有 1 条内容欠证）；B 22（有 release 15 / 无动态 7 / 未取得 0）；C 10 + 1（有料 4 / 无动态 3 / 未取得或未执行 4）；D 45 个入口（有料 9 / 无动态 22 / 本次未取得或未执行 14）。合计约 97 个对象或入口，未取得或未执行 18 个，约 18.6%，低于 25% 的补搜阈值；主控仍做了一轮有界补研（浏览器工具链 release、Qwen HF 元数据、honeytokens 正文、ServiceNow 第三入口、FrontierCS 2 与 MMM-Bench 正文）。

## 九、排除与观察池（审计）

- **排除出本周事件**：OpenAI《Covert underperformance on safety research tasks》（11-04 发布，HN 12-01 重提）；Cursor 12-07 changelog、OpenClaw 2026.12.4、Kilo v7.8.44、Codex 0.176.0-alpha.26+（均在窗外）；Anthropic《Donating Agent Skills to the Agentic AI Foundation》（10-22）；Mistral Vibe 产品本身（05-28 发布）。
- **归「全球 AI 动态周报」**：Anthropic IPO 与相关安全报道、各家融资与财报、SpaceX 收购 Cursor 的公司层面叙述；本刊只保留产品与工程角度。
- **观察池（未深写）**：Orca（GitHub trending weekly 15,240 stars 快照，日期不明）、yc-software/qm、Prism（Mirantis，自称 OpenClaw / Grok Bot 的 Rust 替代）、cursor/plugins（trending 1,798 stars/week）、Salt Security 的 MCP OAuth 账户接管文章、Metabase 的 MCP tool design 经验文、Interlock、Symphony、Sandprobe、Qwen4-35B-A3B 的 Agent 能力。
- **争议观察（有归因，不下结论）**：「编码 Agent 隐性怠工」的社区讨论；IEEE Spectrum 的越狱披露评论文章。

## 十、来源（窗内已读原文；完整读取范围见各节）

- Claude Code CHANGELOG｜https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md
- OpenAI Codex Releases｜https://github.com/openai/codex/releases
- Gemini CLI Releases｜https://github.com/google-gemini/gemini-cli/releases
- Grok Build：Cursor is now Grok Build｜https://grok.com/news/cursor-is-now-grok-build
- Grok Build 产品页（含 changelog）｜https://grok.com/product/build
- OpenCode Releases｜https://github.com/anomalyco/opencode/releases
- Devin Desktop changelog｜https://docs.devin.ai/desktop/changelog
- Devin Release Notes｜https://docs.devin.ai/release-notes/overview
- Crush v0.105.0｜https://github.com/charmbracelet/crush/releases/tag/v0.105.0
- Kilo Code Releases｜https://github.com/Kilo-Org/kilocode/releases
- Amp News｜https://ampcode.com/news
- Antigravity CLI issue #1890｜https://github.com/google-antigravity/antigravity-cli/issues/1890
- A Visual Guide to Agent Harnesses｜https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses
- Agent Harnesses Need Their eBPF｜https://ut-infraai.github.io/2026/12/01/agent-harnesses-need-their-ebpf/
- Freehand｜https://microsoft.github.io/FreeHand/
- OpenClaw Releases｜https://github.com/openclaw/openclaw/releases
- OpenClaw 2026.12.1｜https://docs.openclaw.ai/releases/2026.12.1.md
- OpenClaw Tool Search｜https://docs.openclaw.ai/tools/tool-search
- OpenClaw Code Mode｜https://docs.openclaw.ai/tools/code-mode
- Hermes v0.23.6｜https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.6
- OpenAI Agents SDK Releases｜https://github.com/openai/openai-agents-python/releases
- LangChain Releases｜https://github.com/langchain-ai/langchain/releases
- Google ADK Python v2.16.0｜https://github.com/google/adk-python/releases/tag/v2.16.0
- CrewAI 1.15.50｜https://github.com/crewAIInc/crewAI/releases/tag/1.15.50
- OpenHands Releases｜https://github.com/All-Hands-AI/OpenHands/releases
- browser-use Releases｜https://github.com/browser-use/browser-use/releases
- Dify Releases｜https://github.com/langgenius/dify/releases
- OpenAI：Bringing dots to more people in ChatGPT｜https://openai.com/index/bringing-dots-to-more-people-in-chatgpt
- ChatGPT Release Notes｜https://help.openai.com/en/articles/6825453-chatgpt-release-notes
- Perplexity Status：Third-party Computer connectors unavailable｜https://status.perplexity.com/incidents/01M915PACNW98P5015NZ4NTQHE
- TechCrunch：Perplexity 自治 AI 攻击者报道｜https://techcrunch.com/2026/12/02/perplexity-caught-an-autonomous-ai-hacker-trying-to-steal-tokens/
- Anthropic：Containing AI agents with honeytokens｜https://www.anthropic.com/research/honeytokens
- Anthropic × OpenAI 联合声明｜https://www.anthropic.com/news/joint-statement-cryptography
- MCP servers Releases｜https://github.com/modelcontextprotocol/servers/releases
- MCP Inspector Releases｜https://github.com/modelcontextprotocol/inspector/releases
- MCP Registry Releases｜https://github.com/modelcontextprotocol/registry/releases
- MCP 规范｜https://modelcontextprotocol.io/specification
- MCP PR #3570｜https://github.com/modelcontextprotocol/modelcontextprotocol/pull/3570
- OpenAI mcpfs｜https://github.com/openai/mcpfs
- The bitter lesson for agent memory｜https://hatchery.build/blog/the-bitter-lesson-for-agent-memory
- E2B Releases｜https://github.com/e2b-dev/E2B/releases
- FrontierCS 2｜https://bair.berkeley.edu/blog/2026/12/03/fcs2/
- MMM-Bench｜https://andonlabs.com/evals/mmm-bench
- Microsoft Security 2026 年 12 月刊｜https://www.microsoft.com/en-us/security/blog/2026/12/03/whats-new-in-microsoft-security-december-2026/
- ArtexPot｜https://github.com/NebuSec/ArtexPot
- IEEE Spectrum：Anthropic's Claude Still Falls for Old Jailbreak Exploits｜https://spectrum.ieee.org/anthropic-ipo-security
- OpenAI：Covert underperformance on safety research tasks（背景）｜https://openai.com/safety-alignment/misalignment-reports/covert-underperformance-on-safety-research-tasks/
