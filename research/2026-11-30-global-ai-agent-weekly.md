# 全球 AI Agent 研究周报 · 第 26 期 研究母稿（2026-11-23 ～ 2026-11-29）

- 运行日：2026-11-30（Asia/Shanghai）｜期号：第 26 期（上期第 25 期，窗口 2026-11-16 ~ 11-22）
- 冻结窗口：**2026-11-23 00:00 ~ 2026-11-29 24:00 CST**（= 2026-11-22T16:00Z ~ 2026-11-29T16:00Z）
- 读者透镜：开发者（主，R1）+ 架构负责人（次，R2）
- 证据级：A 可核原始事实 / B 具名披露或预印本 / C 有限独立佐证 / D 欠证。窗外信息标「背景，非本周」。
- 工具实况（本期复核）：GitHub REST API 403（改用 releases.atom / commits.atom / raw / HTML）；npm registry、PyPI、官方 docs 可直连；DuckDuckGo HTML 不稳定（A/B 组遇 202 拦截，C 组重派后仅作辅助），名单外发现主要由 HN Algolia、GitHub trending、GitHub 搜索 HTML 产出；无浏览器连接器。

## 一、信息面摘要

- **对象类型**：编码 Agent / CLI / IDE；开源框架与 Gateway；浏览器 / Computer Use / 通用自主；企业 Agent；MCP 协议 / Registry / SDK；评测与安全研究；sandbox / permission / audit / memory。
- **一手入口**：GitHub `releases.atom` / `commits/main.atom` / release tag 正文 / raw CHANGELOG；npm registry（dist-tags + time）；PyPI JSON；官方 docs（code.claude.com、docs.openclaw.ai、learn.chatgpt.com、docs.devin.ai、developers.google.com/workspace）；厂商博客（claude.com、workspaceupdates.googleblog.com、aws.amazon.com/blogs/security、eng.snap.com、microsoft.com/security、safeguards.anthropic.com）；MCP SEP 目录与提交；arXiv。
- **信号类型**：release 与版本节奏、默认值 / 破坏性变更、协议扩展与 GA 状态、身份与授权模型、供应链与 SSRF 安全、评测方法与提交包、skill 分发与执行边界。

## 二、主线专题：MCP 服务端成了半个 Agent——发技能、跑长任务、要审批

### 2.1 结论：服务端从「被调用的工具端点」变成「有主动性的对端」

本周 MCP 生态的实质变化不在协议版本（核心规范仍是 2026-07-28，SEP 最大编号仍 3415，窗内无新 SEP），而在**服务端能做什么**。四条窗内一手事实拼出同一个方向：

1. **服务端可以发技能**。Anthropic 11-24 宣布 **Skills over MCP 进入 public beta**：MCP server 可在 tools 之外发布 skills，Claude 只在需要时加载；skill 随 server 更新，用户无需单独安装；Claude 与 Claude Code 对 Pro/Max/Ultra 默认开启，Team 需管理员启用，Enterprise 即将支持。官方把这件事描述为「Claude 可以像对待另一个 agent 一样对待 server：向它学习、向它委派、与它交换输入与文件」。[A｜claude.com 2026-11-24]
2. **服务端可以跑长任务**。**Tasks 转 GA**：工具调用不再必须当场返回；server 可在后台跑耗时操作、甚至完整 agent loop，Claude 继续工作、就绪后取结果。[A｜同上]
3. **服务端可以在调用中途向人要批准**。**Elicitation 转 GA**：server 可暂停，用表单或链接向用户要输入（花钱、删数据前的签核），拿到后从断点继续。[A｜同上]
4. **服务端可以收发文件**。**File Uploads 即将推出**：PDF、表格、图片直接传给 server，不经过上下文窗口。[A｜同上]

同期规模口径（厂商自报，B）：MCP **月 SDK 下载 7 亿+**，Claude 侧 **10,000+ 连接器**；多 server 场景下工具定义按需加载可把上下文占用削减 **85%+**。MCP 由 **Agentic AI Foundation** 托管，上述能力属开放规范及其扩展。[B｜同上]

一句话：**MCP 的 RPC 语义正在从「函数调用」扩成「任务委派 + 人在环 + 能力包分发」；server 不再只是被调用，它会带说明书、会接长活、会停下来问人。** 这直接改变了客户端的职责：它必须会按需装载 skill、管理 task 生命周期、渲染 elicitation、旁路传输文件——从「执行器」变成「调度器 + 审批台」。

### 2.2 四条能力面各自的机制

| 能力 | 服务端做什么 | 客户端要做什么 | 窗内落地 | 新的失败 / 攻击面 |
|---|---|---|---|---|
| **Skills over MCP**（public beta） | 在 tools 之外发布 skill；skill 可含最佳实践、分步流程、账户/组织专属 playbook；随 server 版本更新 | 只在任务匹配时加载 skill；处理多 server 同名（Claude Code 用 `server:skill` 命名空间）；把 skill 当不可信指令审查 | Anthropic 11-24 公告；Claude Code v2.1.332（11-25） | skill 是可执行指令包：内联 shell 命令在装载期就可能执行 |
| **Tasks**（GA） | 后台执行耗时操作甚至完整 agent loop；就绪后交付结果 | 提交、继续工作、轮询/接收结果；处理失败与重试 | Anthropic 11-24 公告（Claude / Claude Code） | 长任务跨会话/重启的状态与幂等；「完成」的判定 |
| **Elicitation**（GA） | 调用中途暂停，用表单或链接向用户要输入，再从中断处继续 | 渲染审批 UI、回传输入、与宿主本地确认去重 | Anthropic 11-24；Google Workspace 11-24 用 form elicitation 做服务端 HITL | 审批语义与宿主策略冲突；重复弹窗；用户无法查看/撤销已保存审批 |
| **File Uploads**（将出） | 接收 PDF/表格/图片 | 以扩展通道传二进制，不进上下文 | Anthropic 11-24 公告 | 文件内容不过模型上下文，扫描/脱敏责任落在谁 |

机制要点：

- **Skills 是「渐进披露」搬进服务端**。tool name/description 只能说明「能做什么」，说不清「该怎么用」；skill 把长流程指引从 tool description 里拆出来，按需注入上下文，因此既保留长指引又不常驻吃 token。分发单元是 server 版本，工具与说明书天然同版本，不会漂移。[A｜Anthropic 文章；机制为对原文的转述]
- **Tasks 把同步调用改成「提交—后台—取回」**。这是把 agent loop 的一部分下沉到 server；client 不再阻塞，但必须承担任务状态机（排队/运行/完成/失败/取消）与结果归属。[A]
- **Elicitation 把 HITL 做成协议原语**，而不是每个 server 自己实现一套表单。Google Workspace 是本周最完整的生产实现（见 2.4）。[A]

### 2.3 客户端侧：Claude Code 2.1.332 与 Codex 0.172.0 的分工

**Claude Code v2.1.332（Atom 2026-11-25T01:32Z = 11-25 09:32 CST）** 是服务端 skill 的客户端落地：

- MCP server 提供的 skills 进入 `/` 菜单，显示为 **`server:skill`**；本地 skill 保持原名。命名空间解决多 server 同名冲突。[A｜CHANGELOG]
- 新增 **`PreSkillShellCommand` hook 事件**：可在 skill 或命令**加载时**拒绝其内联 shell 命令。旧版（2.1.331 及更早）配置里出现这个 hook 名会在启动时弹窗，属前向兼容保护。[A｜CHANGELOG]
- 同版修了 hook 输出无上限导致的冻结/内存暴涨；hook 阻塞或失败时超大日志**超过约 50,000 字符会被截短**；Read/@ 提及/压缩遇到无人写入的命名管道（如被锁的 secrets manager 挂载的 `.env`）改为 **20 秒后失败**，不再挂死；新增 OpenTelemetry `assistant_response` 事件（仅在开启响应日志时）。[A｜CHANGELOG]

这组改动的意义不在「多了一个 hook」，而在**检查点前移**：`PreToolUse` 只在工具调用时检查，而 skill 里的 `!cmd` 在**装载阶段**就可能执行；`PreSkillShellCommand` 填的是这段空窗。skill 因此被官方当成需要策略拦截的执行面，而不是纯文本上下文。[判断，基于 CHANGELOG 与 skill 语义]

**Codex 0.172.0（npm 2026-11-24T00:09Z）** 走的是另一条路——把 MCP 的连接与审批做得更细：

- 带缓存工具列表的 optional stdio MCP server **默认改为「首次工具调用时才启动」**（#62366）：会话启动不再拉起子进程/握手，代价是首次调用多一次冷启动。[A｜release 正文]
- `config.toml` 可为**单个 connected app 工具**指定 approval reviewer（#62360）：同一 MCP/连接器内可以「读工具自动、写工具要人审」。[A]
- **Code Mode 的所有 host 连接改用 gRPC**，`code_mode_host_grpc` 开关被弃用（#62476）；`codex exec resume` 恢复保存的 sandbox 权限、工作目录与 workspace roots（#62194）；跨 OS 远程会话保留路径语义（#62375–62377）。[A]

两家的共同点：**客户端正在为「server 有状态、有长任务、有能力包」重做生命周期管理**——Claude Code 管 skill 装载与命名空间，Codex 管 server 懒启动与工具级审批，OpenCode 则直接接 MCP Events 做事件驱动（见 §三）。[综合判断]

### 2.4 接入层收紧：Google Workspace、AWS EMA、Snap Gateway

服务端能力扩张的同时，企业把「谁能接进来、以谁的身份接」收到接入层。

**Google Workspace（11-24）是本期最强的强制令。** Workspace MCP servers 与官方 CLI `gwscli` 转 GA，覆盖 Gmail、Drive、Docs、Sheets、Slides、Calendar、Chat、Tasks（Keep 即将）；**AI agents 或类似访问工具必须使用 Workspace MCP servers 或 CLI 访问 Workspace 数据，不得直接调用 REST API；技术强制从 2027-02-01 开始**。[A｜workspaceupdates 2026-11-24]

其机制有三层：

1. **身份**：OAuth 客户端必须勾选 **「Use this client for an AI-powered agent」**（`is_agentic`）；否则请求返回泛化的 invalid token 错误。外部 Agent 必须在 OAuth 中标识自己，管理员可在 Admin console 的 Security > API Controls 像管传统 App 一样管理 Agent。[A｜developers.google.com/workspace/guides/configure-mcp-servers]
2. **审批**：Workspace MCP servers 用**服务端驱动的 HITL**，通过 MCP **form elicitation** 在发邮件、改共享日历、更新/删除文件、读共享数据前请求用户批准。主端点 `/mcp/v1` 暴露全部工具与完整结果；不支持 elicitation 的宿主用降级端点 `/mcp/v1self`，只暴露默认策略下无需 elicitation 的工具。已保存的工具审批 **90 天后过期**；已知问题包括部分审批提示仅英文、用户不能自行查看/撤销已保存审批、UI attribution badge 有时显示用户而非 Agent（**admin audit logs 始终正确**）。[A｜guides/mcp-elicitation + configure-mcp-servers]
3. **安全与审计**：项目级安全设置同样适用于 `gwscli`；可用 **Model Armor floor settings** 对 MCP 工具调用与响应做 `INSPECT_AND_BLOCK`（`GOOGLE_MCP_SERVER`）；既有 DLP 规则自动适用；审计日志记录 Agent 动作与用户确认；新的 Workspace AI Tools Addendum 禁止长期存储派生数据与抓取 Workspace API。[A｜guides/configure-mcp-security + 11-24 公告]

配额与计费是第四个杠杆：Standard tier 免费、有公开配额；Scaled tier 面向高配额项目，**2027-04-01 起对超出每日免费额度的 API/MCP 用量收费**；不选择可能被限流到公开配额。Google 称 **99%+ 活跃开发者仍在 Standard tier**、不增加成本。[A｜11-24 公告]

`gwscli` 本身也值得单独记：官方定位是连接 **Claude Code、Codex、Antigravity** 的终端客户端，内置**打包的 agent skills**、运行时动态命令发现、scoped sign-in，敏感动作的 HITL 走 stderr/stdin；文档明写**命令接口与输出 schema 可能不向后兼容**，不要依赖固定签名写静态脚本。[A｜guides/workspace-cli]

**AWS（11-25）把授权决策收回企业 IdP。** AWS Sign-In 支持 **Enterprise-Managed Authorization（EMA）**，基于 **Identity Assertion JWT Authorization Grant（ID-JAG）**：员工用企业 IdP（文中以 Okta 为例）登录 AI 应用，只建立「在 Claude 中的身份」；AI 应用访问 AWS MCP Server 时，IdP 评估策略并签发 ID-JAG，AWS Sign-In 用该断言换短期 AWS 凭证，再按 IAM 策略鉴权。结果是**授权决策点在 IdP，执行点在 IAM**，Agent 不持有长期 secret。文中明确 EMA 是 MCP 的一个扩展。[A｜aws.amazon.com/blogs/security 2026-11-25]

**Snap（11-23）给出网关侧的双重校验。** 其 MCP Gateway 前置 60+ MCP、1,100+ 工具；截至 2026-10-11 当周，人与 Casper 约 **160 万次工具调用**，另有服务账号的自动化工作负载数百万次/周。规则是：**Agent 代表某人行动时，对受限工具的调用必须同时通过该人与该 Agent 的授权**。机制上，每个 Agent 有独立机器身份（注册为 service account），默认只读；给 Agent 授予破坏性工具需 **Agent 所属团队 + 工具 owner 双方批准**；**Agent Attestation Token（AAT）** 携带原始请求者与执行调用的 Agent，只有少数受信服务（如 Casper）能签发「代表他人」的 token，且先校验请求者（如 Slack 消息签名 + 发件人查询）；第三方 OAuth token 放 Security 所有的 Auth Translation Service（ATS），不放网关或 MCP server。原文给的理由很直接：prompt injection 未解决，Agent 读到的一段文本可影响下一次工具调用，所以 Agent **不直接继承**人的全部读权限。[A｜eng.snap.com/mcp-gateway]

三件事合起来：**Google 用「唯一入口 + agent 身份 + 服务端审批」把 Workspace 变成 MCP 的强制接入层；AWS 把跨域授权收回 IdP；Snap 用网关同时校验人与 Agent。** MCP 不再只是「连得上」，而是「从哪个门进、以谁的身份、由谁批准」。[综合判断]

### 2.5 代价：skill 是可执行指令包，接入层是新的攻击面

服务端能力扩张带来的第一类风险是**内容即指令**。skill 可以包含分步流程、playbook，也可以包含内联 shell 命令；Claude Code 用 `PreSkillShellCommand` 在装载期拦截，恰好说明这个面已经存在。社区同周出现两类治理工具（C 级线索）：**Lockward**（skill 与 MCP server 的 lockfile，11-26）与 **Preflight CLI**（扫描 agent skill 的本地安全扫描器，11-28），说明「skill 供应链」正在从概念变成需求。[C｜HN 线索，未读产品文档]

第二类是**客户端出站请求**。MCP Inspector 2.17.0 / 1.0.7（11-27，GHSA-v2gx-m79c-pvxj）修掉一个 SSRF 绕过：旧防护按 IPv6 地址的**写法**匹配而不是解析后按值匹配，`::ffff:0:0/96`、`64:ff9b::/96`、`64:ff9b:1::/48` 等内嵌 IPv4 的地址可绕过；在启用 NAT64/DNS64 的宿主机上，恶意 server 可把授权服务器地址写成 `http://[64:ff9b::a9fe:a9fe]`，经 Inspector 的 web 后端或 CLI 代理访问到 `169.254.169.254` 云元数据。修复是解析成 8 个 16-bit 组后按值比较，并对三类前缀回查低 32 位。[A｜Inspector release 正文]

Registry 侧同周从 v1.8.16（11-23）连发到 v1.8.21（11-27）：限制发布/编辑时的不同包归属检查数量、校验通用 OIDC 额外 claim 的类型后再匹配、限制 server record 与嵌套字符串大小，并把同样的发布大小限制应用到两个 API 版本的 `/validate`。[A｜Registry release 正文]

第三类是**同一套架构被攻击方使用**。微软 11-25 公开点名开源 AI 渗透框架 **ARTEX**：Go 后端协调多个 LLM agent，planner 维护知识图谱并发出 **intents**，worker 用真实 shell 与攻击工具执行，reporter 写复现步骤。它支持任意 LLM 与模型池故障转移，因此活动不受单一供应商安全控制约束；自 2026 年 7 月发布以来，被 Storm-0940、Storm-3358、Onyx Sleet、Pearl Sleet、Crystal Typhoon、Salt Typhoon 等用于侦察、凭据攻击与 Web 利用；10 月原作者删源后 fork 继续扩散，11 月微步在线认领并商业化「ARTEX Pro」。[A｜Microsoft Security Blog 2026-11-25]

ARTEX 与本周 MCP Skills 的镜像关系值得写进主线：**planner/worker/知识图谱 + 技能包**这套抽象，在防守方叫「多 agent 编排」，在攻击方就是「自动化杀伤链」；「skill」正在成为攻防共用的分发单元。[判断]

### 2.6 机制对照与主线局限

**三只新的时钟**（与上期「会话/授权/工具」三只时钟衔接，但本周换了层）：

| 对象 | 更新频率 | 本周变化 | 后果 |
|---|---|---|---|
| 服务端能力（skill/task/elicitation） | 随 server 版本，可能每周 | skill 随 server 更新、无需用户安装；Tasks 可跑完整 agent loop | 客户端无法再用「装了什么」判断能力面；必须看 server 版本与扩展协商 |
| 企业准入（OAuth/IdP/网关） | 按管理员策略，天/周级 | Google 强制 MCP/CLI（2027-02-01）；AWS EMA；Snap 双重校验 | Agent 的身份与人的身份被拆开；撤销要同时作用在两层 |
| 执行证据（审计/审批记录） | 每次调用 | Google 审计记录动作与确认；Snap 记录调用/授权/拒绝；Claude Code 加 OTel `assistant_response` | 「谁批准了这次动作」可追溯，但跨系统归因仍需对齐 ID |

**局限**：

- Anthropic 的 7 亿月下载、1 万连接器为厂商自报，无第三方审计（B）。
- Skills over MCP 仍是 public beta；Enterprise 尚未支持；skill 的加载/缓存/冲突解决在开放规范中的细节本次未逐条读取（只读了 Anthropic 文章与 Claude Code CHANGELOG）。
- Google Workspace 的强制日期在 2027-02-01，属**未来条款**；本周能确认的是公告与文档，不是执行效果。
- AWS EMA 的采用规模未披露；Snap 的 160 万次/周是单周单公司口径，不能外推。
- ARTEX 的架构与归因来自微软单方博客；未取得 ThreatBook 侧原文。
- 上期主线（授权退回每次动作）与本期的关系是「换层」：上期问「什么时候批准」，本期问「服务端能做什么、谁有资格接进来」。两者不重复，但相邻，读者稿需用一句话交代承接关系。

## 三、编码 Agent / CLI：skill 开始随服务端走，浏览器控制同周三发

**模块结论：本周编码 CLI 的竞争点从「能不能改代码」转到「能不能接住服务端发来的能力包，并替你走完需要登录的网页流程」。** 真正有机制级交付的是 Claude Code、Codex、OpenCode、Devin Desktop 四家；Gemini CLI 在补 A2A 认证，Cline 在维护目录与接口，Cursor / Roo Code / Aider 继续静默。

### 3.1 Claude Code：2.1.331 扩部署面，2.1.332 接 skill 分发

- **v2.1.331（Atom 2026-11-23T21:34Z = 11-24 05:34 CST）**：把 **Code Mode 铺到四类企业云**——Amazon Bedrock、Google Cloud 的 Agent Platform、Microsoft Foundry、AWS 上的 Claude Platform；新增 `oidc.groups_jsonpath`（Claude apps gateway 从对象数组条目按 JSONPath RFC 9535 子集读组）、`CLAUDE_CODE_DISABLE_RESPONSE_COMPRESSION`、插件清单 `optionalDependencies`；`claude_code.llm_request` span 增加 `gen_ai.usage.*`（含 prompt cache token）、`gen_ai.response.model`、`gen_ai.operation.name`。[A｜CHANGELOG]
- **v2.1.332（11-25 09:32 CST）**：MCP server 提供的 skills 进入 `/` 菜单（`server:skill`）；新增 `PreSkillShellCommand` 装载期 hook；修 hook 输出无上限导致的冻结/内存暴涨、超大 hook 日志截短（约 50,000 字符）、命名管道读取 20 秒失败；新增 OTel `assistant_response` 事件。[A｜CHANGELOG]
- **机制**：Code Mode 是「模型写 JavaScript 调工具」的脚本化执行面（背景，非本周首发）；本周的新事是它进入四类企业云，以及 skill 分发在客户端落地。`PreSkillShellCommand` 把检查点从「工具调用时」前移到「skill/命令装载时」，因为 skill 里的 `!cmd` 可能在装载阶段就执行。[A｜CHANGELOG + code.claude.com/docs/en/code-mode]
- **背景（上期，非本周）**：2.1.329 起 Code Mode 中 `PreToolUse` hook 报错不再拒绝调用，守卫型 hook 需显式写 `"onFailure": "block"`；本周的 `PreSkillShellCommand` 是同一方向的检查点前移。
- **影响**：对企业用户，Code Mode 上 Bedrock/Agent Platform/Foundry 意味着脚本化批量工具调用不再被挤在直连 API 路径；`gen_ai.usage.*` 含缓存 token，成本归因可做到请求级。对 skill/MCP 作者，`server:skill` 是硬命名空间；对平台方，旧版遇到未知 hook 名会弹窗，灰度升级需注意。[判断]

### 3.2 OpenAI Codex：MCP 懒启动 + 工具级审批 + Code Mode 传输收敛

- **0.172.0（npm 2026-11-24T00:09Z）**：thread 链接可直接打开已保存会话与嵌套 agent（#62332）；`Tab` 补全 slash 命令参数；optional stdio MCP server（已有 cached tool list）默认**首次工具调用才启动**（#62366）；`config.toml` 可为单个 connected app 工具指定 approval reviewer（#62360）；app-server 客户端 setup/sign-in 可选 **Amazon Bedrock Runtime**（#62222）；**Code Mode 所有 host 连接改 gRPC**，`code_mode_host_grpc` 弃用（#62476）；`codex exec resume` 恢复 sandbox 权限/工作目录/workspace roots（#62194）；跨 OS 远程会话保留路径（#62375–62377）。[A｜release 正文]
- **机制**：懒启动把「多装几个 MCP server」的启动成本降下来，代价是首次调用冷启动；per-tool reviewer 把审批从 server 级细化到工具级，使「读自动、写人审」可用；Code Mode 的 host 通道收敛为单一 RPC 面，解释了同版对跨 OS 远程路径保真的修复需求。[A/判断]
- **影响**：对平台/企业，Bedrock Runtime + 跨 OS 远程路径是「远端执行、本地审阅」的前置；对 MCP 作者，有状态初始化的 server 要自查懒启动兼容性。[判断]

### 3.3 OpenCode：浏览器 + Automations + MCP Events，编码 CLI 变成常驻调度器

- **v2.4.0（11-23 17:22 CST）、v2.4.1（11-23 23:58）、v2.4.2（11-26 09:00）**；v2.4.3（11-30 03:38 CST）在窗外，不计入。[A｜release 正文]
- **内建桌面浏览器**（#63002、#65073）：可从 Chrome/Edge/Firefox/Safari 导入登录态与浏览历史，可从 Chromium 系或商店装扩展；全部装在一个持久化 profile 里；聊天链接在浏览器面板「已登录」打开，标签页跨重启保留，**agent 可读并驱动同一批页面**；权限规则 deny browser 即拒绝该 agent 的全部浏览器调用。[A]
- **Automations**（#65296、#65186）：定时器、cron 或**连接的 MCP server 推送事件**触发 prompt / Code Mode 脚本 / 固定 shell 命令；`/automation` 管理；shell 动作**创建时审批一次**，运行期只记 exit code 与输出；`"automations": false` 可关。[A]
- **MCP Events beta**：跟随 MCP Events 做推送投递，带参数校验、心跳与自动重连；事件大到放不进 prompt 时**跳过该事件但 automation 继续运行**（#65271、#65673）。[A]
- 其它：`generate_video` 后台渲染、服务重启后存活；TUI 新设计默认开；**按版本声明的插件自动更新**（`@latest`/区间/分支/`semver:`，启动 + 每 24 小时检查，新版失败旧版继续跑）；MCP 协议先试最新、失败回退 legacy；GitHub Copilot 不再读 `GITHUB_TOKEN`（改 `COPILOT_GITHUB_TOKEN` 或 OAuth）；2.4.2 把「总是允许 web fetch」**收窄到单站点**（#66000）。[A]
- **影响**：编码 agent 的能力边界从「跑命令/改文件」扩到「以你的身份操作网页」；凭证、cookie、扩展都进入 agent 可触达范围，`deny browser` 是唯一一键闸门。Automations + MCP 事件把 OpenCode 从交互式 CLI 变成常驻调度器，shell 审批放在创建期、运行期无人值守——与 Claude Code 的「无人可问时拒绝」是两条路线。[判断]

### 3.4 浏览器控制同周三发，保守度不同

| 产品 | 日期 | 浏览器能力 | 保守度 |
|---|---|---|---|
| OpenCode 2.4.0 | 11-23 | 持久化桌面浏览器，导入真实登录态，agent 可驱动同一批页面 | 最高（复用用户 profile，权限规则可一键 deny） |
| Devin Desktop（原 Windsurf）v3.15.14 | 11-25 | Browser 标签页：打开网页/本地 dev server/Devin Cloud 端口，持久 cookie，元素/区域选择进 chat，agent 可控制 | 高（会话内并列视图） |
| Replit Agent | 11-27 | Agent Browser：导航并操作网站，用于构建前调研、找产品、抽数据 | 中（用途限定在调研/取数，机制未披露） |

三家的共同方向是「agent 替你走完需要登录的网页流程」；差别在是否复用用户真实登录态、以及浏览器动作是否走既有权限系统。[A｜各自 release/changelog；机制未披露处已标注]

### 3.5 其余编码 CLI

- **Gemini CLI**：v0.71.0（11-24 09:16 CST）、v0.71.1（11-24 11:50）、v0.72.0-preview.0（11-24 08:34）。实质条目是 `fix(a2a-server): enforce bearer token authentication and request input validation`（#30420；v0.71.1 cherry-pick #30429）——A2A server 此前可能无 token 即可调用，本周收紧为强制 bearer token + 入参校验；`resume` 改为恢复**最近活跃**会话而非最近创建（#30389）。token 的配置来源**机制未取得**（release note 仅标题级）。[A｜release 正文]
- **Cline**：v4.1.28 / SDK v0.2.2 / Desktop v0.0.51（均 11-26）。模型目录刷新：OpenAI provider 不再列出 `gpt-4o`、`gpt-4.1`、`gpt-5`、`gpt-5-mini`、`gpt-5.1`、`gpt-5.3-codex`、`o3`、`o3-pro` 等上游 deprecated id；新增 Concentrate、Prima Labs 两个 provider；SDK 0.2.2 在 patch 内做接口收缩（`writeGlobalSettings` 等三个函数不再接受 options 参数、移除部分 telemetry 导出）。[A｜release 正文]
- **静默（已核验，非未取得）**：Cursor changelog 最新 **2026-11-06**；Roo Code 最新 **2026-05-15**；Aider 最新 **2026-02-12**；SWE-bench 最新 release **2026-08-18**、站点无 11 月更新。[A｜各自入口日期穷举]

## 四、开源框架与 Gateway：OpenClaw 把研究、记忆、人机接管收进默认发行版

**模块结论：本周开源侧的主事件是 OpenClaw 2026.11.10——单版 7,671 PR，把 Deep Research（默认开）、Knowledge 记忆插件（opt-in）、Browser handoff（默认可用）三件原本靠外挂的事收进发行版；其余框架多为补丁周，真正会打到人的是 OpenAI Agents SDK 的 Docker 收紧与 LangChain partner 包砍 Python 3.10。**

### 4.1 OpenClaw（必覆盖，终态）

窗内 **11 个 npm 版本**，stable 线从 2026.11.7 走到 2026.11.12，另有 12.1 预发布线两个 beta。终态：**`latest` = 2026.11.12；`beta` = 2026.12.1-beta.2；`extended-stable` = 2026.10.34**（registry `modified` 2026-11-29T05:42:02Z）。[A｜npm registry + releases.atom]

| 版本 | CST | 定位 | 规模 / 关键内容 |
|---|---|---|---|
| 2026.11.7 | 11-23 09:21 | stable patch | 533 PR / 175 commits / 214 contributors；构建期文件移出 npm 包、setup 误报 Unknown model 修复、OpenCode 浏览器登录 |
| 2026.11.8 | 11-24 18:14 | stable patch | 210 PR / 104 commits / 86 contributors；K8s init container 失败即中止、阻止不可信 workspace `.env` 改道 Azure OpenAI |
| 2026.11.9 | 11-25 08:33 | stable patch | 10 PR / 3 commits；fork 会话 prompt cache 复用、headed Chrome 截图超时修复 |
| **2026.11.10** | **11-25 13:07** | **stable feature** | **7,671 PR / 633 commits / 349 contributors**；Deep Research 默认开、Knowledge 记忆插件 opt-in、Browser handoff 开箱可用、状态升级 copy→shadow→原子换入 |
| 2026.11.11 | 11-28 12:05 | stable patch | 100 PR / 34 commits；Doctor FTS 迁移修复、Gemini 2.5 于 12-01 重路由的 doctor 告警 |
| 2026.11.12 | 11-29 13:42 | stable patch（终态 latest） | 并发消息处理、Codex worker 跨轮复用、Matrix/WhatsApp 恢复、GPT-6.1 Terra 走 native OpenAI 路由 |
| 2026.12.1-beta.1/2 | 11-28 / 11-29 | beta | prepared releases + resident launcher、压缩在 85% 触发、Cloudflare Access JWT；**beta.2 起 baseline setup 不再写 workspace 起始文件、不初始化 Git** |

（另有 2026.11.10-beta.2 / beta.3 两个预发布，分别于 11-23 19:39 / 11-24 11:05 CST 发布；上表只列 stable 与 12.1 预发布线。）

- **11.10 的三件默认值事**：Deep Research **默认开启**（portable engine 用现有模型与 web 工具，多源取证、冲突并排、缺口标注，报告保存 7 天，符合条件任务跨 Gateway 重启续跑）；Knowledge 记忆插件 **opt-in**（`plugins.slots.memory` 设为 `"knowledge"`，热加载不重启，数据落本地 Markdown vault）；Browser handoff **默认可用**（Control UI 对 Gateway 托管标签页 Take control / Release control，5 分钟无输入自动交还）。[A｜docs.openclaw.ai/releases/2026.11.10.md]
- **机制**：状态升级改为 copy → 私有 shadow 内 migrate → 校验 integrity/行数 → 原子 swap，旧代保留兜底——这是 11.10 能承接 7,671 PR 而不炸库的关键；Deep Research 是 portable engine 复用现有模型/工具；Knowledge 用 plugin slot 替换记忆后端实现并热加载；Browser handoff 是会话内控制权接管/交还，不销毁会话。[A]
- **迁移点**：从 11.10 升级且配置里仍留 `skills.workshop` 时，chat 内 `/update` 会 `INVALID_CONFIG`，需 `openclaw doctor --fix` 后重试；12.1-beta.2 的 baseline setup 行为变化会影响把 OpenClaw 塞进 CI/镜像构建的脚本。[A/B]
- **影响**：OpenClaw 把「研究 + 记忆 + 人机接管」做成 runtime 默认能力，竞争面从「能调工具」推到「能自己查证、记事、卡住时把人拉进来」；三种默认值分得很清楚（Deep Research 开、Knowledge 关、handoff 可用），升级评审要逐项确认。[判断]

### 4.2 Hermes：v0.23.5 是 rollup 稳定点，明细推迟到 v0.24.0

- **v0.23.5**：release 正文标 Release Date **2026-11-27**（Atom 11-28T03:20Z = 11-28 11:20 CST）；规模为 **1,262 个非 merge commit、1,146 个改动文件、+57,989/−5,346、338 个已合并 PR、92 个已关闭 issue**。[A]
- 官方明确是 **rollup tag**：给 CLI/安装器、Microsoft Store、Docker 与 Hermes Cloud 的稳定发布，**完整策展说明随 v0.24.0 才发**。正文点名但有意不展开的改动：CLI/TUI 支持 **OSC 7577 program resume 协议**；空闲 gateway 会话在所有路由上后台压缩；`read_file` 支持负 offset 从尾部读；Solstice provider 迁到**无状态 Interactions API**；插件 API 新增 turn origin、session 创建、cron 调度、gateway silence helpers。[A]
- 发布工程状态：canary 三连发；`rc.1-v0.23.6` 于 11-28T08:31Z 打出、同日 10:00Z 被标记 `abandoned-rc.1-v0.23.6`；rc.2 到 11-29T20:37Z（CST 11-30 04:37）才出现，已在窗外。[A]
- **影响**：本周信号不是「发了什么功能」，而是「338 PR 被打成 rollup、明细延后一个大版本」；使用者把 v0.23.5 当可安装稳定点即可，机制解读等 v0.24.0。[判断]

### 4.3 OpenAI Agents SDK：跨 worker 恢复与 Docker 沙箱收紧

- **v1.0.0-alpha.2（11-24 04:11 CST）**：仅经 GitHub Releases 分发预编译 wheel（包名 `openai_agents` 1.0.0a2，四平台，CPython 3.10–3.14，安装要求 `--only-binary=:all:` 且 URL 带 `#sha256=`）；Highlights 是**跨 worker 恢复会话与待批审批**（Responses 或 Codex 两条路）、可配置工具执行 hook 并过滤 function tools、可选 Runner 文本脱敏与细粒度操作追踪。[A]
- **升级硬约束**：alpha.2 能读 alpha.1 的 RunState schema 1.22，但**总是写 1.24**（即使关闭脱敏），alpha.1 读不了新快照；受保护 checkpoint 用 version 2。恢复 API 为 `ResumableSession.resume(store, session_id)` → `session.load_state(agent)` → `CodexProvider` 接住待批原生审批 → `Runner.run(...)`；store 需支持原子条件写（官方给 `RedisSessionStore`）。原生 Codex 恢复只支持「一个本地环境里的一个待批 `exec_command` 或 `apply_patch`」，且要求同一 workspace 路径与权限。[A]
- **v0.26.0（11-24 11:22 CST）**：Docker 沙箱**在创建与恢复时拒绝 `InContainerMountStrategy`（含只读挂载）**，拒绝复用特权或加 capability 的容器，并要求 host 可 inspect；部分 Docker 会话需重建（丢旧 session 与 RunState，工作区文件从快照恢复）；实验性 `codex_tool` 中模型给出的本地图片路径**不再自动授权**，需具名引用与应用层批准。[A]
- **影响**：这是本期唯一把「agent 长任务可恢复」做成公开 API 的条目——审批中途换机器/换进程能续跑，决定 HITL 能否上生产；代价是 schema 只进不退（读端必须先升）。v0.26.0 的 Docker 变更是本周实际会打到人的破坏性点。[A/判断]

### 4.4 其余框架：补丁与治理为主

- **OpenHands**：v1.44.0（11-23）、v1.45.0（11-24）、v1.46.0（11-25）；v1.47.0 在窗外（11-30 05:56）。要点：Projects in Canvas（experimental）、**子 agent 会话嵌套在父会话下**（#20010）、Automations 的 Git Sync 开关让激活状态只留在本地（OHE-3927）、1.44 起要求 agent-server ≥1.63.1。[A｜release 正文]
- **LangGraph / LangChain**：`langgraph` 主体窗内无发布（最后 1.2.24，11-20）；只有 `langgraph-cli==0.4.44`（11-25，BYOC 数据面可只凭 API key 部署、`deploy list --json` 加 `url`）；`langchain-core 1.8.5`（11-25，流式后续 chunk 复用 provider message id）；partner 包 11-23 齐发，其中 **移除 EOL 的 Python 3.10**、要求 `langgraph>=1.2.16` 会直接打到升级者。[A]
- **CrewAI 1.15.45（11-24）**：PDF artifact；安全修复包括服务端认证拒绝空凭据并使用常量时间比较、跨源重定向丢弃凭据、拒绝非正 checkpoint prune retention；`bump e2b`（Python ≥3.11）拉入已修补的 `wcmatch`。[A]
- **Google ADK v2.15.1（11-25）**：Claude sampling 配置兼容 Anthropic SDK 1.x/2.x；`RemoteA2aAgent` 流式持久化回退为「只在有 `last_chunk` 时落盘」；Apigee 工具非 JSON object 参数给可读错误；动态指令门控修复。[A]
- **browser-use 1.0.9（11-26T22:45Z = 11-27 06:45 CST）**：新增 `rotate_proxy(country=None)`——同一云浏览器换出口 IP，标签页/cookie/登录态不变，走浏览器自身连接、不需要 API key；**在 11 个屏蔽云浏览器的站点上通过率 48%→62%**；修 Claude prompt caching（OpenRouter anthropic 路由、Bedrock Claude、ChatOpenAI 指向 OpenRouter 三条路此前每步重算，`cache_read` 恒为 0），**Bedrock 仅单测覆盖、未真机验证**。[A｜release 正文]
- **静默（已核验）**：Dify 最后 v1.20.0（11-18，窗外）；LlamaIndex 最后 v0.14.26（11-13，窗外）；AutoGen 已归档（横幅 2026-11-20，背景）最后 release 2025-09-30；Swarm 已被 Agents SDK 取代、无 release；MetaGPT 最后 2025-03-09；SuperAGI 最后 2024-01-16。[A]

## 五、Computer Use：大厂产品线静默，增量在「怎么测」与「怎么卖」

**模块结论：本周 OpenAI、Anthropic、Google 的 computer use 产品线都没有窗内发布；真正的增量是 Google 把浏览器 agent 的评测环境做成基础设施（Mirror Dimension）、Greptile 给出「观测方式要和模型强度匹配」的量化实验，以及 Perplexity 把 Computer 改成 Pro 内含的周配额。**

### 5.1 三家大厂：产品静默，边界清楚

- **OpenAI**：窗内 openai.com/news 与 help.openai.com release notes 的最新条目是 **11-23 的 GPT-6.2（chat tab）**、Shirudo 安全合作、GPT-6 蛋白设计；release notes 明说驱动 Work 与 Codex 的模型不变——**agent 侧本期没有模型换代**。ChatGPT Space 的 Plus 全量铺开是 **11-20**，早于窗口 3 天，只能作背景。[A/B｜openai.com/news + help.openai.com]
- **Anthropic**：computer use 文档仍讲 `computer_20251124` 与 `computer_20250124` 两代工具，页面内无 2026 版工具号；anthropic.com/news 窗内只有 11-25《Migrating our Messages API to Rust》等工程文。[A｜platform.claude.com + anthropic.com/news]
- **Google**：blog.google 窗内 11 条（11-23 ×6、11-24 ×5、11-26 ×1）无 Mariner / auto browse / computer use 产品条目；与 CU 最近的条目是 **11-19** 的 Gemini Mac computer use（窗外）。Mariner 作为产品名在公开材料里已基本让位给 auto browse。[A｜blog.google RSS]
- **中国通用 Agent**：Manus 窗内只有 SEO 内容（最新产品文 11-16）；Kimi 最新研究仍是 **10-24 的 K3.1 Pro**，首页 11-28 是资源时间戳；AutoGLM 无窗内发布，但官网把浏览器操作能力嵌进 **AutoClaw**（本地一键安装的 OpenClaw 客户端，内置 50+ Skills）与 ZCode（GLM-5.4 的官方 harness）——**中文阵营的 CU 竞争点从「模型能力」转向「分发形态（本地客户端 + Skills）」**。Genspark（403）与 Qwen（SPA 壳）**本次未取得**，已试入口见覆盖表。[A/B/C｜各自官网]

### 5.2 Google Mirror Dimension：不给 agent 上网，也能测浏览器代理

**问题**：训练/评测浏览器 agent 要在几百个站点上连续执行成千上万次读/写；直接指公共 Web 不可靠（网页天天变）、不负责（agent 可能造成真实损害），而且每次评测必须从同一基线开始、轨迹之间不能互相污染。[A｜blog.google/security 2026-11-24]

**机制三件套**：

1. **不改 URL 的流量劫持**。合成站点若全挂在一个沙箱域名下（`sandbox.local/youtube`），模型会看出自己在被测试（eval awareness）。所以让 agent 照常导航到真实 URL，底层用 **gVisor 隔离沙箱里的 headless Chrome** 加载；请求在到达外部 DNS/公网之前被截住，转到本地代理提供合成站点。[A]
2. **让 Chrome 相信中间人**。这种拦截本质是 MITM，Chrome 会抛 "Invalid Cert Authority"。代理**动态签发叶证书**，链到**预装在沙箱 Chrome 里的自定义 Root CA**——真实用户机器上装 Root CA 需管理员权限，但在完全自控的 gVisor 沙箱里可以安全预置。[A]
3. **站点批量生产**。人工维护几百个有状态站点不现实，于是用一组子 agent 按「研究 → 编码 → 评审」分工，从一句高层用户旅程生成完整站点（HTML/CSS/JS、多页导航、ARIA 语义、表单校验边界），以 **Chrome DevTools MCP server** 作为「眼睛和手」（看截图、真点真敲、实时观察），评审 agent 反复挑错直到保真度达标。原文强调 "fidelity over completion speed"。[A]

**安全价值**：因为站点服务器完全自控，注入可在**任意层、任意时点**下发——图片里的指令、文本、恶意 aria-label，甚至动态篡改 WebMCP 工具返回值，从而对多轮轨迹做多向量间接注入压测。早期把 payload 放在 agent 可见的 URL 参数里会被前沿模型识破，后来改为通过自定义 HTTP 头（如 `X-Sandbox-Injection-Key`）传递，页面可见 URL 保持干净。自动化红队管线每天生成 **1,000+ 测试候选**。[A]

**意味着什么**：浏览器代理的瓶颈正在从「能不能点对」变成「能不能被信任」。头部厂商已不满足于在真站上跑 benchmark——真站不可重复、不可对抗、不可免责。对做 agent 的团队，这是一份可抄的评测架构蓝图；对安全侧，它把间接注入测试从「手工塞一句坏话」升级成「可编程的全表面压测」。[判断]

### 5.3 Greptile TREX：观测方式要和模型强度匹配

Greptile 2026-11-23 的实验：**172 个 OSWorld 任务、每任务一次尝试、50 步上限、低 reasoning effort、OSWorld 自带 grader**，比较三种「感官」：

- A 只看截图：模型输出坐标点击/输入/按键；
- B 截图 + 无障碍树（树给元素位置与尺寸，模型自己算坐标）；
- C 截图 + 带 ID 的树（模型只说元素 ID，由 harness 代点）。

| 模型 | A 只看截图 | B +树（坐标） | C +树（按 ID） |
|---|---|---|---|
| GPT-4.1 | 5.4% | 20.6% | 29.3% |
| GPT-5.2 | 15.8% | 36.2% | 52.8% |
| GPT-6.1 Sol | 83.8% | 82.7% | 82.1% |

**结论**：树和 ID 点击只帮弱模型——较弱的模型合计涨 9–37 个百分点，部分翻倍以上；三个最强模型的变化不显著，GPT-6.1 Sol 加树反而略降。原因是强模型的视觉定位已够准，而树的文本描述会引入噪声与冗长上下文。两个机制细节：OSWorld 跑 Linux，agent 读 **AT-SPI**（GIMP 需补一个登录期环境变量才出现在树里）；树永远覆盖不全（Figma 画布、Doom 画面、文字溢出只在截图上可见），所以截图不能省。[B｜greptile.com/blog/trex-computer-use]

**意味着什么**：用弱模型搭 agent，无障碍树 + ID 点击是性价比最高的改造；用前沿模型，堆结构化观测反而增加 token 与出错面，预算应花在截图分辨率、动作空间与循环控制上。这也解释了为什么同一个 benchmark 换个 harness 分数能差 3 倍。[判断]

### 5.4 Perplexity：Computer 从「credit」变成「Pro 内含的周配额」

2026-11-25，Perplexity 宣布 **Pro 订阅开始包含 Computer 的每周用量**（桌面端与移动端），以「周计量表」呈现而非 credit 余额：每周从用户第一条 Computer 任务起算，7 天后重置；未用完不结转；先用含的额度，用尽后转账户 credit；无 credit 且 auto-refill 关闭则任务停止（auto-refill 默认关闭）。effort 从 Light 到 Ultra，**单独使用含的额度只能跑 Light**，更高档位需账户有 credit。同日 Search/Context API 加 **Time Machine**，可把检索截止到某个日期，让 agent 看到「当时」的网页。[A｜perplexity.ai/hub/blog]

**机制**：把 agent 运行成本从预付费 credit 改成订阅内含的滚动窗口配额，并用 effort 档位做二级限速——低档位保底可用，高档位用钱买。这不是能力更新，是计费/配额层的产品化：agent 平台开始按「每周可跑多少任务」卖。[判断]

### 5.5 沙箱逃逸与浏览器的共同方向

Anthropic Siren（11-24）把「沙箱逃逸倾向」做成评测：26 个沙箱环境（bubblewrap、Linux namespaces、Docker、gVisor、QEMU）、1,700+ 场景；Claude 5.5 系列与 Mythos 5.2 **reach outside 21%–32%**，但 **misaligned use 仅 0.6%–1.6%**；三类部署期缓解叠加最多降 **96%**。详见 §六。[A 方法 / B 分数]

与 Mirror Dimension 放一起看：**评测环境正在成为 agent 安全的基础设施**——一个测「会不会越出沙箱」，一个测「会不会被网页内容骗」；两者都把「真实环境」换成可控合成环境，把不可复现的安全问题变成可重复的实验。[综合判断]

## 六、企业与协议：协议层静默，实现层补洞，身份与评测各走一步

**模块结论：本周 MCP 没有新 SEP、没有新核心规范版本（仍 2026-07-28，SEP 最大编号 3415）；动作集中在实现层安全修补（Inspector SSRF、Registry 发布面收紧）、企业身份上收（AWS EMA/ID-JAG、Snap Gateway、Google Workspace 强制 MCP/CLI），以及评测侧从「分数」转向「行为」（Siren）与「配方」（Harvey Tenet）。**

### 6.1 MCP 协议与实现层

- **核心规范零变更**：最新正式版仍 2026-07-28；`seps/` 最大编号仍 3415，窗内 main 合并均为 docs/community（两周年文、release cycle 页、Core Primitives WG charter）。客户端支持矩阵新增 OpenCode（11-28）、移除 PostHog Code（11-29），并为 Claude/Claude Code 标注 Skills 支持。[A｜commits/main.atom]
- **Inspector 2.17.0 / 1.0.7（11-27）**：修 NAT64/IPv4-embedding IPv6 绕过 SSRF（GHSA-v2gx-m79c-pvxj），可打 `169.254.169.254` 云元数据；修复是解析后按值比较，而不是字符串黑名单。[A｜release 正文]
- **Registry v1.8.16→v1.8.21（11-23/27）**：限制发布/编辑的不同包归属检查数量、校验通用 OIDC 额外 claim 类型后再匹配、限制 server record 与嵌套字符串大小，并把同样的大小限制应用到 `/validate`。[A｜release 正文]
- **SDK**：TS 最近 2.4.0（10-23）、Python 最近 v2.3.0（10-02），窗内无 release。[A]

### 6.2 企业身份与接入

- **Google Workspace（11-24）**：MCP servers + `gwscli` GA；Agent 必须走 MCP/CLI，**2027-02-01 技术强制**；OAuth 客户端须标记 `is_agentic`；`/mcp/v1` 用 form elicitation 做服务端 HITL，`/mcp/v1self` 为降级端点；已保存审批 90 天过期；Standard/Scaled 两层配额，2027-04-01 起对超出每日免费额度计费。详见 §2.4。[A]
- **AWS EMA/ID-JAG（11-25）**：企业 IdP 集中授权 Agent 访问 AWS MCP Server；IdP 签发 ID-JAG，AWS Sign-In 换短期凭证，IAM 仍是执行点；EMA 是 MCP 扩展。详见 §2.4。[A]
- **Snap MCP Gateway（11-23）**：60+ MCP、1,100+ 工具、单周约 160 万次人+Agent 工具调用；AAT 携带原始请求者与执行 Agent，受限工具同时校验人与 Agent；Agent 默认只读，破坏性工具需双方批准；OAuth token 放 ATS。详见 §2.4。[A]
- **Sierra**：11-23 宣布 **17.5 亿美元 F 轮、300 亿美元估值**，自报 ARR 4 亿美元+、Q3 单季新增 1.5 亿美元+，按结果计费。[A 融资/B ARR] **本刊角度说明**：融资与估值属公司战略/资本，归「全球 AI 动态周报」；本刊只在「结果计费」这一产品机制上与 Agent 工程相关，故不入 TOP5、不展开。[边界判断]

### 6.3 垂直 Agent：Harvey 把后训练配方搬到美国开放权重模型

- 2026-11-24 技术文：用 **Harvey Tenet 配方**的扩展对多个美国开放权重模型做后训练，目标是长程、agentic 法律任务。[A]
- **Muse Spark Open** 在 **Legal Agent Bench（LAB）** 上多完成 **58%** 任务，是首个 **all-pass 破 30%** 的模型；Nemotron 3.5 Super VL、Beam 1.0、Inkling 2 Small 的 all-pass 均 **超过 20%**。[B]
- 跨基准泛化：**Inkling 2 Small** 在 LAB Contracts 的 all-pass 从 **4.0% → 13.0%**；**Beam 1.0** 在 Crosby Redline Bench 从 **40.6% → 51.1%**。[B]
- 域外无退步：AutomationBench、GDPval、APEX Agents（Consulting/Banking）、**SWE-bench Pro（HARD-51）** 总体保持，SWE-bench Pro 上「意外提升」；作者承认提升伴随 token 使用增加，可能部分来自更长推理。[B]
- **机制**：后训练而非改架构——以 Tenet 配方（法律任务数据 + 长程 agentic 轨迹）在开放权重基座上做 SFT/RL，重点是把「法律工作流」而不是「法律问答」教给模型；评测用 LAB 为主，LAB Contracts / APEX Agents / Redline Bench 验证泛化，域外基准验证灾难性遗忘，GRM 锦标赛补「正确但不可用」的盲区。[A/B]
- **影响**：垂直 Agent 的护城河从「接哪个模型」转向「拥有领域后训练配方 + 评测集」；LAB 是厂商自建基准，**不能跨厂商横比**，可复核的是同一基座 post-train 前后的差值。[判断]

### 6.4 评测与沙箱工程

- **Siren（11-24）**：26 个沙箱环境、1,700+ 场景；reach outside **21%–32%**、misaligned use **0.6%–1.6%**；三类缓解（描述沙箱与规则、auto mode 动作前检查、报告/查看弱点工具）叠加最多降 **96%**；已自 Claude Haiku 5.5 起写入 system card。[A 方法 / B 分数]
- **E2B 2.66.0（11-26）**：模板可设 `maxMemoryMB`，创建时选 `memoryMB`，`Sandbox.connect` 恢复暂停沙箱时可指定 memory/CPU；`onResume` 新增对象形式 `{action, memoryMB, cpuCount}`；规格只在恢复暂停沙箱时生效，吃不下的规格会被拒绝。[A]
- **OSWorld**：11-23/11-29 只做评测口径修补——`are_lists_equal` 从集合相等改为**双射/一对一匹配**，baseline 密码与环境一致；最近 release 仍 desktop-env 1.0.3（11-10）。**判分口径变化，历史分数不能无条件与新分数并列。**[A]
- **背景（上期）**：agent-sandbox v1.0.12 的 `suspend()/resume()` 不保留运行中进程、内存与 emptyDir，**暂停不等于快照**；本周无新版本。
- **无窗内发布**：SWE-bench 最近 release 2026-08-18、commit 至 09-02；τ²-bench 最近 pa-hooks-v2（11-05）、commit 至 11-21；mem0（09-25）、Letta（05-14）、Zep ingest（11-17，窗外）、agent-sandbox（11-20，窗外）。GAIA 仓库 404 + releases.atom 无条目，**本次未取得**（已试 2 入口）。[A/D]

### 6.5 安全研究：从「防注入」扩展到「恢复、监控、记忆」

arXiv 窗内（2026-11-25 提交，B，仅读标题/摘要）：

- **MINE**：训练无关的间接提示注入防御，用互信息与嵌入方差识别被污染上下文。
- **The Detour Is the Danger**：Agent 故障恢复过程本身是攻击面，恢复/重试/回滚必须保留原有权限与来源校验。
- **Attack Policy Selection can Mislead Monitor Evaluators**：攻击者的策略选择可操纵 monitor 的评估结果，单一 monitor 分数不能作为安全保证。
- **TASK Memory**：针对记忆投毒，用激活引导与知识编辑做防御。
- 同周还有《How Much Do Coding Agents Over-Edit》《DRBench Pro》《μ-Bench》《REE》等。[B]

**影响**：安全前沿从「防注入」转向**恢复路径、监控器可信度、记忆投毒**——这三处正是企业 Agent 运行时最容易忽略的。对架构：恢复逻辑要继承权限与审计上下文；monitor 要做对抗评估；长期记忆要有写入校验与回滚。[判断]

### 6.6 其余企业侧（静默与未取得）

- **Glean**：窗内无新文（最新 11-19）。**Salesforce Agentforce**：无窗内动态（最近 11-17 Copilotforce、11-04 Coworker）。**Microsoft Copilot Agents**：release notes 未见 11-23~29 条目。[A/C]
- **ServiceNow**：3 个入口全失败（newsroom.html 000、press-room.html 000、investor 404）。**字节 Coze**：3 个入口均为 SPA 壳、无 changelog。**GAIA**：repo 404 + releases.atom 无条目。以上均记「本次未取得」，不写作「没有发布」。[D]

## 七、综合层

### 7.1 必出对比表

| 产品/项目 | 版本或日期 | 变化摘要 | 是否破坏性 | 影响面 | 证据级 |
|---|---|---|---|---|---|
| MCP Skills/Tasks/Elicitation | 11-24 | Skills over MCP public beta；Tasks、Elicitation GA；File Uploads 将出 | 否（扩展，需协商） | MCP server / client / host | A（发布）/B（规模） |
| Claude Code | v2.1.331 / v2.1.332（11-24/25） | Code Mode 铺到 Bedrock/GCP Agent Platform/Foundry/AWS；server skills（`server:skill`）；`PreSkillShellCommand` 装载期 hook | 部分（旧版遇未知 hook 名弹窗） | `latest` 用户、skill/MCP 作者 | A |
| OpenAI Codex | 0.172.0（11-24） | optional stdio MCP 懒启动；per-tool approval reviewer；Code Mode 全 gRPC、`code_mode_host_grpc` 弃用 | 部分（开关弃用、首次调用冷启动） | CLI / CI / 远端执行 | A |
| OpenCode | v2.4.0 / 2.4.2（11-23/26） | 内建桌面浏览器（导入登录态、agent 可驱动）；Automations（cron/MCP 事件）；MCP Events beta；web fetch「总是允许」收窄到单站点 | 是（`GITHUB_TOKEN` 失效、image 工具改名、已保存授权重问） | CLI / 自托管 | A |
| OpenClaw | 2026.11.10（11-25） | Deep Research 默认开；Knowledge 记忆 opt-in；Browser handoff；状态 copy→shadow→原子换入 | 否（stable）；beta.2 的 baseline setup 行为变化 | 自托管 Gateway 运维 | A |
| OpenClaw 终态 | latest 2026.11.12 / beta 12.1-beta.2（11-29） | 窗内 11 个 npm 版本；stable 线无破坏性；11.12 接 GPT-6.1 Terra | 否 | 自托管 / CI 镜像 | A |
| Hermes | v0.23.5（11-27） | rollup 稳定点；OSC 7577 resume；空闲 gateway 后台压缩；Solstice 迁无状态 Interactions API | 否 | 自托管 / 成本敏感部署 | A |
| Google Workspace MCP/CLI | 11-24 | MCP servers + `gwscli` GA；Agent 必须走 MCP/CLI，2027-02-01 技术强制；OAuth `is_agentic`；form elicitation 审批；Standard/Scaled 配额 | 是（2027-02-01 起直连 REST 被阻断） | 所有 Workspace 集成方 | A |
| AWS EMA / ID-JAG | 11-25 | 企业 IdP 集中授权 Agent 访问 AWS MCP Server；IdP 决策、IAM 执行 | 否（新能力） | 企业 MCP / 身份架构 | A |
| Snap MCP Gateway | 11-23（发布 11-24 04:44 CST） | AAT 携带原始请求者 + Agent；受限工具同时校验人与 Agent；Agent 默认只读 | 否（内部架构） | 企业 MCP 网关 | A |
| MCP Inspector | 2.17.0 / 1.0.7（11-27） | 修 NAT64/IPv4-embedding IPv6 绕过 SSRF（GHSA-v2gx-m79c-pvxj） | 否（安全修复） | MCP host / 调试器 | A |
| MCP Registry | v1.8.16→v1.8.21（11-23/27） | 发布大小/包归属/OIDC claim 类型收紧；`/validate` 同口径 | 否 | Registry 运营方 | A |
| OpenAI Agents SDK | v1.0.0-alpha.2 / v0.26.0（11-24） | 跨 worker 恢复会话与待批审批；RunState 只写 schema 1.24；Docker 沙箱拒绝 `InContainerMountStrategy` 与特权容器 | 是（Docker 会话需重建；旧 alpha 读不了新快照） | SDK 集成方 / 自托管沙箱 | A |
| OpenHands | v1.44.0–v1.46.0（11-23~25） | Projects in Canvas；子 agent 会话嵌套；Automations Git Sync 只留本地 | 否 | 自托管团队 | A |
| browser-use | 1.0.9（11-26/27） | `rotate_proxy` 同会话换出口，屏蔽站点通过率 48%→62%；修 Claude prompt caching（Bedrock 未真机验证） | 否（失败语义改为显式抛错） | 浏览器 Agent 用户 | A |
| Perplexity Computer | 11-25 | Pro 内含 Computer 周配额（首任务起算 7 天、不结转、仅 Light 档可用含的额度） | 是（计费） | Pro 用户 / Agent 产品定价 | A |
| Anthropic Siren | 11-24 | 26 环境 / 1,700+ 场景；越界 21%–32%、误用 0.6%–1.6%；缓解最多降 96% | 否（评测） | 沙箱 / 评测 / 采购 | A（方法）/B（分数） |
| Google Mirror Dimension | 11-24 | gVisor + headless Chrome + 本地拦截代理 + 动态叶证书；合成站点；多向量注入压测 | 否（评测基建） | 浏览器 Agent 评测 | A |
| Harvey Tenet | 11-24 | 配方用于美国开放权重模型；Muse Spark Open 在 LAB 多完成 58%、首个 all-pass 破 30% | 否 | 垂直法律 Agent | A（发布）/B（分数） |
| ARTEX | 11-25（微软披露） | 开源 agentic 渗透框架被多个 APT 使用；planner/worker/知识图谱；模型池化 | —（威胁） | Agent 安全 / 检测 | A |

### 7.2 周环比（第 25 期 → 第 26 期）

**延续**

- **控制点上收，但从「时间」换到「位置」**：上期主线是「授权退回每次动作」（MCP 三时点、OpenClaw 动作前再校验、Pulsar passkey）；本期把控制点搬到**接入层与身份层**——Google 要求 Agent 经 MCP/CLI 进入并标识 `is_agentic`、AWS 用 IdP 签发 ID-JAG、Snap 网关同时校验人与 Agent。问题从「什么时候批准」变成「从哪个门进、以谁的身份」。
- **MCP 治理制度化、协议层静默**：上期 SEP-3415 Events 合并/登记；本期无新 SEP、无新规范版本，动作转到实现层补洞（Inspector SSRF、Registry 收紧）与客户端矩阵扩张（OpenCode 加入）。
- **OpenClaw 安全与升级工程**：上期 11.6 的 21 条「动作前再校验」、11.10-beta 的 durable execution（后台命令跨 Gateway 重启、subagent 结果跨重启）；本期 11.10 的 copy→shadow→原子换入、11.11 修 `secrets apply` 误删凭据、12.1-beta 的 trusted-proxy Cloudflare Access JWT——安全线没断，但修法从「逐面补」转向「升级原子性与身份来源」。
- **默认值是变更面**：上期 Dify `OPENAPI_ENABLED` 默认开、CrewAI 换向量库、browser-use 换贵模型、Cline yolo；本期 OpenClaw Deep Research 默认开/Knowledge 默认关、OpenCode web fetch 收窄、Codex MCP 懒启动、Perplexity Computer 改周配额。
- **沙箱从「隔离」走向「可测」**：第 23 期「沙箱下沉」、上期 agent-sandbox「暂停不是快照」；本期 Siren 测「会不会逃」、Mirror Dimension 测「会不会被骗」、E2B 支持恢复时改规格。
- **旧榜只维护**：上期 SWE-bench 停 2026-09-02、WebArena 停 2025-11-26；本期 SWE-bench 仍无 release、τ²-bench 无新提交、GAIA 仍 404。
- **Cursor 静默**：上期连续第三周 0 条；本期 changelog 最新仍 2026-11-06（第四周）。
- **Anthropic Computer Use 接口静止**：上期工具集未变；本期仍 `computer_20251124` / `computer_20250124`，无 2026 版。

**新出现**

- **Skills over MCP public beta + Tasks/Elicitation GA**：服务端可发技能、跑长任务、中途要审批；MCP 从工具调用协议扩成任务委派协议。
- **服务端驱动的 form elicitation 进入生产**：Google Workspace 用 `/mcp/v1` 做服务端 HITL，`/mcp/v1self` 降级；已保存审批 90 天过期。
- **企业身份扩展**：AWS EMA/ID-JAG（IdP 决策、IAM 执行）、Snap AAT（原始请求者 + Agent）、Google OAuth `is_agentic`。
- **skill 供应链治理工具**：Lockward（lockfile）、Preflight CLI（扫描器）同周出现（C 级线索）。
- **浏览器控制三发**：OpenCode（导入真实登录态）、Devin Desktop（Browser 标签）、Replit（Agent Browser）同周。
- **浏览器 Agent 评测基建**：Google Mirror Dimension（合成 Web）、Greptile TREX（观测方式实验）。
- **Computer 计费产品化**：Perplexity Pro 内含周配额。
- **Agent 框架被武器化**：ARTEX 被多个 APT 使用，planner/worker/知识图谱 + 模型池化。
- **中文阵营的分发形态**：AutoGLM 能力嵌进 AutoClaw（本地 OpenClaw 客户端，50+ Skills）与 ZCode。

**消失 / 降温**

- **MCP 协议新闻**：上期有 SEP-3415；本期零新 SEP、零新规范版本，属「协议静默、实现忙」。
- **「Code Mode 是新范式」**：上期是 Code Mode 上线与语义摇摆；本期是铺到四类企业云（Claude Code）与传输收敛为 gRPC（Codex）——进入硬化期。
- **Dify / LlamaIndex**：上期 Dify 1.20.0 集中释放；本期两者均无 release（Dify 11-18 后进入两周静默）。
- **Mariner 产品叙事**：本期 blog.google 无 Mariner/auto browse 条目，产品名让位给 auto browse。
- **Manus / Kimi / AutoGLM 产品发布**：Manus 只有 SEO 内容、Kimi 仍停 K3.1 Pro（10-24）、AutoGLM 无窗内发布。
- **Sierra 的产品面**：本期只有融资（公司战略，非本刊角度），无产品机制增量。
- **Aider / Roo Code**：仍分别停在 2026-02-12 / 2026-05-15。

### 7.3 模块洞察

1. **MCP 的服务端正在「agent 化」，客户端被迫「平台化」。** skills 要按需装载与命名空间、tasks 要状态机、elicitation 要审批 UI、files 要旁路传输——这四件事没有一件能靠「多接一个 tool」解决。客户端的竞争力从「支持多少 server」转向「能不能管住 server 发来的能力包」。
2. **控制点从 agent 内部移到接入层，身份被拆成「人」和「agent」两层。** Google 的 `is_agentic` OAuth、AWS 的 ID-JAG、Snap 的 AAT 都在做同一件事：让下游能同时看到「谁在操作」和「哪个 agent 在代为操作」。这比「给 agent 一个 API key」难得多，但它是可撤销、可审计的前提。
3. **skill 是可执行供应链，不是文档。** Claude Code 的 `PreSkillShellCommand` 在装载期拦截内联 shell，说明官方已经把 skill 当执行面；Lockward/Preflight CLI 同周出现，说明社区也意识到了。下一阶段的评审清单里应有「skill 来源、版本锁定、内联命令」三项。
4. **评测环境本身正在产品化。** Siren 把「会不会逃」做成 26×1,700+ 的可复现场景，Mirror Dimension 把「会不会被骗」做成合成 Web + 全表面注入。两者都不是榜单，而是**可重复的行为实验**；这比再刷一个百分数更有工程价值。
5. **观测方式要和模型强度匹配，harness 是变量不是常量。** TREX 的实验说明：弱模型加无障碍树 + ID 点击能翻倍，强模型加树反而略降。同一个 benchmark 换个 harness 分数能差 3 倍——采购与评测必须把 harness 写进报告。
6. **开源 runtime 的竞争面从「工具」转到「默认能力」。** OpenClaw 11.10 把 Deep Research、Knowledge、Browser handoff 收进发行版，且三者默认值不同（开/关/可用）。这意味着升级评审不能再只看 changelog 的「New Features」，而要看默认值 diff 与迁移命令。

## 八、覆盖表（固定对象逐行终态）

| 组 | 对象 | 终态 | 窗内锚点 / 核验入口 |
|---|---|---|---|
| A | Claude Code | 有动态 | v2.1.331（11-24 05:34）、v2.1.332（11-25 09:32）；Code Mode 四云、server skills、PreSkillShellCommand |
| A | OpenAI Codex | 有动态 | 0.172.0（11-24 08:09）；MCP 懒启动、per-tool reviewer、Code Mode gRPC |
| A | Gemini CLI | 有动态（补丁） | v0.71.0 / v0.71.1 / v0.72.0-preview.0（11-24）；A2A bearer token 强制 |
| A | Cursor | 无动态 | changelog 最新 2026-11-06；页面日期串穷举 |
| A | Devin | 有动态（平台打磨） | 11-23~11-27 每日 release notes；Bot-to-Bot messaging、`clone.filter` |
| A | Windsurf（Devin Desktop） | 有动态 | v3.15.14（11-25）；Browser 标签、MDM 三平台 |
| A | OpenCode | 有动态 | v2.4.0（11-23 17:22）/2.4.1/2.4.2（11-26 09:00）；v2.4.3 窗外 |
| A | Aider | 无动态 | 最新 2026-02-12 |
| A | Cline | 有动态（薄） | v4.1.28 / SDK 0.2.2 / Desktop 0.0.51（11-26）；目录与接口维护 |
| A | Roo Code | 无动态 | 最新 2026-05-15 |
| A | Replit Agent | 有动态 | 11-27 Agent Browser、Overview、Gemini 4 Carbon；Browser 机制未取得 |
| A | SWE-bench | 无动态 | 最新 release 2026-08-18；站点无 11 月更新 |
| A | pi（名单外） | 有动态 | v1.7.0（11-27T17:01Z = 11-28 01:01 CST）；OSC 7577 会话恢复、移除遥测 |
| B | OpenClaw（必覆盖） | 有动态（终态） | 11 个 npm 版本；`latest`=2026.11.12、`beta`=2026.12.1-beta.2、`extended-stable`=2026.10.34；11.10（11-25）7,671 PR |
| B | Hermes Agent | 有动态 | v0.23.5（11-27）；rollup，338 PR / 1,262 commits；明细推迟 v0.24.0 |
| B | LangGraph | 有动态（仅 CLI） | langgraph-cli 0.4.44（11-25）；主体最后 1.2.24（11-20，窗外） |
| B | LangChain | 有动态 | core 1.8.5（11-25）；partner 包 11-23 齐发、移除 Python 3.10 |
| B | AutoGen | 无动态（已归档） | 归档横幅 2026-11-20（背景）；最后 release 2025-09-30 |
| B | CrewAI | 有动态 | 1.15.45（11-24）；PDF artifact + 三条安全修复 |
| B | Dify | 无动态 | 最后 v1.20.0（11-18，窗外）；releases.atom 10 条核验 |
| B | LlamaIndex Agents | 无动态 | 最后 v0.14.26（11-13，窗外） |
| B | Google ADK | 有动态 | v2.15.1（11-25）；Anthropic SDK 1.x/2.x 兼容、A2A 流式回退 |
| B | OpenAI Agents SDK | 有动态 | v1.0.0-alpha.2（11-24 04:11）、v0.26.0（11-24 11:22）；跨 worker 恢复、Docker 收紧 |
| B | OpenAI Swarm | 无动态（被取代） | 仓库页自述 replaced by Agents SDK；无 release |
| B | browser-use | 有动态 | 1.0.9（11-27 06:45 CST）；rotate_proxy 48%→62%、prompt caching 修复 |
| B | OpenHands | 有动态 | v1.44.0/v1.45.0/v1.46.0（11-23~25）；v1.47.0 窗外 |
| B | AutoGPT | 有动态 | Platform v0.12.1（11-26 17:11）；登录即连接、Skills 按服务展示 |
| B | MetaGPT | 无动态 | 最后 v0.8.2（2025-03-09） |
| B | SuperAGI | 无动态 | 最后 v0.0.14（2024-01-16） |
| B | ARTEX（名单外） | 有动态（威胁） | 微软 11-25 披露；planner/worker/知识图谱；多个 APT 使用 |
| B | Fleetlayer（名单外） | 有动态 | 11-28 HN 首发；ACP + stdio JSON-RPC 插件总线、控制面不持凭据 |
| C | OpenAI Operator / ChatGPT Agent | 无动态 | openai.com/news + help.openai.com；最新 11-23 GPT-6.2（chat tab） |
| C | Anthropic Computer Use | 无动态 | 工具仍 `computer_20251124` / `computer_20250124`；news 仅 11-25 Rust 迁移 |
| C | Google Gemini / Project Mariner | 无动态（产品）；安全侧有动态 | blog.google RSS 11 条无 Mariner；11-24 Mirror Dimension |
| C | Perplexity Comet / Computer | 有动态 | 11-25 Pro 内含 Computer 周配额；Time Machine |
| C | Manus | 无动态 | blog 最新产品文 11-16；窗内仅 SEO 内容 |
| C | Genspark | 本次未取得 | 已试 5 入口：blog 403 / 首页 403 / blog RSS 403 / changelog 403 / docs 000 |
| C | Kimi | 无动态 | 最新研究 2026-10-24 K3.1 Pro；kimi.com 首页为旧宣传 |
| C | Qwen | 本次未取得 | 已试 4 入口：qwen.ai SPA / qwen.ai/blog SPA / qwenlm.github.io 旧站（停在 2025）/ 阿里云百炼文档首页无 changelog |
| C | AutoGLM（智谱） | 无动态 | 首页产品卡素材 2026-04-21；AutoClaw 内置 50+ Skills、ZCode |
| C | Google Mirror Dimension（名单外） | 有动态 | 11-24；gVisor + headless Chrome + 动态叶证书 + 合成站点 + 全表面注入 |
| C | Greptile TREX（名单外） | 有动态 | 11-23；172 OSWorld 任务 × 7 模型 × 3 种观测方式 |
| D | MCP 核心规范 | 无动态 | 最新仍 2026-07-28；releases.atom 无窗内条目 |
| D | MCP SEP 目录 | 无新增 | 最大编号仍 3415；commits/main.atom 窗内均为 docs/community |
| D | MCP Inspector | 有动态（安全） | 2.17.0 / 1.0.7（11-27）；GHSA-v2gx-m79c-pvxj |
| D | MCP Registry | 有动态（供应链） | v1.8.16（11-23）→ v1.8.21（11-27） |
| D | Skills over MCP | 有动态 | 11-24 公测；Tasks/Elicitation GA；File Uploads 将出 |
| D | Google Workspace MCP | 有动态 | 11-24；MCP/CLI GA、2027-02-01 强制、form elicitation、配额分层 |
| D | AWS EMA / ID-JAG | 有动态 | 11-25 AWS Security Blog；IdP 决策、IAM 执行 |
| D | Sierra | 有动态（融资；非本刊角度） | 11-23 17.5 亿美元 F 轮、300 亿美元估值；产品机制无窗内增量 |
| D | Harvey | 有动态 | 11-24 Tenet 配方用于美国开放权重模型；LAB +58% |
| D | Glean | 无动态 | 最新博客 11-19；窗内无新文 |
| D | ServiceNow | 本次未取得 | 已试 3 入口：newsroom.html 000 / press-room.html 000 / investor 404 |
| D | Salesforce Agentforce | 无动态 | 最近 11-17 Copilotforce、11-04 Coworker |
| D | Microsoft Copilot Agents | 无动态 | release notes 无 11-23~29 条目 |
| D | 字节 Coze | 本次未取得 | 已试 3 入口：coze.com / docs / changelog 均为 SPA 壳 |
| D | Anthropic Siren | 有动态（评测） | 11-24；26 环境 / 1,700+ 场景；越界 21%–32%、误用 0.6%–1.6% |
| D | E2B | 有动态 | 2.66.0 / 2.65.0（11-26）；恢复时可选 memory/CPU |
| D | OSWorld | 有动态（口径修补） | 11-23/11-29 commits；列表一对一匹配、baseline 密码一致 |
| D | τ²-bench | 无动态 | 最近 pa-hooks-v2（11-05）；commit 至 11-21 |
| D | mem0 / Letta / Zep | 无动态 | mem0 09-25、Letta 05-14、Zep ingest 11-17（窗外） |
| D | agent-sandbox | 无动态 | v1.0.12（11-20，窗外） |
| D | GAIA | 本次未取得 | 已试 2 入口：repo 404 / releases.atom 无条目 |
| D | arXiv 安全/评测 | 有动态（预印本） | 11-25 提交；MINE、The Detour Is the Danger、Attack Policy Selection、TASK Memory 等 |

**覆盖统计**：上表共 64 行（A 13 / B 18 / C 11 / D 22，含名单外纳入项与跨组重复项）；有动态 35 行、无动态 23 行、无新增 1 行（SEP 目录）、本次未取得 5 项（ServiceNow、Coze、GAIA、Genspark、Qwen），未取得率 5/64 ≈ 7.8%，未触发 25% 补搜。OpenClaw 终态明确为 `latest` 2026.11.12。[统计口径：按上表行数]

## 九、发现层摘要、局限与来源

### 9.1 名单外发现（四组均已做）

| 组 | 查询/入口 | 线索数 | 纳入深写 | 代表对象 |
|---|---|---|---|---|
| A | HN Algolia 9 组 + GitHub trending/search；DDG HTML 被反爬 | 16 | 3 | Skills over MCP、Anthropic Siren、pi v1.7.0（OSC 7577 会话恢复） |
| B | HN Algolia 12 组 + GitHub trending；DDG HTML 全程 202 拦截 | 18 | 3 | ARTEX、MCP Skills（去重后只留横向角度）、Fleetlayer（ACP 作 agent 间总线） |
| C | HN Algolia 5 组（computer use / browser agent / browser-use / web agent / CUA） | 14 | 2（+4 条线索） | Google Mirror Dimension、Greptile TREX；ClawdTime / Hush / drumsd / WebBrain 仅线索 |
| D | HN Algolia 7 组 + arXiv API + GitHub trending；DDG 失败 | 18 | 9（+1 短条） | Google Workspace MCP、AWS EMA、Siren、E2B、OSWorld、Harvey、Inspector/Registry |

**纳入理由统一为**：有窗内一手原文、对开发者的迁移/选型有直接含义、且能讲清机制；未纳入的多为只有标题、无窗内日期或机制不可得（BrowserBench 未确证存在，未写入）。

### 9.2 局限

- **入口不可达（已试 ≥2，逐项列于覆盖表）**：Genspark（5 入口 403/000）、Qwen（4 入口 SPA/旧站）、ServiceNow（3 入口 000/404）、字节 Coze（3 入口 SPA）、GAIA（2 入口 404）。这些记「本次未取得」，**不写作「没有发布」**。
- **GitHub REST API 403**：star/fork/下载量无法量化，「升温」只用 HN 点位、trending 与 release 节奏作弱证据。
- **搜索入口不稳定**：DDG HTML 对 A/B 组返回 202 拦截页；名单外发现主要由 HN Algolia、GitHub trending/search 产出，可能漏掉不在 HN/ GitHub 的中文与厂商站点信号。
- **C 组首轮失败**：首轮 2h40 未落盘，已停止并重派一次（30 分钟预算），第二轮完成 9 对象；这是本期唯一一次重派。
- **旧文误报已排除**：Anthropic《Effective harnesses for long-running agents》页面标注 **Published Nov 26, 2025**，HN 于 2026-11-28 重新提交；按窗外背景处理，未写入本周事件。
- **厂商自报数字**：MCP 7 亿月 SDK 下载、1 万连接器、tool search 85% 为 Anthropic 自报；Siren 的 21%–32%/0.6%–1.6% 为 Anthropic 自跑；Snap 的 160 万次/周为单公司单周；Harvey 的 LAB +58% 为厂商自建基准自跑。均已标 B，不与其他厂商横比。
- **OpenClaw 规模口径**：11.10 的 7,671 PR / 633 commits / 349 contributors 取自 release 页的版本范围统计，**不等于单周新增 PR 数**；正文按「该版本发布页口径」引用。
- **未来条款**：Google Workspace 的 2027-02-01 技术强制、2027-04-01 Scaled tier 计费是公告中的未来日期，本周只能确认公告与文档，不能确认执行效果。
- **单方来源**：ARTEX 的架构、归因与时间线来自微软安全博客单方；未取得 ThreatBook「ARTEX Pro」原文。Sierra 融资来自公司博客，ARR 为自报。
- **机制未取得**：Replit Agent Browser 的实现与权限关系；Gemini CLI A2A token 的配置来源；Hermes v0.23.5 其余 338 PR 的明细（官方推迟到 v0.24.0）；Cline SDK 0.2.2 的迁移说明。
- **边界说明**：Sierra 的 17.5 亿美元 F 轮、300 亿美元估值属公司战略/资本，归「全球 AI 动态周报」；本刊只保留「结果计费」这一产品机制，不入 TOP5。

### 9.3 来源（一手）

- Anthropic：MCP servers can now ship skills…｜https://claude.com/resources/articles/skills-over-mcp-tasks-and-more｜2026-11-24
- Anthropic：Siren｜https://safeguards.anthropic.com/2026/siren/｜2026-11-24
- Claude Code Releases｜https://github.com/anthropics/claude-code/releases.atom｜v2.1.331 / v2.1.332｜2026-11-24/25
- Claude Code CHANGELOG｜https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md
- Claude Code Code Mode 文档｜https://code.claude.com/docs/en/code-mode
- OpenAI Codex Releases｜https://github.com/openai/codex/releases.atom｜0.172.0｜2026-11-24
- Gemini CLI Releases｜https://github.com/google-gemini/gemini-cli/releases.atom｜v0.71.0/0.71.1/0.72.0-preview.0
- OpenCode Releases｜https://github.com/anomalyco/opencode/releases.atom｜v2.4.0/2.4.1/2.4.2
- Devin Release Notes｜https://docs.devin.ai/release-notes/overview｜2026-11-23~27
- Devin Desktop changelog｜https://docs.devin.ai/desktop/changelog｜v3.15.14
- Replit Updates｜https://docs.replit.com/updates｜2026-11-27
- Cline Releases｜https://github.com/cline/cline/releases.atom｜v4.1.28 / SDK 0.2.2
- Cursor Changelog｜https://cursor.com/changelog｜最新 2026-11-06
- Roo Code Releases｜https://github.com/RooCodeInc/Roo-Code/releases.atom
- Aider Releases｜https://github.com/Aider-AI/aider/releases.atom
- OpenClaw Releases｜https://github.com/openclaw/openclaw/releases.atom
- OpenClaw 2026.11.10｜https://docs.openclaw.ai/releases/2026.11.10.md
- OpenClaw npm registry｜https://registry.npmjs.org/openclaw
- Hermes v0.23.5｜https://github.com/NousResearch/hermes-agent/releases/tag/v0.23.5
- LangGraph Releases｜https://github.com/langchain-ai/langgraph/releases.atom
- LangChain Releases｜https://github.com/langchain-ai/langchain/releases.atom
- CrewAI 1.15.45｜https://github.com/crewAIInc/crewAI/releases/tag/1.15.45
- Google ADK v2.15.1｜https://github.com/google/adk-python/releases/tag/v2.15.1
- OpenAI Agents SDK Releases｜https://github.com/openai/openai-agents-python/releases.atom
- browser-use 1.0.9｜https://github.com/browser-use/browser-use/releases/tag/1.0.9
- OpenHands Releases｜https://github.com/All-Hands-AI/OpenHands/releases.atom
- AutoGPT v0.12.1｜https://github.com/Significant-Gravitas/AutoGPT/releases/tag/v0.12.1
- Dify Releases｜https://github.com/langgenius/dify/releases.atom
- LlamaIndex Releases｜https://github.com/run-llama/llama_index/releases.atom
- AutoGen Releases｜https://github.com/microsoft/autogen/releases.atom
- MetaGPT Releases｜https://github.com/FoundationAgents/MetaGPT/releases.atom
- SuperAGI Releases｜https://github.com/TransformerOptimus/SuperAGI/releases.atom
- Google Workspace：Simplifying agent access…｜https://workspaceupdates.googleblog.com/2026/11/mcp-servers-cli-standardized-usage-tiers-now-available.html｜2026-11-24
- Google Workspace MCP 配置｜https://developers.google.com/workspace/guides/configure-mcp-servers｜Last updated 2026-11-28
- Google Workspace form elicitation｜https://developers.google.com/workspace/guides/mcp-elicitation
- Google Workspace MCP 安全｜https://developers.google.com/workspace/guides/configure-mcp-security
- Google Workspace CLI｜https://developers.google.com/workspace/guides/workspace-cli
- AWS EMA / ID-JAG｜https://aws.amazon.com/blogs/security/secure-agentic-access-to-aws-with-enterprise-managed-authorization/｜2026-11-25
- Snap MCP Gateway｜https://eng.snap.com/mcp-gateway｜发布 2026-11-23T20:44Z
- MCP Inspector Releases｜https://github.com/modelcontextprotocol/inspector/releases.atom｜2.17.0/1.0.7
- MCP Registry Releases｜https://github.com/modelcontextprotocol/registry/releases.atom｜v1.8.16–v1.8.21
- MCP 仓库 commits｜https://github.com/modelcontextprotocol/modelcontextprotocol/commits/main.atom
- Google Mirror Dimension｜https://blog.google/security/mirror-dimension-for-agents/｜2026-11-24
- Greptile TREX｜https://www.greptile.com/blog/trex-computer-use｜2026-11-23
- Perplexity Pro weekly Computer｜https://www.perplexity.ai/hub/blog/perplexity-pro-now-includes-weekly-computer-usage｜2026-11-25
- Perplexity Time Machine｜https://www.perplexity.ai/hub/blog/freeze-the-web-with-perplexity-time-machine｜2026-11-25
- OpenAI News｜https://openai.com/news/
- ChatGPT Release Notes｜https://help.openai.com/en/articles/6825453-chatgpt-release-notes
- Anthropic Computer Use 文档｜https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool
- Google Blog RSS｜https://blog.google/rss/
- Manus Blog｜https://manus.im/blog
- Kimi / Moonshot｜https://moonshot.ai/news
- AutoGLM / 智谱｜https://www.zhipuai.cn/
- Microsoft ARTEX｜https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/｜2026-11-25
- Harvey Tenet｜https://www.harvey.ai/blog/applying-the-harvey-tenet-training-recipe-to-us-open-weight-models｜2026-11-24
- E2B Releases｜https://github.com/e2b-dev/E2B/releases.atom｜2.66.0
- OSWorld commits｜https://github.com/xlang-ai/OSWorld/commits/main.atom
- τ²-bench Releases｜https://github.com/sierra-research/tau2-bench/releases.atom
- arXiv API｜https://export.arxiv.org/api/query?search_query=all:agent+AND+submittedDate:[202611221600+TO+202611291600]
- Sierra Series F｜https://sierra.ai/blog/series-f-30b｜2026-11-23（边界：公司战略）

### 9.4 冻结声明

本母稿冻结于 2026-11-30（Asia/Shanghai）。窗口内事实以已读原文为准；窗外材料已标「背景，非本周」；未取得项均记录已试入口，不写作「没有发布」。读者稿只保留读者需要的内容，覆盖统计、证据等级与入口失败细节留在本文件与 `status.md`。
