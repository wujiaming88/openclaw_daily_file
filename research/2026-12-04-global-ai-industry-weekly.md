# 全球 AI+产业研究周报 · 第 20261204 期（母稿·冻结）

- 运行日：2026-12-04（周五，Asia/Shanghai）
- 观察窗口：**2026-11-27 00:00 → 2026-12-03 24:00**（上周五 00:00 → 本周四 24:00）。全文「本周」仅指该窗口。
- 期号：第 20261204 期；周环比对照第 20261127 期（窗口 2026-11-20~11-26，主线「按工位落地，按单元结算」）。
- 缺期说明：第 20261106 期未完成，本期不补做、不改窗口、不改期号；涉及该窗口事项一律标「补登/上期未刊，非本周」。
- 读者：行业解决方案负责人 / 产业观察者（主责 R2，协同 R3）。研究「AI 如何落入各行各业」，不以大模型公司本身为研究对象。范围不含大健康一级。
- 范围：工业制造、创意与内容、商业与公共服务、教育科研四个一级行业；地域以中美（含香港）为主，兼顾新马/东南亚、欧洲、中东。
- 取证通道：本环境 `WebSearch` 403，全程使用 Bing News RSS + 原文直抓；`press.siemens.com`、`wellsfargo.com`、`changelog.shopify.com` 等一手页本期可直接读取。

---

## §0 一句话结论

**上周的问题是「放行到多小的单位、按什么结算」；这一周的问题变成了：批准留在哪一层、越权谁来拦、事后拿什么作证。四个行业给出的答案相同——不留在 agent 里。**

银行把它写进条款：Wells Fargo 客户协议第 15 条的原文本期读到，经授权的 agent 发起的交易视同客户本人、银行不再额外验证；同时银行保留要求客户「登记 agent」、限制或终止其访问的权利。工业把它做进运行时：Rockwell 与 NVIDIA 的演示让 agent 在工厂边缘完全离线生成 PLC 代码，防护由 agent 之外的 OpenShell 强制执行，默认拒绝、越权留痕。支付与企业软件把它做进平台：AWS 要求每笔扣款先取得买家对「物品与总额」的批准并保存签名记录，Salesforce 要求所有 agent 注册并表明身份后才能计量。反例来自学校：Google 的管理员控制台没有「只用搜索、不用 AI」的选项，学区只能自己在外围加过滤、插件和账号策略。

一句话：**agent 的「自控」不再被当作安全边界；登记、限额、批准、留证正在成为 agent 外面的四件标配。规模仍然是反证——黑五期间 agent 结账占全部购买不到 1%。**

据此选定本期主线专题：**闸门装在 agent 外面**（§2）。

---

## §0.1 本期 TOP5（母稿锚点，均窗内）

| # | 日期 | 主体 | 事实（摘要） | 机制（一句话） | 证据级 | 一手来源 |
|---|---|---|---|---|---|---|
| 1 | 12-02/12-03（条款 11-24 生效） | Wells Fargo（原文）+ 美国国会金融服务委员会听证 | Wells Fargo Online Access Agreement 第 15 条原文：给 agent 访问权即视为本人授权、无需进一步验证、「AT YOUR OWN RISK」；银行可要求客户登记 agent、更改或收回接口、限制或终止其访问。12-03 法律分析指出 Reg E 下「是否授权」由银行举证。12-02 国会听证上，FIS 主张按支付轨道规则分配责任，Lead Bank 主张责任跟随出错环节、由银行执行客户上限 | 把 agent 定性为客户的代理人，同时给自己留下「登记 + 封禁」的白名单入口 | A（条款原文）/ B（听证引语） | https://www.wellsfargo.com/online-banking/online-access-agreement/ |
| 2 | 12-03（另 12-01、11-30） | Rockwell Automation × NVIDIA；Synopsys；CrowdStrike | Rockwell 演示 FactoryTalk Conductor + 微调 Nemotron + OpenShell，在边缘 GPU 工控机上完全离线生成 PLC 代码；防护在 agent 之外强制，默认拒绝，越权尝试可被阻断并记录。NVIDIA 12-01 称 OpenShell 已交 CNCF 托管。Synopsys 同用 OpenShell，并以验证引擎为锚评估 agent。CrowdStrike 11-30 把 AI Kill Switch 接入 OpenShell | 把「能做什么」交给模型，把「允许做什么」交给 agent 外的运行时 | A（官方稿）/ B（性能数字） | https://www.prnewswire.com/news-releases/rockwell-automation-demonstrates-secure-fully-offline-agentic-ai-for-industrial-automation-with-nvidia-302957286.html |
| 3 | 11-28 ~ 12-03 | Accertify / Adyen / Salesforce；NIQ × Similarweb | 黑五期间 55% 的零售商户出现过 agent 完成的结账，但占全部购买远低于 1%；Adyen 称其平台 agent 交易不到 0.5%；Salesforce 估计 23% 的假日订单受 AI 影响。12-03 NIQ 与 Similarweb 推出测量产品，把「被推荐、被引流、被成交」拆成链路 | 同一周第一次同时出现「倍数高、占比小」的分口径数字，并开始被做成可采购的指标 | A（Accertify、NIQ 新闻稿）/ B（各厂商口径） | https://finance.yahoo.com/media-advertising/articles/accertify-black-friday-data-shows-201800520.html |
| 4 | 12-01 ~ 12-03 | 八州家长 / 美国学区 / Google；Harvard SDP × Center for OBC | 12-01 八州家长在德州联邦法院起诉 Google，不索赔偿，要求从教育产品中移除 Gemini 或让学校、家长可控。12-03 纽约市承认已在学生设备上屏蔽 Google 搜索里的 AI，并称 Google 没有「只用搜索不用 AI」的选项。12-03 哈佛 SDP 与 Center for OBC 启动 6 学区、30 个月计划，合同至少 40% 的金额挂钩学生学习结果 | 平台不给开关，用户只能在外围加闸，并把争议交给法院；采购端改用「结果挂钩」替代「使用量」 | A（官员发言、公司声明、新闻稿） | https://www.chalkbeat.org/newyork/2026/12/03/nyc-schools-clash-with-google-over-student-ai-tools/ |
| 5 | 12-02（另 11-30） | 中办、国办；教育部 | 12-02 中办、国办发布《关于深入推进基础教育高质量发展的意见》，专节「稳慎推进人工智能应用」：建好国家教育大数据中心与国家中小学智慧教育平台，稳妥推进 AI 融入教育教学和学校治理，赋能「教、学、管、评、研」，加强学生 AI 素养教育。11-30 公开的教育部《中小学生人工智能素养框架（2026 年版）》把 AI 素养纳入教育质量评估体系和学生综合素质评价体系，并明示「切忌演变为新的应试指标」 | 中央定「稳慎」节奏，由国家和省级平台集中承载；部级框架定评价口径，但明确不做新增考试 | A（转载全文；gov.cn 与 moe.gov.cn 原页未取得） | https://news.qq.com/rain/a/20261203A05RND00 |

选择口径：按「是否改变交付结构、责任边界、计量单位或采购方式」排序，不按声量。第 1 条改变责任边界；第 2 条改变交付结构；第 3 条改变计量口径；第 4 条改变采购方式并暴露闸门缺位的代价；第 5 条定下中国基础教育的推进节奏与评价口径。

---

## §1 发现层摘要

### 1.1 扫面结构与执行说明

| 组 | 范围 | 固定对象 | 有动态 | 静默 | 未取得 | 名单外纳入 |
|---|---|---|---|---|---|---|
| A1 | 工业·现场与产线 | 28 | 17 | 11 | 0 | 5（另有 1 组景气与数据条目） |
| A2 | 工业·工程工艺与基座 | 27 | 16 | 10 | 1 | 1 |
| B | 创意与内容 | 30（另含上期结转的 TIDAL 一行） | 24（含 TIDAL） | 6 | 1 | 2 |
| C | 商业与公共服务 | 35 | 23 | 12 | 0 | 6 行（含 17 个子对象） |
| D | 教育科研 + 政策 | 33 项（48 个子对象） | 18（另 1 项仅有二手转述） | 14 | 0 | 4 |
| 合计 | — | **153** | **98** | **53** | **2** | **18** |

- 五组均实际落盘并完成名单外宽口径发现（各组 `discovery.md`）。五组均一次派出、无重派；B 组中途约两小时无新落盘，主控发消息催促后完成。
- 「有动态」包含只读到标题或二手转述的弱信号（B 组 24 个中有 6 个仅标题，C 组 23 个中有 5 个仅二手），也包含上期结转对象在本窗内的少量新增量。
- 固定对象合计 153 项含跨组重复主体（Siemens、Schneider 在 A1/A2 各计一次；欧盟 AI Act 在 C/D 各计一次），去重后按一级行业统计见下。

**一级行业有料对象数（去重、含名单外纳入，供 fig1 使用）：工业制造 36｜创意与内容 26｜商业与公共服务 28｜教育科研与政策 23。**

口径＝该行业在窗内至少有一条可核条目的对象数（固定对象 + 名单外纳入，含 C 级弱信号）；同一主体跨组不重复计（Siemens、Schneider 计入工业一次；欧盟 AI Act 计入教育科研与政策一次）。合计 113 个去重对象。上期为 104 个（固定对象 166、有料 108），本期固定对象数相近、有料对象数略高。**覆盖数不等于行业景气**：本期窗内有 NVIDIA GTC Washington（11-30~12-03）、AWS re:Invent（11-30 起）与美国黑五复盘，工程软件、云计算与零售数据三类条目集中出现。

![本周各一级行业「有料」对象数柱状图：工业制造 36、创意与内容 26、商业与公共服务 28、教育科研与政策 23](assets/images/posts/2026-12-04-ai-industry-weekly-fig1.png)

*图 1｜本周各一级行业「有料」对象数（2026-11-27~12-03）。口径：窗内至少 1 条可核条目的对象（固定名单 + 名单外纳入），同一主体不重复计，共 113 个。本图为**覆盖广度**指标，不是行业活跃度指标。数据来源：本期 master.md §1.1；原始数据 `charts/data-industry-covered.csv`。*

### 1.2 覆盖表结论（明细见 `shards/*/coverage.md`）

- **工业制造（A1+A2）**：有料 36 个去重对象。核心是 Rockwell × NVIDIA 离线 agent 与 OpenShell 的多家采用者、Synopsys 与 PTC 的工程 agent 接口、工信部「智赋万企」通知、四条由集成商承担的人形落地、Schneider × Nestlé 的存量改造。Siemens 工程核心、ABB、Universal Robots、日系三家、标准组织窗内静默；徐工汉云未取得。
- **创意与内容**：有料 26。Canva 的内部推理成本、Udio 的日志样本命令、Equity × Pact 协议、TIDAL 清库规模更新、博纳 AI 长片的票房复盘、AI 短剧的审核配额是主线；UMG、Deezer、Publicis、Getty、JioStar、美图静默；EloElo 未取得。
- **商业与公共服务**：有料 28。Wells Fargo 条款原文、国会听证、AWS 与 Salesforce 的平台内批准与登记、账户行限额试点、黑五分口径数据是主线；Visa、Checkout.com、SAP、新加坡两家监管机构、微软、Sierra、京东、美团静默。
- **教育科研与政策**：有料 23。八州家长诉讼、纽约与洛杉矶等学区的拦截方式、Harvard 的结果导向合同、中办国办《意见》与教育部素养框架、韩国考场指引的执行成本、欧盟 AI Act 禁令适用是主线；上海市教委、湖南后续、NIST、ISO/IEC、OECD、海外教育科技厂商静默。

### 1.3 「未取得」对象与已试入口（≥2）

| 对象 | 已试入口（均失败或无窗内结果） |
|---|---|
| 徐工汉云 | ① hanyun.cn 首页与 /news（空响应）；② xcmg.com/hanyun（404）；③ xcmg.com/news；④ Bing News 四条中文 query |
| EloElo（Dolphin AI Studio） | ① NewsBytes（403）；② Mint/MSN（无正文）；③ Bing News（仅两条同源条目） |
| Citi、Chase 条款原文页 | ① citi.com 三个路径（空响应或 404）；② chase.com 三个路径（壳页）；③ WebFetch（404） |
| Walmart Agentic Access Terms、PayPal Agentic Virtual Card 条款原文 | ① walmart.com 两个路径与 corporate.walmart.com；② Bing News 多条 query；均无原文页 |
| 工信部「智赋万企」通知、智能体终端进网通知原页 | ① miit.gov.cn 两个栏目页（无可读条目）；② Bing News 多条中英文 query（仅媒体转述） |
| 中办国办《意见》、教育部素养框架原页 | ① gov.cn、moe.gov.cn（取不到）；② 读到腾讯网、中国教育在线的转载全文 |
| AWS AgentCore payments 原页、CrowdStrike 新闻稿原页、Mastercard × Krungthai 新闻稿原稿 | ① aws.amazon.com 四个路径（壳页）；② Business Wire（无权限）；③ mastercard.com 新闻稿路径（无正文）——均改用二手互证 |
| 欧盟委员会 AI Act 禁令适用新闻稿与草案指南 | ① EC presscorner、digital-strategy 官方页（抓取无匹配）；② 仅得 Sofia Globe、EUbusiness 转述 |
| 美国教育部以外：芝加哥董事会表决日程、Anne Arundel 政策文本、Google 诉状与众议员信件原件 | ① cps.edu 董事会页（需浏览器）；② 付费墙；③ Bing News 多条 query（无表决日期条目） |
| 美国 GSA / 联邦 AI 采购 | ① Bing News 四个 query；② 连续多期未取得一手新闻页，本期亦未猜到入口 |
| Retail TouchPoints 两篇报道 | ① 原站（浏览器校验）；② Adobe 同口径数字改用 Pulse 2.0、WFAA（仅标题） |

### 1.4 名单外发现（宽口径，深写纳入 18 条，摘其要）

- **工业**：PIA Automation × AGIBOT × Siemens Amberg 人形上料试点；Asylon × 美国空军 × Agility Digit；宇树 × 中石油昆仑制造合资公司；Path2 的机器人单元设计工具（单元设计包每个 495 英镑或每月 99 英镑）；Groundup.ai 的工业预测性维护合同（仅摘要）；SimScale 的 CAE agent 采用数字；Digital Twin Consortium 的跨公司 agent 谈判测试床（仅标题）。
- **创意**：英国 Equity × Pact 表演者 AI 保护协议；AI 短剧审核配额收紧（网传）；德国「生成即付费」提案；Omnicom 亚洲的 AI 微短剧挑战；Roblox × Epidemic Sound。
- **商业**：NIQ × Similarweb 测量产品；Accertify、Forter、Stripe 的黑五数据；TrueLayer × Papa John's 与 GoCardless 的 FCA 沙箱落地；国会听证中的三家口径；AWS Greenlight；英国零售商接入 OpenAI dots；Human Forward 的零售 readiness 报告。
- **教育/政策**：中办国办《意见》；麦迪逊学区的网络层过滤；纽约市的采购延迟；智利与印度法院对 AI 作弊处罚的司法确认；韩国拟把 AI 重点学校扩至 1,500 所（仅摘要）。
- **仅记录不深写**：GovAI 融资（金额口径冲突）、Axway、Agentic Defense Solutions、Verona、HiddenLayer、亿脑万象、知业科技等标题级条目。

### 1.5 窗口纪律记录（易误读项）

| 事项 | 事件日 | 处理 |
|---|---|---|
| Wells Fargo 第 15 条生效 | 2026-11-24 | **上期窗口**；本期写的是原文读取（15(g) 等新增量）与 12-02/12-03 的听证和法律分析 |
| Shopify changelog「Agentic 订单拒付证据」 | 2026-11-25 | **上期窗口、上期未刊**；PYMNTS 11-27 报道落在本期 |
| Amex × ChatGPT Wallet 首次集成 | 2026-11-13 | **背景，非本周**；本周是 12-03 扩展到更多持卡人 |
| 快手 Q3 财报（可灵投入） | 2026-11-19 | **背景，非本周**；本周只有复盘 |
| 《三星堆：未来往事》上映 | 2026-10-23 | **背景，非本周**；本周是 12-01 的票房复盘 |
| Lilly Endowment 高教 AI 拨款公布 | 2026-11-23 | **上期窗口**；本周是各校刊发 |
| 智利法院维持开除裁定 | 2026-11-24 | **本周新披露的历史事项** |
| TIDAL 删除全 AI 曲目 | 2026-12-09 | **删除日在窗外**；本期只写规模更新与工会声援 |
| Schneider × BCG 印度合作 | 报道 2026-12-04（IST） | **窗外**，仅作线索，未进正文 |
| NVIDIA Nemotron 4 Super | 2027 年初 | **尚未发布**；Rockwell 演示用的是现有 Nemotron 的微调版 |
| 工信部智能体终端进网通知 | 2026-11-06 印发 | **背景**；本周只有评论文章，原文仍未取得 |
| Google K-12「默认关闭」政策 | 2026-11 初 | **背景**；本周写的是诉讼、学区拦截与公司声明 |

---

## §2 主线专题：闸门装在 agent 外面

### 2.1 结论（先行）

本周四个行业各自把同一件事做了一遍：**批准、限额和记录不再依赖 agent 自己「守规矩」，而是放到它够不着的地方。** 银行放在条款里，工业放在运行时里，支付与企业软件放在平台里，账户行放在银行侧的确认页里。可以对照的反例是学校：平台方不给开关，学区只能在外围自己加闸，结果并不彻底。

这条线与上期相接。上期各方在定义「单元」——工位、许可、一笔令牌、一次调用；单元定下来之后，本周要回答的是：**谁来批准这个单元里的动作，谁来拦住越出单元的动作，出了事拿什么证明。**

### 2.2 四层闸门的机制拆解

**① 条款层：Wells Fargo Online Access Agreement 第 15 条（原文本期取得）**

- 事实：页面版本「Version Effective November 24, 2026」。15(d) 规定，客户若用登录凭证或其它方式授权 agent 代为行动，agent 发起的指令「视为由你直接发起并授权，无需进一步验证」，银行「无义务调查、核实或确认」其权限、真实性或有效性。15(e) 写明「Your use of any AI Agent is AT YOUR OWN RISK」，客户单独负责监控 agent、确保其在授权范围内行动，并对 agent 对指令的解读或执行、非预期行动、超出授权的行为负责。15(f) 要求客户及时撤销授权，「保留撤销证据」并在银行要求时提供。15(g) 是上期二手摘录里没有的：银行保留权利随时更改安全要求，「包括要求你向我们登记你的 AI Agent」；更改、限制或停止面向 agent 的接口；限制、禁止、暂停或终止 agent 的访问，「包括限制 AI Agent 的某些行动」。电汇条款另写明，允许 agent 访问「可能损害」客户已同意的「商业上合理的安全程序」。（A，主控 12-04 直抓原文核对）
- 机制：三段式。第一，把 agent 定性为「客户的代理人」而不是「银行的服务」，于是「是否授权」的认定被推到客户一侧。第二，用「法律另有规定的除外」作兜底，把与联邦法的冲突留给诉讼。第三，保留单边的登记、封禁和收回接口权，为将来「银行批准的 agent 通道」留出空间。
- 窗内新增解读：12-03 律所 Dickinson Wright 的法律分析指出，个人账户的借记卡与 ACH 交易受 Regulation E 约束，诉讼中银行承担证明「已授权」的责任，EFTA 禁止消费者放弃权利；同文转述 Chase 的条款禁止外部 agent 使用登录凭证、但允许经银行批准的接口访问，Citi 的条款称凭证泄露后被他人或 agent 使用所作交易也视为客户授权。（B）
- 窗内新增口径：12-02 美国国会金融服务委员会听证。FIS 主张「管理支付轨道的规则应分配责任」，不需要新联邦法；Lead Bank 主张「责任跟随出错的地方」，授权范围内由客户负责、agent 越权时由银行担责，并建议限制 agent 可访问的金额、由银行在批准付款前执行客户上限；Adyen 要求打通社交平台、支付商与银行之间的诈骗信号共享。（B，PYMNTS 引语）
- 缺口：Citi 与 Chase 条款原文页本期仍未取得（各试 3 个以上入口）；听证只有立场、无法案文本。

**② 运行时层：OpenShell 与「agent 之外的强制」（Rockwell × NVIDIA、Synopsys、CrowdStrike、ServiceNow）**

- 事实：12-03 Rockwell 发布与 NVIDIA 的集成演示。FactoryTalk Conductor 承载 agent，模型是 Rockwell 用自身数据微调的 NVIDIA Nemotron，运行在「NVIDIA RTX Spark 或 Rockwell ASEM GPU 工控机」这类边缘设备上，「完全离线」生成 PLC 代码。OpenShell 被定义为 CNCF 托管的开放安全运行时：「每个 agent 运行在隔离环境中，由它控制 agent 可访问的文件、网络、凭证与系统；这些防护在 agent 之外强制执行，有助于防止被覆盖或绕过」。访问策略是「deny-by-default」，对未批准目标的访问尝试「可被阻断并记录以备审查」。（A，PR Newswire 原文，主控核对）
- 互证一：NVIDIA 12-01 官方稿称 OpenShell「现已由 CNCF 托管」，采用者包括 CrowdStrike、Databricks、EY、IBM、Palantir、Rockwell Automation、ServiceNow 等；并点名 Rockwell 正把 OpenShell 集成进 FactoryTalk Conductor。（A，主控核对）
- 互证二：Synopsys 12-01 称 OpenShell 为其 Autopilot 平台「补足 guardrails，提供安全运行时层，强化 agent 执行的隔离与策略控制」；同一篇稿里，评估由验证引擎承担——NeMo Eval Author 发现测试套件缺口后，AMS AgentEngineer 完成率提升 25%；后训练的 Nemotron 配 Verification AgentEngineer 的 token 效率为对比模型的 11 倍、UVM 覆盖率通过率高 11 个百分点。（A/B，厂商基准）
- 互证三：CrowdStrike 11-30 宣布把 Falcon Guardian 的 AI Kill Switch 接入 OpenShell，企业可以在 agent 运行的位置检测并终止失控 agent，并计划在 OpenShell 内做原生 Falcon 传感器集成。（B，Business Wire 原稿被拦，经 Cyber Daily 12-02 转述）
- 互证四：ServiceNow 12-01 发布 Control Tower 与 Amazon Bedrock AgentCore 的集成：策略在一处定义并同步；「AI Passport」携带 agent 的 token 限额与支出策略，访问工具前须「签到」，可被立即禁用而无需重新部署。客户 Entergy 称计划按策略实现 agent 的 kill switch。能力仍在预览阶段。（A，新闻稿；客户口径为 B）
- 机制：策略执行点从 agent 内部移到 agent 外部。agent 只负责提出动作，运行时决定它能接触什么；即使模型被诱导越权，执行层也不放行并留下日志。Rockwell 稿里的「离线」因此由两件事组成：模型在边缘设备上跑，治理在 agent 之外强制。
- 缺口：Rockwell 没有披露生成的 PLC 代码如何验证、如何回滚，也没有计价、正式发布日期和具名客户。NVIDIA 稿称 Conductor 运行在 DGX Station 上，Rockwell 稿称边缘设备是 RTX Spark 或 ASEM 工控机，两稿硬件口径不同。拦住越权不等于代码正确。

**③ 平台层：支付编排与企业软件里的「先批准、留签名、再执行」（AWS、Shopify、Salesforce）**

- AWS：11-29 AWS 扩展 AgentCore payments，接入 Stripe、PayPal、Amazon Pay。据 PYMNTS 12-01 引新闻稿，保护由 AgentCore 强制执行「而不是交给购物 agent」：每笔扣款需买家批准物品与总额，AgentCore 保留该批准的签名记录，买家在支付提供商自己的安全表单中付款，卡与钱包信息不与 agent 共享；商户通过 AgentCore policy 设消费上限，并仍是 merchant of record。（B，AWS 原页被反爬拦截）
- 互证：借贷平台 LoanPro 12-01 的新闻稿给出同一机制在催收场景的落地——「借款人在任何资金流动之前同意，贷款方的规则放在模型碰不到的地方，每一步都留有记录」；每笔付款由借款人批准并签名保存，卡号直接进入 Stripe 的表单。（B，厂商新闻稿）
- Shopify：changelog 11-25 条目「Get more evidence for chargebacks on Agentic orders」写明，来自 Agentic 渠道的订单发生欺诈拒付时，现在自动附上 Shopify 提供的结账信息，「让你有更多证据应对」。（A，主控直抓 changelog 列表核对标题、日期与上述表述）据 PYMNTS 11-27 引述条目，所附信息包括客户为助手设置的消费上限、结账时记录的支付批准，以及已知时的助手名称。（B）
- Salesforce：12-02 公布外部 agent 定价。所有 agent「无论如何接入都必须注册并表明身份」，以便企业控制每个 agent 能访问什么并保留其工作记录；企业 agent 从第一个动作起计费，标准动作每次 0.01 美元、涉及多记录类型或触发自动化的高级动作每次 0.10 美元；存量个人 agent 须在 2027-03-08 前完成注册。（A/B，Subscription Insider 转载 Salesforce 表格）
- 机制：把「授权」拆成三个可由平台执行的动作——登记（谁在行动）、批准（这一次行动是否被同意）、留证（同意的记录由平台而不是 agent 保存）。计价也以「动作」为单位，并对有副作用的动作定十倍价格。
- 缺口：AWS 与 Salesforce 的原页均未取得；Shopify 条目只覆盖经 Shopify Checkout 的订单。

**④ 账户行层：由银行执行限额（TrueLayer × Papa John's、Mastercard × Krungthai）**

- 事实：TrueLayer 称在 FCA 沙箱内完成首笔对具名英国零售商的 agentic Pay by Bank 支付——客户绑定时在银行侧设每商户、每周期限额，银行逐笔核对并拒绝超额，客户在银行 App 内批准，agent 看不到登录与密码。Mastercard 与泰国 Krungthai 银行把 agent 支付接到 PromptPay 的 Request to Pay：agent 传递付款请求，账户持有人在银行侧确认，资金不经过卡组织网络，商户沿用现有收款设置。（B，均为二手互证；Mastercard 新闻稿原稿未取得）
- 机制：限额和确认都放在账户行，agent 只能发起请求。与「卡令牌 + 每笔生物识别批准」的钱包路线互补。
- 中国侧对照：支付宝 11-27 发布车载助手 3.0，其中的 APASS 可信授权让智能体「不直接接触真实凭证」，按车主授权调用服务，授权可查看、调整、撤销，敏感操作仍须本人确认。（B，厂商口径）

### 2.3 跨行业的「四件套」：登记、策略、留证、即时撤销

把上述对象并排，会出现同一组构件：

| 构件 | 银行条款 | 工业运行时 | 企业软件 / 支付平台 | 账户行 / 钱包 |
|---|---|---|---|---|
| 登记 | Wells Fargo 15(g)：可要求客户登记 agent | OpenShell 为每个 agent 建隔离环境 | Salesforce：所有 agent 必须注册并表明身份；ServiceNow AI Passport | Agent Pay 的身份层（厂商口径） |
| 策略（允许做什么、上限多少） | 银行可限制 agent 的某些行动 | deny-by-default，只放行已批准任务所需访问 | AWS：商户设消费上限；每笔须批准物品与总额 | 银行侧限额、逐笔核对、超额即拒 |
| 留证 | 15(f)：撤销须保留证据 | 越权尝试被阻断并记录 | AWS 签名批准记录；Shopify 拒付证据包；AgentCore 可观测性 | 银行 App 内的批准记录 |
| 即时撤销 | 更改、收回接口，终止访问 | CrowdStrike：在运行时直接终止 agent | AI Passport 可立即禁用 | 授权可随时撤销 |

![闸门装在 agent 外面：条款层、运行时层、平台层、账户行层四层围住只负责提出动作的 agent，共同构件是登记、策略、留证、即时撤销](assets/images/posts/2026-12-04-ai-industry-weekly-fig2.png)

*图 2｜闸门装在 agent 外面：本周出现的四层（示意图，非数据，依据 §2.2 各案例原文描述绘制）。

### 2.4 反例：闸门缺位时会发生什么

Google 是本周最清楚的反例。12-03 纽约市教育官员表示，已在学生学校设备上屏蔽 Google 搜索里的 Gemini、AI Mode 与 AI Overviews，但「是在没有公司许可的情况下悄悄做的」，拒绝披露具体方法；市长顾问称「并不是 Google 过来说：这是控制开关」。Google 发言人的说法是，学校若要使用搜索与 Gemini 工具就必须启用这些服务，「没有只使用搜索而不使用 AI 的选项」。（A，Chalkbeat 原文，主控核对）洛杉矶联合学区用第三方过滤工具关闭 AI Overviews，麦迪逊学区用 Securly 在网络层屏蔽，芝加哥在学生账号层屏蔽，费尔法克斯据报自研插件。拦截并不彻底：纽约市官员承认，学生在个人设备上用学生账号仍可能访问。

含义有两层。其一，**平台不提供闸门时，用户只能把闸门建在外围，成本和漏洞都由用户承担**。其二，争议随之升级——12-01 八州家长在德州联邦法院对 Google 提起集体诉讼，40 名众议员同日致函司法部与联邦贸易委员会。

### 2.5 代价、反证与未答

1. **条款与法律尚未对齐。** Wells Fargo 的条款把监控与后果都交给客户；法律分析指出 Regulation E 下银行仍须举证授权。两者冲突要等诉讼解决。
2. **拦住越权不等于做对。** OpenShell、AgentCore 管的是「允许做什么」，Rockwell 对生成代码的正确性、验证与回滚没有任何披露；Synopsys 的评估闭环是目前唯一给出数字的验证锚点。
3. **闸门会误拦。** OpenAI 自述部分站点会无意阻断 ChatGPT Wallet 的购买、风控可能误判合法的 agent 订单；YouTube 11-27 恢复了一位用 AI 重建声音的渐冻症创作者的变现资格。（B）
4. **平台锁定。** AWS 的策略与可观测性、ServiceNow 的控制塔都把治理能力留在自家平台内。
5. **规模仍是反证。** Accertify 称 agent 结账占黑五全部购买远低于 1%；责任架构先于规模落地。
6. **原文缺口。** Citi、Chase 条款页，AWS AgentCore payments 原页，CrowdStrike 新闻稿原页，Mastercard × Krungthai 新闻稿原稿本期均未取得，已列入「需 Bot 补证」。

---

## §3 分行业发现

### 3.1 工业制造（A1 现场 + A2 工程基座）：闸门进了运行时，人形的闸门在集成商手里

TOP2 已展开的 Rockwell × NVIDIA 离线演示这里不再重复。工业侧本周的其余变化可以归成三条判断。

**判断一：工程软件的 agent 接口本周由 MCP 与 OpenShell 两个 IT 标准主导，工业标准组织没有动作。**

- PTC 12-01 在 PTC NEXT 上发布 10 多个新的 AI agents 与 MCP tools，并推出对产品数据进行推理的 AI 平台 Orion。Windchill 2027 支持 MCP Server；Codebeamer AI MCP Server（预览）只给 agent「只读」访问。（A）
- Emerson 12-01 为 AspenTech AVA 增加 agentic 编排：AVA with Aspen HYSYS 与 Aspen Unified PIMS 让 agent 调用既有工程模型求解，再解释结果、提议下一步；验证口径是「结果可被用户在原应用中评估」。（A）
- SimScale 11-30 披露采用规模：自 8 月起其社区 90 万多名工程师可使用 Engineering AI agent，迄今约 2 万次 agent 运行仿真，平台上约 10% 的 CAD 操作为 agentic；agent 可在 PTC Onshape 内运行。原稿的表述是「只有当每个提议都以 agent 移动的速度对照物理检查时，这才行得通」。（B，厂商口径）
- 对照：四家工程软件厂商没有一家披露 agent 的计价；PTC 没有说明 Onshape Agents 修改设计后如何复核。
- 标准层：OPC Foundation、PLCopen、IEC 本周没有新的 agent 接口规范。PLCopen 官网头条为 Motion Control Part 4 v2.0，页面无发布日期，无法判断是否落在窗内。

**判断二：中国把「工业智能体」做成可计数的供给目标，交付形态指向驻场工程师加可复用组件。**

- 12-02 工信部办公厅发布《关于开展「智赋万企」人工智能赋能中小企业全国行活动的通知》。据两家媒体转述，到 2028 年底的目标包括：举办不少于 1000 场对接活动，累计服务不少于 2 万家中小企业，开发不少于 1000 个工业智能体，建设一批细分行业高质量数据集，推广不少于 1000 个典型应用场景；通知鼓励探索「前线部署工程师等驻企服务模式」，把「部署验证」写进服务流程。（B，官网原文未取得）
- 格创东智 12-01 的厂商稿给出同一种交付口径：把数据模型、业务规则、场景模板与「工业 Skills」沉淀为可复用组件，经 FDE（前线部署工程）工程化交付适配不同工厂。同一篇稿引 IDC 数据称，2025 年中国制造 AI 大数据解决方案市场规模 30.8 亿元，格创东智以 6.0% 份额位列前三。（B）
- 中控技术董事长崔山 12-02 称，工业 AI「不能光给建议」，要有「感知—分析—决策—执行」闭环的执行能力；具体执行与回滚机制未披露。（B）
- 工信部 2026 年度卓越级智能工厂名单进入媒体集中报道期，多家媒体称全国共 253 家工厂入选、最新一批要求 AI 应用场景占比不少于 30%。（B/C，官网原文未取得）上期记录的「34 家」「领航级」称谓在本期可读来源中均未出现，本报告不再沿用该数字，待官网核对。
- 华大九天 12-01 称与一家国产大模型企业合作打造 EDA Agent，伙伴名称与接口机制未披露。（C）

**判断三：人形机器人进厂的节奏由集成商和业主决定，产线主力仍是边缘侧的非人形自动化。**

- 本周四条具名的人形落地都由第三方承担集成：系统集成商 PIA Automation 把 AGIBOT 的 I-Bot 2.0 放进 Siemens Amberg 工厂的继电器线做上料试点，分配六分钟完成一个循环，PIA 称「过程稳定性与可用性优先于更短节拍」，现阶段仍需大量单独编程，目标 2027 年上半年部署就绪（11-30，A）；集成商 Asylon 获美国空军 18 个月、数百万美元的合同，把 Agility 的 Digit 与无人机、四足组成单人指挥的检查队（12-03，A/B）；宇树与中石油昆仑制造等注册「中石油（雄安）具身智能科技」，昆仑方合计持股 60%、宇树持股 20%，面向油气高危场景（11-30 注册，A）；新时达经卡奥斯平台进入海尔工厂做具身机器人实训（C）。
- 业主一侧的态度更保守。现代汽车 12-03 蔚山电动车厂竣工，总装线上用 12 台协作机器人完成车身与电池合体等工序，自动化单元发生故障时转入人工备份流程；同日郑义宣在记者会上表示「目前没有引进特定数量 Atlas 的计划」，副董事长张在勋称只有在工厂环境与安全得到充分评估后，人形机器人才可以进厂。（A/B）
- 非人形的改造给出可以算账的数字。Schneider 与 Nestlé 11-30 称，在瑞士 Nescafé Orbe 工厂试点，每台空调箱节能最高 50%、回收期不到两年，方案设计为扩展到 Nestlé 300 多家工厂；载体是与既有控制系统共存的软件定义自动化平台。（A/B，均为厂商口径）极智嘉 12-03 发布 Foresight 训练模块，做法是在训练期加入预测「3 秒后物体状态」的分支、训练完成后剪掉，部署时不增加算力；厂商称真实任务成功率从 42.50% 提升到 61.25%。（B，官方页未取得）
- 行业口径：一份产业创新报告称真正进入制造与仓储场景的人形机器人只有约 8%；GXO 11-27 宣布 2027 年在美国分阶段铺开自适应技术，内容是 AMR、机械臂与 AI 视觉，未提人形。（B/C）

**景气背景。** 美国 11 月 ISM 制造业 PMI 为 55.4%，连续第 11 个月扩张，受访者负面评论中 73% 提到价格波动（A）；德国机械制造 10 月订单同比 −1%，1–10 月累计 +5%，其中国内停滞、国外 +7%（A）。美国在建新厂，欧洲在改造存量，与本周落地案例的分布一致。

**静默与未取得。** Siemens 工程侧（TIA Portal、Eigen）窗内没有后续稿或 changelog，埃尔朗根拆包工位与 Autonomous Production Planner 无官方更新；上期结转的 Mercedes-Benz × Arena Physica 只有媒体复述。ABB、Universal Robots、FANUC、KUKA、安川、Amazon Robotics、CATL、BMW、Toyota、美的、Figure、卡奥斯、创新奇智、思谋、蘑菇物联窗内无新条目。徐工汉云本次未取得。

### 3.2 创意与内容（B）：成本、授权、分发三本账被分开算

本组 31 个覆盖行里有 24 个在窗内有动态，但 Netflix、芒果 TV、光线传媒、WPP、Warner Music 只读到标题。可以写进正文的变化归成三条判断。

**判断一：生成的成本从「制作费」里被单独拆出来。**

- Canva 一位机器学习工程师 11-30 在博客披露，每天为公共素材库审核数十万张图片、每张对照 30 多项标准；这一负载从按 token 调用外部前沿模型，改为按小时租用 GPU 并自托管微调后的开源小模型，成本下降约 85%。据 The Register 12-03 转述，该负载节省约 50 万美元，模型基于阿里 Qwen3.5-4B 微调。（B，原始博客未定位）
- 昆仑万维董事长方汉 12-01 称，AI 短剧单部成本已降到约 10 万元，同等情景的真人短剧成本近 200 万元，并预计 2027 年降到 5 万元以下。（B，高管口径）
- 字节 12-02 调整剪映系业务负责人：剪映、CapCut、即梦、醒图归到同一人之下，即梦的模型团队交由曾主导 Seedance 训练的负责人。媒体分析认为，这是把「会员制、边际成本近零的剪辑工具」与「每次生成都承担推理成本的产品」放到一本账里。（B，具名报道，非公司公告）
- 对照：上期写的是 Canva 向开发者按调用收费；本周这条是它自己的内部成本，方向相反。

**判断二：授权开始区分「制作复制品」和「使用复制品」，争议开始以日志为准。**

- 英国演员工会 Equity 与制片方协会 Pact 达成协议，会员投票 98% 赞成：扫描表演者前须提前 48 小时通知，数字复制品的制作与使用分别付费，禁止向第三方出售训练数据，使用期从 15 年缩短到 10 年，2027-01-01 起适用于预算内的制作。（B，工会口径）
- 纽约南区联邦法院 12-01 下令，Udio 须在 12-18 前向 Sony Music 交出用户提示与对应生成曲目的日志样本，抽样方案由双方联合聘请的中立统计学家设计。Sony 是三大唱片公司中唯一没有与 Udio 和解的一家。（A）
- PRS for Music 12-03 以第三方身份加入丹麦 Koda 在哥本哈根对 Suno 提起的诉讼。（B）德国政府在与欧委会版权咨询有关的提交文件中提议设立「生成即付费」的报酬权，在生成时点而不只是训练时点付费。（B/C）
- 平台侧：多家媒体 12-02 称 TIDAL 将删除的全 AI 曲目约 2,900 万首，高于 11-24 宣布的约 2,700 万首，清库预计 2027 年初完成；美国音乐家联合会 12-02 公开声援。删除日 12-09 在本期窗口之外，执行结果留待下期核对。（B）
- 图库：一位创作者 12-02 贴出的 Shutterstock 邮件显示，2027-01-01 起贡献者版税从 6 档改为 2 档，图片最高版税从 40% 降到 25%，官方理由是生成式 AI 让过去的图片买家可以自己生成图片。（C，官方公告未取得）
- 破产拍卖：Character.AI 的 Section 363 拍卖 12-02 落槌，Disney 以 2,000 万美元取得部分知识产权与部分法律请求的永久、非独占许可；债权人委员会 12-02 以价格「严重不足」为由提出异议。（A）

**判断三：降本不等于创收，平台的闸门决定谁能分发。**

- 国内首部拿到公映许可证的 AI 全流程院线长片、博纳影业出品的《三星堆：未来往事》，截至 10-26 累计票房 122.9 万元，制片人此前称制作成本超过千万元；虎嗅 12-01 的复盘据灯塔数据称预测总票房 216.9 万元。（B，事件在窗外，本周为复盘）
- 阅文上半年短剧及 AI 漫剧收入同比增长 230%，总额约 4.3 亿元，上千部网文被改编为 AI 漫剧。（B，12-03 媒体分析引半年报数字）
- 网传红果短剧被监管部门约谈整改，12-01 至 12-07 每日新剧审核配额降到 500 部，涉及未经授权 AI 换脸、克隆声纹等内容。（C，未获官方确认，36 氪原文被反爬拦截）
- 欧盟委员会 12-03 对 Meta 作出 DSA 初步认定：其应用上存在数百万条欺骗性广告，大量使用 AI 生成内容，平台在评估问题规模、检测虚假账户和举报工具三方面存在失败。（A，监管机构初步认定，经多家媒体转述）
- 与主线呼应的两条：Emergent 与 Google 12-03 推出面向小企业的广告 agent，广告方案须经业主批准后才执行（A，新闻稿）；YouTube 11-27 恢复了一位用 AI 重建声音的渐冻症创作者的变现资格，此前其频道被自动审核暂停。（B）

**静默与未取得。** UMG、Deezer、Publicis、Getty Images、JioStar、美图窗内无新条目；EloElo 本次未取得。

### 3.3 商业与公共服务（C）：责任有了三层落点，成交有了第一组占比

TOP1 与 TOP3 已展开的银行条款和国会听证这里不再重复。本组其余变化归成四条判断。

**判断一：账户行开始自己执行限额。** TrueLayer 与 Papa John's、Mastercard 与 Krungthai 银行两条试点都把确认和限额放在银行侧，详见 §2.2 ④。它们与「卡令牌加每笔生物识别批准」的钱包路线并行：美国运通 12-03 把 ChatGPT Wallet 的支持扩展到符合条件的美国个人卡与小企业卡，此前该集成随 ChatGPT Pro 于 11-13 上线（背景，非本周）。（B）

**判断二：企业软件开始给 agent 的「动作」定价，并要求先登记。** Salesforce 12-02 公布的外部 agent 定价见 §2.2 ③；同日推出 Agent Identity，让 agent 在员工权限边界内行动，但其动作可与员工的动作区分并独立审计，12-08 起正式可用。（B）阿里云 12-02 升级 AgentCore，增加跨 agent、跨会话的任务追踪与 token 消耗分析，并推出企业上下文数据湖 Context Lake；据阿里云披露，孩子王基于 Context Lake 运行 300 多个业务 agent、覆盖 400 多个场景。（B）

**判断三：平台把「商户保留责任、平台保存批准」做成中间件。** AWS 11-29 的 AgentCore payments 与 LoanPro 的催收场景落地见 §2.2 ③；AWS Marketplace 同时允许 agent 用 x402 协议采购，费用计入客户现有的账单与预算。（B）ServiceNow 的 Control Tower 与 AI Passport 见 §2.2 ②。南京 12-01 公布首批政务智能体成果并发布第二批「AI+政务」应用场景需求榜单。（B）

**判断四：黑五数据把「被 AI 影响」和「被 agent 成交」拆开。** 除 TOP3 所列数字外：Accertify 称 Meta 的 Muse 约占其检出的 agent 订单的 70%，agent 订单客单价为 209 美元；Stripe 方面称经 Stripe 与 Link 的 agent 交易量比此前纪录高 36%，未公布绝对金额与占比；Adyen 称平台黑五至网络星期一的 agent 交易「不到 0.5%」，并认为相当多零售商尚未建好接受或规模化 agent 交易的结构；Salesforce 称感恩节 30% 的电商流量来自 bot 与爬虫。（B，均为厂商口径）沃尔玛继续以 Agent Profile 的方式接入外部 agent，封禁不遵守协议的 agent；亚马逊封禁了包括 Meta Muse 在内的多家 agent。（B/C）

**公共部门。** 阿联酋 11-27 公布联邦 agent 平台 FedAI 的 17 家初始伙伴与 9 家培训伙伴，National AI Gateway 作为查询批准供应商的单一入口；WAM 原稿未取得。（B）欧盟 AI Act 窗内动态见 §3.4。

**静默与未取得。** Visa、Checkout.com、SAP、新加坡 IMDA 与 MAS、微软、Sierra、京东、美团窗内无新条目；美国 GSA 与联邦 AI 采购连续多期未取得一手入口。Citi、Chase 条款页，Walmart 与 PayPal 条款页，工信部智能体终端进网通知原文本期仍未取得。

### 3.4 教育科研与政策（D）：平台不给开关，学区把问题上交法院，中央定「稳慎」

**判断一：美国学区与 Google 的争议从抗议升级为诉讼，学区自己加的闸门并不彻底。**

- 12-01，八个州的家长在德州 Marshall 的联邦法院对 Google 提起集体诉讼，不要求金钱赔偿，请求法院下令从教育产品中移除 Gemini，或允许学校和家长控制学生是否接触 AI。Google 称正在审阅诉状，并表示已给学校和教育者控制权。（A，诉状原文未取得）
- 学区侧的拦截方式有四类：洛杉矶联合学区用第三方过滤工具关闭 AI Overviews；麦迪逊学区用 Securly 在网络层屏蔽；芝加哥在学生账号层屏蔽；纽约市拒绝披露做法。纽约市同时在考虑替代搜索引擎，但官员承认学校重度依赖 Google Classroom，转换会很困难；纽约市召集约 70 人小组制定下一学年的技术政策。（A）
- 表决时间表后移：马里兰州 Anne Arundel 县教育委员会 12-02 一致决定推迟对拟议 AI 政策的表决，最早可在 2027-01-13 的会议上表决；芝加哥董事会的三年禁令表决日期本期仍未确认。（A/B）
- 联邦层面做减法：教育部 12-03 一次性撤销 118 份非约束性指导文件，其中包括 2024 年关于 AI 偏见与民权的指导；教育部称撤销不改变任何法定或监管要求。（A）

**判断二：采购开始把付款挂钩结果。** 哈佛大学 Strategic Data Project 与 Center for Outcomes Based Contracting 12-03 启动计划，选 6 个学区在 30 个月内用结果导向合同采购 AI 教育工具，合同至少 40% 的金额直接挂钩学生学习结果，由盖茨基金会资助，学区自行支付供应商合同费用。（A/B，付费新闻稿）与之配套的研究证据来自剑桥大学出版社与考评部：在一项 24 名学生、48 次辅导的研究里，AI 导师的数学回答准确率为 93%，但反馈准确率为 88%，有时会在学生答错时表扬。（A/B，原始论文未取得）

**判断三：中国以中央文件定节奏、以部级框架定评价。** 见 TOP5。两份文件的共同点是：国家教育大数据中心与国家中小学智慧教育平台集中承载，AI 素养纳入教育质量评估体系和学生综合素质评价体系，同时明确「切忌将学段要求演变为新的应试指标」。地方落地包括北京东城区 11-30 发布区级人工智能教育发展指南、以「校企共建实验室 + 揭榜挂帅项目」为采购形态。（A/B）两份文件的 gov.cn 与 moe.gov.cn 原页本期均未取得，读到的是转载全文。

**判断四：执行层的成本开始显现。** 韩国教育部数据显示，本届高考共查处 474 件作弊，比上一年增加 195 件，其中智能设备相关从 31 件增至 112 件；教育部称需要约 400 亿韩元追加预算配置探测设备。全教组 12-01 要求中止把校内考试监考提升到高考水平的指引，称部分学校须重印试卷或调整考试日程；金属探测器出现部分断货。（A/B，均经媒体转述，教育部原稿未取得）

**判断五：欧盟以硬法落地，美国以下放收尾。** 欧盟 AI Act 对生成非自愿亲密影像的应用的禁令本周开始适用，委员会同日依 DSA 向 Google Play、Apple App Store、Google Search、Meta 发出信息请求，并就禁令适用草案公开征求意见至 2027-01-08；禁令适用日在两家媒体中分别写作 12-01 与 12-02，以委员会原文为准，原稿未取得。（A/B，转述）

**资金。** 美国 Lilly Endowment 的「人工智能与高等教育」计划共 35 笔实施拨款、合计 2.9171 亿美元，单笔 250 万至 2,500 万美元；本周普渡大学（2,500 万美元）、印第安纳大学（2,500 万美元）等校陆续刊发。（A/B，授予公布于上期窗口）斯坦福大学 12-03 宣布 1,000 万美元校内课程重构拨款。（A）

**静默与未取得。** 欧盟 DFA 无新条款文件；上海市教委、湖南方案后续、新加坡 IMDA、日本、UAE（教育）、NIST、ISO/IEC、OECD、Austin ISD、Sarasota 窗内无新条目；海外教育科技厂商无产品级发布；中国教育 AI 厂商仅网易有道有一条年度词汇的营销数据。费尔法克斯学区的自研插件、芝加哥董事会表决日期只有二手转述。

---

## §4 五要素对比表（母稿必出）

| 行业/场景 | 主体 | 怎么搭(摘要) | 交付对象 | 代价/坑(已披露) | 证据级 |
|---|---|---|---|---|---|
| 银行 / 客户协议 | Wells Fargo | 客户授权的 agent 视同本人、无需进一步验证；银行保留登记、限制、封禁与收回接口权 | 客户协议条款（11-24 生效） | 监控与后果归客户；与 Reg E 的冲突未决 | A（原文） |
| 银行 / 监管口径 | FIS、Lead Bank、Adyen（国会听证） | 分别主张按支付轨道规则、按出错环节加银行执行上限、按跨平台信号共享分配责任 | 听证立场 | 无法案文本 | B |
| 支付 / 账户直付 | TrueLayer × Papa John's；Mastercard × Krungthai | 银行侧设限额、逐笔核对、持有人确认；资金不走卡组织网络 | 试点 | 未对公众开放；原稿未取得 | B |
| 支付 / 钱包 | 美国运通 × ChatGPT Wallet | 每笔购买需 Face ID 或指纹批准；令牌化凭证替代卡号 | 持卡人可用的钱包集成 | 站点可能无意阻断；风控可能误判 | B |
| 支付 / 平台编排 | AWS AgentCore payments（Stripe、PayPal、Amazon Pay） | 每笔扣款须买家批准物品与总额，批准由平台签名保存，卡信息不经过 agent | 面向商户的支付编排中间件 | 仅美元与欧元、5 个区域；平台锁定 | B |
| 支付 / 催收 | LoanPro | 贷款方规则放在模型碰不到的地方；每笔付款由借款人批准并签名 | 行业 agent 应用 | 仅演示 | B |
| 电商 / 拒付 | Shopify | Agentic 订单的拒付抗辩自动附上 Shopify 提供的结账信息 | Shopify Checkout 的商户 | 只覆盖 Shopify Checkout 订单 | A（条目）/ B（细节） |
| 企业软件 / 计量 | Salesforce | 所有 agent 须注册并表明身份；按动作计费，标准 0.01 美元、高级 0.10 美元 | 按席位含月度动作额度 | 触发自动化的动作成本为 10 倍；存量 agent 2027-03-08 前须注册 | A/B |
| 企业软件 / 治理 | ServiceNow × Amazon Bedrock AgentCore | 控制塔定义策略，AI Passport 携带限额并在访问工具前签到，可即时禁用 | 控制面加运行面 | 能力仍在预览 | A |
| 汽车 / 座舱支付 | 支付宝（蚂蚁） | APASS 让 agent 不接触真实凭证，授权可查看、调整、撤销，敏感操作本人确认 | 车载助手 3.0 | 交易量与授权粒度未披露 | B |
| 工业 / 离线工程 agent | Rockwell × NVIDIA | Conductor 承载 agent，微调 Nemotron 在边缘 GPU 工控机上运行，OpenShell 在 agent 之外强制访问控制 | 边缘侧集成（演示） | 生成代码的验证与回滚未披露；无价格与发布日期 | A |
| 工业 / EDA agent | Synopsys × NVIDIA | Nemotron 后训练配验证引擎，Eval Author 发现测试缺口，OpenShell 提供运行时隔离 | Autopilot 平台 | 性能数字为厂商基准 | A/B |
| 工业 / PLM 接口 | PTC | Orion 作为共享 AI 层；Windchill、Codebeamer、Arena、Onshape 提供 MCP Server，Codebeamer 只读 | 产品大版本（2027） | 无计价；设计修改的复核方式未披露 | A |
| 工业 / 流程模拟 | Emerson（AspenTech） | AVA 编排任务，调用 HYSYS、PIMS 既有模型求解，结果由用户在原应用中评估 | 平台能力更新 | 无量化效果 | A |
| 工业 / CAE | SimScale | Nemotron 理解意图并编排，PhysicsNeMo 代理模型秒级做物理一致性检查 | 云平台 agent | 数字均为厂商口径；工程师签字仍是人工 | A/B |
| 工业 / 人形上料 | PIA Automation × AGIBOT × Siemens | 集成商负责视觉数据集与编程；3D 相机、LiDAR 与力传感器 | 一个上料工位的试点 | 六分钟一个循环；仍需大量单独编程 | A/B |
| 工业 / 存量节能 | Schneider × Nestlé | 软件定义自动化平台与既有控制系统共存，跨多家空调箱厂商 | 以一台空调箱为单位、按厂复制 | 单一试点；数字为厂商口径 | A/B |
| 工业 / 中小企业政策 | 工信部（「智赋万企」通知） | 对接活动配对供需；鼓励前线部署工程师驻企，部署验证写入流程 | 政策目标（到 2028 年底） | 官网原文未取得；无预算与验证标准 | A（存在）/ B（条款） |
| 教育 / 搜索入口 | 美国学区 × Google | Google 不提供「只用搜索不用 AI」的开关；学区靠第三方过滤、自研插件、账号策略屏蔽 | 学区设备与账号策略 | 拦截不彻底；替代搜索难以切换 | A |
| 教育 / 采购 | Harvard SDP × Center for OBC | 合同至少 40% 的金额挂钩学生学习结果，研究方做独立评估 | 6 个学区的 30 个月计划 | 学区自付合同费用 | A/B |
| 教育 / 顶层文件 | 中办、国办；教育部 | 中央定「稳慎」节奏，国家和省级平台集中承载；素养纳入评价体系并建常态化监测 | 政策文件 | 原页未取得；无预算数字 | A（转载全文） |
| 创意 / 表演者授权 | Equity × Pact | 扫描前 48 小时通知，复制品的制作与使用分别付费，禁售训练数据 | 全行业协议（2027-01-01 起适用） | 条款全文在会员区 | B |
| 创意 / 音乐诉讼 | Sony Music × Udio | 法院采纳中立统计学家的抽样方案，用提示与输出日志样本判断是否复现 | 12-18 前交付的日志样本 | 已延期十次 | A |

---

## §5 综合层：四条跨行业判断

1. **闸门的位置从 agent 内部移到了外部，并在四个行业同时出现。** 银行条款（Wells Fargo 15(g)）、工业运行时（OpenShell）、企业软件与支付平台（AWS、Salesforce、ServiceNow）、账户行（TrueLayer、Krungthai）互不相关，却在本周各自给出「登记—策略—留证—撤销」的构件。对解决方案负责人的含义是：方案架构图里需要单独画出 agent 之外的治理层，而不是把它写在模型的提示词里。
2. **计价单位继续下沉，并开始对「副作用」定价。** 上期是订阅叠加许可、每台机器人一个许可、按 API 调用；本期 Salesforce 按「动作」计价，且触发自动化的动作是普通动作的 10 倍。与之并行的是内部成本口径的拆分（Canva 把审核负载从按 token 改为按 GPU 小时）。同一项 AI 能力，对外按动作卖、对内按算力买，两头都在离开「席位」。
3. **「被 AI 影响」与「被 agent 成交」被正式拆成两个指标，差距是两个数量级。** Salesforce 称 23% 的假日订单受 AI 影响，Accertify 与 Adyen 分别测得 agent 结账占比远低于 1% 与不到 0.5%。NIQ × Similarweb 开始把这条链路做成产品。上期只有 Bain 的一份流量口径，本期有三家独立样本与一个商业化产品。
4. **不给开关的一方，会把争议推向法院和监管。** Google 在管理控制台里不提供「只用搜索」的选项，结果是学区自行加闸、八州家长起诉、40 名众议员致函、工会集会；与之相对，给了开关或登记入口的一方（Wells Fargo 的登记权、Salesforce 的注册）把冲突留在了合同和平台内。这是本周对平台设计最有借鉴价值的一组对照。

---

## §6 证据等级说明与分布

- 分级口径见 weekly-research-evidence §2：A 为可核原始事实，B 为具名披露或二手互证，C 为仅标题或单一二手来源，D 为欠证（不采用）。
- TOP5 的等级：第 1 条 A（条款原文，主控核对）；第 2 条 A（Rockwell 与 NVIDIA 官方稿，主控核对）；第 3 条 A（Accertify、NIQ 新闻稿）与 B（各厂商数字）；第 4 条 A（Chalkbeat 原文、Harvard 新闻稿，主控核对）；第 5 条 A（转载全文，原页未取得）。
- 厂商口径的数字均已在正文紧邻处写明来源方，包括：Rockwell 与 NVIDIA 的 11 倍、25%、60%，Schneider 与 Nestlé 的 50% 与不到两年，极智嘉的 42.50% 到 61.25%，Canva 的 85%，Salesforce 的 23%，以及各家的黑五占比。
- 本期由主控亲自打开原文核对的主张：Wells Fargo 第 15 条、Rockwell 新闻稿、NVIDIA 两篇新闻稿、Accertify 新闻稿、NIQ 新闻稿、Chalkbeat 纽约报道、Harvard 新闻稿、中办国办《意见》转载全文、教育部素养框架转载全文、Shopify changelog 列表条目、LoanPro 新闻稿、Salesforce 定价表转载、CrowdStrike 的 Cyber Daily 转述。

---

## §7 本周 vs 上周

| 主线 | 上周（11-20~11-26） | 本周（11-27~12-03） | 走向 |
|---|---|---|---|
| 交付与治理 | AI 切到工位与许可；Eigen 的验证答了三条、回滚未答 | 闸门移到 agent 之外的运行时（OpenShell）；PLC 代码生成的验证与回滚仍未披露 | 从「切单元」到「单元外面加闸」 |
| 计价方式 | 独立订阅叠加许可、按 API 调用 | 按动作计价并对有副作用的动作定十倍价；内部成本从按 token 改为按算力 | 从「调用」到「动作与副作用」 |
| 责任归属 | 大行把 agent 误操作写成客户自担（二手摘录） | 条款原文到手，新增登记与封禁权；国会听证给出三种责任口径 | 从「谁承担」到「谁举证、谁拦」 |
| Agent 商务 | 零售商自建网关、支付机构发虚拟卡 | AWS、Shopify 把批准记录与拒付证据做成平台功能；账户行自己执行限额 | 从「谁发凭证」到「谁保存批准」 |
| 成交规模 | Bain：agent 成交不足 1% 流量 | Accertify：远低于 1% 的购买；Adyen：不到 0.5%；NIQ 把链路做成测量产品 | 延续，并有了多家样本 |
| 教育入口 | 学区威胁弃用、员工请愿、学区自研拦截 | 八州家长起诉、纽约承认绕过屏蔽、合同 40% 挂钩结果 | 从「要求拆」到「上法院、改合同」 |
| 中国政策节奏 | 工信部智能体进网（媒体转述）、湖南五年方案 | 中办国办定「稳慎」；教育部素养框架纳入评价；工信部定 1000 个工业智能体目标 | 从「地方方案」到「中央与部委文件」 |
| 人形机器人 | 展会演示为主，排期变实 | 四条落地均由集成商承担；现代称暂无 Atlas 引进数量计划 | 延续降温，集成商成为闸门 |
| 创意授权 | 按「是否 100% AI」删除、过滤、同意池 | 日志样本成为诉讼证据；复制品的制作与使用分开付费 | 从「分类处置」到「按证据与用途计价」 |
| 工程标准 | AutomationML 并入 OPC Foundation | 标准组织无新动作；MCP 与 OpenShell 主导工程软件的 agent 接口 | 从「工业标准」到「IT 标准」 |

收束：上周卖方在定义「一个单元卖多少钱、出了事算谁」；这一周各方在回答「谁在这个单元旁边按批准、谁拦住越界、事后拿什么作证」。**单元定了，闸门就跟着建在单元外面。** 仍未回答的是闸门之内的事：生成的代码对不对、内容是不是复现、学生有没有真的学到东西。

---

## §8 来源清单（仅列母稿直接引用）

**工业制造**
- Rockwell Automation × NVIDIA（PR Newswire）｜2026-12-03｜https://www.prnewswire.com/news-releases/rockwell-automation-demonstrates-secure-fully-offline-agentic-ai-for-industrial-automation-with-nvidia-302957286.html
- NVIDIA Newsroom（OpenShell 交 CNCF）｜2026-12-01｜https://nvidianews.nvidia.com/news/nvidia-and-us-technology-leaders-make-agents-faster-and-safer
- NVIDIA Newsroom（Nemotron 与工业伙伴）｜2026-12-01｜https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries
- Synopsys × NVIDIA 一周年（PR Newswire 经 Yahoo Finance 转载）｜2026-12-01｜https://finance.yahoo.com/technology/ai/articles/synopsys-showcases-engineering-design-achievements-100000856.html
- PTC NEXT（PR Newswire 经 Yahoo Finance 转载）｜2026-12-01｜https://finance.yahoo.com/technology/ai/articles/ptc-delivers-wave-products-ai-160000065.html
- Emerson AspenTech AVA（PR Newswire）｜2026-12-01｜https://www.prnewswire.com/news-releases/emerson-advances-industrial-ai-platform-with-new-agentic-capabilities-302952965.html
- SimScale（Engineering.com）｜2026-11-30｜https://www.engineering.com/simscale-advances-agentic-engineering-with-nvidia-technology/
- Siemens Press 列表页｜2026-12-04 抓取｜https://press.siemens.com/global/en/press
- Siemens × NVIDIA × STULZ 蓝图（Siemens Press）｜2026-12-01｜https://press.siemens.com/global/en/pressrelease/siemens-nvidia-stulz-develop-holistic-100mw-blueprint-scale-ai-data-centers
- PIA Automation × Siemens（GlobeNewswire 经 Markets Insider 转载）｜2026-11-30｜https://markets.businessinsider.com/news/stocks/pia-automation-tests-ai-powered-humanoid-robotics-in-real-world-manufacturing-with-siemens-1036808628
- Asylon × 美国空军（The Robot Report）｜2026-12-03｜https://www.therobotreport.com/u-s-air-force-to-test-agilitys-digit-humanoid-in-aircraft-inspections/
- 现代蔚山工厂（Herald Business）｜2026-12-03｜https://biz.heraldcorp.com/article/10958368
- 宇树 × 中石油昆仑制造（新京报贝壳财经经新浪财经转载）｜2026-12-03｜https://finance.sina.com.cn/jjxw/2026-12-03/doc-inkavuna6321415.shtml
- Schneider × Nestlé（GlobeNewswire 经 Markets Insider 转载）｜2026-11-30｜https://markets.businessinsider.com/news/stocks/schneider-electric-and-nestl-collaborate-to-cut-factory-climate-control-energy-use-1036807787
- 格创东智（中国工控网）｜2026-12-01｜https://www.gongkong.com/news/202612/455278.html
- 工信部「智赋万企」（腾讯网转载）｜2026-12-02｜https://news.qq.com/rain/a/20261202A0DHQH00
- VDMA 10 月订单（Dow Jones 经 FinanzNachrichten 转载）｜2026-12-03｜https://www.finanznachrichten.de/nachrichten-2026-12/70293008-vdma-auftragseingang-sinkt-im-oktober-leicht-015.htm
- CrowdStrike × NVIDIA（Cyber Daily）｜2026-12-02｜https://www.cyberdaily.au/security/14524-crowdstrike-and-nvidia-bring-ai-kill-switch-to-autonomous-agent-runtime
- ServiceNow × AWS（Business Wire 经 Yahoo Finance 转载）｜2026-12-01｜https://finance.yahoo.com/technology/ai/articles/servicenow-brings-real-time-governance-163000141.html

**创意与内容**
- Canva 推理成本（The Register）｜2026-12-03｜https://www.theregister.com/ai-and-ml/2026/12/03/canva-shrinks-some-ai-costs-by-85-percent-by-renting-gpus-by-the-hour-instead-of-paying-for-tokens/5314144
- 字节剪映系调整（腾讯网/钛媒体）｜2026-12-03｜https://news.qq.com/rain/a/20261203A0ABIN00
- Udio 日志样本命令（Music Business Worldwide）｜2026-12-01｜https://www.musicbusinessworldwide.com/udio-ordered-to-hand-sony-music-a-sample-of-its-prompt-and-output-logs-by-december-18/
- PRS for Music 加入 Koda 诉 Suno（Digital Music News）｜2026-12-03｜https://www.digitalmusicnews.com/2026/12/03/prs-for-music-koda-suno-suit/
- 德国「生成即付费」提案（Music Business Worldwide）｜2026-12-01｜https://www.musicbusinessworldwide.com/germany-calls-on-eu-to-make-ai-companies-like-suno-pay-rightsholders-for-ai-generated-music-report/
- Equity × Pact 协议（Voiceover Herald）｜2026-12-02｜https://www.voiceoverherald.com/equity-pact-deal-accepted-98-percent-ai-protections-voiceover/
- TIDAL 清库规模更新（Yahoo/Gadget Review）｜2026-12-02｜https://www.yahoo.com/entertainment/music/articles/tidal-moves-purge-29-million-180821064.html
- Character.AI 拍卖（Yahoo Finance）｜2026-12-02｜https://finance.yahoo.com/technology/ai/articles/disney-nets-character-ai-license-025428764.html
- 博纳 AI 长片复盘（虎嗅）｜2026-12-01｜https://www.huxiu.com/article/4909830.html
- AI 短剧审核收紧（中华网）｜2026-12-03｜https://news.china.com/socialgd/10000169/20261203/49931744_all.html
- 欧委会对 Meta 的 DSA 初步认定（Crypto Briefing）｜2026-12-03｜https://cryptobriefing.com/eu-commission-meta-ai-scam-ads/
- Emergent × Google（Business Wire 经 Yahoo Finance 转载）｜2026-12-03｜https://finance.yahoo.com/small-business/articles/emergent-google-bring-ai-run-080000344.html
- YouTube 恢复创作者变现（Dexerto）｜2026-11-28｜https://www.dexerto.com/youtube/youtube-apologizes-and-restores-monetization-to-neuralink-als-patient-who-speaks-with-ai-voice-3431900/

**商业与公共服务**
- Wells Fargo Online Access Agreement｜Version Effective 2026-11-24｜https://www.wellsfargo.com/online-banking/online-access-agreement/
- Dickinson Wright 法律分析（JD Supra）｜2026-12-03｜https://www.jdsupra.com/legalnews/when-your-ai-agent-pays-the-roofer-3039322/
- 国会听证（PYMNTS）｜2026-12-02｜https://www.pymnts.com/legal/2026/fis-and-adyen-press-congress-on-ai-liability-and-scam-warnings/
- Accertify 黑五数据（Business Wire 经 Yahoo Finance 转载）｜2026-11-28｜https://finance.yahoo.com/media-advertising/articles/accertify-black-friday-data-shows-201800520.html
- NIQ × Similarweb（Business Wire 经 Yahoo Finance 转载）｜2026-12-03｜https://finance.yahoo.com/technology/ai/articles/niq-similarweb-launch-agentic-commerce-110000789.html
- Adyen 黑五数据（PR Newswire 经 Yahoo Finance 转载）｜2026-12-01｜https://finance.yahoo.com/markets/articles/adyen-processes-record-49-billion-174000943.html
- CNBC 黑五 agent 销售汇总｜2026-12-03｜https://www.cnbc.com/2026/12/03/black-friday-ai-agent-sales.html
- Salesforce 感恩节数据（MediaPost 经 Yahoo Finance 转载）｜2026-11-27｜https://finance.yahoo.com/media-advertising/articles/consumers-spent-43-more-per-182214357.html
- AWS AgentCore payments（PYMNTS）｜2026-12-01｜https://www.pymnts.com/commerce/ecommerce/2026/aws-connects-merchants-to-stripe-and-paypal-for-ai-agent-checkouts/
- LoanPro（TMCnet）｜2026-12-01｜https://www.tmcnet.com/usubmit/2026/12/01/10489419.htm
- Shopify changelog｜2026-12-04 抓取｜https://changelog.shopify.com/
- Shopify 拒付证据（PYMNTS）｜2026-11-27｜https://www.pymnts.com/commerce/ecommerce/2026/shopify-gives-merchants-proof-to-fight-agentic-order-chargebacks/
- Salesforce 外部 agent 定价（Subscription Insider）｜2026-12-03｜https://www.subscriptioninsider.com/blog/salesforce-sets-new-pricing-rules-for-outside-ai-agents
- Mastercard × Krungthai（The Paypers）｜2026-12-02｜https://thepaypers.com/payments/news/mastercard-and-krungthai-bank-test-account-payments-for-ai-agents
- TrueLayer × Papa John's（The Next Web）｜2026-11-27｜https://thenextweb.com/news/papa-johns-ai-agent-pay-by-bank-truelayer-fca-pilot
- GoCardless 完成 FCA 测试（The Paypers）｜2026-11-27｜https://thepaypers.com/payments/news/gocardless-completes-fca-ai-live-testing-on-agentic-payments
- 美国运通 × ChatGPT Wallet（FinTech Magazine）｜2026-12-03｜https://fintechmagazine.com/news/amex-extends-chatgpt-wallet-for-trusted-agentic-payments
- 阿里云 AgentCore（IT之家经新浪财经转载）｜2026-12-02｜https://finance.sina.com.cn/tech/digi/2026-12-02/doc-inkatvvc2538692.shtml
- 支付宝车载助手 3.0（车东西经搜狐转载）｜2026-11-27｜https://www.sohu.com/a/1107576980_742622
- 南京政务智能体（腾讯网）｜2026-12-01｜https://news.qq.com/rain/a/20261201A0E80Z00
- UAE FedAI 伙伴（DigitalToday）｜2026-12-01｜https://www.digitaltoday.co.kr/en/view/133112/uae-launches-national-ai-platform-fedai-with-global-big-tech-on-board

**教育科研与政策**
- 家长起诉 Google（Chicago Tribune 刊 AP 稿）｜2026-12-02｜https://www.chicagotribune.com/2026/12/02/google-lawsuit-over-ai-in-schools/
- 纽约市学校与 Google（Chalkbeat New York）｜2026-12-03｜https://www.chalkbeat.org/newyork/2026/12/03/nyc-schools-clash-with-google-over-student-ai-tools/
- 洛杉矶联合学区（NPR）｜2026-11-29｜https://www.npr.org/2026/11/29/nx-s1-6055693/lausd-becomes-the-largest-school-district-to-join-the-fight-against-google-ai
- Anne Arundel 推迟表决（Capital Gazette）｜2026-12-03｜https://www.capitalgazette.com/2026/12/03/ai-policy-delayed-anne-arundel-schools/
- Harvard SDP × Center for OBC（PR Newswire 经 Yahoo Finance 转载）｜2026-12-03｜https://finance.yahoo.com/technology/ai/articles/harvard-strategic-data-project-center-140000411.html
- 教育部撤销指导文件（美国教育部）｜2026-12-03｜https://www.ed.gov/about/news/press-release/us-department-of-education-rescinds-118-outdated-guidance-documents-reduce-federal-micromanagement
- 教育部撤销 AI 偏见指导（EdWeek）｜2026-12-03｜https://www.edweek.org/technology/trump-administration-scraps-biden-era-guidance-on-ai-bias-in-schools/2026/12
- 中办国办《关于深入推进基础教育高质量发展的意见》（腾讯网转载）｜2026-12-02｜https://news.qq.com/rain/a/20261203A05RND00
- 《中小学生人工智能素养框架（2026 年版）》（中国教育在线转载）｜2026-11-30｜https://www.eol.cn/zhengce/wenjian/202611/t20261130_2800619.shtml
- 广东省教育科技人才一体改革试点（南方网）｜2026-12-02｜https://news.southcn.com/node_54a44f01a2/eb1df06b81.shtml
- 韩国高考作弊数据（Herald Business）｜2026-11-27｜https://biz.heraldcorp.com/article/10951785
- 韩国国家考试加严（The Korea Herald）｜2026-11-28｜https://www.koreaherald.com/article/10952433
- 韩国考场指引与教师团体（SBS News）｜2026-11-30｜https://news.sbs.co.kr/english/article.do?news_id=N1008871768
- 欧盟 AI Act 禁令适用（Sofia Globe）｜2026-12-02｜https://sofiaglobe.com/2026/12/02/eu-ban-on-ai-nudification-apps-starts-to-apply/

---

## §9 覆盖与局限

- **检索工具**：本环境 `WebSearch` 返回 403（Volcano Ark 未开通），共试两次后停用；`WebFetch` 对部分站点 403。全程使用 Bing News RSS（`tools/news.py`、`tools/scan.py`）与原文直抓（`tools/grab.py`）。未被 Bing 索引的公告可能漏检；「静默」只代表检索层无窗内条目。
- **覆盖数**：固定对象 153 项、有料 98 项（去重后 113 个对象），与上期（166 项、108 项、去重 104 个）量级相近。本期有 NVIDIA GTC Washington、AWS re:Invent 与黑五复盘，工程软件、云计算与零售数据条目偏多；创意组 24 个有动态对象里 6 个只读到标题。覆盖数不反映行业冷热。
- **厂商口径占比高**：Rockwell 与 NVIDIA 的性能数字、Schneider × Nestlé 的节能与回收期、极智嘉的成功率、Canva 的成本降幅、Salesforce 与各家的黑五数据、韩国教育部的统计，均为企业或机构自述，无第三方审计。
- **原文缺口**：Citi 与 Chase 条款页、Walmart 与 PayPal 条款页、AWS 与 CrowdStrike 原页、Mastercard 新闻稿、中办国办与教育部文件原页、工信部两份通知原页、欧盟委员会新闻稿、Google 诉状与众议员信件原件均未取得，已列「需 Bot 补证」。
- **称谓复核**：上期记录的工信部「34 家」工厂与「领航级 / 卓越级」称谓，本期可读来源均为「卓越级 253 家」，本报告不再沿用「34 家」这一数字。
- **日期口径冲突**：欧盟 AI Act 禁令适用日两家媒体分别写 12-01 与 12-02；Rockwell 与 NVIDIA 两稿的硬件口径不同（RTX Spark/ASEM 与 DGX Station）；均并列保留并注明。
- **边界项**：Schneider × BCG 印度合作的报道时间为 12-04（IST），在窗外，未进正文。
- **未覆盖**：大健康一级行业不在本期范围；美国 GSA 与联邦 AI 采购连续多期未取得一手入口。
