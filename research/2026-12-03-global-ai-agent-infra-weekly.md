# 全球 AI Agent 基础设施研究周报 · 第 24 期（冻结母稿）

- 运行日：2026-12-03（周四，Asia/Shanghai）
- 本期窗口：**2026-11-26 00:00 ~ 2026-12-02 24:00 CST**（= 2026-11-25 16:00Z ~ 2026-12-02 16:00Z）
- 期号：第 24 期｜上期：第 23 期（2026-11-26，窗口 11-19~11-25，主线「Agent 出网，先过企业的门」）
- 缺期说明：第 20 期（2026-11-05）仍缺，不补做、不扩窗、不改号。
- 证据级：A 可核原始事实｜B 具名披露｜C 有限独立佐证｜D 欠证/争议。等级只在本文件与 status 出现。
- 口径：全文「本周」只指上述区间；所有时间戳换算为 CST 后判归属，并保留原始时间戳；窗外一律标「背景，非本周」。AWS What's New 页面显示的「Posted on」是美国太平洋日期（仅日期级），本报告以页面内嵌 `postDateTime` / RSS `pubDate`（UTC 时刻）判归属。
- 取证：WebSearch 本环境 403 不可用；全部条目来自一手 URL 直取（releases.atom / CHANGELOG raw / npm·PyPI JSON / What's New / 官方文档 / News Blog RSS）。

---

## 摘要（给编辑，不直接进读者稿）

**本期主线：Agent 先拿到自己的身份，裁决再搬到 agent 之外。**

上期的问题是「治理执行点搬到哪」，答案是既有的网关与身份目录；本周 AWS 补上了那个被跳过的前提——门凭什么认出是哪一个 agent。五条一手证据在同一周出现：

1. **IAM agent and workload identity（Preview）**（12-01 16:00 CST）：平台替工作负载做 attestation，身份作为 role session 的附加物签发，角色决定能做什么，身份说明是谁在做。
2. **AWS Greenlight（Preview）**（12-01 16:00 CST）：政策被编成确定性规则，批准后在 agent 之外执行；官方博文直接写出「规则要落到对的 agent 上，所以给每个 agent 一个身份」。
3. **AgentCore policy 第三方护栏 GA + Cedar 匹配 agent 身份（Preview）**（12-02 00:00 CST / 月级）：检测归厂商、裁决归客户策略，策略可按 `subject` / `issuer` 匹配单个 agent。
4. **Agent Registry fleet view（GA）**（12-02 00:00 CST）：每条 agent 记录显示其 workload identity，支持一键隔离、发现策略与风险审批。
5. **凭证与身份被刻意拆开**：Credential Broker（11-29 16:00）、Credential Daemon（12-01 16:00）、TIP 扩到数据面（11-30 02:00）。

同一周，harness 层在用自己的方式回答同一个问题：OpenClaw 2026.12.1 把授权改成「准入时校验一次，撤销只对后续请求生效」；OpenAI Agents SDK 0.26.2 修了「审批默认值变化后重跑此前被拒绝的工具调用」；pydantic-ai 用「authority」决定哪些文件能进模型上下文。

一句话判断：**「agent 是谁」从 role 的附属变成可被策略、注册表、规则引擎与沙箱统一引用的独立原语；代价是撤销语义变成「只管下一次」，以及一堆 Preview。**

---

## §0 主线专题：Agent 拿到身份，裁决移到身外

### 0.1 判断

上期四家云厂把 agent 流量交给既有的网关与身份目录，但没有回答一个前提问题：门怎么知道眼前是哪一个 agent。那时的答案仍是「共用一个 role session + 一段 TIP context」。本周 AWS 把这一环补上：**身份由平台 attestation 签发、作为 role session 的附加物、以 SPIFFE 标准出网**，然后让同一个身份被策略引擎（Cedar）、注册表（Agent Registry）、规则引擎（Greenlight）和沙箱（Strands Box）引用。

对架构负责人的含义：过去写在网关上的「agent 能不能调这个工具」，现在可以写成「**哪一个** agent 能调」；但身份与授权的生命周期并不对齐——撤销一个权限不会中断已准入的运行，身份只在组织内传播。设计 runbook 时要把这两条写进去。

### 0.2 五条一手证据与机制

**（1）IAM agent and workload identity（Preview）——身份是 role session 的附加物（A）**

- 事实：12-01 16:00 CST（RSS pubDate 2026-12-01T08:00:00Z）IAM 新增「agent and workload identity」，为每个非人调用方签发可验证身份；新资源类型 `workload-identity-provider`（可账号级或组织级）与 `workload identity template`；Preview 期间全部商业 Region 可用、不额外收费（X.509-SVID 需自带 AWS Private CA）；支持 EKS（Pod Identity Agent add-on ≥ v1.5.0-eksbuild.3）、AgentCore runtime、AgentCore Gateway。
- 机制：**attestation 由平台完成，而不是工作负载自报**——EKS 控制面上报 cluster / namespace / service account / pod，AgentCore 控制面上报 runtime name / ID / version / session ID；STS 按模板上的 attestation policy 校验，匹配则生成签名 context，服务再 `AssumeRole` 带上该 context。原句：「The identity adds to an IAM role session. It doesn't replace the role. The role defines what the workload can do, and the identity says which workload is using the role.」
- 凭证形态：IAM role session（策略用 `aws:OriginIdentity/Subject` 与 `aws:OriginIdentity/Issuer` 匹配）、JWT-SVID（每个 SPIFFE provider 两把 IAM 托管签名密钥，relying party 用 JWKS 验签）、X.509-SVID（mTLS）。EKS 上走标准 Pod Identity 凭证，SDK 不改代码。
- 与 TIP 的关系：「A role session carries one or the other, not both.」条件键在跨 role 假设时原样传递，**只在同一 AWS Organization（或独立账号内）传播，出组织即丢弃**。
- 命名与粒度：Provider scheme 为 SPIFFE 或 NONE；身份粒度可为 service account、agent runtime 或单个 runtime session；组织级 provider 用 path prefix（如 `retail/payments`）分配给成员账号。

**（2）AWS Greenlight（Preview）——规则在 agent 之外执行（A 宣布 / B 能力自述）**

- 事实：12-01 16:00 CST What's New；12-02 01:52 CST News Blog《AWS builds for more ambitious agents》给出机制与衔接。7 个 Region；以 Kiro 的 power 与 Claude Code、Codex 的插件形式提供；「It deploys policies to Amazon Bedrock AgentCore Gateway and Strands Box」。
- 机制：政策与规程 → 自动推理找规则间的缺口与冲突（包括可能让 agent 做出非预期动作的权限组合）→ 客户批准 → 确定性规则在 agent 之外逐动作检查（「even when the agent makes a wrong decision」）；agent 接入新工具与数据后，Greenlight 从最新 traces 提议更新规则。每个 agent 从「只有你批准的工具与网络访问」的安全默认起步。
- 与身份的衔接（News Blog 原句）：「Those rules need to apply to the right agent. New AWS IAM for agents gives each agent an identity of its own, building on existing IAM roles and policies, so customers can define agent access and see which actions it has taken.」

**（3）AgentCore policy——检测归厂商，裁决归客户（A）**

- 事实：第三方护栏 GA（12-02 00:00 CST）：Check Point Lakera Guard、Netskope AI Guardrails、Rubrik Agent Cloud、SentinelOne Prompt Security、Zscaler AI Guard（CrowdStrike coming soon）；除 GovCloud 外全部 AgentCore policy 区域。
- 机制：provider「returns a detection result」，「AgentCore policy applies the customer's policy to make the final decision」；「Enforcement happens outside the agent's code」；provider API key 存 AgentCore Identity；「A check that can't return a result fails closed, and the request is denied」；流式响应支持 `interruptOutput` / `redactOutput` / `redactInput`。Preview：「Policy: Match agent and workload identity」——Cedar 策略里 IAM principal 带 `originIdentity`，可按 `subject` / `subjectType` / `issuer` 匹配单个 agent（「even when several agents share an IAM role」）。后两项只在 AgentCore 发布说明 December 2026 节，**无日级锚点**。

**（4）Agent Registry fleet view（GA）——注册表拿到执行权（A）**

- 事实：12-02 00:00 CST。fleet view 给平台管理员跨组织的 agent 清单，新增 Amazon Quick、EKS（用保留 label 声明）、AWS DevOps Agent 上的 agent；经 Continuum 集成可显示 EKS 上的 shadow agents（preview，未注册却像 agent 的工作负载）；每条记录显示其运行的 workload identity（IAM Workload Identity，preview）与成本（preview）；管理员可写入组织自有风险数据并用于审批流；对 AgentCore Runtime agent **一键隔离**（终止运行中会话、拒绝新会话直至恢复）；discovery policies 决定哪些团队能发现哪些 agent。
- 机制：注册表从目录变成四个执行点的汇合处——准入（风险数据 → 审批）、隔离（`QuarantineRegisteredWorkload`，EventBridge 通知）、发现授权（entitlement-based discovery，preview，月级：按调用方属性决定返回哪些已批准记录）、成本（cost-stamped spans 经 CloudWatch Logs centralization rule 跨账号聚合）。

**（5）凭证与身份拆开（A）**

- **IAM Credential Broker**（public preview，11-29 16:00 CST）：代 AWS 上的工作负载获取、缓存、保管出网到外部系统的 OAuth token（client credentials / authorization code / token exchange）与静态 API key；「Credential Broker doesn't issue credentials」；secret 存 Secrets Manager；代表用户行事时 role session 必须带 TIP context，Broker 从 context 派生稳定的终端用户身份；文档明确「Building agents on Amazon Bedrock AgentCore? Keep using AgentCore Identity」。
- **AWS Credential Daemon**（preview，Apache-2.0 开源，12-01 16:00 CST）：本地守护进程把 AWS 凭证与第三方 secret 封存在硬件密钥下，agent 按名取凭证、内联 scope-down 策略，「so they are never placed in a sandboxed agent's environment」。
- **TIP 扩到数据面**（11-30 02:00 CST）：支持 IAM federation（Okta / Entra ID / Ping）登录的用户；SageMaker、Lake Formation、Glue、EMR、Redshift、MWAA Serverless、S3 Access Grants 七个服务新增；「That identity can't be changed during the session, and it carries through role and service hops」；既有权限不变。
- **AWS Sign-In 企业托管授权（EMA）**：用 ID-JAG 换最长 1 小时 access token，再 assume 指定 IAM role；可配置 Kiro、Codex CLI、Claude。**披露日未取得**（文档无日期，窗内 What's New 无独立条目）。

### 0.3 与上期的对照：从「门在哪」到「门凭什么认人」

| 维度 | 上周（第 23 期） | 本周（11-26 ~ 12-02） | 变化 |
|---|---|---|---|
| 身份输入 | IAM role session + TIP context；Entra Agent ID；Agent Registry 的 Agent Identity | IAM workload identity（SPIFFE），role 与身份分离，`aws:OriginIdentity/*` 被策略 / CloudTrail / Cedar / Registry 统一引用 | 新出现：身份成为独立原语 |
| 裁决位置 | WAF 规则组、APIM、Agent Gateway、Azure Policy | Greenlight（规则引擎）、AgentCore policy（检测/裁决分离）、Strands Box（会话内进程）、Agent Registry（准入/隔离） | 延续并加深：从网关扩到规则引擎、注册表与沙箱 |
| 撤销语义 | 运行中会话保持旧策略，发新版本才生效 | 一键隔离终止运行中会话；但 Cedar / 身份只在组织内传播；harness 层「撤销只对后续请求生效」 | 更强（隔离）也更明确（不中断已准入运行） |
| 凭证 | 工具凭证在 gateway 注入 | 三层分工：能验 JWT 用 outbound federation；只认 OAuth/API key 用 Credential Broker；本地 agent 用 Credential Daemon | 新出现：凭证不进 agent 环境 |
| 生效状态 | WAF GA；Foundry 部分 preview；IETF 草案 | 身份、Greenlight、Broker、Daemon、Cedar 匹配均为 Preview；policy 3P 与 fleet view 为 GA | 可用面仍以 Preview 为主 |
| 谁在推进 | Microsoft、AWS、Google 三家 | AWS 单边；Microsoft 与 Google 窗内无对等发布 | 从三足变成单边 |

### 0.4 Harness 侧在回答同一个问题（A）

- **OpenClaw 2026.12.1**（12-02 13:55 CST）：约 30 条改动统一为「Checks runtime and HTTP session authority once when a request starts so active streams, tool invocations, and model selections finish cleanly while revocations apply to subsequent requests」，并移除 agent runs、sessions、approvals、MCP sign-in、plugins、skills、sandbox containers 等路径的 mid-run 重检。保留的约束：排队的、计划的、重放的、恢复的保存请求在启动时仍须持有创建时的 grant（防止被降级为只读的用户启动写、admin 或 cron 工作）；「Stops scheduled cron and hook runs from starting when access admission fails instead of running with partial fallback scope」。
- **OpenAI Agents SDK 0.26.2**（12-02 02:47 CST）：安全修复「preserve per-call decisions when changing tool approval defaults」，致谢披露者指出「the risk of running a previously rejected tool call after a change to the tool's approval default」；0.26.2 每次保存写 schema 1.26，0.26.1 在执行前拒绝 1.26 checkpoint，需先升 reader。
- **pydantic-ai 2.75.0 / 2.77.0**（11-26 02:21 / 11-28 07:32 CST）：低于 `'operator'` authority 的工作区文件、skill 与子 agent 定义不再进入模型上下文；durable run 在启动时记录每个定义文件的 realpath。
- **Claude Code 2.1.333**（12-01 03:04 CST）：mods 获得 `session.load` veto（`/resume`、`/clear`、`/branch`、`/rewind`）、文件与存储的 compare-and-set、工具 trait；内建功能改写为 plugins，`/plugin` 显示组织设置锁定项。
- 跨对象判断：三家都在处理「运行中途权限变了怎么办」。云层的选择是「准入后不重检 + 一键隔离兜底」，harness 层同样选了「准入时校验一次」。对安全团队的含义一致：**撤销不是中断**，需要中断就调用隔离接口。

### 0.5 责任切分：平台保证「认得出」，客户保证「写得对」

| 事项 | 平台负责 | 客户负责 |
|---|---|---|
| 身份签发 | attestation、签名、续期、SPIFFE 出网 | 设计身份粒度（service account / runtime / session）与命名方案 |
| 规则 | Greenlight 找缺口与冲突、提议更新 | 批准规则；把规则绑到对的 agent |
| 裁决 | policy 执行、fail closed、决策进 CloudWatch | 写 Cedar 策略；选检测器；承担 provider 不可用即拒绝的后果 |
| 凭证 | Broker 代取与缓存；Daemon 封存 | 决定哪些工具用共享凭证、哪些按用户委托 |
| 撤销 | 隔离 API 终止会话 | 决定何时调用；接受已准入运行不中断 |
| 审计 | CloudTrail 记 `CreateOAuth2Token`、`AssumeRole` 的 `onBehalfOf` | 把身份写进日志与账单维度 |

### 0.6 这一层挡不住什么（本周的反面证据）

- **身份不等于隔离**：Claude Managed Agents on Amazon Bedrock 文档写明 tool runner 以 OS 用户直接执行每条 bash，「with no sandbox around the command」——模型跑的命令能读 tool runner 文件、用它的凭证。身份层能回答「是谁做的」，不能阻止它做。
- **身份粒度出现回摆**：AgentCore harness connections（preview，11-30 01:00 CST）用「a shared credential such as an API key or personal access token」换接入成本，与 Credential Broker / TIP 的按用户委托方向相反。
- **「同意一次」的失效面仍在**：AWS Security Bulletin 2026-206（12-02 08:12 CST）给 Language Servers for AWS 修了五个 CVE，其中两个是 MCP consent：fingerprint 未覆盖合并进启动配置的全部环境变量与 header，以及「accepted either the configuration fingerprint or the workspace instead of requiring both」；修复版 1.78.0 / 1.71.0 / 1.81.0 / 1.81.0 / 1.74.0，无 workaround。
- **边界仍是组织**：身份与 TIP context 出组织即丢；Continuum for agents（gated preview，12-01 16:19 CST）能跨 AWS / Azure / GCP 发现 agent 并记录其身份，但发现不等于治理。
- **沙箱自身的修正**：据 AWS Security Bulletins RSS 条目标题（仅标题，未读正文），Strands Box 的 macOS 逃逸修正（CVE-2026-141517）发布于 **12-03 04:15 / 05:36 CST，窗外**，作背景不计入本周；它是 Strands Box preview 发布次日的事，评估时应等修正后的版本。
- **标准侧仍是个草案**：IETF OAuth WG 窗内四条均为个人草案——`draft-correa-oauth-aat-flow-labels-02`（12-02，工具级 taint / clean_only 标签）、`draft-mcguinness-oauth-actor-profile-02`（11-26，委托 actor 的统一表示）、intent-token -03（11-30）、delegation-revocation -01（11-28）。日期级 UTC，非 WG 文件。

### 0.7 与上期主线的关系

上期把执行点搬到 agent 之外，留下「门凭什么认人」的空缺；本周用身份补上，并把执行点从网关扩到规则引擎、注册表与沙箱。两句可以连起来读：**上周是「出网先过门」，本周是「过门先亮证」**。两期共同的前提没变——托管不等于免运维：身份粒度、规则内容、撤销时点仍然由客户决定。

---
## §1 模块 1 · Harness / Agent OS

### 结论

1. **OpenClaw 一周 5 个正式版 + 4 个 beta**：v2026.10.34（11-26 09:37 CST）是 gateway-only 的「extended-stable」通道补丁（官方称等同 LTS），2026.12.1（12-02 13:55 CST，3,184 PR）把授权改成「准入时校验一次」、把子 agent 完成结果与所有权的跨重启保留做实、cron 并发从默认 8 动态扩到 16。
2. **harness 成为可替换的引擎**：OpenAI Agents SDK v1.0.0-alpha.3 根命名空间默认运行内嵌 Codex，旧 Python loop 退到 `openai_agents.classic`；OpenClaw 12.1 在模型下拉里直接选 OpenClaw 或 Codex harness；Strands 仓库更名 `harness-sdk`，harness 与 SDK 分包；AgentCore harness 支持 Ergo。SDK = 宿主、harness = 引擎、宿主云 = 第三个变量。
3. **可恢复 harness 的第一批安全债到期**：OpenAI 0.26.2 修「审批默认值漂移后重跑被拒调用」；pydantic-ai 用 authority 与启动时 realpath 记录回答「运行中文件/权限变化」；Claude Code 2.1.333 / 2.1.334 把 mods 做成可 veto 会话加载、可 CAS 写文件的控制流扩展点。
4. **破坏性默认值**：OpenClaw 12.1 beta.4 移除 GBrain 捆绑适配器、beta.2 `setup --baseline` 不再写 starter 文件、Email triggers 默认收紧、Tool Search 下网页结果不再截到 20,000 字符；OpenAI alpha.3 无 `agents` 别名；Claude Code compaction 不再重附文件/下载/保存的工具结果；Strands harness `manage_background_task` 默认开。

### 状态表

| 对象 | 窗口内状态 | 版本 / 日期（CST） | 证据级 | 周环比 |
|---|---|---|---|---|
| OpenClaw | 有动态（5 正式版 + 4 beta） | 10.34：11-26 09:37；12.1-beta.1：11-28 08:21；11.11：11-29 08:48；11.12：11-29 13:53；12.1-beta.2：11-30 02:58；12.1-beta.3：12-01 05:45；11.13：12-01 09:34；12.1：12-02 13:55；12.1-beta.4：12-02 23:33 | A | 延续（3+1 → 5+4） |
| OpenAI Agents SDK | 有动态 | 0.26.1：12-01 02:58；0.26.2：12-02 02:47；1.0.0-alpha.3：12-02 16:37 | A | 延续（alpha 走向明确） |
| Anthropic Claude Code | 有动态 | 2.1.333：12-01 03:04；2.1.334：12-02 02:55（2.1.335 为 12-03，窗外） | A | 延续 |
| Anthropic Agent SDK / Platform | Platform 有条目（11-30、12-01，仅日期级）；TS SDK 0.3.333 / 0.3.334；Python SDK 最新 0.2.189（窗外） | — | A / 机制未取得 | 延续 |
| LangGraph / LangChain | 补丁级 | langgraph 1.2.25：12-01 23:43；cli 0.4.44：11-26 04:52（BYOC data plane 只需 API key）；0.4.45：12-02 04:56；langchain-core 1.8.5 | A | 延续 |
| Google ADK | Python 静默；Java 1.16.0（12-01 00:43）workflow 节点 isolation scopes、TASK/CHAT 子 agent 模式 | — | A | 新出现（Java 线） |
| Microsoft Agent Framework / SK / AutoGen | 无窗内发布；GitHub releases.atom 本期可读（上期连续两期 404） | python-1.26.0（11-13）、dotnet-1.28.0（11-09）均窗外 | A | 静默持续 |
| Databricks Mosaic Agent | 无 agent 条目；月档页已按日列条目 | 11 月页 11-30 两条、12 月页五条均非 agent 框架 | A | 静默持续 |
| CrewAI / Dify / pydantic-ai / Strands | CrewAI 1.15.46（11-30）、1.15.47（11-30）；Dify 静默（v1.20.0 11-18）；pydantic-ai 2.75.0 / 2.76.0 / 2.77.0（11-26 02:21 / 11-27 07:49 / 11-28 07:32）；Strands harness 0.6.0 三语言（11-28 06:18）、Rust SDK/Harness 0.1.0（12-01 10:48） | — | A（Strands 机制 D） | 延续 / 新出现 |

**OpenClaw 终态行**：有动态（5 个正式版 + 4 个 beta 均在窗内），无迁出或更名，覆盖行保留。

### 深拆 1：OpenClaw 2026.12.1——准入式授权、跨重启结算、Code Mode 毕业（A）

- **做了什么**：12-02 13:55 CST 发布（API published_at 2026-12-02T05:55:13Z；atom `updated` 19:20Z 是后续编辑）。3,184 PR、280 直接提交、180 贡献者。头条：多步动作合并执行且保留审批/权限、长命令运行中可 steering；不再每条消息加载所有已连接应用的说明（Tool Search），网页/分页结果用模型完整预算；Templates 打包 agent 指令、skills、插件、日程（不含聊天/记忆/凭证）。
- **怎么做到的**：授权改为「准入时校验一次」（约 30 条同模式改动，见 §0.4）；「Preserves in-flight subagent completion results and their ownership across Gateway restarts」；被中断的计划任务仍归 cron 调度器所有；cron 默认 8 个并发之上动态加到 16（需 ≥ 1 GiB 空闲内存），provider-aware backoff；Git 安装改用 prepared releases + resident launcher，包替换为原子路径交换，失败步骤记为「owed update steps」由后续 `update repair` 补做；Lean Gateways 按 worker 内存预算准入；Code Mode / Tool Search / Templates 出 Labs；MCP OAuth 可在 Gateway 运行中 `openclaw mcp login/logout`，新增可选 `allowLocalMcpTool` 策略回调；trusted-proxy 新增 Cloudflare Access JWT 校验。
- **意味着什么**：对自托管运维，升级要预留 schema 迁移与原子交换窗口；「准入后不重检」要求安全团队把隔离接口写进 runbook。对竞争格局，模型下拉框里出现 harness 选项，等于承认同一模型可以跑在不同 harness 上。
- **破坏性 / 默认值**：GBrain 捆绑适配器移除（需改作通用 MCP server）；`setup --baseline` 不再写 starter 文件、不初始化 Git；Email triggers 要求认证发件邮箱与 allowlist 一致；网页结果 20,000 字符上限移除（token 成本可能上升）；跳过 pre-migration 备份时无法回滚、只能 fix-forward。
- **来源**：GitHub Release v2026.12.1｜https://github.com/openclaw/openclaw/releases/tag/v2026.12.1｜全文；CHANGELOG raw｜https://raw.githubusercontent.com/openclaw/openclaw/main/CHANGELOG/2026.12.1.md｜全文（689KB，按节抽取）。

### 深拆 2：OpenClaw v2026.10.34——「extended-stable」LTS 通道（A）

- **做了什么**：11-26 09:37 CST 发布（published_at 2026-11-26T01:37:32Z，**本期窗内**；上期按上期窗口记为窗外，本期复核转正）。Release 原句：「This is a gateway-only `extended-stable` release, which is our current equivalent to LTS.」129 个 in-range PR（v2026.10.33..3656180a），只含核心 npm 包与 Gateway Docker 镜像，不发原生应用；CHANGELOG 目录下无对应文件。
- **怎么做到的**：从 10 月底的代码线向后移植安全/可靠性修复与新模型支持，不引入 11.x 新功能；补丁内容延续会话连续性语义（deliver ready child results without waiting、resume saved requests when transcript metadata advances、channel token 改走 secret store）。
- **意味着什么**：出现一条可以「月级不动」的生产通道；LTS 的补丁节奏、支持期限、安全公告渠道正文均未给出（本次未取得）。
- **破坏性**：MiniMax M2 退役（显式选 M2 需切换）。
- **来源**：https://github.com/openclaw/openclaw/releases/tag/v2026.10.34｜正文全文（经 API body，12,819 字符）。
- 另：11.11（11-29 08:48）、11.12（11-29 13:53）、11.13（12-01 09:34）三个补丁版都在围绕「重启 / 恢复 / 结算」打补丁——11.12 把崩溃前的子 agent 运行结算为 failed 并通知父 agent；11.13 修「重启恢复把结果归到错误的执行」。

### 深拆 3：OpenAI Agents SDK v1.0.0-alpha.3——根命名空间默认跑 Codex（A）

- **做了什么**：12-02 16:37 CST（2026-12-02T08:37:55Z）。原句：「`from openai_agents import Agent, Runner` now selects Codex. The wheel includes the compiled engine.」「Unlike alpha.2, this release uses the openai_agents namespace and always runs Codex from the root API. There is no `agents` alias or provider switch at the root.」GitHub-only 预发布：4 个平台 wheel + SHA256SUMS，不上 PyPI。
- **怎么做到的**：上期 alpha.1 内嵌 Codex Core（rust-v0.166.0，PyO3）；alpha.3 把内嵌引擎放到包根，原 Python loop 整体搬到 `openai_agents.classic`。迁移指引：「Code and saved conversations do not migrate automatically.」
- **意味着什么**：OpenAI 把「Agents SDK」定义为「Codex harness 的 Python 宿主」而非轻量 agent loop 库；v1 不是升级而是换运行时。与 Claude Agent SDK 内嵌 Claude Code loop、OpenClaw 可切 Codex harness 对照，三家在「SDK = 宿主，harness = 引擎」上收敛。
- **破坏性**：是（v1 根命名空间语义反转；alpha.2 → alpha.3 取消 `agents` 别名与根级 provider switch；不上 PyPI）。
- **来源**：https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.3｜正文全文（主控 17:20 CST 复核原句）。

### 深拆 4：Claude Code 2.1.333 / 2.1.334——mods API 成型（A）

- **做了什么**：npm `time`：2.1.333 2026-11-30T19:04:51Z、2.1.334 2026-12-01T18:55:49Z。mods（插件内 JS 扩展）：`$.session.load` 可 resume / clear / branch / rewind，`session.load` 事件 mod 可 veto；`$.fs.stat` 返回 `version`，`$.fs.write/remove` 接受 `ifVersion`（CAS）；`$.tool.register` 的 trait（read-only、concurrency-safe、destructive、runs-code）；`$.session.waitUntil` 让 `claude -p` 退出前等 mod 注册的工作最多 30 秒；`/plugin` 新增 Built-in tab 显示组织设置锁定项。2.1.334：`claude gateway --check config`、self-hosted runner `--health-host`、`modelPricing` 加 `cacheWrite5m/1h`。Code Mode 修复 5 条（含「Agent stalled」、OTel 会话可用）。Compaction 变更：不再重附文件/下载/保存的工具结果；auto-compact 在多数 1M 模型上改为约 400K（rolling out）。
- **怎么做到的**：harness 自身功能被改写为 built-in plugins/mods，于是 `/plugin` 能按组织设置锁定；CAS 原语与会话加载 veto 把 mods 从 UI 装饰提升为可参与 harness 控制流的扩展点。
- **意味着什么**：企业扩展第一次拥有与 OpenClaw 插件 hooks 同级的控制面原语；治理团队可以关掉 harness 的某个内建行为。
- **破坏性 / 默认值**：mods 匹配 `/compact` door `command` 的会坏；`--allowedTools`/`--tools` 多值列表会中止启动；compaction 不再重附文件；auto-compact 阈值变化。
- **来源**：https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md｜2.1.333–2.1.334 两节（76.9KB，551 条）；npm registry `time`。

### 深拆 5：pydantic-ai 2.75–2.77 / Strands harness-sdk（A；Strands 机制 D）

- **pydantic-ai**：2.75.0 低于 `'operator'` authority 的工作区文件不再进入 instructions；2.77.0 ConversationStore 新增 SQLite / Postgres / MongoDB 后端，`compact_history()` 钩子 + `RunContext.request_compaction()`，子 agent 定义文件低于 `'operator'` authority 不加载；durable run 启动时记录定义文件 realpath，升级前要让在途 run 结束或用 Temporal worker versioning。破坏性：`read_file` offset 改 1-indexed、`result.conversation` 语义变化、`Skills` 默认跳过缺失目录。
- **Strands**：`strands-agents/sdk-python` 301 到 `strands-agents/harness-sdk`；harness（py/ts/cli/rust）与 SDK 分包；两条 `!` 默认值变化（`manage_background_task` 默认开、context-manager 的 stash 改名 archive）；commit 标题级：Dogwood authorization handler、per-model usage 与成本估算插件。PR 正文未读，机制未取得。
- **来源**：https://github.com/pydantic/pydantic-ai/releases/tag/v2.77.0｜Atom content 前 3.5k ×3；https://github.com/strands-agents/harness-sdk/releases｜atom content。

### 模块洞察

- **评估 Harness 时要分开问三个变量**：模型厂商、harness 厂商、宿主云。本周 OpenAI（SDK 根 = Codex）、Anthropic（Managed Agents 落 Bedrock）、AWS（AgentCore harness 支持 Ergo）、OpenClaw（harness 下拉）各自把三者解耦了一次。
- **「准入时校验一次」正在成为默认授权模型**：OpenClaw 明写，OpenAI 0.26.2 与 pydantic-ai 从漏洞与文件加载两侧给出同一结论。代价是撤销只管下一次，评估表要新增一列「撤销是否中断运行」。
- **发版节奏分层**：OpenClaw 用 LTS 通道对冲每周多版的节奏；Claude Code 的 `stable` dist-tag 仍指 2.1.332 而 `latest` 已到 2.1.335；OpenAI 1.0 走 GitHub-only。生产 pin 要选通道，不只是选版本号。

---

## §2 模块 2 · Runtime / Session / State

### 结论

1. **AWS 把 AgentCore Runtime 的「会话容器」补成可独立选择的开关**：x86_64 架构（11-30 00:00 CST，创建后不可变、默认 ARM64、14 区域）、Strands Box 会话内策略沙箱（12-02 00:00 CST，preview）、EFS / S3 Files 在 PUBLIC 模式挂载（11-30 04:05 CST，preview，默认关闭、IAM 授权、同 Region）。上期「只能记月级」的问题对这三条解除；nested virtualization、G7 GPU、S3 bucket mount、`GET /ping` 仍是 11 月月级。
2. **上期记为「窗外 4 小时」的 Lambda MicroVM 编排本期确认落窗**：What's New 页面内嵌 `postDateTime: 2026-11-25T20:00:00Z` = 11-26 04:00 CST（页面「Posted on: Nov 25, 2026」是太平洋日期）。durable functions 把每个 MicroVM 任务当 durable operation（checkpoint、重试、刷新 token），workflow 最长一年，developer preview。
3. **Anthropic 把 Managed Agents 的 agent loop 放进 Bedrock、把工具执行留在客户账号**：12-01 Claude Managed Agents on Amazon Bedrock beta——仅 IAM role 可调用，14 区域，`bash`/文件工具跑在客户账号的 AgentCore Runtime（每会话一个容器）或自托管 machine，preview 期无附加费，「no sandbox around the command」。
4. **沙箱会话长出事件契约**：Vercel Sandbox 的 started / expiring / stopped webhooks（12-01，名单外纳入）、Foundry Session compute preview API、AgentCore payments 的 payment intent——续命、收尾、计量从轮询变成推送。
5. Google Runtime 连续第三周静默；Microsoft 只有 Foundry 概念页更新；国内三家窗内无 runtime 机制条目。

### 状态表

| 对象 | 窗口内状态 | 版本 / 日期（CST） | 证据级 | 周环比 |
|---|---|---|---|---|
| AWS AgentCore Runtime | 有动态（x86_64 / Strands Box / EFS+S3 Files PUBLIC） | 11-30 00:00 / 12-02 00:00 / 11-30 04:05 | A | 延续（月级 → 日级） |
| AWS AgentCore payments | 有动态 | 11-30 01:00 | A | 新出现 |
| AWS Lambda MicroVM × durable functions | 有动态（本期确认在窗） | 11-26 04:00 | A | 延续（上期窗外背景 → 正式条目） |
| AWS Durable Execution SDK JS | 3.2.0（`StepSemantics.AtLeastOnceAsync`，默认仍 AtLeastOnce） | 11-27 08:07 | A | 新出现 |
| Anthropic Claude Managed Agents on Bedrock | 有动态（preview） | 12-01（Anthropic release notes，仅日期级）；AWS What's New 12-02 00:00 | A | 新出现 |
| Amazon WorkSpaces 人机协作 | 有动态（preview，us-east-2） | 11-29 18:00 | A | 延续 |
| Microsoft Foundry Hosted Agents | 概念页 `updated_at` 12-01 07:13；Session compute how-to ms.date 11-24（上期窗口，本期首次写入） | — | A（新增段落归因 D） | 降温 |
| Google Vertex Agent Engine / GEAP | 无 runtime 条目；11-30 仅 Agent Studio SSRF 安全更新（仅日期级） | — | A | 静默持续（第三周） |
| 阿里云百炼 / Model Studio | 发布记录窗内无条目（最新 11-24 知识库） | — | A | 降温 |
| 火山方舟 Managed Agents / CUA | 产品动态页更新停于 2026.11.19 15:29:28，公告分区仍 202610 | — | A | 降温 |
| Coze / 扣子 | 本次未取得（已试入口 7：`www.coze.cn/open/docs/*` 四路径均为落地页壳；`docs.coze.cn/` 本期可渲染但仅 8 个 doc_path、无 changelog；CozeLoop release notes updated 2026-06-24） | — | — | 静默持续 |
| 腾讯云智能体 / ADP | 窗内公告 7 条，ADP 相关 2 条：11-27 11:26 欠费停服及超额结算、11-30 15:44 混元旧模型下线 | — | A | 延续（计费线） |
| OpenClaw sessions/cron/Gateway | 见 §1 | — | A | — |
| E2B / Modal / Daytona | E2B 2.67.1 等补丁（12-01 01:41）；Modal 本次未取得（`modal.com/docs/guide/changelog` 与 `/docs/changelog` 均 404，另试 `.md` / `rss.xml` 变体均 404）；Daytona 本期可读（浏览器 UA 下 `daytona.io/changelog` 200），最新 0.231.0（11-07，仅日期级），窗内无条目 | — | A / 未取得 | E2B 新出现；Daytona 入口恢复 |
| AWS Nitro Sandboxes | 无窗内动态；机制可引 11-11 Compute Blog（背景）：EKS Auto Mode `runtimeClassName`、ECS Managed Instances `isolationMode`，「at no additional charge」，启动耗时原文无数字 | — | A（条款）/ D（耗时） | 静默持续 |
| Vercel Sandbox（名单外） | session lifecycle webhooks | 12-01（atom 2026-12-01T00:00:00Z；页面 Nov 30，仅日期级） | A | 新出现 |

### 深拆 1：AgentCore Runtime · Strands Box（Preview）——两层隔离、默认拒绝（A）

- **做了什么**：12-02 00:00 CST（RSS 2026-12-01T16:00:00Z）。每会话一个 microVM，microVM 内 Box 检查每个文件路径、命令、HTTP 请求与 MCP 工具调用是否合规；策略用 Dogwood（开源 agent 策略语言）写；放行的请求经 AgentCore gateway 出，工具凭证由 AgentCore identity 注入，「agent 永远不持有」；每次 allow/deny 决定记到 CloudWatch Logs；CLI 建项目时本地即用与生产相同的策略；`--containment private-vpc` 把 Runtime 放进无互联网路径的 VPC。
- **怎么做到的**：策略执行点从 agent 代码搬到 runtime 内的独立进程 + gateway；在 Box profile 里声明 agent 可达主机，CLI 把它们变成 Box gateway 上的 targets。Greenlight 可把策略部署到 Strands Box（§0.2）。
- **意味着什么**：出网面从 VPC 级细到 host + 路径 + 命令级。限制：仅 Strands agent、preview、区域未列明；macOS 逃逸修正于 12-03（窗外）公布，评估时等修正后版本。
- **来源**：https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-runtime-strands-box/｜全文摘要；AgentCore 发布说明「Runtime: Run agents in Strands Box (Preview)」。

### 深拆 2：AgentCore Runtime · x86_64 与 EFS / S3 Files PUBLIC 挂载（A）

- x86_64：`CreateAgentRuntime` 设 `cpuConfigurations`；省略则默认 ARM64；「The CPU architecture is immutable after creation」；仅 V2、14 Region。机制：microVM 会话按声明架构起快照，架构是快照的属性——已创建的 runtime 不能原地换架构。
- EFS / S3 Files PUBLIC：此前 AgentCore Runtime 容器与 Lambda MicroVMs 要先配 VPC；现在「no VPC configuration」；「off by default and limited to the IAM roles and users you grant permission to」；同 Region；无附加费。endpoint 类型页面未点名，不能推断走 VPC endpoint 或公网。
- **来源**：https://aws.amazon.com/about-aws/whats-new/2026/11/agentcore-runtime-x86-support/｜11-30 00:00 CST（postDateTime 2026-11-29T16:00:00Z）；https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-files-mount-agents-outside-vpc/｜11-30 04:05 CST。

### 深拆 3：AWS Lambda MicroVM × durable functions——MicroVM 任务 = durable operation（A）

- **做了什么**：11-26 04:00 CST（What's New 内嵌 `postDateTime: 2026-11-25T20:00:00Z`，B 组 curl HTML 核对，主控 WebFetch 复核页面与机制）。每个 MicroVM 跑一个任务，或开 MicroVM session 让多个任务共享文件与内存；一个 durable function 可并行编排多个 MicroVM；事件源 SQS / EventBridge；workflow 最长一年；developer preview，「do not use them for production workloads」；价格未提。
- **怎么做到的**：原句「It checkpoints progress, retries failed tasks, and refreshes MicroVM tokens as needed.」镜像内可选 worker library「receive tasks, send heartbeats, and report results」。配套 Durable Execution SDK Python `extensions-v0.1.0a1`（11-21 05:11 CST，窗外）已加入 `agentcore` / `agentcore_session` durable operation——durable function 作为上层编排器、下游执行环境可插拔（AgentCore Runtime、MicroVM）。
- **时间戳复核**：页面 Posted on: Nov 25, 2026 为太平洋日期；已试入口：What's New HTML、AWS Compute Blog feed（20 条内无此条）、Lambda 文档 changelog（301，页面已不存在）、11-24 周报 roundup（未收录）、PyPI（无独立包）。
- **来源**：https://aws.amazon.com/about-aws/whats-new/2026/11/lambda-durable-microvm/｜全文摘要 + HTML。

### 深拆 4：Claude Managed Agents on Amazon Bedrock——harness 在模型方、runtime 在云方（A）

- **做了什么**：API 与 Anthropic Managed Agents 对齐（`/anthropic/v1/`，SigV4），「Only IAM role credentials can call the API」；14 区域；`anthropic-beta: managed-agents-2026-04-01`；preview 期「no additional charge」。事件日按 Anthropic release notes 记 12-01（仅日期级）；AWS What's New 12-02 00:00 CST。
- **怎么做到的**：AWS 文档「Where each part runs」：API / agent loop / 会话历史 / 推理在 Bedrock 侧；`bash` 与文件工具在客户环境——AgentCore Runtime 托管沙箱（「each session gets its own container」，idle 15 分钟后可被替换）或自托管 machine；MCP 走客户的 AgentCore Gateway（session role）；tool runner 出站 TLS、不接受入站。
- **意味着什么**：与 Foundry Hosted Agents（loop 与工具都在 Microsoft 侧）是两种切分。采购问法：loop 在谁家、工具在谁家、文件跨轮保不保（本次未取得）、命令有没有沙箱（原文：没有）。
- **来源**：https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html｜全文；https://platform.claude.com/docs/en/release-notes/overview｜12-01 条目。

### 深拆 5：AgentCore payments / Vercel Sandbox webhooks / Foundry Session compute（A）

- **payments**（11-30 01:00 CST）：payment intent 从 create 到 capture 跟踪每笔购买，Stripe / PayPal / Amazon Pay 同一 API；买家在 AgentCore 托管的 widget 里批准商户/明细/总额，平台存「a signed record of that approval that the agent can't change」；INSTANT / FUTURE / SETUP；USD / EUR；5 区域；建议「Give your agent only the operations that create and track a payment, and move money from a separate checkout backend」。
- **Vercel Sandbox**：`sandbox.session.started` / `expiring`（默认超时前 1 分钟，可续期后再发）/ `stopped`（stop reason `requested | snapshot | timeout | exited | error`，带 `activeCpuDurationMs`、`networkTransfer`）；「An event can be delivered more than once」。签名校验细节未取得。来源：https://vercel.com/changelog/vercel-sandbox-adds-session-lifecycle-webhooks｜全文摘要。
- **Foundry Session compute（preview）**：每会话一个 `default` compute；preview REST 暴露 discovery / `:start` / `:logstream` / `lifecycle-policy`（idle timeout 120–14,400 秒，覆盖值不持久化到会话）/ `egress-policy`（只读摘要：mode `open|inspected|audit|enforced|unknown`、rule_count，「Rule names, host patterns, and CIDRs aren't returned」）；provider `aca_sandboxes` / `byo_aks`；同页 State store（默认 30 天 idle、可按 end user 分区）。how-to ms.date 11-24（上期窗口），概念页 12-01 更新新增段落不可逐条归因。来源：https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/hosted-agents。

### 模块洞察

- **会话正在获得自己的控制面**：架构、隔离策略、存储挂载在 AWS 拆成会话级开关；Foundry 给 Session compute 做了 start / logstream / policy / egress 摘要 API；Vercel 用事件推送续命与计量。「会话」不再只是 agent 的附属资源。
- **执行点在 agent 之外，换了载体**：payments 的平台签名批准记录、Strands Box 的会话内决策日志、Foundry 的 egress posture 摘要——共同点是策略与凭证不进 agent 上下文，差别在执行点位置。
- **国内云仍是「公告不动、文档动」**：方舟公告分区停在 202610；阿里发布记录窗内空白；腾讯只有计费与模型下线；Coze 入口状态有变化但无 changelog。只能写静默，不能写能力。

---

## §3 模块 3 · Sandbox / Computer Use / Browser

### 结论

1. **上期记成「窗外 2–4 小时」的两个稳定版本期成为浏览器层主体**：Stagehand 4.5.0（npm `time` 2026-11-25T18:57:16Z = 11-26 02:57 CST）与 agent-browser 0.45.0（npm 2026-11-25T20:46:43Z = 11-26 04:46 CST）。两条主线：定位层从 CSS/XPath 扩到可访问性树，执行层从 Chromium 扩到 Firefox（WebDriver BiDi）。
2. **browser-use 连发三版**（1.0.9 11-27 06:45 / 1.0.10 11-30 15:21 / 1.0.11 12-02 22:40）：`rotate_proxy()` 换出口 IP 保留登录态（每站最多一次）；prompt caching 补齐 openrouter / Bedrock 路由。
3. 云厂浏览器侧静默：Browserbase changelog 最新 11-23；OpenAI changelog 最新 11-24、无 computer use 条目；Anthropic 无 computer use / code execution 条目；E2B 2.67.1 仅依赖升级；Daytona 窗内无条目。

### 状态表

| 对象 | 窗口内状态 | 版本 / 日期（CST） | 证据级 | 周环比 |
|---|---|---|---|---|
| Stagehand | 有动态 | 4.5.0：11-26 02:57（atom 18:49:46Z = 02:49）；4.6.0a0.dev1745–1752 共 8 个（11-26 07:24 → 12-02 06:22） | A | 延续（上期窗外 → 正式条目） |
| agent-browser | 有动态 | 0.45.0：11-26 04:46（atom 20:44:03Z = 04:44） | A | 延续（上期窗外 → 正式条目） |
| browser-use | 有动态（3 版） | 1.0.9 / 1.0.10 / 1.0.11 | A；48%→62% 为 B | 延续 |
| E2B | 补丁 | 2.67.1 等：12-01 01:41 | A | 新出现 |
| Browserbase | 无窗内条目（最新 Browser Sizes 11-23） | — | A | 降温 |
| Modal | 本次未取得（已试入口 ≥5，均 404） | — | — | 未取得 |
| Daytona | 无窗内条目（本期首次可读，最新 0.231.0，11-07） | — | A | 静默持续 |
| OpenAI / Anthropic Computer Use | 无窗内变更 | — | A | 静默持续 / 降温 |
| AWS AgentCore Browser / Code Interpreter | 发布说明无条目 | — | A | 静默持续 |
| Microsoft Browser Automation / ACA dynamic sessions / VM Sandbox | 无新披露；session compute provider `aca_sandboxes` | — | A | 降温 |
| Google GKE Agent Substrate / Cloud Run agent sandbox | GKE 窗内 3 条均无关 | — | A | 静默持续 |
| 阿里云 / 火山 CUA / 腾讯云沙箱与浏览器 | 窗内无条目 | — | A | 降温 |

### 深拆 1：Stagehand 4.5.0——可访问性树查询进扩展协议（A）

- **做了什么**：一次推 5 个包（TS SDK、Python SDK 4.5.0、Extension Runtime 1.4.0、Protocol 3.2.0、Eve Extension 0.3.0）。`getByRole()` / `get_by_role()`（role + accessible-name）、`getByText()`、locator 链式查询、`page.onResponse()`、`page.onConsole()`（同时 deprecate `page.on("console")`）；11 条 patch；Eve 0.71.x 停支持。
- **怎么做到的**：「Matches roles and names from Chromium's accessibility tree, with normalized name matching and filters for checked, pressed, selected, expanded, disabled, and level」；可穿 iframe 与 open/closed shadow root；非法输入本地拒绝。Extension Runtime 与 Protocol 同步升级说明不是 SDK 侧 polyfill。
- **意味着什么**：脚本可以混合 AI observe 与确定性 role 查询。破坏性：deprecation 1 处；Eve 0.71.x。
- **来源**：https://github.com/browserbase/stagehand/releases.atom｜全文；https://registry.npmjs.org/@browserbasehq/stagehand｜`time`；CHANGELOG.md raw 4.5.0 节。

### 深拆 2：agent-browser 0.45.0——Firefox 引擎与 attach 模式（A）

- **做了什么**：`--engine firefox`（Firefox 150+，WebDriver BiDi），覆盖 snapshot / refs / find / 表单 / network routes / HAR / `--allowed-domains` 等；Firefox attach 模式（`--cdp` 或 `connect`，关闭时 detach 不关浏览器）；saved flow 的非 POST GraphQL 请求需 write 声明与 consent；10 条修复。
- **怎么做到的**：同一套 CLI / MCP 接口在 CDP 与 WebDriver BiDi 两个协议上复用。
- **意味着什么**：CI 里必须跑 Firefox 的团队有了双引擎；换引擎本身就是换指纹面。默认仍 Chromium。
- **来源**：https://github.com/vercel-labs/agent-browser/releases.atom｜v0.45.0 全文；npm `time`。

### 深拆 3：browser-use 1.0.9–1.0.11（A / B）

- 1.0.9：`rotate_proxy(country=None)`——「the same Browser Use cloud browser gets a new exit IP, and its tabs, cookies and logins stay」；每站最多一次；厂商披露在 11 个拦截云浏览器的站点上 pass rate 从 48% 升到 62%（未独立核实）。prompt caching：openrouter / Bedrock 路由此前「every step re-billed the whole prompt there (cache_read was always 0)」，Bedrock 仅有单元测试。1.0.10：`pillow==13.0.0`。1.0.11：captcha 事件进 CLI 与 MCP；`--mcp` 即 `browser_exec`。
- **来源**：https://github.com/browser-use/browser-use/releases.atom｜全文。

### 模块洞察

- 评估浏览器 SDK 要分开问：定位靠什么树、执行靠什么协议。两者本周同时脱离 CSS 与 Chromium。
- 「反拦截」与「缓存」成为云浏览器层的运行时能力，自托管拿不到；采购时要区分开源库与云能力的边界。
- 发版节奏与周报窗口的错位本期兑现：上期记为窗外的两个稳定版本期成为正式条目，Browserbase / OpenAI / Anthropic computer use 全部静默。

---

## §4 模块 4 · Tool Gateway / Protocol

### 结论

1. **AWS 在模型入口侧补了一道门**：Amazon Bedrock Gateway + smart routing（gated preview，12-01 16:00 CST）——接 IdP（Okta / Entra ID）或 IAM、按用户与组控制模型访问、日/周/月美元预算、fallback 模型、每条请求落 S3（caller、model、cost）；smart routing 可先 shadow mode；「Early results show smart routing delivers comparable quality at 40 to 50% lower inference cost」为厂商自述。
2. **发现入口也成为授权点**：Agent Registry entitlement-based discovery（Preview，月级）按调用方属性决定返回哪些已批准记录；AgentCore Gateway 可用短时 JWT-SVID 向目标认证。
3. **MCP Registry 连发 5 版（v1.8.17 → v1.8.21，11-27 18:59 → 11-28 05:34 CST）全部是发布面加固**：限制 server record 与嵌套字符串大小、publisher metadata 上限、distinct package ownership 检查次数、校验 OIDC extra claim 类型、拒绝 loopback / 私网 / link-local 远程 URL。规范本身无修订（最新 release 2026-07-28，窗内仅 docs/chore 提交）；A2A 无发版（v1.1.0-rc 停 10-29）。
4. **身份粒度回摆**：AgentCore harness connections（preview，11-30 01:00 CST）用共享凭证换接入成本。
5. Microsoft 与 Google 网关面窗内无新证据；Foundry MCP governance 文档 ms.date 2026-11-06。

### 状态表

| 对象 | 窗口内状态 | 版本 / 日期（CST） | 证据级 | 周环比 |
|---|---|---|---|---|
| MCP 规范 / SEP | 无修订；docs/chore 提交（client matrix 加 Eve、Hermes Agent、OpenClaw，12-02 08:29） | — | A | 静默持续 |
| MCP Registry | 有动态（5 版） | v1.8.17–v1.8.21，11-27 18:59 → 11-28 05:34 | A（标题级机制 B） | 延续 |
| MCP TS / Python SDK | 无发版（TS 1.32.2 10-24；Py 2.3.0 10-03） | — | A | 静默持续 |
| MCP 官方博客 | 本次未取得（rss.xml 404） | — | — | 未取得 |
| A2A | 无发版；5 条 docs 提交（11-30） | v1.1.0-rc 10-29 | A | 降温 |
| Composio | CLI 0.6.5（12-01，Windows ARM64）、SDK release 46950765006（12-02），仅日期级 | — | A | 延续 |
| Arcade | 无窗内发版（arcade-mcp 1.17.9 上传 12-03 09:30 CST，窗外 1.5 小时） | — | A | 静默持续 |
| Nango | managed-1.7.5-0.72.6（12-01 16:39），body 仍为截断哈希；`nango.dev/docs/changelog` 404 | — | D | 未取得（内容） |
| Pipedream Connect | 无动态（changelog 最新 2025-10-01） | — | A | 静默持续 |
| AWS：Bedrock Gateway / AgentCore policy / harness connections / AgentCore Gateway | 有动态 | 12-01 16:00 / 12-02 00:00 / 11-30 01:00 / 月级 | A | 新出现 |
| AWS WAF AI Security managed rule group | 有动态（上期已记发现层，本周为规则组补充） | 12-02 00:32（安全博客） | A | 延续 |
| Microsoft：Foundry MCP 治理 / BYO gateway / API Center / toolbox | 无窗内新增证据；API Center 与 APIM 未扫 | — | A / 未扫 | 降温 |
| Google：Agent Gateway / Workspace MCP 后续 | 无窗内新增证据；安全博客未扫 | — | A / 未扫 | 降温 |
| 国内网关（百炼 MCP / 方舟 / 腾讯连接器） | 未扫（B 组只核 runtime 侧） | — | — | 未扫 |

### 深拆 1：Amazon Bedrock Gateway + smart routing（A / B）

- **做了什么**：12-01 16:00 CST。「It ties each request to the person or application that sent it, controls which models each user and group can access, and enforces daily, weekly, or monthly dollar limits.」fallback 模型；每条请求记录到客户 S3；CloudWatch / OpenTelemetry / CloudTrail；Bedrock 模型的 prompt 留在 AWS 内。preview for select customers。
- **意味着什么**：模型网关第一次同时承载身份、预算与路由三件事；40–50% 是厂商 early results，未独立核实。
- **来源**：https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-gateway-smart-routing-gated-preview/｜全文。

### 深拆 2：AgentCore harness connections——共享凭证换接入成本（A）

- 管理员从 AWS 维护的 connector 目录（GitHub、Atlassian、Stripe、PagerDuty、Linear、Zapier 等）选或添加公共 MCP endpoint，开发者「without handling credentials or configuring gateway resources」；发布说明：「configures a shared credential such as an API key or personal access token」；「AgentCore enforces the approved tool set on every call」。需私有 VPC 目标或直接网关控制的客户继续用 AgentCore gateway。
- **来源**：https://aws.amazon.com/about-aws/whats-new/2026/11/agentcore-connections-preview/｜11-30 01:00 CST｜全文。

### 模块洞察

- 网关的价值第一次取决于「agent 有没有独立身份」：模型入口、工具入口、发现入口共享同一个身份原语。
- 身份粒度出现回摆：connections 用共享凭证，Credential Broker / TIP 用 per-user；按工具风险分级，而不是一刀切。
- MCP Registry 加的是发布面的资源上限与 URL 校验，云厂加的是消费面的身份与授权；Registry 条目与 agent 身份的绑定（上期跟踪点）本窗无进展。

---
## §5 模块 5 · Identity / Auth / Permission

### 结论

1. AWS 把 agent 身份从「role session + TIP context」推进到独立的可验证身份层（详见 §0.2）；身份与凭证被刻意拆开，文档原句「Write your policies against the identifier, not against a credential」。
2. 凭证出网三层分工：目标系统能验 JWT 用 outbound identity federation；只认 OAuth / API key 用 IAM Credential Broker；开发机与沙箱 agent 用 Credential Daemon；AgentCore Identity 保留给 AgentCore 内的 agent。
3. IETF 窗内四条个人草案补委托链的四个缺口：读到了什么（flow labels 的 taint）、谁在替谁做（actor profile）、做到什么程度（intent token）、怎么收回（revocation）。
4. Entra Agent ID 与 Google Agent Identity 窗内无新披露；AWS AgentCore Identity 无独立发版但角色被重划。
5. 安全公告：AWS 2026-206（Language Servers for AWS 五个 CVE，12-02 08:12 CST）、2026-204（Strands Agents Tools 重定向未清除敏感信息，CVE-2026-137930，12-01 04:10 CST，仅标题）。

### 状态表

| 对象 | 窗口内状态 | 版本 / 日期（CST） | 证据级 | 周环比 |
|---|---|---|---|---|
| AWS IAM agent and workload identity | 有动态（Preview） | 12-01 16:00 | A | 新出现 |
| Amazon EKS agent and workload identity | 有动态（Preview；中东两区域除外） | 12-01 16:00 | A | 新出现 |
| AWS IAM Credential Broker | 有动态（public preview） | 11-29 16:00 | A | 新出现 |
| AWS Credential Daemon | 有动态（preview，Apache-2.0） | 12-01 16:00 | A | 新出现 |
| AWS TIP | 有动态（扩到 IAM federation + 7 个数据服务） | 11-30 02:00 | A | 延续并加深 |
| AWS Sign-In EMA（ID-JAG） | 披露日未取得（文档无日期；已试 What's New 窗口清单、prior 全文 grep、IAM 文档） | — | A / D | 新出现（日期 D） |
| AWS AgentCore Identity | 无独立发版；被多项引用 | 月级 | A | 延续 |
| AWS Greenlight / AgentCore policy 3P / Continuum for agents | 有动态 | 12-01 16:00 / 12-02 00:00 / 12-01 16:19 | A / B | 新出现 |
| AWS Context（访问控制侧） | GA；「scopes every request to the permissions of the requesting user or agent」；Quick 账号级 ARN 接入 | 12-01 16:00 / 16:07 | A / B | 新出现 |
| IETF OAuth WG | 四条个人草案（aat-flow-labels -02 12-02；actor-profile -02 11-26；intent-token -03 11-30；delegation-revocation -01 11-28），日期级 UTC | — | A | 延续 + 新出现 |
| IETF httpapi / OpenID Foundation / MCP OAuth·CIMD | 未扫 | — | — | 未扫 |
| Microsoft Entra Agent ID | 无窗内更新；文档中心迁至 `learn.microsoft.com/en-us/entra/agent-id/`，what's new 404（已试 5 入口） | — | A | 静默持续 |
| Microsoft Agent 365 / Foundry agent identity 后续 | 未扫（overview 200 未读） | — | — | 未扫 |
| Google Agent Identity | 无独立新披露；principal-identifiers 文档 Last updated 2026-12-01，口径与上期一致 | — | A | 静默持续 |
| Arcade / Composio / Nango / Pipedream auth | 无 auth 新条目 | — | — | 静默持续 |
| GitHub Advisory（MCP CVE）/ CISA KEV | 未扫 | — | — | 未扫 |
| AWS Security Bulletins | 有动态（2 条） | 12-01 04:10 / 12-02 08:12 | A | 新出现 |

### 深拆 1：Credential Broker——Broker 不签发凭证（A）

- **做了什么**：public preview，11-29 16:00 CST。为 AWS 上的应用/agent 获取、刷新、保管出网到外部系统的 OAuth access token（client credentials、authorization code、token exchange）与静态 API key；所有商业 Region，Preview 期免费。
- **怎么做到的**：「Credential Broker doesn't issue credentials. Your identity provider, the external authorization server, or the SaaS platform issues every token.」client secret 与 API key 存 Secrets Manager，缓存凭证用 AWS owned key 或客户 CMK 加密；agent 用自己的 SigV4 凭证调用 `GetOAuthToken` / `GetApiKey`；代表用户行事时 role session 必须带 TIP context，「It doesn't authenticate the end user itself」；token 缓存最长 1 小时。分工边界：「If your external service can accept a JWT issued by AWS, use outbound identity federation instead」。
- **意味着什么**：这是 auth 层工具的云厂直给版本，边界清楚——只服务非 AgentCore 的 AWS 计算面；多云 agent 仍需第三方工具。
- **来源**：https://aws.amazon.com/about-aws/whats-new/2026/11/aws-iam-credential-broker-preview/｜全文摘要；https://docs.aws.amazon.com/IAM/latest/UserGuide/credential-broker.html｜curl 全文。

### 深拆 2：IETF 四条草案（A，个人草案）

- `draft-correa-oauth-aat-flow-labels-02`：按工具标注「带来不可信内容」（taints）或「对外界动手」（clean_only），链路被污染后仍适用的参数约束（when_tainted）；规定 enforcement point 如何沿委托链记录 taint。原句：「Delegation tokens bound how much authority an agent holds; they say nothing about what the agent has read.」
- `draft-mcguinness-oauth-actor-profile-02`：在 JWT assertion grants、JWT access tokens、Transaction Tokens 中统一委托方 actor 的表示；profile Token Exchange 的 `act` claim，issuer-scoped actor 标识。
- intent-token -03（11-30）与 delegation-revocation -01（11-28）：上期已记，本窗为版本更新。
- **来源**：https://datatracker.ietf.org/wg/oauth/documents/｜curl 全文；各草案页。

### 深拆 3：AWS Security Bulletin 2026-206（A）

- 影响 `@aws/lsp-codewhisperer`（Amazon Q Developer IDE 插件运行时）。CVE-2026-137931：consent fingerprint 未覆盖合并进 workspace MCP server 启动配置的全部环境变量与 header；CVE-2026-137932：consent 检查「accepted either the configuration fingerprint or the workspace instead of requiring both」；CVE-2026-137933：code review 工具把 agent 提供的文件路径未转义传给 shell；CVE-2026-137934 / 137935：symlink 解析导致读写越出工作区。「No workarounds are available」。
- **意味着什么**：IDE agent 的「同意一次」模型在 MCP 场景下的经典失效，与 IETF flow labels 关心的「agent 读到了什么」同一威胁面。
- **来源**：https://aws.amazon.com/security/security-bulletins/rss/2026-206-aws/｜12-02 08:12 CST｜全文摘要。

### 模块洞察

- AWS 的身份栈可读成一条链：IAM for agents（agent 是谁）→ TIP context（替谁行事）→ Credential Broker / outbound federation（出网换凭证）→ Greenlight + AgentCore policy（能做什么）→ CloudTrail。上期只有中间一环，本周补齐首尾。
- 身份与凭证被刻意拆开：身份稳定写进策略，凭证短时每次刷新。
- 边界同样是管理边界：身份与 TIP context 只在 Organization 内传播；Broker 不覆盖 AgentCore——企业要面对两套入口。

---

## §6 模块 6 · Context / Memory / Knowledge

### 结论

1. **AWS Context GA**（12-01 16:00 CST）把业务上下文做成有 ARN 的顶层资源：索引元数据与文档、查询时回源不搬数据；每个变更（含 agent feedback）是 changeset，curation policy 决定 apply / 人审 / 丢弃；任何 agent 经 MCP tools 查询。它与「记忆层」分叉——不存会话记忆，存术语、指标算法与规则。
2. **OpenViking v0.5.7**（12-01 15:49 CST）把 PostgreSQL 化推完最后一公里：Compile 运行历史、QueueFS、Usage 与 Audit 日志接关系库；新增多轨迹结构化证据 → 经验记忆。`disabled_tools` 默认值问题仍无修正证据（另核 `config.py`、`profile.py` raw 均无该字段）。
3. **Cognee v1.6.11**（11-27 01:12 CST）换了默认 embedding 模型（`pplx-embed-v1-0.6b`），旧数据集需 re-embed；BROAD 检索器 512 MB 内存 store 脱离事件循环；XML/YAML PII 扫描。
4. 其余：Mem0 连续第三周无版本；Graphiti 无版本；supermemory 仅文档/ chore 提交；Letta 主仓停在 05-15，letta-code 两版（标题级）；Firecrawl 窗内 4 条（12-02 本地 Rust crawl 开源为厂商自述数字）；LangMem 静默。

### 状态表

| 对象 | 窗口内状态 | 版本 / 日期（CST） | 证据级 | 周环比 |
|---|---|---|---|---|
| OpenViking | 有动态（5 个 tag） | v0.5.7：12-01 15:49；SuperAgent 0.5.7-preview：11-30 16:00；react 0.3.0：11-30 22:35；go v0.0.7：12-02 18:36；python-sdk 0.1.22：12-02 19:08 | A | 延续 |
| Mem0 | 无版本（最新 2026-09-25） | — | A | 静默持续（第三周） |
| Cognee | 有动态 | v1.6.11：11-27 01:12；cognee-mcp v0.5.10 / v0.5.11 | A | 延续 |
| supermemory | 7 条提交全为 docs/chore/MCP 显示标题 | — | A | 降温 |
| Letta | 主仓静默；letta-code 0.34.78（12-02 12:47）/ 0.34.79（12-02 14:57） | — | A（标题级） | 延续 |
| Zep / Graphiti | 无版本（最新 mcp-v1.1.5 11-25）；Zep 博客未扫 | — | A | 降温 |
| Firecrawl | 有动态（仅日期级） | 12-02 Firecrawl Local；12-01 Growth Teardown skill；11-27 product format | A / B | 延续 |
| Crawl4AI | 无新版本（v0.9.6 11-20，窗外）；上期未读全的功能条目本期补记：安全版本，关闭 11 条协同披露公告，默认 LLM provider 变更 | — | A（补记） | 静默 |
| LangMem | 无 release | — | A | 静默持续 |
| AWS Context | GA（us-east-1 / us-west-2 / eu-west-1） | 12-01 16:00；Quick 消费 16:07 | A | 新出现 |
| Bedrock AgentCore Memory / Knowledge Bases | 未扫（release notes 月级） | — | — | 未扫 |
| OpenSearch Service 万亿向量 | 有动态 | 11-30 04:18 | A / B | 新出现 |
| Anthropic / OpenAI / Google 记忆侧 | 未扫 | — | — | 未扫 |
| 向量库（Milvus / Weaviate / Qdrant / Chroma / LanceDB / pgvector） | 未扫 | — | — | 未扫 |

### 深拆 1：AWS Context——业务上下文成为账号内可引用的资源（A）

- **做了什么**：Agent Context 是顶层资源、有 ARN、每账号最多 20 个；由 Connections（带源系统角色与授权）、Ontologies（可导入 OWL / RDF Turtle，内置 Enterprise / Business Process / Data 三个系统 ontology）、Curation policies 组成。连接源：Glue Data Catalog、S3、Redshift、Aurora、RDS、DynamoDB、SharePoint、Google Drive、Confluence、Salesforce 等。定价：对合格的第一方数据与分析服务，创建与存储 context graph 不另收费；产品页「You pay for the context your agents actually use」。Preview 保留：Ontologies、learning from agent feedback、SageMaker AI / Streaming / Databricks / Snowflake 连接。Quick：管理员填 Agent Context 的资源 ARN 即对 Quick 内所有 agentic 交互生效；每个用户可自行关闭。
- **怎么做到的**：「AWS Context doesn't move your data out of its source systems. It indexes your metadata and documents and builds the Agent Context from them. When an answer needs the data itself, it queries the source directly.」变更即 changeset；「scopes every request to the permissions of the requesting user or agent」；每个回答显示来源。具体 MCP 工具名与 API 操作未读。
- **意味着什么**：企业 RAG 的数据字典 / 指标层 / 本体第一次有托管资源形态，可被多个 agent 复用；代价是 changeset 治理需要专人，GA 区域只有三个。产品页客户数字（BBVA 54%→89%→97%、3M「accuracy doubled」）为厂商自述，未独立核实。
- **来源**：https://aws.amazon.com/about-aws/whats-new/2026/12/aws-context-is-now-generally-available/｜全文（主控复核）；https://docs.aws.amazon.com/context/latest/userguide/what-is-key-resources.html｜全文。

### 深拆 2：OpenViking v0.5.7 / Cognee v1.6.11（A）

- OpenViking：`storage.compile_store` 新增 sqlite / mysql / postgres 后端，Compile 运行历史统一进 Task 视图；QueueFS 持久化 PostgreSQL 后端；Usage 与 Audit 日志 PostgreSQL 存储；「Distill experiences from structured multi-trajectory evidence」（提炼算法未披露）；隐私检测内置规则扩展 Betterleaks 与 OpenViking Key；单次 Compile 源目录上限 100；插件 commit 规则改为「压缩前与会话结束提交」，阈值与空闲超时由服务端下发。来源：https://github.com/volcengine/OpenViking/releases/tag/v0.5.7｜全文。
- Cognee：「Local (on-machine) embeddings now default to the pplx-embed-v1-0.6b model」；BROAD 检索器「runs its heavy work off the async event loop and uses a 512 MB in-memory store by default」；presort 阶段拒绝空编码并对 XML/YAML 做 PII 扫描。破坏性：默认 embedding 模型变化（需 re-embed）、512 MB 上限、新的静默拒绝点。来源：https://github.com/topoteretes/cognee/releases/tag/v1.6.11｜全文。

### 模块洞察

- 上下文层与记忆层明确分叉：AWS Context 存业务语义与跨源关系，AgentCore Memory 负责会话侧；开源记忆库则在补多节点共享状态（OpenViking）与默认模型迁移（Cognee）。
- 「填 ARN 即接入」是消费侧范式：上下文作为账号内可引用资源在服务间传递——与 §0 的身份资源化是同一方向。
- 默认值仍在静默变化：Cognee 的 embedding 模型、OpenViking 的服务端 commit 策略、OpenViking `disabled_tools` 跨期未修。

---

## §7 模块 7 · Observability / Eval / Guardrails

### 结论

1. **agent 成本有了三层口径**：AgentCore Observability 在 span 上记「用量 × 公开价目表」的美元估算（preview，3 区域）；CloudWatch Omni Agent cost 读同一批 span 按 agent / model / session / 任意属性分组并设美元阈值告警（preview）；Billing 侧 AI Cost Dashboard 按 account / Region / service / model / IAM principal 给实际账单。估算与账单是两套数，文档明说不打折、不对账。
2. **评测进了发布门禁**：CloudWatch Omni agent experiments 用数据集测新版本、按 evaluator 打分、给 pass/fail，一条命令接入 CI gate；AgentCore Evaluations Built-in 降价 10x、custom 3x。
3. **护栏两条结构性扩张**：Bedrock Guardrails stateful guardrails（gated preview，11-30 01:00 CST）把系统提示 + 会话历史纳入检查；AgentCore policy 接五家第三方护栏（GA，12-02 00:00 CST），检测归厂商、裁决归客户、fail closed。
4. Langfuse v4.87–4.91 五版把 AI Gateway guardrails 推到 GA 并加 billable-units 视图；LangSmith 周档把主动停止的 run 从 `error` 改记 `cancelled` / `interrupted`；Phoenix v22.1.0 补 API 与价格表；OTel GenAI 无新版本，4 条澄清提交；Guardrails AI 第 14 周无提交；NeMo Guardrails 无新版本。

### 状态表

| 对象 | 窗口内状态 | 版本 / 日期（CST） | 证据级 | 周环比 |
|---|---|---|---|---|
| LangSmith | 有动态（周档 11-23~11-30，日级不可得） | — | A 内容 / D 日期 | 延续 |
| Phoenix | 有动态 | v22.1.0：11-26 15:57 | A | 延续 |
| Langfuse | 有动态（5 版） | v4.87.0：11-26 19:22；v4.88.0：11-27 00:51；v4.89.0：11-30 22:31；v4.90.0：12-01 01:43；v4.91.0：12-02 01:28（v4.92.0 为 12-03，窗外） | A | 延续并加速 |
| Braintrust | PyPI 两版，内容未读 | 0.53.0：11-26 22:46；0.54.0：12-01 00:48 | A 版本 / D 内容 | 延续 |
| Guardrails AI | 无动态（commits.atom 最新 08-27 03:53） | — | A | 静默持续（第 14 周） |
| NeMo Guardrails | 无新版本（最新 v0.25.0 11-19） | — | A | 降温 |
| OTel GenAI semconv | 4 条澄清提交（#723 / #720 / #747 / #761，11-26）；无版本 | — | A | 延续（0.2.0-unreleased） |
| Opik / Traceloop / Laminar / AgentOps / Helicone / Arize AX / Maxim / Patronus / Galileo / Honeycomb / Datadog | 未扫（连续两周未逐家扫） | — | — | 未扫 |
| CloudWatch Omni | agent experiments / agent cost（preview）/ SLOs | 12-01 16:00 | A | 新出现 |
| Bedrock Guardrails stateful | gated preview（us-east-1 / us-west-2，allowlist） | 11-30 01:00 | A | 新出现 |
| AgentCore policy 第三方护栏 | GA | 12-02 00:00 | A | 新出现 |
| AgentCore Observability 成本 / Evaluations | preview（3 区域）；降价 10x / 3x | 12-02 00:00 | A | 新出现 |
| AWS Billing AI cost governance | AI Cost Dashboard + AI budgets（免费；阻断仅 Bedrock 账户级） | 12-01 16:54 | A | 新出现 |
| Azure Foundry 评测 / Insights；Google agent 观测 | 未扫 | — | — | 未扫 |

### 深拆 1：CloudWatch Omni agent cost——成本从 span 读出来（A）

- **怎么做的**：前提是 trace 到达 CloudWatch，每个模型调用有一个 `Span kind = CLIENT` 的 span，带 `gen_ai.operation.name ∈ {chat, text_completion, generate_content, embeddings}`、Bedrock 模型 ID、`gen_ai.usage.input_tokens / output_tokens`。input / output / cache read / cache write 各按模型公开 list price，在 span 到达时写入、之后不再重算（历史冻结）；采样丢掉的 span 不计成本；两套 instrumentation 都记 CLIENT span 会重复计费（文档要求关掉 ADOT 的 Bedrock instrumentation）；无价目的模型显示 `No estimate` 而非 $0；告警按美元阈值、按 agent 评估，按 model / session / attribute 过滤时不能建告警。原句：「Every figure is an estimate at list price, not your AWS bill.」
- **agent experiments**：回归规则「上次通过的用例现在失败」可直接判 run 失败；可 gate AgentCore Runtime 或任意 HTTPS 端点。
- **意味着什么**：运营估算与财务账单是两套数；非 Bedrock 模型没有估算。
- **来源**：https://aws.amazon.com/about-aws/whats-new/2026/12/cloudwatch-omni-agent-observability-v2/｜全文（主控复核）；https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/omni-agent-cost.html｜全文。

### 深拆 2：AgentCore 成本可见性与 AI cost governance（A）

- AgentCore Observability：成本在 span 上打标（cost-stamped spans），按 session / trace / span 展示，分解为模型推理、compute、memory、gateway、tools；Registry 跨账号视图经 CloudWatch Logs centralization rule 复制；边界 = AgentCore 记录 span 的范围（Runtime 上的 agent）。
- Billing：AI Cost Dashboard 按 account / Region / service / model / IAM principal，分钟级出数，另有 IAM Identity Center user / group 级；AI budgets 可按组织、linked account、user / group（preview）设日 / 周 /月预算；「At launch, blocking new spend is only available for Bedrock at the account level」；除 GovCloud 与中国 Region 外免费。
- **来源**：https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-agent-fleet-cost-visibility/｜全文；https://aws.amazon.com/about-aws/whats-new/2026/12/ai-cost-governance/｜全文（主控复核）。

### 深拆 3：Bedrock Guardrails stateful guardrails（A）

- gated preview，11-30 01:00 CST。应用随请求发送系统提示与相关历史轮次，Guardrails 选择每轮相关的上下文。两个 check（`InvokeGuardrailChecks` API）：Stateful Prompt attack——减少把正常指令误判为攻击（如 coding agent 被告知忽略生成文件），并发现跨轮或藏在工具结果里的攻击；Security threat check——审查用户提示与 agent 工具调用，标记 AWS threat intelligence 判定恶意的域名与 IP、暴露凭证或提权的命令、破坏会话安全原则的工具调用；在工具运行前调用时可 stop / 要求用户确认 / log。
- **来源**：https://aws.amazon.com/about-aws/whats-new/2026/11/bedrock-guardrails-stateful-guardrails-preview/｜全文（主控复核）。

### 深拆 4：Langfuse / LangSmith / Phoenix / OTel（A）

- Langfuse v4.89.0（11-30 22:31）：AI Gateway guardrails GA（Bedrock Guardrails、OpenAI Moderation、Lakera Guard；block / log / redact）；v4.90.0（12-01 01:43）：billable-units 视图进 dashboards / Metrics API v2 / MCP / monitors；AI Gateway 新增 AWS IAM role auth（Bedrock connections and guardrails）、Microsoft Entra ID auth（Azure）；v4.88.0：MCP span 记录 client capabilities 与 extensions。来源：https://github.com/langfuse/langfuse/releases/tag/v4.89.0｜全文。
- LangSmith 周档（11-23~11-30）：主动停止的 run 显示 `cancelled` / `interrupted` 而非 `error`（影响以 error rate 为分母的 agent SLO）；Python SDK `wrap_mcp_client` / `wrap_mcp_server`（需 `mcp>=2`）；Gateway spend 按 user group 拆分；`langsmith gateway wrap`（experimental）。来源：https://docs.langchain.com/langsmith/changelog.md。
- Phoenix v22.1.0（11-26 15:57）：`GET /spans/{span_identifier}`、`px project create`、`px setup doctor`、playground 同步内置模型价格表。来源：https://github.com/Arize-ai/phoenix/releases.atom。
- OTel GenAI：`error.type` 加到推理 usage 计数器、time-per-output-chunk 测量澄清、`tool_call_response` 描述统一、流式 service-tier 标签一致。来源：https://github.com/open-telemetry/semantic-conventions-genai/commits/main.atom。

### 模块洞察

- 成本的三层口径同周落地，但两条线尚未打通：Billing 阻断只在 Bedrock 账户级，AgentCore 成本只覆盖 Runtime 上的 agent。做 chargeback 前先确定用哪套数。
- 护栏拆成检测与裁决，并开始有状态：Lakera 同时出现在 AWS（AgentCore policy）与 Langfuse 两侧，渠道价值大于独立入口。
- 观测对象本周的增量几乎全在「钱的口径」与「run 的终态语义」，不在新的 trace 能力。

---

## §8 模块 8 · 托管 Agent 平台与企业控制面

### 结论

1. **AWS 在 re:Invent 周把 agent 控制面一次铺满五层**：注册表（Agent Registry fleet view GA）、成本（三层口径）、harness 托管（`CreateHarness` / `InvokeHarness`、连接器目录、Ergo）、策略执行（Greenlight、Strands Box、AgentCore policy）、可见性（Continuum for agents 跨 AWS / Azure / GCP 发现 shadow agents）。
2. **模型厂商把托管 agent 控制面分发到竞品云**：Claude Managed Agents 以「AWS operates it and bills your usage, and AWS IAM controls access」落在 Bedrock（14 区域，无附加费）。
3. **Microsoft 与 Google 在公开渠道基本静默**：Azure Updates RSS 窗内 8–9 条均非 AI / agent；Foundry 博客最新 11-25（窗外）；Agent 365 未扫。Google GEAP 唯一窗内条目是 11-30 Agent Studio 的 SSRF / confused deputy 安全更新（仅日期级）。上期 Foundry 主线无新证据，本期不复述。
4. 国内三家控制面见 §2：窗内无机制条目。

### 状态表

| 对象 | 窗口内状态 | 版本 / 日期（CST） | 证据级 | 周环比 |
|---|---|---|---|---|
| AWS AgentCore 平台（re:Invent 批次） | 有动态（≥10 条 What's New + 2 篇 News Blog） | 11-29 16:00 ~ 12-02 01:52 | A | 延续（单条 → 整批） |
| AWS Agent Registry fleet view | GA（+3 项 preview） | 12-02 00:00 | A | 新出现 |
| AWS Continuum for agents | gated preview（4 区域） | 12-01 16:19 | A | 新出现 |
| AWS Ops Agent 系列 / AWS Assurance | 标题级（Ops Agent 4 条 12-02；Assurance 12-02 00:11；安全博客称发现 600+ 资源类型、15+ 框架） | — | A（标题级） | 新出现 |
| Amazon Ergo（open weight，Bedrock GA）| 模型发布；AgentCore harness 12-02 01:00 支持 | — | A | 新出现 |
| Microsoft Foundry / Azure Updates / Agent 365 | 无窗内 AI / agent 公开条目；Azure Updates RSS B 组被拦、A/C 组可读（结果不一致，见局限）；上期 9 条 Updates 详情页未复查；Agent 365 未扫 | — | A / 未取得 | 降温（9 博客 + 9 Updates → 0） |
| Google GEAP | 1 条安全更新（仅日期级） | 11-30 | A | 延续（弱） |
| 阿里云百炼 / 火山方舟 / 腾讯云 | 阿里窗内无条目；方舟公告分区 202610；腾讯 ADP 计费/模型下线公告 2 条 | — | A | 降温 |

### 深拆 1：Agent Registry fleet view——注册表从目录变成执行点（A）

- **做了什么**：12-02 00:00 CST。跨组织 agent 清单；新增 Quick、EKS（保留 label）、DevOps Agent 上的 agent；shadow agents（preview）；每条记录显示 workload identity 与成本（preview）；风险数据进审批流；「They can quarantine a misbehaving AgentCore Runtime agent with one click or an API call, which ends its running sessions and blocks new ones until the agent is reinstated」；discovery policies；GA 于 Agent Registry 全部区域。
- **意味着什么**：注册表同时拿到清单、隔离、准入、成本四项执行权。Continuum for agents（gated preview）用只读访问、无 sensor 跨三云发现 agent，「records the model, framework, tools, and identity of each agent」。
- **来源**：https://aws.amazon.com/about-aws/whats-new/2026/12/aws-agent-registry-fleet-view-governance/｜全文（主控复核）；https://aws.amazon.com/blogs/aws/aws-is-making-a-higher-standard-of-security-possible/｜全文。

### 深拆 2：AgentCore harness——Ergo 与连接器目录（A）

- Ergo：12-02 01:00 CST。开发者可设 `amazon.ergo-1.0` 为 harness 默认或单次调用切换，「even mid-session, and the conversation keeps its context with no change to agent logic」；跨 Region inference profile（`us.amazon.ergo-1.0` / `global.amazon.ergo-1.0`）。Ergo 定价（输入 $1 / 输出 $3 每百万 token、400+ 输出 token/秒）与对比数字为 News Blog 厂商自述。
- connections：见 §4。
- **来源**：https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-harness-amazon-ergo/｜全文（主控复核）。

### 模块洞察

- 控制面从「登记」走向「执行」：上期的 Agent Registry 还是目录，本周同时拿到准入、隔离、发现授权与成本。
- 上周是 Microsoft 把 Foundry 项目分发进 Claude Code / Codex；本周是 Anthropic 把 Managed Agents 分发到 Bedrock。采购时把「模型厂商」「harness 厂商」「宿主云」当三个独立变量。
- re:Invent 周期里 Microsoft 与 Google 没有对等发布——下周需要确认这是节奏问题还是路线差异。

---
## §9 综合层

### 9.1 必出对比表（模块｜产品/厂商｜版本或日期｜变化｜是否破坏性｜证据级）

| 模块 | 产品/厂商 | 版本或日期（CST） | 变化 | 是否破坏性 | 证据级 |
|---|---|---|---|---|---|
| 5 | AWS IAM agent and workload identity | 12-01 16:00（Preview） | 新 provider / template 资源；STS 在 role session 附加身份；SPIFFE JWT/X.509-SVID；与 TIP 二选一 | 否 | A |
| 5 | AWS Greenlight | 12-01 16:00（Preview） | 政策 → 确定性规则，在 agent 之外执行；部署到 AgentCore Gateway 与 Strands Box | 否 | A/B |
| 4/5 | AgentCore policy 第三方护栏 | 12-02 00:00（GA）；Cedar 匹配身份 Preview（月级） | 检测归厂商、裁决归客户；fail closed；按 `subject`/`issuer` 匹配单个 agent | fail closed 为新默认 | A |
| 8 | AWS Agent Registry fleet view | 12-02 00:00（GA） | 跨组织清单、风险审批、一键隔离、发现策略、显示 workload identity | 否 | A |
| 5 | AWS IAM Credential Broker / Credential Daemon | 11-29 16:00 / 12-01 16:00（Preview） | 出网 OAuth 与 API key 托管；本地凭证封存、按名取 | 否 | A |
| 5 | AWS TIP | 11-30 02:00 | 扩到 IAM federation + 7 个数据服务 | 否 | A |
| 1 | OpenClaw | 2026.12.1（12-02 13:55）；v2026.10.34（11-26 09:37） | 准入式授权、跨重启结算、cron 8→16、Code Mode 毕业；LTS 通道 | 是（GBrain 适配器移除、baseline 不写 starter、Email 默认收紧） | A |
| 1 | OpenAI Agents SDK | 1.0.0-alpha.3（12-02 16:37）；0.26.1 / 0.26.2 | 根命名空间默认跑 Codex；审批默认值漂移修复；schema 1.26 | 是 | A |
| 1 | Claude Code | 2.1.333 / 2.1.334（12-01 03:04 / 12-02 02:55） | mods：会话加载 veto、文件 CAS、工具 trait；内建功能插件化 | 是（compaction 不再重附文件；auto-compact 阈值） | A |
| 1 | pydantic-ai | 2.75.0–2.77.0（11-26 ~ 11-28） | authority 准入、ConversationStore 多后端、compaction 钩子 | 是 | A |
| 1 | Strands harness-sdk | harness 0.6.0（11-28）；Rust 0.1.0（12-01 10:48） | 仓库更名、harness 与 SDK 分包、Rust 首发 | 是（两条 `!` 默认值） | A/D |
| 1 | Google ADK Java | 1.16.0（12-01 00:43） | workflow 节点 isolation scopes、TASK/CHAT 子 agent 模式 | 未标 | A |
| 1 | LangGraph | 1.2.25（12-01 23:43）；CLI 0.4.44 | BYOC data plane 只需 API key | 否 | A |
| 2 | AWS AgentCore Runtime（x86_64） | 11-30 00:00 | `cpuConfigurations`，默认 ARM64，创建后不可变，14 区域 | 否 | A |
| 2 | AWS AgentCore Runtime（Strands Box） | 12-02 00:00（Preview） | 每会话 microVM 内 Box 按 Dogwood 策略检查文件/命令/HTTP/MCP，默认拒绝 | 否 | A |
| 2 | AWS AgentCore Runtime（EFS / S3 Files PUBLIC） | 11-30 04:05（Preview） | 无 VPC 的 agent 可挂载；默认关闭、IAM 授权、同 Region | 否 | A |
| 2 | AWS Lambda MicroVM × durable functions | 11-26 04:00（Developer Preview） | MicroVM 任务 = durable operation；worker library 心跳；workflow ≤ 1 年 | 否 | A |
| 2 | AWS Durable Execution SDK JS | 3.2.0（11-27 08:07） | `StepSemantics.AtLeastOnceAsync`；默认仍 AtLeastOnce | 否 | A |
| 2 | AWS AgentCore payments | 11-30 01:00 | payment intent 统一三家 PSP；批准记录平台签名 | 否 | A |
| 2 | Claude Managed Agents on Amazon Bedrock | 12-01（仅日期级） | loop 在 Bedrock、bash/文件在客户 Runtime；命令外无沙箱 | 否 | A |
| 2 | Amazon WorkSpaces 人机协作 | 11-29 18:00（Preview） | agent 跑在用户 WorkSpace 内的沙箱；凭证不上桌面 | 否 | A |
| 2/3 | Vercel Sandbox（名单外） | 12-01 | session lifecycle webhooks：started / expiring / stopped | 否 | A |
| 3 | Stagehand | 4.5.0（11-26 02:57） | `getByRole`/`getByText`/locator 链进 Protocol 3.2.0；Eve 0.71.x 停支持 | 部分 | A |
| 3 | agent-browser | 0.45.0（11-26 04:46） | Firefox 引擎（WebDriver BiDi）+ attach 模式；GraphQL 写操作需 consent | 否 | A |
| 3 | browser-use | 1.0.9 / 1.0.10 / 1.0.11（11-27 ~ 12-02） | `rotate_proxy()`；prompt caching 补齐；pillow 13 | 潜在 | A/B |
| 4 | Amazon Bedrock Gateway + smart routing | 12-01 16:00（gated preview） | IdP/IAM 接入、按用户组模型访问、美元预算、请求落 S3 | 否 | A/B |
| 4 | AgentCore harness connections | 11-30 01:00（Preview） | connector 目录 + 共享凭证 | 否 | A |
| 4 | MCP Registry | v1.8.17–v1.8.21（11-27 18:59 → 11-28 05:34） | 发布面加固：尺寸上限、claim 类型校验、拒绝私网 URL | 否 | A/B |
| 6 | AWS Context | 12-01 16:00（GA） | 有 ARN 的 Agent Context；changeset 治理；MCP 查询；数据不搬家 | 否 | A |
| 6 | OpenViking | v0.5.7（12-01 15:49） | Compile/QueueFS/Usage/Audit 接 PostgreSQL；多轨迹经验记忆 | 单次 Compile 源目录 ≤100 | A |
| 6 | Cognee | v1.6.11（11-27 01:12） | 默认 embedding 模型变更；512 MB store；PII 扫描 | 默认值变化（需 re-embed） | A |
| 7 | CloudWatch Omni | 12-01 16:00 | agent experiments（CI gate）、agent cost（preview）、SLOs | 否 | A |
| 7 | AgentCore Observability / Evaluations | 12-02 00:00（preview） | 成本可见性 3 区域；Built-in 降价 10x、custom 3x | 否 | A |
| 7 | AWS Billing AI cost governance | 12-01 16:54 | AI Cost Dashboard、AI budgets（阻断仅 Bedrock 账户级） | 否 | A |
| 7 | Bedrock Guardrails stateful | 11-30 01:00（gated preview） | 系统提示 + 会话历史入检；prompt attack 与 security threat 两个 check | 否 | A |
| 7 | Langfuse | v4.87.0–v4.91.0（11-26 ~ 12-02） | AI Gateway guardrails GA；billable-units 视图 | 否 | A |
| 7 | Phoenix | v22.1.0（11-26 15:57） | 单 span API、`px setup doctor`、价格表同步 | 否 | A |
| 5 | IETF OAuth WG | 11-26 / 11-28 / 11-30 / 12-02（日期级 UTC） | actor-profile -02、delegation-revocation -01、intent-token -03、aat-flow-labels -02 | 草案 | A |
| 5 | AWS Security Bulletin 2026-206 | 12-02 08:12 | LSP 五个 CVE：MCP consent 绕过、shell 注入、symlink 越界 | 需升级 | A |

### 9.2 模块 × 厂商矩阵素材（图 1 数据源）

评分口径：0 = 窗内无公开信号；1 = 仅单一条目或仅背景；2 = 窗内单一实质更新；3 = 窗内有结构性变化。评分为编辑判断，依据本报告各模块状态表，不是能力评分。OpenViking 等开源项目不计入「火山方舟」列（与第 23 期口径一致）。

| 模块 | Microsoft | AWS | Google | 阿里云 | 火山方舟 | 腾讯云 |
|---|---|---|---|---|---|---|
| 1 Harness / Agent OS | 1（MAF 变更说明入口恢复，无发版） | 3（AgentCore harness、Strands harness-sdk） | 1（ADK Java 1.16.0） | 0 | 0 | 0 |
| 2 Runtime / Session | 1（Foundry 概念页更新） | 3（x86、Strands Box、S3 Files、Lambda MicroVM、payments） | 0（连续第三周） | 0 | 0 | 1（ADP 计费公告） |
| 3 Sandbox / Browser | 1（session compute provider 字段） | 2（Strands Box、MicroVM 编排、WorkSpaces） | 0 | 0 | 0 | 0 |
| 4 Tool Gateway / Protocol | 0（Foundry 无新文；Azure Updates 入口不稳） | 3（Bedrock Gateway、policy 3P、connections、Registry discovery） | 0 | 0 | 0 | 0 |
| 5 Identity / Auth | 1（Entra 文档入口迁移，无更新） | 3（IAM 身份、Broker、Daemon、Greenlight、TIP） | 0（文档刷新，口径不变） | 0 | 0 | 0 |
| 6 Context / Memory | 0（未扫） | 3（AWS Context GA、OpenSearch） | 0 | 0 | 0 | 0 |
| 7 Observability / Eval | 0（未扫） | 3（CloudWatch Omni、stateful、policy 3P、成本） | 0 | 0 | 0 | 0 |
| 8 Managed Platform | 0（Foundry 博客、Azure Updates 均无 AI 条目） | 3（Registry fleet view、Continuum、Assurance） | 1（Agent Studio 安全更新） | 0 | 0 | 1（计费公告） |

CSV 见 `charts/module-vendor-matrix.csv`；图见 `assets/images/posts/2026-12-03-agent-infra-fig1-matrix.png`。与第 23 期对照：上期 Microsoft 在 M4 / M5 / M8 均为 3、AWS 为 1–3；本期 AWS 八个模块全部为 2–3，Microsoft 除 M1 外降为 0–1。

### 9.3 周环比（对照第 23 期，详见 `wow.md`）

- **延续**：OpenClaw 会话所有权与恢复语义（→ 准入式授权、LTS 通道）；Claude Code 版本节律（→ mods 控制面原语）；OpenAI Agents SDK alpha 走向（→ 根命名空间 = Codex）；AWS TIP（→ 数据面）；「执行点在 agent 之外」（→ 身份、规则引擎、注册表、沙箱）；MCP Registry 加固；browser-use 成本与缓存；国内云「公告不动、文档动」；A2A、Guardrails AI、Mem0 静默。
- **新出现**：IAM agent and workload identity；Greenlight；Credential Broker / Daemon；Agent Registry fleet view 与一键隔离；Bedrock Gateway；Claude Managed Agents on Bedrock；AgentCore Strands Box / x86 / payments；Lambda MicroVM 编排（上期窗外 → 本期窗内）；AWS Context；CloudWatch Omni agent experiments / cost；AI cost governance；stateful guardrails；Stagehand 4.5.0 与 agent-browser 0.45.0（上期窗外 → 本期窗内）；Vercel Sandbox webhooks；pydantic-ai authority；Strands harness-sdk；IETF actor-profile 与 flow labels。
- **消失 / 降温**：Microsoft 控制面（上期 9 博客 + 9 Updates → 本期 0）；Foundry 出口策略 / BYO MCP 网关无后续；Google Runtime 连续第三周静默；Entra Agent ID 无更新；A2A 无发版；Nango 内容仍未取得；Mem0 第三周无版本；NeMo Guardrails 无新版本；Browserbase 静默；阿里百炼与火山方舟窗内无条目；Pipedream 停 2025-10。

### 9.4 覆盖表（固定对象终态）

| # | 模块 | 对象 | 窗口内状态 | 核验入口 / 已试入口 |
|---|---|---|---|---|
| 1 | 1 | OpenClaw | 有动态（10.34 / 11.11 / 11.12 / 11.13 / 12.1 + 4 beta） | releases.atom + GitHub releases API + CHANGELOG raw |
| 2 | 1 | OpenAI Agents SDK | 有动态（0.26.1 / 0.26.2 / alpha.3） | releases.atom |
| 3 | 1 | Anthropic Claude Code | 有动态（2.1.333 / 2.1.334） | CHANGELOG raw + npm `time` |
| 4 | 1 | Anthropic Agent SDK / Platform | Platform 有条目；SDK Py 静默；TS 两版 changelog 未取得 | Platform release notes / releases.atom / npm |
| 5 | 1 | LangGraph / LangChain | 补丁级 | releases.atom |
| 6 | 1 | Google ADK | Python 静默；Java 1.16.0 | releases.atom |
| 7 | 1 | Microsoft Agent Framework / SK / AutoGen | 无窗内发布；变更说明入口恢复 | GitHub atom（本期 200）+ PyPI；NuGet 未取得（flatcontainer BlobNotFound、search 0 命中） |
| 8 | 1 | Databricks Mosaic Agent | 无 agent 条目；月档页已按日列 | release notes 月页 |
| 9 | 1 | CrewAI / Dify / pydantic-ai / Strands | 功能级 / 静默 / 有动态 / 有动态 | releases.atom |
| 10 | 2 | AWS AgentCore Runtime | 有动态（x86 / Strands Box / EFS+S3 Files） | What's New + release notes |
| 11 | 2 | AWS AgentCore payments | 有动态 | What's New + release notes |
| 12 | 2 | AWS Lambda MicroVM | 有动态（11-26 04:00，本期确认在窗） | What's New HTML `postDateTime` + Compute Blog feed + Lambda changelog（301）+ roundup |
| 13 | 2 | AWS Nitro Sandboxes | 无窗内动态（背景：11-11 Compute Blog） | What's New RSS / News Blog / ML Blog |
| 14 | 2 | Google Vertex Agent Engine / GEAP Runtime | 无 runtime 条目（第三周） | GEAP release notes |
| 15 | 2 | Foundry Hosted Agents | 概念页更新（12-01）；Session compute 为上期窗口披露 | Foundry 博客 feed + Learn |
| 16 | 2 | 阿里云百炼 | 无窗内条目 | 发布记录 + 沙箱页 |
| 17 | 2 | 火山方舟 Managed Agents / CUA | 无窗内条目（公告分区 202610） | docs.volcengine.com |
| 18 | 2 | Coze / 扣子 | 本次未取得（已试入口 7） | www.coze.cn/open/docs/* ×4、docs.coze.cn ×3 |
| 19 | 2 | 腾讯云智能体 / ADP | 仅计费/模型下线公告 | cloud.tencent.com/announce |
| 20 | 2 | OpenClaw sessions/cron/Gateway | 有动态 | 见 #1 |
| 21 | 2/3 | E2B / Modal / Daytona | E2B 补丁；Modal 本次未取得（≥5 入口 404）；Daytona 无窗内条目（本期可读） | releases.atom / modal.com docs ×5 / daytona.io/changelog |
| 22 | 2/3 | Vercel Sandbox（名单外） | 有动态 | vercel.com/changelog + atom |
| 23 | 3 | Stagehand | 有动态（4.5.0） | releases.atom + npm + CHANGELOG |
| 24 | 3 | agent-browser | 有动态（0.45.0） | releases.atom + npm |
| 25 | 3 | browser-use | 有动态（1.0.9–1.0.11） | releases.atom |
| 26 | 3 | Browserbase | 无窗内条目 | changelog |
| 27 | 3 | OpenAI / Anthropic Computer Use | 无窗内变更 | changelog / release notes |
| 28 | 3 | AWS / Microsoft / Google 云厂浏览器与沙箱 | 无窗内条目（AWS 的沙箱能力落在 Runtime 侧） | release notes / Foundry feed / GKE release notes |
| 29 | 4 | MCP 规范 / SEP | 无修订（SEP 索引页未扫） | releases.atom + commits.atom |
| 30 | 4 | MCP Registry | 有动态（5 版） | releases.atom |
| 31 | 4 | MCP TS / Python SDK | 无发版 | releases.atom |
| 32 | 4 | A2A | 无发版（docs 提交） | releases.atom + commits |
| 33 | 4 | Composio | 有动态（日期级） | changelog.md |
| 34 | 4 | Arcade | 无窗内发版 | PyPI JSON（atom 为空 feed） |
| 35 | 4 | Nango | 有 managed 发版，内容未取得（已试 2 入口） | releases.atom + changelog（404） |
| 36 | 4 | Pipedream Connect | 无动态 | changelog + releases.atom |
| 37 | 4 | AWS：Bedrock Gateway / AgentCore Gateway / policy / WAF | 有动态 | What's New + release notes + 安全博客 |
| 38 | 4 | Microsoft 网关面（Foundry MCP 治理 / API Center / toolbox / APIM） | 无新证据；API Center 与 APIM 未扫 | Learn governance + Azure Updates RSS |
| 39 | 4 | Google 网关面（Agent Gateway / Workspace MCP） | 无新证据；安全博客未扫 | GEAP release notes + IAM 文档 |
| 40 | 5 | AWS AgentCore Identity | 无独立发版；角色被重划 | release notes + IAM 文档 |
| 41 | 5 | AWS IAM 身份批次 | 有动态（identity / Broker / Daemon / TIP / EMA） | What's New + IAM User Guide |
| 42 | 5 | Entra Agent ID | 无窗内更新（入口迁移） | learn.microsoft.com（已试 5 入口） |
| 43 | 5 | Google Agent Identity | 无独立新披露 | principal-identifiers |
| 44 | 5 | IETF OAuth WG | 有动态（4 条个人草案） | Datatracker |
| 45 | 5 | AWS Security Bulletins | 有动态（2 条） | security bulletins RSS |
| 46 | 5 | Arcade/Composio/Nango/Pipedream auth | 无 auth 新条目 | 各 changelog |
| 47 | 6 | OpenViking | 有动态（v0.5.7） | releases.atom + 源码 raw |
| 48 | 6 | Mem0 | 无版本（第三周） | releases.atom |
| 49 | 6 | Cognee | 有动态（v1.6.11） | releases.atom |
| 50 | 6 | supermemory | 仅文档/chore 提交 | commits.atom |
| 51 | 6 | Letta | 主仓静默；letta-code 两版 | releases.atom |
| 52 | 6 | Zep / Graphiti | 无版本（Zep 博客未扫） | releases.atom |
| 53 | 6 | Firecrawl | 有动态（日期级） | changelog |
| 54 | 6 | Crawl4AI | 无新版本；v0.9.6 条目补记 | releases.atom + CHANGELOG raw |
| 55 | 6 | AWS Context / OpenSearch | 有动态 | What's New + User Guide |
| 56 | 6 | 平台记忆侧（Anthropic / OpenAI / Google Memory Bank）、向量库 | 未扫 | — |
| 57 | 7 | LangSmith | 有动态（周档） | changelog.md |
| 58 | 7 | Phoenix | 有动态（v22.1.0） | releases.atom |
| 59 | 7 | Langfuse | 有动态（v4.87–4.91） | releases.atom |
| 60 | 7 | Braintrust | PyPI 两版，内容未读 | PyPI JSON |
| 61 | 7 | Guardrails AI | 无动态（第 14 周无提交） | commits.atom |
| 62 | 7 | NeMo Guardrails | 无新版本 | releases.atom |
| 63 | 7 | OTel GenAI | 4 条澄清提交，无版本 | commits.atom |
| 64 | 7 | Opik / Traceloop / Laminar / AgentOps / Helicone 等 | 未扫 | — |
| 65 | 7 | AWS 观测与护栏（Omni / stateful / policy 3P / 成本） | 有动态 | What's New + User Guide |
| 66 | 8 | AWS AgentCore 平台（Registry / Continuum / harness / Assurance） | 有动态 | What's New + News Blog |
| 67 | 8 | Microsoft Foundry / Agent 365 / M365 Message Center | 无窗内 AI 条目；Agent 365 与 Message Center 未扫；Azure Updates RSS 入口不稳 | Foundry feed + Azure Updates RSS |
| 68 | 8 | Google GEAP | 1 条安全更新 | release notes |
| 69 | 8 | 阿里云 / 火山方舟 / 腾讯云 | 无机制条目 | 各发布页 |

**OpenClaw 终态行**：有动态（5 个正式版 + 4 个 beta 在窗内），无迁出或更名，覆盖行保留。

统计：69 行；有动态 37；静默/降温 19；本次未取得 5（Coze、Modal、Nango 内容、MCP 官方博客、Azure Updates 详情页）；未扫 8（含合并行）。

### 9.5 发现层摘要（4 份 `discovery.md`）

WebSearch 不可用，四组均未完成独立的宽口径发现轮（hnrss 502 ×3），名单外线索主要来自固定入口的延展阅读：A 15 条（纳入 8：Greenlight、Dogwood、Bedrock Gateway、Continuum for agents、Claude Managed Agents on Bedrock、Strands harness-sdk、pydantic-ai harness、OpenClaw LTS 通道）；B 13 条（纳入 1：Vercel Sandbox lifecycle webhooks；Vercel Egress Firewall private beta 记一句——「policies apply consistently across Vercel Functions and Sandboxes」，12-01，默认行为未披露）；C 15 条（纳入 8：Greenlight、Continuum for agents、WAF AI rule group、Registry entitlement discovery、EMA、IETF 两条新草案、Bulletin 2026-206、Credential Broker）；D 11 条（纳入 6，均消化进固定对象条目；LangSmith `gateway wrap` 与 Gateway spend 按 user group 拆分记一句）。不纳入：Cloudflare 收购 Varlock（密钥管理，非沙箱）、GitHub Actions `pull_request_target` 默认阻断、GKE 资源类条目、AWS Durable Execution Python extensions（11-21 窗外）。

### 9.6 局限

1. **宽口径发现层未完成**：WebSearch 403、hnrss 502；名单外发现只覆盖固定入口的延展。新厂商、新项目类的信号本期召回不足。
2. **运行时间**：四组耗时 6.6–8.2 小时，17:15 CST 催收后停止扩展扫描。未扫对象见 §9.4「未扫」行：Opik / Traceloop / Laminar / AgentOps / Helicone 等观测平台（连续两周）、向量库、Anthropic / OpenAI / Google 记忆侧、Azure API Center / APIM / Foundry 评测、Google 安全博客、国内网关、GitHub Advisory、CISA KEV、MCP SEP 索引页、Agent 365 / M365 Message Center。
3. **AWS What's New 11-26 ~ 11-29 15:59 CST 空档**：RSS 只回溯约 3 天，月度归档页为 JS 壳（404 / HTML 壳 / ML Blog 索引无 agent 条目，3 入口失败）。本期用单页 `postDateTime` 与产品 release notes 补了 Lambda MicroVM、x86、S3 Files、WorkSpaces、TIP、Credential Broker、stateful guardrails、connections，但空档内是否有遗漏未穷尽。
4. **Azure Updates 入口结果不一致**：B 组 curl RSS 得到登录/拦截页（非 XML），A、C 组读到窗内 8–9 条且无 AI / agent 条目；上期 9 条详情页本期未复查。Microsoft 控制面「静默」的结论以此为准，置信度中。
5. **仅月级或日期级**：AgentCore 发布说明 December 节（Cedar 匹配身份、Gateway JWT-SVID、Registry entitlement discovery、quarantine API）无日级锚点；Claude Managed Agents on Bedrock（Anthropic 侧 12-01 仅日期级）；Vercel changelog；LangSmith 周档；Composio；Firecrawl；IETF Datatracker（UTC 日期）。
6. **未取得机制**：Nango managed release 正文；AWS Sign-In EMA 披露日；Lambda MicroVM 的 checkpoint 存储位置与价格；EFS / S3 Files PUBLIC 的 endpoint 类型；Strands PR 正文（Dogwood handler、HttpDecisionModel）；Braintrust 0.53 / 0.54 内容；Agent SDK TS changelog；Vercel webhook 签名校验；Greenlight 规则语言细节。
7. **厂商自述数字（B 级，未独立核实）**：Bedrock Gateway smart routing 省 40–50%；Ergo 定价与对比；AWS Context 客户数字；browser-use 48%→62%；Firecrawl Local 性能；OpenClaw「faster」无数字。
8. **窗口外背景**：Strands Box macOS 逃逸修正（12-03）；Arcade 1.17.9（12-03）；Claude Code 2.1.335（12-03）；Langfuse v4.92.0（12-03）；AWS News Blog《AWS helps agents do more with your data》（12-03 00:31 CST）；OTel #743（12-03）。
9. **单一来源**：§0 五条机制均来自 AWS 官方文档与公告，未取得第三方独立复核；均为 Preview，GA 前可能变化。
10. 第 20 期缺号：直接与第 23 期对比，未补做、未扩窗。

### 9.7 来源（按厂商，正文已逐条标注）

- **AWS**：What's New RSS 快照（2026-12-03 06:20 CST）https://aws.amazon.com/about-aws/whats-new/recent/feed/ ｜IAM agent and workload identity https://aws.amazon.com/about-aws/whats-new/2026/12/aws-iam-agent-workload-identity/ ｜IAM 文档 https://docs.aws.amazon.com/IAM/latest/UserGuide/agent-workload-identity.html ｜EKS https://aws.amazon.com/about-aws/whats-new/2026/12/eks-supports-iam-for-agents-preview/ ｜Credential Broker https://aws.amazon.com/about-aws/whats-new/2026/11/aws-iam-credential-broker-preview/ ｜Credential Broker 文档 https://docs.aws.amazon.com/IAM/latest/UserGuide/credential-broker.html ｜Credential Daemon https://aws.amazon.com/about-aws/whats-new/2026/12/aws-credential-daemon/ ｜Greenlight https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview ｜TIP https://aws.amazon.com/about-aws/whats-new/2026/11/aws-simplifies-tip-iam-analytics-and-storage/ ｜EMA https://docs.aws.amazon.com/IAM/latest/UserGuide/enterprise-managed-authorization.html ｜AgentCore policy https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-policy-3-p-guardrails/ ｜Agent Registry https://aws.amazon.com/about-aws/whats-new/2026/12/aws-agent-registry-fleet-view-governance/ ｜Continuum for agents https://aws.amazon.com/about-aws/whats-new/2026/12/aws-continuum-for-agents-gated-preview/ ｜Bedrock Gateway https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-bedrock-gateway-smart-routing-gated-preview/ ｜harness Ergo https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-harness-amazon-ergo/ ｜harness connections https://aws.amazon.com/about-aws/whats-new/2026/11/agentcore-connections-preview/ ｜Claude Managed Agents on Bedrock https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/ 与 https://docs.aws.amazon.com/bedrock/latest/userguide/claude-managed-agents-bedrock.html ｜Runtime x86 https://aws.amazon.com/about-aws/whats-new/2026/11/agentcore-runtime-x86-support/ ｜Strands Box https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-runtime-strands-box/ ｜S3 Files https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-s3-files-mount-agents-outside-vpc/ ｜payments https://aws.amazon.com/about-aws/whats-new/2026/11/agentcore-payments-agentic-e-commerce/ ｜Lambda MicroVM https://aws.amazon.com/about-aws/whats-new/2026/11/lambda-durable-microvm/ ｜WorkSpaces https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-workspaces-agentic-preview/ ｜AWS Context https://aws.amazon.com/about-aws/whats-new/2026/12/aws-context-is-now-generally-available/ 与 https://docs.aws.amazon.com/context/latest/userguide/what-is-key-resources.html ｜CloudWatch Omni https://aws.amazon.com/about-aws/whats-new/2026/12/cloudwatch-omni-agent-observability-v2/ 与 https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/omni-agent-cost.html ｜AgentCore cost visibility https://aws.amazon.com/about-aws/whats-new/2026/12/agentcore-agent-fleet-cost-visibility/ ｜AI cost governance https://aws.amazon.com/about-aws/whats-new/2026/12/ai-cost-governance/ ｜stateful guardrails https://aws.amazon.com/about-aws/whats-new/2026/11/bedrock-guardrails-stateful-guardrails-preview/ ｜AgentCore 发布说明 https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/release-notes.html ｜News Blog https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/ 与 https://aws.amazon.com/blogs/aws/aws-is-making-a-higher-standard-of-security-possible/ ｜安全公告 https://aws.amazon.com/security/security-bulletins/rss/2026-206-aws/
- **OpenClaw**：https://github.com/openclaw/openclaw/releases.atom ｜https://github.com/openclaw/openclaw/releases/tag/v2026.12.1 ｜https://github.com/openclaw/openclaw/releases/tag/v2026.10.34 ｜https://raw.githubusercontent.com/openclaw/openclaw/main/CHANGELOG/2026.12.1.md
- **Anthropic**：https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md ｜https://platform.claude.com/docs/en/release-notes/overview
- **OpenAI**：https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.3 ｜https://developers.openai.com/api/docs/changelog
- **框架**：LangGraph https://github.com/langchain-ai/langgraph/releases.atom ｜ADK Java https://github.com/google/adk-java/releases/tag/v1.16.0 ｜MAF https://github.com/microsoft/agent-framework/releases.atom ｜pydantic-ai https://github.com/pydantic/pydantic-ai/releases/tag/v2.77.0 ｜Strands https://github.com/strands-agents/harness-sdk/releases ｜Durable Execution SDK JS https://github.com/aws/aws-durable-execution-sdk-js/releases.atom
- **沙箱 / 浏览器**：Stagehand https://github.com/browserbase/stagehand/releases.atom ｜agent-browser https://github.com/vercel-labs/agent-browser/releases.atom ｜browser-use https://github.com/browser-use/browser-use/releases.atom ｜E2B https://github.com/e2b-dev/E2B/releases.atom ｜Daytona https://daytona.io/changelog ｜Vercel https://vercel.com/changelog/vercel-sandbox-adds-session-lifecycle-webhooks ｜Foundry https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/hosted-agents
- **协议 / 身份**：MCP Registry https://github.com/modelcontextprotocol/registry/releases.atom ｜MCP 规范 https://github.com/modelcontextprotocol/modelcontextprotocol/releases.atom ｜A2A https://github.com/a2aproject/A2A/releases.atom ｜Composio https://docs.composio.dev/docs/changelog.md ｜Nango https://github.com/NangoHQ/nango/releases.atom ｜IETF https://datatracker.ietf.org/wg/oauth/documents/
- **记忆 / 观测**：OpenViking https://github.com/volcengine/OpenViking/releases.atom ｜Cognee https://github.com/topoteretes/cognee/releases.atom ｜Firecrawl https://www.firecrawl.dev/changelog ｜Langfuse https://github.com/langfuse/langfuse/releases.atom ｜Phoenix https://github.com/Arize-ai/phoenix/releases.atom ｜LangSmith https://docs.langchain.com/langsmith/changelog.md ｜OTel GenAI https://github.com/open-telemetry/semantic-conventions-genai/commits/main.atom ｜Guardrails AI https://github.com/guardrails-ai/guardrails/commits/main.atom ｜NeMo Guardrails https://github.com/NVIDIA/NeMo-Guardrails/releases.atom ｜Crawl4AI https://github.com/unclecode/crawl4ai/releases.atom
- **沙箱核验入口补充**：Browserbase https://www.browserbase.com/changelog ｜Modal（404）https://modal.com/docs/guide/changelog
- **国内云**：百炼 https://help.aliyun.com/zh/model-studio/application-release-notes ｜火山 https://docs.volcengine.com/docs/82379/1159177 ｜腾讯云 https://cloud.tencent.com/announce
