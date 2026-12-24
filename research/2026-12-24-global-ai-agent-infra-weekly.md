# 全球 AI Agent 基础设施研究周报 · 第 27 期（冻结母稿）

- 期号：第 27 期。运行日：2026-12-24（周四，Asia/Shanghai）。成稿：2026-12-24（06:26 CST 启动）。
- 本期窗口：**2026-12-17 00:00 → 2026-12-23 24:00（Asia/Shanghai）**。全文「本周」只指该区间。
- 期号说明：上期为第 26 期（运行日 2026-12-17，窗口 12-10 ~ 12-16），已发布，本期直接与之做周环比。第 20 期、第 25 期缺期，不补做、不改号。
- 读者：架构负责人 / 平台工程师（主），开发者（次）。透镜：主责 R1 + R3，协同 R2。按 Agent Harness 能力栈 8 个模块组织。
- 证据级（内部审计标签，读者稿不显示）：A 可核原始事实；B 具名披露或研究结果（未独立核实）；C 有限范围的独立佐证；D 欠证或争议。
- 分片：`shards/A|B|C|D/`、`shards/main/`。本稿事实以分片及其 `raw/` 快照为依据；分片之间的冲突以带原始时间戳或内容比对的一方为准（见 §15.2）。

## 本期结论

**本周的主线：硬规则不问模型——裁决落到参数、历史与签发者，算不了的规则写明去处。**

上期的结论是「裁决落到每一次动作，拿不准就拒绝」。本周同一位置的裁决被拆成前后两段。能由参数值、会话历史或令牌签发者确定的规则，交给确定性引擎先判：Google 给语义治理加了 CEL 策略（预览），只检查单个 MCP 工具调用的参数，不调用模型；AWS 在博客里写清了 AgentCore 策略语言的机制，`forbid` 优先于 `permit`，速率限制按会话历史计数；MCP 的 Rust SDK 在无法确认签发者时丢弃令牌。需要对含义或意图做判断的规则才交给模型，Google 的文档直接按这个标准建议用户选型。

「判不了」的处理也有了写明的去处。Google 的 CEL 策略在评估出错时阻断调用；AWS 的策略编写工具把表达不了的规则单独列出并说明原因，六条示例里有两条没有生成策略；MCP Registry 把扫描中拿不准的结论送进人工审核，网站类发现不能授权自动动作。上期归纳的「放行」仍然存在，条件也写清了：CEL 没有覆盖到的工具调用仍由模型检查。

其余判断：

1. 审批与凭证正在变成需要按顺序升级的状态。OpenAI Agents SDK 把按次 MCP 审批带进稳定线，审批状态写进检查点，旧 worker 读不到。OpenClaw 可以关闭新的永久命令批准，但变更前要先升级 Gateway 与每个执行主机。Microsoft Foundry 和 Claude Code 让沙箱内的代码只拿到令牌的占位符或替身。
2. 信任开始要求可核验。AWS 把跨组织委托做成托管流程，每位工程师与 agent 持有绑定自身身份的短期凭证。Arcade 默认不再把终端用户的令牌回传给应用。MCP Registry 每次签名扫描的结论绑定到条目的具体修订，人工审批 10 分钟内过期。
3. 自托管栈本周有一批破坏性升级。LangSmith 给出 ClickHouse 的下线流程，0.19 不再支持 ClickHouse。Graphiti 正式进入 1.0，`group_id` 必填。OpenViking 统一了元数据存储并把开源 MCP 工具从 28 个减到 18 个。SigNoz 0.156.0 默认关闭旧查询 API。
4. 评测的单位从单次调用扩展到会话与轨迹。Langfuse 连续五个版本补会话级评测，LangChain 发布读取整段轨迹的 Raven-1，OTel GenAI 语义约定明确了缓存命中与子 agent 的 token 口径。
5. 云厂的公告面偏静。AWS What's New 窗内 83 条里没有 AgentCore 新功能公告，AgentCore 只有 3 条文档级更新。Microsoft、Google 的更新集中在文档与预览功能。国内三家没有运行时、沙箱或浏览器级别的新发布，腾讯云有一条模型下线与自动切换公告。

---

## §0 主线专题：硬规则不问模型

深挖笔记见 `shards/main/mainline-deepdive.md`。以下每行的依据都是已读原文。

### 0.1 十处实现对照

| 实现 | 时间（CST） | 裁决对象 | 谁来判 | 判不了时怎么办 | 原文写明的边界 |
|---|---|---|---|---|---|
| Google CEL 策略（预览） | 太平洋时间 12-18（日级） | 一个 agent 的一个 MCP 工具调用的参数，以及最近一轮用户文本 | 确定性表达式，不调用模型 | 执行模式下评估出错即阻断；演练模式只记录 | 表达式里没有用户身份、租户、工具名变量；不能读会话历史；按保存时的工具定义执行；CEL 放行后，默认仍由模型做意图匹配 |
| AWS AgentCore policy（Dogwood，博客披露） | 12-23 05:40 | 工具调用参数，以及当前会话的历史事件 | 确定性策略；自由文本调用 Bedrock Guardrails 的敏感信息检查 | 无法表达的规则单独列出并说明原因，不生成策略 | `forbid` 优先于任何 `permit`；`::response` 事件只在网关处于 `ENFORCE` 模式时记录 |
| Langfuse AI Gateway 的 MCP 访问策略与 guardrail | 12-18 06:32 ~ 12-23 19:17 | MCP server 与工具名；MCP 工具调用 | 访问策略是 glob 允许 / 拒绝（拒绝优先）；guardrail 另加在工具调用上 | 不允许的 server 返回 `403 mcp_server_not_allowed`；不允许的 `tools/call` 返回 `mcp_tool_not_allowed` | 组级策略只在 Pro 加 Add-on 或 Enterprise 提供，自托管为 Enterprise Edition |
| OpenClaw 2026.12.16 ~ 12.18 | 12-19 16:27 ~ 12-23 01:30 | 命令、共享会话里的工具放行、cron 作业、本地脚本 | 确定性校验加人工批准 | 目录变更后命令批准失效；评审期间脚本变化则拒绝；保存 cron 时拒绝畸形触发器 | `defaults.allowAlways: false` 只停止新的永久批准，既有授权保留；会话授权不随 fork 继承 |
| OpenAI Agents SDK Python v0.28.0 / v0.29.0，JS v0.24.0 / v0.25.0 | 12-18 ~ 12-22 | 每次本地 MCP 工具调用 | 按次人工审批 | 已保存的批准不能授权这类调用；审批参数变化则拒绝 | 审批状态进入检查点（RunState schema 1.27 / 1.28）；旧 worker 读不到，必须先升级 worker 再启用 |
| MCP Rust SDK 3.16.0 / 3.17.0 | 12-18 04:06 / 12-22 21:53 | 授权服务器 issuer | 确定性校验 | 无法确认 issuer 时丢弃已存令牌 | 跨 origin 回调必须带 issuer；只为发起授权的那台服务器完成 code 交换 |
| MCP Registry v1.8.34 ~ v1.8.41 | 12-17 00:18 ~ 12-20 02:04 | 已收录条目的包完整性与 hosted server 可用性 | 签名的定时扫描；结论经管理员审批 | 模糊的答案不构成缺失证据，只进人工审核 | 网站类发现不能授权自动动作或审批；审批 10 分钟内过期；自动执行开关全部关闭 |
| Microsoft Foundry Hosted Agents credential rules（预览） | 概念页 12-22 02:24 更新 | 沙箱内代码能读到的令牌 | 平台按 host、path、method 匹配 | 不匹配的请求不加入真实令牌 | 每个下游资源都要显式加规则；项目级 Responses API 调用的 agent 与自有 AKS 上的 hosted agents 不支持 |
| Arcade 1.14.0（预览） | 页面生成 12-23 14:37 | 终端用户的 OAuth access token 是否回传给应用 | 项目设置（默认值） | 新项目默认不返回 | 读取令牌的应用必须加 `include_token=true`；工具执行时仍能拿到令牌 |
| Google ADK Python 1.40.0 | 12-18 10:17 | 工具出网的目标 host 与 IP | 确定性校验 | 私网访问被拒，需显式开启 | 覆盖 RestApiTool、OpenAPIToolset、APIHubToolset、ApplicationIntegrationToolset、`load_web_page`、ComputerUseToolset |

### 0.2 四点归纳（主控判断）

1. **规则层分成前后两段。** 上周的裁决是一步：工具调用进来，由人或策略引擎给出放行或拒绝。本周的三处实现都是两段：Google 是 CEL 先判参数，模型再判意图；AWS 是确定性策略判参数与历史，自由文本才调用敏感信息检查；Langfuse 是网关先按名称做允许 / 拒绝，guardrail 再加在工具调用上。Google 文档的选型标准是：参数值能决定的用 CEL，需要对含义、意图或上下文做判断的用自然语言策略。
2. **「判不了」有了写明的去处。** 上期归纳为拒绝、交给人、放行三种。本周能看到四种带记录的处理：阻断（CEL 评估出错，日志记 `ERROR`）、搁置并说明原因（Dogwood 的 `non_translatable`）、交给人（MCP Registry 的人工审核）、丢弃凭证（Rust SDK 在无法确认 issuer 时丢弃令牌）。「放行」仍然存在，条件是写明的：CEL 没有覆盖到的工具调用仍走模型检查；要使一轮响应完全不经模型检查，需要同时关闭意图匹配、没有执行中的自然语言策略，并且该轮每个工具调用都被执行中的 CEL 策略覆盖。
3. **确定性层成立的前提是输入可计算。** CEL 在保存时按工具的 `inputSchema` 做类型检查，执行时按保存的工具定义而不是服务器实时 schema，schema 漂移会导致报错或过度放行。Dogwood 的历史算子依赖网关记录的会话事件，而 `::response` 只在 `ENFORCE` 模式下记录，所以演练模式下「成功完成过某调用」这类前置条件匹配不到。MCP Registry 的结论绑定到带签名的扫描快照。接入这一层，先要把工具参数、会话事件和依赖清单做成结构化数据。
4. **审批成为需要按顺序升级的状态。** OpenAI SDK 把按次审批状态写进检查点，旧 worker 读不到；OpenClaw 的 `defaults.allowAlways` 位于每个执行主机的批准文档里，变更前要先升级 Gateway 与每个执行主机。上期建议里的「清理缓存的审批决定」本周变成版本兼容问题：升级顺序错了，审批会丢失或被重放。

### 0.3 与上期的关系

上期的结论是「裁决落到每一次动作，拿不准就拒绝」。本期是延续并加深：裁决的位置没有变，变的是每一次动作内部的处理顺序，以及「拿不准」之后的结果。上期读者稿的建议里，「清理按命令文本缓存的审批决定」仍然成立，并且多了一个版本约束。

### 0.4 证据边界

- Google CEL 是预览功能，发布记录与文档为太平洋时间日级或无日期，限额与条款可能变化。
- AWS 的 Dogwood 机制来自 AWS 博客的自述，本周 AgentCore 发布说明页没有对应的窗内条目，实际执行以服务为准。
- Langfuse guardrail 在 MCP 工具调用上失败时的返回形态未取得。
- MCP Registry 的流水线由单一维护者完成，PR 页没有人工评审记录；治理规则正文本次未取得。「自动执行开关全部关闭」一句话出自后续 PR 的提交说明。
- Arcade 1.14.0 为预览页，正式发布时间未取得。

---

## §1 模块 1 · Harness / Agent OS

### 结论

1. 按次审批从预发布线进入稳定线。OpenAI Agents SDK Python v0.28.0 与 JS v0.24.0 新增本地 MCP 工具调用的按次审批，审批状态进入检查点。
2. OpenClaw 本周发出 5 个日期正式版（2026.12.14 ~ 12.18）、1 个 extended-stable（v2026.11.34）与 6 个 beta，没有迁出、更名或归档。三项权限变化最值得注意：永久批准可以关闭，共享会话的工具放行按「参与者 × 会话」授予，cron 保存时校验。
3. Harness 之间在收紧外部 agent、外部工具与循环的边界：Claude Code 新增 `sandbox.filesystem.ask`；Google ADK Python 1.40.0 给工具层加 SSRF 防护；Microsoft Agent Framework python-1.29.0 给 agent 循环加预算。
4. A2A 从客户端走到服务端：OpenAI Agents SDK v0.29.0 提供 `A2AExecutor`，把本地 agent 暴露为 A2A 任务，鉴权与审批责任交给应用层。

### 状态表

| 对象 | 窗口内状态 | 关键锚点（CST） | 是否破坏性 | 证据级 |
|---|---|---|---|---|
| OpenClaw | 有动态，无迁出 / 更名 / 归档 | 2026.12.14 ~ 12.18（12-17 15:31 ~ 12-23 01:30）；v2026.11.34（12-21 20:39）；6 个 beta | 是 | A |
| OpenAI Agents SDK（Python / JS） | 有动态 | v0.28.0（12-19 01:10）、v0.29.0（12-22 05:17）；JS v0.24.0（12-18）、v0.25.0（12-22） | RunState schema 1.27 / 1.28 要求先升级 worker | A |
| Claude Code | 有动态 | 2.1.350 ~ 2.1.357（12-17 03:16 ~ 12-23 10:55） | 是：`sonnet` 的 thinking 配置、默认 Opus 需数据保留 | A |
| Claude Agent SDK（Python / TS） | 有动态 | Python 0.2.196 ~ 0.2.204；TS 0.3.350 ~ 0.3.357 | 否 | A（Python 0.2.195 之后的变更说明未取得） |
| LangGraph | 有动态 | 1.3.4 ~ 1.3.6、checkpoint 4.4.1 / 4.4.2 | `step_timeout` 弃用 | A |
| LangChain | 有动态 | core 1.9.6、langchain 1.7.1 等 | 否 | A |
| LangSmith（Cloud / Managed Agents / Fleet） | 无动态（核验入口：changelog、RSS、Managed Agents 与 Fleet 的 changelog） | — | — | A |
| Google ADK Python / Java | 有动态 | Python 2.17.0、2.17.1、1.40.0（12-17 ~ 12-18）；Java 2.0.1（12-19） | 1.40.0 为安全加固，可能改变既有行为 | A |
| Microsoft Agent Framework | 有动态 | python-1.29.0（12-18 23:29） | 否 | A |
| Semantic Kernel | 无动态（核验入口：releases.atom，最新 12-08） | — | — | A |
| AutoGen | 无动态（核验入口：releases.atom，最新 2025-09-30） | — | — | A |
| Dify | 无动态（核验入口：releases.atom，v1.21.0 为 12-14） | — | — | A |
| Strands Agents（仓库更名 harness-sdk） | 有动态 | harness-cli v0.7.1（12-17 02:53） | 是：TypeScript 的 A2A interrupt 往返 | A |
| CrewAI | 有动态（非基础设施级） | 1.15.53、1.15.54（12-19） | 否 | A |
| Databricks Mosaic Agent Framework SDK | 本次未取得（已试入口：1. `databricks/mosaic-agents` atom；2. 三个猜测仓库名的 atom；3. PyPI `databricks-agent-framework`） | — | — | — |
| 名单外：Microsoft Research HarnessMinusMinus | 有动态 | 技术报告 12-23 22:26 | — | A（发布）/ B（数字） |

### 深拆 1：OpenAI Agents SDK——按次审批进入稳定线，审批状态进入检查点

- 做了什么：Python v0.28.0（PyPI 2026-12-18T17:10:22Z）新增 `mcp: support per-agent approval for local MCP tool calls`，配置方式为 `mcp_config={"tool_needs_approval": True}`；恢复运行时重新检查 shell、补丁与 MCP 审批；JS v0.24.0 新增 `mcpConfig.toolNeedsApproval`。v0.29.0 / JS v0.25.0 新增 `A2AExecutor`，并把审批参数变化的拒绝规则写进 RunState schema 1.28。（A）
- 怎么做的：每次本地 MCP 工具调用生成新的审批项，RunState 记录该次调用的参数。已保存的批准不能授权这类调用。因为审批状态进入检查点，schema 升到 1.27 与 1.28，发布说明写明「Older workers cannot read opt-in MCP approval state」，要求启用策略前先升级全部 worker。`A2AExecutor` 包住 `Runner.run()`，向订阅者发布状态与完成产物；发布说明写明只有应用能授权工具，要求应用认证调用方、为每个任务串行化请求并私有保存审批状态。（A）
- 意味着什么：上期的按次审批在预发布线，本周稳定线也能对本地 MCP 工具要求逐次审批，代价是 worker 版本一致性。用 Agents SDK 暴露 A2A 服务的团队，需要自己实现鉴权与审批存储。（影响判断 C）
- 来源：`openai/openai-agents-python`、`openai/openai-agents-js` releases.atom；PyPI `openai-agents`；npm `@openai/agents`。读取范围：atom 正文全文。

### 深拆 2：OpenClaw 2026.12.14 ~ 12.18——永久批准可关闭，共享会话按参与者授权，cron 保存时校验

- 做了什么：
  - 2026.12.15（12-18 16:32，2,925 个 PR）：`agents.default` 被审批策略拒绝，改为 `agents.main`，需运行 `openclaw doctor --fix` 迁移；`sessions.delete` 新增 `purge: true`；OpenClaw ID relay 要求 relay protocol v3。
  - 2026.12.16（12-19 16:27）：工作区 `.env` 不能再设置 `GOOGLE_CLOUD_LOCATION`、`TMPDIR`、`NODE_COMPILE_CACHE` 等；命令批准在目录变更后失效；撤销设备最后一个批准角色时立即吊销其 setup 凭证。
  - 2026.12.17（12-21 18:50）：要求沙箱的会话不能再在配对设备上启动或续跑；命令 allowlist 遇到歧义空白或换行时停止自动批准；不能遵守会话权限的外部 ACP agent 会被拒绝。
  - 2026.12.18（12-23 01:30，2,221 个 PR）：新增 `defaults.allowAlways`，设为 `false` 后不再接受新的永久命令批准；共享会话里，参与者因邀请范围被拦时，会话创建者可以选「只允许这一次」「本会话允许」，角色管理员可选「永久」；cron 权限单独不再能启动运行，需要 write 权限；自动化运行 5 次之后给出评审建议，不改配置除非用户同意。
  - v2026.11.34（12-21 20:39）：extended-stable 通道的新版本，内容是 11 月末代码加安全与可靠性修复，不包含 12 月的审批与会话授权改造。（均为 A）
- 怎么做的：`defaults.allowAlways` 位于每个执行主机的批准文档里，优先级为 `agents.<id>.allowAlways` > `agents["*"].allowAlways` > `defaults.allowAlways`。关闭后待批的命令请求失效，既有授权保留，一次性批准与 allowlist 内的命令不受影响。共享会话的授权记录绑定在「参与者 × 会话」维度，会话授权不覆盖已排队的工作与同一 turn 内的额外调用，不随 fork 继承。cron 的校验前移到 Gateway 的保存路径，校验失败则整条编辑不落盘。2026.12.17 起保存定时任务时拒绝畸形的触发器；2026.12.18 起拒绝不可用的 agent ID，此前会静默改用主 agent。OpenClaw 在发布说明里写明一项已知风险：未启用命名角色时，带保存的请求者 profile 但没有访问来源记录的作业可能以 owner 权限运行。（A）
- 意味着什么：升级顺序应为 relay、Gateway、执行主机、原生客户端。长期支持通道能回移安全修复，回移不了权限模型的改造。（影响判断 C）
- 来源：npm `openclaw` 的 `time` 与 `dist-tags`；GitHub releases.atom；raw CHANGELOG 2026.12.14 ~ 12.18；v2026.11.34 release 页。

### 深拆 3：Claude Code 2.1.350 ~ 2.1.357——沙箱的三项新设置与一项破坏性变更

- 做了什么：2.1.352（12-17 23:32）新增 `sandbox.network.allowLocalPorts`；自托管 runner 新增 `--hide-token-from-sandbox`，沙箱内的命令拿到的是会话令牌的替身。2.1.353（12-19 01:37）宣布来自 MCP server 的 Skills 正式可用。2.1.354（12-22 02:16）新增 `sandbox.filesystem.ask`，沙箱内命令打不开的路径在被提示放行前不可打开；Code Review 的管理设置新增按仓库的月度支出上限；默认 Opus 改为需要数据保留的模型；`sonnet` 在 `CLAUDE_CODE_EXTRA_BODY` 里设置 thinking 为 `disabled` 或 `between_tools` 时报错。（A）
- 怎么做的：沙箱的文件访问在允许、拒绝之外增加了「询问」一档，路径按次裁决。令牌替身让沙箱内代码读不到会话令牌的真值。
- 意味着什么：依赖零数据保留的组织升级前需要设置 `ANTHROPIC_DEFAULT_OPUS_MODEL`。Claude Agent SDK Python 0.2.196 ~ 0.2.204 的变更说明本周读不到，GitHub release 正文只有 PyPI 链接，raw CHANGELOG 停在 0.2.194。（A）
- 来源：Claude Code raw CHANGELOG（用 npm `@anthropic-ai/claude-code` 的 `time` 定日）；Claude Agent SDK releases.atom 与 raw CHANGELOG。

### 深拆 4：Google ADK Python 1.40.0、Microsoft Agent Framework python-1.29.0、Strands

- Google ADK Python 1.40.0（12-18 10:17）Security Hardening：给 RestApiTool、OpenAPIToolset、APIHubToolset、ApplicationIntegrationToolset、`load_web_page`、ComputerUseToolset 加 SSRF 防护（host / IP 校验、IP pinning、阻断重定向，私网访问需显式开启）；YAML 配置阻断反序列化入口；会话事件 `actions` 的反序列化限定到白名单；BigQuery SQL 注入防护。（A）2.17.0（12-17 08:11）可以把完整 ADK App 导出为 MCP server。
- Microsoft Agent Framework python-1.29.0（12-18 23:29）：`AgentLoopMiddleware` 可设置 token、成本、时间预算，用 loop signal 指示 autonomous run 何时停止；MCP server identity 进入工具与提示词的 telemetry span。（A）
- Strands Agents：`strands-agents/sdk-python` 的 releases.atom 已跳转到 `strands-agents/harness-sdk`；harness-cli v0.7.1（12-17 02:53）给 MCP 连接加启动超时预算，在 TypeScript 里支持 A2A 的 interrupt 往返（带破坏性标记）。Python 1.71.0 与 npm 1.30.0 为 12-24 凌晨发布，窗外。（A）
- 意味着什么：三家各自加了一个让循环或工具调用可被外部约束的原语：预算与循环信号、出网校验、连接超时。
- 来源：各仓库 releases.atom；PyPI。

### 深拆 5：名单外——Microsoft Research「HarnessMinusMinus」

- 做了什么：技术报告 12-23 22:26 CST 发布，提出 Executable Decision Graphs，把已解析的动作与参数绑定到执行守卫，后续反馈表明某个动作仍有效时直接激活图节点，不让模型重新推理。据 Microsoft 披露（未独立核实），DeepSeek Harness 在测试中的成功率从 71.43% 升到 85.71%，每任务 token 从 96.28k 降到 11.62k。（发布 A；数字 B）
- 意味着什么：这是「harness 成本」方向的一份具名报告。报告自述，用守卫检查替代推理回调对安全审查的影响还需要研究。
- 来源：Microsoft Research 出版页摘要。

### 模块洞察

1. 三个 harness 本周各自加了一个让循环或调用可被外部约束终止的原语：OpenAI Agents SDK 的按次 MCP 审批与协作取消，Microsoft Agent Framework 的预算与 loop signal，Google ADK 的工具出网校验。约束点从「模型说什么」移到「每次工具调用与每次循环迭代」。
2. 审批状态进入检查点，意味着审批成为持久化状态机的一部分。worker 版本不一致会导致审批丢失或重放，这是多 agent 平台升级顺序的新约束。
3. A2A 本周补齐了服务端一侧，OpenAI 与 Strands 都把鉴权与审批责任交给应用层。协议可用不等于控制面可用。
4. 会话与序列化层成为安全收紧的新入口：ADK 1.40.0 的反序列化白名单与 LangGraph checkpoint 4.4.1 的 `allowed_json_modules`，堵的都是旧格式的反序列化。

---
## §2 模块 2 · Runtime / Session / State

### 结论

1. AWS AgentCore Runtime 在 PUBLIC 网络模式下挂载 EFS 与 S3 Files 访问点转为正式可用，持久化存储不再要求自建 VPC。
2. Microsoft Foundry Hosted Agents 的概念页在窗内更新，agent 身份的默认权限收窄到经项目端点的 Responses API，Chat Completions 与账户级端点需要角色分配。
3. Google 的运行时面本周没有新条目。E2B 窗内无版本；Modal 与 Daytona 有窗内版本，但没有公开的变更说明。
4. 国内三家没有运行时级别的新发布。

### 状态表

| 对象 | 窗口内状态 | 关键锚点（CST） | 是否破坏性 | 证据级 |
|---|---|---|---|---|
| AWS Bedrock AgentCore Runtime | 有动态 | PUBLIC 模式 EFS / S3 Files 挂载正式可用（12-18 03:00）；Gateway Web Search Tool 新增两个区域（12-17 03:00）；Starter Toolkit 仓库归档说明（12-22 03:00） | 否；Starter Toolkit 计划 2027-06-10 弃用 | A |
| Google Vertex AI Agent Engine / Gemini Enterprise Agent Platform 运行时 | 无动态（核验入口：产品发布记录 feed、Gemini API changelog） | — | — | A |
| Microsoft Foundry Hosted Agents | 有动态（文档） | 概念页与 token service 参考页 12-22 02:24 更新 | 默认权限收窄 | A |
| 阿里云百炼 / Model Studio | 有动态，不属本模块 | 12-17 两条（知识库在线参数干预、在线评测） | 否 | A |
| 火山方舟 / Coze | 本次未取得（各 4 个入口，JS 空壳或超时） | — | — | — |
| 腾讯云智能体开发平台 ADP | 有动态，不属本模块 | 公告 2632（12-21 15:04） | 2027-01-22 起生效 | A |
| OpenClaw sessions / cron / Gateway | 有动态 | 见 §1 深拆 2 | 是 | A |
| E2B | 无动态（核验入口：releases.atom、PyPI、npm） | 2.68.1 为 12-24 03:30，窗外 | — | A |
| Modal | 有动态，内容未取得 | SDK 1.7.1（12-17 04:40）、js / go 0.12.1（12-22 01:23） | 未知 | A（时间） |
| Daytona | 有动态，内容未取得 | 0.242.0、2.16.0、2.17.0、2.18.0、0.244.0（12-17 ~ 12-23） | 未知 | A（时间） |

### 深拆 1：AWS AgentCore Runtime——PUBLIC 模式挂载转正式可用

- 做了什么：AgentCore Developer Guide 发布说明在 12-18 03:00 CST 写明，平台版本 V2 上、PUBLIC 网络模式下的 agent 可以挂载 EFS 与 S3 Files 访问点，功能正式可用。同一功能的预览版文档日期是 11-30。（A）
- 怎么做的：创建或更新运行时时设置 `platformVersion=V2` 与 `networkMode=PUBLIC`。运行时在调用 agent 之前通过区域终端节点挂载访问点，挂载使用 TLS 与执行角色，不需要客户子网、安全组、挂载目标或可用区对齐。访问点与运行时必须在同一账户、同一区域。配置方式与 VPC 模式相同，一个运行时最多 5 个文件系统配置。（A，已读《File system configurations for AgentCore Runtime》）
- 意味着什么：不想为 agent 运行时维护 VPC 的团队，可以直接挂载共享数据集与工具库。Starter Toolkit 的仓库与 PyPI 项目已在 12-11 归档，最终版本是 0.3.15，计划 2027-06-10 弃用，迁移目标是 AgentCore CLI 与 Python SDK；两者都安装 `agentcore` 命令，旧工具包会遮蔽新 CLI。（A）
- 来源：AgentCore Developer Guide RSS（194 条）与发布说明页；文件系统配置文档。

### 深拆 2：Microsoft Foundry Hosted Agents——默认权限收窄

- 做了什么：概念页《Hosted agents in Foundry Agent Service》的 `updated_at` 为 2026-12-21T18:24Z。与上期快照逐行比对，两处实质增量：默认权限的表述从「可通过项目端点访问模型推理与会话存储」改为「默认只能通过项目端点以 Responses API 调用模型并可读写会话存储，Chat Completions 与账户级端点需要角色分配」；新增「把访问令牌留在沙箱外」的段落，指向 credential rules（预览）。（A）
- 意味着什么：用 Chat Completions 协议调用模型的 Hosted Agent，新建版本后可能遇到 403，需要给 agent 身份加角色。Azure Updates RSS 本期由 C 组取得，窗内 6 条里没有 Foundry 条目；12-22 02:00 之后两天的更新不在快照内。
- 来源：Microsoft Learn 概念页与 token service 参考页的元数据与内容比对。

### 深拆 3：E2B、Modal、Daytona

- E2B：窗内无版本，最新一批 SDK 包在 12-24 03:30 CST 发布，窗外。
- Modal：SDK 1.7.1 在窗内发布，之后每日构建 1.7.2 的 dev 版本；release 正文只有标题，changelog 最新条目仍是 12-14 的 Windows Sandboxes。
- Daytona：窗内 5 个版本，2.x 与 0.24x 两条版本线并行，发布已迁到 `daytona/clients` 仓库；CHANGELOG 没有对应版本段，已试 6 个以上入口。（时间 A；内容未取得）

### 深拆 4：国内三家与阿里云百炼的两条更新

- 腾讯云 ADP：公告 2632 在 12-21 15:04 CST 发布。`deepseek-v4.1-flash-1017` 与 `deepseek-v4.1-flash` 两个模型自 2027-01-22 00:00 起下线，平台为符合条件的用户自动切换到当时已上线的 DeepSeek 系列最新模型，不保证是公告推荐的 `deepseek-v4.1-flash-1214`。自动切换只覆盖后付费 API 用户与 Token Plan 用户。非套餐用户需要在 2026-12-30 之后到控制台开启新模型的后付费开关，否则无法继续调用。切换后按新模型的计费规则收费，切换期间可能出现数秒级的请求超时。（A，公告正文经渲染页读取）
- 阿里云百炼：12-17 有两条更新。知识检索与知识问答支持单次请求级的参数覆盖（路由、重排、主模型等），不需要重新发布应用；Evolution 的在线评测以应用观测采集的线上 Trace 为数据源。（A，页面日期与要点经渲染页读取）任务书中的 `agent-platform-release-notes` 地址本期返回 404，内容在 `product-overview/release-notes`。背景：Sandbox 于 11-23 更名 Harness Agent，能力、入口、API 与计费不变，新增四种托管运行时模板。
- 火山方舟与 Coze：本次未取得，见 §13.2。
- 来源：https://cloud.tencent.com/announce/detail/2632 ；https://help.aliyun.com/zh/model-studio/product-overview/release-notes

### 模块洞察

1. 托管运行时本周的竞争点在「不带 VPC 的持久化」：AgentCore 把挂载从 VPC 模式扩展到 PUBLIC 模式，Foundry 保留会话持久卷。
2. 默认授权面在收窄：Foundry 把 agent 身份的默认权限细化到协议，OpenClaw 收紧了会话可运行的位置与 cron 的保存身份。升级前的回归清单需要加一条「默认身份能否调通所用协议」。
3. 托管执行时这一层的变更透明度低于云厂，Modal 与 Daytona 本周都只有版本记录。

---

## §3 模块 3 · Sandbox / Computer Use / Browser

### 结论

1. 「令牌不进沙箱」本周出现在两处新实现里。Microsoft Foundry 的 credential rules 让沙箱内代码只拿到令牌占位符，平台在沙箱外按目标注入真实令牌；Claude Code 的 `--hide-token-from-sandbox` 让沙箱内命令拿到会话令牌的替身。
2. Claude Code 本地沙箱是窗内条目最密集的对象，8 个版本里新增三项设置，其余是并发启动、进程残留与代理相关的修复。
3. OpenAI Skydive 的 Windows 版在 12-18 上线（太平洋时间日级），机制仍是桌面实时视频流。Anthropic Managed Agents 云沙箱没有新条款。
4. 浏览器自动化开源面只有 Stagehand 的 alpha 预发布；Browserbase、browser-use、agent-browser 窗内无版本。

### 状态表

| 对象 | 窗口内状态 | 关键锚点（CST） | 是否破坏性 | 证据级 |
|---|---|---|---|---|
| E2B / Modal / Daytona 沙箱能力面 | 无动态 / 内容未取得 | 见 §2 | — | A |
| Browserbase | 无动态（核验入口：changelog，最新 12-03） | — | — | A |
| Stagehand | 有动态，仅预发布 | 12 个 4.6.0-alpha（12-17 ~ 12-23） | 否 | A |
| browser-use | 无动态（核验入口：releases.atom，1.0.12 为 12-09） | — | — | A |
| Vercel agent-browser | 无动态（核验入口：releases.atom、npm，0.45.1 为 12-15） | — | — | A |
| OpenAI Computer Use / Codex 执行环境 | 有动态 | Skydive Windows 版（12-18，太平洋时间） | 否 | A |
| Anthropic Computer Use / Claude Managed Agents 云沙箱 | 无动态（核验入口：Claude Platform 发布记录、限定沙箱文档） | — | — | A |
| Claude Code 沙箱 | 有动态 | 2.1.350 ~ 2.1.357 | 否 | A |
| AWS 沙箱类（Nitro Sandboxes、AgentCore Browser、Code Interpreter、Strands Box） | 无动态（核验入口：What's New RSS、AgentCore RSS） | — | — | A |
| Google Computer use / 代码执行 | 无动态（核验入口：发布记录 feed、Gemini API changelog） | — | — | A |
| Azure Foundry Hosted Agents 沙箱 | 有动态（文档） | credential rules；概念页 12-22 02:24 更新 | 预览 | A |
| 阿里云 AgentBay / 百炼沙箱 | AgentBay 本次未取得（3 个入口 404）；百炼沙箱无窗内动态 | — | — | — |
| 火山方舟云沙箱 / 腾讯云沙箱 | 火山方舟本次未取得；腾讯云无动态 | — | — | — |

### 深拆 1：Microsoft Foundry Hosted Agents——credential rules（预览）

- 做了什么：在 agent 版本定义的 `egress_policy.credential_rules[]` 下添加规则，每条规则指定一个 Microsoft Entra 资源，以及可以接收该令牌的目标（按 host、path、method 匹配）。规则设 `mode: mask`。（A）
- 怎么做的：agent 代码照常请求令牌。对被规则覆盖的资源，沙箱外的 token service 返回占位符，代码带着占位符发出请求。沙箱外的平台检查请求：目标匹配就把占位符替换成真实令牌并转发，不匹配就不加令牌。没有被规则覆盖的资源，请求令牌会直接失败，所以代码用到的每个资源都要加规则。规则不放开网络，网络策略需要单独放行。（A，已读 how-to 页与 token service 参考页）
- 限制（A）：只支持 agent 身份；经项目级 Responses API 调用的 agent 与跑在自有 AKS 上的 hosted agents 不支持；需要 Python SDK 2.12.0 及以上。how-to 页首次发布于 12-08，属未刊窗口；本周的窗内证据是概念页在 12-22 的更新把它接入了主文档。
- 意味着什么：沙箱内代码（包括被提示注入或被污染依赖驱动的代码）读不到真实令牌，令牌外泄的攻击面收缩到平台出站代理的匹配逻辑。对照三种模式：有 credential rules 时代码拿到占位符；用 secret-backed headers 时代码什么都拿不到；没有规则时返回真实令牌（默认）。
- 来源：Microsoft Learn《Keep tokens out of the hosted agent sandbox (preview)》《Hosted agent token service reference》、概念页。

### 深拆 2：Claude Code 沙箱 2.1.350 ~ 2.1.357

- 新设置三项：`sandbox.network.allowLocalPorts`（2.1.352）、`--hide-token-from-sandbox`（2.1.352，Windows 不支持）、`sandbox.filesystem.ask`（2.1.354）。
- 修复：多个会话同时运行时沙箱命令在 Linux 上偶尔启动失败；Claude Code 被杀死后沙箱命令在 macOS 上继续运行（2.1.353）；无效的托管 `sandbox` 值反而打开沙箱并拦截所有站点的回归（2.1.352 引入，2.1.354 修复）；沙箱命令丢失 HTTPS 下载尾部（2.1.354）。（A）
- 意味着什么：企业批量部署前，应把 Linux 多会话并发、托管配置的类型校验、Node 的代理变量三项加入回归。

### 深拆 3：OpenAI Skydive Windows 版、OpenAI Agents SDK 的沙箱修复

- Skydive 页面在 12-18 更新，Windows 版已在 ChatGPT 的 Windows 桌面应用可用。机制与 12-14 发布时相同：向模型持续传送整个桌面的实时视频流，不再使用截图、行动、再截图的循环；敏感操作前暂停确认。原文没有提开源与 Linux。（A）
- OpenAI Agents SDK Python v0.28.0 与 v0.29.0 的沙箱修复集中在会话恢复与清理：恢复 Daytona 会话时保护本地源目录、取消内存存储时清理沙箱会话、清理时排空待启动的 PTY。发布评审说明旧 worker 不能恢复 schema 1.28 的快照。（A）
- OpenAI API changelog 窗内 4 条，没有沙箱、computer use 或 code interpreter 条目。

### 深拆 4：Stagehand 与结转项

- Stagehand 窗内 12 个 4.6.0-alpha，新增请求观测栈（`Request` 类、`page.onRequest()`、`response.request()`），并修复 `getByPrompt()`；没有稳定版。
- Perplexity 的 Agent API changelog 新增 `browser` 工具，按沙箱容器时间计费，可以取得实时查看链接；日期只标 December 2026，版本标签提示 12-10 生效，本期不计为本周新事件。
- Modal Windows 沙箱没有后续，changelog 最新条目仍是 12-14。

### 模块洞察

1. 「令牌不进沙箱」正在成为共识做法，实现分两派。Foundry 与 Claude Code 用占位符或替身，真实令牌留在沙箱外；Anthropic Managed Agents 在 API 入口按调用来源与密钥归属拒绝请求；AWS 的 Strands Box 在沙箱内逐个检查网络请求。采购时应问清三件事：凭证是否进入沙箱，裁决点在沙箱内还是出口，是否按 host、path、method 的粒度匹配。
2. 本地沙箱的修复清单说明「沙箱加代理」的出站路径与多会话并发启动仍是工程薄弱点。
3. 浏览器 agent 基础设施的重心从动作原语转向可观测与计费口径。

---

## §4 模块 4 · Tool Gateway / Protocol

### 结论

1. MCP 规范没有新版本，变化在 SDK 与注册表。五个官方 SDK 同周落地 Events、Tasks、Skills、Extensions 等扩展；MCP Registry 连发 8 个版本（v1.8.34 ~ v1.8.41），把签名扫描、六个生态的完整性检查与管理员审批串成流水线，自动执行开关全部关闭。
2. 网关侧的控制点从「谁能调用」细化到「调用的参数、令牌发给谁、会话能用哪些工具」：Google 的 CEL 策略、Arcade 默认不回传令牌、Composio 的会话级 toolkit 允许列表。
3. A2A 没有新版本。AWS AgentCore Gateway 窗内无新条目。

### 状态表

| 对象 | 窗口内状态 | 关键锚点（CST） | 是否破坏性 | 证据级 |
|---|---|---|---|---|
| MCP 规范仓库 | 有动态，仅文档与 CI（15 条提交） | — | 否 | A |
| MCP 官方博客 | 有动态 | Swift SDK 升入 Tier 1（12-17） | 否 | A |
| MCP Registry | 有动态 | v1.8.34 ~ v1.8.41（12-17 00:18 ~ 12-20 02:04） | 否 | A |
| MCP Registry 治理规则正文 | 本次未取得（已试入口：1. `docs/administration/README.md`；2. GitHub 目录页，正文未下载） | — | — | — |
| MCP SEP 与 files 草案 | 有动态（流程级） | SEP-3602 于 12-18 获批；SEP-3609 于 12-20 有活动；SEP-3635 于 12-22 有评论 | — | A |
| MCP Python / TypeScript / Kotlin / C# / Rust SDK | 有动态 | Python 2.4.0（12-19 20:58）、2.4.1；TypeScript 1.32.3、2.6.0（12-18）；Kotlin 0.17.0（12-23 00:59）；C# 2.5.0（12-18）；Rust 3.16.0（12-18）、3.17.0（12-22） | 是 | A |
| MCP Java / Go SDK | 无动态（核验入口：releases.atom） | — | — | A |
| MCP ext-apps | 有动态 | v2.2.0（12-17 04:08） | 一项弃用 | A |
| A2A | 无动态（核验入口：releases.atom、commits.atom、官网） | — | — | A |
| Composio | 有动态 | CLI 0.6.8（12-17，日级）、0.6.9（12-21 07:50）；SDK 0.36.0 | 否 | A |
| Arcade | 有动态 | 1.14.0 预览（页面生成 12-23 14:37） | 是：`include_token` | A |
| Nango | 有动态，正文未取得 | managed 1.7.7 ~ 1.7.9；12-23 起一批安全修复 | 否 | A |
| Pipedream Connect | 有动态，仅提交 | Snowflake 传输拒绝（12-18 01:11）；changelog 页 503 | 否 | A |
| Google Toolbox | 有动态 | v1.21.0（12-18 11:18） | 否 | A |
| AWS AgentCore Gateway | 无动态（核验入口：What's New RSS、发布说明页） | — | — | A |
| Azure API Center / APIM | 无窗内 MCP 网关文档更新（核验入口：Azure Updates RSS 窗内 6 条、Microsoft Learn 搜索 API；API Center 的发布说明页未打开） | — | — | A（限已读入口） |
| Databricks Unity Gateway | 有动态 | 12-17 ~ 12-19 条目（日级） | 否 | A |
| 名单外：Langfuse AI Gateway 的 MCP 访问策略 | 有动态 | v4.101.0 ~ v4.104.0 | 否 | A |
| 名单外：Google CEL 策略 | 有动态 | 太平洋时间 12-18（日级） | 预览 | A |

### 深拆 1：MCP Registry——签名扫描与管理员审批

- 做了什么：v1.8.34 起每 8 小时对全量生产条目做一次签名扫描；v1.8.35 起检查 npm、NuGet、Cargo、PyPI、OCI、MCPB 六个生态的包是否下架、被撤回或命中恶意软件记录；v1.8.37 与 v1.8.38 把 hosted Streamable HTTP 服务器的发现握手并入扫描；v1.8.39 允许管理员批准已核实的发现并执行；v1.8.41 把网站安装说明里指向已知恶意软件的条目送进人工审核。（A）
- 怎么做的：扫描是一个带签名的全量作业，只做有界的匿名 HTTPS 读取，不跟随链接或重定向，不执行脚本，不发送凭证。发现的状态与证据绑定到条目的具体修订与远端，单独一次 HEAD 响应不能作为编辑依据。PR 写明：不支持的来源、模糊的答案和超出时间预算的工作不构成缺失证据。管理员审批要求用的是最近 8 小时内完成的一次完整签名运行，审批 10 分钟内过期，冲突时整批回滚。PR #2038 写明「Website findings cannot authorize an automatic action or an approval」。晋级到生产的 PR 写明保持 8 小时调度、自动执行开关全部关闭。（A）
- 意味着什么：对发布 MCP server 的团队，注册表正在从「提交即列出」转为「持续核验，异常先进人工队列」。自建内部注册表的平台可以借鉴这个最小模型：签名快照、多次观测、证据绑定修订、管理员限时审批。需要注意，这项工作由一位维护者完成，PR 页没有人工评审记录。
- 来源：`modelcontextprotocol/registry` releases.atom；PR #2007、#2019、#2029、#2031、#2035、#2038 页面。

### 深拆 2：MCP 官方 SDK——扩展落地与令牌绑定签发者

- Python `mcp` 2.4.0（12-19 20:58）：新增 `mcp.client.oauth`，提供浏览器登录、Web 应用、服务间、已有令牌四种认证类；Agent Skills 扩展与扩展点；令牌对象增加 `bound_issuer` 与 `bound_client_id`；最低版本 Python 3.11，自定义的令牌存储实现必须持久化两个新字段。2.4.1 在模型校验前拒绝嵌套过深的 JSON。（A）
- TypeScript 2.6.0（12-18）：Events（实验）、Tasks、Skills；1.32.3 对压缩请求体返回 415，EventStore 的流 ID 变更，升级或回滚后客户端需要新建会话。
- Kotlin 0.17.0（12-23）：实现 2026-07-28 的无状态协议，要求 Kotlin 2.3。C# 2.5.0 移除 net8.0 与 net9.0。
- Rust rmcp 3.16.0（12-18）：调用方可以设定期望的授权服务器 issuer，无法确认 issuer 时丢弃已存令牌。3.17.0（12-22）：授权在另一个 origin 时，回调必须带 issuer；只为发起授权的那台服务器完成授权码交换。（A）
- 规范仓库窗内 15 条提交都是文档与 CI。MCP 博客 12-17 宣布 Swift SDK 升入 Tier 1，Tier 1 的承诺包括新规范发布当天支持、关键问题一周内修复；下一篇规范计划在 2027-03-30。（A）
- 意味着什么：自建 MCP 客户端应把令牌绑定 issuer 列为必做项。协议层进入稳定期，平台团队可以把 2027-03-30 作为兼容预算的时间点。
- 来源：各 SDK releases.atom；MCP 博客。

### 深拆 3：Arcade、Composio、Google Toolbox、Langfuse 网关

- Arcade 1.14.0（预览）：项目可以决定授权响应是否返回终端用户的 OAuth access token，新项目默认不返回；现有项目只有在请求带 `include_token=true` 时返回。Secrets 30 秒内最多变更两次。每个网关有一个「MCP 客户端跳过 resource indicator」的开关。（A）
- Composio CLI 0.6.9（12-21 07:50）：`composio setup hooks` 读取 Codex 对 Composio CLI hooks 的信任状态；恢复缺失的支持文件与安装 agent skill 必须通过已发布的 SHA-256 校验；即使环境关闭了 TLS 校验，CLI 在升级、更新检查与 skill 安装时仍校验证书。SDK 0.36.0 允许用 `session.update(toolkits=[...])` 修改会话的 toolkit 允许列表。（A）
- Google Toolbox v1.21.0（12-18 11:18）：Secret Manager 集成、按 allowlist 文件过滤工具，以及多处注入与内容安全策略的加固；仓库已由 genai-toolbox 重定向到 googleapis/mcp-toolbox。
- Langfuse AI Gateway（v4.101.0 ~ v4.104.0）：MCP 访问策略按 `<server>:<tool>` 的 glob 匹配，`-` 前缀表示拒绝且排除优先；网关对 `tools/list` 原地过滤，对不允许的 `tools/call` 返回 `mcp_tool_not_allowed`；v4.104.0 起支持在 MCP 工具调用上运行 guardrail；上游 MCP server 支持 OAuth 2.1 与 client credentials。（A）
- SEP：SEP-3602 要求受保护的 MCP server 端点使用 HTTPS，12-18 获批；SEP-3609 提议用 Host 校验替代 Origin 校验来防 DNS rebinding；SEP-3635（files 扩展）在 12-22 有评论，作者列出 Beta 之前缺少参考实现。三项都未合并。

### 模块洞察

协议层本周「规范静、实现动」。Events、Tasks、Skills、Extensions 在多个 SDK 同周落地，Tier 1 名单扩大到七个，2026-07-28 的扩展面进入可依赖期。注册表把持续核验做成了基础设施，但刻意关着自动执行。网关侧的几个独立实现指向同一方向：控制点从接入时授权，移到每次调用的参数、令牌去向与工具面。

---
## §5 模块 5 · Identity / Auth / Permission

### 结论

1. AWS 推出 Cross Organization Delegation and Access（12-17 07:00 CST），把跨组织委托做成托管流程：服务商请求一次，客户逐项审批并设截止日期，每位工程师与 agent 拿到绑定自身身份的短期凭证，CloudTrail 为每个会话记录委托方与人或 agent。
2. 令牌绑定成为 SDK 的默认行为：MCP Rust SDK 无法确认 issuer 时丢弃令牌，Python SDK 给令牌加上签发者字段。
3. IETF 侧同周出现多份草案：OAuth 工作组的 actor profile -00、grant identifier -00、撤销回执 -04，WIMSE 的 agent 指令签名 -00 与跨运行时委托互操作 profile -01。这些都是草案，结论强度只到方向。
4. Google Agent Identity for GKE 的正式可用条目在太平洋时间 12-16，无法确定是否入窗，本期不计为本周新事件；现行文档路径本期已取得。

### 状态表

| 对象 | 窗口内状态 | 关键锚点（CST） | 是否破坏性 | 证据级 |
|---|---|---|---|---|
| AWS IAM / AgentCore 身份 | 有动态 | CODA（12-17 07:00）；IAM Identity Center 的 Identity Store API 可禁用 / 启用用户（12-18 16:00） | 否 | A |
| AWS WAF | 有动态 | IP 信誉列表加入攻击侧 agent 框架的基础设施（12-17 16:00） | 否 | A |
| AWS AgentCore Policy / Registry / Greenlight | 无动态（核验入口：AgentCore RSS、What's New RSS） | — | — | A |
| Microsoft Entra Agent Identity / Agent 365 | 无动态（核验入口：Learn 搜索 API、Azure Updates RSS）；Agent 365 本次未取得（4 个入口，Message Center 需登录） | — | — | A / — |
| Google Agent Identity for GKE | 有动态，入窗不确定 | 正式可用条目为太平洋时间 12-16 | 否 | A（内容）/ D（入窗） |
| Google CEL 策略（名单外） | 有动态 | 太平洋时间 12-18（日级） | 预览 | A |
| Databricks Unity Gateway 的身份面 | 有动态 | Okta 企业托管授权（12-17）；服务挂起与账户级 API（12-18）；泄露凭证保护（12-19），均为日级 | 否 | A |
| Arcade / Composio / Nango / Pipedream 授权机制 | 有动态 | 见 §4 | Arcade 是 | A |
| IETF OAuth WG / WIMSE | 有动态 | actor-profile -00（12-18）、grant-identifier -00（12-22）、revocation-acknowledgement -04（12-19）、agent-directive-signing -00（12-18）、delegation-interop-profile -01（12-22） | — | A |
| WebTransact WG | 本次未取得（datatracker 对应路径 404，未再试其他路径） | — | — | — |
| OpenID Foundation（主控补核） | 有动态 | AIIM CG 与 Gartner 的第二次 MCP 互操作活动征集参与者（12-22 00:07 CST）；OpenID Federation Entity Collection Endpoint 实现者草案投票通知（12-18，日级） | — | A |
| FIDO / SPIFFE 官网 | 无窗内日期条目（核验入口：FIDO 新闻页、SPIFFE 博客，均未检出窗口日期） | — | — | A（限已读页面） |
| 上期主线在身份层的后续 | 有新证据 | 令牌绑定 issuer；CODA 的凭证归因 | — | A |

### 深拆 1：AWS Cross Organization Delegation and Access（CODA）

- 做了什么：What's New 在 12-17 07:00 CST 发布「AWS Identity and Access Management launches Cross Organization Delegation and Access」。功能面向合作伙伴、托管服务商与中央 IT，需要联系 Support 开通。（A）
- 怎么做的：服务商发起一次访问请求，范围可以是一个账户、一个组织单元或整个组织。客户在一个页面上审阅每一项权限与截止日期并批准，CODA 部署所需的 IAM 角色。服务商侧的每位工程师与 agent 通过 CODA 控制台或 API 取得绑定自身身份的短期凭证。双方都能看到访问记录，客户的 CloudTrail 为每个会话记录服务商、委托以及访问者是人是 agent。客户可以随时撤销。（A，What's New 正文）
- 意味着什么：对使用托管服务商运维多账户的企业，agent 以独立身份出现在 CloudTrail 里成为默认。自建跨云委托的平台可以对照这组字段：服务商、委托、访问者、截止日期。
- 来源：https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iam-crossorgdelegationaccess/

### 深拆 2：AWS Dogwood 策略博客与 Google CEL 策略（身份层的裁决依据）

两处的机制见 §0。与身份相关的一点是：Google CEL 策略的表达式只能引用工具调用的参数与最近一轮用户文本，没有用户身份或租户变量，按用户或租户写的规则目前不适用。

### 深拆 3：Google Agent Identity for GKE（入窗不确定）

- 事实：GKE 发布记录中「Agent Identity for GKE is now generally available」位于太平洋时间 12-16 段；文档《About Agent Identity for GKE》的最后更新日期是 2026-12-16（UTC，日级）。太平洋时间 12-16 对应 CST 12-16 16:00 ~ 12-17 16:00，与窗口部分重叠，无法确定。（A）
- 机制（文档已读）：项目或组织级自动创建 agent identity pool，即一个 SPIFFE trust domain。Pod 通过注解申请身份，GKE 分配 SPIFFE ID、24 小时过期的 X.509 证书与 per-Pod 私钥。Pod 取到的 bound token 与证书密码学绑定，必须走 mTLS，离开原 Pod 不可用；agent 之间用 `/identity` 端点取 ID token，接收方用 pool 的 JWKS 校验。限制：只支持 Linux 节点池；只有 Deployment 自动登记到 Agent Registry；自动获取 bound token 目前只有 Python 与 Java 库支持。（A）
- 来源：Google Cloud 发布记录 GKE 段；https://docs.cloud.google.com/kubernetes-engine/security/about-agent-identity

### 深拆 4：IETF 草案与 Databricks 的企业托管授权

- `draft-ietf-oauth-actor-profile-00`（12-18，工作组文档）：在 JWT assertion grant、JWT access token 与 Transaction Token 中统一委托 actor 的表示，要求 issuer 作用域的 actor 标识。
- `draft-garg-oauth-grant-identifier-00`（12-22，个人草案）：把 grant 定义为「签发它的 issuer 加一个不透明的 grant id」，定义 grant 之间经过认证的父子关系与撤销传播的边界。
- `draft-garg-oauth-revocation-acknowledgement-04`（12-19）：授权服务器对撤销请求返回签名回执，只证明某个时刻收到了撤销请求，不证明令牌已失效。
- WIMSE：`draft-kmbr-wimse-agent-directive-signing-00`（12-18）对下发给 agent 的指令签名；`draft-ezell-wimse-delegation-interop-profile-01`（12-22）规定跨运行时委托的 fail-closed 校验规则与单次使用 grant 的生命周期。（均为 A，摘要级）
- Databricks（日级）：12-17 支持通过 Okta 的企业托管授权管理 MCP 连接器的访问；12-18 可以挂起 MCP、模型或模型提供者服务，阻止新请求而不改权限与配置，账户级身份可以通过账户级 API 列出、挂起、恢复 MCP；12-19 默认开启泄露凭证的检测与吊销。
- 意味着什么：撤销回执、grant id 与 actor profile 三件合起来，是「撤销可证明、委托链可命名」的基础件，但都处于草案阶段。平台团队现在能做的是在自己的令牌里保留 issuer 作用域的 actor 标识与稳定的 grant id。

### 深拆 5：OpenID Foundation——MCP 互操作活动与企业托管授权（主控补核）

- 做了什么：OpenID Foundation 在 12-22 00:07 CST（`article:published_time 2026-12-21T16:07:45+00:00`）发布《Call for participants: next MCP interop event with Gartner》。AI Identity Management Community Group 与 Gartner 举办第二次 MCP 互操作活动，面向 Gartner IAM Summit（伦敦）的参会者展示，征集实现方参与。（A）
- 怎么做的（原文）：活动围绕 MCP Authorization 与 Authorization Extensions 规范里的三项标准做测试。OAuth 提供发现与细粒度访问；Client ID Metadata 用来管理哪些 agent 可以获得访问；Enterprise Managed Authorization 让组织决定是否允许 agent 访问外部资源，以及在什么条件下、身份如何映射。本次新增一项：agent 可以用 SPIFFE 跨平台证明自己的身份。（A）
- 意味着什么：这与 AWS 上期跟踪的「企业托管授权」、MCP SDK 本周的签发者绑定指向同一组规范。对平台团队，这是检验自家 MCP 客户端与网关是否符合这组标准的公开场合。活动的场景与测试细节在另一篇《Securing AI agents: MCP interoperability results at Gartner》里，本次未读。
- 同站其他窗内条目：12-18（日级）《Notice of Vote for Proposed Implementer's Draft of OpenID Federation Entity Collection Endpoint》，投票期为 2027-01-01 至 2027-01-15。（A）
- 来源：https://openid.net/call-for-participants-next-mcp-interop-event-with-gartner/ ；https://openid.net/news/

### 深拆 6：Azure API Management 的 MCP 文档（主控补核）

- Microsoft Learn 搜索 API 返回的 API Management MCP 文档中，最新的 `lastUpdatedDate` 为 10-20 与 06-25，窗内没有更新。同一检索里有两篇产品级文档在窗内更新：Fabric IQ MCP server 入门（12-17 14:03 CST）与「在非 Microsoft 客户端中通过 MCP 连接 Dataverse」（12-19 07:46 CST），属于具体产品的 MCP 接入文档，不是网关或身份基础设施的更新。（A，检索结果级）
- 来源：Microsoft Learn 搜索 API（`raw/main/learn-search-apic.json`）

### 模块洞察

本周身份层的三条线在同一点汇合：裁决的依据从身份标签下沉到参数、历史与签发者。Google CEL 与 AWS Dogwood 是两种确定性策略语言，前者只看当前调用的参数，后者带会话历史算子，两者都选择评估出错即阻断、无法表达则搁置并说明。SDK 层把 issuer 绑定做成默认。跨组织委托与 IETF 的几份草案回答的是谁来委托、委托到哪一级、如何证明已撤销。

---

## §6 模块 6 · Context / Memory / Knowledge

### 结论

1. 记忆与知识层的存储后端从文件走向数据库。OpenViking v0.5.10 把四类元数据统一到 `storage.meta_store`；Cognee 给 Postgres 首次建表加锁；Graphiti 把驱动接口收敛为操作属性。
2. 隔离标识改为必填。Graphiti v1.0.1 正式进入 1.0，`group_id` 必填；Cognee 的 MCP 数据集选择必须用 UUID；OpenViking 对携带两种不同凭证的请求返回 401。
3. OSS 记忆库出现分层：Cognee、Graphiti、OpenViking 高频发版并做破坏性清理；Mem0 连续第六周无版本，本周连提交都没有；Letta 同样无版本。

### 状态表

| 对象 | 窗口内状态 | 关键锚点（CST） | 是否破坏性 | 证据级 |
|---|---|---|---|---|
| OpenViking | 有动态 | v0.5.10（12-21 11:11）；Gateway 更名 Context API（12-23 15:05） | 是 | A |
| Mem0 | 无动态（核验入口：releases.atom、PyPI、npm、commits atom） | — | — | A |
| Cognee | 有动态 | 1.6.15 ~ 1.6.18（12-17 ~ 12-23）；cognee-mcp 1.0.0 / 1.0.1 | 是 | A |
| supermemory | 有动态（提交与 npm） | npm 5.1.4 ~ 5.1.7 | 未见 | A（时间）/ D（机制） |
| Letta | 无动态（核验入口：releases.atom、PyPI、commits atom） | — | — | A |
| Zep / Graphiti | 有动态 | Graphiti v1.0.1（12-17 23:35） | 是 | A |
| Firecrawl | 有动态（仅提交） | API 镜像版本 v2.11.978 ~ v2.11.987（12-19 ~ 12-22） | 否 | A（时间）/ D（机制） |
| Crawl4AI | 无动态（核验入口：releases.atom、PyPI、commits atom） | — | — | A |
| MCP memory server | 有动态（弱） | `@modelcontextprotocol/server-memory` 2.2.4（12-18 15:21） | 未见 | A（时间）/ D（内容） |

### 深拆 1：Graphiti v1.0.1——`group_id` 必填

- 做了什么：v1.0.1 在 12-17 23:35 CST 发布，带 SemVer 承诺：公共 API 的破坏性变更只出现在新的主版本，0.32.x 只接收安全补丁。破坏性变更包括 `group_id` / `group_ids` 必须非空，实体与边的操作迁入 `graphiti.nodes` 与 `graphiti.edges` 命名空间，搜索方法合并，构造函数与运行时客户端参数改名，MCP server 的 `sse` 传输改为 `http` 或 `stdio`。（A）
- 版本说明：v1.0.0 的版本号提交在 12-17 23:29，3 分钟后被改为 1.0.1；PyPI 上没有 1.0.0 的文件。公开可见的 1.0 正式版是 v1.0.1。
- 怎么做的：「组」成为所有读写的一等参数，之前允许省略组的操作现在必须显式给出。迁移路径是人工审查组与数据库迁移、机器按 `MIGRATION.md` 改代码。
- 意味着什么：升级到 1.0 需要把空组的记录迁到命名组，并按迁移文档改调用。留在 0.x 的团队只有 0.32.x 一个补丁窗口。
- 来源：`getzep/graphiti` releases.atom 与 commits atom；PyPI `graphiti-core`；Zep 博客。

### 深拆 2：OpenViking v0.5.10 与 Cognee

- OpenViking v0.5.10：`storage.meta_store` 以 provider 统一装配账号、任务、Watch、Compile 四类存储，可选 file、sqlite、http、mysql、postgres；file 模式已弃用并附离线迁移工具；目录 TTL 功能整体删除；开源 MCP 工具从 28 个减到 18 个，`forget` 由 `rm` 与 `mv` 取代；同一请求携带两种不同密钥时返回 401；请求头只能调低限制，不能调高。12-23 的提交把 OpenViking Gateway 更名为 Context API。（A）
- 结转项：`disabled_tools` 的默认值仍是空列表，文档已有默认值表格，但没有针对写工具默认对模型开放的说明。
- Cognee：1.6.16 把 MCP 的显式数据集选择改为必须用 UUID；1.6.17 把默认 chunk 大小改为 2048，并引入 COGX 1.0（格式规范本次未取得）。（A）
- 意味着什么：对自托管 OpenViking 的团队，v0.5.10 需要停机规划：元数据后端迁移、配置字段删除、MCP 客户端的工具列表刷新。默认值的变化不会报错，但会改变检索质量与成本，升级后需要重跑评测。

### 模块洞察

1. 「组或租户标识必填」成为记忆与知识层的共同方向。Graphiti、Cognee、OpenViking 在同一周把「隔离靠调用方自觉」改成「协议层强制」，每一项都是破坏性升级。
2. 记忆层的部署形态从「单机文件加向量库」转向「按租户的 SQL 元数据加对象与向量存储」，自托管时需要把「元数据放哪、如何迁移」列入架构决策。
3. 选型时应看 OSS 核心库的版本节奏，而不是厂商博客的频率。

---

## §7 模块 7 · Observability / Eval / Guardrails

### 结论

1. 自托管 LangSmith 给出 ClickHouse 的下线流程：SmithDB 接管全部 trace 的读写，0.19 不再支持 ClickHouse。Langfuse、Opik、SigNoz 同周各有一批破坏性或口径相关的变更。
2. 评测单位从单次调用扩展到会话与轨迹：Langfuse 连续五个版本补会话级评测；LangChain 发布读取整段 agent 轨迹的 Raven-1。
3. OTel GenAI 语义约定本周合入 `gen_ai.response.cached` 与 agent span 的 token 口径，缓存命中不再记录用量，agent span 的 token 不含子 agent。
4. 守卫（Guardrails）一侧在开源投入上偏弱：Guardrails AI 核心库自 08-26 无提交，NeMo Guardrails 一个月无版本，AgentOps 连续三期静默。

### 状态表

| 对象 | 窗口内状态 | 关键锚点（CST） | 是否破坏性 | 证据级 |
|---|---|---|---|---|
| LangSmith | 有动态（自托管与 SDK）；Cloud changelog 本周无条目 | 自托管 chart 0.17.84 ~ 0.19.0-rc.38（12-17，日级）；JS SDK 0.16.0 ~ 0.16.2；Python SDK 0.18.0 ~ 0.18.2 | 是 | A |
| Langfuse | 有动态 | v4.100.0（12-17 21:01）~ v4.104.0（12-23 19:17），共 5 个版本 | 否 | A |
| Phoenix | 有动态 | 23.1.0（12-19 02:32）、23.2.0（12-19 08:26） | 是：GraphQL 必须带 有界 `first` | A |
| Helicone | 无动态（核验入口：releases.atom、commits atom） | — | — | A |
| DeepEval | 有动态，仅提交 | 1 条提交（12-21 16:11）；无版本 | — | A |
| Guardrails AI / NeMo Guardrails | 无动态（核验入口：releases.atom、commits atom、PyPI） | — | — | A |
| Opik | 有动态 | 2.5.0（12-17 17:14）~ 2.5.15（12-23 23:10），共 16 个版本 | 否 | A |
| Laminar | 有动态，仅 dev 分支提交 | — | — | A |
| Traceloop / OpenLLMetry | 有动态 | 0.64.2（12-22 22:17） | 否 | A |
| Braintrust | 有动态 | JS SDK 4.3.0（12-17 06:14）、4.4.0（12-22 02:18） | 否 | A |
| AgentOps | 无动态（核验入口：releases.atom、commits atom、PyPI）；疑似停更 | — | — | A |
| SigNoz | 有动态 | v0.156.0（12-18 00:53）、v0.157.0（12-23 03:37）、v0.157.1 / .2 | 是 | A |
| Grafana | 有动态（安全版） | 13.1.13、13.2.9、13.3.4、13.4.1（12-22 ~ 12-23） | 否 | A |
| W&B Weave | 无动态（核验入口：releases.atom、PyPI） | — | — | A |
| OpenInference | 有动态（弱） | 12-17 一批插桩小版本 | 否 | A |
| OTel GenAI 语义约定（名单外，独立仓库） | 有动态 | `gen_ai.response.cached`（12-22 06:56）；agent span token 口径（12-23 01:47） | 否，仍为 Development | A |
| 云厂（AWS / Google Cloud / Azure） | AWS 有动态（成本可见性博客）；Google Cloud 1 条预览指标；Azure AI Foundry 本次未取得（2 个入口 404） | 见深拆 4 | — | A / — |
| Arize AX | 本次未取得（页面无日期级记录） | — | — | — |
| 名单外：Raven-1（LangChain） | 有动态 | 博客 2026-12-16（日级）；HN 12-17 10:01 | — | A / B |
| 名单外：OpenSpans | 线索，未深写 | v1.1.0 ~ v1.2.1（12-22 ~ 12-23） | — | A |

### 深拆 1：LangSmith 自托管——ClickHouse 下线流程

- 做了什么：自托管 changelog 在 12-17 列出多个 chart 版本（日级，无法精确到小时）。0.18.33 与 0.18.34 引入 `clickhouse.query.enabled`；0.19.0-rc.35 ~ rc.38 对应 0.19.10rc1 与 0.19.11rc1。文档《Decommissioning ClickHouse in Self-Hosted LangSmith》写明「LangSmith 0.19 does not support ClickHouse」。（A）
- 怎么做的：SmithDB 接管全部 trace 的摄取与查询，在 PostgreSQL metastore 里建 run 的开始时间索引。流程四步：确认回填已完成；把 `clickhouse.query.enabled` 设为 `false`，此后弃用的端点返回 HTTP 501；等待连续 7 天没有读请求，任何一次读都会重新计数；按部署方式关闭并删除 ClickHouse 数据。前提是所有调用方已迁到 v2 端点，并且必须在 0.18 加 Helm 0.18.34 及以上完成。（A）
- 意味着什么：升级到 0.19 之前必须完成下线，否则无法升级。501 不出现在 Deprecated API Usage 报告里，只能靠调用方报错发现未迁移的调用。0.19.11rc1 的其他要点：MCP core toolset 只含只读工具；Raven-1 的问题有 500 token 上限；本地缓存开关默认关闭，打开后授权结果与价格更新会延迟。
- 来源：LangSmith 自托管 changelog；https://docs.langchain.com/langsmith/self-host-smithdb-decommission-clickhouse.md

### 深拆 2：Langfuse——会话级评测与 MCP 网关

- v4.100.0 引入会话规则与会话转录评测目标（内部预览）；v4.102.0 把会话范围加入规则对话框，支持多条 trace 的会话转录拼装；v4.103.0 与 v4.104.0 让代码评测器可以在会话上运行。会话的边界由空闲时间决定。（A）
- MCP 网关部分见 §4。v4.102.0 在摄取时把推理 token 从输出 token 中减出，这与 OTel GenAI 语义约定「输出 token 应包含推理 token」的方向相反，属于 Langfuse 的内部口径。
- 结转项：MCP 网关的文档已没有预览标签；组级策略只在 Pro 加 Add-on 或 Enterprise 提供，自托管为 Enterprise Edition。
- 来源：`langfuse/langfuse` releases.atom；PR #22289；MCP Gateway 文档。

### 深拆 3：OTel GenAI 语义约定、Opik、Raven-1

- OTel GenAI 语义约定已迁到独立仓库 `semantic-conventions-genai`。12-22 合入 `gen_ai.response.cached`：响应完全由缓存返回时设为 `true`，此时不应记录 `gen_ai.usage.*`，避免缓存响应重复计入 token；Anthropic 的缓存读取与缓存创建 token 必须加到输入 token 上。12-23 的提交明确 agent span 的 token 用量只统计该次调用自己发起的推理，不含子 agent。12-19 为大体积属性增加了 `_ref` 变体，值是外部存储的 URI。（A）
- Opik 2.5.0 按 GenAI 语义约定 v0.1.0 把 21 种 operation name 与属性映射到 span 字段；2.5.7 起开源版 Opik 自带 MCP server；2.5.11 把 Python 评测器限制到指定用户；2.5.12 按缓存写入费率计价；2.5.14 移除 Cost center 的功能开关。（A）
- Raven-1（LangChain Labs）：输入是整段 agent 轨迹，支持 LangSmith messages、OpenAI Chat Completions、OpenAI Responses、Anthropic Messages、ATIF 五种格式。用户写自然语言问题，不需要写 judge 提示词；模型返回答案和指向轨迹原文的证据位置。据 LangChain 披露（未独立核实），精度为 Opus 5.5 的 90%，成本低 450 倍。模型闭源、仅美国部署。（发布 A；数字 B）
- 意味着什么：自建 OTel 管道时，缓存命中的 span 不应再带用量字段，否则成本面板会重复计费。按组织或按 agent 汇总成本时，需要明确求和时包含哪些层级。Langfuse 对推理 token 的处理与规范方向相反，跨平台比较成本时需要换算。

### 深拆 4：SigNoz、Phoenix、云厂与停更名单

- Braintrust（JS SDK 4.3.0 于 12-17 06:14、4.4.0 于 12-22 02:18 发布）：官方 changelog 的「December 2026」条目（月级，无法判定是否入窗）列出 ATIF v2 轨迹导入、超出组织查询速率限制的查询继续执行并消耗额度的 Query burst（公测期免费，public preview）、语音评测。SDK 版本在窗内，changelog 条目作为同对象的背景。（A）
- SigNoz v0.156.0（12-18 00:53）：旧的查询 API 与 v1 通知渠道 API 默认关闭；SQL 校验失败的面板、告警规则与变量查询被拒绝；指向回环、私网、link-local 地址的通知渠道默认不能再创建、更新或测试；日志开始双写到原生 JSON 存储，升级后需要为双倍写入留出容量。v0.157.0 新增 OAuth 端点与 auth client。（A）
- Phoenix 23.1.0：GraphQL 的每个 connection 字段必须带有界的 `first`；mustache 模板的 partial 不能读文件；f-string 模板的字段只允许访问数据；评测器支持 Gemini Decisions API。
- AWS：ML 博客在 12-19 02:17 CST 发布《Understanding AI agent costs: Agent-level cost visibility with Amazon Bedrock AgentCore》。AgentCore Observability 的 agent cost 是 re:Invent 2026 引入的预览功能。ADOT 与 AWS 服务产生遥测时，功能给客户端与服务端 span 附加成本估算属性，成本覆盖模型推理、运行时计算、Gateway、Memory、Browser、Code Interpreter 与在线评测。使用前提是启用 CloudWatch Transaction Search（默认未启用），并逐一打开运行时与每个 AgentCore 资源的 tracing。估算基于公开定价，不含私有定价与折扣，用于运营监控，不用于账单对账。（A，正文已读）
- Google Cloud：PayGo 吞吐阈值、token 消耗与请求计数指标在 Cloud Monitoring 预览（太平洋时间 12-17）。（A）
- 停更与低维护：AgentOps 最新版本为 2025-08-29，最新提交为 2026-06-25，连续三期无动态，标为疑似停更；Guardrails AI 核心库自 08-26 无提交；LangSmith Cloud changelog 本周没有新条目。
- 结转项：Helicone #5907 的 patch 本期读到，删除了已公开的默认密钥，启动脚本拒绝旧值，API key 只能访问自身组织。DeepEval 的 agent judge（12-11 合并）让 judge 带工具分页读取 trace，自动审查标出的 4 个高优先级问题在合并时未修复。

### 模块洞察

1. 观测后端的存储与评测的单位同时换代。LangSmith 用 SmithDB 取代 ClickHouse，并给出不可逆的下线流程；Langfuse、LangChain、Braintrust、DeepEval 把评测输入扩展到会话、轨迹与音频。
2. OTel GenAI 语义约定成为跨平台的共同底线，但口径仍有分歧，跨平台汇总成本之前需要先对齐。
3. 网关与 MCP 的融合带来新的采购约束：Langfuse 的组级 MCP 策略有套餐门槛，LangSmith 把 MCP core toolset 收敛为只读。
4. 开源守卫赛道的投入弱于观测与评测。

---

## §8 模块 8 · 托管 Agent 平台与企业控制面

### 结论

1. Google 给语义治理加了确定性的 CEL 策略（预览），治理层分成确定性检查与模型判断两段。
2. Databricks Unity Gateway 补上了「出事时能停下」的开关：MCP、模型、模型提供者服务可以挂起与恢复，不改权限与配置。
3. Anthropic 控制面本周的变化集中在成本报表与凭证管理：成本报表的部分字段可以为空，并改为月内出账；Claude Tag API 可以管理服务凭证与允许、阻止的域名。
4. AWS AgentCore 本周没有新功能公告，更新集中在运行时数据接入与工具链归档。Microsoft 的 Azure Updates 本期取得，窗内 6 条里没有 agent 相关条目。

### 状态表

| 对象 | 窗口内状态 | 关键锚点 | 是否破坏性 | 证据级 |
|---|---|---|---|---|
| AWS Bedrock AgentCore（控制面） | 有动态（文档级 3 条） | 见 §2 | 否 | A |
| AWS 身份与边界 | 有动态 | CODA（12-17）；WAF 检测攻击侧 agent 框架（12-17） | 否 | A |
| Microsoft Foundry / Agent 365 | Foundry 文档有 2 处增量；Agent 365 本次未取得；Azure Updates 本期取得 | 概念页 12-22 02:24 更新 | 默认权限收窄 | A / — |
| Google Gemini Enterprise Agent Platform | 有动态 | CEL 策略（太平洋时间 12-18）；PayGo 指标预览与 Security page 美国辖区正式可用（12-17）；Claude 5.6 登陆 Model Garden（12-21） | 否 | A |
| Google 语义治理自然语言策略 | 无新增量 | — | — | A |
| Databricks（Unity Gateway / Managed Agent Service） | 有动态，无 Managed Agent Service 条目 | 12-17 ~ 12-22（日级） | 否 | A |
| Anthropic Claude Platform | 有动态 | 12-17、12-18、12-21、12-22（页面日期） | 集成需适配 | A |
| LangSmith Cloud / Managed Agents / Fleet | 无动态 | — | — | A |
| Salesforce Agentforce / ServiceNow / IBM | 本次未取得（入口返回 403、404 或 JS 空壳） | — | — | — |

### 深拆 1：Google CEL 策略（预览）

- 做了什么：Gemini Enterprise Agent Platform 发布记录在太平洋时间 12-18 列出「CEL policies for semantic governance (Preview)」。创建入口是控制台的「Add business policy > CEL policy」或 REST 的 `toolCallRule`。（A）
- 怎么做的：一条策略只管一个 agent 的一个 MCP 工具。表达式在保存时按工具的 `inputSchema` 做类型检查；执行时 `true` 放行，`false` 拒绝，评估出错时在执行模式下阻断调用。表达式可以读工具调用的顶层参数、一层对象属性与最近一轮用户文本。文档的选型建议是：「If the tool call's argument values decide it, use a CEL policy. If the decision needs judgment about meaning, intent, or context, use a natural-language policy.」CEL 放行之后，默认仍由模型做意图匹配。（A）
- 限制：表达式最多 5,000 个字符；一个策略不能同时设置 CEL 规则与自然语言约束；执行按保存的工具定义，schema 漂移会导致报错或过度放行。
- 意味着什么：金额上限、币种白名单、格式校验这类可以确定判定的规则，可以从模型审查里拿出来，交给可版本化、可演练、可按参数值回归测试的表达式。按用户身份或租户写的规则、需要跨工具计数的规则，目前不适用。
- 来源：https://docs.cloud.google.com/gemini-enterprise-agent-platform/release-notes ；https://docs.cloud.google.com/gemini/platform/govern/policies/configure-cel-policies

### 深拆 2：AWS Dogwood 策略博客

- 做了什么：AWS ML 博客在 12-23 05:40 CST 发布《Author Dogwood policies in your coding agent for Amazon Bedrock AgentCore》，以一组银行纠纷处理的规则为例，说明自然语言规则如何变成 AgentCore policy。（A）
- 怎么做的：策略语言是开源的 Dogwood。「只有满足某条件才允许」这类要求会被写成 `forbid` 而不是 `permit`，因为「A forbid takes precedence over any permit」。速率限制按会话历史统计 `::request` 事件，被拒绝或失败的尝试也计入，当前调用也计入。「成功完成过某调用」这类前置条件匹配 `::response` 事件，只有网关处于 `ENFORCE` 模式时才记录。六条示例规则里四条翻译成策略，两条被搁置并说明原因：一条因为策略只能比较日历日与时刻、不能按星期几判断，另一条因为工具 schema 里没有规则提到的字段。搁置的规则保存在 `non_translatable` 集合里，可以改写、换一种控制方式或保留为人工流程。（A）
- 意味着什么：不生成一条「能通过校验但执行的是别的事」的策略，比强行翻译更安全。本周 AgentCore 发布说明页没有对应的窗内条目，实际执行以服务为准。

### 深拆 3：Databricks、Anthropic、AWS

- Databricks（日级）：12-18 可以挂起 MCP、模型或模型提供者服务，在事故期间阻止新请求而不改权限与配置，需要 metastore admin、所有者或 MANAGE 权限；账户级身份可以通过账户级 API 列出、挂起、恢复 metastore 内的 MCP。12-17 `system.ai_gateway.usage` 改为近实时，通常几分钟内可用。12-18 之后，合作方提供的 AI 功能不能再通过 Settings API 关闭。（A）
- Anthropic Claude Platform（页面日期）：12-22，Usage and Cost Analytics 的 `model`、`product`、`context_window` 字段可以为空；部分成本改为月内出现，11 月与 12 月的总额可能高于此前保存的报表；Claude Tag API 可以管理 Tag Bundle 的服务凭证与允许、阻止的域名（beta）。12-21，Claude Opus 5.6 与 Sonnet 5.6 要求 30 天数据保留，除非组织有资格在零数据保留下使用。12-18，Claude API 的证书换为 P-384，并预告未来要求 TLS 1.3。（A）
- AWS：What's New 窗内 83 条里没有 AgentCore 新功能公告。12-17，AWS WAF 的托管 IP 信誉列表加入 11 个攻击侧 agent 框架的基础设施来源，已启用该规则组的客户自动阻断。12-21 ~ 12-22，Claude Sonnet 5.6、Opus 5.6 与 OpenAI 的 GPT-6.2 Cyber 上架 Bedrock，属于模型上架，不是基础设施变化。（A）
- Microsoft：Azure Updates RSS 本期取得（200 条，最新到 12-22 01:59 CST），窗内 6 条没有 Foundry、Entra、APIM 或 API Center 条目。Agent 365 / M365 Message Center 需要登录，未取得。

### 模块洞察

1. 治理层出现「确定性」与「判别式」的分层。Google 的 CEL 策略与自然语言策略并列，CEL 之后仍运行意图匹配；AWS 的策略语言把「禁止优先」写成语言规则。
2. 控制面在补「出事时能停下」的开关：Databricks 的服务挂起不动权限，OpenClaw 的 `defaults.allowAlways` 停止新增永久批准。AWS AgentCore 本周没有对应的新开关。
3. 计费口径本周有三处变动，都不是新价格，而是数据形状的变化：Anthropic 成本报表的空字段与月内出账，Databricks 的近实时用量表，AWS 博客里按 span 归集的估算成本。
4. 身份叙事继续从「agent 有身份」推进到「每个会话可归因到人或 agent」：AWS CODA 的 CloudTrail 记录，Databricks 经 Okta 的企业托管授权。

---
## §9 云厂商托管 agent 能力对照与价值链视角

### 9.1 托管 agent 平台对照（只列分片中有原文依据的单元格）

| 维度 | AWS Bedrock AgentCore | Microsoft Foundry Hosted Agents | Google Gemini Enterprise Agent Platform | Databricks Unity Gateway | Anthropic Claude Platform | 阿里云百炼 | 腾讯云 ADP |
|---|---|---|---|---|---|---|---|
| 本窗口新发布 | PUBLIC 模式 EFS / S3 Files 挂载正式可用；Gateway Web Search Tool 新增两个区域；Starter Toolkit 归档说明 | 概念页更新：默认权限收窄到 Responses API；credential rules（预览） | CEL 策略（预览）；PayGo 指标（预览） | 服务挂起与恢复；账户级 MCP API；近实时用量 | 成本报表字段与出账节奏变化；Tag API 凭证与域名管理 | 12-17 两条，不属运行时 / 沙箱 | 模型下线与自动切换公告 |
| 持久化 / 存储 | PUBLIC 模式挂载 EFS / S3 Files；Session storage（预览）按会话隔离、14 天空闲过期 | 会话持久卷 `$HOME` 与 `/files`，缩容到零后可恢复 | 本次未取得 | — | — | 背景：挂载 Git 仓库的会话需开启沙箱持久化（11-30） | 本次未取得 |
| 沙箱内的凭证 | 背景：Strands Box 在沙箱内逐个检查网络请求 | credential rules：沙箱内占位符，平台在沙箱外按 host、path、method 注入真实令牌（预览） | — | — | 背景：限定网络云沙箱的部分调用在 API 一侧被拒绝（12-15） | 本次未取得 | 本次未取得 |
| 身份 | CODA：每位工程师与 agent 持有绑定自身身份的短期凭证，CloudTrail 记录会话的人或 agent | agent 身份默认只能经项目端点以 Responses API 调用模型 | 背景：Agent Identity for GKE 正式可用（太平洋时间 12-16，入窗不确定） | 经 Okta 的企业托管授权管理 MCP 连接器访问 | Tag API 管理服务凭证（beta） | 背景：Managed Agents Credential 支持 OAuth 托管（12-07） | 本次未取得 |
| 每次调用的裁决 | 背景：AgentCore policy（Dogwood），`forbid` 优先、按会话历史计数（本周为博客披露） | 出站规则按目标匹配 | CEL 策略只检查单个 MCP 工具调用的参数；之后运行意图匹配 | 服务可挂起；泄露凭证自动吊销 | — | 本次未取得 | 本次未取得 |
| 观测与成本 | agent cost（预览）：按 span 归集估算成本，基于公开定价 | 本次未取得 | PayGo 吞吐、token 与请求指标（预览） | `system.ai_gateway.usage` 近实时 | 成本报表月内出账，部分字段可为空 | 背景：在线评测（12-17） | 切换后按新模型价格计费 |

「本次未取得」表示本期没有读到对应入口或页面，不表示没有该能力。「背景」表示披露时间早于本窗口。Microsoft 列的依据是 Learn 文档；Azure Updates 窗内 6 条没有 agent 相关条目。火山方舟与 Coze 本期未取得，不列入本表。

### 9.2 价值链视角

| 环节 | 本周活动 | 代表 |
|---|---|---|
| 身份与登录 | 跨组织委托成为托管流程；令牌绑定签发者；凭证按目标注入 | AWS CODA、MCP Rust / Python SDK、Foundry credential rules、Databricks 经 Okta 的授权 |
| 准入与发现 | 注册表持续核验，拿不准的结论进人工审核 | MCP Registry |
| 每次调用的裁决 | 确定性规则先判参数、历史与签发者，模型再判意图；判不了的有写明的去处 | Google CEL、AWS Dogwood、Langfuse 网关、OpenClaw、OpenAI Agents SDK |
| 执行面 | 令牌留在沙箱外；不带 VPC 的持久化挂载 | Foundry、Claude Code、AgentCore Runtime、OpenAI Skydive（Windows 版） |
| 状态与记忆 | 隔离标识改为必填；元数据存储转向数据库 | Graphiti 1.0.1、Cognee、OpenViking |
| 观测、评测与成本 | 评测单位扩展到会话与轨迹；缓存与子 agent 的 token 口径明确；按 span 归集估算成本 | Langfuse、Raven-1、OTel GenAI 语义约定、AWS agent cost |

上期活动最密集的是「每次调用的裁决」，本周仍在这一环，内容从「逐次裁决」推进到「先确定性、后模型」。

---

## §10 对比表（模块 × 产品）

| 模块 | 产品 / 厂商 | 版本或日期 | 变化 | 是否破坏性 | 证据级 |
|---|---|---|---|---|---|
| 1 | OpenClaw | 2026.12.14 ~ 12.18，12-17 ~ 12-23 | 永久批准可关闭；共享会话按参与者 × 会话授权；cron 保存时校验 | 是 | A |
| 1 | OpenClaw | v2026.11.34，12-21 | extended-stable 通道新版本，不包含 12 月的权限改造 | 否 | A |
| 1 | OpenAI Agents SDK（Python / JS） | Python v0.28.0（12-19）、v0.29.0（12-22）；JS v0.24.0（12-18）、v0.25.0（12-22） | 按次 MCP 审批进入稳定线；审批状态进入检查点；A2A executor | 需先升级 worker | A |
| 1 | Claude Code | 2.1.350 ~ 2.1.357，12-17 ~ 12-23 | 沙箱三项新设置；按仓库的 Code Review 月度支出上限 | 是 | A |
| 1 | Google ADK Python | 1.40.0，12-18 | 工具出网 SSRF 防护；会话反序列化白名单 | 可能 | A |
| 1 | Microsoft Agent Framework | python-1.29.0，12-18 | agent 循环的 token、成本、时间预算 | 否 | A |
| 2 | AWS AgentCore Runtime | 12-18 | PUBLIC 模式 EFS / S3 Files 挂载正式可用 | 否 | A |
| 2 | AWS AgentCore Starter Toolkit | 披露 12-22 | 仓库归档，计划 2027-06-10 弃用 | 是（未来） | A |
| 2 | Microsoft Foundry Hosted Agents | 文档 12-22 | agent 身份默认权限收窄到 Responses API | 是 | A |
| 2 | 腾讯云 ADP | 公告 12-21，生效 2027-01-22 | 两个 DeepSeek Flash 模型下线与自动切换 | 是（未来） | A |
| 3 | Microsoft Foundry Hosted Agents | 文档 12-22 | credential rules（预览）：令牌留在沙箱外 | 预览 | A |
| 3 | Claude Code 沙箱 | 2.1.352 / 2.1.354 | `--hide-token-from-sandbox`；`sandbox.filesystem.ask` | 否 | A |
| 3 | OpenAI Skydive | 12-18（太平洋时间） | Windows 版上线 | 否 | A |
| 4 | MCP Registry | v1.8.34 ~ v1.8.41，12-17 ~ 12-20 | 每 8 小时签名扫描；六生态完整性；管理员限时审批 | 否 | A |
| 4 | MCP Python SDK | 2.4.0（12-19）、2.4.1（12-21） | 新 OAuth 客户端；令牌绑定签发者字段 | 是 | A |
| 4 | MCP Rust SDK | 3.16.0（12-18）、3.17.0（12-22） | 无法确认 issuer 时丢弃令牌；跨 origin 回调必须带 issuer | 是 | A |
| 4 | MCP TypeScript / Kotlin / C# SDK | 2.6.0 / 0.17.0 / 2.5.0，12-18 ~ 12-23 | Events、Tasks、Skills 扩展落地 | 是 | A |
| 4 | Arcade | 1.14.0（预览） | 默认不回传终端用户的 OAuth access token | 是 | A |
| 4 | Google Toolbox | v1.21.0，12-18 | Secret Manager 集成；allowlist 文件；多处加固 | 否 | A |
| 4 | Langfuse AI Gateway | v4.101.0 ~ v4.104.0，12-18 ~ 12-23 | MCP 访问策略；工具调用上的 guardrail | 否 | A |
| 5 | AWS IAM | 12-17 | Cross Organization Delegation and Access | 否 | A |
| 5 | AWS WAF | 12-17 | IP 信誉列表加入攻击侧 agent 框架的基础设施 | 否 | A |
| 5 | IETF OAuth / WIMSE 草案 | 12-18 ~ 12-22 | actor profile -00、grant identifier -00、撤销回执 -04 等 | — | A |
| 5 | Google Agent Identity for GKE | 太平洋时间 12-16（入窗不确定） | 正式可用 | 否 | A / D |
| 6 | Graphiti | v1.0.1，12-17 | 正式进入 1.0；`group_id` 必填 | 是 | A |
| 6 | OpenViking | v0.5.10，12-21 | 元数据存储统一；MCP 工具 28 → 18；凭证冲突返回 401 | 是 | A |
| 6 | Cognee | 1.6.15 ~ 1.6.18，12-17 ~ 12-23 | MCP 数据集选择必须用 UUID；默认 chunk 2048 | 是 | A |
| 7 | LangSmith（自托管） | chart 0.17.84 ~ 0.19.0-rc.38，12-17 | ClickHouse 下线流程；0.19 不再支持 ClickHouse | 是 | A |
| 7 | Langfuse | v4.100.0 ~ v4.104.0，12-17 ~ 12-23 | 会话级评测；MCP 网关策略 | 否 | A |
| 7 | OTel GenAI 语义约定 | 12-22 / 12-23 提交 | `gen_ai.response.cached`；agent span 的 token 不含子 agent | 否 | A |
| 7 | Opik | 2.5.0 ~ 2.5.15，12-17 ~ 12-23 | OTel GenAI v0.1.0 映射；缓存写入费率计价 | 否 | A |
| 7 | SigNoz | v0.156.0，12-18 | 旧查询 API 默认关闭；通知渠道禁私网；日志双写 | 是 | A |
| 7 | Phoenix | 23.1.0，12-19 | GraphQL 有界 `first`；模板限制 | 是 | A |
| 8 | Google Gemini Enterprise Agent Platform | 太平洋时间 12-18 | CEL 语义治理策略（预览） | 预览 | A |
| 8 | AWS ML 博客（Dogwood 策略） | 12-23（CST） | 披露 AgentCore policy 的执行模型 | — | A |
| 8 | Databricks Unity Gateway | 12-17 ~ 12-18（日级） | 服务挂起与恢复；账户级 MCP API；Okta 企业托管授权 | 否 | A |
| 8 | Anthropic Claude Platform | 12-18 ~ 12-22（页面日期） | 成本报表字段与出账节奏；Tag API 凭证与域名；TLS 1.3 预告 | 集成需适配 | A |

注：AWS Dogwood 策略博客页面标注的发布时间是 2026-12-22T13:40:14-08:00，即 12-23 05:40 CST。AWS agent cost 可见性博客的 RSS `pubDate` 为 2026-12-18T18:17:12Z，即 12-19 02:17 CST。

---

## §11 周环比（对照第 26 期）

完整三列素材见 `wow.md`。要点：

- **延续**：每次动作的裁决（从一步变为先确定性、后模型）；OpenClaw 的高频发版与权限收紧；OpenAI Agents SDK（预发布能力转入稳定线）；Claude Code 沙箱；MCP 规范静默、实现与注册表持续变化；IETF 草案；Langfuse 网关；国内三家在运行时面静默；Mem0 无版本。
- **新出现**：Google CEL 策略与 AWS Dogwood 机制博客；AWS CODA；MCP SDK 的令牌绑定签发者与 Registry 的签名扫描；Foundry credential rules；AgentCore PUBLIC 模式挂载正式可用；LangSmith 的 ClickHouse 下线流程；OTel GenAI 语义约定的缓存与子 agent 口径；Raven-1；Graphiti 1.0.1；Strands 仓库更名。
- **消失或降温**：AWS AgentCore 的 Policy、Registry、Greenlight 连续两周没有新披露；AWS News Blog 窗内无新文章；Anthropic 限定沙箱没有新的阶段公告；E2B、Browserbase、browser-use、agent-browser 窗内无版本；Modal Windows 沙箱无后续；LangSmith Cloud changelog 本周无条目；AgentOps 疑似停更。
- **解除或部分解除的结转项**：OpenAI 按次审批进入稳定线；Azure Updates 入口；Helicone #5907 的默认值改动；DeepEval agent judge 机制；Foundry Hosted Agents 的文档增量；Opik 2.5.0 系列入窗。
- **两期对照**：第 26 期问「每一次动作凭什么放行」，第 27 期的回答是「先由确定性规则判，再由模型判」。第 26 期对「检查不了」的三分法需要扩充为四种带记录的处理加一种有条件的放行。

---

## §12 发现层摘要

| 组 | 名单外深写或引用 | 仅记录 | 说明 |
|---|---|---|---|
| A（模块 1、8） | 1 条：Microsoft Research HarnessMinusMinus | 16 条 | HN Algolia 13 组关键词（114 条）与 4 次 WebSearch；排除一条不存在的仓库线索（`anthropics/agent-harness` v2.0.0，仓库 404） |
| B（模块 2、3） | 1 条：Foundry credential rules（由概念页内容比对发现）；另 1 条背景深写：Trigger.dev 的 Firecracker 确定性（原文 12-15，窗外） | 10 条 | HN Algolia 20 组查询（去重 376 条）；排除 Dardo（HN 标题与 README 不符）等线索；国内名单外未发现新对象 |
| C（模块 4、5） | 5 条：Google CEL 策略、AWS Dogwood 策略博客、AWS CODA、IETF 草案、Databricks 身份面 | 10 条 | HN Algolia（去重 171 条）；WebSearch 4 次返回为空或聚合页 |
| D（模块 6、7） | 2 条：Raven-1、OTel GenAI 语义约定独立仓库 | 13 条 | HN Algolia 14 组关键词（去重 111 条）；WebSearch 4 次返回为空 |
| 主控 | 1 条：OpenID Foundation 的 MCP 互操作活动征集（补核身份类未扫入口时发现）；补读 1 条：AWS ML 博客的 agent cost 可见性 | 7 条 | 厂商新闻室 RSS 与列表页扫描；HN Algolia 12-17 00:00 ~ 08:00 CST 切片补查（10 个关键词，去重 89 条） |

- 主控补查的切片线索（均未深写）：Replit Frontier《Orchestrating MicroVMs at Scale》（12-17 06:09 CST）、HubSpot Engineering《A Layer Cake Approach to Securing Agent Capabilities》（12-17 03:41 CST）、Allstate 关于持续受到 AI 工具攻击的说明（12-17 00:22 CST）。
- 主控补核时仅记录的线索：Microsoft 的 Fabric IQ MCP server 与 Dataverse MCP 接入文档在窗内更新（产品级）；OpenID Federation Entity Collection Endpoint 实现者草案投票通知（12-18，日级）。
- 未纳入但值得下期留意的线索：OpenSpans（agent trace 路由器，v1.1.0 ~ v1.2.1）；LangChain 与 Braintrust 同周引用的 ATIF 轨迹格式（规范原文未取得）；HN 上多个在 MCP stdio 服务器前加审批或限额的个人项目；记忆层的一批 Show HN 级新项目。
- 厂商新闻室窗内条目中不属于基础设施的：OpenAI 发布 Voyager（12-21）与 Daybreak 的 GPT-6.2 Cyber（12-21）；Anthropic 发布 Claude Opus 5.6 与 Sonnet 5.6（12-21）。三者对基础设施的影响体现在各模块的适配条目里。
- WebSearch：可以调用，但对本窗口日期的返回质量弱，没有作为证据使用。名单外发现依靠 HN Algolia、releases atom、registry 与厂商 changelog。

---

## §13 模块 × 厂商矩阵素材与覆盖汇总

### 13.1 信号强度评分（0 ~ 3；编辑判断，依据为各模块状态表）

0 = 窗内无公开信号或该列不适用；1 = 仅单一条目或仅背景；2 = 单一实质更新；3 = 结构性变化。数据文件：`charts/data-module-vendor-matrix.csv`。

| 模块 | AWS | Microsoft | Google | OpenAI | Anthropic | OpenClaw | 开源·其他 |
|---|---|---|---|---|---|---|---|
| 1 Harness / Agent OS | 2 | 2 | 2 | 3 | 2 | 3 | 2 |
| 2 Runtime / Session / State | 2 | 2 | 0 | 1 | 1 | 2 | 1 |
| 3 Sandbox / Computer Use / Browser | 0 | 2 | 0 | 2 | 2 | 1 | 1 |
| 4 Tool Gateway / Protocol | 1 | 0 | 3 | 0 | 1 | 0 | 3 |
| 5 Identity / Auth / Permission | 3 | 0 | 2 | 0 | 1 | 2 | 2 |
| 6 Context / Memory / Knowledge | 0 | 0 | 0 | 0 | 0 | 0 | 3 |
| 7 Observability / Eval / Guardrails | 1 | 0 | 1 | 0 | 1 | 1 | 3 |
| 8 企业控制面 | 1 | 0 | 3 | 0 | 2 | 1 | 2 |

评分说明：

- 模块 1 的 OpenAI 与 OpenClaw 给 3，依据是审批成为检查点里的状态，以及三项权限模型的改造。Anthropic 的 Claude Code 有三项沙箱新设置与一项破坏性变更，按条目数量可以升为 3。
- 模块 2 的 Microsoft 给 2，依据是 Foundry 概念页的两处增量（默认权限收窄与 credential rules 的接入），属文档级变化。
- 模块 3 的 AWS 为 0，表示本组没有扫到 AWS 的沙箱条目。
- 模块 4 与模块 8 的 Google 给 3，依据是 CEL 策略把治理分成确定性检查与模型判断两段，属预览功能。
- 模块 5 的 AWS 给 3，依据是 CODA 把跨组织委托做成托管流程。Google 的 Agent Identity for GKE 正式可用条目因入窗不确定只按背景计，给 2 的依据是 CEL 策略的身份相关限制与 Agent Gateway 的文档。
- 模块 6 只有「开源·其他」一列有信号，OpenViking、Graphiti、Cognee 都记在该列。
- 模块 7 的 AWS 给 1，依据是 agent cost 可见性的博客，功能本身是预览，且在 re:Invent 引入。
- 「开源·其他」一列包括 MCP 及其 SDK 与 Registry、Langfuse、LangSmith、OTel、Opik、Phoenix、SigNoz、Databricks、Arcade、Composio、Google Toolbox、Raven-1 等。
- 多个 0 不等于没有能力，也不等于没有发布；一部分受入口未取得影响。

### 13.2 覆盖汇总

- 固定对象与名单外纳入对象均在 §1 ~ §8 的状态表中有一行终态。
- OpenClaw 终态：有动态，无迁出、更名或归档；仓库仍为 `openclaw/openclaw`，npm 的 `latest` 指向 2026.12.18，`extended-stable` 指向 2026.11.34。
- 分组统计：A 组 32 个对象，有动态 20，无动态 7，本次未取得 5；B 组 22 个，有动态 10，本次未取得 4，另 Modal 与 Daytona 的变更内容未取得；C 组 27 项，有动态 19，无动态 5，本次未取得 3；D 组 27 个固定对象，有动态 16，无动态 8，本次未取得 1（Arize AX 因页面无日期级记录也按未取得处理）。各组未取得率均低于 25%，未触发换入口补搜。
- 标为「本次未取得」的对象及已试入口：

| 对象 | 已试入口 |
|---|---|
| Agent 365 / M365 Message Center | 1. `learn.microsoft.com/en-us/agent-365/whats-new`；2. `learn.microsoft.com/en-us/microsoft-365-copilot/agent-365/whats-new`；3. `microsoft.com/en-us/microsoft-365/blog/rss/`；4. Tech Community `Microsoft365Blog` RSS；Message Center 需要登录 |
| Coze / 扣子更新日志 | 1. `www.coze.cn/open/docs/guides/changelog`（curl 与 WebFetch）；2. `www.coze.com/open/docs/guides/changelog`（curl 与 WebFetch） |
| 火山方舟产品更新公告 | 1. `www.volcengine.com/docs/1159177`（curl，两种 UA）；2. WebFetch 同址；3. WebFetch `docs.volcengine.com/docs/1159177`（超时）；4. WebFetch `docs.volcengine.com/docs/1159177?lang=zh`（仅导航）；5. WebSearch（无结果） |
| 阿里云 AgentBay 发布记录 | 1. `help.aliyun.com/zh/agentbay/product-overview/release-notes`；2. `.../product-overview/what-is-agentbay`；3. `.../product-overview/release-notes-1` |
| Databricks Mosaic Agent Framework SDK | 1. `databricks/mosaic-agents` releases.atom；2. `databricks/mosaic-agent-framework` 等三个猜测仓库名；3. PyPI `databricks-agent-framework` |
| Claude Agent SDK Python 0.2.195 之后的变更说明 | 1. GitHub releases.atom 正文；2. raw CHANGELOG.md（停在 0.2.194） |
| Salesforce / ServiceNow / IBM | Salesforce 4 个文档与发布说明入口；ServiceNow 1 个发布说明页（JS 空壳）；IBM 2 个文档入口（403） |
| MCP Registry 治理规则正文 | 1. `docs/administration/README.md`；2. GitHub `docs/administration` 目录页（只得到文件名） |
| Azure API Center 发布说明页 | 1. Azure Updates RSS（本期取得，窗内无相关条目）；2. Microsoft Learn 搜索 API（APIM 的 MCP 文档窗内无更新；API Center 的发布说明页未打开） |
| WebTransact WG | 1. datatracker `/wg/webtransact/documents/`（404）；2. datatracker 文档搜索（无同名工作组文档）；3. HN Algolia 窗口检索（0 条） |
| Azure AI Foundry 评测与观测发布说明 | 1. `learn.microsoft.com/en-us/azure/ai-foundry/releases/2026-12`（404）；2. `/azure/ai-studio/releases/overview`（404） |
| Arize AX | 1. Phoenix releases.atom；2. `docs.arize.com/phoenix/ax/overview`（无日期级记录） |
| Daytona 窗内版本的变更内容 | 1. `daytonaio/daytona` atom；2. `daytona/clients` atom；3. 仓库、tag 与 blob 路径下的 CHANGELOG（均无版本段）；4. `www.daytona.io/docs/changelog`（404） |
| Modal 1.7.1 的变更内容 | 1. `modal-labs/modal-client` atom 正文（仅标题）；2. `modal.com/changelog`（无对应条目） |
| Nango managed 1.7.7 ~ 1.7.9 的正文 | 1. releases.atom（正文截断）；2. `nango.dev/changelog`（空响应） |
| Pipedream changelog | 1. `pipedream.com/changelog`（503）；2. npm `@pipedream/connect`（404） |
| LangSmith 新 SDK 仓库地址 | 1. `langchain-ai/langsmith-sdk-python`（404）；2. `langchain-ai/langsmith-sdk-js`（404） |
| Grafana Gavel 仓库与窗内动态 | 1. `grafana/gavel` releases 与 commits atom（404）；2. `github.com/grafana/gavel` 与另一个猜测路径（404）；3. HN Algolia 窗口检索（无相关条目） |

- 未扫对象：SPIFFE / SPIRE 官网的完整发布记录（SPIFFE 博客与 FIDO 新闻页只做了窗口日期检出）；GitHub Trending；Google Cloud 博客；OpenAI Cookbook 仓库；X 与其他社交信号；腾讯云 ADP 产品文档动态页；Azure Updates 在 12-22 02:00 CST 之后的条目。

---

## §14 来源

- **AWS**：[What's New feed](https://aws.amazon.com/about-aws/whats-new/recent/feed/)｜[CODA](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iam-crossorgdelegationaccess/)｜[WAF 检测攻击侧 agent 框架](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-waf-detects-agentic-frameworks/)｜[AgentCore 发布说明](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/release-notes.html)｜[AgentCore Runtime 文件系统配置](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-filesystem-configurations.html)｜[Dogwood 策略博客](https://aws.amazon.com/blogs/machine-learning/author-dogwood-policies-in-your-coding-agent-for-amazon-bedrock-agentcore/)｜[Agent 级成本可见性](https://aws.amazon.com/blogs/machine-learning/understanding-ai-agent-costs-agent-level-cost-visibility-with-amazon-bedrock-agentcore/)
- **Microsoft**：[Foundry Hosted Agents 概念](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/hosted-agents)｜[Keep tokens out of the hosted agent sandbox](https://learn.microsoft.com/en-us/azure/foundry/agents/how-to/keep-tokens-out-of-hosted-agent-sandbox)｜[Hosted agent token service reference](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/hosted-agent-token-service)｜[Microsoft Agent Framework releases](https://github.com/microsoft/agent-framework/releases.atom)｜[HarnessMinusMinus](https://www.microsoft.com/en-us/research/publication/harnessminusminus-a-technical-report-on-efficient-agent-harnesses/)
- **Google**：[Gemini Enterprise Agent Platform 发布记录](https://docs.cloud.google.com/gemini-enterprise-agent-platform/release-notes)｜[Configure CEL policies](https://docs.cloud.google.com/gemini/platform/govern/policies/configure-cel-policies)｜[About Agent Identity for GKE](https://docs.cloud.google.com/kubernetes-engine/security/about-agent-identity)｜[ADK Python releases](https://github.com/google/adk-python/releases.atom)
- **OpenAI / Anthropic**：[OpenAI Agents SDK Python releases](https://github.com/openai/openai-agents-python/releases.atom)｜[OpenAI Agents SDK JS releases](https://github.com/openai/openai-agents-js/releases.atom)｜[Meet Skydive](https://openai.com/index/meet-skydive/)｜[Claude Code CHANGELOG](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md)｜[Claude Platform release notes](https://platform.claude.com/docs/en/release-notes/overview)
- **OpenClaw**：[Releases](https://github.com/openclaw/openclaw/releases)｜[CHANGELOG 2026.12.18](https://raw.githubusercontent.com/openclaw/openclaw/main/CHANGELOG/2026.12.18.md)｜[CHANGELOG 2026.12.17](https://raw.githubusercontent.com/openclaw/openclaw/main/CHANGELOG/2026.12.17.md)｜[v2026.11.34](https://github.com/openclaw/openclaw/releases/tag/v2026.11.34)
- **MCP / 协议**：[MCP Registry releases](https://github.com/modelcontextprotocol/registry/releases.atom)｜[MCP Registry PR #2038](https://github.com/modelcontextprotocol/registry/pull/2038)｜[MCP Rust SDK releases](https://github.com/modelcontextprotocol/rust-sdk/releases.atom)｜[MCP Python SDK releases](https://github.com/modelcontextprotocol/python-sdk/releases.atom)｜[MCP 博客：Swift SDK Tier 1](https://blog.modelcontextprotocol.io/posts/swift-sdk-tier-1/)｜[IETF OAuth WG](https://datatracker.ietf.org/wg/oauth/documents/)｜[IETF WIMSE WG](https://datatracker.ietf.org/wg/wimse/documents/)
- **工具网关**：[Arcade release notes](https://releases.arcade.dev/preview/index.md)｜[Composio changelog](https://docs.composio.dev/reference/changelog)｜[Google Toolbox releases](https://github.com/googleapis/mcp-toolbox/releases.atom)｜[Databricks December release notes](https://docs.databricks.com/aws/en/release-notes/product/2026/december)
- **记忆**：[OpenViking releases](https://github.com/volcengine/OpenViking/releases.atom)｜[Graphiti v1.0.1](https://github.com/getzep/graphiti/releases/tag/v1.0.1)｜[Zep 博客：Graphiti 1.0](https://www.getzep.com/blog/graphiti-release-announcement/)｜[Cognee releases](https://github.com/topoteretes/cognee/releases.atom)
- **观测与评测**：[LangSmith ClickHouse 下线文档](https://docs.langchain.com/langsmith/self-host-smithdb-decommission-clickhouse.md)｜[LangSmith 自托管 changelog](https://docs.langchain.com/langsmith/self-hosted-changelog.md)｜[Langfuse releases](https://github.com/langfuse/langfuse/releases.atom)｜[Langfuse MCP Gateway](https://langfuse.com/docs/gateway/features/mcp-gateway)｜[OTel GenAI 语义约定](https://github.com/open-telemetry/semantic-conventions-genai)｜[Raven-1](https://www.langchain.com/blog/raven-1-evaluating-agent-trajectories)｜[Phoenix releases](https://github.com/Arize-ai/phoenix/releases.atom)｜[Opik releases](https://github.com/comet-ml/opik/releases.atom)｜[SigNoz releases](https://github.com/SigNoz/signoz/releases.atom)
- **身份标准组织**：[OpenID Foundation 新闻](https://openid.net/news/)｜[MCP 互操作活动征集](https://openid.net/call-for-participants-next-mcp-interop-event-with-gartner/)
- **Strands**：[harness-sdk releases](https://github.com/strands-agents/harness-sdk/releases.atom)
- **国内云**：[百炼产品动态](https://help.aliyun.com/zh/model-studio/product-overview/release-notes)｜[腾讯云公告 2632](https://cloud.tencent.com/announce/detail/2632)｜[腾讯云公告列表](https://cloud.tencent.com/announce)

---

## §15 覆盖与局限

### 15.1 运行情况

- 2026-12-24 06:26 CST 启动，四组一次并行派出，均未重派。A 组 11:42 CST 回报，C 组约 11:40、D 组约 11:45、B 组约 11:55 CST 回报。B 组在前 5 小时没有落盘分片，11:40 CST 主控发消息要求先落盘，之后补齐。
- 主控同步完成厂商新闻室扫描、AWS What's New 窗内条目筛选、HN Algolia 缺口切片补查、AWS agent cost 博客补读、四处关键原文复核与主线专题深挖。

### 15.2 分片之间的冲突与处理

| 事项 | 分支说法 | 处理 |
|---|---|---|
| Azure Updates RSS | A 组 3 个入口返回 HTML 壳、403 或超时；B 组 2 个入口返回 HTML 页；C 组取得 200 条 RSS | 以 C 组快照为准（`raw/C/azure-updates.xml`，最新 12-22 01:59 CST）。该入口本期取得，窗内 6 条无 agent 相关条目；12-22 02:00 之后的更新未覆盖 |
| Microsoft Learn 文档是否有窗内更新 | A 组按 `ms.date` 判断无窗内内容更新；B 组按 `updated_at` 与上期快照做内容比对，发现 Foundry 概念页 12-22 有两处增量 | 以 B 组为准：`ms.date` 没有变，但页面内容与 `updated_at` 在窗内变化 |
| AgentCore 文档 RSS 地址 | A、B 两组读到 `devguide/bedrock-agentcore-dg.rss`（194 条）；C 组的 3 个候选路径 404 | 以 A、B 组的地址为准 |
| OpenClaw 窗内 beta 数 | A 组摘要写 7 个 beta，版本表列出 6 个 | 按 npm `time` 复核为 6 个 beta，窗内共 12 个版本 |
| Graphiti 1.0 正式版时间 | 上期结转写 v1.0.0 于 12-17 05:49 CST | D 组三处入口核对：1.0.0 的版本号提交在 12-17 23:29 CST，随即被 1.0.1 取代，PyPI 无 1.0.0；公开可见的正式版为 v1.0.1（12-17 23:35 CST） |
| HN Algolia 时间区间 | 任务书给出的 Unix 区间比窗口晚 8 小时 | B、C、D 组自行更正；主控补查了缺失的 12-17 00:00 ~ 08:00 CST 切片 |
| AWS ML 博客的两篇文章时间 | Dogwood 策略博客：页面标注 2026-12-22T13:40:14-08:00，RSS `pubDate` 2026-12-22T21:40:14Z，即 12-23 05:40 CST；agent cost 可见性博客：RSS `pubDate` 2026-12-18T18:17:12Z，即 12-19 02:17 CST | 两处时间一致，均在窗内 |
| AWS AgentCore Gateway | A 组记为有动态（Web Search Tool 新增两个区域）；C 组记为无动态 | 该条目在 AgentCore Developer Guide RSS 中（12-17 03:00 CST），记为有动态，归入模块 4 的网关素材与模块 2 的状态表 |

### 15.3 局限

- **日级日期**：Google Cloud 发布记录（太平洋时间）与 Claude Platform 发布记录没有具体时刻。太平洋时间 12-16 的条目（Agent Identity for GKE 正式可用、单策略演练、Agent Gateway 0.1.3-preview）与 Claude Platform 12-16 的条目无法确定是否入窗，不计入本周。
- **预览或草案**：Google CEL 策略、Foundry credential rules、AWS agent cost、Arcade 1.14.0、Google PayGo 指标；IETF 的多份草案；MCP 的 Events 扩展（实验）。
- **机制未取得**：Daytona 与 Modal 窗内版本的变更内容；Nango managed 版本正文；Pipedream changelog；MCP Registry 治理规则正文；Langfuse guardrail 在 MCP 工具调用上失败时的返回形态；Claude Agent SDK Python 0.2.195 之后的变更说明；Cognee 的 COGX 格式规范；ATIF 规范原文；SmithDB 的存储组成。
- **厂商自述、未独立核实**：HarnessMinusMinus 的效果数字；Raven-1 的精度与成本；Trigger.dev 的确定性检查次数。
- **博客披露而非发布记录**：AWS Dogwood 策略的执行模型来自 AWS 博客，本周 AgentCore 发布说明页没有对应条目。
- **取证缺口**：Coze 与火山方舟连续三期未取得；Agent 365 / Message Center 需要登录；阿里云 AgentBay 的文档路径未找到；国内页面多为 JS 渲染，腾讯云与阿里云的正文只能经渲染后读取，本地快照为空壳。
- **未扫**：OpenID Foundation、FIDO、SPIFFE / SPIRE 官网；GitHub Trending；X 与其他社交信号；Google Cloud 博客；OpenAI Cookbook 仓库。
- **WebSearch**：可以调用，但对本窗口日期的返回质量弱，名单外发现对聚合页与搜索幻觉线索做了排除（A 组排除一条不存在的仓库，B 组排除一条标题与 README 不符的线索）。
- 第 20 期、第 25 期缺号未补做；阿里云百炼 Sandbox 更名 Harness Agent（11-23）落在未刊窗口，本期作为背景首次记入。

### 15.4 下期结转

- OpenClaw 2026.12.21-beta 的 OpenClaw ID v2 与远程工作何时转正；`defaults.allowAlways` 与「参与者 × 会话」授权的默认值是否变化。
- OpenAI Agents SDK 的 1.0 正式版与 alpha 线；A2A executor 的鉴权与审批文档。
- Google CEL 策略从预览到正式可用；是否扩展到多工具、身份维度与非参数维度。
- MCP Registry 的自动执行开关何时打开；治理规则正文；SEP-3602、SEP-3609、SEP-3635 的合并状态。
- AWS：AgentCore Policy、Registry、Greenlight 的新披露；Starter Toolkit 的迁移；CODA 的使用反馈；AgentCore CLI 1.8.0 的变更说明。
- Microsoft：Agent 365 与 Azure Updates 在 12-22 之后的条目；Entra Agent Identity 文档；Foundry credential rules 的正式可用时间。
- Anthropic：TLS 1.3 的强制日期；Claude Agent SDK Python changelog 是否补齐；限定沙箱的后续阶段。
- 自托管观测栈：LangSmith ClickHouse 下线的实际迁移反馈；OTel GenAI 语义约定的下一个 Release；Langfuse 会话级评测何时转正；ATIF 是否成为跨厂商的轨迹格式。
- 记忆层：OpenViking `storage.meta_store` 旧配置是否移除；Context API 更名后的 SDK 命名；Graphiti 1.0.x 的修复节奏；Mem0、Letta、AgentOps、Guardrails AI 四个低维护对象是否仍无版本。
- 国内云：火山方舟 202612 段与 Coze 更新日志的浏览器补证；腾讯云 ADP 2027-01-22 模型切换前的公告；阿里云 AgentBay 的文档路径。
- 落在窗外、下期需要核的版本：Strands python 1.71.0 与 npm 1.30.0（12-24 凌晨）；E2B 2.68.1（12-24 03:30 CST）；Phoenix 23.3.0（12-24 05:46 CST）；Opik 2.5.16 系列；Modal 1.7.2 正式版；Daytona 2.19.0。
