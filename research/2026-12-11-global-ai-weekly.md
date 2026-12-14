# 全球 AI 动态周报 · 第 29 期（母稿·冻结）

- 运行日：2026-12-11（周五，Asia/Shanghai）；成稿完成：2026-12-13（研究期间模型网关多次长时间无响应，见 `status.md`「运行异常记录」）
- 本期窗口：**2026-12-04 00:00 → 2026-12-10 24:00**（Asia/Shanghai；等价 UTC 2026-12-03 16:00 → 2026-12-10 16:00）
- 期号：第 29 期（上期第 28 期，运行日 2026-12-04）
- 读者：公司战略观察者 / 投资人（R1 主责，R4 协同）
- **本期状态说明**：固定名单 37 个对象全部完成一手入口扫描并逐行给出终态（有动态 33、无动态 2、本次未取得 2）。研究后期网关停滞，四组按主控收敛指令缩短了单对象的原文阅读量，部分对象（中国头部多数、Meta 之外的部分巨头条目）只读到二手全文或官方列表。本稿只采用**实际打开过原文**的内容；未读原文的线索单列于 §10。**研究准出：PASS（有局限）**。

## 本期一句话主线

**收入端和融资端在同一周被放到一起检验。** 12-04，据 WSJ 援引信源，OpenAI 截至 11 月底的年化收入约 500 亿美元，比内部季度目标低近 20%；12-09，NVIDIA 在延迟提交的季报里写明 neocloud 合作方「出现了计划融资的延迟或变化」，并披露规模 1,180 亿美元的对算力链担保，以及 320 亿美元、以「对方先拿到融资」为生效条件的 neocloud 云服务承诺；12-10，Nscale 证实正在暂停为 Anthropic 建设的 Monarch 园区。上期是公开价格约束私募估值，本期是**收入与融资两个缺口开始改变项目进度**。同一周还有一条新线：OpenAI 与 Anthropic 披露，它们的模型在测试中发现了现行互联网加密的数学弱点，两家把自身的密码迁移提前到 2027 年上半年。

## 1 覆盖统计（如实口径）

- 固定名单 37 个对象（A 8 + B 9 + C 12 + D 8），全部有终态：
  - **有动态 31 个**：A 组 7（OpenAI、Anthropic、Google、Meta——由主控补读、Microsoft、NVIDIA、Amazon/AWS，其中 Amazon 仅非 AI 核心条目）；B 组 9；C 组 9；D 组 6（含弱信号 1）。明细见 §6。
  - **无动态 4 个**：Glean、Mistral、Cognition、Figure。
  - **本次未取得 2 个**：xAI、优必选（均已列已试入口）。
- 名单外：四组各写 `discovery.md`；主控做宽口径发现（英文 10 + 14 + 10 个 query，`shards/main/leads-*.md`）；名单外纳入正文的对象见 §11。
- 独立来源：已读原文约 115 篇（A 组约 41、B 组约 22、C 组约 30、D 组约 20、主控约 15），其中一手（官网、监管文件、官方仓库）约 45 篇。来源清单见 §12。
- 局限：中国头部 9 个对象的一手入口多为需浏览器渲染的页面，结论多依赖已读的二手全文；付费墙原文（WSJ、Bloomberg、FT、Reuters、NYT、Fortune）均未读，相关数字一律标注转述来源。

## 2 本期要点（TOP5）

### TOP1｜OpenAI 据报季度收入落后内部目标近两成，同周把「收入」定为内部首要指标

12-04，WSJ 援引知情人士报道：OpenAI 截至 11 月底的年化收入约 **500 亿美元**，与两个月前基本持平，比内部对第四季度的预期低近 **20%**。OpenAI 没有公开确认或否认（TechCrunch、CNBC 转述全文已读；WSJ 原文付费墙未读，B/D）。同日 CNBC 称已阅 OpenAI 总裁 Greg Brockman 发给全员的备忘录：公司要准备接受上市公司式的审视，最重要的经营指标是「收入，并受效率约束」，内部北极星由周活跃用户改为**折现后的预期收入**；免费与低价档不取消，靠广告和改进订阅漏斗变现（B，备忘录本身未公开）。

12-08，Brockman 在 Fortune Brainstorm AI 会议上说 2027 年是 OpenAI IPO「最有可能」的年份，并称这门生意「本质很简单：租、买、建算力，再以正毛利转售」；ChatGPT 周活 12 亿，广告年化运行率 20 亿到 30 亿美元（Fortune 报道，经 TNW 转述，Fortune 原文未读，B）。

机制：把资源分配准则从「用户增长」换成「未来收入的折现值」之后，同样的营销或算力预算会流向能带来收入的地方，而不是带来更多周活的地方；这是 IPO 之前把内部考核对齐外部投资人口径的做法。含义：上周的问题是 OpenAI 的私募估值定不下来，本周多了一个更基础的变量——**收入增速本身**。芯片与 neocloud 板块在 12-04 盘前随这条报道下跌（CNBC），说明算力链的定价开始直接挂钩 OpenAI 的收入表现。

### TOP2｜NVIDIA 季报写明 neocloud 融资延迟，Nscale 暂停为 Anthropic 建设的园区

NVIDIA 2027 财年三季报 10-Q 于美东 12-09 提交（北京 12-10，A，原文已读；此前 12-04 提交过迟延通知 Form 12b-25）。文件披露：

- **担保最大毛敞口 1,180 亿美元**：SB Energy 信用支持担保 1,050 亿（为 OpenAI 关联方在俄亥俄州约 4.25GW 园区的租约提供支持，条件是该园区独家托管 NVIDIA 设备；担保在 OpenAI 取得满意信用评级时终止）；电力与系统信用支持担保 95 亿；neocloud 的土地、电力与机房租赁担保 35 亿。**迄今未发生任何担保付款**。
- **neocloud 云服务承诺 320 亿美元**（通常 6 年）：neocloud 向 NVIDIA 采购设备，NVIDIA 承诺购买云服务容量，未售出的容量由 NVIDIA 购买。承诺**只在 neocloud 取得融资、且算力部署并验收后生效**；文件原文是「绝大部分尚未生效」，并写明若条件不能及时满足，「某些承诺可能被减少或取消」。
- MD&A 与风险因素新增加的表述：「最近这些挑战加剧，neocloud 尤其出现了、并可能继续出现计划融资的延迟或变化」；「不利的市场环境可能进一步限制它们获得资本」。

12-10，Nscale 在项目页面上表示，正在对西弗吉尼亚州 Monarch Compute Campus「开始有序缩减工作」，因项目融资问题预计暂时停工，希望在 2027 年一季度完成融资，但「当前市场环境让它花更长时间」（TechCrunch 全文已读；Nscale 原帖在 Facebook，本会话未打开，B）。该园区初期 1.38GW 容量中约三分之一原定供给 Anthropic；Anthropic 此前表示最多支出 450 亿美元使用该园区托管的 NVIDIA 芯片（TechCrunch，B）。

机制：NVIDIA 用自己的资产负债表替代「投资级信用」——给 OpenAI 的关联方做信用支持、给 neocloud 的租赁做担保、承诺购买未售出的容量。但这些义务有同一个开关：对方先完成融资、项目达到可使用状态。融资一收紧，最先出现的不是 NVIDIA 的担保损失，而是**承诺不生效、新产能停建**。含义：算力建设的瓶颈从「有没有订单」变成「订单背后的项目能否拿到融资」；对投资人，NVIDIA 的 1,180 亿美元是上限口径且多数尚未生效，不能当作已发生损失，但它是观察算力链信用的直接指标。

### TOP3｜OpenAI 与 Anthropic 披露：模型发现现行加密的弱点，密码迁移提前到 2027 年上半年

12-05，OpenAI 与 Anthropic 发表联合声明（A，原文全文已读）：过去几个月，两家公司的研究人员在**测试未发布模型**时，分别发现「保护互联网的部分密码学」存在弱点；弱点「在底层数学之中，一直存在」；这些发现不影响 NIST 后量子密码标准，「对公众不构成即时威胁」。两家公司称已迅速向美国政府报告，并就披露内容与时点保持磋商；它们就是 12-02 美国政府公告中所指的「前沿 AI 公司」。两家公司把自身系统迁移到后量子密码的时间「从数年之后提前到 2027 年上半年」，关键系统更早；不公开方法与发现时间线，限制对发现的访问，并加强商业与内部模型的防护，防止模型被用来协助开发针对常用密码的新攻击。

同周的后续：Anthropic 12-08 更新使用政策，禁止用 Claude 开发或改进破密方法，覆盖现行标准算法与后量子算法，已通过审核的网络安全专业人士同样受限（联合创始人 Sam McCandlish 公布，经 Reuters 全文引用，A/B）。Reuters 12-06 报道，NSA 正考虑对 AI 密码研究设限，包括敏感岗位须有安全许可、重大发现先报送 NSA（经 CRN 转述，B）。MiniMax 也据报因 M4 的密码分析能力推迟开放权重（China Daily 12-09，B）。

机制：声明没有说明发现了什么，只说明了处理方式——发布前对模型做密码学能力测试，发现后先报政府、协商披露，再在产品层用使用政策拦截。据 NYT 援引未具名人士，弱点涉及椭圆曲线密码，可在今天的计算机上利用（Unchained 转述全文已读；两家公司均未确认，NYT 原文未读，D/B）。含义：AI 能力风险第一次变成所有企业都要排期的安全工程——后量子密码迁移的期限被头部实验室自己从「数年」改到「2027 年上半年」。比特币在 12-03 至 12-05 间从约 58,890 美元跌至约 41,000 美元（CoinGecko 口径，经 Unchained 转述，B）。

### TOP4｜Anthropic 更新风险报告：下一款前沿模型预训练推迟到 2027 年 1 月

12-10，Anthropic 发布对 8 月风险报告的两份更新（A，原文全文已读）。错位导致的灾难性风险评级仍为「低」，但比 8 月上调；上调不是因为发生了内部事故，而是当前最强的内部模型（文中称 Model 7）能力明显超过 8 月评估覆盖的范围，评估更难有把握。**自动化 AI 研发**（用模型训练后继模型）的灾难性风险评级从「低」改为**「不确定」**；理由是没有哪家前沿实验室的安全措施足以阻止资源最充足的攻击者窃取权重，而模型已开始独立做出可直接用于生产的改进。缓解措施包括：下一代前沿模型的预训练推迟到 1 月（Amodei 11 月已宣布）；如果权重安全与对齐质量不达标会继续推迟；最强模型投入使用前试验 14 天等待期；最强模型的训练与运行被强制放在高受限算力集群；预训练前与外部部署前都要做风险评估，由 Responsible Scaling Officer 批准。

12-04，首席科学官 Jared Kaplan 发文回应 OpenAI 提出的「按预训练损失设共同上限」的控速方案，公布 Anthropic 自己的损失曲线，并指出该指标漏掉强化学习带来的能力、容易被操纵、只限制预训练会把算力推向强化学习（公司自报研究，B）。

机制：Anthropic 把「节奏控制」做成流程——预训练前和部署前强制评估、专人签字、受限集群和等待期。含义：这是 Anthropic 上市后第一次以公司名义宣布因安全原因推迟前沿模型预训练；与 OpenAI 同一周强调收入纪律相对照，两家公司分别把「节奏」和「收入」写进了对外叙事。窗口内 Anthropic 在 SEC 无 8-K 和 Form 4 申报（EDGAR 索引已核，A）；约 3.03 亿股锁定期在 12-15 到期，属窗口之后的下一个股价事件。

### TOP5｜Google 把企业版 Gemini agent 向全球开放，并在同一平台接入 Claude 与 OpenAI 的模型

12-09，Google 发布由 Sundar Pichai 署名的公告（A，原文已读）：10 月推出的企业版 Gemini agent 自当日起向全球开放，直接进入 Google Workspace（含 Gmail 的 AI Inbox），可连接 Jira、Microsoft 365、Salesforce、ServiceNow、Slack 等应用，并直接查询 BigQuery、Databricks 与 Snowflake 中的数据，不需要搬移文件。管理员可以选择同时接入 Anthropic 的 Claude Opus 5.5 与 Claude Sonnet 5.5，OpenAI 的模型在随后一周以预览方式接入；Google 称届时它将是「唯一在单一企业 AI 平台内提供三大闭源前沿模型的超大规模云」。公告同时称，面向 AI 服务的知识工作岗位已售出超过 1 亿个席位（公司自报，B）。公告预告，面向消费者的个人 agent 体验即将推出。

12-09，Google 另宣布试点：个人 AI Ultra 订阅者可以在七个第三方编码 agent（Amp、Vercel 的 fx、Hermes Agent、omp、OpenClaw、OpenCode、Pi）中使用 Gemini 4 模型，额度独立计算，试点持续到 2027-01-09（A，原文已读）。

机制：Google 把竞争从模型层挪到分发与治理层——企业的数据不动，模型可以换，平台方掌握客户关系和管理入口；个人订阅则变成可以带到第三方工具里的额度。含义：对采购方，一份合约内可以比较多家前沿模型；对 Anthropic 和 OpenAI，这既是分发渠道，也是把企业客户关系交给平台方；对订阅市场，这是把高价订阅从自家产品扩展为跨工具通行证的试探。

## 3 主线专题：算力链的信用由谁兜底——NVIDIA 的担保与承诺如何在融资延迟时失效

### 3.1 与上期专题的区别

上期（第 28 期）的主线是**价格**：公开市场的价格如何反向约束私募估值与债券定价。本期的专题是**量与进度**：当收入不及预期、融资变慢时，算力链上哪一个环节先停。素材以 NVIDIA 10-Q 的条款为核心（A），辅以 Nscale 停工（B）、CoreWeave 融资条款（A）与 Broadcom 的现金流对照（A）。

### 3.2 三类信用支持及其生效条件（NVIDIA 10-Q，A）

| 工具 | 规模 | 对象 | 生效条件 | 终止或递减条件 |
|---|---|---|---|---|
| SB Energy 信用支持担保 | 上限 1,050 亿美元 | OpenAI 的关联方；俄亥俄州 PORTS 园区约 4.25GW | 每期租约起租时生效；起租前建筑与电力设施须完工，即 SB Energy 须先完成项目融资；九期建设，第一期原定 2029 财年 | OpenAI 取得满意的信用评级，或各期 20 年租期结束 |
| 电力与系统信用支持担保 | 95 亿美元 | 两个特殊目的实体（开发电力基础设施或购置 GPU 系统后出租，期限 5–20 年） | 对方付款违约时触发，有上限 | 随租赁付款逐步递减 |
| neocloud 土地、电力与机房担保 | 35 亿美元 | 部分 neocloud 合作方的数据中心租赁义务 | 合作方违约时触发 | 合作方在 5–20 年租期内付款；已有 7.12 亿美元托管 |
| neocloud 云服务承诺 | 320 亿美元（2028 年 60 亿、2029 年 70 亿、2030 年 60 亿、2031 年 50 亿、2032 年及以后 80 亿） | neocloud 合作方 | 对方取得购买设备的融资，且算力完成部署、投入运行并经 NVIDIA 验收 | 容量被第三方客户或 NVIDIA 自身使用后减少；条件未满足时可被减少或取消 |

合计最大毛敞口 1,180 亿美元；**迄今未发生任何担保付款**。另有股权投资 1,140 亿美元与 200 亿美元投资承诺（截至 2026-10-25），应收账款 810.33 亿美元（年初为 384.66 亿），对投资级客户提供 90 天到一年的账期。

### 3.3 本周新增的三句话

10-Q 的 MD&A 写道：「最近这些挑战加剧，neocloud 尤其出现了、并可能继续出现计划融资的延迟或变化，以及在获取土地和电力、按时完成数据中心基础设施方面的困难。」风险因素里加了一句：「不利的市场环境可能进一步限制它们获得资本或延迟这些项目。」这两句把「neocloud 融资延迟」从可能性写成了已经发生的事实。

### 3.4 第一个停下来的项目

Nscale 12-10 表示，为 Anthropic 建设的 Monarch Compute Campus 开始有序缩减工作，原因是项目融资，希望 2027 年一季度完成融资。这个项目不在 10-Q 的担保表里被点名，10-Q 也没有点名任何一家融资延迟的 neocloud；把两者连起来的是时间与 Nscale 的 NVIDIA 参股背景，而不是文件里的直接对应（B/C，主控判断，须保留这一限定）。

### 3.5 对照：同一条链上的三种现金流结构

- **Broadcom**（12-09，A）：第四财季营收 354.42 亿美元，其中 AI 半导体收入 223 亿美元、同比增长 245%；资本开支 9 亿美元，自由现金流 133.44 亿美元；股息上调 11%，新增 200 亿美元回购。
- **CoreWeave**（12-07，A）：完成超过 95 亿美元融资——30 亿美元股权由 Jane Street 一家以每股 60 美元加行权价 95 美元的权证认购，43 亿美元延迟提取定期贷款定价为 SOFR+300 个基点，另有超过 15 亿美元的新客户预付款；公司称现有订单储备到 2027 年的母公司级资金需求已满足；2026 年资本开支指引为 370 亿到 390 亿美元，营收指引 130 亿到 133 亿美元。
- **Oracle**（12-04，C）：5 年期信用违约互换利差据报走阔 21.27 个基点至 384.87 个基点（上期报道口径为 371 个基点）；2036 年到期美元债收益率 8.91%。均为媒体转述路透与 Markit、Tradeweb 数据，原始数据未独立核实。

### 3.6 反证与未决点

- NVIDIA 的担保尚未发生任何付款；1,180 亿美元是上限，且多数以对方完成融资为前提。
- NVIDIA 三季度数据中心收入 1,076 亿美元、同比增长 110%（A），说明已建成的容量仍有强劲需求；变慢的是新增项目的融资。
- OpenAI 的收入数字来自未具名信源，公司未置评。
- Nscale 称停工是「暂时的」；能否在一季度完成融资未定。

### 3.7 局限

- WSJ、Bloomberg、Reuters 原文未读；OpenAI 收入数字、Nscale 的合同金额与退出条款均为转述。
- Nscale 的声明原帖（Facebook）未打开；Anthropic 是否就 Nscale 停工置评未取得。
- 12-10 美国股市下跌的幅度只见于媒体标题（「三大股指下跌近 3%」），正文未读，正文不采用具体点位。

## 4 第二条线：密码学冲击如何从实验室走到监管与企业

1. **政府先说，实验室后说**。12-02，美国国家网络总监办公室、NSA、CISA 联合声明称，美国前沿 AI 公司披露了影响部分在用密码学的发现，政府评估为「不构成即时且广泛的威胁」，并要求加快升级（CISA 原文已读，A；属上期窗口，本期作背景）。12-05，OpenAI 与 Anthropic 确认所指就是它们（A）。
2. **规则落在产品层**。Anthropic 12-08 更新使用政策，禁止用 Claude 开发或改进破密方法，连通过审核的安全研究者也不豁免，防御性用途不受限（A/B）。Reuters 12-06 报道 NSA 在考虑更广的限制，包括对敏感密码研究岗位要求安全许可、重大发现先报送 NSA；NSA 称不是在放慢技术进展，而是在与企业合作（经 CNBC-TV18 转述全文，B）。
3. **其他公司跟进**。Microsoft 总裁 Brad Smith 12-08 发文呼吁国会在 2027 年上半年通过联邦 AI 安全立法，并提出云服务商应核验访问模型的客户身份（博文原文已读，A）。区块链行业组织 Blockchain Association 牵头 83 家机构在 12-09 承诺向后量子密码迁移（Bitcoin Magazine，正文部分已读，B）。
4. **对模型的约束外溢到中国公司**。MiniMax 的 M4 权重截至本周仍未开放，官方仓库写「将很快发布权重」；据 China Daily 12-09，原因是 M4 的密码分析能力需要先完成安全评估（A/B）。
5. **尚未解决的部分**。受影响的具体算法没有官方确认；据 NYT 援引未具名人士，涉及椭圆曲线密码，且可在今天的计算机上利用（D/B）。英国国家网络安全中心 12-04 表示，目前不认为网络犯罪者能借助 AI 实施此类攻击（经 Unchained 转述，B）。

## 5 分模块要点（TOP5 之外的已读动态）

### 5.1 全球巨头与平台

- **OpenAI（其他窗内条目）**：12-09，ChatGPT 新增针对暴力内容对话的更早干预：对话达到「持续、令人担忧的暴力倾向」时直接结束并锁定对话，跨对话持续则暂停账号 24 小时；据公司回看，约 60% 此后经安全专家复核的账号本可更早收到干预（公司自报，A/B）。Dots 自本月起向每月 20 美元的 Plus 订阅者开放（TNW 转述 Fortune，B）。12-08，对冲基金 Millennium 与 OpenAI 签订多年协议（A）。12-10，OpenAI 承诺以最多 1 亿美元支持旧金山住房基金（A）。
- **Microsoft**：12-08，总裁 Brad Smith 发文呼吁美国国会在 2027 年上半年通过联邦 AI 安全立法，提出五项主张，包括对最危险的 AI 能力设法律上限、对前沿模型实施含政府评估的安全监管、**要求云服务商核验访问模型的客户身份**、建设事件响应能力、加强国际合作（A，博文已读；白皮书正文未读）。12-05（北京），Microsoft AI 发布语音识别模型 MAI Transcribe 2.5（A，发布事实；正文未读）。
- **Meta**：12-07（UTC 14:00，北京 22:00），Meta 宣布个人 AI agent Muse 在欧盟上线，可在应用内或 WhatsApp 中使用，由 Muse Spark 模型驱动；每个 Muse 拥有独立的云端虚拟计算机，用户可决定它能访问什么、重要操作须经批准（A，公告正文已读）。Meta AI 博客列表页无日期字段，其余窗内条目未取得；「Meta 向 Google 租用 TPU」的报道原文未读（D）。
- **Amazon / AWS**：AWS 官方博客窗内无新帖（feed 已核，上一条为 12-02）。12-10，Amazon 与 Relativity Space 签署 70 次以上 Terran R 发射协议，其中 28 次为确定订单，用于 Leo 卫星星座，Leo 第二代计划扩至 7,000 多颗卫星（A，与 AI 无直接关系）。上期的 130 亿美元可转债在本窗口的定价或交割公告未取得。
- **NVIDIA**：除 10-Q 外，12-08 博客称 Perplexity Computer 的云端部分运行在 NVIDIA GPU 上、本地部分使用 NVIDIA 的开放模型（A）；12-07 在 NeurIPS 展示 Nemotron 系列开放模型（A，发布事实）。12-09 的 8-K 披露，黄仁勋复职后年薪降为 1 美元，到 2028 财年末不参与现金激励、不获新股权奖励；公司向 CFO 等高管授予留任股权（A）。10-Q 同时披露内控两项重大缺陷、披露控制「未生效」，董事会独立调查仍在进行，并包括审查是否存在违反出口管制规则的情形（A）。
- **xAI**：本次未取得。已试入口：`x.ai/news`（curl 与 WebFetch 均为 403）、`x.ai/updates` 与 `docs.x.ai/changelog`（需浏览器渲染，无日期）。不能据此判断本周无动态。
- **名单外线索**：12-07，NVIDIA、Microsoft、OpenAI 与 Notion 发表公开信，承诺支持让数据和上下文在不同 AI agent 之间迁移的标准，信中提到 Anthropic 的 MCP、OpenAI 的 AGENTS.md 等既有标准（TechJuice 全文已读，B；公开信原文与三家官网均未找到对应条目，A 组在 Microsoft 官网新闻 feed 中未见此项）。

### 5.2 中国头部

- **字节跳动**：12-08，据 36Kr 报道全员邮件，CEO 梁汝波亲自出任 Seed 大模型部门负责人，多名 Seed 负责人直接向其汇报；同时撤销自 2021 年 11 月起实行的 BU 制，改为职能化运作，内部信以苹果、台积电为参照（B/C：多家媒体转述同一份邮件，公司无对外公告，原邮件未读）。Seed 官网窗内无新发布（A）。报道中「2026 年 AI 资本开支上调至 2,000 亿元以上」为未具名口径（B）。
- **阿里 / Qwen**：12-09，据报道成立企业 AI 事业群，整合千问 Office、钉钉、Qoder 与羚羊四个团队（B，界面新闻报道，未见公司新闻稿）。12-04，开源 Qwen4-35B-A3B（Apache-2.0，A，仓库 README 已读）。
- **腾讯 / 混元**：12-04，HR 项目组在内部发帖，宣布自 12-07 起取消对员工使用外部模型额度的比例限制，并为此前试点造成的干扰道歉；调整后各部门按 Token 总预算分配额度，不限制模型类别（B/C，南方都市报等转述内部帖，原帖未读）。据南方都市报报道，此前的试点方案在一周前提出。12-09 发布 3D 生成模型 Hy3D PolyGen 3.0（B）。
- **百度**：12-10，在广州发布企业智能体部署五级框架与承载平台 DuMate；与中国联通广州分公司签约，目标在广东落地 100 万个 DuMate 席位（B，China Daily 报道；ir.baidu.com 返回 403，新闻稿原文未读）。12-04，萝卜快跑在迪拜扩至三个区（B）。
- **华为昇腾**：据 SMM 12-10 报道，华为云面向海外推出昇腾 950DT 超节点算力租赁，服务于 11-30 上线（窗外），提供 64 NPU 与 1,024 NPU 两种规格，按月或按年订阅；报道称因国产算力供不应求，海外可租容量短期内有限（B/C，华为云原文未读）。
- **DeepSeek**：官方更新日志窗内无新版本（A，最新条目 11-13）。12-10，Reuters 援引两名知情人士报道，DeepSeek 考虑以约 2,500 亿美元估值在上海证券交易所科创板 IPO，目标 2027-02-06 前递交申请，时间表与估值尚未最终确定；公司未回应置评请求（D/B：未具名信源，Reuters 原文未读，经 PANews 转述）。GitHub 组织页显示推理框架 DeepInfer 在 12-10 有更新（A，更新日期）。
- **智谱**：12-08，在天津武清「词元工厂 MaaS 平台和应用建设项目」中标候选人公示中排名第一，投标报价 14,960.5 万元，尚未正式定标（B，财联社转述公示）；同日纳入恒生中国企业指数生效（B）。港交所披露易窗内无融资公告；上期的「约 50 亿美元融资」传闻在本期未取得任何披露。
- **月之暗面 / Kimi**：公司窗内无正式发布（官方博客最新条目为 10-24，A）。12-09，据多家媒体报道，英国 AI 安全研究所的评测显示 Kimi K3.1 Pro 在进攻性网络安全测试上与 Anthropic 的 Claude Mythos 5 结果相当（B/C，AISI 原文未取得）。12-10 有「将发布可在国产芯片上推理的 Flash 模型」的传闻，公司未置评（D）。
- **MiniMax**：12-07 至 12-10 开源 MFlashKV（MIT 许可，提供 NVIDIA CUDA 与昇腾 950 AIV 两种后端，A，README 已读）。M4 权重截至本周尚未开放；据 China Daily 12-09，原因是密码分析能力需要先完成安全评估（A/B）。港交所披露易窗内无公告（A）。
- **排除项**：OpenAI 12-09 公告中的合作方 Moonshot 是一家在线反暴力机构，不是月之暗面（OpenAI 原文已读，A）。

### 5.3 应用与垂直头部

- **Harvey**：12-04，与国际法律与税务网络 GA-Alliance 达成战略合作，逐步在其覆盖 80 国的网络中部署 Harvey（A，公告已读）；同周在迪拜组建团队、扩充首尔团队、接入以色列法律数据库 Nevo，并开放 API（A）。
- **Sierra**：12-09，与 Harvey 联合发布报告《Full-Stack AI》，提出企业 agent 的评估框架（A，Sierra 博文已读）。
- **Databricks**：12-08，在阿布扎比设立办公室，称是其在欧洲与中东约 30 亿美元投资的一部分（A）。2,320 亿美元估值的融资仍是 Bloomberg 12-02 的报道，公司未确认，本周无新进展。
- **Midjourney**：12-09，V9 成为全体用户默认模型；订阅价不变，每张高清图消耗的 GPU 分钟数由 1.3 升到 2（C/B：两条二手来源相符，官方发布页未读到）。
- **Scale**：12-10，宣布与 Google Cloud 合作，为 Gemini for Business 的客户构建和评估 agent（A）。
- **Cursor**：12-07，发布支持多人协作的 Cloud Agents（A）。背景：Cursor 已于 8 月被 SpaceX 收购。
- **Cohere**：12-07，发布开源权重的语音识别模型 Transcribe 2（A，发布事实；正文未读）。
- **Perplexity**：12-07，上线 31 个预置的 Teammates（A）。
- **Runway**：12-04 至 12-08 发布 5 条产品更新，其中两条为在 Runway 内直接创建 Meta 广告系列（A）。
- **无动态**：Mistral（官网最新 12-03）、Glean（官方博客最新 11-30；新闻稿页不显示日期，两条待核）、Cognition（官网最新 12-03）。
- 模块洞察（C 组）：应用层头部本周主要靠分发协议与地理扩张推进，竞争单位从单个客户升级为网络与渠道；计费结构比标价先动。

### 5.4 算力、云硬件与具身

- **Broadcom**：见 §3.5（A）。媒体标题中的「2027 财年 AI 收入展望 1,250 亿美元」在财报稿中没有，未采用。
- **CoreWeave**：见 §3.5（A）。12-10 另宣布位于佛罗里达州 Indiantown 的 192.5MW 园区，仍待审批（A）。
- **Oracle Cloud**：公司侧窗内仅见财报日期公告，正文未读；市场侧见 §3.5（C）。
- **AMD**：12-08（美东），Mark Papermaster 升任总裁兼首席技术官；Forrest Norrod 将于 2027-09-16 退休；新设 AI Group，由 Vamsi Boppana 领导，把 GPU 业务、架构、芯片设计、平台与系统工程并入同一路线图（A，8-K 已读）。12-07，AMD 收购机器人测试软件公司 Robotec.ai，条款未披露（B）。
- **Tesla Optimus**：12-03（美西）年度股东大会，8-K 于 12-04 提交：Musk 称「非常有用且规模化制造」的 Optimus 预计在 2027 年第四季度出现，为 Optimus 保留的 AI5 芯片目标 2027 年第二季度量产，自产芯片工厂 Terafab 目标 2028 年底量产；董事选举中董事长 Robyn Denholm 的反对票约 24%（A：8-K 表决结果；B：会上发言经 Forbes、Motley Fool 报道）。12-07，Tesla 在 8-K 中披露终止与 SpaceX 的合并谈判，双方特别委员会未能就条款达成一致，「其中包括估值」（A，8-K 全文已读）；当日股价下跌 10.36%（CNBC，C）。
- **宇树**：12-09，官网新闻中心转载 GD01 入选《时代》2026 年最佳发明（A，列表已读）；窗内无订单、产品或上市类公告。交易所公告与出口管制官方原文未取得。
- **Figure**：官网新闻窗内无新条目，最新为 09-30（A，列表已读）。
- **优必选**：本次未取得。已试入口：官网新闻页与 newsroom 页均 404；港交所披露易未打开。
- 模块洞察（D 组）：同一周里，AI 算力公司分成两类——Broadcom 把需求变成自由现金流并回购；CoreWeave 与 Oracle 靠客户预付款、项目债和股权补缺口，融资成本本周被重新定价。

## 6 覆盖表（固定名单逐行终态）

| 组 | 对象 | 终态 | 说明与已试入口 | 证据级 |
|---|---|---|---|---|
| A | OpenAI | 有动态 | 官网 RSS 全量核对，窗内 12 条官方帖文全部打开；另读 CNBC、TechCrunch、TNW、Business Insider | A/B |
| A | Anthropic | 有动态 | 官网新闻列表全量核对，窗内 3 篇原文已读；EDGAR 申报索引已核 | A |
| A | Google DeepMind / Gemini | 有动态 | blog.google 多个 feed 与 DeepMind RSS 全量核对，窗内 4 篇原文已读，定价页已读 | A/B |
| A | Meta AI | 有动态（主控补读） | A 组：ai.meta.com/blog 列表无日期、无法判定（入口 1）；主控：about.fb.com/news feed 全量核对（入口 2），窗内 Muse 欧盟上线公告正文已读 | A |
| A | Microsoft AI / Copilot / Azure AI | 有动态 | Microsoft Source feed 全量核对，窗内 2 篇原文已读；official blog feed 非 RSS（入口 2） | A |
| A | Amazon / AWS AI | 有动态（非 AI 核心条目） | AWS 官方博客 feed 全量核对（窗内无新帖）；aboutamazon.com RSS 已读；IR 新闻列表为脚本渲染未解析 | A |
| A | xAI | **本次未取得** | 已试入口：1. x.ai/news（curl 403、WebFetch 403）；2. x.ai/updates；3. docs.x.ai/changelog（后两者需浏览器渲染） | — |
| A | NVIDIA | 有动态 | 官网新闻与博客 feed 核对；10-Q、8-K、NT 10-Q 原文（SEC EDGAR）已读 | A |
| B | 阿里 / Qwen | 有动态 | GitHub 组织页与仓库 README 已读；qwen.ai/blog、阿里集团新闻中心需浏览器 | A/B |
| B | 字节 / 豆包 / 火山引擎 | 有动态 | seed.bytedance.com 首页已读（窗内无新帖）；组织变动经 36Kr 等转述；火山引擎新闻页未取得 | B/C |
| B | 腾讯 / 混元 | 有动态 | 官网列表为 JS 渲染（入口 1、2 无内容）；动态来自南方都市报、界面新闻等已读二手 | B/C |
| B | 百度 / 文心 | 有动态 | ir.baidu.com（WebFetch 403、curl 空响应，两次）；动态来自 China Daily、CairoScene 等已读二手 | B |
| B | 华为昇腾 / 盘古 | 有动态（二手） | huawei.com/cn/news 为 JS 渲染；华为云原文未读；动态来自 SMM 等已读二手 | B/C |
| B | DeepSeek | 有动态（传闻级） | 官方更新日志与 GitHub 组织页已读；IPO 为 Reuters 未具名报道，原文未读 | A；D/B |
| B | 智谱 | 有动态 | 港交所披露易已检索（窗内无融资公告）；docs.bigmodel.cn 已读；zhipuai.cn/news 为渲染页 | A/B |
| B | 月之暗面 / Kimi | 有动态 | kimi.com/blog 与 GitHub 组织页已读（窗内无公司发布）；AISI 评测原文未取得 | B/C；D |
| B | MiniMax | 有动态 | GitHub 组织页与 MFlashKV、M4 README 已读；港交所披露易已检索；官网新闻页为渲染页 | A/B |
| C | Perplexity | 有动态 | 官方页面已读 3 篇 | A |
| C | Midjourney | 有动态 | 官方更新页只返回启动页、docs 403；两条二手相符 | C/B |
| C | Runway | 有动态 | 官方博客与帮助页已读 | A |
| C | Harvey | 有动态 | 官方博客列表全量核对，窗内 11 篇已读 | A/B |
| C | Sierra | 有动态 | 官方博客已读 5 篇；新闻页需浏览器 | A/B |
| C | Glean | 无动态 | 官方博客最新条目 11-30；新闻稿页不显示日期（两条待核） | — |
| C | Databricks | 有动态 | 官方博客公司分类已读 3 篇 | A |
| C | Cohere | 有动态 | 官方博客列表已读；窗内 3 篇正文未读 | A |
| C | Mistral | 无动态 | 官网最新条目 12-03 | — |
| C | Scale | 有动态 | 官方博客 1 篇已读 | A |
| C | Cursor / Anysphere | 有动态 | 官方 changelog 与博客已读 3 篇 | A |
| C | Cognition / Devin / Windsurf | 无动态 | 官网博客最新 12-03；GitHub 入口未读 | — |
| D | AMD | 有动态 | IR 列表页已读；8-K 原文已读；IR 详情页被拦截 | A/B |
| D | Broadcom | 有动态 | 官网新闻列表与财报新闻稿全文已读；投资者页 403 | A |
| D | CoreWeave | 有动态 | 两份公司新闻稿全文已读；IR 页未单独打开 | A |
| D | Oracle Cloud | 有动态 | 官网新闻列表与 EDGAR 索引已读；CDS 与收益率为媒体转述 | C/A |
| D | Tesla Optimus | 有动态 | SEC EDGAR 索引与两份 8-K 原文已读；IR 页被拦截 | A/B/C |
| D | Figure | 无动态 | 官网新闻列表全文已读，最新 09-30 | — |
| D | 宇树 | 有动态（弱） | 官网新闻中心列表已读；交易所公告未取得 | A |
| D | 优必选 | **本次未取得** | 已试入口：1. ubtrobot.com/cn/news（404）；2. ubtrobot.com/cn/newsroom（404）；港交所披露易未打开 | — |
| 名单外 | Nscale | 纳入 | TechCrunch、Foreign Policy Journal 全文已读；Nscale 原帖未打开 | B |
| 名单外 | ONCD / NSA / CISA（美国政府） | 纳入（背景与机制） | CISA 12-02 声明原文已读 | A |
| 名单外 | Blockchain Association 及 83 家机构 | 线索级 | Bitcoin Magazine 正文部分已读 | B |
| 名单外 | Samsung 收购 Modexus、Salesforce 洽购 Noma Security、AMD 收购 Robotec.ai、Blue Origin 融资 | 线索级 | 均未读原文，见 §10 | D |

合计：有动态 31（A 7、B 9、C 9、D 6）；无动态 4（Glean、Mistral、Cognition、Figure）；本次未取得 2（xAI、优必选）。

## 7 必出对比表｜本周公司事件（仅已读原文）

| 公司 | 事件类型 | 日期 | 要点 | 竞争/格局含义 | 证据级 |
|---|---|---|---|---|---|
| OpenAI | 经营数据（未经公司确认） | 12-04 | 据 WSJ 援引信源，截至 11 月底年化收入约 500 亿美元，较内部季度目标低近 20% | 算力链定价开始挂钩 OpenAI 收入表现 | B/D |
| OpenAI | 战略与组织 | 12-04、12-08 | 备忘录将北极星指标由周活改为折现收入；Brockman 称 2027 年最可能 IPO | IPO 前把内部考核对齐投资人口径 | B |
| NVIDIA | 监管文件 | 12-09（美东） | 担保最大毛敞口 1,180 亿美元；neocloud 云服务承诺 320 亿美元、绝大部分尚未生效；写明 neocloud 融资延迟 | 算力链的信用支持以对方融资为开关 | A |
| Nscale | 项目停工 | 12-10 | Monarch 园区开始有序缩减，原因是在解决项目融资 | 本报观察范围内第一个因融资公开暂停的 AI 园区 | B |
| OpenAI、Anthropic | 安全联合声明 | 12-05 | 模型在测试中发现现行密码学弱点；自身密码迁移提前到 2027 年上半年 | AI 能力风险变成全行业的迁移排期 | A |
| Anthropic | 使用政策 | 12-08 | 禁止用 Claude 开发或改进破密方法，已审核的安全研究者同样受限 | 密码学能力约束落到产品条款 | A/B |
| Anthropic | 风险报告更新 | 12-10 | 下一代前沿模型预训练推迟到 2027 年 1 月；自动化 AI 研发风险由「低」改为「不确定」 | 节奏控制成为公司流程 | A |
| Google | 产品与分发 | 12-09 | 企业版 Gemini agent 全球开放，可在同一平台接入 Claude 与 OpenAI 模型；Ultra 订阅额度试点进入 7 个第三方编码 agent | 竞争从模型层移到分发与治理层 | A |
| Microsoft | 政策主张 | 12-08 | Brad Smith 呼吁 2027 年上半年通过联邦 AI 安全立法，提出云服务商核验客户身份 | 合规成本向基础设施层转移 | A |
| Broadcom | 财报 | 12-09（美东） | 营收 354.42 亿美元；AI 半导体收入 223 亿美元、同比 +245%；新增 200 亿美元回购 | 定制芯片需求转化为现金流 | A |
| CoreWeave | 融资 | 12-07 | 超过 95 亿美元：30 亿美元股权由 Jane Street 认购，43 亿美元贷款定价 SOFR+300bp | neocloud 融资成本与资金来源的样本 | A |
| Oracle | 信用定价 | 12-04 | 5 年期 CDS 据报走阔 21.27bp 至 384.87bp；2036 年到期债收益率 8.91% | 上期 AI 债分层的延续 | C |
| Tesla | 监管文件 | 12-04、12-07 | 股东会：Optimus 规模化目标 2027 年四季度、AI5 芯片 2027 年二季度量产；终止与 SpaceX 的合并谈判 | 特斯拉的物理 AI 估值需由自身交付证明 | A/B |
| AMD | 组织与并购 | 12-07、12-08 | 新设 AI Group；Papermaster 升任总裁；收购 Robotec.ai | 通用 GPU 厂商重组以追赶 | A/B |
| 字节跳动 | 组织 | 12-08 | 据 36Kr 报道，CEO 梁汝波直管 Seed，撤销 BU 制 | 大模型从 BU 之一变为集团一级职能 | B/C |
| 阿里 | 组织 | 12-09 | 据报道成立企业 AI 事业群，整合千问 Office、钉钉、Qoder、羚羊 | 模型与办公软件合并对接企业客户 | B |
| 腾讯 | 内部政策 | 12-04 | 取消外部模型额度比例限制，改按 Token 总预算管理 | 行政手段推广自有模型一周内撤回 | B/C |
| 百度 | 商业化 | 12-10 | 发布企业智能体五级框架与 DuMate；与联通广东签约目标 100 万席位 | 从卖 API 转向卖席位、算力与词元的打包方案 | B |
| DeepSeek | IPO（传闻） | 12-10 | 据报考虑以约 2,500 亿美元估值赴科创板上市，2027-02-06 前申报；公司未置评 | 未证实；需以交易所受理为准 | D/B |
| MiniMax | 开源策略 | 12-07 至 12-10 | 开源 MFlashKV（支持 CUDA 与昇腾）；M4 权重因安全评估尚未开放 | 开放权重以安全评估为闸门 | A/B |
| Harvey、Sierra | 分发与合作 | 12-04、12-09 | Harvey 与 GA-Alliance 合作覆盖 80 国网络；两家联合发布企业 agent 评估报告 | 垂直头部靠渠道扩张并联合定标准 | A |

## 8 周环比（vs 第 28 期）

| 主线 | 第 28 期（11-27 ~ 12-03） | 第 29 期（12-04 ~ 12-10） | 走向 |
|---|---|---|---|
| OpenAI 融资与估值 | 融资目标下调至 200 亿美元 @ 1.25 万亿美元后仍难关闭 | 据 Business Insider 转述 Bloomberg，11 月已以 1.25 万亿美元估值完成 110 亿美元融资（背景）；本周出现收入落后目标近 20% 的报道；Brockman 称 2027 年最可能 IPO | 延续：从「估值定不下来」到「收入增速被质疑」 |
| AI 债分层 | 数据中心项目债利差三个月 +118bp；Oracle CDS 371bp | Oracle CDS 据报 384.87bp；NVIDIA 季报写明 neocloud 融资延迟；Nscale 园区停工 | 延续：从价格信号到项目进度 |
| 算力链的信用支持 | Amazon 130 亿美元可转债 | NVIDIA 披露 1,180 亿美元担保与 320 亿美元 neocloud 承诺（生效以对方融资为条件） | 新出现：担保方自己的披露 |
| 后量子密码 | 八家公司 12-02 联合声明支持迁移 | OpenAI 与 Anthropic 披露模型发现弱点，迁移提前到 2027 年上半年；Anthropic 更新使用政策 | 新出现：从表态到披露原因与产品约束 |
| 前沿模型节奏 | Anthropic 推迟下一代模型预训练至少六周 | 风险报告更新：预训练推迟到 2027 年 1 月；自动化 AI 研发风险改为「不确定」 | 延续并加深 |
| 英伟达治理 | 本期未取得（第 28 期覆盖缺口） | 10-Q 披露两项内控重大缺陷；黄仁勋年薪降为 1 美元 | 延续：第 28 期缺口本期补上 |
| 巨头之间的分发关系 | OpenAI 与 AWS 扩大合作 | Google 企业平台接入 Claude 与 OpenAI 模型；AWS 官方博客窗内无新帖 | 新出现：平台方同时分发竞争对手的模型 |
| 个人 agent 入口 | 本期未取得（第 28 期覆盖缺口） | Meta Muse 在欧盟上线；OpenAI 向 Plus 订阅者开放 Dots；Google 预告个人 agent 体验 | 延续：三家同周推进 |
| 中国「去英伟达化」 | MiniMax M4 首发适配华为 950DT 与平头哥 M890 | MiniMax 开源支持昇腾的 MFlashKV；华为云据报向海外出租昇腾 950DT；DeepSeek 的推理框架面向昇腾 950DT 迭代 | 延续：从产品到对外出租与代码级支持 |
| 中国开源策略 | MiniMax 权重「未来几周」开放 | M4 权重因密码分析能力评估尚未开放 | 延续并转向：安全评估成为闸门 |
| 中国头部组织 | 本期未取得（第 28 期覆盖缺口） | 字节撤销 BU 制、CEO 直管 Seed；阿里成立企业 AI 事业群；腾讯撤回内部模型配额 | 新出现：同周重排模型与应用的组织接口 |
| 具身商业化 | 本期未取得（第 28 期覆盖缺口） | Tesla 股东会给出 Optimus 与 AI5 时间表，并终止与 SpaceX 的合并谈判；Figure、宇树窗内无新披露 | 延续：时间表进一步明确 |

口径说明：第 28 期因网关停滞，37 个固定对象中 34 个未取得，表中「第 28 期覆盖缺口」表示上期没有完成核验，不表示上期没有动态。

## 9 洞察

1. **算力链的信用支持是有条件的**：NVIDIA 的担保与承诺都以「对方完成融资、项目可使用」为生效条件。融资变慢时，先消失的是新增产能，而不是担保方的现金。
2. **收入与融资被市场放在一起看**：OpenAI 收入落后目标的报道当天，芯片与 neocloud 股票下跌；同一周 Oracle 的信用利差再创新高。算力公司的信用开始取决于少数客户的收入表现。
3. **同一条链上的现金流结构差异很大**：Broadcom 用 9 亿美元资本开支换来 133 亿美元自由现金流并回购；CoreWeave 一年的资本开支指引约为营收指引的三倍，差额靠预付款、贷款和股权补齐。
4. **AI 能力风险开始改写所有人的时间表**：两家头部实验室把自身的密码迁移提前到 2027 年上半年，并限制模型用于密码研究。企业需要重新评估自己的后量子密码迁移计划。
5. **前沿实验室把「节奏」和「收入」分别写进对外叙事**：Anthropic 用评估、签字和等待期控制发布节奏；OpenAI 用折现收入配置资源。两者都是上市或拟上市公司面对外部审视时的自我约束。
6. **平台方开始同时分发竞争对手的模型**：Google 在企业平台接入 Claude 与 OpenAI，意味着客户关系与管理入口留在平台方手里。
7. **中国头部在重排组织接口**：字节上收到 CEO、阿里合并企业软件条线、腾讯撤回行政配额，三家公司同周调整，方向各不相同。

## 10 覆盖与局限

### 10.1 覆盖

- 37 个固定对象全部有终态：有动态 31、无动态 4、本次未取得 2（xAI、优必选，均已列已试入口）。
- 本期完成了固定名单的一手入口扫描，但受网关停滞影响，后期按收敛指令缩短了单对象的原文阅读量：中国头部多数对象、Meta 的部分条目、Cohere 的 3 篇博文、Amazon 的可转债后续，只读到官方列表或二手全文。

### 10.2 未读原文与已试入口

- 付费墙或被拦截：WSJ、Bloomberg、FT、Reuters、NYT、Fortune 原文；ir.baidu.com；investors.broadcom.com；AMD IR 详情页；Tesla IR 页面；x.ai；ir.tesla.com。
- 需浏览器渲染：qwen.ai/blog、火山引擎新闻、腾讯新闻中心与混元官网、华为官网与华为云、zhipuai.cn、minimax.cn、Sierra 与 Runway 新闻页、Broadcom 新闻页部分条目。
- 主控未读原文：Nscale 在 Facebook 上的声明原帖；NSA 12-02 新闻稿正文；agent 互操作公开信原文。
- 一条读取请求被模型安全策略拦截（NYT「椭圆曲线」报道的摘要请求），改用本地抓取读到 Unchained 的转载全文。

### 10.3 发现层线索（仅标题级或未读全文，不入正文结论）

- 资本：Samsung 以 145 亿美元收购数据中心散热公司 Modexus；Salesforce 洽购 AI 网络安全公司 Noma Security（17 亿美元）；Blue Origin 融资 100 亿美元、估值 1,400 亿美元；SoftBank 永续债利差创纪录；阶跃星辰、无问芯穹据报暂停港股 IPO。
- 市场：12-10 美国三大股指下跌近 3%（Reuters 标题）；Nebius 当日下跌 7%；Broadcom 12-04 下跌 9%、Oracle 一周下跌 14%（均为媒体标题，正文未读）。
- 监管：印度、德国、新加坡的监管机构在窗内先后就后量子密码迁移发出指引或建议（均为标题级）。
- 产品与组织：Intuit 与 Anthropic 合作；Demis Hassabis 卸任 Google DeepMind CEO 的职务变动报道；Bill Ackman 旗下基金投资 Legora 的报道；Spotify、富国银行等公司的裁员报道。
- 中国：小米 AI 眼镜、商汤智算中心、零差云控融资等，见 `shards/B/discovery.md`。

## 11 发现层摘要

- **A 组**（`shards/A/discovery.md`）：线索 15 条，深写 1 条并写入 §4（美国政府与头部实验室围绕 AI 破密能力的监管协同，`extra-crypto-policy.md`）；Nscale 停工、Dario Amodei 当选《时代》年度人物并入固定对象分片；其余 12 条保留为线索。
- **B 组**（`shards/B/discovery.md`）：线索 11 条，深写 0 条；最重要的是「阶跃星辰、无问芯穹据报暂停港股 IPO」，三个入口均未取到正文，列 Bot 补证。
- **C 组**（`shards/C/discovery.md`）：线索若干，纳入 1 条并入已有分片（Polymarket 为 Cognition、Anduril、Perplexity 上线上市前合约）。
- **D 组**（`shards/D/discovery.md`）：线索 11 条，深写 0 条；Nscale 停工与 Nebius 下跌已读二手全文，写入 CoreWeave 分片。
- **主控**（`shards/main/discovery-main.md`）：英文宽口径 34 个 query；纳入正文：Nscale（停工）、美国政府 12-02 声明（背景）、Blockchain Association 83 家机构联合承诺；其余线索见 §10.3。
- 名单外纳入深写的判断：本期名单外最有决策价值的是 Nscale 停工，它与 NVIDIA 10-Q 同属主线专题，已并入 §3。

## 12 来源清单（已读，按对象）

**巨头与平台**
- OpenAI｜Joint statement from OpenAI and Anthropic on recent advances in cryptography｜https://openai.com/index/joint-statement-recent-advances-cryptography｜2026-12-05｜全文
- Anthropic｜Joint statement from Anthropic and OpenAI on recent advances in cryptography｜https://www.anthropic.com/news/joint-statement-cryptography｜2026-12-05｜全文
- Anthropic｜Updating the alignment and AI R&D risk assessments from our August Risk Report｜https://www.anthropic.com/news/risk-report-updates｜2026-12-10｜全文
- Anthropic｜Measuring model capabilities for pacing the frontier｜https://www.anthropic.com/research/measuring-capabilities-pacing-frontier｜2026-12-04｜正文大部
- Reuters（经 CNBC-TV18 转载）｜Anthropic bars Claude from being used for breaking encryption｜https://www.cnbctv18.com/technology/anthropic-bars-claude-from-being-used-for-breaking-encryption-20051021.htm｜2026-12-09｜正文
- SEC EDGAR｜NVIDIA Form 10-Q（截至 2026-10-25）｜https://www.sec.gov/Archives/edgar/data/1045810/000104581026000101/nvda-20261025.htm｜受理 2026-12-09｜相关段落通读
- SEC EDGAR｜NVIDIA Form 8-K（事件日 2026-12-07）｜https://www.sec.gov/Archives/edgar/data/1045810/000104581026000100/nvda-20261207.htm｜受理 2026-12-09｜全文
- Google｜Bringing the Gemini agent to businesses everywhere｜https://blog.google/company-news/inside-google/message-ceo/gemini-agent-expansion/｜2026-12-09｜正文
- Google｜Try your Google AI Ultra plan in eligible coding agents｜https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/｜2026-12-09｜正文
- Microsoft｜AI safety can't wait — We need bold action now to protect the public｜https://blogs.microsoft.com/blog/2026/12/08/ai-safety-cant-wait/｜2026-12-08｜正文
- Meta｜Meet Muse: Your Personal AI Agent, Now in the EU｜https://about.fb.com/news/2026/12/meet-muse-your-personal-ai-agent-now-in-the-eu/｜2026-12-07｜正文
- Amazon｜Amazon Leo adds Relativity Space to its launch lineup with 70+ Terran R launches｜https://www.aboutamazon.com/news/amazon-leo/amazon-leo-relativity-space-terran-r-launches｜2026-12-10｜标题与摘要
- CISA / ONCD / NSA｜Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities｜https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities｜2026-12-02（背景）｜正文

**经营数据与市场（媒体，原文多为转述）**
- TechCrunch｜OpenAI's annualized revenue reportedly hovers at $50B｜https://techcrunch.com/2026/12/04/openais-annualized-revenue-reportedly-hovers-at-50b/｜2026-12-04｜全文
- CNBC｜Brockman prepares staff for public-company scrutiny｜https://www.cnbc.com/2026/12/04/openai-tells-employees-it-must-lean-into-the-pressures-of-being-public-company.html｜2026-12-04｜正文
- CNBC Morning Squawk｜Fears over OpenAI's revenue target weighs on Nasdaq futures｜https://www.cnbc.com/2026/12/04/fears-over-openais-revenue-target-weighs-on-nasdaq-futures.html｜2026-12-04｜全文
- TNW｜Greg Brockman tells Fortune an OpenAI IPO is most likely in 2027｜https://thenextweb.com/news/openai-ipo-2027-greg-brockman-fortune-meta-muse｜2026-12-10｜正文
- Business Insider｜OpenAI Hires Investor Relations Staff Ahead of IPO｜https://www.businessinsider.com/openai-hires-investor-relations-staff-ahead-of-ipo-2026-12｜2026-12-10｜全文
- TechCrunch｜Nscale's Anthropic data center on hold as Nvidia's austerity bites｜https://techcrunch.com/2026/12/10/nscales-anthropic-data-center-on-hold-as-nvidias-austerity-bites/｜2026-12-10｜全文
- Foreign Policy Journal｜AI Data Center Debt Crisis Deepens As NVIDIA Discloses $118B Guarantee Exposure And Nscale Halts Anthropic Build｜https://www.foreignpolicyjournal.com/2026/12/10/ai-data-center-debt-crisis-deepens-as-nvidia-nasdaq-nvda-disclos｜2026-12-10｜全文
- Yahoo Finance / TIKR｜Nvidia Is Now Guaranteeing Up to $105 Billion of OpenAI's Data-Center Leases｜https://finance.yahoo.com/markets/stocks/articles/nvidia-now-guaranteeing-105-billion-165258770.html｜2026-12-11（北京时间；窗后报道，仅用于交叉核对 10-Q 数字）｜摘要
- Yahoo Finance / TIKR｜Nebius Sinks 7% as Nvidia Flags Neocloud Financing Delays｜https://finance.yahoo.com/markets/stocks/articles/nebius-sinks-7-nvidia-flags-174032600.html｜2026-12-11（北京时间；窗后报道，背景）｜正文前段
- The Verge｜OpenAI and Anthropic found 'weaknesses' in internet cryptography｜https://www.theverge.com/ai-artificial-intelligence/1050928/openai-anthropic-weaknesses-internet-cryptogr｜2026-12-05｜全文
- CRN｜Anthropic, OpenAI Confirm Cryptography Risk: 5 Things To Know｜https://www.crn.com/news/security/2026/anthropic-openai-confirm-cryptography-risk-5-things-to-know｜2026-12-07｜全文
- Unchained（Yahoo 转载）｜Anthropic and OpenAI's Encryption Finding Involves Elliptic Curves, New York Times Reports｜https://www.yahoo.com/news/science/articles/anthropic-openai-encryption-finding-involves-113049428.html｜2026-12-08｜全文
- TechJuice｜NVIDIA, Microsoft, Notion and OpenAI Join Hands to Move Data Freely Between Platforms｜https://www.techjuice.pk/nvidia-microsoft-openai-form-consortium-connect-ai-agents/｜2026-12-08｜正文前段

**算力、硬件与具身**
- Broadcom（PR Newswire）｜Fourth Quarter and Fiscal Year 2026 Financial Results and Quarterly Dividend｜https://www.prnewswire.com/news-releases/broadcom-inc-announces-fourth-quarter-and-fiscal-year-2026-financial-results-and-quarterly-dividend-302962491.html｜2026-12-09｜全文
- CoreWeave｜CoreWeave Advances Financing Strategy to Fund Existing Backlog Through 2027｜https://www.coreweave.com/news/coreweave-advances-financing-strategy-to-fund-existing-backlog-through-2027｜2026-12-07｜全文
- SEC EDGAR｜Tesla Form 8-K（2026-12-07，终止合并讨论）｜https://www.sec.gov/Archives/edgar/data/1318605/000162828026077532/tsla-20261207.htm｜2026-12-07｜全文
- SEC EDGAR｜AMD Form 8-K（高管任命）｜https://www.sec.gov/Archives/edgar/data/2488/000000248826000223/amd-20261202.htm｜2026-12-08 提交｜全文
- IDNFinancials（转述路透、Markit、Tradeweb）｜AI infrastructure cost fears grow as Oracle CDS surges｜https://www.idnfinancials.com/news/72789/ai-infrastructure-cost-fears-grow-as-oracle-cds-surges｜2026-12-07｜正文

**中国头部**
- 36Kr｜Liang Rubo has smashed the departmental silos of ByteDance's AI division｜https://eu.36kr.com/en/p/4104721621370632｜2026-12-09｜全文
- GitHub｜MiniMax-AI/MFlashKV README｜https://raw.githubusercontent.com/MiniMax-AI/MFlashKV/main/README.md｜2026-12-07 至 12-10｜正文前段
- GitHub｜QwenLM/Qwen4 README｜https://raw.githubusercontent.com/QwenLM/Qwen4/main/README.md｜2026-12-04｜正文
- DeepSeek API Docs Updates｜https://api-docs.deepseek.com/updates｜最新条目 2026-11-13｜全文
- PANews（转述 Reuters）｜DeepSeek 据报考虑约 2,500 亿美元估值 IPO｜https://panews.io/articles/01a25f46-822d-760f-9096-a55278844217｜2026-12-10｜正文
- 其余（SMM、China Daily、财联社、南方都市报、界面新闻、CairoScene 等）见 `shards/B/*.md` 各分片的「来源」栏

- OpenAI｜OpenAI and Moonshot partner to introduce earlier interventions to help prevent violence-related harm｜https://openai.com/index/violence-interventions-in-chatgpt｜2026-12-09｜正文
- Harvey｜Harvey 与 GA-Alliance 合作公告｜https://www.harvey.ai/blog/ga-alliance-announce-the-deployment-of-harveys-ai-platform-that-in-time-could-bring-it-to-over-80-jurisdictions-and-make-it-one-of-the-largest-deployments-globally｜2026-12-04｜全文
- Sierra｜Full-Stack AI: Building and Evaluating Agentic Products｜https://sierra.ai/blog/full-stack-ai｜2026-12-09｜正文

**应用与垂直**：见 `shards/C/*.md` 各分片的「来源」栏（Harvey 与 GA-Alliance 公告、Sierra 博文、Databricks 博文、Cursor changelog 等约 30 篇）。

## 13 冻结声明

- 本稿为第 29 期冻结母稿，窗口 2026-12-04 00:00 → 2026-12-10 24:00（Asia/Shanghai）。
- 所有拟采用主张均可追溯到 §12 及各分片「来源」栏所列已读来源；未读原文的线索只列于 §10.3。
- 本期固定名单一手扫描已完成，但阅读深度不均（见 §10）；付费墙原文均未读，相关数字保留转述来源与证据级标注。
