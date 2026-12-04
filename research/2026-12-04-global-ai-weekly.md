# 全球 AI 动态周报 · 第 28 期（母稿·冻结）

- 运行日：2026-12-04（周五，Asia/Shanghai）
- 本期窗口：**2026-11-27 00:00 → 2026-12-03 24:00**（Asia/Shanghai；等价 UTC 2026-11-26 16:00 → 2026-12-03 16:00）
- 期号：第 28 期（上期第 27 期，运行日 2026-11-27）
- 读者：公司战略观察者 / 投资人（R1 主责，R4 协同）
- **本期状态说明**：本研究阶段遭遇模型网关长时间无响应，四个并行研究组两次停滞、未能完成固定名单逐对象一手扫面（详见 §9 与 `status.md`）。本稿只采用**主控或分组实际打开过原文**的内容；其余对象如实记「本次未取得」。发现层线索（仅标题级）单列于 §9.3，不进入正文结论。**研究准出：PASS（有局限，覆盖显著不足）**。

## 本期一句话主线

**公开市场拿到了定价权**：Anthropic 上市第四天破发（11-24 收 81.91 美元），一周后反弹 34%；同一周，OpenAI 传已把融资目标从 300 亿美元、至少 1.4 万亿美元估值砍到 200 亿美元、1.25 万亿美元，仍然难产；Amazon 为 AI 资本开支发行 130 亿美元可转债；AI 相关债券遭抛售，数据中心项目债利差三个月走阔的中位数是云厂商的 6 倍以上。上期问的是「谁为资本循环付息」，本期是**公开价格开始反过来约束私募估值与债券定价**。

## 1 覆盖统计（如实口径）

- 固定名单：37 个对象（A 8 + B 9 + C 12 + D 8）。
- **有动态且已读原文：3 个**（MiniMax、Oracle、OpenAI——OpenAI 仅主控读了 3 篇官方博文，A 组扫面未完成）。
- **本次未取得：34 个**（分组一手扫面中断；主控发现层仅得标题级线索，未读原文）。已试入口统一为：①分组官方入口扫面（因网关停滞中断）；②主控 `scripts/gnews.py`（Google News RSS + Bing News RSS）发现层，仅标题级。逐行终态见 §5。
- 名单外：主控发现层去重后英文约 740 条、中文约 340 条窗内标题线索，**均未读原文**，列于 §9.3 供下期或 Bot 补证。
- 独立来源 URL（已读）：约 14 个，见 §10。

## 2 本期要点（TOP5）

### TOP1｜公开市场给私募定价：Anthropic 破发后一周反弹 34%，OpenAI 融资缩水三分之一仍难产

Anthropic（ANT）11-24 收 81.91 美元、跌破 83 美元发行价；12-02 午后报 109.92 美元，**一周上涨 34%**，上市以来区间为 73.85 至 115.10 美元；12-01 收 110.76 美元、涨 4.05%，为上市以来最高收盘。卖方一致目标价 131.09 美元，CME 计划 12-21 推出 Anthropic 股票期货。（24/7 Wall St 12-02，B；行情为盘中/收盘口径，未取行情终端复核）

同一周，据 FT 12-01 报道（TNW 转述，OpenAI 未公开置评）：OpenAI 9 月启动本轮时目标为 **300 亿美元、估值至少 1.4 万亿美元**；需求疲弱后于 10 月底下调为 **200 亿美元、1.25 万亿美元**，认购意愿仍远低于以往几轮。11 月初首次关账约 110 亿美元，SoftBank 与阿布扎比 MGX 在列。对照其 3 月以 8,520 亿美元估值完成的创纪录 1,220 亿美元轮，以及 9 月还在讨论的 1.5 万亿美元私募轮——**Anthropic 的公开价格成了 OpenAI 私募估值的上限参照**。一位同时投资两家的投资人对 FT 说：「Anthropic IPO 最大的输家是 OpenAI。」

机制：私募估值原本没有逐日可比价格；Anthropic 上市后，市场每天给「前沿实验室」出一个价。当 ANT 一度破发，投资人便能直接质问 1.25 万亿美元是否合理。含义：一级市场的「对标折价」第一次被一个公开标尺压住；对其他等待融资的 AI 公司，定价锚从「上一轮」变成「Anthropic 的当日市值」。

附带一条治理信号：Anthropic CFO Krishna Rao 11-27 以 1.299 美元行权后出售约 **7,520 万美元**股票（83 万股 Class A，均价约 90.60 美元），Form 4 于 12-01 被受理；招股书允许非创始人董事与高管自首个交易日起出售至多 10% 的锁定证券。约 3 亿股将在 12-15 解锁。（24/7 Wall St 12-02，B；Form 4 原文本次未读）

### TOP2｜Amazon 发行 130 亿美元可转债，AI 债券遭抛售：数据中心项目债利差走阔 118bp

Amazon 12-01 宣布、12-02 定价发行 **130 亿美元 2030 年 1 月 15 日到期的可转换优先票据**：票息 **0.75%**、每年付息两次，转股价约 **341.23 美元**、较 12-01 收盘价溢价 **30%**；初始购买人可再购 20 亿美元（合计至多 150 亿美元）；约 13.9 亿美元用于对冲以限制稀释；预计 12-04 交割。背景是：过去 12 个月自由现金流为 **-424 亿美元**（上年同期为流入 148 亿），2026 年现金资本开支约 **2,200 亿美元**；此前 2026 年已发约 970 亿美元普通债、9 月提取 175 亿美元银行贷款，并安排约 800 亿美元设备抵押融资。这是 Amazon 自互联网泡沫期以来首次使用可转债。（Hürriyet Daily News 12-02、24/7 Wall St via Yahoo 12-02，B；Amazon 新闻稿与 8-K 原文本次未读）

债市同时在重新定价。Reuters 12-02 分析 LSEG 数据（110 只 2029–2033 年到期债券）：三个月内，**数据中心项目债利差中位数走阔 118 个基点**，大型云公司 18 个基点、芯片厂商 30 个基点；Oracle 走阔 178 个基点，而 Alphabet、Amazon、Meta、Microsoft 为 15 个基点。Oracle 5 年期 CDS 报道口径升至 **371bp** 的纪录（上期 355.68bp）。（Reuters via The News 12-02、Yahoo/Barchart 12-03，B）

机制：同样是「AI 债」，市场按**现金流由谁兜底**分层——有多元化经营现金流的大厂只多付十几个基点；靠单一项目未来租金或单一客户付款还本的项目债与 Oracle，要多付一百多个基点。Amazon 用 0.75% 票息的可转债融资，等于让投资者以「股价涨过 30% 溢价」来换取低息，把部分融资成本从利息搬到股权。含义：资本成本的分化从上期的「CoreWeave 18% vs 7%」扩展到整个数据中心债板块；对依赖项目融资的算力建设方，门槛在利率而不在订单。

### TOP3｜前沿实验室自己踩刹车：Anthropic 推迟下一代模型预训练至少六周

Anthropic CEO Dario Amodei 11-30 发表文章《We Must Pace the Frontier, Part 2》（据 GCN 12-03 转述，原文本次未读，B）：下一代前沿 Claude 模型的**预训练从 11 月推迟到 1 月、至少六周**，理由是争取时间改进模型权重安全防护与对齐质量；已把 **100 多名**从事强化学习、预训练与推理的技术人员调往对齐、安全、监测与防护岗位；在滥用分类器改进之前，**暂停新前沿模型的公开发布**，并限制某一前沿模型的全面内部部署。文章称延迟并非针对具体安全事件；当前在售模型不受影响。

同周，OpenAI 12-02 与 Amazon、Anthropic、Apple、Cloudflare、Google、Microsoft、Oracle 发表**向后量子密码迁移的联合声明**，支持美国政府关于尽快迁移到 NIST 后量子密码标准的指引（A，OpenAI 官网全文）。OpenAI 12-02 另发布研究报告《The demand for frontier intelligence》：4 月 20 日至 11 月 22 日，企业用户人均每周对大型推理模型的请求量增长 **3.5 倍**，整体模型请求增长 1.4 倍（A，公司自报数据）。

机制与含义：实验室把「发布节奏」当成风险管理工具——用延迟发布换安全验证时间。对竞争，这给对手留出窗口；对客户，意味着「下一个模型何时到」从路线图承诺变成条件性事项。本条的证据边界：Amodei 原文与 OpenAI 11-30《People must remain in control of the future》均未读到全文，只作限述。

### TOP4｜re:Invent：AWS 与 OpenAI 扩大合作，自研芯片推向「训练+推理」双轨

OpenAI 12-01 官宣与 AWS 扩大合作（A）：Cyber 模型上架 Amazon Bedrock（GPT‑6 Cyber 经由 Daybreak Red、GPT‑6 Sol 与 GPT‑6 Luna 经由 Daybreak Blue），GPT‑6.2 Cyber「即将」登陆 Bedrock；面向关键服务行业的合格 AWS 客户提供**由 OpenAI 出资、总额至多 2,500 万美元**的 AWS 额度（每客户 5 万美元，2027-03-31 前有效），例如 JPMorgan Chase 用 OpenAI Cyber 模型在 Bedrock 上做红队与渗透测试；AWS Continuum for code vulnerabilities 正式可用；Amazon Bedrock Managed Agents for OpenAI 公测。OpenAI 称，上架 Bedrock 不到 6 个月，其模型「增速超过任何其他提供商」。上月起企业可通过 AWS Marketplace 采购 ChatGPT Enterprise。

AWS 新闻博客《AWS builds for more ambitious agents》（re:Invent 周，页面日期本次未抓取，A/待核日期）：推出 **Trn3SR** 服务器系统，搭载为推理设计的新芯片 **Trainium3SR**，与 Trainium3 分工——Trainium3 处理输入、Trn3SR 加速生成；**Trainium4** 将提供更高算力与能效，UltraServers 预计 **2027 年下半年**投产；AWS 称拥有全球最大的 NVIDIA GPU 集群，并计划 **2027 与 2028 年再部署 200 万颗**；新 EC2 P7‑VeraRubin UltraServers 同时支持训练与推理。

机制：云厂商用「自研推理芯片 + 继续采购 NVIDIA」的组合压低推理成本，同时把模型方（OpenAI）的模型与自己出资的额度绑定进自家云。含义：模型公司与云的关系从「卖算力」变为「共同补贴客户」；AWS 自研芯片的对手不只是 NVIDIA，也包括其他云。

### TOP5｜MiniMax M4：把旗舰模型做成「国产芯片上能跑」的产品

MiniMax 12-03 发布旗舰 **M4**（官方博客，A）：2.74 万亿总参数、每 Token 激活 660 亿、支持百万 Token 上下文的原生多模态模型。官方称 M4 可充分利用国产芯片，首发适配**华为 950DT 与平头哥真武 M890 超节点**；在 950DT 上部署的 M4，吞吐是「GB300 上部署的 Kimi‑K3.1」的 3 倍（100 TPS 输出口径，公司自报），而 950DT 的 HBM 容量与算力分别只有 GB300 的 50% 与 13%。国内 API 定价每百万 Token 输入 5 元、输出 20 元；海外输入 0.8 美元、输出 3.1 美元。权重将在内部与第三方安全评测后、「未来几周内」开放；公开发售版削弱网络攻击能力，另向合规安全研究机构提供 Cyber 版本。当日港股收涨 19%（TNW 转 Bloomberg，B）。

机制：M4 在设计阶段就以「跨芯片高效运行」为目标——68 个注意力层采用新的稀疏注意力，把每 Token 的 KV 缓存占用降到约四分之一，这才让 HBM 与算力都较小的国产芯片也能跑出高吞吐。含义：上期「去英伟达化」还是创始人口头表态，本期变成有参数、有价格、有吞吐对比的可采购产品；「开源」则从全量开放转向分级开放。

## 3 主线专题：公开市场如何把价格传回私募与债市

### 3.1 三条传导链

1. **IPO 标尺 → 私募估值**。Anthropic 提供了前沿实验室的每日公开价格。OpenAI 本轮从「300 亿美元 @ ≥1.4 万亿」降到「200 亿美元 @ 1.25 万亿」仍难关闭，FT 受访投资人直接把原因指向 Anthropic 的上市表现。这是上期「一级与二级定价背离」的后续：背离没有以私募降价到二级水平收场，而是以**私募募不满**收场（目前）。
2. **债券持有人 → 项目融资成本**。Reuters 的 LSEG 样本显示，数据中心项目债与超大规模云厂债的利差变动相差 100 个基点以上。上期是 CDS 与个券收益率的点状信号（CoreWeave、Oracle）；本期是板块性的中位数分化，并且 Oracle 作为「债务远高于现金流」的超大规模厂商，被市场归入项目一侧（178bp）。
3. **现金流缺口 → 融资工具创新**。Amazon 在自由现金流转负、资本开支约 2,200 亿美元的条件下，选择 0.75% 票息、30% 溢价的普通可转债，并出资约 13.9 亿美元做上限对冲。其效果是以「潜在股权稀释」换「低息」，不立刻抬高利息支出。

### 3.2 反证与未决点

- Anthropic 的大幅反弹说明公开市场并未整体否定前沿实验室；被质疑的是「没有公开价格的那一家该值多少」。
- OpenAI 融资信息全部来自 FT 未具名信源，公司未置评；本轮仍在进行，结果未定。
- Amazon 可转债的订单簿与最终规模（是否行使 20 亿美元追加额）在交割日（12-04，窗外）才确定。

### 3.3 局限

- FT、Bloomberg 原文付费墙未读；Anthropic Form 4、Amazon 新闻稿与 8-K 原文未读。
- 行情为媒体口径的收盘/盘中价，未取行情终端；12-03 的「历史新高」只有标题级线索，未读原文，正文不采用具体价位。
- Anthropic 反弹的驱动因素（分析师评级、指数纳入预期等）只有标题级线索，未写成结论。

## 4 竞争雷达（仅限已读原文）

- **资本**：见 §3。
- **巨头**：OpenAI×AWS（§2 TOP4）；OpenAI 需求报告（企业用户对推理模型的用量增长快于整体）；后量子密码联合声明（八家公司共同背书美国政府迁移指引）。
- **中国**：MiniMax M4（§2 TOP5）。其余中国对象本期未取得。
- **算力与信贷**：AWS Trainium3SR / Trainium4（§2 TOP4）；Oracle CDS 371bp（§2 TOP2）。

## 5 覆盖表（固定名单逐行终态）

| 组 | 对象 | 终态 | 说明与已试入口 |
|---|---|---|---|
| A | OpenAI | 有动态（主控补读） | 3 篇官方博文全文已读；A 组一手扫面未完成，产品/定价/融资官方口径未取 |
| A | Google DeepMind / Gemini | 本次未取得 | 已试：①A 组官网/RSS 扫面中断；②主控 RSS 发现层仅标题级 |
| A | Anthropic | 有动态（限述） | 市场与监管报道已读（媒体）；官网只读索引，Amodei 11-30 文章原文未读 |
| A | Meta AI | 本次未取得 | 同上两类入口 |
| A | Microsoft AI / Copilot / Azure AI | 本次未取得 | 同上 |
| A | Amazon / AWS AI | 有动态（主控补读） | 可转债（媒体全文）、AWS 新闻博客 1 篇；AWS 全量 re:Invent 公告未扫 |
| A | xAI | 本次未取得 | 同上 |
| A | NVIDIA | 本次未取得 | 同上；12-03 国会听证等仅标题级线索 |
| B | 阿里 / Qwen | 本次未取得 | B 组两次停滞；占位分片为空 |
| B | 字节 / 豆包 / 火山 | 本次未取得 | 同上 |
| B | 腾讯 / 混元 | 本次未取得 | 同上 |
| B | 百度 / 文心 | 本次未取得 | 同上 |
| B | 华为 / 昇腾 / 盘古 | 本次未取得 | 同上 |
| B | DeepSeek | 本次未取得 | 同上 |
| B | 智谱 | 本次未取得 | 同上 |
| B | 月之暗面 / Kimi | 本次未取得 | 同上 |
| B | MiniMax | 有动态 | 官方博客与 TNW 全文已读（`shards/B/minimax.md`） |
| C | Perplexity、Midjourney、Runway、Harvey、Sierra、Glean、Databricks、Cohere、Mistral、Scale、Cursor、Cognition（12 个） | 本次未取得 | C 组未落盘即停滞；主控 RSS 发现层仅标题级 |
| D | AMD、Broadcom、CoreWeave、Tesla Optimus、Figure、宇树、优必选（7 个） | 本次未取得 | D 组两次停滞；占位分片为空 |
| D | Oracle Cloud | 有动态 | CDS 与债务口径（媒体全文，`shards/D/oracle.md`） |
| 名单外 | — | 线索级 | 见 §9.3，均未读原文，不纳入正文 |

## 6 必出对比表｜本周公司事件（仅已读原文）

| 公司 | 事件类型 | 日期 | 要点 | 竞争/格局含义 | 证据级 |
|---|---|---|---|---|---|
| Anthropic | 二级市场 | 11-27~12-02 | 11-24 收 81.91 破发；12-02 午后 109.92，一周 +34%；区间 73.85–115.10；一致目标价 131.09 | 公开价格成为前沿实验室的估值标尺 | B |
| OpenAI | 融资（传闻/未具名） | 12-01 | 目标由 300 亿美元 @ ≥1.4 万亿降至 200 亿 @ 1.25 万亿，仍难关闭；11 月初首关约 110 亿 | 私募估值受 Anthropic 公开价格约束 | B |
| Anthropic | 内部人交易 | 11-27 | CFO 行权后售约 7,520 万美元（83 万股，均价约 90.60）；约 3 亿股 12-15 解锁 | 高管获 10% 锁定豁免；供给压力在后 | B |
| Amazon | 融资 | 12-01/02 | 130 亿美元 2030 年到期可转债，票息 0.75%，转股价约 341.23（溢价 30%），可追加 20 亿；TTM 自由现金流 -424 亿；2026 资本开支约 2,200 亿 | 以稀释换低息，AI 资本开支的第四条融资渠道 | B |
| AI 债券板块 | 信用定价 | 12-02 | 三个月利差变动：数据中心项目债中位 +118bp，云厂 +18bp，芯片 +30bp；Oracle +178bp | 市场按「谁兜底现金流」给 AI 债分层 | B |
| Oracle | 信用定价 | 12-01~03 | 5 年期 CDS 报道口径 371bp（上期 355.68bp） | Oracle 被归入项目一侧定价 | B |
| Anthropic | 战略/安全 | 11-30 | 下一代模型预训练推迟至少六周至 1 月；100 余名技术人员转岗；暂停新前沿模型公开发布 | 发布节奏成为风险管理工具 | B |
| OpenAI 等八家 | 安全联合声明 | 12-02 | 支持美国政府尽快迁移至 NIST 后量子密码标准的指引 | 模型能力外溢触发全行业安全动作 | A |
| OpenAI | 研究 | 12-02 | 企业用户人均每周对大型推理模型请求量 4-20 至 11-22 增长 3.5 倍，整体 1.4 倍 | 推理模型用量增速高于整体（公司自报） | A |
| OpenAI / AWS | 合作 | 12-01 | Cyber 模型上架 Bedrock；OpenAI 出资至多 2,500 万美元 AWS 额度；Bedrock Managed Agents for OpenAI 公测 | 模型方与云共同补贴客户 | A |
| AWS | 产品 | re:Invent 周（日期待核） | Trn3SR 系统与 Trainium3SR；Trainium4 UltraServers 预计 2027 下半年投产；2027–2028 再部署 200 万颗 NVIDIA GPU | 自研推理芯片与 NVIDIA 采购并行 | A |
| MiniMax | 产品/定价 | 12-03 | M4：2.74 万亿参数、激活 660 亿；适配华为 950DT 与平头哥 M890；国内 API 每百万 Token 输入 5 元、输出 20 元；当日港股 +19% | 「去英伟达化」从表态变为可采购产品 | A/B |

## 7 周环比（vs 第 27 期）

| 主线 | 第 27 期（11-20~26） | 第 28 期（11-27~12-03） | 走向 |
|---|---|---|---|
| Anthropic 上市 | 11-24 收 81.91 破发，11-25 盘中低 73.85 | 12-02 午后 109.92，一周 +34%；12-01 收 110.76 创上市以来新高 | 反转：破发后反弹 |
| 一级 vs 二级 | 一级仍在抬价（Databricks、Sierra、Cognition） | OpenAI 本轮目标下调三分之一后仍难关闭（FT） | 延续并收紧：背离以募不满呈现 |
| 信贷定价 | CoreWeave 债约 18%、CDS 1,314bp；Oracle CDS 355.68bp | 数据中心项目债利差三个月 +118bp vs 云厂 +18bp；Oracle CDS 371bp | 延续：从个券信号到板块分化 |
| 超大规模厂商融资 | Oracle 200 亿美元融资；行业发债预估 | Amazon 130 亿美元可转债，票息 0.75%；TTM 自由现金流 -424 亿美元 | 新出现：以稀释换低息 |
| 前沿模型 | 窗内无新前沿模型 | Anthropic 推迟下一代模型预训练至少六周、暂停新前沿模型公开发布 | 新出现：实验室主动放慢节奏 |
| 英伟达治理 | 黄仁勋复职；标普负面观察 | 本期未取得（12-03 参议院听证等仅标题级线索） | 缺口：待补证 |
| 中国「去英伟达化」 | 创始人表态与传闻 | MiniMax M4 官方首发适配华为 950DT、平头哥 M890 | 延续：从表态到产品 |
| 中国开源 | 百度、腾讯、智谱密集开源 | MiniMax M4 权重「未来几周」开放、分 Cyber 版本；DeepSeek 线索未读原文 | 延续并转向分级开放 |
| 个人 agent 入口战 | 小豆、豆包购物、千问 Go、Muse | 本期未取得 | 缺口：待补证 |

收束：上期的结论是「一级还在抬价，二级与信贷开始定价」；本期公开价格真的动了一级市场——OpenAI 的目标砍掉三分之一仍募不满。与此同时，债市把「AI 债」拆成有经营现金流兜底和没有的两类。下一个观察点是 OpenAI 本轮能否关闭、12-15 Anthropic 约 3 亿股解锁，以及各家的 2027 年资本开支指引。

## 8 洞察

1. **公开标尺的真正作用是设上限**：Anthropic 破发再反弹，说明市场并非不认可前沿实验室，而是不再接受「没有公开价格时按上一轮上浮」的定价方式。
2. **AI 债的分层标准是「现金流由谁兜底」**：同样是 AI 基建，云厂债与数据中心项目债的利差变动相差 100bp 以上；靠单一客户合同还款的借款人被归入后一类。
3. **融资工具本身成了竞争变量**：Amazon 用 0.75% 的可转债填补现金缺口；付不起这个票息、又没有股价溢价的借款人，只能接受更高的利差或放慢建设。
4. **发布节奏是战略变量**：Anthropic 用至少六周的延迟换安全验证，同时调走 100 多名推进前沿的工程师——这既是风险偏好，也是对竞争对手的让位。
5. **「国产芯片能跑旗舰模型」开始有可核样本**：MiniMax 给出了参数、价格与吞吐对比；但吞吐倍数为公司自报，采购决策前需第三方复测。

## 9 覆盖与局限

### 9.1 覆盖
- 固定名单 37 个对象全部有终态：有动态 3（其中 OpenAI、Amazon 为主控补读）、本次未取得 34。
- 本期研究未能完成「固定名单一手扫面」，原因见 `status.md`「运行异常记录」。

### 9.2 未取得与已试入口
- A、C 组：派出后近 5 小时未落盘，未回报；主控提醒后仍无分片。已试入口：分组官网/RSS 扫面（中断）、主控 RSS 发现层（标题级）。
- B、D 组：首次运行停滞，按规则续派一次后再次停滞。已落盘：`shards/B/minimax.md`、`shards/D/oracle.md`；其余为空占位。
- 付费墙/不可达：FT、Bloomberg、Reuters 原文（Reuters 用转载替代）、livemint、The Decoder（付费）、datacenterdynamics（403）。
- 主控未读原文：Amodei 11-30 文章、OpenAI 11-30 文章（抓取超时）、Anthropic Form 4、Amazon 新闻稿/8-K、AWS 博客发布日期。

### 9.3 发现层线索（仅标题级，D，均未读原文，不入正文）
- 治理：黄仁勋 12-03 出席参议院银行委员会听证；英伟达 11-30 起要求 neocloud 披露终端客户；商务部部长被委员会投票传唤。
- 资本：Baseten 融资 30 亿美元、估值 300 亿；Jeff Dean 创办的 Discovery Loop 种子轮 12 亿美元；TeraWulf 发债；Crux AI 的 TPU 贷款拟扩大；SEC 工作人员称 AI 数据中心债不属于 ABS；穆迪称 2027 年 AI 资本开支 1 万亿美元。
- 产品与战略：Meta 拟向 Crux AI 与 Google Cloud 租用 TPU（传 100 亿美元以上、375MW）；Meta 推出 Muse Charm 设备；Amazon 拟 2027 年末起对外销售 Trainium；Waymo 选用 AMD 芯片；OpenAI 洽购 Cowboy Labs；F5 拟 70 亿美元收购 Zenity。
- 中国：DeepSeek 发布 AI 系统性风险管理政策摘要并设开源门槛、开源昇腾推理代码；智谱传完成约 50 亿美元融资；月之暗面传以投前 500 亿美元寻求 Pre-IPO 轮；中国对腿式机器人实施出口管制；高盛首次覆盖宇树给「卖出」；央行行长谈 AI 企业融资支持体系。
- 组织：SAP 传裁员至少 1 万人；Business Insider 裁员约四分之一；Amazon 再裁数百人；Microsoft 6 万人买断方案。

## 10 来源清单（已读）

- OpenAI｜OpenAI and AWS expand partnership at re:Invent｜https://openai.com/index/openai-aws-reinvent-2026/｜2026-12-01｜全文
- OpenAI｜The demand for frontier intelligence｜https://openai.com/index/the-demand-for-frontier-intelligence/｜2026-12-02｜正文大部
- OpenAI｜Joint statement on transition to post-quantum cryptography｜https://openai.com/index/joint-statement-post-quantum-cryptography/｜2026-12-02｜全文（短文）
- AWS News Blog｜AWS builds for more ambitious agents｜https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/｜re:Invent 2026 周（页面日期未抓取）｜相关段落
- 24/7 Wall St.｜Anthropic Just Rallied 34% in a Week｜https://247wallst.com/investing/2026/12/02/anthropic-just-rallied-34-in-a-week-the-bulls-say-ant-stock｜2026-12-02｜全文
- 24/7 Wall St.｜Anthropic's CFO Sold $75 Million of Stock Just 8 Days After the IPO｜https://247wallst.com/investing/2026/12/02/anthropics-cfo-sold-75-million-of-stock-just-8-days-after-the-ipo/｜2026-12-02｜全文
- The Next Web｜OpenAI reportedly struggles to close its scaled-back $20B funding round（转述 FT）｜https://thenextweb.com/news/openai-20-billion-funding-round-struggles｜2026-12-01｜全文
- Hürriyet Daily News｜Amazon prices $13 billion convertible bond sale｜https://www.hurriyetdailynews.com/amazon-prices-13-billion-convertible-bond-sale-230061｜2026-12-02｜全文
- Yahoo Finance / 24/7 Wall St.｜Amazon Is Selling Its First Convertible Bonds Since the Dot-Com Era｜https://finance.yahoo.com/markets/stocks/articles/amazon-selling-first-convertible-bonds-150820287.html｜2026-12-02｜全文（WebFetch 摘要）
- The News (Pakistan)｜Huge divide comes undone as AI debt selloff starts（转述 Reuters）｜https://www.thenews.com.pk/latest/1426018-huge-divide-comes-undone-as-ai-debt-selloff-starts｜2026-12-02｜正文大部
- GCN｜Anthropic delays next frontier Claude model pretraining to January｜https://gcn.com/anthropic-delays-next-claude-model/23710/｜2026-12-03｜正文大部
- MiniMax｜M4 官方博客｜https://www.minimax.cn/blog/m4｜2026-12-03｜全文（B 组）
- The Next Web｜MiniMax M4 报道｜https://thenextweb.com/news/minimax-m4-2-7-trillion-model-huawei-ascend-chips｜2026-12-03｜全文（B 组）
- Yahoo Finance / Barchart｜Oracle CDS 371bp｜https://finance.yahoo.com/markets/stocks/articles/oracle-credit-default-swap-spreads-160013569.html｜2026-12-03｜全文（D 组）

## 11 冻结声明

- 本稿为第 28 期冻结母稿，窗口 2026-11-27 00:00 → 2026-12-03 24:00（Asia/Shanghai）。
- 所有拟采用主张均可追溯到 §10 已读来源；未读原文的线索只列于 §9.3。
- 本期覆盖显著不足（34/37 个固定对象未取得），已在 status.md 与 delivery.md 如实记录，需 Bot 补证或由下期结转跟踪。
