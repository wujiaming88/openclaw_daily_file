# 全球 AI 动态周报 · 第 30 期（母稿·冻结）

- 运行日：2026-12-18（周五，Asia/Shanghai）；成稿完成：2026-12-20（首次运行因本机重启中断，12-18 21:59 恢复；研究期间 A 组停滞约 18 小时，由主控接手 NVIDIA 复核，见 `status.md`）
- 本期窗口：**2026-12-11 00:00 → 2026-12-17 24:00**（Asia/Shanghai；等价 UTC 2026-12-10 16:00 → 2026-12-17 16:00）
- 期号：第 30 期（上期第 29 期，运行日 2026-12-11）
- 读者：公司战略观察者 / 投资人（R1 主责，R4 协同）
- **本期状态说明**：固定名单 37 个对象全部完成一手入口扫描并逐行给出终态（有动态 36，其中 3 个仅有产品或弱信号；无公司向动态 1）。四组均完成名单外发现。本稿只采用**实际打开过原文或全文转述**的内容；未读原文的线索单列于 §10。**研究准出：PASS（有局限）**。

## 本期一句话主线

**资本市场在同一周给两家头部实验室开出了不同条件，算力融资开始按信用分层。** 据《华尔街日报》报道，OpenAI 11 月多数业务未达内部收入目标；据 Fortune，其最高 200 亿美元的新一轮融资在 11 月初关闭 110 亿美元后仍有约 90 亿美元未满；据路透社，部分银行不愿扩大其循环信贷；据 The Information，公司高管讨论最快 2027 年 2 月底公开递交招股书、春季上市。同一周，Anthropic 的首个解禁日股价上涨，卖方一致看多；公司据报正洽商 170 亿美元贷款购买 NVIDIA 芯片，由 NVIDIA 提供不超过 25% 的残值支持。算力链上，CoreWeave 以投资级完成 43.47 亿美元融资，TeraWulf 的债券票息为 10.25% 并由 Anthropic 补贴其中 1.6875 个百分点，Nscale 签了逾 1,000 亿美元合同却只有 64 亿美元处于 active 状态、园区停工待融资。上期本报的问题是「融资缺口会不会改变项目进度」；本期的答案是：会，而且**每一家拿到的利率和条件都不相同**。

## 1 覆盖统计（如实口径）

- 固定名单 37 个对象（A 8 + B 9 + C 12 + D 8），全部有终态：
  - **有动态 36 个**：A 组 8（xAI 仅有诉讼相关动态，无产品发布）；B 组 9（智谱无一手动态，仅有股价与诉讼的二手报道；月之暗面官方无新条目）；C 组 12（Midjourney、Runway 仅有产品更新，无公司向动态）；D 组 7（Tesla 仅有社媒表态）。
  - **无公司向动态 1 个**：Figure（官网新闻列表最新条目为 09-30）。
- 名单外：四组各写 `discovery.md`；主控做跨组发现（15 个 query，`shards/main/discovery-main.txt`）。名单外纳入正文的对象见 §11。
- 独立来源：已读原文或全文转述约 170 篇（A 组约 60、B 组约 30、C 组约 45、D 组约 35、主控约 12），其中一手（官网、监管文件、官方仓库、官方文档）约 60 篇。来源清单见 §12。
- 局限：WSJ、Reuters、Bloomberg、FT、The Information、NYT 原文均未读，相关数字标注转述来源；OpenAI 的收入、融资缺口、银行态度三条核心线索均来自未具名信源的媒体报道，公司未确认。中国头部 9 个对象的一手入口多为需浏览器渲染的页面，部分结论依赖已读的二手全文。

## 2 本期要点（TOP5）

### TOP1｜OpenAI 据报收入未达目标、融资轮未满、银行不愿扩大信贷，公司转向 2027 年春季 IPO

三条相互独立、方向一致的报道在同一周出现，OpenAI 均未确认其中任何数字：

- **收入**：据 WSJ 12-11 报道，OpenAI 11 月多数业务未达内部目标——企业产品收入比季度目标低 42%，企业客户收入环比仅增长 1%，消费业务增长 6%，广告收入比目标低近 20%；截至 11 月底的年化收入约 500 亿美元，与前两个月基本持平（TechCrunch 12-12、Fortune 12-16 转述全文已读，WSJ 原文未读，B）。
- **融资**：据 Fortune 12-16，OpenAI 目标最高 200 亿美元、估值 1.25 万亿美元的本轮，11 月初关闭了其中 110 亿美元，其余约 90 亿美元仍未募满；Fortune 访谈的 8 位投资人与前员工把原因归于收入不达预期、现金消耗高、上一代模型 GPT-6.2 Astra 反响平淡，以及 Anthropic 上市后成为「更容易买到的替代标的」（B；缺口约 90 亿美元另见 24/7 Wall St 转述，C）。
- **信贷**：据路透社 12-16 援引两位知情人士，OpenAI 近几周接触银团银行，希望扩大其尚未动用的循环信贷额度（2026 年 3 月设立时约 47 亿美元，7 月扩至约 52 亿美元），部分银行因市场对「盈利路径漫长」的公司趋于谨慎而不愿增加敞口；报道强调这不是银团的整体拒绝（Unite.AI、Investing.com 转述全文已读，B）。
- **IPO**：据 The Information 12-16，OpenAI 高管讨论最快在 2027 年 2 月下旬公开递交招股书（公司已于 2026 年 6 月秘密递交）、春季上市；公司发言人对传闻不予置评（Yahoo Finance 转述全文已读，B）。

机制：三条线索构成一条因果链——收入不及内部目标，私募轮的剩余部分就难以按原估值填满；现金消耗上升，银行对扩大敞口就更谨慎；两条路都变窄之后，公开市场成为下一个资金来源，而公开市场会按招股书里的数字重新定价。含义：对投资人，招股书公开递交（据报道最快在 2027 年 2 月）将成为第一个用官方口径核对这些报道的节点；对算力链，上期本报已经指出芯片与 neocloud 股票开始随 OpenAI 的收入消息波动，本期则看到**OpenAI 自身的融资条件也在变差**。

### TOP2｜Anthropic 首个解禁日股价上涨，同周继续为算力加杠杆

- **解禁**：12-15（美东周二），Anthropic（11-19 上市，IPO 发行价 83 美元）首个 IPO 锁定期到期，最多 3.03 亿股可售，约占总股本的 2.2%；当日 10:00（美东）股价报 127.27 美元，上涨 3.3%，较发行价高 53%（TradingView/GuruFocus、Proactive、IBD 三家口径相符，C）。后续还有 2027-01-05（至多 3.03 亿股）与 2027-01-19（至多 3.53 亿股）两批解锁。据摩根大通分析师，亚马逊（约 19.4 亿股，另有 15.5 亿股可经 rollover 票据转换）与谷歌（约 17.7 亿股）为战略股东，大规模抛售的可能性低（分析师观点，B）；窗口内 SEC 无大股东减持申报（EDGAR CIK 2130357 已核，A）。
- **卖方**：12-14 研究静默期结束，花旗、摩根士丹利、TD Cowen、巴克莱等一致给出买入或增持，目标价 148–185 美元；各行同时预测 2027 年自由现金流消耗在 600 亿–640 亿美元之间，对自由现金流转正的年份分歧在 2029–2031 年（Yahoo Finance 全文已读，B）。背景（招股书口径，经 Fortune 转述）：2026 年前 9 个月收入 332 亿美元，10 月底年化约 810 亿美元。
- **新增杠杆**：据 Bloomberg 12-16 报道，Anthropic 正与 Apollo、Blackstone、Goldman Sachs 洽商约 170 亿美元借款用于购买 NVIDIA 芯片，将是 NVIDIA 2026 年宣布的 5,000 亿美元资产管理者合作计划下的首单；NVIDIA 为交易提供**最多覆盖 25% 的残值支持**，低于 Broadcom 在类似计划中提供的比例（Moneycontrol、Business Times 转述全文已读，B；洽谈处于早期，规模与结构可能变化）。
- **补贴房东的利息**：TeraWulf 12-16 定价 52.5 亿美元高级担保票据，票息 10.25%，用于建设由 Anthropic 长期租用的肯塔基州园区；协议规定 TeraWulf 承担 8.5625 个百分点，**Anthropic 承担 1.6875 个百分点**（Yahoo Finance/Insider Monkey、MLQ 转述全文已读，B）。

机制：Anthropic 的算力资金来自三条渠道——上市募得的现金、以 NVIDIA 残值支持为增信的芯片贷款、以自身信用替园区业主补贴债券利息。第一条在公开市场完成，后两条都是把 Anthropic 的付款承诺变成贷款人愿意接受的担保。含义：解禁首日平稳说明市场已提前消化供给；对 NVIDIA，25% 的残值支持能否让银行接受，将以这笔交易为定价基准；对整个算力链，**信用提供方从上期的 NVIDIA 一家，扩展到租户自身**。

### TOP3｜CoreWeave 以投资级拿到 43 亿美元，Nscale 与 Oracle 显示同一链条的另一端

- **CoreWeave（A，8-K 与新闻稿原文已读）**：12-11 签署、12-14 关闭 43.47 亿美元延迟提取定期贷款（DDTL 4.5），利率为 SOFR 加 300 个基点，隐含收益率 7.4%，获 Fitch A-、Moody's Baa1 评级，是公司第二个非追索的投资级设施；贷款用于履行某一客户合同的资本开支，提款后须保持债务偿付覆盖率不低于 1.15 倍，「某些重大合同的不利事件」构成违约。公司披露其加权平均债务成本为 7.9%（2026 年三季度末），IPO 时为 12.2%。
- **Nscale（B，CNBC 12-11 全文已读）**：已签署逾 1,000 亿美元长期合同，但 11-12 的 IPO 文件中只有 64 亿美元被列为 active；西弗吉尼亚州 Monarch 园区因未完成项目融资而暂停，公司希望 2027 年一季度完成融资，IPO 推迟至 2027。据路透社 12-14 报道（经 Investing.com 转述），Nscale 与上市公司 Ionic Digital 探讨反向合并未果；2026 年前三季度净亏损 16.9 亿美元，9 月末现金 36 亿美元、债务 55 亿美元。
- **Oracle（A，10-Q 与财报稿原文已读，主控已独立复核）**：截至 11-30 的季度营收 220.89 亿美元，同比增长 38%；剩余履约义务 6,380 亿美元。季度自由现金流为 **-244 亿美元**，公司解释为数据中心容量提前交付使资本开支前置。10-Q 同时披露，因美国 2026 年 11 月发布的出口规则，公司取消了部分合同，**65 亿美元（流动）加 68 亿美元（非流动）的客户预付款转为可退还**，合计 133 亿美元；剩余履约义务已相应削减，未披露削减金额。

机制：同样是借债建设算力，三家公司面对的条件完全不同。CoreWeave 把单一投资级客户的合同现金流隔离到特殊目的实体，评级看的是客户信用，所以成本是 7.4%；Nscale 的合同额很大，但项目融资的放款前提是合同可以执行、客户信用可以被接受，所以逾 1,000 亿美元的合同只换来越来越紧的融资环境；Oracle 用客户预付款建设施，当合同因监管无法履约时，预付款就变回负债。含义：**「合同金额」不再是融资能力的代理指标**；上期本报提示签约前确认项目融资是否到位，本期需要再加一条——确认合同本身是否受出口规则影响。

### TOP4｜美国四州起诉九家 AI 公司，Google 与 FTC 达成 10 亿美元和解

- **四州诉讼（B，卫报、NPR、BBC、TechNode 全文已读）**：12-16（美东），肯塔基、新墨西哥、新罕布什尔、罗得岛四州总检察长在罗得岛联邦地区法院起诉 OpenAI、Anthropic、Alphabet 旗下 Google、Meta、SpaceX，以及阿里巴巴、DeepSeek、月之暗面、智谱。诉讼不要求金钱赔偿，请求法院发出禁令：在高风险 AI 系统通过独立第三方安全核验之前，停止训练与发布；由公司出资设立法院批准的独立监督人；披露安全事故。诉状把 AI 定性为「异常危险活动」。据东方财富「财闻」12-17，紧急初步禁令的申请只针对五家美国公司，四家中国公司截至发稿未回应。
- **Google 与 FTC（A/B，Google 博文与 Fortune 全文已读）**：12-16，Google 同意支付 10 亿美元，和解美国联邦贸易委员会关于 Gemini 向 13 岁以下儿童开放时未取得家长同意、违反《儿童在线隐私保护法》的指控（金额据 Fortune 引路透社）。Google 同时宣布，将在未来数月内让全球 K-12 学校管理员可以选择不含 AI Overviews、AI Mode 与 AI Lens 的搜索版本，家长可通过 Family Link 做同样设置。

机制：四州诉讼用的是州侵权法中的「异常危险活动」概念，绕开联邦立法的停滞，直接请求法院对发布节奏设限；FTC 和解则是把合规要求写进产品开关。含义：对头部实验室，这是上市或拟上市公司的新一类或有负债——不涉及赔偿金额，但请求的是对发布节奏的司法否决权，目前仅为诉状，尚无裁决；对中国的模型公司，被列入被告本身是新的监管动作，但美国禁令对其在境内的发布大概率无效（卫报的判断）。

### TOP5｜中国头部：昇腾进入旗舰模型的训练披露，阿里接入苹果，字节披露大模型 ARR

- **昇腾（A/B）**：12-14，DeepSeek 发布 V4.1-Flash-1214，官方发布页写明模型「在 NVIDIA 与昇腾 950DT 上联合训练」，开放权重（Hugging Face 模型卡标注 763B 参数），API 价格不变；官方未披露两套芯片的分工比例。12-12，华为徐直军在一篇致辞中称，2026 年昇腾发货量突破 100 万，未来 5 年有望增长 10 倍，制约因素是「供应不足」；他说，受高端工艺、关键设备及原材料管制等因素影响，中国半导体制造工艺将在相当长时间处于落后状态，「有供应才有格局」（澎湃新闻转录全文已读）。
- **阿里（A）**：12-15，苹果在中国上线首批 Apple 智能功能，官方新闻稿写明与阿里巴巴合作，中国用户可在 Siri、写作工具与视觉智能中使用千问；本次更新不包含 Siri AI 本体。
- **字节（B）**：12-16，火山引擎总裁谭待在 FORCE 大会上称，截至 2026 年 11 月底，字节大模型业务 ARR 超过 500 亿元人民币，豆包大模型日均 Tokens 调用量超过 400 万亿（腾讯新闻「全天候科技」全文已读）。
- **同周对照**：据路透社 12-14 报道（CNBC、Straits Times 转述全文已读，B/C），NVIDIA 已告知中国客户暂停出货 L20、RTX Pro 5000、RTX Pro 6000D 等四款符合美国出口规则的芯片，并取消原定 12 月小批量出货的 RTX Pro 5500；原因与时长未说明。

机制：国产芯片进入头部实验室的路径，是在官方发布页中把昇腾写成训练用的芯片之一，同时保持 NVIDIA 芯片参与；这是据本期已读来源，头部模型厂商第一次在发布页明示昇腾 950DT 参与旗舰模型训练。含义：对 NVIDIA，中国客户一侧同周出现「昇腾进入训练披露」与「NVIDIA 暂停合规芯片出货」两件事，前者是长期替代的信号，后者是短期供给的收缩；对采购方，昇腾的瓶颈被华为自己点明在供应，而不是在可用性。

## 3 主线专题：算力融资的信用由谁提供，代价落在谁身上

### 3.1 与上期专题的区别

上期的专题是「算力链的信用由谁兜底」，答案集中在一方：NVIDIA 以担保和云服务承诺为条件支持合作方，生效前提是对方先完成融资。本期的问题变了：当 OpenAI 这样的最大客户也开始遇到融资阻力时，**新的信用从哪里来**。本周的材料显示，至少有五类结构同时出现，每一类的代价落在不同的人身上。

### 3.2 五类信用结构（窗口内事实）

| 结构 | 本周样本 | 规模与价格 | 信用由谁提供 | 代价落在谁身上 | 证据级 |
|---|---|---|---|---|---|
| 单一客户合同隔离为投资级债 | CoreWeave DDTL 4.5（12-11 签约，12-14 关闭） | 43.47 亿美元；SOFR+300bp，隐含收益率 7.4% | 某一投资级客户的付款承诺（公司未点名） | 借款人：偿付覆盖率不低于 1.15 倍，重大合同的不利事件即构成违约 | A |
| 芯片厂商的残值支持 | Anthropic 洽商 170 亿美元购买 NVIDIA 芯片 | NVIDIA 提供最多覆盖 25% 的残值支持；利率未披露 | NVIDIA | NVIDIA：表外支持继续累积；Anthropic：增加债务 | B |
| 定制芯片厂商直接放贷或担保 | Broadcom 10-K 披露已向客户提供剩余价值担保、贷款与递延付款 | 10-K 未披露金额 | Broadcom | Broadcom：对手方信用风险；10-K 称「可能产生重大影响」 | A |
| 租户补贴业主的债券利息 | TeraWulf 52.5 亿美元票据（12-16 定价） | 票息 10.25%；Anthropic 承担 1.6875 个百分点，业主承担 8.5625 个百分点 | 租户 Anthropic | Anthropic：每年多付利息，换取园区按期建成 | B |
| 客户预付款 | Oracle 10-Q：本季新签 420 亿美元云基础设施合同；10-Q 称 FY27–FY30 投资周期已全额融资 | 因出口规则取消合同，133 亿美元预付款转为可退还 | 客户 | Oracle：预付款变成负债；履约义务被削减 | A |
| 国家担保 | 法国为 Mistral 的 2.29 亿欧元基础设施贷款提供担保（12-15） | Bpifrance 代表国家担保 1.145 亿欧元，即 50%；利率未披露 | 法国政府 | 银行承担另一半风险；Mistral 以债务替代股权 | B |

### 3.3 同一周里的三个反例

**Nscale：合同额不等于融资能力。** Nscale 已签逾 1,000 亿美元合同，其中 Anthropic 的租约价值最高 446 亿美元，但 IPO 文件中只有 64 亿美元为 active。停工之后，它尝试过三条出路：股权（IPO 已推迟到 2027）、与上市公司反向合并（未果）、由 NVIDIA 等战略方提供新的信用支持（据《纽约时报》12-14 报道仍在洽谈，原文未读）。据路透社，Google 与 Broadcom 在 11 月都接触过 Nscale，Google 讨论的是与购买其自研芯片挂钩的股权投资（B）。

**Oracle：预付款模式的代价在监管变化时出现。** Oracle 的资金结构是「客户出钱、供应商融资」：新闻稿称合同承诺的客户预付款与供应商融资合计超过 1,100 亿美元。这个结构的弱点在 11 月的出口规则下暴露：Oracle 没有披露受影响客户的身份与地区，只披露了 133 亿美元的可退还金额，相当于其半年预付款净流入（119 亿美元）的 1.1 倍。

**OpenAI：最大的客户也需要新的信用来源。** 上期的专题把 OpenAI 关联方在俄亥俄州园区的租约视为 NVIDIA 担保的对象。本期，OpenAI 自身的融资轮未满、银行不愿扩大信贷，这意味着 NVIDIA 为其提供支持的背景发生了变化：担保仍然以 OpenAI「取得满意的信用评级」为终止条件，而 OpenAI 取得这一评级的路径，现在要经过一次公开上市。

### 3.4 反证与未决点

- CoreWeave 的贷款以投资级客户为前提，说明融资并未全面收紧；收紧的是信用较弱的借款人（Nebius 12-16 被 Baird 下调至中性，目标价由 200 美元降至 110 美元，理由包括新泽西州园区延迟与 2027 年融资需求，B）。
- Anthropic 的 170 亿美元贷款仍在洽谈早期，规模与结构可能变化；NVIDIA 的 25% 残值支持能否被银行接受，尚无结果。
- Oracle 称单季自由现金流为负是资本开支前置所致，并预计 2027 财年下半年自由现金流约为 -50 亿美元；这一说法是否成立，要看下半年的实际数字。
- OpenAI 的收入、融资缺口与银行态度均来自未具名信源，公司未确认任何数字；OpenAI 总裁 Brockman 在 Fortune 的会议上称，第四季度订阅与变现已有回升。
- 据 CNBC 12-17 报道（经 techbuzz 转述），银行仍愿意为有超大规模客户长期合同与锁定电力的项目放款，被拒绝的是投机性建设（C）。

### 3.5 局限

- WSJ、Reuters、Bloomberg、FT、The Information 原文未读；OpenAI 的三条核心线索、Anthropic 的 170 亿美元贷款、TeraWulf 的票息拆分均为转述。
- Nscale 的「active」合同口径来自 CNBC 对其 IPO 文件的报道，IPO 文件本身未读。
- 市场数据（Oracle 债券收益率与 CDS、Nebius 股价）均为媒体转述，原始数据未独立核实。

## 4 第二条线：监管与安全从表态变成可执行的动作

1. **州级诉讼请求对发布节奏设限**：见 TOP4。OpenAI 的回应是列举已采取的措施，包括独立专家评估与更严的安全控制，并提出设立联邦 AI 监管机构的方案（卫报转述，B）。据 CNBC 12-15，Altman 与 Brockman 当日在华盛顿会见国会议员与政府官员，重申推动强制性安全标准（B）。
2. **Anthropic 公布嵌入式独立评估者的原则**：12-15，Anthropic 发布七项政策原则，主张在前沿 AI 公司内部嵌入独立评估者，拥有与内部安全团队同级的访问权并公开中立报告，已在其内部嵌入 METR 团队，呼吁 2027 年立法（A，原文已读）。这是对「独立监督」诉求的 preemptive 回应：公司自己先给出评估者如何嵌入的方案。
3. **儿童保护成为产品硬约束**：Google 与 FTC 和解后，学校与家长可以关闭搜索中的 AI 功能（见 TOP4）。
4. **NVIDIA 的出口合规压力**：12-14 据报暂停向中国出货合规芯片；12-15 股价收于 119.18 美元，为 2025 年 5 月以来最低收盘；12-17，美国商务部长 Lutnick 在参议院听证中表示不认为黄仁勋应被刑事起诉，当日 NVIDIA 上涨 11.75%，收于 137.77 美元，AMD 上涨 11.6%，Broadcom 上涨 7.9%（CNBC、Yahoo Finance 全文已读，A/B）。12-16，欧盟普通法院撤销了欧盟委员会对 NVIDIA 收购 Run:ai 的审查决定，不影响该交易 2024 年已获得的批准（Yahoo Finance 全文已读，B）。
5. **后量子密码：基础设施方给出进度表**：12-16（太平洋时间），AWS 称其 90% 的服务已在公开端点支持后量子密钥交换，预计 2027 年 3 月前完成全部公开端点的迁移，并把在 ACM 签发后量子证书的目标提前到 2027-12-31（A，原文已读）。上期的变化是实验室的表态，本期是带日期的工程进度。
6. **SpaceX Super Intelligence（原 xAI）的法律风险扩大**：`x.ai/news` 现已重定向至 `spacexsi.com/news`。窗口内，美国多区诉讼司法委员会 12-14 下令把针对 Grok 生成儿童性虐待图像的 20 起联邦诉讼合并至阿肯色州西区联邦法院；12-11 出版商 Skyhorse 起诉其未经许可使用书籍训练模型；12-17 出现首例指控 Grok 的建议导致用户自杀的致死诉讼（Law Commentary、Tesla North、CNA 转述路透社全文已读，B）。

## 5 分模块要点（TOP5 之外的已读动态）

### 5.1 全球巨头与平台

- **OpenAI（产品）**：12-11，发布新旗舰模型 GPT-6.3 Astra，API 定价与上一代持平（每百万 tokens 输入 8 美元、输出 40 美元），ChatGPT Plus、Pro、Business 用户用量提高 3 倍；官方自报在 Terminal-Bench 4.1 上得分 67.3%，每个任务成本 4.40 美元（A，原文已读；基准为厂商自测）。12-14，发布 Skydive：在 Mac 上以语音实时操控电脑，把桌面作为持续的视频流送入模型，面向 Pro 与 Business Premium 用户，用量计入现有额度（A）。12-15，发布企业 AI 报告：ChatGPT Enterprise 客户中，用量最高的前 10% 企业与其余企业的差距从 5 月的 4.9 倍扩大到 11 月的 8.1 倍，代理类产品占企业输出 tokens 的 76%（A，公司自报）。据 Fortune 12-11，OpenAI 向该刊确认其硬件设备推迟到 2027 年揭晓（B）。
- **Google / Gemini**：12-14，Gemini 应用七个月内第三次重构个人 agent，可打电话、网购、登录网站，在美国、加拿大、澳大利亚、韩国免费开放（CNBC 全文已读，A/B）。12-15，Gemini 在 macOS 上的电脑操控功能对个人账户免费开放，此前为付费订阅功能（The Verge 全文已读，A）；时间上紧随 OpenAI 12-14 推出付费的 Skydive。12-15，发布决策模型 Gemini Decision 2，每百万输入 tokens 0.10 美元、输出免费（A，原文已读）。
- **Meta**：12-15，英国竞争与市场管理局发布有约束力的临时措施，命令 Meta 停止禁止第三方 AI agent 使用 WhatsApp Business API；Meta 自 12-14 起实施该禁令，欧洲、巴西、土耳其除外；Meta 须在 5 个工作日内修改条款（The Register 全文已读，A/B）。12-16，个人 agent Muse 在印度上线，接入本地生活服务并支持 UPI 支付（A）。据 The Information 12-17，Meta 计划 2027 年上半年推出 Muse for Enterprise 并自建销售队伍（经转述全文已读，B；报道发布时刻未核）。
- **Microsoft**：据 Bloomberg 12-16 报道，微软内部会议称 Copilot 每周活跃商业用户超过 8,000 万，一年前不到一半，口径包含免费与付费账户（Quartz 转述全文已读，B）。据 The Information 12-17，9 月底 Microsoft 365 Copilot 付费订阅约 3,800 万，9 月当季新增约 500 万，低于上一季的约 1,300 万（经路透社转述全文已读，B；报道发布时刻未核）。两条报道的口径不同：前者是活跃用户，后者是付费席位。
- **Amazon / AWS**：12-11，AWS 博文介绍由 Anthropic 构建、针对 Claude 优化的托管 agent 运行时（A）。12-16，意法半导体宣布与 AWS 签署第二份数十亿美元协议，为其 AI 数据中心供应铟磷激光器，AWS 获得至多 1,360 万股认股权证（A/B）。SEC 窗内无申报，上期的 130 亿美元可转债后续仍未取得。
- **NVIDIA（其他）**：12-15，发布开放权重的 80 亿参数决策模型 Nemotron 3.5 Decision，与 Google 同日的决策模型形成开放与托管的对照（A，技术博客已读）。12-15，黄仁勋在众议院情报委员会的闭门听证后，FT 于 12-10 16:23 UTC（北京 12-11 00:23）报道 NVIDIA 拟向境外区域云「出租而非出售」AI 系统、保留所有权以限制芯片分流（B）；据 Yahoo Finance 引述黄仁勋的书面证词，NVIDIA 对区域云将「供应完整的整机系统并在其整个使用寿命内保留所有权」（B）。窗口内 SEC 申报均为内部人交易表格，无 8-K（A）。
- **xAI（SpaceX Super Intelligence）**：见 §4 第 6 条。xAI 已于 2026-02-02 被 SpaceX 收购，10 月更名为 SpaceX Super Intelligence，产品仍名 Grok（官网历史条目，A）；窗内无产品发布。

### 5.2 中国头部

- **字节 / 豆包 / 火山引擎**：12-14，Seed 发布 3D 生成模型 Seed3D 3.0，API 计划在 BytePlus 上线（A，博文全文已读）。12-16，梁汝波在 FORCE 大会上称，视频生成仅占字节推理 Tokens 的 1.4%，豆包工作上线 4 个月日活突破 1,200 万；企业端业务将整合为「创造力服务平台」（B）。同日，豆包手机下线系统级智能体服务（B，多家媒体标题与摘要一致）。
- **腾讯 / 混元**：12-17，发布图像生成与编辑模型 Hy Image3.5，腾讯云 API 对 2K 图片定价为每张 0.2 元（A，官方账号发布全文已读）。腾讯云 TokenHub 同时上架 MiniMax-M4、GLM-5.4、Kimi K3.1 Pro 与 DeepSeek-V4.1-Flash-1214（A，页面已读），即在自有平台上分发国内四家独立模型厂商的旗舰模型。
- **百度 / 文心**：12-16，文心智能体平台发布停服公告，将于 12-31 停止运营，相关能力并入数字人平台「百度一镜」（B，澎湃新闻全文已读）。12-11，港交所刊发宣派现金股息的更新公告（A，标题）。
- **华为昇腾**：见 TOP5。上期的「昇腾 950 海外租赁」在窗口内未检索到新进展。
- **DeepSeek**：见 TOP5。12-11 至 12-17，开源的 DeepSeek Harness 连续发布五个预发布版本（A，GitHub releases 已核）。关于赴科创板上市的估值与时间表，窗口内无交易所受理、证监会或公司公告等一手文件，媒体仍在转述上期路透社的未具名报道（D，不入结论）。
- **智谱**：港交所披露易窗口内无公告（A）；官方文档当前旗舰为 GLM-5.4（A）。媒体关于下一代模型发布预期的报道无官方预告（D）。被列为四州诉讼被告（B）。
- **月之暗面 / Kimi**：官方新闻页窗口内无新条目（A）。据 Tech 星球 12-17 报道，Kimi App 与 Kimi Code 通知 K3 模型服务于 12-18 下架，K3 于 7 月发布，上线不足 5 个月（B，全文已读；App 内通知原页未读）；开放平台截至读取日仍列有 `kimi-k3`（A）。被列为四州诉讼被告（B）。
- **MiniMax**：12-14，推出 M4 Highspeed 并开放 API，官方定价页显示其价格为标准版的两倍（A）；12-17，该模型通过合作伙伴的美国基础设施上线，美国接口价格较此前高约 50%（B）。港交所窗口内无公告（A）。上期的 M4 权重开放在窗口内无新进展。MiniMax 未出现在四州诉讼的被告名单中。

### 5.3 应用与垂直头部

- **Databricks（A）**：12-16，宣布收入运行率超过 80 亿美元、同比增长超过 70%，同时完成 40 亿美元战略融资，估值 2,360 亿美元，由 TPG 领投；资金用于两个方向——企业 agent Genie 与开放的企业上下文层 Unity Ontology，后者同日开放初始开源实现。公司向媒体披露，收入中转售 AI tokens 的部分不足 10%（B）。
- **Perplexity（B）**：12-14，CEO Aravind Srinivas 称公司完成新一轮融资，估值 350 亿美元，NVIDIA 给予「实质性支持」，融资金额未披露；同期披露收入同比增长 4.5 倍、企业客户占收入的 48%（经 TechCrunch、SiliconANGLE 转述，原帖未读）。上一轮为 2025 年 9 月的 20 亿美元估值（据 TechCrunch）。
- **Mistral（A/B）**：12-15，据路透社报道，法国政府首次为 AI 项目提供贷款担保，为 Mistral 2.29 亿欧元的基础设施贷款担保 50%；12-17，发布 Mistral 5 Nano 与 Mistral 5 Flash 的开放权重预览版，与 NVIDIA 的 Nemotron 团队联合预训练（A，官方博文已读）。
- **Cognition**：12-16，宣布收购安全研究公司 Zellic 及其自主漏洞研究 agent V12，交易条款未披露，是两个月内第二笔安全收购（A，官方博文已读）。12-17 披露，美国运输安全管理局向其授予 1,000 万美元的单一来源合同，合同于 12-10 签署（B）。
- **Cohere**：12-17，发布面向企业的编码平台 North Code，作为独立订阅，模型中立，2027 年支持本地部署，定价未公开（A）。
- **Harvey、Sierra**：Harvey 12-14 与外部律师管理平台 PERSUIT 合作，把外部律师支出管理接入其产品（A）；Sierra 12-16 与设备保护服务商 Asurion 结为互为首选的伙伴，后者服务超过 2 亿客户（A）。
- **Scale**：据《福布斯》12-11 报道，Google 暂停了与 Scale 的竞争对手 Mercor 的合作，起因是一起可能波及 Google 与 OpenAI 数据的网络安全事件（B，转述全文已读，原文未读）。Scale 窗口内无融资、估值或高管变动。
- **Cursor**：窗口内无新的产品更新；据 Tesla North 12-12 转述 SpaceX 的欧盟 AI 文件，Grok 1.6T 的训练部分使用了匿名化的 Cursor 工作流数据（B）；Cursor 的数据使用政策写明，关闭 Privacy Mode 时数据可能被用于训练（A）。
- **仅产品更新**：Glean 12-17 发布 Task Agents（B）；Midjourney 12-11 把所有用户切换到 V9（B）；Runway 窗口内无公司向动态（D，标题级）。
- 模块洞察：应用层的资金没有消失。在 OpenAI 融资未满的同一周，Databricks 与 Perplexity 都完成了大额私募融资，共同点是**有可以披露的收入数据**；应用层公司同时把「安全」做成新的产品线（Cognition、Cohere、Mistral 同周发布安全相关能力）。

### 5.4 算力、云硬件与具身

- **AMD（A）**：12-15，把开源的推理优化工具 Hyperloom 扩展到 Radeon 与 Ryzen AI Max 硬件。市场侧，12-16 特朗普与习近平晚宴后，市场预期对华芯片出口限制放宽，AMD 两个交易日上涨约 22%（C，媒体标题与榜单）。
- **Broadcom（A）**：12-16 提交 10-K：2026 财年前五大终端客户合计约占营收的 50%；无条件采购承诺合计 1,304.71 亿美元，其中 2028 财年一年为 964.99 亿美元。据路透社 12-16 报道，SpaceX 正与 Broadcom 合作开发自研 AI 芯片，Musk 在 X 上回应「Not true」，Broadcom 未置评（B，争议中）。
- **Oracle Cloud（A）**：见 TOP3。12-15 推出通用额度采购模型 Oracle Cloud Universal Credits（A）。市场侧，财报后股价上涨，但债券收益率据报仍在 9% 以上（C，媒体转述）。
- **Nebius（B）**：12-15 至 12-16，租赁南卡罗来纳州 50MW 园区；Baird 下调评级至中性，目标价由 200 美元降至 110 美元。
- **Tesla Optimus**：窗口内无公司公告。Musk 12-15 对一位投资人关于「Optimus 清洗 Cybercab」的设想回复了一个表情符号，Tesla 未宣布任何部署计划（B/C）。
- **宇树（B）**：12-15，公告拟使用不超过 35 亿元的闲置募集资金进行现金管理，只购买保本型产品；公告原文未取得。
- **优必选（B/C）**：港交所披露易窗口内无公告；12-15 港股盘中上涨，媒体归因于「小优」人形机器人营业员的发布。股份代号以披露易为准为 09880。
- **名单外（具身）**：据路透社 12-16 报道，Physical Intelligence 完成 15 亿美元融资，估值 206 亿美元（B）。
- 模块洞察：算力硬件公司分化为三类——AMD 的波动来自对华出口政策预期；Broadcom 采购承诺前置，并开始为客户提供融资；Oracle 用客户预付款建设施，本周看到了这种模式的监管风险。具身智能窗口内没有订单级的进展，头部公司的消息是闲置资金管理和融资。

## 6 覆盖表（固定名单逐行终态）

| 组 | 对象 | 终态 | 说明与已试入口 | 证据级 |
|---|---|---|---|---|
| A | OpenAI | 有动态 | 官网 RSS 全量核对，窗内 3 篇官方原文已读；另读 TechCrunch、Fortune、Unite.AI、CNBC、NPR 等全文转述 | A/B |
| A | Anthropic | 有动态 | 官网新闻逐条核对，窗内 3 篇原文已读；EDGAR（CIK 2130357）窗内无申报 | A/B/C |
| A | Google DeepMind / Gemini | 有动态 | blog.google RSS 逐条核对，窗内 4 篇原文已读；另读 CNBC、The Verge、Fortune | A/B |
| A | Meta AI | 有动态 | about.fb.com 接口窗内 8 篇已核，3 篇正文已读；ai.meta.com/blog 未逐条读（入口 2） | A/B |
| A | Microsoft AI / Copilot / Azure AI | 有动态 | SEC（CIK 789019）索引已核；动态来自 Quartz、路透社转述等全文 | A/B |
| A | Amazon / AWS AI | 有动态 | AWS 博客与 Straits Times、Unite.AI 全文已读；SEC（CIK 1018724）窗内无申报 | A/B |
| A | xAI（SpaceX Super Intelligence） | 有动态（仅诉讼） | x.ai/news 重定向至 spacexsi.com/news，逐条核对日期；窗内无产品发布 | A/B |
| A | NVIDIA | 有动态 | SEC（CIK 1045810）窗内 Form 4、144 已读；技术博客已读；主控独立复核相符 | A/B/C |
| B | 阿里 / Qwen | 有动态 | Apple 中国新闻稿全文已读；HKEX、SEC 已核；qwen.ai/blog 需浏览器渲染（未取得） | A/B |
| B | 字节 / 豆包 / 火山引擎 | 有动态 | seed.bytedance.com 博文已读；FORCE 大会经腾讯新闻全文转述；火山引擎新闻页过时 | A/B |
| B | 腾讯 / 混元 | 有动态 | 腾讯云官方账号发布与 TokenHub 页面已读；tencent.com 新闻页 404、hunyuan.tencent.com 需浏览器 | A/B |
| B | 百度 / 文心 | 有动态 | HKEX、SEC 6-K 已核；澎湃新闻全文已读；ir.baidu.com 403 | A/B |
| B | 华为昇腾 / 盘古 | 有动态 | 致辞经澎湃新闻转录全文已读；华为官网与心声社区需浏览器渲染（2 个入口） | A/B |
| B | DeepSeek | 有动态 | 官方更新、发布、定价页全文已读；GitHub releases、Hugging Face 已核 | A |
| B | 智谱 | 有动态（仅二手） | HKEX 窗内无公告（A）；官网与 IR 页未取得（ir.zhipuai.cn SSL 失败）；动态为股价与诉讼报道 | A；B |
| B | 月之暗面 / Kimi | 有动态（仅二手） | kimi.com/news 与开放平台模型列表已读（窗内无新条目）；下架通知经 Tech 星球转述 | A；B |
| B | MiniMax | 有动态 | 官方定价页已读；HKEX 窗内无公告；新闻与 IR 页需浏览器渲染 | A/B |
| C | Perplexity | 有动态 | 官方页面 403（入口 1）；TechCrunch、SiliconANGLE 转述 CEO 帖文（入口 2） | B |
| C | Midjourney | 有动态（仅产品） | updates 与 docs 均 403；两家媒体转述一致 | B/C |
| C | Runway | 有动态（仅产品，标题级） | 官网新闻列表已读（窗内无公司新闻）；changelog 需浏览器渲染 | D |
| C | Harvey | 有动态 | 官方博客列表核对，窗内 2 篇已读 | A/B |
| C | Sierra | 有动态 | 官方博客与 PR Newswire 原文已读 | A |
| C | Glean | 有动态 | 官方博客条目需浏览器渲染；Unite.AI 转述已读；付费墙报道仅标题 | B/D |
| C | Databricks | 有动态 | 新闻稿与博客原文已读 | A |
| C | Cohere | 有动态 | 官方博文全文已读 | A |
| C | Mistral | 有动态 | 官方博文全文已读；路透社经 TradingView、Tech Times 转述 | A/B |
| C | Scale | 有动态（弱） | 官方博客窗内无新文；动态为调查报道转述 | B |
| C | Cursor / Anysphere | 有动态（边界） | changelog、博客、数据使用政策已读；训练数据披露为单源转述 | A/B |
| C | Cognition / Devin / Windsurf | 有动态 | 官方博文全文已读；Windsurf changelog 需浏览器渲染 | A/B |
| D | AMD | 有动态 | newsroom.amd.com 列表与 3 篇原文已读；SEC（CIK 2488）索引已读 | A/B |
| D | Broadcom | 有动态 | 10-K 原文已读（主控已独立复核）；官网新闻页需浏览器渲染 | A/B |
| D | CoreWeave | 有动态 | 8-K 与新闻稿原文已读（主控已独立复核） | A |
| D | Oracle Cloud | 有动态 | 8-K、新闻稿、10-Q 原文已读（主控已独立复核） | A/C |
| D | Tesla Optimus | 有动态（弱） | SEC（CIK 1318605）索引已核，窗内无 8-K；ir.tesla.com 403；X 不可读 | B/C |
| D | Figure | 无动态 | figure.ai/news 列表全文已读，最新条目 09-30；blog 返回 404 | A |
| D | 宇树 | 有动态 | 官网新闻中心列表已读；上交所公告原文未取得（接口返回空）；经两家媒体转述 | B |
| D | 优必选 | 有动态（媒体侧） | HKEXnews 窗内无公告；官网新闻页 404 或过时；动态为股价与产品报道 | B/C |
| 名单外 | Nscale、TeraWulf、Nebius | 纳入 | CNBC、Yahoo Finance、MLQ、Semafor、Invezz 全文已读 | B/C |
| 名单外 | 美国四州（肯塔基、新墨西哥、新罕布什尔、罗得岛） | 纳入 | 卫报、NPR、BBC、CNA、TechNode 全文已读 | B |
| 名单外 | Physical Intelligence | 纳入（一句） | CNA 转述路透社全文已读 | B |
| 名单外 | Irregular、Replit 收购 Cline、Exa、ClickHouse、Ramp、Cyera、Goodfire 等 | 线索级 | 见 `shards/C/discovery.md` | B/D |
| 名单外 | 迅策科技启动 A 股上市 | 纳入（简写） | 财闻全文已读 | B |

合计：有动态 36（其中仅产品更新 2：Midjourney、Runway；仅二手 2：智谱、月之暗面；弱信号 2：Scale、Tesla Optimus）；无动态 1（Figure）；本次未取得 0。

## 7 必出对比表｜本周公司事件（仅已读原文或全文转述）

| 公司 | 事件类型 | 日期 | 要点 | 竞争/格局含义 | 证据级 |
|---|---|---|---|---|---|
| OpenAI | 经营数据（未经公司确认） | 12-11 | 据 WSJ，11 月企业产品收入比内部目标低 42%，年化收入约 500 亿美元、基本持平 | 增长叙事首次被以内部数据形式公开质疑 | B |
| OpenAI | 融资与信贷（未经公司确认） | 12-16 | 据 Fortune，200 亿美元融资轮已关闭 110 亿美元；据路透社，部分银行不愿扩大其循环信贷 | 私募与信贷两条路同时变窄 | B/C |
| OpenAI | IPO 节奏（未经公司确认） | 12-16 | 据 The Information，高管讨论最快 2027 年 2 月下旬公开递交招股书、春季上市 | 招股书将成为第一份官方口径的财务数据 | B |
| OpenAI | 产品发布 | 12-11、12-14 | GPT-6.3 Astra 定价与上一代持平；Skydive 以语音实时操控 Mac | 以性价比与入口粘性回应上一代模型的批评 | A |
| Anthropic | 锁定期到期 | 12-15 | 首批至多 3.03 亿股可售，当日上涨 3.3%；卖方目标价 148–185 美元 | 市场已提前消化供给 | B/C |
| Anthropic | 债务融资（洽谈中） | 12-16 | 据报洽商 170 亿美元购买 NVIDIA 芯片，NVIDIA 残值支持不超过 25% | NVIDIA 5,000 亿美元合作计划的首单模板 | B |
| Anthropic、TeraWulf | 债券 | 12-16 | TeraWulf 定价 52.5 亿美元票据，票息 10.25%，Anthropic 承担其中 1.6875 个百分点 | 租户用自身信用为园区债增信 | B |
| CoreWeave | 融资 | 12-11、12-14 | 43.47 亿美元 DDTL，隐含收益率 7.4%，投资级，非追索 | 有投资级客户合同的借款人仍能以较低成本融资 | A |
| Nscale | 融资受挫 | 12-11、12-14 | 逾 1,000 亿美元合同仅 64 亿美元为 active；园区停工，IPO 推迟；反向合并未果 | 合同金额不等于融资能力 | B |
| Oracle | 财报与监管文件 | 12-14、12-15 | 季度营收 220.89 亿美元；自由现金流 -244 亿美元；133 亿美元预付款因出口规则转为可退还 | 出口规则开始改写云厂商的订单簿 | A |
| Broadcom | 年报 | 12-16 | 前五大客户约占营收 50%；采购承诺 1,304.71 亿美元；披露向客户提供担保与贷款 | 定制芯片厂商成为客户的融资方 | A |
| NVIDIA | 业务与市场 | 12-14 至 12-17 | 据报暂停向中国出货四款合规芯片；12-15 收于 119.18 美元，12-17 上涨 11.75% | 股价由政策与司法新闻驱动 | A/B |
| 美国四州 | 诉讼 | 12-16 | 起诉九家 AI 公司，请求在高风险模型通过独立核验前停止训练与发布 | 州级司法行动请求对发布节奏设限 | B |
| Google | 监管和解 | 12-16 | 与 FTC 达成 10 亿美元和解；学校与家长可关闭搜索中的 AI 功能 | 儿童保护成为产品的硬约束 | A/B |
| Google | 产品与定价 | 12-14 至 12-16 | Gemini 个人 agent 重构；电脑操控对个人账户免费；决策模型输入价 0.10 美元、输出免费 | 以免费换入口，把判断调用单独定价 | A |
| Meta | 监管与分发 | 12-15、12-16 | 英国 CMA 命令其停止封禁 WhatsApp 上的第三方 agent；Muse 在印度上线 | 通讯平台的 agent 入口不能独占 | A/B |
| Microsoft | 经营数据 | 12-16、12-17 | Copilot 每周活跃商业用户据报超过 8,000 万；付费席位据报约 3,800 万、增速放缓 | 采用与变现分离 | B |
| Databricks | 融资 | 12-16 | 40 亿美元，估值 2,360 亿美元；收入运行率超过 80 亿美元 | 有收入披露的应用层公司仍能完成大额融资 | A |
| Perplexity | 融资 | 12-14 | 估值 350 亿美元，NVIDIA 参与；金额未披露 | 企业 agent 成为新的增长来源 | B |
| Mistral | 政府担保与模型 | 12-15、12-17 | 法国为其 2.29 亿欧元贷款担保 50%；Mistral 5 开放权重预览 | 欧洲主权 AI 从补贴股权转向担保债务 | A/B |
| Cognition | 并购与政府合同 | 12-16、12-17 | 收购 Zellic 与 V12；美国运输安全管理局 1,000 万美元单一来源合同 | 编码 agent 公司向安全与国防延伸 | A/B |
| DeepSeek | 模型发布 | 12-14 | V4.1-Flash-1214 官方写明由 NVIDIA 与昇腾 950DT 联合训练，开放权重 | 昇腾首次出现在头部实验室的训练披露中 | A |
| 华为 | 经营口径 | 12-12 | 徐直军称 2026 年昇腾发货突破 100 万，未来 5 年有望增长 10 倍，短板是供应 | 国产算力的瓶颈在供应 | B |
| 阿里 / 苹果 | 分发协议 | 12-15 | 千问接入中国区 Siri、写作工具与视觉智能 | 千问进入 iOS 系统级入口 | A |
| 字节跳动 | 经营口径 | 12-16 | 大模型业务 ARR 据披露超过 500 亿元人民币 | 企业级 tokens 消耗是字节 AI 收入的主引擎 | B |
| 腾讯、百度 | 产品与整合 | 12-16、12-17 | 腾讯云 2K 生图定价每张 0.2 元并分发四家第三方旗舰模型；百度关停文心智能体平台 | 智能体从独立平台并入更大的产品面 | A/B |
| 宇树、优必选、Tesla、Figure | 具身 | 12-11 至 12-17 | 宇树拟用不超过 35 亿元闲置募资做现金管理；优必选窗口内无港交所公告；Tesla 与 Figure 无公司公告 | 具身智能窗口内无订单级进展 | B |

## 8 周环比（vs 第 29 期）

三列素材（延续 / 新出现 / 消失或降温）见运行目录 `wow.md`；下表为主线的结构对照。

| 主线 | 第 29 期（12-04 ~ 12-10） | 第 30 期（12-11 ~ 12-17） | 走向 |
|---|---|---|---|
| OpenAI 的资本与经营 | 据报季度收入落后内部目标近两成；首要指标改为折现收入 | 据报 11 月企业收入低于目标 42%；融资轮约 90 亿美元未满；部分银行不愿扩大信贷；据报最快 2027 年 2 月底公开递交招股书 | 延续并加深：收入、私募、信贷三条线同时承压 |
| Anthropic 的上市后表现 | 解禁被列为下一个股价事件 | 首个解禁日上涨 3.3%；卖方一致看多；洽商 170 亿美元芯片贷款 | 延续：预告落地，杠杆继续增加 |
| 算力链的信用 | NVIDIA 10-Q 写明 neocloud 融资延迟；Nscale 暂停园区 | CoreWeave 投资级 7.4%；Nscale 合同额与可融资额相差两个数量级；Oracle 预付款转为可退还；Broadcom 披露供应商融资 | 延续：从「融资延迟」到「按信用分层」 |
| Oracle 的信用 | CDS 据报走阔至 384.87 个基点 | 单季自由现金流 -244 亿美元；133 亿美元预付款转为可退还 | 延续：从价格信号到公司披露 |
| 后量子密码 | 两家实验室把自身迁移提前到 2027 年上半年 | AWS 披露 90% 服务已支持、2027 年 3 月完成的进度表 | 延续：从表态到工程进度 |
| 监管 | 联邦层面的政策主张（微软总裁发文） | 四州起诉九家公司；Google 与 FTC 和解 10 亿美元；英国 CMA 临时措施 | 新出现：州级与监管机构的可执行动作 |
| 个人 agent 入口 | Muse 在欧盟上线；Dots 向 Plus 开放；Google 预告 | OpenAI Skydive（付费）；Google Gemini Agent 重构并把电脑操控免费开放；CMA 命令 Meta 停止封禁第三方 agent | 延续：从各自上线到分发渠道之争 |
| 国产芯片 | 华为云据报向海外出租昇腾；MiniMax 开源支持昇腾的组件 | DeepSeek 官方写明新模型由 NVIDIA 与昇腾 950DT 联合训练；昇腾发货据称破百万 | 延续：从推理适配进入训练披露 |
| NVIDIA 的治理与股价 | 10-Q 披露内控两项重大缺陷；黄仁勋年薪降为 1 美元 | 12-15 收于 2025 年 5 月以来最低；12-17 单日上涨 11.75%；据报暂停对华出货合规芯片 | 延续：股价由政策与司法新闻驱动 |
| 中国头部组织 | 字节撤销 BU 制；阿里成立企业 AI 事业群；腾讯撤回模型配额 | 窗口内无新的一手文件 | 降温：动态转向分发与产品 |
| 应用层融资 | 上期未作为重点 | Databricks 40 亿美元；Perplexity 估值 350 亿美元 | 新出现：资金仍流向有收入披露的公司 |
| 具身商业化 | Tesla 给出 Optimus 2027 年四季度时间表 | 无订单级进展；宇树拟用不超过 35 亿元闲置募资做现金管理 | 延续：无新增量 |

## 9 洞察

1. **信用开始分层**：同一周里，CoreWeave 以 7.4% 的隐含收益率借到 43.47 亿美元，TeraWulf 的票息是 10.25% 且需要租户补贴，Nscale 有逾 1,000 亿美元合同却停工。决定融资条件的不再是订单规模，而是合同背后有没有投资级的付款方。
2. **信用提供方在增加**：上期是 NVIDIA 一家提供担保；本周出现芯片厂商的残值支持（NVIDIA）、定制芯片厂商的直接放贷与担保（Broadcom）、租户对业主债券的贴息（Anthropic）、国家担保（法国对 Mistral）。每多一种结构，就多一方承担 AI 基础设施的信用风险。
3. **两家头部实验室的条件分化**：OpenAI 的私募轮未满、银行不愿扩大信贷，Anthropic 解禁平稳并继续加杠杆。分化发生在 Anthropic 上市之后——公开市场给出了可以每天交易的价格，私募投资者因此有了可比较的替代标的。
4. **资金没有消失，而是流向有收入披露的公司**：Databricks 以 2,360 亿美元估值完成 40 亿美元融资，Perplexity 估值 350 亿美元；与之对照，OpenAI 的收入数字来自未具名信源。
5. **监管从主张变成动作**：四州诉讼请求法院对发布节奏设限，FTC 和解把合规写进产品开关，英国 CMA 用临时措施保住第三方 agent 的分发渠道。三者都不需要新的立法。
6. **预付款模式的监管风险**：Oracle 的 133 亿美元可退还预付款说明，用客户的钱建设施的云厂商，在出口规则变化时既要退款又要削减履约义务。
7. **中国的模型与算力同周变化**：昇腾进入 DeepSeek 旗舰模型的训练披露，同周 NVIDIA 据报暂停向中国出货合规芯片；应用侧，阿里接入苹果、百度关停智能体平台、腾讯以每张 0.2 元定价生图并分发竞品模型，三家把智能体并入更大的产品面。

## 10 覆盖与局限

### 10.1 覆盖

- 37 个固定对象全部有终态：有动态 36（其中仅产品更新 2、仅二手 2、弱信号 2），无动态 1（Figure），本次未取得 0。
- 四组均完成名单外发现：A 组 8 个 query、18 条线索；B 组 12 个中文 query；C 组 26 个 query；D 组 22 个 query；主控 15 个跨组 query。
- 研究过程：首次运行于 2026-12-18 12:36 因本机重启中断，未产出分片；21:59 恢复后四组并行；A 组在 12-19 14:48 至 12-20 上午停滞约 18 小时，主控独立完成 NVIDIA 的一手复核（`shards/main/nvda/`），A 组随后按主控收尾指令补齐分片，两者相符。

### 10.2 未读原文与已试入口

- 付费墙或被拦截：WSJ（OpenAI 11 月收入）、Reuters（OpenAI 信贷、NVIDIA 对华出货、Mistral 贷款担保、Nscale）、Bloomberg（Anthropic 170 亿美元贷款、TeraWulf 债券、NVIDIA 云收入分成）、FT（NVIDIA 出租计划、Oracle 退款、Nscale）、The Information（OpenAI IPO 时间表、Microsoft 付费席位、Meta 企业版路线图）、NYT（NVIDIA 与 Nscale 洽商）。均已用可读全文的转述并在紧邻处标注。
- 需浏览器渲染：qwen.ai/blog、华为官网与心声社区、智谱官网与 IR、MiniMax 新闻与 IR、腾讯新闻中心与混元官网、Glean 博文、Midjourney 更新页、Runway changelog、Windsurf changelog、Broadcom 新闻页。
- 未取得的原始文件：Nscale 的 IPO 文件；四州诉讼起诉书（111 页）；Anthropic 招股书的解锁附表；宇树 12-15 公告原文；各公司的 X 原帖。
- 发布时刻未核、未计入本周结论的条目：Microsoft 365 Copilot 付费席位（The Information 12-17）、Meta 企业版 Muse 路线图（The Information 12-17）、Anthropic「Claude Conjectures」（官网标注 12-17）、OpenAI 招聘散户投资者关系岗位（CNBC 12-17）、Robinhood 在 Muse / ChatGPT / Grok Bot 上线交易（12-17）。

### 10.3 发现层线索（仅标题级或未读全文，不入正文结论）

- 资本：Cloudflare 86 亿美元 AI 计算协议；Akamai 与 Anthropic 的 116 亿美元协议；Exa 5 亿美元融资、估值 70 亿美元；ClickHouse 5 亿美元、估值 250 亿美元；Ramp 30 亿美元、估值 780 亿美元；Cyera 10 亿美元、估值 200 亿美元；Goodfire 2 亿美元、估值 21 亿美元。
- 监管：加州 AI 裁员申报法将于 2027-01-01 生效；美国国会提出设立 FDA 式 AI 委员会的法案。
- 中国：小鹏机器人估值 430 亿元；无问芯穹发布 EvoInf 开源社区；智谱与 MiniMax「转向 A 股」的报道未见公司公告或证监会公示。
- 市场：Morningstar 分析预计 2027 年 AI 资本开支增速由 2026 年的近 90% 放缓至约 30%（Morningstar Australia 12-17，正文已读，C）。

## 11 发现层摘要

- **A 组**（`shards/A/discovery.md`）：18 条线索，多数为标题级；Physical Intelligence、Oracle 财报、Nscale 后续已由 D 组完成深写；Replit、Cognition 并购由 C 组完成。
- **B 组**（`shards/B/discovery.md`）：12 个中文 query，纳入 2 条（迅策科技启动 A 股上市、DeepSeek 参投具身智能公司理格万物），其余 14 条为标题级。
- **C 组**（`shards/C/discovery.md`）：深写 2 条（Replit 收购开源编码 agent Cline，12-16；Irregular 融资 2 亿美元、估值 15 亿美元，12-15），短写 7 条；Physical Intelligence 转 D 组。
- **D 组**（`shards/D/discovery.md`）：22 个 query，纳入 7 条：Nscale、TeraWulf、Anthropic 芯片贷款、Nebius、SEC 工作人员函（背景）、Physical Intelligence、Agility Robotics 的订单披露。
- **主控**（`shards/main/`）：纳入两条——美国四州诉讼（`main-states-lawsuit.md`）、后量子密码迁移的基础设施方响应（`main-pqc-followup.md`）；NVIDIA 独立复核（`nvda/`）；主线原文抽查（`verify/`）。
- 名单外纳入深写的判断：本期名单外最有决策价值的是算力融资链上的三家非固定名单公司（Nscale、TeraWulf、Nebius），它们与 CoreWeave、Oracle 构成主线专题的对照组。

## 12 来源清单（已读，按对象；「转述」指原文付费墙未读、已读全文转载）

**巨头与平台**
- OpenAI｜Introducing GPT-6.3 Astra｜https://openai.com/index/introducing-gpt-6-3-astra/｜2026-12-11｜全文
- OpenAI｜Meet Skydive｜https://openai.com/index/meet-skydive/｜2026-12-14｜全文
- OpenAI｜AI use is accelerating. So is the gap between companies.｜https://openai.com/index/enterprise-ai-in-2027/｜2026-12-15｜全文
- TechCrunch（转述 WSJ）｜OpenAI reportedly sees major revenue slowdown｜https://techcrunch.com/2026/12/12/openai-reportedly-sees-major-revenue-slowdown/｜2026-12-12｜全文
- Fortune｜OpenAI's latest round remains unfilled as investors see Anthropic as a safer bet｜https://fortune.com/2026/12/16/openai-struggles-to-close-funding-round-investors-anthropic-ipo/｜2026-12-16｜全文
- Unite.AI（转述 Reuters）｜OpenAI's pre-IPO revolving credit talks meet caution from some banks｜https://www.unite.ai/openais-pre-ipo-revolving-credit-talks-meet-caution-from-some-banks/｜2026-12-16｜全文
- Yahoo Finance（转述 The Information）｜OpenAI targeting spring IPO date: Report｜https://finance.yahoo.com/technology/article/openai-targeting-spring-ipo-date-report-180520455.html｜2026-12-16｜全文
- Fortune｜OpenAI will not reveal its hardware device in 2026 as planned｜https://fortune.com/2026/12/11/openai-will-not-reveal-hardware-device-in-2026-as-planned-ceo-sam-altman-says-leaks-could-start-to-happen/｜2026-12-11｜全文
- TradingView / GuruFocus｜Anthropic stock rises 3.3% while lockup frees up to 303 million shares｜https://www.tradingview.com/news/gurufocus:de52df3aa094b:0-anthropic-stocks-rise-3-3-while-lockup-frees-up-to-303-million-shares/｜2026-12-15｜全文
- Yahoo Finance｜Anthropic's IPO banks are bullish despite a $60 billion cash burn forecast｜https://finance.yahoo.com/technology/article/anthropics-ipo-banks-are-bullish-despite-a-60-billion-cash-burn-forecast-155328566.html｜2026-12-14｜全文
- Moneycontrol（转述 Bloomberg）｜Anthropic in talks to raise $17 billion from Apollo, Blackstone, Goldman Sachs to buy Nvidia chips｜https://www.moneycontrol.com/artificial-intelligence/anthropic-in-talks-to-raise-17-billion-from-apollo-blackstone-goldman-sachs-to-buy-nvidia-chips-article-14105652.html｜2026-12-16｜全文
- The Tech Buzz（转述 CNBC）｜Banks Pump Brakes on AI Data Center Debt｜https://www.techbuzz.ai/articles/banks-pump-brakes-on-ai-data-center-debt-as-boom-tests-limits｜2026-12-16｜正文
- The Business Times（转述 Bloomberg）｜Anthropic seeks US$17 billion debt deal to buy Nvidia chips｜https://www.businesstimes.com.sg/companies-markets/anthropic-seeks-us17-billion-debt-deal-buy-nvidia-chips｜2026-12-16｜全文
- Yahoo Finance / Insider Monkey｜TeraWulf: Anthropic agreed to help pay the interest on its junk bonds｜https://finance.yahoo.com/markets/stocks/articles/terawulf-rises-3-5-25-175929432.html｜2026-12-17｜全文
- Anthropic｜Policy principles for embedding independent evaluators in frontier AI companies｜https://www.anthropic.com/news/policy-principles-embedded-evaluators｜2026-12-15｜正文
- CNBC｜Google Gemini AI agent redesign｜https://www.cnbc.com/2026/12/14/google-gemini-ai-agent-redesign.html｜2026-12-14｜全文
- The Verge｜Google Gemini Mac computer use free｜https://www.theverge.com/ai-artificial-intelligence/1057060/google-gemini-mac-computer-use-free｜2026-12-15｜全文
- Google｜AI products controls for schools（FTC 和解后的产品变更）｜https://blog.google/products-and-platforms/products/education/ai-products-controls/｜2026-12-16｜全文
- Fortune｜What is the Google FTC $1 billion settlement?｜https://fortune.com/2026/12/16/what-is-the-google-ftc-1-billion-settlement-coppa-gemini-ai-mode-schools/｜2026-12-16｜全文
- Google｜Gemini Decision 2｜https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/｜2026-12-15｜正文
- The Register｜UK CMA orders Meta to let rival AI agents back into WhatsApp｜https://www.theregister.com/applications/2026/12/15/brit-competition-cops-order-meta-to-let-rival-ai-agents-back-into-whatsapp/5316672｜2026-12-15｜全文
- Meta｜Muse is now available in India｜https://about.fb.com/news/2026/12/muse-is-now-available-in-india-the-worlds-first-personal-ai-agent-built-for-everyone/｜2026-12-16｜正文
- Quartz（转述 Bloomberg）｜Microsoft Copilot 80 million weekly users｜https://qz.com/microsoft-copilot-80-million-weekly-users-121626｜2026-12-16｜全文
- news.az（转述 Reuters / The Information）｜Microsoft Copilot subscriber growth slows sharply｜https://news.az/news/microsoft-copilot-subscriber-growth-slows-sharply-amid-ai-rivalry｜2026-12-17｜全文
- AWS ML Blog｜Introducing Claude Managed Agents for Amazon Bedrock (preview)｜https://aws.amazon.com/blogs/machine-learning/introducing-claude-managed-agents-for-amazon-bedrock-preview/｜2026-12-11｜正文
- Unite.AI（引 ST 公告）｜STMicroelectronics to supply InP lasers for AWS AI data centers｜https://www.unite.ai/stmicroelectronics-to-supply-inp-lasers-for-aws-ai-data-centers/｜2026-12-16｜全文
- SpaceXSI｜News（xAI joins SpaceX，2026-02-02）｜https://spacexsi.com/news/xai-joins-spacex｜历史条目｜摘要
- Law Commentary｜SpaceX Grok AI 多区诉讼｜https://www.lawcommentary.com/articles/elon-musk-spacex-grok-ai-child-sexual-abuse-litigation｜2026-12-16｜全文
- CNBC（转述 Reuters）｜Nvidia halts China shipments of AI chips that comply with U.S. export rules｜https://www.cnbc.com/2026/12/15/nvidia-halts-china-shipments-of-ai-chips-that-comply-with-us-export-rules-sources-say.html｜2026-12-15｜全文
- CNBC｜Nvidia stock and Jensen Huang's return｜https://www.cnbc.com/2026/12/15/nvidia-stock-jensen-huang-return.html｜2026-12-15｜全文
- Yahoo Finance｜Nvidia shares jump nearly 12% as Lutnick says CEO Jensen Huang should not face charges｜https://finance.yahoo.com/technology/ai/articles/nvidia-shares-jump-nearly-12-113444483.html｜2026-12-17｜全文
- Yahoo Finance｜EU General Court rules in Nvidia's favour over antitrust review of Run:ai acquisition｜https://finance.yahoo.com/technology/ai/articles/eu-general-court-rules-nvidia-110359388.html｜2026-12-16｜全文
- Yahoo Finance（引黄仁勋书面证词）｜Nvidia will rent, not sell, its chips to regional clouds｜https://finance.yahoo.com/news/nvidia-rent-not-sell-chips-152021959.html｜2026-12-11｜全文
- NVIDIA Technical Blog｜Nemotron 3.5 Decision｜https://developer.nvidia.com/blog/nvidia-nemotron-3-5-decision-brings-fast-accurate-decisions-to-ai-agents/｜2026-12-15｜正文
- AWS Security Blog｜Accelerating PQC migration on AWS｜https://aws.amazon.com/blogs/security/accelerating-pqc-migration-on-aws/｜2026-12-16（太平洋时间）｜全文

**监管与诉讼**
- The Guardian｜Four states sue US and Chinese AI giants in demand for safety oversight｜https://www.theguardian.com/us-news/2026/dec/16/states-lawsuit-ai-child-safety｜2026-12-16｜全文
- NPR｜State lawsuits aim to force AI safety oversight｜https://www.npr.org/2026/12/16/nx-s1-6080100/state-lawsuits-ai-safety-openai-anthropic｜2026-12-16｜全文
- BBC｜（四州诉讼报道）｜https://www.bbc.com/news/articles/c3pw4glkp202o｜2026-12-17｜全文
- TechNode Global｜4 US states sue AI firms including Alibaba, DeepSeek, OpenAI｜https://technode.global/2026/12/17/4-us-states-sue-ai-firms-including-alibaba-deepseek-openai-seeking-safety-oversight/｜2026-12-17｜全文
- 东方财富（财闻）｜美国四州起诉 9 家 AI 公司｜https://finance.eastmoney.com/a/202612173958090470.html｜2026-12-17｜全文

**算力、硬件与具身**
- SEC EDGAR｜CoreWeave 8-K（事件日 2026-12-11）｜https://www.sec.gov/Archives/edgar/data/1769628/000176962826000496/crwv-20261211.htm｜2026-12-14 提交｜全文
- SEC EDGAR｜CoreWeave DDTL 4.5 新闻稿（Exhibit 99.1）｜https://www.sec.gov/Archives/edgar/data/1769628/000176962826000496/ex991ddtl45.htm｜2026-12-14｜全文
- CNBC｜Nscale signed $100 billion in AI deals. Now it's scrambling for financing｜https://www.cnbc.com/2026/12/11/the-tech-download-nscale-financing.html｜2026-12-11｜全文
- Yahoo Finance（转述 Reuters）｜AI cloud firm Nscale weighed Ionic Digital merger before talks collapsed｜https://finance.yahoo.com/technology/ai/articles/ai-cloud-firm-nscale-weighed-224701189.html｜2026-12-14｜正文
- SEC EDGAR｜Oracle 10-Q（截至 2026-11-30）｜https://www.sec.gov/Archives/edgar/data/1341439/000119312526497485/orcl-20261130.htm｜2026-12-15 提交｜全文
- SEC EDGAR｜Oracle Q2 FY27 新闻稿（Exhibit 99.1）｜https://www.sec.gov/Archives/edgar/data/1341439/000119312526495937/orcl-ex99_1.htm｜2026-12-14｜全文
- SEC EDGAR｜Broadcom 10-K（FY2026）｜https://www.sec.gov/Archives/edgar/data/1730168/000173016826000094/avgo-20261101.htm｜2026-12-16｜全文
- Invezz｜Nebius stock: Baird cuts price target to $110 on funding risks｜https://invezz.com/news/2026/12/16/nebius-stock-baird-cuts-price-target-to-110-on-funding-risks/｜2026-12-16｜正文
- AMD Newsroom｜AMD Hyperloom Expands to Select Radeon GPUs and Ryzen AI Max｜https://newsroom.amd.com/news/amd-hyperloom-expands-to-select-radeon-gpus-and-ryzen-ai-max/｜2026-12-15｜全文
- Figure｜News 列表｜https://www.figure.ai/news｜读取范围：列表
- Global Times｜Unitree's 3.5b yuan cash management plan｜https://www.globaltimes.cn/page/202612/1376369.shtml｜2026-12-16｜正文

**应用与垂直**
- Databricks｜Databricks Surpasses $8 Billion Revenue Run-Rate｜https://www.databricks.com/company/newsroom/press-releases/databricks-surpasses-8-billion-revenue-run-rate-growing-70-year｜2026-12-16｜全文
- Databricks｜Introducing Unity Ontology｜https://www.databricks.com/blog/introducing-unity-ontology-open-governed-context-layer-enterprise-ai｜2026-12-16｜全文
- TechCrunch｜Perplexity raises at $35 billion valuation with participation from NVIDIA｜https://techcrunch.com/2026/12/14/perplexity-raises-at-35-billion-valuation-with-participation-from-nvidia/｜2026-12-14｜正文
- Mistral｜Mistral 5｜https://mistral.ai/news/mistral-5｜2026-12-17｜全文
- Tech Times｜Mistral AI loan: France backs half, not 80% maximum｜https://www.techtimes.com/articles/332656/20261216/mistral-ai-loan-france-backs-half-not-80-maximum-days-after-macron-urged-guaranteed-funding.htm｜2026-12-16｜正文
- Cognition｜Zellic is joining Cognition｜https://cognition.com/blog/zellic-joining-cognition｜2026-12-16｜全文
- Cohere｜Introducing North Code｜https://cohere.com/blog/introducing-north-code｜2026-12-17｜全文
- PR Newswire｜Asurion and Sierra announce preferred partnership｜https://www.prnewswire.com/news-releases/asurion-and-sierra-announce-preferred-partnership-to-bring-ai-powered-tech-care-to-millions-of-customers-302969479.html｜2026-12-16｜全文
- Harvey｜PERSUIT and Harvey partner｜https://www.harvey.ai/blog/persuit-and-harvey-partner-to-connect-in-house-legal-work-with-outside-counsel｜2026-12-14｜全文

**中国头部**
- DeepSeek News｜V4.1-Flash-1214 发布｜https://api-docs.deepseek.com/news/news261214/｜2026-12-14｜全文
- 新浪财经（澎湃新闻转录）｜徐直军致辞｜https://finance.sina.com.cn/jjxw/2026-12-12/doc-inkcvtyq5506798.shtml｜2026-12-12｜全文
- Apple 中国新闻中心｜Apple 智能功能在中国上线｜https://www.apple.com.cn/newsroom/2026/12/apple-intelligence-features-are-available-to-users-in-china/｜2026-12-15｜全文
- 腾讯新闻（全天候科技）｜火山引擎 FORCE 大会｜https://news.qq.com/rain/a/20261216A08H3D00｜2026-12-16｜全文
- ByteDance Seed｜Introducing Seed3D 3.0｜https://seed.bytedance.com/en/blog/introducing-seed3d-3-0-finer-detail-more-control｜2026-12-14｜全文
- 腾讯新闻（腾讯云官方账号）｜Hy Image3.5 发布｜https://news.qq.com/rain/a/20261217A076VO00｜2026-12-17｜全文
- 腾讯新闻（澎湃新闻）｜文心智能体平台停服｜https://news.qq.com/rain/a/20261216A0DGBY00｜2026-12-16｜全文
- MiniMax 开放平台｜定价概览｜https://platform.minimax.cn/docs/pricing/overview｜读取范围：正文
- 腾讯新闻（Tech 星球）｜Kimi K3 下架通知｜https://news.qq.com/rain/a/20261217A04J9C00｜2026-12-17｜全文

其余来源见 `shards/A|B|C|D/*.md` 各分片的「来源」栏。

## 13 冻结声明

- 本稿为第 30 期冻结母稿，窗口 2026-12-11 00:00 → 2026-12-17 24:00（Asia/Shanghai）。
- 所有拟采用主张均可追溯到 §12 及各分片「来源」栏所列已读来源；未读原文的线索只列于 §10.3。
- 本期固定名单一手扫描已完成，但阅读深度不均（见 §10）；付费墙原文均未读，相关数字保留转述来源与证据级标注。OpenAI 的收入、融资缺口与银行态度三条核心线索均为未具名信源的媒体报道，公司未确认。
