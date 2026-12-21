# 全球 AI Agent 基础设施研究周报 · 第 26 期（冻结母稿）

- 期号：第 26 期。运行日：2026-12-17（周四，Asia/Shanghai）。成稿：2026-12-19（首次运行 2026-12-17 06:17 CST 启动，12-18 12:36 CST 因本机重启中断后续跑；窗口未改）。
- 本期窗口：**2026-12-10 00:00 → 2026-12-16 24:00（Asia/Shanghai）**。全文「本周」只指该区间。
- 期号说明：最近已发布的是第 24 期（运行日 2026-12-03，窗口 11-26 ~ 12-02）。第 25 期（运行日 2026-12-10，窗口 12-03 ~ 12-09）研究中断、未成稿、未发布，不补做、不把其窗口并入本期、不改号。第 20 期仍缺期。周环比对照第 24 期；12-03 ~ 12-09 的事项一律标「上期未刊窗口背景，非本周」。
- 读者：架构负责人 / 平台工程师（主），开发者（次）。透镜：主责 R1 + R3，协同 R2。按 Agent Harness 能力栈 8 个模块组织。
- 证据级（内部审计标签，读者稿不显示）：A 可核原始事实；B 具名披露或研究结果（未独立核实）；C 有限范围的独立佐证；D 欠证或争议。
- 分片：`shards/A|B|C|D/`、`shards/main/`。本稿所有事实以分片及其 `raw/` 快照为依据；分片之间的冲突以带原始时间戳的一方为准（已在 §15 列出）。

## 本期结论

**本周的主线：裁决落到每一次动作——一次授权只管一次动作，拿不准就拒绝，自动裁决先演练再上线。**

上期的结论是「Agent 先拿到身份，裁决再搬到 agent 之外」。本周没有出现新的裁决位置，变化发生在同一位置的粒度上：OpenAI Agents SDK 的预发布版把命令审批改成按次；OpenClaw 把 cron 与保存的脚本的权限检查从「准入时」改为「每次启动前」，并拒绝无法完整解析的 shell 命令；Claude Code 让放行规则不再覆盖经 `xargs` 间接执行的命令，并把保存的 SSH 与云登录从沙箱里拿走；Google 的语义治理策略转为正式可用，在 agent 之外逐个裁决模型提出的工具调用。同一周，Anthropic 开始在 API 一侧拒绝来自限定网络云沙箱的部分调用，说明「沙箱能连出去」不再等于「调用会被接受」。

六家以上的厂商在同一周做了方向相同的改动，这不等于问题已经解决。Google 的文档自己写明：不认识的响应格式与流式响应不经语义检查直接通过；OpenAI 的按次审批还在预发布线；各家对「检查不了」的处理分为拒绝、转交给人、放行三种。对企业来说，本周最实际的工作是三件：写清每种入口的「撤销何时生效」，清理按命令文本缓存的审批决定，核对升级后的默认值。

其余判断：

1. 托管运行时本周处于「平台版本换代后的补参数期」。AWS 只给 Runtime V2 补了 CPU 架构选择，Microsoft 只看到文档更新日与 SDK 拆包，Google 把评测沙箱接进了托管平台。更值得注意的是计费口径分叉：Foundry 按每个活跃会话的分配量计费，AgentCore Runtime V2 按实际使用量计费。
2. 计算机使用的执行面向两端拉开。OpenAI Skydive 把执行面放到用户本机桌面，用整屏实时视频流驱动，原文没有任何沙箱描述；Perplexity 把浏览器放进 agent 沙箱，Modal 推出带桌面的 Windows 沙箱。
3. 记忆层的主题是写入一致性与隔离边界。OpenViking 给文件写入加了条件写，Graphiti 1.0 的候选版把 `group_id` 改为必填，AWS 以开源方式发布了 NeptuneMemory。
4. 观测与评测平台把评测搬到线上，并集中修补安全与默认值。Phoenix 23.0.0 把在线评测做成主版本，Braintrust 修复了 remote evals devserver 的认证缺陷。
5. MCP 规范与 A2A 本周没有新版本，注册表连发九个版本，重点是把自动审核做成可演练的管线。

---

## §0 主线专题：授权决定为什么不再可复用

深挖笔记见 `shards/main/mainline-deepdive.md`。以下每行的依据都是已读原文。

### 0.1 六处实现对照

| 实现 | 时间（CST） | 一次授权管多大范围 | 检查不了时怎么办 | 原文自述的放行缺口 |
|---|---|---|---|---|
| Google 语义治理策略（正式可用） | 12-11 至 12-12 之间（太平洋时间 12-11，日级） | 模型响应里的每一个拟议工具调用：对照用户提示、对话历史与自然语言约束，由 agent 之外的策略引擎给出 `ALLOW` 或 `DENY`，拒绝时把该工具调用从模型响应中移除 | 字段畸形、无法可靠检查时在强制模式下拒绝（通用错误或 HTTP 502） | 不符合受支持格式的载荷绕过语义检查直接通过；完全无法解析的 2xx JSON 或未解压的压缩载荷可能通过；不支持流式模型响应；原始 MCP 流量不被评估 |
| OpenAI Agents SDK Python v1.0.0-alpha.7（预发布） | 12-15 02:53 | 一次命令启动。重试可以复用 `call_id` 与命令文本，但会得到新的 `approval_id` | 「Deny any scope you cannot verify. The SDK denies a launch when it cannot establish the scope.」 | SDK 不清除应用自己按命令文本或 call ID 缓存的旧决定，需要应用删除 |
| OpenClaw 2026.12.9 / 12.12 | 12-12 05:59 / 12-15 21:08 | cron、保存的脚本、重启的 stream 与延迟工作在每次启动前重检 requester 当前权限；shell 命令无法完整解析即拒绝，`full` 模式下也一样 | 拒绝，并给出边界：POSIX 命令须用 LF 行尾、长度不超过 131,072 个 UTF-16 代码单元、嵌套 shell 包装不超过两层 | Beam 访客、邀请与 @提及仍保留准入时的决定 |
| Claude Code 2.1.341 / 2.1.347、Claude Agent SDK 0.2.194 | 12-10 02:20 / 12-15 01:01 / 12-15 08:10 | 沙箱内命令默认读不到保存的 SSH 与云登录；`Bash(rm *)` 一类规则不再覆盖经 `xargs` 运行的同名命令 | auto 模式下安全检查不可达时默认拒绝；宿主可打开 `ask_when_auto_mode_cannot_check`，把这些调用交给人裁决，默认关闭 | 托管 hook 运行失败、超时或返回非法 JSON 时，`claude -p` 继续执行；2.1.348 为此新增 stderr 告警 |
| Claude API 对限定网络云沙箱的限制 | 12-15（平台发布记录，日级） | 按「调用做什么」与「key 属于哪个组织」两个维度在 API 一侧决定是否接受 | 被列出的调用返回 400、403 或 404；Messages API 的示例是 403「Access restricted by network policy. Contact IT Administrator.」 | 错误分阶段到达，文档提示现在能成功的调用也可能需要迁移 |
| MCP Registry v1.8.25 ~ v1.8.33 | 12-11 ~ 12-15 | 对已收录条目持续复审：扫描报告带签名，注册表据此生成审核裁决提案 | 自动裁决先在预览模式里与签名预览逐条对账，再进入生产扫描 | 治理规则的具体内容与文档本次未取得 |

### 0.2 三点归纳（主控判断）

1. **入口变多，快照式授权开始漏。** 本周的修复大多在封「派生路径」：OpenClaw 12.7 / 12.11 / 12.13 修的是 fork 聊天、跨房间共享、ACP 连接、配对设备上恢复 Codex、bot 账号加入 steering 时继承所有者权限；Claude Code 2.1.347 修的是规则经 `xargs` 间接匹配；Microsoft Agent Framework 1.28.0 隔离了父 agent 与被当作工具调用的子 agent 的审批状态。
2. **执行环境成了裁决依据。** OpenAI alpha.7 要求审批处理器核对工作目录与 `effective_sandbox` 的实际范围；OpenClaw 12.12 把 Gateway 策略延伸到 trusted worker 上的命令与文件改动，批准某程序不再连带批准经 `npx` / `pnpm exec` 运行。同一条命令在不同执行环境下得到不同的裁决。
3. **服务提供方开始在 API 一侧执行边界。** Anthropic 的做法说明，网络层允许出站不再等于调用会被接受。

### 0.3 「检查不了」的三种处理

- **拒绝**：OpenAI alpha.7、OpenClaw 12.12、Google 对畸形字段的处理。代价是形式特殊但合法的输入会被挡住，需要改写。
- **转交给人**：Claude Agent SDK 0.2.194 的可选开关，宿主应用因此要承担判断责任。
- **放行**：Google 文档写明不认识的格式与流式响应不经语义检查。评估时应先确认自己的 agent 响应是否在受支持格式内。

上线方法上，Google 的单策略演练与 MCP Registry 的预览对账是同一种做法：新规则先只记录裁决、不拦截，用日志配对比较「本会怎么判」与「实际怎么判」，再切到拦截。演练评估本身按次计费，高负载下会被采样。Google 单策略演练的发布记录日期是太平洋时间 12-16，是否落在本窗口内无法确定，只作背景。

### 0.4 与上期的关系

上期读者稿的建议里有一条「撤销不等于中断」，依据是 OpenClaw 12.1 的准入式授权与 Foundry 的旧策略保持。本周 OpenClaw 把 cron 这条入口改为运行前重检，自动化所有者被降权后，下一次启动会失败而不是沿用旧权限。这条建议需要修订为「按入口区分」：直接请求是权限降低即停止在途工作；cron 与保存的脚本是下次启动时重检；Beam 访客保留准入时决定。

### 0.5 证据边界

- Google 两页文档没有日期，读取方式为网页正文提取；发布记录是太平洋时间的日级日期，窗内条目没有具体时刻。
- OpenAI alpha.7 是预发布版本，稳定线 0.27.0 没有按次审批。
- MCP Registry 只读了 release 正文，治理规则未读。

---
## §1 模块 1 · Harness / Agent OS

分片：`shards/A/module-01-harness.md`、`-part-02.md`、`-part-03.md`。时间戳以 GitHub API `published_at`、npm registry `time`、PyPI `upload_time` 为准。

### 结论

1. OpenClaw 窗口内发布 8 个正式版（12.7 ~ 12.13 与 v2026.11.33）加 8 个 beta。两个大版本是 12.9（1,745 个 PR）与 12.12（1,278 个 PR）。产品没有迁出、更名或归档。
2. OpenClaw 的 LTS 通道基线首次前移：v2026.11.33 把基线从 10 月末换到 11 月末的签名产品基线，并把 12.5 / 12.6 时期进入主线的权限修正带进了 LTS 通道。
3. OpenAI Agents SDK Python v1.0.0-alpha.7 把命令审批改为按次，并开始校验 MCP 工具的输出。稳定线 0.27.0 是沙箱与 MCP 的补丁版。
4. Claude Code 窗口内发布 6 个正式版（2.1.341 / 345 / 346 / 347 / 348 / 349），主题是企业身份直连与沙箱内的凭证隔离；2.1.347 有四项破坏性变更。
5. ADK Java 2.0.0 带来图工作流，同时收紧三项安全默认值；Dify 1.21.0 把 Agent 控制面认证改为 fail-closed；LangGraph 与 LangChain 扩展了会话与工具接口。

### 状态表

| 对象 | 窗口内状态 | 版本 / 日期（CST） | 变化 | 是否破坏性 | 证据级 |
|---|---|---|---|---|---|
| **OpenClaw（必覆盖）** | 有动态，无迁出或更名 | 12.7：12-10 07:57；12.8：12-11 05:49；12.9：12-12 05:59；12.10：12-11 11:48；12.11：12-14 18:47；12.12：12-15 21:08；12.13：12-16 17:43；v2026.11.33：12-14 12:02；beta 8 个（12-10 ~ 12-16，仅标题级） | cron 运行前重检权限、命令无法完整检查即拒绝、worker 执行 Gateway 策略、配对默认只给私信权限、LTS 基线前移、空闲压缩默认开启 | 是（12.9、12.12、12.13，见深拆） | A |
| OpenAI Agents SDK（Python 稳定线） | 有动态 | 0.27.0：12-10 02:31 | 沙箱 ZIP 索引限额、MCP 传输错误脱敏、加密会话记录容错 | 否 | A |
| OpenAI Agents SDK（Python v1 alpha 线） | 有动态 | v1.0.0-alpha.7：12-15 02:53 | 命令审批按次、MCP 输出 schema 校验与固定上限、POSIX 网关以 `python -I` 启动 | 是（alpha 内） | A |
| OpenAI Agents SDK（JS） | 有动态，正文为空 | 0.23.2：12-10 02:29 | Release 正文只有标题；主分支提交含审批策略应用到预取工具、A2A 1.0 JSON-RPC 客户端（未发版） | 未取得 | A（存在）/ D（内容） |
| Anthropic Claude Code | 有动态 | 2.1.341：12-10 02:20；2.1.345：12-11 03:01；2.1.346：12-12 02:45；2.1.347：12-15 01:01；2.1.348：12-16 01:10；2.1.349：12-16 23:17 | 企业 IdP 登录、`customHeadersHelper`、沙箱凭证隔离、并发 subagent 上限 20 → 64 | 是（2.1.345 / 346 / 347 / 349，见深拆） | A |
| Claude Agent SDK（Python / TS） | 有动态 | Python 0.2.191：12-11 00:57；0.2.192：12-11 17:14；0.2.194：12-15 08:10；TS 0.3.341 ~ 0.3.349 与 CLI 同号 | `wait_for_background_agents`、`ask_when_auto_mode_cannot_check` | 否 | A |
| LangGraph / checkpoint / CLI | 有动态 | 1.3.1：12-10 09:28；1.3.2：12-11 01:48；1.3.3：12-12 08:30；checkpoint 4.4.0：12-15 06:29；cli 0.5.2：12-16 01:57 | TranscriptChannel 接入 Pregel；saver 接口新增 transcript 存储；`langgraph up` 加弃用警告 | 是（放弃 Python 3.10；弃用项） | A |
| LangChain / core | 有动态 | 1.6.0：12-11 05:20；1.7.0：12-15 08:01；core 1.9.5：12-15 05:09 | 客户端工具搜索中间件；PII 脱敏提前到流式与持久化之前 | 弃用项 | A |
| LangSmith SDK | 仅版本级 | 0.16.11：12-11 02:00；0.16.12：12-11 04:27；0.17.0：12-16 11:02 | 0.17.0 说明未取得 | 未取得 | A（存在）/ D（内容） |
| Google ADK Python | 有动态 | v2.16.1：12-10 02:38 | API toolset 在 401 时自动重载证书与 token | 否 | A |
| Google ADK Java | 有动态 | v2.0.0：atom 12-14 20:27，正文日期 12-11 | 图工作流；容器执行器默认严格沙箱；文件 URI 策略；`config_path` 限制 | 是 | A |
| Microsoft Agent Framework（Python） | 有动态 | python-1.28.0：12-16 03:38 | Foundry hosting RC 拆为共享基础设施与协议 host；工具结果跨失败保留；隔离父 agent 的审批状态 | 是（预览包拆分） | A |
| Microsoft Semantic Kernel | 无动态（核验入口：releases.atom） | 最新 python-1.48.0 为 12-08，窗外 | — | — | A |
| AutoGen | 无动态（核验入口：releases.atom，最新 2025-09-30） | — | — | — | A |
| Databricks Mosaic Agent | 无 agent 动态（核验入口：12 月日级发布记录） | — | 相关：12-15 Unity Gateway 翻译 Messages API 请求 | 否 | A（存在）/ D（机制） |
| Dify | 有动态 | v1.21.0：12-14 12:21 | 控制面认证 fail-closed；MySQL 隔离级别固定为 READ COMMITTED；内置 MCP server；接入外部 A2A 1.0 agent | 是 | A |
| CrewAI | 有动态，应用层为主 | 1.15.52：12-12 02:52 | 对话式 agent 与 agent projects 结束实验状态 | 否 | A |
| pydantic-ai | 有动态 | v2.81.0：12-12 02:51 | 新增 `BedrockAgentCoreSandbox`；Pax `protected_paths` | 否 | A |
| Strands harness-sdk | 有动态 | v0.8.0、python v1.70.0、typescript v1.29.0：12-16 05:33 ~ 05:39 | 弃用会话与上下文管理层；MCP connect 启动超时预算 | 是 | A |
| MCP Python SDK | 无动态（核验入口：releases.atom、PyPI，最新 2.3.0） | — | — | — | A |

### 深拆 1：OpenClaw 12.9 与 12.12——自动化改为运行前重检，命令改为无法检查即拒绝

- **做了什么**：12.9（12-12 05:59 CST，2,752 commits / 1,745 PR）把长对话的反复压缩换成九段式任务状态检查点，并写了三条与权限有关的改动：运行保存的脚本、重启的 stream 与延迟工作前重检 requester 当前权限；自动化转移需接收方接受，脚本、应用与进程授权不随转移；被策略拒绝的隔离 cron 运行不再报成功。12.12（12-15 21:08 CST，1,278 PR / 200 位贡献者）修复了「shell 命令可能不经所需审批就运行」的缺口，把 Gateway 工具策略延伸到 trusted worker 上的命令与文件改动。
- **怎么做的**：cron 保存的是 requester 身份，每次启动时重新解析其当前权限，而不是沿用保存时的权限快照；原文提示「Existing automations whose saved requester lost write access may fail at their next start」。命令审批对命令做完整解析，解析不了就拒绝；超长或多层包装的命令需要拆分或移入脚本。Gateway 与 worker 之间新增了策略协议，不支持策略的旧 worker 无法启动受影响的对话。批准某个程序不再连带批准经 `npx` / `pnpm exec` 运行它。沙箱准备不再在 Gateway 主机上运行 Git clean filter。
- **默认值**：12.11 起 `openclaw pairing approve` 默认只授予私信权限，要成为 owner 须加 `--owner`。12.12 起新生成的本地 Gateway TLS 证书使用 RSA-3072 与 SHA-384，既有证书与指纹不变；新增 `agents.defaults.cliLiveSessionMinFreeMiB`，默认 1024 MiB。12.12 的空闲压缩默认开启，条件是最近一次请求不少于 150,000 tokens 且模型支持后台保持会话，原文提示这会在用户不回来的情况下继续产生费用。
- **迁移**：12.9 移除了旧的 compaction 设置与插件导出，需运行 `openclaw doctor --fix`，且「Doctor configuration edits are not undone automatically by reverting code」；回滚代码不会撤销数据库迁移。12.13 起 `portal.session.open` 必须同时带 `sessionKey` 与 `environmentId`；legacy chat stream 在授权 operator 断开后停止，Companion 应用不需要改动。
- **意味着什么**：依赖 cron 的团队要确认自动化的 requester 仍有所需权限，否则下次启动会失败。trusted worker 必须与 Gateway 同批升级。默认开启的空闲压缩是一项新的持续性成本。
- **来源**：raw CHANGELOG `2026.12.9.md`、`2026.12.12.md`、`2026.12.7 / 8 / 10 / 11 / 13.md`；GitHub Release v2026.11.33｜https://github.com/openclaw/openclaw/releases｜`raw/feeds/gh-openclaw.json`｜读取范围：头部、Highlights、Security and Privacy 全节与 Automations 节。

### 深拆 2：v2026.11.33——LTS 通道的基线从 10 月换到 11 月

- **做了什么**：12-14 12:02 CST 发布，非预发布。正文称它是 gateway-only 的 `extended-stable` 版本、等同于 LTS，内容是「OpenClaw from the end of November 2026」加上关键安全更新、可靠性修复与新模型支持，发布时主线最新版为 2026.12.10。
- **怎么做的**：交付物与 10.34、10.35 相同，只有核心 npm 包、官方 npm 插件与 Gateway Docker 镜像，不含原生应用。新基线带回的改进包括：计划自动更新与用即将发布的版本预演升级、Gateway 重启后保留首条回复与子 agent 结果、OpenClaw ID、ClawHub agent templates，以及三条权限修正——限制谁可以停止无归属的工作、HTTP 工具调用先等待工具策略、需要沙箱的会话不上配对设备。
- **意味着什么**：LTS 不是停在 10 月的冻结线，而是「落后一个月度基线加回移安全修复」的滚动通道。跟 LTS 的部署会得到 12.5 / 12.6 时期的行为变化，它不是旧版本。支持期限与停止支持日期在正文中没有给出。
- **来源**：GitHub Release v2026.11.33｜https://github.com/openclaw/openclaw/releases/tag/v2026.11.33｜正文全文。

### 深拆 3：OpenAI Agents SDK Python v1.0.0-alpha.7——审批按次，MCP 输出开始校验

- **做了什么**：12-15 02:53 CST 发布（预发布）。命令审批改为每次尝试独立；MCP 工具的输出 schema 在发现阶段按与输入相同的限制校验，成功结果先校验大小再校验结构化内容；POSIX 沙箱网关以隔离模式重启 Python。
- **怎么做的**：审批处理器收到的请求带有 `command`、`cwd`、`sandbox_permissions` 与 `effective_sandbox`，重试时可能从默认沙箱变为要求提权。处理器仍返回布尔值。MCP 输出的固定上限是 JSON 2,048 个节点、64 KiB、32 层，文本内容 2,048 块；声明了输出 schema 的结果不符合时直接报错，原文提醒「Check for side effects before retrying a rejected result. The tool may have run.」
- **迁移**：按命令文本或 call ID 缓存审批决定的应用必须删除缓存。默认 User-Agent 改为 `Agents/Python 1.0.0a7`，精确匹配的代理白名单需要更新。
- **稳定线**：0.27.0（12-10 02:31 CST）没有 API 破坏性变更，修复集中在多租户沙箱的资源边界（ZIP 索引按可解压成员数限额、清理 Docker 容器与卷）与日志脱敏。
- **意味着什么**：第三方 MCP 服务器返回的大结果会在进入模型前被 SDK 拒绝，而工具可能已经执行。基于 alpha 线构建的平台需要重做审批缓存与 MCP 输出的契约测试。
- **来源**：GitHub Release v1.0.0-alpha.7｜https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.7｜正文全文（`raw/A/oa-alpha7-body.txt`）；raw CHANGELOG.md 0.27.0 段。

### 深拆 4：Claude Code 2.1.341 ~ 2.1.349——企业身份直连、沙箱凭证隔离、并发上限 20 → 64

- **做了什么**：2.1.341 新增 `customHeadersHelper`，用于需要短时 token 的网关；沙箱内命令默认不再读取保存的 SSH、云及类似登录，可用 `sandbox.filesystem.allowRead` 放行单个路径，或把 `sandbox.credentials.preset` 设为 `"none"` 全部放行。2.1.345 把 Workforce Identity（Vertex）与 Microsoft Entra ID（Foundry）登录加进 `/login`，限于 Enterprise Admin Console 管理的组织。2.1.347 新增 `inferenceIdpOidc` 托管设置，管理员配置它和 `ANTHROPIC_BASE_URL` 后，用户直接经企业身份提供商登录，不再需要 `apiKeyHelper` 脚本。2.1.349 把单会话并发 subagent 的默认上限从 20 提到 64，内存不超过 4 GB 时为 32。
- **破坏性变更**：2.1.345 起托管 `sandbox` 设置的非法值不再被忽略，可能限制命令或阻止启动。2.1.346 起 Linux 沙箱强制使用系统的 `bwrap` 与 `socat`。2.1.347 起 `CLAUDE_CONFIG_DIR` 设置后不再加载 `~/.claude` 指令；TLS 拒绝未标为证书颁发机构的根与中间证书；`Bash(rm *)` 一类规则不再覆盖经 `xargs` 运行的命令；Agent SDK 应用与 GitHub Actions 中带 shell 语法的只读 Bash 命令需要显式授权。2.1.349 起未信任工作区的自托管 runner 会忽略仓库里与内建同名的 agent。
- **意味着什么**：使用自建模型网关的企业可以让 Claude Code 不经 Anthropic 账号体系登录。依赖沙箱内用保存的 SSH 登录推送代码的流水线需要显式放行。并发上限提高后，API 用量可能成倍增加，可用 `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` 调回。
- **来源**：raw CHANGELOG｜https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md｜全文（`raw/A/cc-changelog.md`）；npm registry `time`。

### 深拆 5：Google ADK Java 2.0.0 与 Dify 1.21.0——默认值收紧

- **ADK Java 2.0.0**：图工作流把 agent、工具与代码连成图，由 `Workflow.builder()` 连边，节点可以选分支、并行汇合与回环，等待用户输入的节点可从会话事件恢复进度。三项默认值收紧：`ContainerCodeExecutor` 默认在每次执行时启用新建的加固容器（无网络、只读根文件系统、64 MiB `/tmp`、512 MiB 内存、128 个进程、60 秒超时、丢弃全部 Linux capabilities）；来自调用方新消息与 A2A 对端的带 URI 文件默认变成文本占位符；YAML 的 `config_path` 不得指向 agent 目录之外。自定义会话存储若逐列存储事件，需要新增 `output`、`nodeInfo`、`isolationScope` 等字段，否则暂停的工作流会从头开始。
- **Dify 1.21.0**：受保护的 dify-agent 路由在 `DIFY_AGENT_API_TOKEN` 未设置时返回 503，此前是放行；使用 MySQL 时隔离级别固定为 READ COMMITTED，并要求 `binlog_format=ROW`；Dify 工作区可通过内置 MCP server 接入 Claude Code、Codex 等；可接入外部 A2A 1.0 agent 并刷新其 Agent Card。
- **意味着什么**：升级 ADK Java 2.0 的 1.x 用户要检查自定义会话表。自托管 Dify 未配置该 token 的部署升级后，Agent 控制面会返回 503。
- **来源**：ADK Java v2.0.0 release｜https://github.com/google/adk-java/releases/tag/v2.0.0｜正文全文；Dify v1.21.0 release｜https://github.com/langgenius/dify/releases/tag/1.21.0｜正文全文。

### 深拆 6：LangGraph、LangChain、Microsoft Agent Framework、Strands

- **LangGraph 1.3.1 ~ 1.3.3 与 checkpoint 4.4.0**：新增 TranscriptChannel 并接入 Pregel 运行时；saver 接口新增 transcript 存储，配套发布 `langgraph-checkpoint-conformance 0.0.3`；放弃 Python 3.10；v3 事件流进入弃用。`langgraph up` 加了弃用警告与计费提示，LangChain 正把部署入口收敛到托管服务。
- **LangChain 1.6.0 / 1.7.0**：工具搜索从服务端能力变成客户端中间件 `ToolSearchMiddleware`，支持按需加载、embedding 检索与只搜索不加载；PII 中间件改为在输出流式返回或持久化之前脱敏。
- **Microsoft Agent Framework python-1.28.0**：Foundry hosting 预览包拆为共享基础设施加 Responses、Invocations 两种协议 host，A2A 成为可选协议 host；运行失败后已完成的工具结果仍与对应调用配对留在模型输入里，重试不会重复调用；GitHub Copilot 适配器隔离父 agent 的审批状态。
- **Strands harness-sdk v0.8.0**：弃用 conversation managers、ContextOffloader 与基于仓库的会话管理器并给出迁移指南；MCP connect 增加启动超时预算；client credentials 认证增加 `issuer`；Python 默认缓存工具定义（破坏性）。迁移指南原文未读。
- **来源**：各仓库 releases.atom 正文（`raw/A/atom-*.xml`、`raw/A/body-*.txt`）。

### 模块洞察

1. **授权决定不再可复用**是本周跨厂商的共同改动：OpenAI alpha.7 的按次审批、Claude Code 2.1.347 的规则收紧、Microsoft Agent Framework 1.28.0 的审批状态隔离、OpenClaw 12.9 的运行前重检，四家在同一周把「规则匹配或缓存的决定」改为「对实际执行动作的决定」。
2. **沙箱默认值集体收紧**：Claude Code 2.1.341 的凭证隔离、ADK Java 2.0 的严格容器、pydantic-ai 2.81.0 的 `protected_paths` 与 `workspace.untrusted_paths`、Dify 1.21.0 的 fail-closed。
3. **MCP 进入输出侧治理**：OpenAI alpha.7 校验 MCP 输出并设固定预算；Strands 给 MCP connect 加超时；Claude Code 2.1.346 把超过 50,000 字符的后台 MCP 结果落盘。
4. **会话层接口在扩展**：LangGraph 的 saver 接口、ADK Java 的会话存储字段、Strands 的会话管理器弃用、Claude Agent SDK 0.2.194 的后台结果保留，可恢复性正倒逼持久化层升级。
5. **JS 与 TS 侧信息偏少**：OpenAI Agents JS 0.23.2 的 release 正文为空，Claude Agent SDK TS 只能确认与 CLI 同号发布。

---

## §2 模块 2 · Runtime / Session / State

分片：`shards/B/module-02-runtime.md`、`shards/B/cn-cloud.md`。

### 结论

1. 托管 agent 运行时本周处于「平台版本换代后的补参数期」。AWS 的窗口内条目只有一条：AgentCore CLI 为 Runtime V2 指定 CPU 架构（12-11 03:00 CST）。它承接的「新建 runtime 默认 V2」在 12-08 03:00 CST，属于上期未刊窗口背景。
2. 计费口径分叉。Foundry Hosted Agents 按每个活跃会话分配的 CPU 与内存计费，而不是按实际使用；AgentCore Runtime V2 按 agent 实际使用量计费。
3. AWS 把 Lambda MicroVM 从 agent 运行时推到了 CodeBuild（12-15 00:10 CST）：每次构建独占一个 MicroVM，支持 Docker，最长 8 小时。agent 运行时与 CI 构建开始共用同一条隔离底座。
4. Google 把 Vertex AI 的服务并入 Gemini platform，Agent Engine 的发布记录改挂在「Gemini Enterprise Agent Platform」名下。按旧产品名订阅的渠道会显得静默。
5. 国内三家在本窗口内没有运行时、沙箱或浏览器级别的新发布记录。

### 状态表

| 对象 | 窗口内状态 | 版本或日期（CST） | 变化 | 是否破坏性 | 证据级 |
|---|---|---|---|---|---|
| AWS Bedrock AgentCore Runtime / CLI | 有动态（1 条） | 12-11 03:00 | `agentcore add runtime --cpu-configurations`：V2 microVM 选 ARM64 或 x86_64，默认 ARM64，创建后不可变 | 否 | A |
| AWS Bedrock AgentCore Runtime V2 默认 | 上期未刊窗口背景，非本周 | 12-08 03:00 | 新建 runtime 默认 platform version V2（快照启动、按实际使用计费） | 窗外 | A |
| AWS CodeBuild（Lambda MicroVM 计算） | 有动态 | 12-15 00:10 | 每次构建独占 MicroVM、支持 Docker、最长 8 小时；上限 32 GB / 16 vCPU / 128 GB | 否 | A |
| Google Vertex AI Agent Engine → Gemini Enterprise Agent Platform | 有动态（评测侧） | 12-15（太平洋时间，日级） | 预览：Harbor 沙箱内的环境评测 | 否 | A |
| Google Agent Platform Workbench | 例行更新 | 12-13、12-14 | 预装 Antigravity CLI 升到 1.5.27 等镜像维护 | 否 | A |
| Microsoft Foundry Hosted Agents | 文档在窗内更新，增量未取得 | 概念页 `ms.date` 12-13，`updated_at` 12-16 09:08 | 具体改动未取得；页面当前机制见深拆 3 | 未取得 | A（更新日）/ D（增量） |
| OpenClaw sessions / cron / Gateway | 有动态 | 见 §1 | 空闲压缩默认开启；Gateway 重启后保留回复；cron 结果保留；新增 5 个 Prometheus gauge | 见 §1 | A |
| E2B | 例行版本 | 8 个包，12-14 23:25 | 见 §3 | 是（JS SDK） | A |
| Modal（SDK） | 窗口外 | py/v1.7.1：12-17 04:38 | — | — | A |
| Daytona | 无动态（核验入口：releases.atom） | 最新 release 2026-06-25 | — | — | A |
| 阿里云百炼 Agent 平台 | 无动态（核验入口：Agent 平台「功能更新」页，12-17 08:09 快照） | 最新条目 12-09，窗外 | — | — | A |
| 火山方舟 Managed Agents / 云沙箱 | 无动态（核验入口：产品更新公告页） | 快照最新段 202611 | — | — | A |
| 火山引擎 Coze / 扣子更新日志 | 本次未取得（已试入口：1. `www.coze.cn/open/docs/guides/changelog`；2. `www.coze.com/open/docs/guides/changelog`，均为 JS 渲染空壳） | — | — | — | D |
| 腾讯云智能体开发平台 ADP | 有动态（计费） | 公告 12-14 09:58，生效 12-28 20:00 | 知识库内置向量模型向量化开始计费 | 成本变化 | A |
| 腾讯云 CodeBuddy → WorkBuddy Code | 有动态（更名，仅标题） | 12-16 11:25 | 更名及计费项名称变更，正文未读 | 待核 | B |

### 深拆 1：Foundry Hosted Agents 与 AgentCore Runtime V2——两种计费口径

- **Foundry（页面当前内容）**：每个会话运行在自己的 VM 隔离沙箱里，首个请求到达时按需创建。空闲超时按 agent 版本配置，范围 2 ~ 240 分钟，默认 15 分钟；超时后平台回收算力并保留会话文件系统（`$HOME` 与 `/files`），同一会话 ID 再次被引用时恢复；30 天不活动永久删除。没有副本数或预热池可配。原文：「Billing is based on the CPU and memory allocated to each active session, not what your code uses」。规格从 0.25 vCPU（3 GiB `$HOME`）到 16 vCPU（100 GiB）。每次创建版本产生不可变版本，一个端点同一时间只服务一个版本。协议有 Responses、Invocations、Invocations over WebSocket、原生 Activity、A2A passthrough（预览，不支持 A2A v0.3）。每个 hosted agent 部署时自动获得专用的 Entra ID agent identity。
- **AgentCore Runtime V2**：V2 从快照启动 agent，冷启动不随并发与镜像大小变化，按 agent 实际使用量计费（12-07 披露，背景）。本周的 CPU 架构选择只对 V2 有效，架构是 runtime 资源的不可变属性，换架构必须新建 runtime。
- **意味着什么**：高并发、低利用率的 agent 在 Foundry 上的成本会被分配量放大，需要靠缩短空闲超时与主动停止会话控制。选 AgentCore V2 时要同时决定 CPU 架构，依赖 x86 专有二进制的 agent 需要显式选 x86_64。
- **来源**：Microsoft Learn《Hosted agents in Foundry Agent Service》｜https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/hosted-agents｜正文全文。AgentCore 发布说明｜https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/release-notes.html｜RSS 日级。

### 深拆 2：Google——Harbor 沙箱环境评测与产品名迁移

- **做了什么**：发布记录日期 2026-12-15（太平洋时间）。预览版可在客户自己的 Google Cloud 项目内，用隔离容器评测 agent 的多步任务（shell、文件、skill、编码），评测同时对确定性 verifier 的结果与执行轨迹打分。
- **怎么做的**：入口是 v1beta1 REST API 与 Cloud 控制台。预览版使用 `antigravity-cli` 作为 harness，需要区域端点，使用客户自管的 run-as 服务账号；不支持端到端 CMEK 与 VPC Service Controls。
- **产品名迁移**：Vertex AI 发布记录页顶部写明「Vertex AI's services are now part of the Gemini platform」。该页窗内只有 Workbench 镜像更新，Agent Engine 的条目改在总发布记录的 Gemini Enterprise Agent Platform 下。
- **意味着什么**：运行 agent 的平台与评测 agent 的沙箱放在同一个产品名下，评测与运行时共用项目边界。受监管环境暂不可用。跟踪 Google 运行时要改读新的产品名。
- **来源**：Google Cloud 发布记录｜https://cloud.google.com/release-notes｜2026-12-15 PT｜条目全文。

### 深拆 3：AWS CodeBuild 的 Lambda MicroVM 计算

- **做了什么**：CodeBuild 新增 Lambda MicroVM 计算类型，每次构建独占一个 MicroVM，支持 Docker，构建超时最长 8 小时，现有 buildspec 不变。可用区域 24 个，不含中国区。
- **怎么做的**：MicroVM 作为与 EC2、Lambda、GPU 并列的计算类型，复用 Lambda 的隔离技术并放宽了时长与容器限制。原文没有给出 MicroVM 的具体实现与网络、权限模型细节。
- **意味着什么**：需要托管代码执行面的平台团队可以直接使用，按秒计费。它与 AgentCore Runtime V2 一起说明 AWS 在把 microVM 作为从 agent 到 CI 的统一执行底座。
- **来源**：AWS What's New｜https://aws.amazon.com/about-aws/whats-new/2026/12/codebuild-lambda-microvm-support/｜正文全文。

### 深拆 4：腾讯云 ADP——知识库内置向量模型开始计费

- **做了什么**：公告《【智能体开发平台 ADP】关于知识库内置向量模型开始计费的公告》，发布于 12-14 09:58 CST。自北京时间 2026 年 12 月 28 日 20:00 起，使用 ADP 内置向量模型（youtu-embedding、youtu-embedding-llm）进行向量化按实际 token 用量计费，采用 PU 抵扣模式。两款模型的现金折算价为 0.5 元 / 百万 tokens，PU 资源结算价为 500 PU / 百万 tokens。
- **意味着什么**：知识库规模大、文档更新频繁的用户在此之后成本上升。这是国内 agent 平台把隐含的 embedding 成本显式化的一个样本，与 AWS 本周 Cost Categories 支持 Bedrock 属性同属成本归集主题。
- **来源**：腾讯云公告｜https://cloud.tencent.com/announce/detail/2615｜正文全文。

### 模块洞察

1. 「每会话一沙箱」正在成为托管 agent 运行时的共识形态，计费口径却相反。采购对比时，计费口径比单价更决定总成本。
2. microVM 从 agent 运行时外溢为通用执行原语。
3. 状态层倾向于独立于运行时：Foundry 把会话文件、对话历史、键值状态存储拆成三种生命周期；NeptuneMemory 以 MCP server 形式提供跨会话记忆（见 §6）。
4. 开源运行时本周的重心是长会话与后台任务的可恢复性：OpenClaw 的空闲压缩、cron 结果保留、Gateway 内存指标。
5. 评测与沙箱开始合流：沙箱不只用来跑代码，也用来复现 agent 行为并打分。

---

## §3 模块 3 · Sandbox / Computer Use / Browser

分片：`shards/B/module-03-sandbox-browser.md`、`shards/main/main-leads.md`。

### 结论

1. 计算机使用的执行面向两端拉开。一端是 OpenAI Skydive（12-14）：把执行面放到用户本机桌面，用整屏实时视频流驱动，原文没有任何沙箱描述。另一端是 Perplexity Agent API 的浏览器（12-10）：Chromium 运行在 agent 的沙箱里，按沙箱计费。
2. Anthropic 从 12-15 起在 API 一侧拒绝来自限定网络云沙箱的部分调用。沙箱的边界不再只由网络策略定义，还由被调用服务按「调用方用谁的凭证」执行。
3. Modal 推出 Windows Sandboxes（Beta，12-14）：Windows Server 2025 microVM，自带 1920×1080 桌面，截图与鼠标键盘库可以直接在 `exec()` 内使用。
4. 给模型的页面接口在向结构化文本倾斜：Perplexity 用 accessibility tree，agent-browser 0.45.1 改为回传增量。
5. AWS、Azure、Google 的托管 Browser 与 Code Interpreter 工具本周没有发布说明级更新。

### 状态表

| 对象 | 窗口内状态 | 版本或日期（CST） | 变化 | 是否破坏性 | 证据级 |
|---|---|---|---|---|---|
| Anthropic Claude Managed Agents（限定网络云沙箱） | 有动态 | 12-15（日级） | Claude API 拒绝来自限定网络云沙箱的部分调用，例如带其他组织 API key 或 token 的调用；错误分阶段到达 | 是（对在沙箱内用其他组织凭证调 Claude API 的代码） | A |
| Anthropic Managed Agents（压缩追踪） | 有动态 | 12-16（日级，是否入窗不确定） | API tracing 覆盖 Managed Agents 会话的 compaction | 轻微 | A |
| OpenAI computer use（Skydive） | 有动态 | 12-14（美国日期） | 实时视频流驱动本机桌面；用量计入 ChatGPT 与 Codex 额度 | 否 | A / B |
| Perplexity Agent API Browser | 有动态（名单外） | 12-10 | Chromium 在 agent 沙箱内；23 个函数；按沙箱计费 | — | A / B |
| Modal Sandboxes | 有动态 | 2026-12-14（changelog 日期） | Windows Sandboxes（Beta） | 否 | A |
| E2B | 有动态 | e2b@2.68.0 等 8 个包，12-14 23:25 | JS SDK 的 HTTP 客户端内化；代理不被支持时改为报错；`@e2b/desktop@2.5.1` 修复点击卡顿 | 是（`ApiClient.api` 类型） | A |
| Vercel agent-browser | 有动态 | v0.45.1：12-15 10:25 | `--observe` 动作后增量观察；实验性 poppy join | 未取得（Breaking 段未读） | A |
| Stagehand | 仅 dev 预发布 | 12-15 ~ 12-16 | 依赖升级等 | — | B |
| browser-use | 无动态（核验入口：releases.atom；最新 1.0.12 为 12-09，上期未刊窗口） | — | — | — | A |
| Browserbase | 无动态（核验入口：changelog，最新 12-03，窗外） | — | — | — | A |
| Daytona | 无动态 | — | — | — | A |
| AWS AgentCore Browser / Code Interpreter | 无动态（核验入口：AgentCore 发布说明 RSS） | — | — | — | A |
| Microsoft Foundry Code Interpreter / Browser 工具 | 无发布说明级动态 | — | — | — | A |

### 深拆 1：Skydive 与 Perplexity Browser——两个方向

- **Skydive**：OpenAI 于 2026-12-14 发布，ChatGPT 的 macOS 桌面应用新增 computer use 界面，用户用语音或文字指挥模型点击、输入、浏览应用。原文称不再使用「截图、行动、再截图」的循环，而是「sends a live video feed of the entire desktop」，语音「goes straight into the model as a stream of audio tokens」。用户输入优先于 agent 输出；停止按钮或连按两次 Esc 可以中止；发消息、永久删除文件等操作前会暂停数秒请求确认。屏幕视频与麦克风音频「never stored or retained」，安全检查触发警报时可以保留提示词转录、屏幕文字摘要与操作记录。可用性是 macOS 上的 Pro（欧洲经济区、英国、瑞士以外）与全球 Business Premium，Windows 原文写「即将推出」。沙箱、会话、凭证与工具清单原文均未说明。厂商自述、未独立核实的数字：比现有 computer use 快 10 倍以上；Default 档 17 倍、Fastest 档 26 倍；OSWorld 2.1 上每任务约 2 分钟，此前约 11 分钟。
- **Perplexity Browser**：2026-12-10 发布，Agent API 的 agent 可以使用 Chromium 到达 search 与 fetch 到不了的页面。原文：「The browser runs Chromium in the agent's sandbox」。模型拿到的是页面的 accessibility tree 文本视图，重新读取只返回变化部分，截图按需提供。共 23 个函数，分 Read、Screenshot、Navigate、Act、Files、Low level 六组，其中 `browser_cdp` 可以发送原始 CDP 命令。高、xhigh、ultra 三档 effort 默认包含浏览器。原文：「Sandbox pricing includes browser use, so there isn't a separate browser fee.」跨请求的会话持久化、登录态与代理配置原文未提及。
- **意味着什么**：两种设计对应两套隔离与审计边界。执行面在用户本机时，边界取决于端点；执行面在托管沙箱时，边界由平台执行。
- **来源**：OpenAI《Meet Skydive》｜https://openai.com/index/meet-skydive/｜正文全文（网页提取）。Perplexity《Introducing the Browser in the Agent API》｜https://www.perplexity.ai/hub/blog/introducing-the-browser-in-the-agent-api｜正文全文（网页提取）。

### 深拆 2：Claude API 对限定网络云沙箱的限制

- **做了什么**：Claude Platform 发布记录 2026-12-15：「The Claude API has started to reject more calls from Claude Managed Agents cloud sandboxes with limited network access, such as calls with another organization's API key or token. The errors reach sandboxes in stages.」
- **怎么做的**：限制适用于 `allowed_hosts` 允许沙箱代码访问 api.anthropic.com 的情形。是否失败取决于调用做什么以及 key 属于哪个组织。文档给出的例子：删除记忆库时，任何组织的 key 都失败；读取会话时，会话所属组织的 key 不受影响，其他组织的 key 失败。「其他组织」包括同一家公司的第二个组织。被列出的调用返回 400、403 或 404。文档建议把这类调用移出沙箱，并明确「Do not replace another organization's key with an API key or access token from the session's organization」。
- **意味着什么**：在沙箱内让代码再调一次模型做子任务的设计，尤其是多组织的用例，需要把调用移到应用一侧。对其他沙箱厂商的启示是，网络层允许列表不再足以描述权限。
- **读取范围**：入口页与一张表格的开头；逐条调用清单的子页未完整读取。
- **来源**：Claude Platform 发布记录｜https://platform.claude.com/docs/en/release-notes/overview｜全文。文档《Claude API restrictions in limited sandboxes》｜https://platform.claude.com/docs/en/managed-agents/limited-sandbox-api-calls｜正文全文。

### 深拆 3：Modal Windows Sandboxes 与 E2B 2.68.0

- **Modal**：把 Windows Image 传给 `Sandbox.create()`，即可使用与 Linux 相同的 Sandbox API。每个 Windows VM 至少 2048 MiB 内存，CPU 最低与默认 0.125，磁盘 512 GiB。自带 1920×1080 桌面，Pillow、mss、pyautogui、pywinauto、Windows UI Automation 可以直接在 `exec()` 内工作。可以对已启动的沙箱做内存快照并从中恢复，用于评测或 computer use 循环的快速启动；从同一快照恢复的沙箱共享同一机器身份。不支持 `snapshot_directory()` 与 `mount_image()`，不支持 Secret 注入与 HTTPS 解密型出站策略。定价为 CPU 每 CPU 每小时 0.2129 美元、内存每 GiB 每小时 0.0240 美元。
- **E2B**：JS SDK 2.68.0 用内部的最小 HTTP 客户端替换 openapi-fetch；在不支持代理的运行时抛出 `InvalidArgumentError`，不再静默绕过代理；`lifecycle.onTimeout` 变为可选，文档化的默认值是 `kill`。`@e2b/desktop@2.5.1` 修复了点击已在本机目标位置时卡住约 15 秒的问题。
- **意味着什么**：沙箱产品的竞争点从能否运行代码，转向能否低延迟地操作真实桌面软件。企业可以在托管 microVM 内运行依赖 Windows 专用软件的 agent，要注意内存快照共享机器身份，以及 Windows 上暂不支持 Secret 注入。
- **来源**：Modal Changelog｜https://modal.com/changelog｜2026-12-14；Modal Docs《Windows Sandboxes》｜https://modal.com/docs/guide/sandbox-windows｜正文全文。E2B releases｜https://github.com/e2b-dev/E2B/releases/tag/e2b%402.68.0｜正文全文。

### 深拆 4：Vercel agent-browser 0.45.1、WebMCP、HarnessAgent v2

- **agent-browser 0.45.1**：`--observe` 在动作与等待命令之后返回有界的快照增量，等待 CDP 请求结束，并暴露失败的 HTTP 响应与未捕获的页面错误。WebDriver 后端（Ladybird、Safari、iOS）的 `@eN` 引用可以跨 shadow root 与 iframe。
- **WebMCP**：Vercel 博客 12-15 介绍一个提议中的浏览器 API。网页把功能注册为带名称、自然语言描述与可选 JSON Schema 的工具，agent 直接调用。它在页面自身的 JavaScript 运行时内执行，使用访客既有的会话，不把这些数据交给 agent。它只借用 MCP 的 tools、descriptions、schemas 词汇，不实现 MCP 协议。Vercel 引用 Shopify Engineering 的数据：在结账基准中每次尝试时间从 27.4 秒降到 10.3 秒，成本下降 58%（厂商引用，未独立核实）。
- **HarnessAgent v2**：Vercel AI SDK 12-16 的更新加入 durable execution；`@ai-sdk/sandbox-vercel` 可按 `sandboxId` 恢复沙箱会话；`sandboxConfig.trustPolicy` 控制是否加载工作区指令文件、skills 与 harness 设置。
- **意味着什么**：除了给模型看 DOM 或可访问性树、给模型看视频流，站点主动提供结构化工具是第三条路径。页面级协议会分流一部分「点击」需求。
- **来源**：https://github.com/vercel-labs/agent-browser/releases/tag/v0.45.1（New Features 段）；https://vercel.com/blog/making-the-web-agent-native-with-webmcp（关键词段）；https://vercel.com/changelog/harnessagent-v2-durable-execution（全文）。

### 模块洞察

1. 「在哪执行」重新成为产品选择。选型时先回答执行面在端点还是在云上。
2. 沙箱边界的执行者从网络层扩展到服务层。Anthropic 在 API 侧按凭证归属拒绝沙箱内调用，E2B 让代理不能被静默绕过。
3. 观察接口的 token 成本是浏览器工具共同的优化目标：agent-browser 回传增量，Perplexity 给出文本树且只返回变化部分，Skydive 用视频流替代离散截图。
4. 本周的实质变化来自平台方，传统沙箱与浏览器开源栈以例行版本为主。

---

## §4 模块 4 · Tool Gateway / Protocol

分片：`shards/C/module-04-protocol-gateway.md`、`shards/main/gap-google.md`。

### 结论

1. MCP 规范与 A2A 本周没有新版本，仓库里只有文档与集成清单的提交。MCP 最新 release 仍是 2026-07-28，A2A 最新是 v1.1.0-rc（2026-10-29）。
2. MCP Registry 在 12-11 ~ 12-15 连发九个版本（v1.8.25 ~ v1.8.33），主线是把扫描结果做成带签名的裁决提案，先在预览里演练，再进入生产扫描。
3. 工具网关开始进入 harness 的会话生命周期：Composio CLI 0.6.7（12-14）新增 agent hooks 与面向 Claude Code、Codex 的托管安装。
4. 网关与 SDK 在共同修补「单个 MCP 服务器拖垮整体」：AgentCore Gateway 可以跳过列举时失败的 target（12-16 03:00 CST），Strands 给 MCP connect 加启动超时（12-16）。
5. Google API hub 开始登记三家的 agent（12-11 太平洋时间，预览）。

### 状态表

| 对象 | 窗口内状态 | 版本或日期（CST） | 变化 | 是否破坏性 | 证据级 |
|---|---|---|---|---|---|
| MCP 规范 | 无新版本（核验入口：releases.atom、commits atom；窗内 3 个文档提交） | 最新 release 2026-07-28 | 仅文档维护 | 否 | A |
| MCP Registry | 有动态 | v1.8.25 ~ v1.8.33：12-11 ~ 12-15 | 签名扫描提案、审核预览、生产扫描、AI Catalog、结构化发布错误 | 未见破坏性标注 | A |
| MCP TypeScript SDK | 无窗内版本（npm 下一个版本 1.32.3 为 12-17，窗外） | — | — | — | A |
| MCP SEPs | 索引可读，窗内无新建 SEP（核验入口：modelcontextprotocol.io/seps） | Final 45、Accepted 1；Created 最新 2026-10-05 | — | — | A |
| MCP files 草案 | 无窗内提交、无 release（核验入口：`modelcontextprotocol/experimental-ext-filesystems` 的 commits 与 releases API） | — | — | — | A |
| MCP 官方博客 | 无窗内文章（核验入口：blog.modelcontextprotocol.io，最新 2026-11-24） | — | — | — | A |
| A2A | 无新版本；窗内 3 个文档提交 | 最新 v1.1.0-rc | 集成清单与 partner PR 指南 | 否 | A |
| Composio | 有动态 | CLI 0.6.7：12-14；py 0.36.1 / 0.36.2：12-15 | agent hooks、托管安装、登录确认码、停止 PostHog 遥测 | 未见破坏性标注 | A |
| Arcade | 窗内有提交，版本号未取得（已试入口：GitHub releases 与 tags API 均为空；PyPI `arcade` 最新 2026-10-05；npm `arcade`） | 提交 12-11、12-15 | 打包依赖为 runner wheels、登录回调页校验 | — | A（提交）/ D（版本） |
| Nango | 有动态 | v0.72.9：12-14 16:41；v0.72.10：12-15 00:47 | 工具调用去重键、过期 API key、按账号禁用公钥连接、用量计量 | 未见破坏性标注 | A |
| Pipedream Connect | 无产品动态（核验入口：commits atom，窗内 2 个 CI 配置提交） | — | — | — | A |
| Amazon Bedrock AgentCore Gateway | 有动态 | 12-16 03:00 | `listingFailureMode = SKIP_FAILED` | 否 | A |
| Google Agent Gateway / Toolbox（genai-toolbox） | 窗内有提交、无 release（最新 v1.20.0 为 12-04） | 提交 12-14 ~ 12-16 | 其中一条带破坏性标记的修复：Snowflake source 不再默认使用 ACCOUNTADMIN 角色 | 未发版 | A（提交标题） |
| Google API hub（agent 登记，预览） | 有动态 | 12-11 ~ 12-12（太平洋时间 12-11，日级） | 上传 A2A agent card；从 AWS Bedrock AgentCore 与 Azure AI Foundry 自动发现 agent | 否 | A |
| Google Apigee（MCP 参数投递） | 日期不确定，未计入 | 12-16（太平洋时间） | MCP 工具参数按 OpenAPI 声明的位置投递 | — | A（内容）/ D（是否入窗） |
| Azure API Center / APIM | 本次未取得（已试入口：1. Azure API Management 文档仓库 commits API，404；2. Azure Updates 的 6 个入口见 §8） | — | — | — | D |

### 深拆 1：MCP Registry v1.8.25 ~ v1.8.33

- **做了什么**：v1.8.26 加扫描摘要与可预览的批量驳回；v1.8.27 让注册表返回结构化的发布错误与字段级校验反馈；v1.8.29 导入带签名的扫描报告并预览自动审核裁决；v1.8.30 为每个 stack 配置扫描签名密钥，并把签名密钥与注册表凭证隔离；v1.8.31 开启为期七天的生产扫描预览，启用 AI Catalog；v1.8.33 加入可选审核规则、带签名的扫描历史与受保护的恢复流程。
- **怎么做的**：扫描器产出的报告带签名。注册表导入后生成审核裁决提案，原文要求「Rehearse full moderation decisions against the signed preview」，先在预览模式里与签名预览逐条对账，再进入生产。AI Catalog 是一份活跃的远程 MCP server 的实验性目录，多个注册表副本共享同一份定时快照。发布端会检查 token 是否过期并续订 GitHub Actions 的 OIDC 凭证；`--skip-existing` 只接受完全相同的 active 版本，重复提交默认仍然失败。
- **意味着什么**：注册表从「发布即入库的目录」变成带审核流水线的基础设施。上期它的改动是限制记录与元数据大小，本周是对已收录条目持续复审。AI Catalog 仍是实验性的，不宜当作稳定的发现入口。
- **来源**：https://github.com/modelcontextprotocol/registry/releases.atom｜release 正文全文。

### 深拆 2：Composio CLI 0.6.7 与 Nango v0.72.9 / v0.72.10

- **Composio**：hooks 由 CLI 自己登记和拥有（`composio internal hook session-start|user-prompt-submit`），不是写进 harness 的配置文件；`composio setup --managed` 校验托管 skill 并登记 hooks，面向 Claude Code 与 Codex。登录改为发起登录的终端必须就是完成登录的那个：CLI 在登录 URL 旁打印确认码，用户核对浏览器批准页是否显示同一确认码。CLI 不再向 PostHog 发送遥测。
- **Nango**：v0.72.10 在 scheduler、orchestrator 即时路由、server 与 node-client 的 `callTool` 上加了去重键，重试不会变成重复调用；把工具调用、同步执行次数与同步数据传输量计入用量并导出给计费系统。v0.72.9 支持过期的 API key，新增可按账号禁用公钥连接的开关。其余条目只读到 changelog 标题。
- **意味着什么**：工具接入的位置从「给 harness 一个 MCP endpoint」前移到会话启动与每次提交提示的时刻，网关厂商因此获得了在 harness 生命周期里注入上下文的位置，同一版本里的登录确认码与关闭遥测是对这一位置的约束。agent 成为工具调用的主要来源后，调用方的重试会放大为下游的重复副作用，去重键把幂等性做成了平台能力。
- **来源**：Composio docs changelog｜https://docs.composio.dev/docs/changelog/2026/12/14.md｜正文全文。Nango releases｜https://github.com/NangoHQ/nango/releases｜release body 全文。

### 深拆 3：AgentCore Gateway 与 Google API hub

- **AgentCore Gateway**：DYNAMIC 列举模式下，默认一个 MCP server target 失败，网关就停止列举，其后的 target 对客户端不可达。新设置 `listingFailureMode = SKIP_FAILED` 让网关跳过失败的 target，返回带分页游标的一页，并在 `_meta.skippedTargets` 里列出被跳过的 target 与原因。适用于 `tools/list`、`prompts/list`、`resources/list` 与 `resources/templates/list`。默认行为没有改变。
- **Google API hub**：API hub 把 AI agent 与 API、MCP 工具一起编目。上传 A2A agent card（v0.3 或 v1.0）后，每个 skill 被解析成可检索条目；两个内置插件从 AWS Bedrock AgentCore 与 Azure AI Foundry 自动发现 agent 并导入名称与描述；使用 MCP、HTTP、WebSocket 的 agent 只导入元数据。元数据同步默认每 6 小时一次，发现是只读的：「your agents are never invoked, and nothing is written back to AWS or Azure」。
- **意味着什么**：一个云厂商的编目服务开始跨云聚合三家的 agent 元数据。它是清单，不是调用入口。
- **来源**：AgentCore 发布说明 RSS｜https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/release-notes.html；Google Cloud 发布记录｜https://cloud.google.com/release-notes｜2026-12-11 PT。

### 模块洞察

1. 控制点正从「工具目录」向「调用路径上的每一步」铺开：Registry 在收录之后持续复审，Composio 把钩子装进会话启动与提示提交，AgentCore Gateway 处理列举阶段的失败。
2. 自动裁决开始要求可演练。Registry 的签名提案与预览对账，与上期 AWS Greenlight 的「规则先找出缺口再部署」是同一种工程取向。
3. 规范层继续静默，协议层的新想法仍停在个人草案。
4. MCP 协议版本 2026-07-28 开始出现在默认值里：OpenViking v0.5.9 把依赖升到 `mcp>=2.3`，Langfuse AI Gateway 的 MCP 代理只接受这一版本（见 §6、§7）。

---

## §5 模块 5 · Identity / Auth / Permission

分片：`shards/C/module-05-identity.md`、`shards/main/gap-google.md`、`shards/A/module-01-harness-part-02.md`。

### 结论

1. 上期主线的几项 AWS 产品（IAM agent and workload identity、Greenlight、Credential Broker / Daemon）在本窗口内没有新的公开披露。AgentCore 发布说明里与身份相关的条目经 RSS 复核均在 12-02 披露，属于第 24 期窗口。
2. 带日级时间戳的是身份传播的覆盖面：AWS Quick 把 trusted identity propagation 扩展到 IAM 联邦用户（12-16 02:52 CST）；IAM Identity Center 一个实例可以连接多个外部身份提供商（12-16 16:00 CST）。
3. 身份的落点从「agent 的凭证」扩展到「运行 agent 的人如何经企业身份提供商进入 agent」：Claude Code 本周分三步把企业 IdP 登录做成产品能力。
4. Google 的语义治理策略按 agent 身份取回约束，接入条件是 agent 以 `AGENT_IDENTITY` 身份并经 Agent Gateway 部署。上期「Agent 拿到身份」在本周有了新的用途：身份被用来查找适用于这次调用的规则。
5. 标准侧的进展仍是个人草案：flow labels -03（12-15）与 Intent Token -05（12-11）。

### 状态表

| 对象 | 窗口内状态 | 版本或日期（CST） | 变化 | 是否破坏性 | 证据级 |
|---|---|---|---|---|---|
| AWS IAM agent and workload identity | 无窗内新披露（核验入口：What's New RSS 索引、AgentCore RSS） | — | — | — | A |
| AWS Greenlight / Credential Broker / Credential Daemon / TIP | 无窗内新披露（核验入口同上） | — | — | — | A |
| AgentCore Policy 按 `originIdentity` 匹配；Agent Registry 工作负载隔离 | 第 24 期已披露，非本周 | RSS 12-02 03:00 | — | — | A |
| AWS Quick：IAM 联邦用户的 trusted identity propagation | 有动态 | 12-16 02:52 | 查询 Redshift、Athena 连接器与 Bedrock managed knowledge bases 时逐请求带上用户身份 | 否 | A |
| AWS IAM Identity Center：多个外部身份提供商 | 有动态 | 12-16 16:00 | 单实例最多连接 3 个 SAML 2.0 外部 IdP | 否 | A |
| AWS Network Firewall：Agentic Offensive Frameworks | 有动态 | 12-15 02:00 | 托管规则组加入 11 个攻击侧 agent 框架的入侵指标，默认开启 | 否 | A |
| Claude Code 企业身份入口 | 有动态 | 2.1.341：12-10 02:20；2.1.345：12-11 03:01；2.1.347：12-15 01:01 | `customHeadersHelper`；Workforce Identity 与 Entra ID 登录；`inferenceIdpOidc` | 见 §1 | A |
| Claude Platform「sign in with Claude」、Rust SDK（支持 Workload Identity Federation） | 日期不确定，未计入 | 12-16（日级） | 公测 | — | A（内容）/ D（是否入窗） |
| Google Agent Identity | 有动态（一条） | 12-15 ~ 12-16（太平洋时间 12-15，日级） | `gcloud agent-identity auth-providers resolve-authorization` 转 GA | 否 | A |
| Google Agent Identity for GKE GA | 日期不确定，未计入 | 12-16（太平洋时间） | 每个 agent 工作负载获得自动轮换的 X.509 证书与证书绑定的访问令牌和 ID token | — | A（内容）/ D（是否入窗） |
| Google Agent Identity 文档 | 本次未取得（已试入口：1. `cloud.google.com/iam/docs/agent-identities`，404；2. `cloud.google.com/kubernetes-engine/docs/how-to/agent-identity`，404；另上期 2 个路径 404） | — | — | — | D |
| Microsoft Entra Agent ID | 无窗内更新（核验入口：文档元数据 `ms.date` 2026-06-19） | — | — | — | A |
| IETF：draft-correa-oauth-aat-flow-labels-03 | 有动态（个人草案） | 12-15 | 「读过什么」作为令牌的第三维；关键扩展；20 个一致性向量 | — | A |
| IETF：draft-chen-oauth-agent-intent-token-05 | 有动态（个人草案） | 12-11 | Intent Token 由授权服务器或策略决策点换取短时下游令牌 | — | A |
| IETF：draft-ietf-oauth-v2-1-18 | 有动态（非 agent 专属） | 12-11 | OAuth 2.1 新版本，状态为早期评审 | — | A |
| Arcade / Composio / Nango / Pipedream auth | 有动态（随 §4） | 12-14、12-15 | Composio 登录确认码；Nango 过期 API key | 否 | A |
| OpenClaw 授权与配对 | 有动态 | 见 §1 | 配对默认只给私信权限；角色、房间与会话的边界在派生路径上保持 | 是 | A |
| Nubank「Nubank para IAs」（名单外） | 线索，页面无日期 | HN 12-15 09:24 讨论 | AI 准备支付，用户在 App 内逐笔批准，有按笔与按日限额 | — | A（内容）/ D（日期） |

### 深拆 1：AWS Quick 与 IAM Identity Center

- **AWS Quick**：用户经 Quick 查询 Amazon Redshift、Athena 连接器，或从 Bedrock managed knowledge bases 取内容时，Quick 随请求传递该用户身份，CloudTrail 记录是哪个用户发起。对由 Lake Formation 治理的数据，表级与列级权限按该用户执行。此前只支持经 IAM Identity Center 的身份传播。
- **怎么做的**：管理员先在 IAM SAML provider 上配置 trusted identity propagation，再在 Quick 里按数据源或知识库逐个开启。Athena 须使用客户管理的 engine version 3 workgroup；预置 Redshift 须配置 Lake Formation external schema 或 catalog mount。配置只覆盖同账号的数据访问。页面末段的可用性说明在提取中被截断，未取得。
- **IAM Identity Center**：一个实例可以连接多个外部身份提供商，各 IdP 自行供给用户与组。
- **意味着什么**：分析型 agent 接入既有的 IAM 联邦目录时，不必为了逐用户权限另建一套身份源；代价是要逐数据源配置，跨账号访问不在覆盖范围内。
- **来源**：AWS What's New｜https://aws.amazon.com/about-aws/whats-new/2026/12/aws-quick-extends-trusted-identity-propagation-iam-federated-users/｜正文（末段截断）；https://aws.amazon.com/about-aws/whats-new/2026/12/iam-identity-center-multiple-idps/｜正文。

### 深拆 2：flow labels -03 与 Intent Token -05

- **flow labels -03**：草案认为针对 agent 的攻击有同一种形态：agent 读了攻击者控制的内容，然后用攻击者没有的权限执行动作。草案把控制放在动作上、放在模型之外，依据是执行点不需要解释文本就能观察到的事实：委托链上是否有持有者收到过被标注为「带来不可信内容」的工具输出。标签放在类型为 `agent_flow` 的 `authorization_details` 条目里。持有者一旦收到带 `taints` 标签的工具输出即被标记为 tainted。带这些标签的令牌同时把扩展标记为 critical，不实现该草案的执行点会拒绝令牌。附录给出 20 个一致性向量。
- **Intent Token -05**：定义一种 sender-constrained 的 `intent+jwt`，绑定发起用户身份、企业策略上下文、用户意图的结构化表示、授权上限与 PoP 密钥。它不作为 bearer 凭证出示给资源服务器，而是由授权服务器或可信的策略决策点消费，经 Token Exchange 铸造窄范围、短时效的下游访问令牌。本次相对 -04 的改动未取得。
- **意味着什么**：两条草案互补。Intent Token 回答「用户允许了什么上限」，flow labels 回答「agent 此刻是否接触过不可信内容」。两者都把裁决放在模型之外，都仍是个人草案，没有厂商实现声明。
- **来源**：https://www.ietf.org/archive/id/draft-correa-oauth-aat-flow-labels-03.txt（§1、§2、附录 A、B）；https://www.ietf.org/archive/id/draft-chen-oauth-agent-intent-token-05.txt（§1、附录 A）；https://datatracker.ietf.org/wg/oauth/documents/。

### 深拆 3：AWS Network Firewall 检测攻击侧 agent 框架

- **做了什么**：12-15 02:00 CST 披露。Network Firewall 的 active threat defense 托管规则组加入多个 Agentic Offensive Frameworks 的入侵指标，原文点名 ARTEX、Cairn、CyberStrike、CyberStrike AI、HexStrike、PentAGI、RedAmon、RedCell、ScopeWeaver、Strix、Xalgorix。
- **怎么做的**：AWS 自动把入侵指标加入托管规则组，已启用该规则组的防火墙自动阻断与这些框架相关基础设施之间的往来流量。该规则组在 Network Firewall 策略中默认开启，所有可用区域支持，含 GovCloud (US) 与中国区。
- **意味着什么**：攻击侧的 agent 框架被当作一类网络威胁主体，由基础设施层按入侵指标处置。它针对已知框架的基础设施，不覆盖使用自有基础设施的攻击 agent。
- **来源**：AWS What's New｜https://aws.amazon.com/about-aws/whats-new/2026/12/aws-network-firewall-agentic-offensive-frameworks/｜正文全文。

### 模块洞察

1. 身份的「最后一公里」从专属身份源走向既有目录。Quick 与 IAM Identity Center 的两条都不是 agent 专属功能，都决定了 agent 能否沿用企业已有的用户目录做逐用户授权。
2. 上期主线在公开公告层面降温，在文档与用法层面继续细化。AWS 的身份产品没有新公告；Google 与 Anthropic 则把身份用在了新的位置——查找治理规则，以及经企业 IdP 登录 harness。
3. 标准讨论的重心从「agent 是谁」移到「agent 知道什么、想做什么」。
4. 支付类 agent 的批准权被明确留在用户手里。Nubank 的页面写明 AI 只准备支付、每笔由用户在 App 内批准。页面没有发布日期，只作线索。

---

## §6 模块 6 · Context / Memory / Knowledge

分片：`shards/D/module-06-memory.md`、`shards/D/carryover.md`。

### 结论

1. 记忆层本周的主题是写入一致性与多租户边界。OpenViking v0.5.9（12-14）给文件写入加了基于时间戳版本的条件写，冲突返回 409；Cognee v1.6.14（12-16）修复了一组 URL 抓取与服务端请求伪造相关的漏洞，并拒绝归属未知的会话写入；Graphiti 1.0.0rc1（12-10）把 `group_id` 改为必填。
2. AWS 以开源方式进入记忆层：NeptuneMemory（12-11 01:07 CST）是以 Neptune Analytics 为图存储、S3 Vectors 为向量索引的 MCP 记忆服务器，Apache-2.0 许可。
3. Mem0 连续第五周没有新版本，12-16 有两条维护提交。
4. Firecrawl 窗口内的更新全部是面向 ChatGPT 与 Claude 的技能与插件；Crawl4AI 没有新版本。

### 状态表

| 对象 | 窗口内状态 | 版本或日期（CST） | 变化 | 是否破坏性 | 证据级 |
|---|---|---|---|---|---|
| OpenViking | 有动态 | v0.5.9：12-14 17:39 | 条件写（`expected_timestamp_version`，冲突 409）；OVPack 备份与恢复只允许唯一活跃管理员；MCP 依赖升到 2.3；OIDC 只允许非对称签名 | 是（release 自列 9 组升级与迁移项） | A |
| Mem0 | 无版本，有维护提交 | 提交 12-16 | 默认 LLM 从 gpt-5-mini 换为 gpt-6-luna；TS SDK `close()` 释放向量库 | 否 | A（提交标题级） |
| Cognee | 有动态 | v1.6.13：12-14 07:25；v1.6.14：12-16 08:27 | 搜索按数据集路由；出口代理与 CA bundle；抓取与浏览器连接的 SSRF 校验；拒绝 owner 未知的会话写入 | 否 | A |
| supermemory | 有动态（提交与包版本，无 GitHub release） | `@supermemory/tools` 3.3.1 / 3.3.2：12-16 | OpenAI parse、stream、runTools 走记忆；Claude memory 兼容 | 否 | A（提交标题级） |
| Letta | 主仓无动态；letta-code 5 版 | 0.34.99 ~ 0.34.103：12-15 ~ 12-16 | letta-code 的组织命令策略跨 shell 工具强制等 | 否 | A |
| Zep / Graphiti | 有动态 | Graphiti v1.0.0rc1：12-10 04:48；Zep 博客 12-10（日级） | `group_id` 必填；57 个方法迁入命名空间；`search()` 合一；Python ≥ 3.11 | 是 | A（Graphiti）/ B（Zep 指南） |
| Firecrawl | 有动态，无基础设施级变化 | 12-10 ~ 12-16（日级） | 购物插件、技能与市场分发 | 否 | A |
| Crawl4AI | 无新版本（核验入口：releases.atom、PyPI，最新 v0.9.6 为 11-20） | — | 窗内只有 CI 提交 | — | A |
| AWS NeptuneMemory / S3 Vectors | 有动态 | 12-11 01:07；S3 Vectors 服务器访问日志 12-11 22:00 | 开源的持久记忆 MCP 服务器 | 否 | A |
| Bedrock AgentCore Memory / AWS Context | 无窗内条目（核验入口：What's New RSS、AgentCore RSS） | Memory 最近条目为 10-12 | — | — | A |
| Anthropic 记忆与上下文 | 日期不确定，未计入 | 12-16（日级） | API tracing 覆盖 Managed Agents 会话的 compaction | — | A（内容）/ D（是否入窗） |

### 深拆 1：AWS NeptuneMemory 开源

- **做了什么**：AWS What's New 于 12-11 01:07 CST 发布。仓库 `aws/neptune-memory` 采用 Apache-2.0 许可。README 自述是「Persistent context graph memory for AI agents, backed by Amazon Neptune Analytics」，能力分六类：情景记忆、决策上下文、程序性记忆、工作管理、批判性思维工具、团队协作。
- **怎么做的**：Neptune Analytics 同时提供带标签属性图与向量搜索；S3 Vectors 作为向量索引；大于 4 KB 的内容存放在 S3 桶，并在图里内联一段由 Bedrock 模型生成的摘要。信息架构复用既有标准：IBIS、Toulmin 模型、SKOS、PROV-O、Dublin Core、JSON-LD 等。工具面是按活动划分的类型化 MCP 工具，加上原生 openCypher 查询与任意 JSON-LD 创建两个出口。生产端点拦截无界的 `DELETE`、`REMOVE`、`SET`，写入时扫描并自动脱敏 AWS key、私钥与凭证，每次图变更记录 agent、session 与时间戳。所有图变更与对话片段同步写入本地 JSONL，图丢失时可按序重放审计日志重建。
- **成本与依赖**：最小图 16 m-NCU 约每小时 0.48 美元（厂商口径）。需要 Bedrock 模型访问。宿主支持 kiro-cli 与 Claude Code 2.1.119 及以上。
- **意味着什么**：AWS 把记忆层以开源 MCP 服务器的形式交付，计费点留在 Neptune Analytics、S3 Vectors 与 Bedrock。已使用 Neptune Analytics 的团队有一条低摩擦路径；未使用的团队要为记忆单独承担一个按小时计费的图实例。
- **来源**：AWS What's New｜https://aws.amazon.com/about-aws/whats-new/2026/12/neptunememory-amazon-neptune/｜标题与时间戳，单页正文提取失败未读取。README｜https://github.com/aws/neptune-memory｜全文相关章节。

### 深拆 2：OpenViking v0.5.9、Graphiti 1.0.0rc1、Cognee v1.6.14

- **OpenViking**：`POST /api/v1/content/write` 与 `batch_write` 接受 `expected_timestamp_version`，不匹配或文件缺失时返回 409 与 `conflict_type="timestamp_version_mismatch"`。实现方式是在写锁内重读最新元数据并比对调用方带来的版本。OVPack backup / restore 只允许账号内唯一活跃的管理员，其他情况返回 403。OIDC 移除 HS256 / 384 / 512，只允许非对称签名。MCP 依赖从 `mcp>=1.27,<2` 升到 `mcp>=2.3,<3`，自动协商 2026-07-28 协议版本。
- **Graphiti 1.0.0rc1**：写入、读取、更新、删除与搜索都要求 group；57 个数据库方法迁到 `graphiti.nodes` 与 `graphiti.edges`；三个搜索方法合并为 `search(...)`；`llm_runtime` 成为唯一的 LLM 参数；默认模型改为 `gpt-6-luna`。FalkorDB 上每个 group 一个图。正式版 1.0.0 在 12-17 05:49 CST 发布，在窗口之外。
- **Cognee v1.6.14**：默认的 URL 抓取只连接到已校验的地址，浏览器连接固定到已校验的地址，对每一次重定向和每一个请求做 SSRF 校验。实现顺序是先解析并校验目标地址，再把实际连接固定到校验过的地址上。新增显式的出口代理与 CA bundle。MCP 会话写入在 owner 未知时被拒绝。
- **意味着什么**：把 OpenViking 用作共享上下文存储的多 agent 团队，需要处理写入冲突而不是假设写入总成功。Graphiti 0.x 用户要排期迁移，没有兼容期。用 `add` 抓取 URL 的 Cognee 用户需要升级。
- **来源**：https://github.com/volcengine/OpenViking/releases/tag/v0.5.9（全文）；https://github.com/getzep/graphiti/releases/tag/v1.0.0rc1（全文）；https://github.com/topoteretes/cognee/releases.atom（全文）。

### 深拆 3：OpenViking 写工具默认值（结转项）

- 上期跟踪的问题本周首次取得代码级证据。main 分支的 `openviking_gateway/models.py` 中，`disabled_tools` 的默认值是空列表，注释写明「tools the server adds later stay enabled」。也就是写工具默认开启，运维需要显式列出要禁用的 MCP 工具名。v0.5.9 的 release 正文没有提到这一默认值。
- 证据级 A（代码）；快照为 main 分支，未对应到具体 tag。

### 模块洞察

1. 隔离边界从配置移到了 API 签名：Graphiti 的 `group_id`、OpenViking 的单管理员限制、Cognee 的 owner 校验、NeptuneMemory 的变更溯源。四家在同一段时间里把默认从共享改成了拒绝。
2. 并发写入进入条件写阶段。OpenViking 的 409 语义是记忆层少见的公开并发控制契约。
3. 抓取器的 SSRF 问题被集中修复。Cognee 在 11 月的 Crawl4AI 之后修补了同类问题，允许 agent 输入 URL 的知识系统应把「解析、校验、固定连接、逐跳重验」作为基线。
4. 模型退役在记忆层产生被动的默认值变更：Mem0 与 Graphiti 的默认 LLM 都换成了 `gpt-6-luna`。

---

## §7 模块 7 · Observability / Eval / Guardrails

分片：`shards/D/module-07-observability.md`、`-part2.md`、`shards/D/discovery.md`、`shards/main/main-leads.md`。

### 结论

1. 评测从离线批处理移到在线流水线。Arize Phoenix 23.0.0（12-12 06:00 CST）把按项目的在线评测做成主版本：数据到达时即按采样率与过滤器运行评测器。
2. 裁判成为一等组件。Grafana Labs 发布开放权重的裁判模型 Gavel-1（12-10）；DeepEval 把可调用工具的 agent judge 合入主干，文档暂时撤下。
3. 观测与评测平台集中修补安全与默认值。Braintrust 0.57.0（12-12 02:21 CST）修复了 remote evals devserver 的认证缺陷；Langfuse v4.99.0 把 AI Gateway 扩展到 MCP，并加入后量子 TLS 密钥交换；LangSmith 新增一个权限，用 Terraform 或 API 管理角色的用户需要显式加入。
4. 缓存与推理 token 的计量口径成为跨厂商问题。OpenTelemetry GenAI 语义约定本周两条合并都落在 Anthropic 的计量口径上。
5. AWS Cost Categories 可以按 Bedrock 的模型、模型提供商、推理类型与功能属性分配成本（12-15 22:37 CST）。

### 状态表

| 对象 | 窗口内状态 | 版本或日期（CST） | 变化 | 是否破坏性 | 证据级 |
|---|---|---|---|---|---|
| Arize Phoenix | 有动态 | 23.0.0：12-12 06:00（PR 12-10 合并） | 在线项目评测；decision 评测器；并发默认 50、评测日志保留 7 天 | 是（playground 自定义 Base URL 不再收到服务端密钥等） | A |
| Langfuse | 有动态 | v4.96.0：12-10 18:14；v4.97.0：12-10 23:06；v4.98.0：12-12 05:49；v4.99.0：12-15 21:47 | AI Gateway 的无状态 MCP 代理；后量子 TLS；mcp-bench | 未见破坏性标记 | A |
| LangSmith（Cloud changelog） | 有动态 | 周级条目，RSS 12-15 01:11 | v1 API 下线改到 2027-02-15；新增 `annotation-queues:export` 权限；JWT 扁平 JSON 形式返回 401 | 是（权限模型变更） | A |
| Braintrust | 有动态 | 0.56.0：12-10 12:50；0.57.0：12-12 02:21；0.58.0：12-16 01:38 | 0.57.0 修复 remote evals devserver 认证缺陷，0.2.5 ~ 0.56.0 须升级 | 是（trace ID 格式等） | A |
| Laminar | 有动态 | lmnr 0.9.5：12-10 04:53；0.9.6：12-10 22:05 | Braintrust 与 Arize / OpenInference 两种 bridge | 否 | A / B |
| Traceloop（openllmetry） | 有动态 | 0.64.0：12-10 15:44；0.64.1：12-14 22:29 | MCP 请求注入 traceparent；MCP 错误结果标记为 error | 否 | A |
| Opik | 有动态 | 2.4.23 ~ 2.4.26：12-15 ~ 12-16 | 修复为主 | 否 | A |
| Helicone | 有动态（仅提交） | #5907：12-12 06:27 | 组织访问作用域与自托管安装默认值 | 未声明 | A（提交级）/ D（默认项） |
| AgentOps | 无动态（核验入口：releases.atom、commits、PyPI） | 最近提交 2026-06-25 | — | — | A |
| LangWatch | 有动态（仅提交） | 12-15 ~ 12-16 | AI Gateway 等 | 否 | A（提交级） |
| promptfoo | 有动态 | 0.128.0：12-13 16:01 | OpenAI 文本生成默认走 Responses API；AI agent plugin 随 npm 包分发 | 是 | A |
| DeepEval | 有动态（仅提交） | #4022 / #4038：12-12 07:17 / 07:25 | agent judge 支持工具调用；文档页撤下 | 否 | A（提交级）/ D（机制） |
| Ragas / Guardrails AI / NeMo Guardrails | 无动态（核验入口：releases.atom、commits、PyPI） | — | — | — | A |
| OpenTelemetry GenAI semantic conventions | 有动态（14 条提交，无 release） | 12-12 ~ 12-16 | Anthropic 缓存 token 计入输入总量；thinking token 映射到 reasoning 输出 token | 否 | A（提交标题级） |
| Grafana Labs（名单外） | 有动态 | 12-10 | O11y-1 Flash 与 Gavel-1 开放权重模型 | 否 | A / B |
| SigNoz Observability MCP Benchmark（名单外） | 有动态 | 12 月版 | 7 家观测厂商的 MCP 服务器对比 | — | A / B |
| AWS Cost Categories（Bedrock 属性） | 有动态 | 12-15 22:37 | 成本类别规则支持 Bedrock 产品属性 | 维度更名 | A |
| AWS Bedrock Guardrails / AgentCore Observability | 无窗内条目（核验入口：What's New 索引、AgentCore RSS） | — | — | — | A |
| Anthropic OpenTelemetry 导出 GA、Usage and Cost Analytics 按标签拆分 | 日期不确定，未计入 | 12-16（日级） | — | — | A（内容）/ D（是否入窗） |

### 深拆 1：Phoenix 23.0.0——到达即评测

- **做了什么**：PR #13989 于 12-10 合并，12-12 06:00 CST 发布。原文：「Phoenix can now evaluate traces as they arrive」「Nothing runs until you add an evaluator and switch it on, and works only on data that arrives after that」。
- **怎么做的**：每个项目有一个 Evaluators 页，评测器分 LLM、代码、decision 三种，各自带过滤器、采样率与等待时间。评测器在服务端执行，使用服务端持有的模型密钥，采样率与过滤器因此是成本控制手段。并发由环境变量限制，默认 50；评测日志默认保留 7 天。
- **破坏性细节**：playground 的自定义 Base URL 不再收到服务端保存的密钥；`POST /v1/prompts` 返回 201；GraphQL 删除了 `evaluatorPreviews` 与 `chatCompletionOverDataset`；Python 需要 pydantic 2.12 及以上；升级会跑 8 条数据库迁移，PostgreSQL 上有两条会阻塞 annotation、trace、session 表的写入。
- **意味着什么**：自托管用户在大库上升级需要安排维护窗口。在线评测的「有无」不再区分产品，差异转到了裁判与评测成本的可见性。
- **来源**：https://github.com/Arize-ai/phoenix/pull/13989（PR 正文）；releases.atom｜arize-phoenix-v23.0.0｜全文。

### 深拆 2：Langfuse v4.96 ~ v4.99、LangSmith、Braintrust

- **Langfuse**：v4.99.0 的 PR #21883 给 AI Gateway 加了无状态 MCP 代理，只面向公开的 MCP 服务器与无状态的 2026-07-28 Streamable HTTP。Rust 网关在 `/mcp/{server_name}` 只接受 POST；拒绝 JSON-RPC batch；拒绝旧版 `initialize` 或非 2026-07-28 的协议版本。没有会话握手，每个 POST 独立。转发路径上做出站策略的 SSRF 检查，工具清单按调用方 API key 的角色裁剪。范围只在本地开发、预览环境与 Cloud STAGING，对 Cloud 生产区域与自托管生产没有影响，不计费。
- **LangSmith**：周级条目（12-07 ~ 12-14）在 12-15 01:11 CST 发布。v1 API 下线从 2027-01-31 推迟到 2027-02-15，1-11 起工作日 brownout 不变。新增 `annotation-queues:export` 权限，现有角色自动获得，但用 Terraform 或 API 管理角色的人必须显式加入，因为角色更新会替换整个权限列表。Bearer token 的扁平 JSON 形式直接返回 401。
- **Braintrust**：0.57.0 的 changelog 写明 remote evals devserver 修复了一个认证缺陷，运行 v0.2.5 到 v0.56.0 的 devserver 须升级到 0.57.0 或更高并重启。
- **意味着什么**：这几项不是功能，但会在升级当天造成中断或权限回退。使用 Braintrust remote evals 的团队应先核对 devserver 版本。
- **来源**：https://github.com/langfuse/langfuse/releases.atom；https://github.com/langfuse/langfuse/pull/21883（正文前 100,000 字符）；https://docs.langchain.com/langsmith/changelog.md；https://docs.braintrust.dev/changelog。

### 深拆 3：Grafana 的裁判模型与 SigNoz 的 MCP 基准（名单外）

- **Grafana Labs（12-10）**：O11y-1 Flash 微调自 Qwen3.8-27B，Apache 2.0，经 MCP 工具访问客户自己的指标、日志与追踪，用来生成仪表盘、查询和调查事件。Gavel-1 系列读取 agent 对话，判断 agent 是否完成用户要求，对每段对话给出失败、部分成功、通过的似然，团队设置阈值决定哪些会话转人工。厂商自述、未独立核实的数字：公开基准 o11y-bench 上三次尝试全对 52/64（81.3%），对比 Qwen3.8-27B 的 41/64；内部 JudgeBench 上得 88 分，前代为 66 分。
- **SigNoz Observability MCP Benchmark（12 月版）**：对比 7 家观测厂商的 MCP 服务器，在 15 个注入事故、65 个问题上，用 Claude Code 2.1.330 headless 运行。据 SigNoz 披露，Sonnet 5.5 下各家的得分为 78.5% 到 36.8%。这是 SigNoz 自办的基准，各厂商各跑一轮，单一客户端两种模型。
- **意味着什么**：裁判正在从通用大模型的一项提示变成可以本地运行的开放权重组件。观测平台的 MCP 接口对 agent 是否好用，开始有了可比较的公开数字，目前只有一家厂商自办的结果。
- **来源**：Grafana Labs 新闻稿｜https://grafana.com/press/2026/12/10/grafana-labs-introduces-specialized-open-weight-and-decision-models/｜正文全文。SigNoz｜https://signoz.io/observability-mcp-benchmark/｜正文全文。

### 深拆 4：AWS Cost Categories 支持 Bedrock 属性

- **做了什么**：成本类别规则可以按 Bedrock 的 model、model provider、inference type、feature 四类属性分配成本；新增 `Service` 维度，原维度改名为 `Service code`。所有区域免费，不含 GovCloud (US) 与中国区。
- **意味着什么**：模型级成本可以按团队归集。这是账单维度的归集，不等于 agent 或 trace 级的归因。
- **来源**：AWS What's New｜https://aws.amazon.com/about-aws/whats-new/2026/12/aws-cost-categories-amazon-bedrock/｜正文全文。

### 模块洞察

1. 在线评测成为观测平台的默认形态，竞争点转到裁判与成本可见性。选型时值得问的是裁判用什么模型、能否本地运行、评测成本是否可见。
2. 升级清单要按「破坏性加安全」排序：Braintrust 的认证缺陷、Phoenix 的锁写迁移、LangSmith 的权限、Langfuse 的镜像 TLS。
3. 桥接被产品化。Laminar 一周内提供 Braintrust 与 Arize / OpenInference 两种 bridge，并保证脱敏在桥接后保持，观测平台开始以「可以并排」作为采购入口。
4. 缓存与推理 token 是否计入总量，直接决定以 token 为基础的成本归集与告警阈值。

---

## §8 模块 8 · 托管 Agent 平台与企业控制面

分片：`shards/A/module-08-control-plane.md`、`shards/A/module-08-control-plane-main.md`、`shards/main/gap-google.md`、`shards/main/main-leads.md`。

### 结论

1. 三大云在本窗口的新增条目以「把已有能力接到企业既有系统」为主，没有新的控制面大类。AWS 的 Agent Registry、Policy、Identity 的大版本更新集中在 12-02 披露，属于第 24 期窗口。
2. 本周控制面信息量最大的是 Google：语义治理策略转正式可用，API hub 跨云登记 agent，Security Command Center 把暴露的 agent 运行时与 MCP server 列为发现类别。A 组分片因未逐条读 Google 总发布记录而记为「窗内无条目」，续跑时已更正。
3. AWS 最接近控制面的公开动作是 Ops Agent for FinOps（预览，12-15 00:30 CST）：一个只读的组织级 agent，可以作为专家 agent 被通用 agent 调用。
4. Microsoft 本周没有 Azure Updates 级别可核的条目（入口连续未取得），可核的是 Foundry Hosted Agents 文档更新日与 Agent Framework 的拆包。
5. 批准点的设计出现两种取向。高风险动作逐次裁决；只读查询、创建工单、发送通知这类副作用，在授权自动化时一次批准。

### 状态表

| 对象 | 窗口内状态 | 版本或日期（CST） | 变化 | 是否破坏性 | 证据级 |
|---|---|---|---|---|---|
| AWS AgentCore Runtime / CLI | 有动态（文档级） | 12-11 03:00 | CPU 架构选择 | 否 | A |
| AWS AgentCore Gateway | 有动态（文档级） | 12-16 03:00 | `SKIP_FAILED` | 否 | A |
| AWS AgentCore Identity / Policy、Agent Registry | 无窗内新证据（核验入口：AgentCore Developer Guide RSS） | 相关条目均为 12-02 03:00 | — | — | A |
| AWS Ops Agent for FinOps（预览） | 有动态 | 12-15 00:30 | 组织级覆盖；资源级成本问答；接入 AWS Ops Agent；agent 只读 | 否 | A / B |
| AWS Cost Categories | 有动态 | 12-15 22:37 | 支持 Bedrock 产品属性 | 维度更名 | A |
| AWS Network Firewall | 有动态 | 12-15 02:00 | 攻击侧 agent 框架的入侵指标 | 否 | A |
| Microsoft Foundry Hosted Agents（文档） | 有更新日，增量未取得 | `ms.date` 12-13 | 改动内容未标注 | 未取得 | A / D |
| Microsoft Agent Framework 与 Foundry hosting | 有动态 | python-1.28.0：12-16 03:38 | Foundry hosting 拆为共享基础设施与协议 host | 是（预览包） | A |
| Microsoft Azure Updates | 本次未取得（已试入口 6 个，见 §13） | — | — | — | D |
| Microsoft Agent 365 / M365 Message Center | 本次未取得（已试入口 4 个，见 §13） | — | — | — | D |
| Google 语义治理策略 | 有动态 | 12-11 ~ 12-12（太平洋时间 12-11，日级） | 转正式可用，开始计费；保存前的冲突检查 | 否 | A |
| Google API hub（agent 登记，预览） | 有动态 | 12-11 ~ 12-12（日级） | 跨云 agent 目录 | 否 | A |
| Google Security Command Center External Exposure | 有动态 | 12-10 ~ 12-11（太平洋时间 12-10，日级） | 新增暴露的 serverless Agent Runtime 与暴露的 MCP server 两类发现 | 否 | A |
| Google Vertex AI Agent Engine | 无窗内运行时条目（核验入口：Vertex AI 发布记录） | — | 条目改挂 Gemini Enterprise Agent Platform | — | A |
| Google 单策略演练、Agent Gateway 0.1.3-preview | 日期不确定，未计入 | 12-16（太平洋时间） | — | — | A / D |
| Dify（自托管 agent 控制面） | 有动态 | v1.21.0：12-14 12:21 | 控制面认证 fail-closed；内置 MCP server；A2A 1.0 | 是 | A |
| Databricks Unity Gateway | 有动态 | 12-15（页面日期级） | 把 Anthropic Messages API 请求翻译给 GPT、Gemini、GLM、Kimi、DeepSeek | 否 | A（存在）/ D（机制） |
| Claude Platform（Plugins API、Compliance API） | 有动态（日级） | 12-11、12-14 | Plugins API 出 beta；Compliance API 可删项目并连带删除远端会话 | — | A |

### 深拆 1：Google 语义治理策略转正式可用

- **做了什么**：Google Cloud 发布记录 December 11, 2026（太平洋时间）：语义治理策略正式可用，并用它「secure AI agents and tool calls with natural language constraints enforced by the semantic governance policy engine」。从这一版起，策略引擎的使用开始计费。
- **怎么做的**：执行点是 Agent Gateway，它拦截 agent 与模型之间、agent 与工具之间的通信。模型响应之后，策略引擎逐个检查响应中拟议的工具调用，对照用户提示、对话历史与自然语言约束。Agent Gateway 按该 agent 的身份取回适用于它的约束。裁决只有 `ALLOW` 与 `DENY`；拒绝时返回带理由的结构化拒绝，并把该工具调用从模型响应中移除。用户意图检查默认开启，意图检查与约束检查都通过才放行。
- **边界（文档自述）**：字段畸形导致无法可靠检查时，在强制模式下拒绝。不符合受支持格式的载荷、无法解析的 2xx JSON、流式模型响应、原始 MCP 流量不在评估范围内。
- **接入条件**：agent 部署时必须同时设置 `identity_type=AGENT_IDENTITY` 与 `agent_gateway_config`，两项都不可变，不满足的 agent 必须重新部署。
- **冲突检查**：新建策略或修改约束、MCP 工具、agent 时，保存前与该 agent 的其他策略比对。冲突时保存失败并返回引用冲突原文的解释；覆盖、被覆盖或重复时保存成功并返回重叠摘要。每次检查按一次 Gemini 请求计费。
- **意味着什么**：这是 Google 版「在 agent 之外对每一次工具调用做裁决」，与上期的 AWS Greenlight 直接对应。它用自然语言写规则，由模型在运行时评估，不翻译成策略语言。企业应先确认自己的 agent 响应格式在受支持范围内，再评估效果。
- **来源**：Google Cloud 发布记录｜https://cloud.google.com/release-notes｜2026-12-11 PT｜条目全文。文档｜https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/semantic-governance-overview｜https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/configure-semantic-governance｜正文（网页提取）。

### 深拆 2：AWS Ops Agent for FinOps（预览）——只读的组织级 agent

- **做了什么**：AWS News Blog 12-15 00:30 CST。预览版更名并新增四项能力：为一个 AWS Organizations 组织建一个 agent，从管理账号或委托管理员账号运行；对资源级成本数据做自然语言问答；接入 AWS Ops Agent；新增 Savings Plans 推荐与购买分析的 skills。AWS 称自 6 月预览以来用户创建了超过 15,000 个 agent spaces（AWS 披露，未独立核实）。
- **怎么做的**：agent 对成员账号的成本与用量数据、CloudWatch 指标、CloudTrail 活动只有只读权限。它可以按一次性、定时或 Cost Anomaly 事件触发。它只创建 Jira 工单、Slack 通知，以及存储在 agent 内的报告、context 文件与任务历史；自动创建工单不经过逐单批准。数据集保存 13 个月的小时级资源级数据，遵循 CUR 2.0 数据字典。一个 Ops Agent agent space 只能连接同账号（US East (N. Virginia)）的一个 FinOps agent space，回答遵循所连 FinOps agent space 的权限。不含 GovCloud (US) 与中国区数据。
- **意味着什么**：AWS 自家的托管 agent 把「agent 能改什么」收得很小。批准点设在授权这条自动化的时候，而不是每次执行。企业控制面可以按副作用给动作分类，而不是统一对待。
- **来源**：AWS News Blog｜https://aws.amazon.com/blogs/aws/aws-ops-agent-for-finops-preview-analyze-costs-across-your-organization-in-aws-organizations-and-ask-cost-questions-from-aws-ops-agent/｜正文全文。

### 深拆 3：Google Security Command Center External Exposure

- **做了什么**：December 10, 2026（太平洋时间）。External Exposure 在 Premium 与 Enterprise 层正式可用，新激活的实例默认开启。发现类别包括不受限的 VM 出站、暴露的 serverless Agent Runtime（Gemini Enterprise Agent Platform 实例）与暴露的 MCP server。严重度按已验证的可利用性、资源类型与生效中的防护动态计算。
- **意味着什么**：平台方开始把 agent 运行时的暴露面当作一类默认检测的配置风险。
- **来源**：Google Cloud 发布记录｜2026-12-10 PT｜条目全文。

### 深拆 4：Databricks Unity Gateway——Messages API 兼容面扩展

- **做了什么**：Databricks 12 月发布记录 12-15 条目：「Unity Gateway translates Anthropic Messages API requests for supported GPT, Gemini, GLM, Kimi, and DeepSeek models. Coding agents and other clients that use the Messages API can use these models in addition to Claude models.」
- **怎么做的**：机制未取得。原文只说明网关做 Messages API 请求翻译。
- **意味着什么**：使用 Messages API 的编码 agent 把 `ANTHROPIC_BASE_URL` 指向 Unity Gateway 即可更换底层模型。这与 Claude Code 本周为网关接入做的三项改动形成供需两端。
- **来源**：https://docs.databricks.com/aws/en/release-notes/product/2026/december｜12-15 条目。

### 模块洞察

1. 控制面的新增条目几乎都在接线，没有新原语。成本归集接上 Bedrock 属性，FinOps agent 接上 Ops Agent，Claude Code 接上企业 IdP，Dify 接上外部 harness，Google 的编目接上另外两家云。
2. 上期发布的身份、注册表、规则引擎进入被引用的阶段。Google 的语义治理按 agent 身份取回约束，是身份的新用途。
3. 批准点按副作用分类：低风险、可审计的副作用在授权自动化时一次批准。
4. 产品更名影响可见性。Google 把 Agent Engine 并入 Gemini Enterprise Agent Platform 后，按旧产品名订阅的渠道会显得静默。
5. Microsoft 与 Google「静默」的旧结论受入口限制影响。Google 的条目要读总发布记录 feed；Azure Updates 连续未取得，Microsoft 的结论只能到「入口级核验」的强度。

---

## §9 云厂商托管 agent 能力对照与价值链视角

### 9.1 托管 agent 平台对照（只列分片中有原文依据的单元格）

| 维度 | AWS Bedrock AgentCore | Microsoft Foundry Hosted Agents | Google Gemini Enterprise Agent Platform | 阿里云百炼 | 火山方舟 | 腾讯云 ADP |
|---|---|---|---|---|---|---|
| 本窗口新发布 | CLI 的 CPU 架构选择；Gateway 跳过失败 target | 文档更新，增量未取得；SDK 拆包 | 语义治理 GA；Harbor 沙箱评测预览；API hub 登记 agent | 无 | 无（公告到 202611 段） | 向量模型计费公告 |
| 会话隔离单位 | 会话容器；V2 为 microVM，从快照启动 | 每会话一个 VM 隔离沙箱 | 评测容器在客户自己的项目内 | 本次未取得 | 云沙箱（202611，背景） | 本次未取得 |
| 会话状态与恢复 | Memory 有长期记录与 TTL（10 月，背景） | `$HOME` 与 `/files` 持久化；对话历史由 Foundry 托管；键值状态存储 | 本次未取得 | Session 支持 `prompt_cache_options`、`metadata`（12-09，背景） | Webhook 订阅 Session / Agent / Environment 事件（背景） | 本次未取得 |
| 定时与自动化 | 本次未取得 | 本次未取得 | 本次未取得 | Automations（12-09，背景） | cron 定时运行（背景） | 本次未取得 |
| 计费口径 | V2 按 agent 实际使用量计费（背景） | 按每个活跃会话分配的 CPU 与内存计费 | 语义治理按请求计费，演练评估按次计费 | — | — | 向量化按 token 计费，12-28 20:00 生效 |
| 身份 | agent and workload identity（预览，背景） | 部署时自动创建专用的 Entra ID agent identity | 接入语义治理须以 `AGENT_IDENTITY` 部署并经 Agent Gateway | Managed Agents Credential 支持 OAuth 托管（12-07，背景） | 本次未取得 | 本次未取得 |
| 每次动作的裁决 | Policy（Cedar，按 `originIdentity` 匹配，背景） | 协议 host 与工具层可拆分安装 | 语义治理策略引擎逐个裁决工具调用 | 本次未取得 | 本次未取得 | 本次未取得 |

「本次未取得」表示本期没有读到对应入口或页面，不表示没有该能力。「背景」表示披露时间早于本窗口。

### 9.2 价值链视角

把 agent 基础设施从身份到成本排成一条链，本周的活动集中在中间一段：

| 环节 | 本周活动 | 代表 |
|---|---|---|
| 身份与登录 | 把身份接到既有目录；身份被用于查找治理规则 | AWS Quick、IAM Identity Center、Claude Code 企业 IdP 登录、Google 语义治理 |
| 准入与发现 | 跨云登记 agent 元数据；注册表持续复审 | Google API hub、MCP Registry |
| 每次动作的裁决 | 本周最密集的一段：按次审批、运行前重检、无法检查即拒绝、演练后上线 | OpenAI alpha.7、OpenClaw、Claude Code、Google 语义治理 |
| 执行面 | 向用户桌面与托管沙箱两端延伸；服务方在 API 侧执行边界 | Skydive、Perplexity、Modal、Claude API 沙箱限制 |
| 状态与记忆 | 条件写与隔离边界进入 API | OpenViking、Graphiti、Cognee、NeptuneMemory |
| 观测、评测与成本 | 评测在线化；裁判模型化；成本归集到模型粒度 | Phoenix、Grafana Gavel-1、AWS Cost Categories |

上周活动最密集的是「身份」这一环，本周移到了「每次动作的裁决」。身份在本周更多是被引用，而不是被新建。

---

## §10 对比表（模块 × 产品）

| 模块 | 产品 / 厂商 | 版本或日期 | 变化 | 是否破坏性 | 证据级 |
|---|---|---|---|---|---|
| 1 | OpenClaw | 2026.12.7 ~ 12.13，12-10 ~ 12-16 | 8 个正式版；cron 运行前重检；命令无法完整检查即拒绝 | 是 | A |
| 1 | OpenClaw | v2026.11.33，12-14 | LTS 通道基线从 10 月换到 11 月 | 否 | A |
| 1 | OpenAI Agents SDK Python | v1.0.0-alpha.7，12-15 | 命令审批按次；MCP 输出校验 | 是（alpha 内） | A |
| 1 | OpenAI Agents SDK Python / JS | 0.27.0 / 0.23.2，12-10 | 沙箱与 MCP 补丁 | 否 | A |
| 1 | Claude Code | 2.1.341 ~ 2.1.349，12-10 ~ 12-16 | 企业 IdP 登录；沙箱凭证隔离；并发上限 20 → 64 | 是 | A |
| 1 | Google ADK Java | 2.0.0，12-11 ~ 12-14 | 图工作流；三项安全默认值收紧 | 是 | A |
| 1 | Microsoft Agent Framework | python-1.28.0，12-16 | Foundry hosting 拆包；审批状态隔离 | 是（预览包） | A |
| 1 | Dify | v1.21.0，12-14 | 控制面认证 fail-closed；内置 MCP server | 是 | A |
| 1 | LangGraph / checkpoint | 1.3.1 ~ 1.3.3 / 4.4.0，12-10 ~ 12-15 | TranscriptChannel；saver 接口扩展 | 是 | A |
| 2 | AWS AgentCore CLI | 12-11 | Runtime V2 的 CPU 架构选择 | 否 | A |
| 2 | AWS CodeBuild | 12-15 | Lambda MicroVM 计算 | 否 | A |
| 2 | Google Gemini Enterprise Agent Platform | 12-15（PT） | Harbor 沙箱环境评测（预览） | 否 | A |
| 2 | 腾讯云 ADP | 公告 12-14，生效 12-28 | 知识库内置向量模型计费 | 成本变化 | A |
| 3 | Anthropic Claude Managed Agents | 12-15 | Claude API 拒绝限定网络云沙箱的部分调用 | 是 | A |
| 3 | OpenAI Skydive | 12-14 | 实时视频流驱动本机桌面 | 否 | A / B |
| 3 | Perplexity Agent API Browser | 12-10 | Chromium 在 agent 沙箱内 | 否 | A / B |
| 3 | Modal Sandboxes | 12-14 | Windows Sandboxes（Beta） | 否 | A |
| 3 | E2B | 2.68.0 等，12-14 | HTTP 客户端内化；代理不被支持时改为报错 | 是 | A |
| 4 | MCP Registry | v1.8.25 ~ v1.8.33，12-11 ~ 12-15 | 签名扫描提案；审核预览；生产扫描 | 未见标注 | A |
| 4 | Composio | CLI 0.6.7，12-14 | agent hooks；登录确认码 | 未见标注 | A |
| 4 | Nango | v0.72.9 / v0.72.10，12-14 / 12-15 | 工具调用去重键；过期 API key | 未见标注 | A |
| 4 | AWS AgentCore Gateway | 12-16 | 列举时跳过失败的 MCP target | 否 | A |
| 4 | Google API hub | 12-11（PT） | 登记 A2A、AgentCore、Foundry 的 agent（预览） | 否 | A |
| 5 | AWS Quick | 12-16 | 身份传播扩到 IAM 联邦用户 | 否 | A |
| 5 | AWS IAM Identity Center | 12-16 | 单实例最多 3 个外部 IdP | 否 | A |
| 5 | AWS Network Firewall | 12-15 | 攻击侧 agent 框架的入侵指标 | 否 | A |
| 5 | IETF flow labels / Intent Token | -03 / -05，12-15 / 12-11 | 个人草案更新 | — | A |
| 6 | OpenViking | v0.5.9，12-14 | 条件写；OVPack 单管理员 | 是 | A |
| 6 | Graphiti | v1.0.0rc1，12-10 | `group_id` 必填；57 个方法迁移 | 是 | A |
| 6 | Cognee | v1.6.13 / v1.6.14，12-14 / 12-16 | SSRF 修复；owner 校验 | 否 | A |
| 6 | AWS NeptuneMemory | 12-11 | 开源记忆 MCP 服务器 | 否 | A |
| 7 | Arize Phoenix | 23.0.0，12-12 | 在线项目评测 | 是 | A |
| 7 | Langfuse | v4.96.0 ~ v4.99.0，12-10 ~ 12-15 | AI Gateway 的 MCP 代理；后量子 TLS | 未见标注 | A |
| 7 | Braintrust | 0.57.0，12-12 | remote evals devserver 认证缺陷修复 | 是 | A |
| 7 | AWS Cost Categories | 12-15 | 支持 Bedrock 产品属性 | 维度更名 | A |
| 8 | Google 语义治理策略 | 12-11（PT） | 正式可用；冲突检查 | 否 | A |
| 8 | Google Security Command Center | 12-10（PT） | 暴露的 Agent Runtime 与 MCP server 两类发现 | 否 | A |
| 8 | AWS Ops Agent for FinOps | 12-15 | 组织级只读 agent；接入 Ops Agent | 否 | A / B |
| 8 | Databricks Unity Gateway | 12-15 | Messages API 请求翻译 | 否 | A / D |

---

## §11 周环比（对照第 24 期）

对比基准是最近已发布的第 24 期（窗口 11-26 ~ 12-02，主线「Agent 拿到身份，裁决移到身外」）。第 25 期（窗口 12-03 ~ 12-09）未刊，两期之间隔了一个未刊窗口；落在 12-03 ~ 12-09 的事项在表中单列为「上期未刊窗口背景」，不计入本周。三列素材另见 `wow.md`。

### 11.1 延续

| 对象 / 主张 | 第 24 期 | 第 26 期 | 走向 |
|---|---|---|---|
| 裁决在 agent 之外 | Greenlight、AgentCore policy、Strands Box、Agent Registry | Google 语义治理策略正式可用；OpenClaw 让 worker 执行 Gateway 策略；Claude API 在服务侧拒绝沙箱内调用 | 延续并加深：从「在哪里裁决」到「对每一次动作裁决」 |
| 授权决定的时效 | OpenClaw 12.1 准入时校验一次，撤销只对后续请求生效 | OpenClaw 12.9 把 cron 改为运行前重检；OpenAI alpha.7 审批按次 | 修订：按入口区分，不再是统一的「准入时一次」 |
| 身份 | IAM agent and workload identity（预览） | AWS 无新公告；Google 语义治理按 agent 身份取回约束；Claude Code 经企业 IdP 登录 | 公告层降温，用法层延伸 |
| OpenClaw | 5 个正式版加 LTS 通道首个补丁（10.34） | 8 个正式版加 LTS 基线前移到 11 月 | 延续，发版节奏更快 |
| OpenAI Agents SDK | alpha.3：根命名空间默认运行 Codex | alpha.7：命令审批按次，MCP 输出校验 | 延续：alpha 线继续改契约 |
| Claude Code | 2.1.333 / 2.1.334：mods 的控制面原语 | 2.1.341 ~ 2.1.349：企业 IdP 登录，沙箱凭证隔离 | 延续：从扩展点到企业接入与沙箱 |
| MCP | 规范无修订，Registry 连发 5 版补发布面 | 规范无新版本，Registry 连发 9 版 | 延续：从发布面到收录后的持续复审 |
| IETF 草案 | actor-profile 与 flow labels 新增 | flow labels -03，Intent Token -05 | 延续：仍是个人草案 |
| Langfuse | guardrails 转正式可用 | AI Gateway 的 MCP 代理（staging） | 延续：网关扩展到 MCP |
| Nango | managed 发版内容被截断 | 取到完整 release body | 解除 |
| Modal | changelog 入口 404 | 新入口可读，有 Windows Sandboxes | 解除 |
| 国内云 | 公告与文档都没有动 | 腾讯云 1 条计费公告；阿里云与火山方舟窗内无新条目 | 延续，腾讯云多 1 条计费 |
| Mem0 | 第三周无版本 | 第五周无版本，有维护提交 | 静默延续 |

上期未刊窗口背景（12-03 ~ 12-09，不计入本周）：AgentCore Policy、Identity、Agent Registry 的多项更新在 12-02 披露；Runtime V2 成为新建 runtime 的默认版本（12-08）；阿里云百炼的 Automations 与会话事件（12-09）；火山方舟 202611 段的云沙箱与 Webhook；OpenAI Agents SDK alpha.6；Langfuse v4.93 ~ v4.95；browser-use 1.0.12。

### 11.2 新出现

1. Google 语义治理策略正式可用（12-11 太平洋时间）。
2. Google API hub 登记 A2A、AgentCore 与 Foundry 的 agent（预览，12-11 太平洋时间）。
3. Google Security Command Center 新增暴露的 Agent Runtime 与 MCP server 两类发现（12-10 太平洋时间）。
4. Claude API 拒绝限定网络云沙箱的部分调用（12-15）；Claude Code 的企业 IdP 登录与沙箱凭证隔离（12-10 ~ 12-15）。
5. OpenClaw 的命令无法完整检查即拒绝（12.12）与 cron 运行前重检（12.9）；LTS 基线前移（v2026.11.33）。
6. OpenAI Agents SDK alpha.7 的按次审批与 MCP 输出校验。
7. OpenAI Skydive（12-14）、Perplexity Agent API Browser（12-10）、Modal Windows Sandboxes（12-14）、Vercel WebMCP（12-15）、Vercel HarnessAgent v2（12-16）。
8. AWS NeptuneMemory 开源（12-11）；AWS Quick 的身份传播扩到 IAM 联邦用户（12-16）；IAM Identity Center 多外部 IdP（12-16）；Network Firewall 检测攻击侧 agent 框架（12-15）；CodeBuild 的 Lambda MicroVM（12-15）；Cost Categories 支持 Bedrock 属性（12-15）；Ops Agent for FinOps 的组织级覆盖（12-15）。
9. Google ADK Java 2.0.0；Microsoft Agent Framework 1.28.0 的 Foundry hosting 拆包；Dify 1.21.0 的内置 MCP server 与 A2A 1.0 接入；Databricks Unity Gateway 的 Messages API 翻译。
10. Graphiti 1.0.0rc1；OpenViking v0.5.9 的条件写；Cognee v1.6.14 的 SSRF 修复。
11. Phoenix 23.0.0 的在线评测；Grafana Labs 的 Gavel-1 裁判模型；SigNoz 的 Observability MCP Benchmark；Braintrust 0.57.0 的认证缺陷修复；Laminar 的两种 bridge。
12. Composio CLI 的 agent hooks；Nango 的工具调用去重键；agent-browser 0.45.1 的增量观察。

### 11.3 消失或降温

| 对象 | 第 24 期 | 第 26 期 | 判断 |
|---|---|---|---|
| AWS 身份三件套（IAM agent identity、Greenlight、Credential Broker / Daemon） | 主线 | 本窗口内无新的公开披露 | 公告层降温 |
| AgentCore Runtime | 多项带日级时间戳的更新 | 窗内 1 条文档级更新 | 降温：大版本在 12-01，V2 默认在 12-08 |
| Microsoft 控制面 | 公开渠道静默 | Azure Updates 与 Message Center 未取得；只有文档更新日与 SDK 拆包 | 未能确认，入口连续未取得 |
| Google 托管运行时 | 连续第三周静默 | 产品名迁移；Harbor 沙箱评测预览 | 部分静默来自改名 |
| browser-use、Browserbase、Stagehand | 三家都有稳定版 | browser-use 与 Browserbase 无窗内版本；Stagehand 只有 dev 版 | 降温 |
| Firecrawl | 有基础设施条目 | 只有技能与插件 | 转向分发 |
| Guardrails AI、NeMo Guardrails、Ragas、AgentOps | NeMo Guardrails 有新版本 | 四家均无窗内版本 | 静默；AgentOps 最近提交为 2026-06-25 |
| Modal SDK | changelog 未取得 | SDK 版本在窗外，changelog 有 Windows 沙箱 | 入口恢复 |
| Coze / 扣子、Azure Updates | 未取得 | 仍未取得 | 连续未取得 |

### 11.4 两期对照

1. 第 24 期问「门凭什么认人」，第 26 期问「认出人之后，每一次动作凭什么放行」。
2. 上期的建议「撤销不等于中断」需要修订。OpenClaw 本周按入口区分了撤销语义。
3. 主场从 AWS 换成多家并列。AWS 的控制面在窗口内安静，Google、Anthropic、OpenAI、OpenClaw 都有契约级的改动。
4. 可核验性差距延续。Google 的条目只在日级发布记录里；Microsoft 的入口连续未取得；国内三家只有公告列表与月级归档。

---

## §12 发现层摘要

| 组 | 名单外深写或引用 | 仅记录 | 说明 |
|---|---|---|---|
| A（模块 1、8） | 4 条：Skydive（转主控）、Perplexity Browser（转主控）、Claude Platform release notes、Databricks Unity Gateway | 6 条 | 来源：主控 HN Algolia 发现轮（27 个关键词，去重 1,013 条）与固定入口的延展阅读 |
| B（模块 2、3） | 7 条：Skydive、Perplexity Browser、Modal Windows Sandboxes、WebMCP、HarnessAgent v2、agent-browser 0.45.1、CodeBuild MicroVM | 6 条 | `discovery.md` 由主控续跑时补写；未做独立关键词轮 |
| C（模块 4、5） | 3 条：AWS Quick 身份传播、IAM Identity Center 多 IdP、Network Firewall AOF；续跑补入 Google 语义治理、API hub、Security Command Center | 3 条 | 子代理两次失败，由主控收尾，清单偏短 |
| D（模块 6、7） | 3 条：Grafana O11y-1 / Gavel-1、SigNoz Observability MCP Benchmark、Salt Labs guardrails 研究 | 5 条 | 按观测、评测、裁判等词筛选 HN 结果后逐条判断 |
| 主控 | 5 条：Skydive、Perplexity Browser、Ops Agent for FinOps、Network Firewall、Grafana | 2 条 | AWS News Blog 窗内文章与 HN 发现轮的精读 |

未纳入深写但值得下期留意的线索：Interoperable Context 倡议（页面更新 12-07，窗外）；Nubank 为 AI agent 提供 MCP server（页面无日期）；Salt Labs 对约 20 个品牌 chatbot 的对话层 guardrail 绕过测试（12-15，结论是没有返回个人或敏感信息）。

WebSearch：首跑时返回 403；续跑时可以调用，但对本窗口日期的查询没有返回结果。名单外发现依靠 HN Algolia、releases atom、registry 与厂商 changelog。

---

## §13 模块 × 厂商矩阵素材与覆盖汇总

### 13.1 信号强度评分（0 ~ 3；编辑判断，依据为各模块状态表）

0 = 窗内无公开信号或该列不适用；1 = 仅单一条目或仅背景；2 = 单一实质更新；3 = 结构性变化。数据文件：`charts/data-module-vendor-matrix.csv`。

| 模块 | AWS | Microsoft | Google | OpenAI | Anthropic | OpenClaw | 开源·其他 |
|---|---|---|---|---|---|---|---|
| 1 Harness / Agent OS | 2 | 2 | 2 | 3 | 3 | 3 | 3 |
| 2 Runtime / Session / State | 1 | 1 | 2 | 0 | 1 | 2 | 1 |
| 3 Sandbox / Computer Use / Browser | 0 | 0 | 1 | 2 | 3 | 1 | 2 |
| 4 Tool Gateway / Protocol | 1 | 0 | 2 | 1 | 1 | 1 | 3 |
| 5 Identity / Auth / Permission | 2 | 0 | 2 | 0 | 2 | 2 | 1 |
| 6 Context / Memory / Knowledge | 2 | 0 | 0 | 1 | 1 | 2 | 3 |
| 7 Observability / Eval / Guardrails | 1 | 0 | 2 | 1 | 1 | 1 | 3 |
| 8 企业控制面 | 2 | 1 | 3 | 0 | 2 | 0 | 2 |

评分说明：

- 模块 1 的 OpenAI、Anthropic、OpenClaw 给 3，是因为本周都有默认值或契约的改动，而不只是补丁。OpenAI 的按次审批在预发布线。
- 模块 3 的 Anthropic 给 3，依据是沙箱边界的执行者从网络层扩展到服务层。按条目数量计可以降为 2。
- 模块 5 的 OpenAI 为 0，表示本组没有扫到 OpenAI 的身份条目。
- 模块 8 的 OpenAI 本期未覆盖，记 0；OpenClaw 的 Gateway 策略条目计入模块 1，该格不适用。
- Microsoft 多个模块为 0，部分受 Azure Updates 入口未取得影响。这些 0 不等于没有能力，也不等于没有发布。
- Grafana Labs 记在「开源·其他」。D 组分片评分建议中把它记在 Google 名下的写法有误，已更正。

### 13.2 覆盖汇总

- 固定对象与名单外纳入对象均在 §1 ~ §8 的状态表中有一行终态。
- OpenClaw 终态：有动态，无迁出、更名或归档；仓库仍为 openclaw/openclaw，发布链正常。
- 标为「本次未取得」的对象及已试入口：

| 对象 | 已试入口 |
|---|---|
| Azure Updates RSS | 1. `azure.microsoft.com/en-us/updates/feed/`；2. `.../updates/releasecommunications/api/v2/azure/rss`；3. `www.azure.microsoft.com/.../api/v2/azure/rss`；4. `azure.microsoft.com/releasecommunications/api/v2/azure/rss`；5. `www.microsoft.com/releasecommunications/api/v2/azure/rss`；6. `azure.microsoft.com/en-us/updates/feed/?service=...` 与 `api/updates/updatefilter` |
| Agent 365 / M365 Message Center | 1. `learn.microsoft.com/en-us/agent-365/whats-new`；2. `learn.microsoft.com/en-us/agent-365/`；3. Tech Community Microsoft365Blog RSS；4. `microsoft.com/en-us/microsoft-365/blog/rss/`；Message Center 需要登录 |
| Coze / 扣子更新日志 | 1. `www.coze.cn/open/docs/guides/changelog`；2. `www.coze.com/open/docs/guides/changelog` |
| Google Agent Identity 文档 | 1. `cloud.google.com/iam/docs/agent-identities`；2. `cloud.google.com/kubernetes-engine/docs/how-to/agent-identity`；另上期 2 个路径 |
| Azure API Center / APIM | 1. Azure API Management 文档仓库 commits API；2. Azure Updates 的入口 |
| 阿里云 AgentBay 沙箱发布记录 | 1. `help.aliyun.com/zh/agentbay/product-overview/release-notes`（404 页）；2. 百炼 Agent 平台功能更新页（未包含沙箱产品） |
| Arcade 版本号 | 1. GitHub releases 与 tags API；2. PyPI `arcade`；3. npm `arcade` |
| Helicone #5907 的具体默认值 | 1. commits atom；2. 提交页的文件清单（diff 未读） |

未扫对象：OpenAI 托管沙箱文档的发布日期；Gemini Agent 产品页的发布日期；X 与其他社交信号；腾讯云 ADP 的运行时与沙箱能力；火山方舟 202612 段是否在别处发布。

---

## §14 来源

- **AWS**：[What's New feed](https://aws.amazon.com/about-aws/whats-new/recent/feed/)｜[AgentCore 发布说明](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/release-notes.html)｜[Ops Agent for FinOps](https://aws.amazon.com/blogs/aws/aws-ops-agent-for-finops-preview-analyze-costs-across-your-organization-in-aws-organizations-and-ask-cost-questions-from-aws-ops-agent/)｜[NeptuneMemory](https://aws.amazon.com/about-aws/whats-new/2026/12/neptunememory-amazon-neptune/)｜[neptune-memory 仓库](https://github.com/aws/neptune-memory)｜[Quick 身份传播](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-quick-extends-trusted-identity-propagation-iam-federated-users/)｜[IAM Identity Center 多 IdP](https://aws.amazon.com/about-aws/whats-new/2026/12/iam-identity-center-multiple-idps/)｜[Network Firewall](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-network-firewall-agentic-offensive-frameworks/)｜[CodeBuild MicroVM](https://aws.amazon.com/about-aws/whats-new/2026/12/codebuild-lambda-microvm-support/)｜[Cost Categories](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-cost-categories-amazon-bedrock/)
- **OpenClaw**：[Releases](https://github.com/openclaw/openclaw/releases)｜[v2026.11.33](https://github.com/openclaw/openclaw/releases/tag/v2026.11.33)｜[CHANGELOG 2026.12.9](https://raw.githubusercontent.com/openclaw/openclaw/main/CHANGELOG/2026.12.9.md)｜[CHANGELOG 2026.12.12](https://raw.githubusercontent.com/openclaw/openclaw/main/CHANGELOG/2026.12.12.md)
- **OpenAI / Anthropic**：[OpenAI Agents SDK alpha.7](https://github.com/openai/openai-agents-python/releases/tag/v1.0.0-alpha.7)｜[OpenAI Agents SDK CHANGELOG](https://github.com/openai/openai-agents-python/blob/main/CHANGELOG.md)｜[Meet Skydive](https://openai.com/index/meet-skydive/)｜[Claude Code CHANGELOG](https://raw.githubusercontent.com/anthropics/claude-code/main/CHANGELOG.md)｜[Claude Platform release notes](https://platform.claude.com/docs/en/release-notes/overview)｜[Claude API restrictions in limited sandboxes](https://platform.claude.com/docs/en/managed-agents/limited-sandbox-api-calls)｜[Claude Agent SDK releases](https://github.com/anthropics/claude-agent-sdk-python/releases.atom)
- **Google**：[Cloud release notes](https://cloud.google.com/release-notes)｜[语义治理概览](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/semantic-governance-overview)｜[配置语义治理](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/policies/configure-semantic-governance)｜[ADK Java 2.0.0](https://github.com/google/adk-java/releases/tag/v2.0.0)｜[Vertex AI release notes](https://cloud.google.com/vertex-ai/docs/general/release-notes)（12-17 快照时可读，12-19 复查返回 404，页面疑随 Vertex AI 并入 Gemini platform 而迁移）
- **Microsoft / 框架**：[Foundry Hosted Agents](https://learn.microsoft.com/en-us/azure/foundry/agents/concepts/hosted-agents)｜[Microsoft Agent Framework releases](https://github.com/microsoft/agent-framework/releases.atom)｜[Dify v1.21.0](https://github.com/langgenius/dify/releases/tag/1.21.0)｜[LangGraph releases](https://github.com/langchain-ai/langgraph/releases.atom)｜[LangChain releases](https://github.com/langchain-ai/langchain/releases.atom)｜[Strands harness-sdk releases](https://github.com/strands-agents/harness-sdk/releases.atom)｜[Databricks 12 月发布记录](https://docs.databricks.com/aws/en/release-notes/product/2026/december)｜[Perplexity Browser](https://www.perplexity.ai/hub/blog/introducing-the-browser-in-the-agent-api)
- **沙箱 / 浏览器**：[Modal Changelog](https://modal.com/changelog)｜[Windows Sandboxes](https://modal.com/docs/guide/sandbox-windows)｜[E2B releases](https://github.com/e2b-dev/E2B/releases.atom)｜[agent-browser](https://github.com/vercel-labs/agent-browser/releases.atom)｜[WebMCP](https://vercel.com/blog/making-the-web-agent-native-with-webmcp)｜[HarnessAgent v2](https://vercel.com/changelog/harnessagent-v2-durable-execution)
- **协议 / 身份**：[MCP Registry releases](https://github.com/modelcontextprotocol/registry/releases.atom)｜[MCP 规范 releases](https://github.com/modelcontextprotocol/modelcontextprotocol/releases.atom)｜[MCP SEPs](https://modelcontextprotocol.io/seps)｜[A2A releases](https://github.com/a2aproject/A2A/releases.atom)｜[Composio changelog](https://docs.composio.dev/docs/changelog/2026/12/14.md)｜[Nango releases](https://github.com/NangoHQ/nango/releases)｜[IETF OAuth WG documents](https://datatracker.ietf.org/wg/oauth/documents/)｜[flow labels -03](https://www.ietf.org/archive/id/draft-correa-oauth-aat-flow-labels-03.txt)｜[Intent Token -05](https://www.ietf.org/archive/id/draft-chen-oauth-agent-intent-token-05.txt)
- **记忆 / 观测**：[OpenViking](https://github.com/volcengine/OpenViking/releases.atom)｜[Graphiti v1.0.0rc1](https://github.com/getzep/graphiti/releases/tag/v1.0.0rc1)｜[Cognee releases](https://github.com/topoteretes/cognee/releases.atom)｜[Phoenix PR #13989](https://github.com/Arize-ai/phoenix/pull/13989)｜[Langfuse releases](https://github.com/langfuse/langfuse/releases.atom)｜[Langfuse PR #21883](https://github.com/langfuse/langfuse/pull/21883)｜[LangSmith changelog](https://docs.langchain.com/langsmith/changelog.md)｜[Braintrust changelog](https://docs.braintrust.dev/changelog)｜[Laminar changelog](https://laminar.sh/docs/changelog)｜[OTel GenAI semconv](https://github.com/open-telemetry/semantic-conventions-genai/commits/main.atom)｜[Grafana Labs 新闻稿](https://grafana.com/press/2026/12/10/grafana-labs-introduces-specialized-open-weight-and-decision-models/)｜[SigNoz benchmark](https://signoz.io/observability-mcp-benchmark/)
- **国内云**：[百炼 Agent 平台功能更新](https://help.aliyun.com/zh/model-studio/agent-platform-release-notes)｜[火山方舟产品更新公告](https://www.volcengine.com/docs/1159177)｜[腾讯云公告](https://cloud.tencent.com/announce)

---

## §15 覆盖与局限

### 15.1 运行情况

- 首次运行 2026-12-17 06:17 CST 启动，四组并行派出。会话多次长时间停滞，四个组各重派一次，C 组重派后仍失败，由主控收尾。2026-12-18 12:36 CST 本机重启导致运行中断，2026-12-18 21:58 CST 续跑，2026-12-19 成稿。窗口与期号未改。
- 续跑时新增了三部分：Google Cloud 总发布记录的逐条复核（更正了 A 组对 Google 控制面的结论）、C 组缺口的补核、B 组缺失的 `discovery.md`、`carryover.md`、`matrix-notes.md`。

### 15.2 分片之间的冲突与处理

| 冲突 | 处理 |
|---|---|
| OpenClaw 2026.12.8 与 12.10 的发布时间，主控初查记为 12-10，B 组把 12.10 记为 12-12 11:48 | 以 API `published_at` 为准：12.8 为 12-11 05:49，12.10 为 12-11 11:48 CST；主控初查漏列了 12.7（12-10 07:57） |
| Google 控制面：A 组记「窗内无条目」，主控补位版记「Agent Engine 并入新产品的发布记录」 | 续跑时逐条读总发布记录 feed，确认语义治理 GA、API hub 登记 agent、Security Command Center 三条在窗内，已改写 §8 |
| Security Command Center 新发现类别的日期：补位版记「日期未取得」 | 已补为太平洋时间 12-10 |
| D 组评分建议把 Grafana Labs 记在 Google 名下 | 更正：Grafana Labs 是独立公司，记在「开源·其他」 |
| Claude Code 2.1.348 的 hook 条目，A 组表述容易读成「本周起继续执行」 | 对照 CHANGELOG 后确认：继续执行是既有行为，2.1.348 新增的是 stderr 告警 |

### 15.3 局限

- **日级日期**：Google Cloud 发布记录是太平洋时间的日级日期，窗内条目没有具体时刻；12-16 的条目无法确定是否在窗口结束前。Claude Platform 发布记录也是日级。
- **未取得**：Azure Updates、Agent 365 / M365 Message Center、Coze 更新日志、Google Agent Identity 文档、Azure API Center / APIM、阿里云 AgentBay 发布记录，已试入口见 §13.2。Microsoft 的「静默」与国内三家的「无新条目」只能到入口级核验的强度。
- **机制未取得**：Databricks Unity Gateway 的请求翻译方式；Foundry Hosted Agents 文档 12-13 的具体增量；MCP Registry 治理规则；Langfuse MCP 代理的租户边界测试；DeepEval agent judge；Helicone #5907 的具体默认值；NeptuneMemory 的 What's New 单页正文；AWS Quick 页面末段。
- **未完整读取**：Anthropic 限定沙箱的逐条调用清单子页；agent-browser 0.45.1 的 Bug Fixes 与 Breaking 段；OpenClaw 各版本 CHANGELOG 只读了头部、Highlights、Security、Automations 与 Updates 节；OpenClaw 的 8 个 beta 只到标题级；E2B 其余 6 个包只核了标题与时间。
- **厂商自述、未独立核实**：Skydive 的速度与基准数字；Perplexity 的基准与成本数字；Ops Agent for FinOps 的 15,000 个 agent spaces；Grafana 的评测结果；SigNoz 基准的排名；WebMCP 所引的 Shopify 数据；NeptuneMemory 的每小时成本。
- **名单外发现的召回不足**：WebSearch 对本窗口没有返回结果；B 组与 C 组没有做独立的关键词轮；新项目、新厂商类的线索主要来自 HN。
- **未扫**：OpenAI 托管沙箱文档、Gemini Agent 产品页的发布日期、X 与社交信号、腾讯云 ADP 的运行时能力、第 25 期窗口内可能遗漏的事项（不补做）。
- **预发布与个人草案**：OpenAI alpha.7、Foundry hosting 拆包、Google API hub 登记 agent、Harbor 沙箱评测、MCP Registry 的 AI Catalog 都是预览或预发布；IETF 两条草案是个人草案。
- 第 25 期未刊，本期与第 24 期直接对比，中间隔了一个未刊窗口。第 20 期缺号未补做。

### 15.4 下期结转

1. OpenAI alpha 线的按次审批是否进入稳定线；Langfuse MCP 代理是否进入生产区域。
2. Google 单策略演练、Agent Identity for GKE GA、Apigee MCP 参数投递的准确发布时间；Anthropic 12-16 的 OpenTelemetry 导出 GA 与 Usage and Cost Analytics。
3. OpenClaw 的运行前重检是否扩展到 cron 之外的入口；LTS 通道的支持期限。
4. Azure Updates、Agent 365 / Message Center、Coze 更新日志，需浏览器补证。
5. Graphiti 1.0.0 正式版（12-17）与 Opik 2.5.0 系列（12-17）落在下期窗口。
6. AgentOps 最近一次提交是 2026-06-25，若下期仍无动态，提示读者评估迁移。
7. 阿里云 AgentBay 与火山方舟 202612 段；腾讯云 ADP 的运行时与沙箱能力。

