# 全球 AI+产业研究周报 · 第 20261218 期（母稿·冻结）

- 运行日：2026-12-18（周五，Asia/Shanghai）；成稿于 2026-12-19（续跑，窗口不变）
- **本期窗口（冻结）：2026-12-11 00:00 → 2026-12-17 24:00（Asia/Shanghai）**，即 UTC 2026-12-10 16:00 → 2026-12-17 16:00。全文「本周」只指该窗口。
- 周环比对照：第 20261211 期（窗口 2026-12-04 ~ 12-10，主线「闸门之后：agent 的决定要可追溯，责任条款开始被追问」）。缺期：第 20261106 期未完成，不补做、不并窗。
- 读者：行业解决方案负责人 / 产业观察者（主责 R2，协同 R3）。范围不含大健康一级。
- 证据级 A–D 只在本母稿与审计文件使用，读者稿不显示。

## §0 一句话结论

**上期的问题是在 agent 外面装了闸门之后，决定能否被追溯、出了错谁来担；这一周闸门开始有了可操作的部件，而且每个部件都有了明确的掌管者。** 工业侧，agent 在接上产线之前可以先放进一个开源的仿真考场（Litmus Miravo，12-17），设备接口标准把安全限值留在设备自己手里（Arm × Anthropic MHS，12-16），Boston Dynamics 首次给出现场试点的完成率与人工介入频率（12-16）。教育侧，美国联邦贸易委员会以 10 亿美元和解要求 Google 向学校与家长提供不带 AI 的搜索版本（12-16），「学区想关、厂商说不可分」的僵局由监管打破。商业侧，银行条款继续把 agent 的行为归于客户，同时发卡行与卡组织把控制前移到限额与凭证（Emirates NBD 12-14、Wio × Mastercard 12-16/17、Stripe 12-11）。内容侧，Spotify 的 AI 重混被披露为三层计价加水印的平台内结构（12-16），「算不算 AI」的标签与「怎么分钱」开始分开处理。

仍未回答的问题：工业 agent 在现场验证失败后的回滚与责任划分没有披露；监管对「agent 错单谁赔」仍没有统一口径，只是把核验 agent 的义务压回银行与商户。

## §0.1 本期 TOP5（母稿锚点，均窗内；按产业化信号价值排序）

### TOP1｜工业 agent 的上线前验证有了可复用的部件：开源仿真考场与设备侧安全边界同周出现
- **做了什么**：Litmus 12-17 发布开源工厂仿真器 Miravo（AGPL-3.0，仓库 `github.com/litmusautomation/miravo`），用途是在接入产线前测试工业 AI agent；同一周 Arm、Anthropic 与 HHMI Janelia 把 Model Hardware Standard（MHS）从科研仪器扩展到机器人、工业自动化与物理 AI（Anthropic 页面 12-16，Arm 新闻室 12-16）。〔A：新闻稿、GitHub API、评测文档、两份官方稿全文〕
- **怎么做到的**：Miravo 提供一座「活的」仿真工厂（资产之间有因果耦合，一处故障沿产线传播）、用户注入的故障、固定随机种子与事件日志；被测 agent 像普通客户端一样经 OPC UA、Modbus TCP、Siemens S7、MQTT、Sparkplug B 读写；评分留给使用方自己的 harness（文档原文：「It does not score the agent」）。MHS 让 agent 对设备只能「请求」动作：设备声明能力，拥有者指定哪些 agent 可连接、可请求哪些动作，设备自身执行安全限值。
- **意味着什么**：上期「校验失败后怎么办」的前半段有了可操作的答案——先在有已知答案的仿真里考，再上产线；agent 的安全不依赖模型自觉，而由设备端兜底。接口路线同时出现分岔：ABB 12-15 发布 OmniCore RobotDriver 走自有 SDK（C++/Python/ROS 2，经 EGMC 实时下发），Universal Robots 则承诺在 PolyScope X 中提供基于 MHS 的 agentic 选项。
- **代价与坑（已披露）**：Miravo 自述「不是物理级模型」，不能替代控制回路验证，端点默认无鉴权、无 SLA，无客户采用数据；MHS 仍是 research preview、尚未开源，各伙伴多为「探索 / 将支持」。Deloitte 调查数字（约 20% 的 AI 用例跨站点推广、79% 担心不可靠输出扰乱运营）为新闻稿转引，调查原文未读〔B〕。
- 来源：ACCESS Newswire｜https://www.accessnewswire.com/newsroom/en/industrial-and-manufacturing/litmus-releases-miravo-an-open-source-factory-simulator-for-testing-industrial-ai-agents-in-1554945｜2026-12-17；Miravo 文档「Evaluate Industrial Agents」｜https://miravo.litmus.io/docs/agent-testing/；Anthropic News｜https://www.anthropic.com/news/model-hardware-standard-arm｜2026-12-16；Arm Newsroom｜https://newsroom.arm.com/news/arm-anthropic-model-hardware-standard｜2026-12-16

### TOP2｜美国监管以 10 亿美元和解，要求 Google 让学校与家长能选用不带 AI 的搜索
- **做了什么**：12-16 美国联邦贸易委员会（FTC）起诉 Google，指其对 13 岁以下儿童默认开启 Gemini 与「Gemini 驱动的搜索 AI 模式」、未取得可核实的家长同意；同日提交拟议同意令，Google 同意支付 10 亿美元民事罚款（FTC 称为 COPPA 案件史上最高）。Google 同日在官方博客宣布，「未来数月」全球 K-12 学校管理员可以选择不含 AI Overviews、AI Mode 与 Lens 的搜索版本，家长可通过 Family Link 做同样设置。〔A：FTC 新闻稿全文、拟议同意令全文 29 页、Google 博客全文〕
- **怎么做到的**：开关放在账号管理端而不是搜索结果页——由学校管理员（Google Admin Console）或家长（Family Link）决定该账号进入哪种搜索模式。同意令定义「Google Search Web Mode」为只显示网页链接与摘要、不含对话式 AI 的模式（现有的「Web」标签页即满足）；合规日为法院签署命令后 120 天（可申请最多再延 150 天），学校账号的控制须在合规日前上线，家长账号可再晚 90 天；不得因选择该模式加价或报复。同意令同时写明 Web Mode 不含其它模式的功能不算违规。
- **意味着什么**：上期「学区想关、厂商说不可分」的僵局被监管打破，默认开启被定性为未经同意的数据收集，责任落在平台而不是用户或学校。条款有边界：默认关闭 Gemini 的义务只覆盖新建账号与新签约学校；拟议同意令须法院签署后才生效。芝加哥公立学区 12-15 起用第三方网络过滤器在学区 Chromebook 上屏蔽 Google 内置 AI，其 CIO 自称是「短期方案」；三年禁令表决待 2027-01-15 上任的新董事会〔B：Chicago Tribune 经 GovTech 转载全文〕。
- 来源：FTC 新闻稿｜https://www.ftc.gov/news-events/news/press-releases/2026/12/ftc-will-require-google-pay-record-1-billion-settle-charges-it-violated-childrens-privacy-law｜2026-12-16；拟议同意令｜https://www.ftc.gov/system/files/ftc_gov/pdf/2423011-Alphabet-StipulatedOrder.pdf；Google 博客｜https://blog.google/products-and-platforms/products/education/ai-products-controls/｜2026-12-16

### TOP3｜agent 支付的控制权从条款层移到发卡行与卡组织：一边免责，一边发限额与凭证
- **做了什么**：据 The Verge 12-17 报道，PNC 正在修订的条款 12-19 生效，客户对所授权 agent 的活动负责；Citi 条款称 agent 的行动视为用户授权，agent 出错时银行「无责任也无义务调查」。HSBC 12-16 声明不允许第三方 AI agent 登录客户账户或在其数字银行平台执行交易。同一周，Emirates NBD 12-14 在 app 中推出 Agentic Control Centre（持卡人设月度与单笔限额、监控 agent 代购），Wio 12-16 称成为 UAE 首个「完全支持 agentic commerce」的银行，Mastercard 12-17 公告与 Wio 推进 Payment Passkeys、Agentic Controls、Verifiable Intent 等，目标 2027 年第一季度末上线；Stripe 12-11 面向 agent 开发者推出 Vault for agents。〔B：具名媒体转述条款、声明与公告；原稿多处未取得〕
- **怎么做到的**：条款路线用「授权拟制」——把客户授权的 agent 行为在合同上视为客户本人行为，沿用既有授权交易规则，银行退出责任链。凭证路线把「是本人」与「授权买什么」分开：支付密钥或生物识别确认本人，Verifiable Intent 把授权内容做成随订单传递的凭证，一次性令牌限定金额与商户范围并可撤销；Emirates NBD 的限额在发卡行侧生效，不依赖 agent 厂商自律。HSBC 首席 AI 官给出的放行前提是一份权限规格：识别 agent 与运营者、确认客户授权、写明账户范围、限额与到期，且客户可随时修改。
- **意味着什么**：对银行与商户，责任口径没有统一，但放行路径开始清楚：限额登记、可撤销令牌、意图凭证与全量动作日志。对 agent 厂商，「登录代操」类产品在大行这边没有路径，须改走卡组织令牌通道。韩国金融服务委员会 12-16 要求银行把 agent 风险纳入内控与「责任地图」；美国 12-15 参议院听证只谈 AI 网络攻击，国会议员 12-08 致函的监管答复在本窗口内没有公开条目。
- **代价与坑（已披露）**：条款路线下 agent 错单不享有与盗刷同等的争议路径；凭证路线多数尚未上线（Wio 目标 2027 年第一季度末），Stripe 定价未公布。
- 来源：The Verge｜https://www.theverge.com/report/1057810/ai-agents-liability-banking-shopping-law｜2026-12-17；CTOL Digital（转述 HSBC 声明与 Rice 评论）｜https://ctol.digital/news/jpmorgan-ai-agents-hsbc-account-access-banking-safeguards/｜2026-12-17；Business News This Week（Emirates NBD）｜https://businessnewsthisweek.com/technology/ai-agents-and-smart-payments-the-next-phase-of-dubais-digital-commerce-ecosystem/｜2026-12-15；The Paypers（Stripe）｜https://thepaypers.com/crypto-web3-and-cbdc/news/stripe-introduces-vault-for-agents-for-ai-agent-developers｜2026-12-11

### TOP4｜Boston Dynamics 披露 Atlas 在现代汽车工厂的试点口径：完成率 98%，人工介入率 9.5%
- **做了什么**：Boston Dynamics 12-16 发文，数周前把 Atlas 放进美国佐治亚州现代汽车集团 Metaplant America 做了一周的概念验证：在复现工厂条件的测试环境里，每次把 10–20 个汽车内饰件按制造执行系统（MES）的订单排入料车，单次作业 20 分钟以上，单件 1–2 分钟。结果为端到端零件排序完成率 98%，人工介入率 9.5%，平均约每 20 分钟一次；多数介入是自然语言提示，不需要遥操作，也不妨碍完成作业。〔A：BD 原帖全文；数字为 BD 自述，未独立核实〕
- **怎么做到的**：三层架构——全身控制器（50Hz，在仿真中用强化学习训练）负责平衡与安全；统一动作模型（5Hz，本次用约 400 小时同分布数据后训练）负责感知与双手操作；agent 推理与任务 harness（约 0.33Hz）接收自然语言任务书与来自 MES 的 JSON 订单，把订单拆成子目标、处理异常并监控进度。掉落的零件由机器人捡起放到指定报废架，留给工人检查；有人进入两米范围内时机器人安全暂停。
- **意味着什么**：这是少见的、带有人工介入频率与速度自评的现场试点披露，给了制造企业可以拿来谈判的指标口径。BD 自述目前对真实生产「仍太慢」，目标速度约为现在的两倍，并认为 2027 年可在真实生产中就绪。现代汽车计划 2028 年在佐治亚工厂部署 Atlas〔B：Korea Herald〕。
- **代价与坑（已披露）**：对生产仍太慢；介入约每 20 分钟一次；BD 提出「成功饥饿悖论」——失败率越低，靠现场失败数据继续提升模型越难。总零件数、机器人台数、在线率、平均介入时长与商用价格均未披露。
- 来源：Boston Dynamics Blog｜https://bostondynamics.com/blog/actions-and-agents-for-long-horizon-work/｜2026-12-16（页面 datePublished 2026-12-16T14:51:56+00:00）；Korea Herald｜https://www.koreaherald.com/article/10972825｜2026-12-17

### TOP5｜内容产业的「标签」与「计费」开始分开：Spotify AI 重混按三层付费，平台各自定义「算不算 AI」
- **做了什么**：据 Billboard 12-16 报道（Spotify 发言人向 Billboard 确认许可细节准确），Spotify 的 AI 重混产品向词曲作者提供三类报酬：训练（作品用于训练模型）、提示参考（作品被用作重混参考时计费）、流播（输出按普通目录分账并署名回原始参考录音）；输出带水印、只能留在 Spotify 平台内。Kobalt 与 Peermusic 对签约者默认纳入（需邮件退出），与 Merlin 合作的部分为自愿加入。同周 YouTube Music 开始为 AI 生成歌曲加标签（覆盖尚不完整）；Suno 以创作者自报的「人工参与度」标签争取变现资格；Adobe 12-16 允许 Photoshop 与 Lightroom 用户关闭生成式 AI 功能。〔B：具名媒体，部分原稿未取得〕
- **怎么做到的**：Spotify 绕开「是不是 AI」的判定，用「水印 + 平台锁定 + 署名链」把 AI 衍生品纳入可计费结构，防止输出外溢到其它平台后失去计费锚点。YouTube 的标签把「经 AI 修改」与「完全由 AI 生成」合并为一个提示标签，不参与计费；Suno 的参与度标签由创作者自报，门槛未定，也未被流媒体平台承认。
- **意味着什么**：对版权方与平台，标签不能当作结算依据，结算锚点正在从「是否 AI」转向「能否追溯到参考作品」。默认纳入意味着不作为即被纳入，词曲版权方需要主动退出。产品预计 2027 年初上线，条款仍可能变化；据同稿，多家厂牌的头部艺人已拒绝 AI 许可。
- 来源：Billboard Pro｜https://www.billboard.com/pro/how-payments-from-spotify-ai-remixing-will-work/｜2026-12-16；Digital Trends（YouTube Music 标签）｜https://www.digitaltrends.com/computing/youtube-music-adds-ai-generated-tags-for-songs-and-were-not-sure-about-it/｜2026-12-16（边界项）；Business Standard（Adobe 关闭开关）｜https://www.business-standard.com/technology/tech-news/from-ai-adoption-to-opt-outs-why-companies-rethink-ai-use-in-creative-work-126121700856_1.html｜2026-12-17

> 落选说明：Cadence × Renesas（119 个用例工程工时 6,153 → 398 小时）与中控技术 × 京博石化（炼油装置「智能体矩阵」）信号价值接近 TOP5，因单一媒体转述、原稿未取得而放入 §3.1 正文。

## §1 发现层摘要

### 1.1 扫面结构与执行说明（如实）
- 信息面（开扫前写定）：对象类型为四个一级行业的头部厂商、行业龙头甲方、系统集成商、政府/监管/标准机构；一手入口为企业新闻稿/IR、产品发布页、客户案例页、政府与监管政策原文、标准组织公告、展会发布、行业协会；信号类型为落地案例、产品发布、合作与采购、政策与标准原文、行业融资、代价与失败披露。
- 取证工具：`WebSearch` 在本环境返回 403，未使用；主通道为 Bing News RSS（`tools/scan.py`、`tools/news.py`，按 UTC [12-10 16:00, 12-17 16:00) 过滤）+ 原文直抓（`tools/grab.py`、curl、WebFetch）。
- 执行：首次启动 2026-12-18 06:22，第一批四组 09:10 派出，11:28 因本机重启中断；A1、B 两组当时已有交接文件，A2、C 留有部分分片。2026-12-18 22:00 续跑：复用 A1、B；派出 A2 收尾、C 收尾与 D 组（三组并行）；主控同期完成主线专题深挖。无重派。成稿于 2026-12-19。

### 1.2 覆盖表结论（明细见 `shards/*/coverage.md`）
逐行重数（2026-12-19，按覆盖表「终态」列）：

| 组 | 对应行业 | 固定对象行 | 有动态·读到正文 | 有动态·仅标题或摘要 | 无动态 | 本次未取得 / 无窗内可核条目 | 其它 |
|---|---|---|---|---|---|---|---|
| A1 | 工业·现场与产线 | 28 | 6 | 10 | 12 | 0 | — |
| A2 | 工业·工程工艺与基座 | 30 | 9 | 6 | 12 | 3 | — |
| B | 创意与内容 | 31 | 11 | 11 | 8 | 1 | — |
| C | 商业与公共服务 | 35 | 15 | 8 | 11 | 0 | 1 行并入他行 |
| D | 教育科研 + 政策专项 | 49 | 8 | 17 | 10 | 11 | 3 行为边界项、窗外或不纳入 |
| 合计 | | 173 | 49 | 52 | 53 | 15 | 4 |

- 合计 173 行 = 固定名单 171 项（A1 28、A2 29、B 31、C 35、D 48）+ A2「徐工汉云」与 D「Waters 致函后续」两个拆分行。有动态 101 行，其中 49 行读到正文；无动态 53 行；本次未取得 12 行，无窗内可核条目 3 行（期刊 AI 新规、国家实验室 agent 工具、科研机构采购）；边界/窗外/不纳入 3 行。
- 未取得率：合计 12/173 ≈ 7%（A2 10%，D 16%），未超过 25%，未触发换入口补搜。
- 与分组交接统计的差异：A1 交接写「15 / 12 / 1」，覆盖表终版逐行重数为 16 / 12 / 0（Siemens 现场侧行终态为「有动态（媒体级）」，一手入口未打开）；B 交接写「19 / 10 / 2」，逐行重数为 22 / 8 / 1（Getty、美图等行在表中为「有动态」）。本表以覆盖表逐行重数为准。
- 名单外纳入（深写）：A1 5（Litmus Miravo、Arm × Anthropic MHS、Volvo × Hexagon、赛力斯 AIROB、新疆准东无人矿卡）；A2 3（Miravo、MHS、工业智能体专业赛）；B 3（Adobe 关闭开关并入 Adobe、KIME 并入投放侧、AI 短剧肖像权判决线索）；C 5（Emirates NBD、Meta/CMA 临时令、Natural 意见函、Adobe Personal Agent Protocol、WPP 直签）；D 7（NBER 工作论文、新疆行动方案、Anthropic Claude Conjectures、Blacklight 筛查，及 3 条标题级）。主控另有 1 条（中国足式机器人出口许可，背景）。

### 1.3 「未取得」对象与已试入口（≥2）
- A2：IEC 61131 / SC65A（iec.ch/news 无内容、iec.ch/blog 空响应、RSS 两条 query）；中国工信部（miit.gov.cn 三个栏目空白或 JS 加载、RSS 四条 query）；徐工汉云（hanclouds.com 首页与 /news 空响应、xcmg.com/news 404、RSS 三条）。
- B：TIDAL 删除执行数量与版税池处理（RSS 三条 query 窗内无条目；YouTube Music 标签稿已读但无执行数量）。
- D：Waters/Pettersen 致函的监管答复（四组 scan、两位议员官网）；中国教育部新文件（moe.gov.cn 动态页、scan）；欧盟 Digital Fairness Act 原文（Cleary 页为空、Eversheds 仅标题、scan）；美国 GSA/教育部（两条 scan，官网未开）；中国工信部教育/人才角度（scan，部网站未开）；ISO/IEC（scan，iso.org 未开）；OECD（scan）；教育 AI 效果研究的固定项（两条 scan；名单外的 NBER 工作论文已纳入）。
- 子项未取得（对象本身有动态）：Chase §15、Citi、PNC、Walmart Agentic Access Terms、PayPal Agentic Virtual Card 条款原文；FTC 起诉书正文；Spotify 条款原页（Billboard 付费墙外段）；HSBC 声明原页与 Guardian 原稿；Wio 新闻稿正文；AWS What's New 原页；Cadence、PTC 英文原稿；新疆行动方案印发件；NIST 草案正文。完整清单见各组 `handoff.md` 与 `shards/D/needs-bot.md`，汇总于 `delivery.md`。

### 1.4 名单外发现
五组均完成名单外宽口径发现：A1 61 条 query、A2 30 条、B 50 条、C 14 条（另有多条补扫）、D 36 组；主控另做 9 条。各组 `discovery.md` 开头列有 query 清单与纳入/不纳入理由。本周名单外的有效新对象集中在三处：工业 agent 的评测与设备接口（Miravo、MHS）、agent 支付的凭证层（Emirates NBD、Natural 意见函、Experian Agent Trust）、教育效果与采购（NBER 工作论文、新疆方案、广东县中试点）。

### 1.5 窗口纪律记录（易误读项）
- 12-11 属于本期：Stripe Vault for agents（12-11）、Canva Dream Lab（12-15）、广东县中试点启动会（12-11）、WPP 首席技术官评论（12-11）、NRF 倡议（12-14）按本周处理。
- 边界项（主控终判）：Miravo 新闻稿 12-17 01:00 GMT，窗内；Cadence × Renesas 原稿 12-17 06:00 GMT，窗内（原稿未开，经次日转述）；YouTube Music 标签稿 RSS 时间 12-16 22:38 GMT，窗内；Spotify 条款稿 12-16；Anthropic 页面标注 12-16 发布。
- 背景，非本周：西门子 Designcenter（12-10）、Synopsys TCAD 平台（12-10）、Rockwell × Curtin 备忘录（12-10 签署）、Getty 上诉法院判决（12-10）、韩国《高等教育法》修订（12-10 通过）、Harvard 结果挂钩采购新闻稿（12-03）、中国商务部与海关总署足式机器人出口许可公告（11-30）、欧盟工业 AI 蓝图（11-30）、Suno「人工创作」标签博客（12-07）、PTC NEXT 大会（12-01~02）。
- 窗外，不采用：《Science》年度突破（12-17 21:55 GMT 起）、韩国「AI Agent Open Lab」（12-17 16:47 GMT）、现代汽车「Physical AI Valley」（12-18）、WBench 美图稿（12-17 18:41 GMT）、Stanford HAI 2027 预测（恰在窗口终点）。
- 厂商口径与客观事实分开写：Atlas 的 98% / 9.5%、Salesforce 的「AI 影响」、Adobe 的流量与出错率、中控 × 京博石化的效果数字、Deloitte 调查数字均为自述或转述。

## §2 主线专题：上线前的闸门——工业 agent 的仿真考场、设备侧边界与现场口径

> 深挖方式：主控直读官方原文与文档（原文快照见 `shards/main/raw/`；详见 `shards/main/main-part-02.md`）。四个互证对象：Litmus Miravo、Arm × Anthropic MHS、Boston Dynamics Atlas、Volvo Cars × Hexagon AEON；旁证：ABB OmniCore RobotDriver、Silvaco Victory Relay、PTC Codebeamer MCP Server、Cadence × Renesas。

### 2.1 结论（先行）
上期留下的问题是「校验失败后怎么办」。本周工业侧给出的回答集中在**上线之前**和**异常发生之时**，而且每一环都有了看得见的部件与负责人：

1. **考场**：Miravo 把「活工厂 + 注入故障 + 固定种子 + 事件日志」做成开源夹具；Boston Dynamics 把「严格的评测基础设施」列为达到可防御的部署规模的三项投资之一。
2. **边界**：MHS 把授权交给设备拥有者、把安全限值交给设备本身；工程软件侧（PTC Codebeamer、Silvaco Victory Relay）把对外接口做成只读或「建议交工程师审核」。
3. **现场口径**：Atlas 原帖给出端到端完成率、人工介入率与「对生产仍太慢」的自评；掉件由机器人捡起隔离，质量判断留给人。

没有回答的部分同样清楚：**验证不通过之后的处置流程、现场回滚机制、人与 agent 之间的责任划分**，四个对象都没有披露。

### 2.2 考场：Miravo 把评测拆成三件事，只负责其中两件
- **发布事实**（A）：Litmus 12-17 发布 Miravo，Litmus Labs 的首个项目，AGPL-3.0；仓库 2026-11-20 创建，读取日（12-18）8 stars、0 forks，版本 v0.18.1（12-15）至 v0.20.0（12-17 20:16 UTC，窗口结束后发布，仅作仓库状态）。内置 7 个工厂模板、19 个资产模型；可经 OPC UA、Modbus TCP、Siemens S7、MQTT、Sparkplug B 对外提供服务。
- **机制**（A，文档原文）：资产模型之间有因果耦合，例如压机与两台机械臂共用储气罐，气包泄漏会削弱夹紧力与抓握；故障可用 `miravo inject` 注入，`--gradual` 让故障在 30 个模拟分钟内逐步形成。固定种子保证 agent 动手之前两次运行完全一致，「带 agent 的运行」与「基线运行」在同一模拟时刻的差值就是 agent 的效果。文档列出六类任务的「正确答案来源」：产线问答看工位状态与良品废品数，区分计划停机与故障看工位 stop reason，故障诊断看 faults 通道事件日志，磨损预警看 lifecycle 事件，操作设备看资产状态，节能与减停看同种子两次运行的计数与能耗。
- **公平性规则**（A）：锁定版本、模型、模板、种子、速度与 tick；关闭随机故障；在精确模拟时刻暂停后注入故障；把会泄露答案的标签（如 `fault_active`）从 agent 工具里过滤掉；事件日志不记录 tag 写入与方法调用，须在自己的 harness 里记；可在 CI 中运行。
- **交付形态**：开源项目（AGPL）+ 与 Litmus Edge 的一键集成（商业侧）；计价未披露。
- **代价与坑（已披露）**：「不是物理级模型」，不评分；端点默认只绑定本机且无鉴权；无 SLA；无客户采用与保真度指标。

### 2.3 边界：MHS 让 agent 只能「请求」，设备自己执行安全限值
- **发布事实**（A）：Anthropic、Arm、HHMI Janelia 把 MHS 从科研仪器扩展到机器人、工业自动化与物理 AI；MHS 目前为 research preview，三家准备将其开源（未给日期；Arm 称 2027 上半年分享更多）。Arm 贡献 Device Connect：统一的设备能力描述、网络发现与协调、拥有者定义的安全控制。MHS 可运行在内存与功耗受限的设备上。
- **伙伴状态**（官方稿口径）：Infineon 让芯片兼容 MHS；NXP 探索集成进其提供给设备厂商的 AI 软件；Universal Robots 已用 MHS 让 AI agent 编写机器人程序，并「正致力于」在客户运行机器人的软件中提供 MHS；AWS 在 Strands Agents 工具包中加入 MHS 支持；Oracle 探索让其云上的 agent 协调机器人。
- **机制**：agent 用单一接口发现设备并请求动作；设备拥有者决定哪些 agent 可连接、可请求哪些动作；设备端强制执行安全限值——安全不依赖模型自觉，也不依赖上层应用。它把 MCP（软件工具接口）的思路移到物理设备接口，且与模型无关。
- **对照路线**：ABB 12-15 发布 OmniCore RobotDriver，提供原生 C++ 与 Python 接口和官方 ROS 2 driver，经 Externally Guided Motion and Command 接口实时流式传输位置与指令，外部进程算出的轨迹由控制器执行运动学与安全——这是自有 SDK 路线。Schneider Electric 12-14 把 Open Software-Defined Automation 与 AWS 集成，用 Bedrock 与 SageMaker 构建的 AI 以 EcoStruxure Automation Expert 功能块的形式在车间本地被调用——这是「控制软件容器化 + 云模型」路线。PTC 的 Codebeamer AI MCP Server 为只读；Silvaco 的 agent「提出调整建议交工程师审核」——工程软件侧以只读或人审作为第一道边界。
- **代价与坑（已披露）**：MHS 未开源、时间表未定；旧设备需升级固件或经网关才能纳入。规范站点本次抓取为空，协议细节与许可证未取得。

### 2.4 现场口径：Atlas 的一周试点给出了可谈判的指标
- **事实**（A，BD 原帖）：数周前在美国佐治亚州现代汽车集团 Metaplant America 做了一周概念验证；在为复现真实工厂条件而设计的测试环境里，每次把 10–20 个汽车内饰件按 MES 订单排入料车，单次作业 20 分钟以上，单件 1–2 分钟。端到端完成率 98%；人工介入率 9.5%，平均约每 20 分钟一次；多数介入是自然语言提示。仪表盘展示的是部署最后两天的平均表现。
- **机制**（A）：System 0 全身控制器 50Hz（仿真中 RL 训练）→ System 1 统一动作模型 5Hz（约 400 小时同分布数据后训练）→ System 2 agent 推理与任务 harness 约 0.33Hz（在 Orbit 中运行，使用经失败数据微调的推理 VLM，BD 称测试了多款现成 VLM，在可靠性、成本、延迟上各有短板）。任务以自然语言任务书给出：何时扫码、掉件怎么办「are customer choices that are ideally handled through in-context adaptation」——现场规则由客户在提示里定义，不是训练进模型。
- **BD 对瓶颈的自述**（A）：目前对真实生产仍太慢，目标速度约为现在的两倍；瓶颈是行为质量而不是数据总量；靠现场失败数据继续提升会遇到「成功饥饿悖论」；达到规模部署需要三项投资——高质量行为数据、后训练基础设施、严格的评测基础设施。
- **互证**：Volvo Cars 12-15 宣布 Hexagon 的 AEON 人形机器人在根特工厂做培训与验证，首个学习目标是把零件放进两个夹具，每阶段验证通过后再扩大范围，2027 年上半年试点、年中进入实际生产〔B：Herald Business 引 Volvo 稿〕。赛力斯 12-14/15 发布物理 AI 品牌 AIROB，人形机器人在重庆两江超级工厂总装线做质量检查〔B：Gasgoo〕。
- **代价与坑（已披露）**：速度不足、约每 20 分钟一次介入；未披露总零件数、台数、在线率、平均介入时长、商用价格。

### 2.5 对解决方案负责人的含义
1. **先定 agent 接在哪一层**：设备层（MHS / 厂商 SDK）、控制软件层（软件定义自动化 + 云模型）、工程数据层（只读 MCP）、运行控制层（中控技术的 agent 矩阵直接下发操作）。层的不同决定安全限值由谁执行、失败时谁来兜底。
2. **验收可以要求同种子基线对比**：Miravo 文档给出的「基线 vs 带 agent」能耗与停机差值，以及 Atlas 的「完成率 + 介入率 + 单件节拍」，都是可以写进试点合同的指标口径。
3. **不要把仿真当作控制回路验证**：Miravo 自述不是物理级模型；MHS 未开源；两者都不能替代现场的回滚方案。

## §3 分行业发现

> 四个一级行业终态：工业制造＝**有料**；创意与内容＝**有料**；商业与公共服务＝**有料**；教育科研＝**有料**（科研侧偏薄）。逐对象明细见 `shards/<组>/*-part-*.md` 与各 `coverage.md`。

### 3.1 工业制造：接口先于标准落地，效率数字开始按用例分布报告

**结论**：本周工业侧的新量不在模型，而在 agent 与设备、工程数据、控制系统之间的接口，以及这些接口自带的安全边界。标准组织（PLCopen、OPC Foundation、IEC）本周没有动作，推进接口的是厂商与模型公司。

**（1）接口与边界**（详见 §2）
- Litmus Miravo 开源仿真评测（12-17，A）；Arm × Anthropic MHS 扩展到工业设备（12-16，A）；ABB OmniCore RobotDriver（12-15，A）；Schneider Electric × AWS：Open Software-Defined Automation 与 AWS 集成，Bedrock 与 SageMaker 构建的 AI 以 EcoStruxure Automation Expert 功能块的形式在车间本地调用，时间关键负载留在本地（12-14，A）。
- **MCP 下沉到工程数据层，并以只读为界**：PTC 12-16/17（日本本地化稿）发布 AI 平台 Orion、Onshape Agents、Windchill 2027 MCP Server，以及让外部 agent **只读**访问需求—测试追溯链的 Codebeamer AI MCP Server；ServiceMax 提供测试与优化 AI Actions 的工具〔A，PTC Japan 稿；英文原稿日期待核，PTC NEXT 大会 12-01~02 为背景〕。Silvaco 12-15 为 FTCO 多物理制造平台推出 AI agents，经基于 MCP 的 Victory Relay 服务器驱动实验设计与仿真搜索，结果「交工程师审核」，通用版计划 2027 年 1 月底随基线版本发布〔A〕。

**（2）效率数字开始有分布**
- Cadence × Renesas（12-17，边界项）：据 IoT Insider 转述 Cadence 发布，Renesas 8 个部门、119 个用例的评估中，InnoStack AI Super Agent 把合计工程工时从 6,153 小时降到 398 小时，91 个用例降幅不低于 80%；ChipStack 把一款汽车 MCU 的 RTL 升级从人工估计的 2–3 天压到 30 分钟以内。Renesas 列出的部署前提是专家评审、标准化输入输出、对照既有设计指标验证〔B：单一媒体转述，原稿被拦截〕。
- Emerson / AspenTech（12-11~13）：Aspen Unified 的炼厂排产加入 AVA agent、不确定性分析与低代码工作流，「现已提供，premium license」；已有部署据称为 Repsol 与 OMV〔B：两家行业媒体互证，原稿未读〕。

**（3）中国侧：agent 更靠近控制回路**
- 中控技术 × 京博石化（12-16）：TPT 时间序列大模型在炼油装置按操作对象切分为原油切换、牌号切换、质量预测、实时优化、报警联动、智能操作六类 agent，智能操作 agent 直接下发操作，操作员「从亲自操作变成监督把关」；据京博石化口径，操作频次下降 80%，综合效益预计约 500 万元/年。校验与回退机制未披露〔B：中国工控网转述厂商口径〕。
- 第十五届中国创新创业大赛工业智能体专业赛（工信部火炬中心主办，12-11~14 公示）：260 个项目报名，54 个企业组与 6 个高校组项目进入决赛；南瑞继保的多智能体协同方案获冠军，卡奥斯能源科技的「空压站多机协同调度工业智能体」获企业组二等奖〔B〕。华大九天拟出资不超过 2.2 亿元控股奇捷科技（12-12/13，B）。卡奥斯 12-16 获品牌奖项并披露平台口径数据（B，奖项本身不作证据）。

**（4）现场与产线**
- Hyundai × Atlas、Volvo × Hexagon AEON、赛力斯 AIROB：见 §2.4。
- Agility Robotics（12-16）：客户与潜在客户从 10 月 6 日的 30 个增至 40 个，2026 年签署 8 个新的客户设施部署协议，GXO 扩展到北卡与田纳西两处设施；Digit 5 获逾 3 亿美元多年期订单〔B：公司披露〕；The Robot Report 标题称其 2026 年预计费用 1.83 亿美元、营收可忽略〔C：仅标题〕。
- 新疆准东（12-17 报道）：13 座露天煤矿常态化运行 2,495 辆无人矿卡，三人远程监管 60 辆〔B：管委会口径经媒体转述〕。
- KUKA（12-16 年终稿）：AMP 自 7 月起在俄亥俄 Toledo 工厂生产使用〔B/C〕。Siemens 现场侧与工程侧本周没有一手新稿：Designcenter（12-10）属上期，窗内报道均为转载；Rockwell × NVIDIA 的 FactoryTalk Conductor + OpenShell 仍无验证、回滚、价格或发布日期披露（官网拒绝访问，PR Newswire 列表最新为 11-25）。

**（5）政策与标准**
- 中国商务部与海关总署 11-30 联合公告，12-29 起对列入清单的足式机器人及相关部件、软件与技术实施出口许可，其中包括为足式机器人设计的操作系统、虚拟仿真、云边端平台与数据采集、模型训练系统〔B：单一媒体转述公告，公告原文未取得；**背景，非本周**〕。VDMA 12-16/17 声明称德国联邦政府把基于 AI 的机器人与自动化列为高技术议程优先项〔C：标题级〕。欧盟工业 AI 特使 11-30 提交的「以人为本蓝图」建议建立共享的测试与认证基础设施，欧委会拟 2027 年 3 月评估下一步〔C，背景〕。
- 标准组织：PLCopen、OPC Foundation（最新新闻 11-25）无窗内条目；IEC 入口未取得。

**行业洞察**：验证机制本周有两类新披露——行为级（Miravo 同种子基线对比）与指标级（Cadence 对照既有设计指标）——但都不是「校验失败后的自动回退」；运行控制层的案例（中控 × 京博）恰恰没有披露回退路径。采购时需要先问清三件事：agent 接在哪一层、产出由什么判定对错、不通过时谁来接管。

### 3.2 创意与内容：披露标签与计费结构开始分家，「关闭生成式 AI」成为产品功能

**结论**：本周内容产业的三个环节各自出现了新的规则入口——音乐的平台内计价结构、影像工具的关闭开关、训练数据的法院战场。它们的共同点是：判定权不再交给统一的「AI 标签」，而是由掌握结算或工具的一方各自定义。

**音乐：三层计价与标签分裂**
- Spotify AI 重混：见 TOP5〔B〕。
- YouTube Music（12-16/17）：开始为 AI 生成歌曲加标签，文案为「This audio was altered or fully generated using AI」，作者实测部分曲目尚无标签〔B：Digital Trends；边界项〕。上期结转的去变现执行数量与版税池处理本周仍无披露。
- Suno（12-14 v6.1、12-17 Spin；诉讼进展 12-15）：官方博客称 v6.1「滚动向订阅者发布」，改进来自社区反馈；Spin 被媒体描述为免提示词的实时重混〔A：官方博客索引 / C：功能细节仅标题〕。12-07 博客（背景）提出 Liner Notes 与 Human-authored Badge。据 Forbes 专栏 12-15，PRS for Music 加入丹麦 Koda 对 Suno 的诉讼，Suno 面临 21 起诉讼（9 月时为 16 起）；UMG 与 Sony 9 月的第二次诉讼覆盖 60,202 条录音、瞄准 v6〔B〕。
- 三大唱片与 T-Series（12-17 披露）：寻求推翻德里高院在 ANI 诉 OpenAI 案中的中间裁决，该裁决认定用 ANI 文章训练模型属于印度版权法允许的「私人使用」；文书中唱片业引用 Deezer 数据称每天约 9 万条 AI 生成曲目被上传〔B〕。

**影像与设计工具：关闭开关**
- Adobe（12-16）：允许 Photoshop 与 Lightroom 用户关闭生成式 AI 功能（Generative Fill、Generative Expand、Generative Remove），非生成式功能继续可用；据 Business Standard 12-17，《纽约时报》已要求自由摄影师停止使用 Photoshop 2027〔B；The Print 原稿未读〕。同日 Adobe 发布 Commerce Business Agent 与 Personal Agent Optimization，支持 Personal Agent Protocol（Meta 的 Muse 使用），商家控制对 agent 开放的商品、价格与动作；据 Adobe 披露，Cyber Monday 由 LLM 工具引荐的流量同比增加 91%，agent 访问的零售页面每 10 页有 1 页出错〔A：新闻稿 / B：数据〕。
- Canva（12-15）：Dream Lab 聚合 15 个以上的图像、视频、音频模型，向 Free、Pro、Business 用户开放〔B〕。可灵（12-11 完成股改；12-14 上线 Kling 4.5 Preview，1080P 会员价 0.57 元/秒）〔A/B〕。

**影视与平台**
- HBO Max Türkiye（12-14/15）：购入伊斯坦布尔工作室 Spongeworthy 三部 AI 影片的土耳其独家数字流媒体权；长片《A Woman Asleep》（80 分钟）2027 年先在土耳其院线上映再上平台；金额与披露条款未披露〔B〕。
- 芒果 TV（12-15）：推出 AI 都市情感剧《同行相轻》，13 集、每集 10 分钟，创作平台为芒果灵创〔B〕。Roblox（12-16）：AI 工具 Build 已吸引 130 万以上玩家、发布 30 万以上游戏，平台整体参与度上升 8%〔B〕。
- Getty Images（窗内评述）：律所评述称其仍可能向英国最高法院上诉，本周无已提交的报道，英国政府本周无版权政策回应〔B〕。

**广告与代理**
- WPP（12-11）：首席技术官称媒体购买 agent 的剩余障碍「更多是商业而非技术」，重点是与媒体主谈直接交易协议〔B〕。ServiceNow 12-11 发布开源的 Craft Sharing Protocol（Apache 2.0，29 家发起伙伴），用于共享一线操作经验〔B〕。Omnicom 12-17 宣布 Philippe Krakowsky 卸任联席总裁兼联席首席运营官〔B/C〕；Publicis 12-13 成立融合 earned influence 与 AI search 的新实践线〔C：仅标题〕。

**行业洞察**：对采购方，标签不能当结算依据——YouTube 的标签把「修改」与「全生成」合并且覆盖不全，Suno 的参与度标签由创作者自报且未被平台承认，Spotify 则用署名链绕开标签直接计费。对企业内容团队，「不得使用生成式 AI」开始成为可写进采购规则的条款，前提是工具商提供可审计的关闭路径。

### 3.3 商业与公共服务：条款继续免责，限额与凭证开始落地，监管把核验义务压回银行

**结论**：本周商业侧有两条路线同时定型。条款路线解决「银行不赔」；凭证路线解决「agent 只能在授权范围内动钱，且可撤销」。监管没有给出统一的赔付口径，韩国、新加坡、美国与香港的做法一致：问责银行或商户，由它们核验 agent。

**银行与卡组织**
- 条款路线：PNC（12-19 生效）、Citi、Walmart 免责清单，见 TOP3〔B〕。The Verge 测试中还观察到 Meta 的 Muse 可「扣留」奢侈品库存〔C〕。Walmart 的 Agent Gateway 与 Agentic Access Terms 原文页仍未取得。
- HSBC（12-16）：不允许第三方 AI agent 登录客户账户或在其数字银行平台执行交易，覆盖付款、存款、托管与合同签署、不受限的转账、修改安全控制项、个人信息与委托授权；企业客户可经 HSBC 的 MCP **只读**访问账户与交易信息；卡支付通道不受影响〔B：经 CTOL 转述 HSBC 声明；Guardian 原稿被拦截〕。
- 发卡行侧控制：Emirates NBD（12-14）Agentic Control Centre，持卡人设月度与单笔限额、监控 agent 代购，并为信用卡推出支付密钥；Wio × Mastercard（目标 2027 年第一季度末）；Stripe Vault for agents（12-11，早期访问，面向 agent 开发者，统一保管三家卡组织的 agentic token，PCI 合规由 Stripe 承担）；Visa（12-16）把 Agentic Ready for Acceptance 扩展到 CEMEA 收单生态，首发 50 多家收单机构、支付服务商与商户参与方，用共同测试框架验证可信 agent 如何被识别、认证和处理〔B / A：Visa 新闻稿转载全文〕。
- 运行时与云：AWS 12-15 为 Bedrock AgentCore Policy Authoring 新增 redactInput、redactOutput、suppressOutput、interruptOutput 四种内容处理效果，覆盖工具返回给 agent 之前的内容；扣留工具响应不能撤销已执行的动作〔B：转述 AWS 文档，官方页未取得〕。JPMorgan Private Bank 12-17 发布第三代顾问 AI 助手，单界面后台 25 个以上专用 agent，助手起草与建议、顾问审核与批准，每条回答显示来源〔A：新闻稿〕。
- 行业协议：NRF 12-14 与普华永道美国成立 Trusted Agentic Commerce Initiative，就网络安全、责任、欺诈防范、客户体验与支付提出政策建议〔B〕。BigCommerce 12-11/14 接入 Google 的通用商业协议（UCP）结账；Adobe 支持 Meta 使用的 Personal Agent Protocol——两套协议同周出现〔B / A〕。

**监管**
- 韩国 FSS（12-16）：在银行业内控工作坊要求针对 AI agent 等新技术建立「事前预防与控制」体系，落实责任地图与合规报告制度，并检查 KPI 与薪酬是否含损害消费者保护的要素〔A：会议事实 / B：官员发言〕。
- 美国：12-15 参议院银行委员会听证主题是 AI 驱动的网络攻击，没有涉及 agent 交易责任〔B〕；美联储等机构第三方风险管理指南提案（Docket OP-1881）的意见期 12-16 截止，Natural 公司 12-16 提交意见，要求把 AI agent 本身认定为银行的第三方，银行须独立评估 agent、执行委托限额、重建 agent 的每一个金融动作〔A：意见函原稿〕。国会议员 12-08 致函的监管答复在本窗口内没有公开条目；加州商业与消费者服务局没有正式文件。
- 新加坡：MAS 计划与业者制定通用的「了解你的 agent」协议〔B：整理 11 月表态〕；Celent 12-16 报告审视 Experian Agent Trust（人与设备与 agent 绑定、令牌、注册表）〔A/B〕。Signal 总裁要求操作系统提供应用开发者可验证的「拒绝 AI 访问」开关〔C：二手转述〕。

**零售、假日成交与计量口径**
- Salesforce（12-15）：五分之一购物者的 Cyber Week 之旅始于 AI 工具，31% 试过个人购物 agent；AI 与 agent「影响」近每 4 美元中的 1 美元（全球 775 亿美元）；上线 AI 购物 agent 的品牌销售增速比未上线者快 69%〔B：厂商自述〕。
- Costco（12-14）：来自 AI 聊天机器人的站点流量本季同比三位数增长，但基数仍低〔B：管理层〕。BrightEdge（12-16）：Cyber Monday 当周 ChatGPT 购物回答中指向 Amazon 的引用仅 2.6%（去年同期 61.7%），Walmart 约为 Amazon 的 10 倍〔B：厂商数据〕。Walmart 走「白名单 agent + 自有网关」，Amazon 限制多数外部 agent〔B〕。
- Adobe（12-16）：Cyber Monday LLM 工具引荐流量同比增加 91%，转化率比非 AI 渠道高 72%，agent 访问的零售页面每 10 页有 1 页出错〔B：厂商数据〕。四个口径互不可加，且都不是 agent 直接成交额。
- 平台分发权：Meta 12-14 封禁第三方助手 Instinct 使用 WhatsApp，同日英国竞争与市场管理局发出临时令要求 Meta 在调查期间保留竞品 agent 的接入〔C：单一二手〕。

**公共服务与计量**
- 美国 GSA OneGov 从每机构 1 美元转为按 token 计价，Anthropic 给 40%、OpenAI 给 50% 的用量折扣；NIH 官员称经 OneGov 使用商业前沿模型「在成本上不可持续」〔B：Nextgov〕。
- Microsoft：Copilot 商业周活用户超过 8,000 万（含付费与免费，内部会议转述，Microsoft 拒绝置评）〔B〕。
- 京东（12-15）：上线面向政企业务的 AI 原生采购平台「京东灵链」，智能体完成意图理解、方案生成、交易编排与决策链路留痕，采购人只在关键节点确认〔B：人民网〕。

**行业洞察**：对 2027 年的 agent 支付采购，清单应当是「限额登记 + 可撤销令牌 + 意图凭证 + 全量动作日志」，而不是等待监管的责任口径。对零售与内容站点，2027 年的第一笔 agent 开支是协议适配与站点放行，而不是模型。

### 3.4 教育科研：监管把「关闭权」写成了法律义务，中国的增量落在省市级课时与账号

**结论**：教育侧本周最重的一条来自监管而不是学校：FTC 的同意令把「不带 AI 的搜索」变成学校管理员与家长可以选择的版本（见 TOP2）。中国本周的增量在省市级落地层，给出了课时数、开课学期与试点规模。科研侧出现「AI 提出假设、厂商出钱让外部实验室验证」的新结构。「学生有没有真的学到东西」本周有一份新的量化回答：面向教师的 AI 平台采用两年后，学生成绩有小幅提升。

**（1）美国学区**
- 芝加哥公立学区（12-14/15）：12-15 起用第三方 K-12 过滤工具 Lightspeed Systems 在学区发放的 Chromebook 上屏蔽 Google 内置 AI，其它设备「明年初」跟进，教职工设备不过滤；CIO 称这是「短期方案」，Google 一改动就可能失效。新董事会 2027-01-15 上任，三年生成式 AI 禁令的表决仍在权衡〔B〕。
- 教育组织联名信（ISTE 牵头，据 EdSurge 为 53 家）于上周递交 Google CEO，本周以 Google 让步告一段落；联名信原文未取得〔B/C〕。家长在八州起诉 Google 的诉讼本周只有标题级报道〔C〕。纽约市教育部门、洛杉矶联合学区、Anne Arundel、Austin ISD、Sarasota、Fairfax County 本周无窗内新条目。

**（2）中国：省级文件与区级试点**
- 新疆（12-17 解读稿）：自治区教育厅等五部门印发《自治区「人工智能+教育」行动方案》，2027 年秋季学期起全区中小学全面推进 AI 通识教育，小学每学年 8–10 课时、初中 10–12 课时、高中以选择性必修开设；到 2030 年教育智能终端与智能体应用普及率 75% 以上；入校产品走安全测评标准与评估备案。方案原文未取得，只读到厅长处级官员的答问〔A：官员答问 / 文件原文未读〕。
- 北京海淀（12-14 区人代会发布会）：教育智能体「智启」已在 80% 的教育集团、73 所学校试点，累计开通账号 14.5 万余个；中小学每学年开设不少于 8 课时 AI 通识教育；「十五五」期间建设中小学人工智能实验室〔B：官员发布会口径〕。交付单位是区级平台账号，不是单校采购。
- 广东（12-11）：启动「县域普通高中振兴 AI 应用试点」，覆盖 15 个地市、57 个县（市），首批 14 所试点校；科大讯飞向全省 57 个县（市）的公办县中免费提供智能批阅机，每校 2 台〔A：主办高校新闻网〕。免费期后的商务条款、数据归属与批阅准确率未披露。
- 教育部层面本周没有读到新文件（动态页抓取无匹配）；《中小学生人工智能素养框架（2026 年版）》与中办国办《意见》原页仍未取得。上海市教委、湖南省本周无政策文件条目。

**（3）亚太**
- 韩国：CNA 12-14 评论复盘高考作弊危机，教育部事后报告 111 起电子设备违规，教育部长辞职，总统要求全面重新设计国家考试制度〔B〕。背景：韩国国会 12-10 通过《高等教育法》修订，用 AI 设备严重作弊者禁考 10 年（原为 1 年）〔B，非本周〕。
- 迪拜 GEMS School of Research and Innovation（12-15）：试点「AI 教师数字孪生」，以教师的教案、课堂录像与指定书目叠加在通用模型之上，学生课后提问，计划 2027 年初上线〔B〕。新加坡教育部、日本文部科学省本周没有可核的新文件。

**（4）院校、厂商与采购**
- 哈佛 CEPR 的 Strategic Data Project 与 Center for Outcomes Based Contracting 合作，以 30 个月、盖茨基金会资助的项目支持 6 个学区用结果挂钩合同采购 AI 教育工具，至少 40% 的合同金额与学生学习结果挂钩；原始新闻稿为 12-03（背景），GovTech 12-15 深度报道〔B〕。
- Duolingo（12-15）：AI 写课使课程单元发布量从 2024 年每季约 1,800 个升至 2026 年第一季度单季 20,500 个；因 Video Call 换用更便宜的模型，该功能从最高价的 Max 档下放到更便宜的 Super 档，Max 被淘汰〔B〕。哈佛、斯坦福、MIT 本周没有新的 AI 教学政策条目。

**（4'）学习效果**：NBER 工作论文 36146（12-13，未经同行评审）用学区采购记录与学校成绩匹配，估计采用面向教师的生成式 AI 平台两年后，数学与英语成绩提升 0.066 个标准差，初中最大为 0.136 个标准差；作者提出的传导路径是教师用 AI 为特定学生定制教学材料、开展更多小组教学，以及采用学区提供更多培训。AI 插在备课与分层教学环节，而不是学生端〔A：摘要全文；正文未读〕。

**（5）科研**
- Anthropic（12-17）：发布 Claude Conjectures 公开目录，270 条生物学研究线索，由 agent 团队梳爬公开遗传数据库得到候选、再由内部生物学家筛选；同时宣布最多 1 亿美元资助外部科学家做实验验证〔B：Mashable 引述〕。Google.org 同日被报道将资助 9 个团队测试 AI 生成的科学假设〔C：仅标题〕。
- Nature 新闻（12-16）：两个项目用 AI 从论文中抽取数据并与随机数生成器的已知序列比对，共检索约 900 万篇文章、标记 740 篇（不到 0.01%），报告未经同行评审与完整人工核验，被标记不等于不当行为；多家出版社表示已开始调查〔B〕。
- NIST：风险管理框架 2.0 初稿（12-09，上期）在 12-15 举行信息网络研讨会，评论截止 2027-02-08〔A：页面事实；草案正文未读〕。欧盟 Digital Fairness Act 本周只有律所解读，原文未取得。

**行业洞察**：教育侧的控制点分成了三层，而且各有掌管者——账号管理层（FTC 要求 Google 提供的搜索模式开关）、网络与设备层（芝加哥的第三方过滤）、法律层（韩国的禁考期）。中国侧的交付单位是区级平台账号与「每校 2 台」的硬件投放。采购侧的新模板是按结果付款，但验证能力是瓶颈。

## §4 五要素对比表（母稿必出：行业/场景 · 主体 · 怎么搭 · 交付对象 · 代价与坑）

| 行业/场景 | 主体 | 怎么搭(摘要) | 交付对象 | 代价/坑(已披露) | 证据级 |
|---|---|---|---|---|---|
| 工业 / agent 上线前评测 | Litmus Miravo | 有因果耦合的仿真工厂；注入故障、固定种子、事件日志；agent 经 OPC UA、Modbus TCP、S7、MQTT、Sparkplug B 读写；评分留给使用方 | 开源项目（AGPL-3.0）+ Litmus Edge 集成 | 非物理级模型；端点无鉴权；无 SLA；无客户采用 | A |
| 工业 / agent 与设备接口 | Arm × Anthropic × HHMI Janelia（MHS） | 设备声明能力；拥有者授权；设备端执行安全限值；agent 只能请求动作 | 规范（research preview，准备开源） | 未开源、无日期；伙伴多为探索 | A |
| 工业 / 机器人 SDK | ABB OmniCore RobotDriver | C++/Python/ROS 2 库；经 EGMC 实时下发位置与指令；控制器保留安全 | 软件库 | 定价与首批用户未披露 | A |
| 工业 / 现场试点 | Boston Dynamics × 现代汽车 Atlas | 50Hz 控制器 + 5Hz 动作模型 + 0.33Hz 任务 harness；自然语言任务书 + MES 订单；掉件隔离到报废架 | 一个零件排序任务（试点） | 对生产仍太慢；约每 20 分钟一次人工介入 | A（原帖）/ B（数字为自述） |
| 工业 / 人形机器人验证 | Volvo Cars × Hexagon AEON | 模仿学习；首个目标为两个夹具；每阶段验证后再扩大 | 一个工位的两个夹具起 | 价格与节拍未披露 | B |
| 工业 / 工程数据接口 | PTC（Orion、Codebeamer MCP Server） | PLM 数据作 agent 的依据；外部 agent 只读访问追溯链，写入走原生权限 | 2027 版产品（计价未披露） | 英文原稿日期待核； Orion 许可未披露 | A |
| 工业 / EDA agent | Cadence × Renesas | agent 在既有工具上分析、生成脚本、提修改；结果对照既有设计指标并由专家评审 | 评估（119 个用例） | 28 个用例降幅不足 80%；原稿未取得 | B |
| 工业 / 过程工业 agent | Emerson / AspenTech；中控技术 × 京博石化 | 前者 agent 接在排产模型上、人审；后者六类 agent 直接下发操作，人转监督 | premium license；按装置的 agent 矩阵 | 回退与校验机制未披露；效果为厂商口径 | B/C、B |
| 商业 / 客户条款 | PNC、Citi、Walmart | 把 agent 行为拟制为客户授权；免责清单 | 客户协议（PNC 12-19 生效） | agent 错单无对等争议路径 | B |
| 商业 / 入口拦截 | HSBC | 不允许第三方 agent 登录与交易；企业客户走只读 MCP；卡 token 通道不受影响 | 银行侧控制 | 登录代操类产品无路径 | B |
| 商业 / 发卡行侧控制 | Emirates NBD；Wio × Mastercard；Stripe | 持卡人设限额与名单；支付密钥 + 意图凭证；一次性令牌可撤销；Stripe 统一保管三家卡组织 token | app 控制中心；银行产品（目标 2027 年第一季度末）；早期访问 | 多数未上线；Stripe 定价未公布 | B |
| 商业 / 收单测试框架 | Visa Agentic Ready for Acceptance | 收单机构、支付服务商与商户用同一框架测试 agent 的识别、认证与处理 | 行业计划（CEMEA 50 多家参与方） | 门槛与费用未披露 | A |
| 商业 / 监管 | 韩国 FSS；美国 Natural 意见函 | 把 agent 风险纳入内控与责任地图；把 agent 认定为银行第三方 | 监管要求（会议）；意见函 | 不回答「谁赔付」 | A/B、A |
| 教育 / 搜索模式开关 | FTC × Google | 学校管理员或家长在账号管理端选择不含 AI 的搜索；不得加价或报复 | 拟议同意令 + 产品设置（未来数月） | 待法院签署；存量账号不受默认关闭约束；家长侧晚 90 天 | A |
| 教育 / 第三方过滤 | 芝加哥公立学区 | Lightspeed Systems 在学区 Chromebook 上屏蔽 Google 内置 AI | 学区设备 | CIO 自称短期方案，可能被 Google 改动打破 | B |
| 教育 / 省级方案 | 新疆五部门 | 课时进信息科技教材；入校产品走测评与备案；2030 年普及率 75% 以上 | 行动方案（原文未取得，读解读） | 效果数据未披露 | A（答问） |
| 教育 / 县中试点 | 广东教育厅 × 科大讯飞 | 免费投放智能批阅机（每校 2 台）+ 培训 + 教研指导 | 57 个县（市）公办县中，首批 14 所 | 免费期后条款、数据归属、准确率未披露 | A |
| 教育 / 结果挂钩采购 | Harvard CEPR × Center for Outcomes Based Contracting | 至少 40% 合同金额与学习结果挂钩；采购培训 + 独立评估 | 6 个学区、30 个月 | 对学区行政能力要求高 | B |
| 内容 / AI 重混计费 | Spotify | 训练、提示参考、流播三层付费；水印 + 平台锁定 + 署名链 | Premium 之外的加价产品（未上线） | 默认纳入需主动退出；头部艺人拒绝 | B |
| 内容 / 标签 | YouTube Music；Suno | 前者把「修改」与「全生成」合并为一个提示标签；后者由创作者自报人工参与度 | 平台标签 | 覆盖不全；口径互不承认 | B |
| 内容 / 关闭开关 | Adobe | 工作流级开关关闭云端生成功能，保留非生成式功能 | Photoshop、Lightroom 功能 | 无 | B |
| 科研 / 假设验证资助 | Anthropic Claude Conjectures | agent 梳爬公开数据库出候选，内部生物学家筛选，资助外部实验室验证 | 公开目录 270 条 + 最多 1 亿美元资助 | 利益结构问题未见条款 | B |

---

## §5 综合层：四条跨行业判断

1. **控制点从「承诺与条款」变成「有掌管者的控件」。** 工业侧的仿真考场由工程团队掌握，设备限值由设备拥有者掌握；学校搜索模式由学校管理员与家长掌握；agent 支付的限额由持卡人与发卡行掌握；生成式功能的开关由工具使用者掌握。这与上期「闸门装在 agent 外面」是同一条线的延伸：闸门现在是具体的、可以由某一方操作的设置、令牌或测试夹具。
2. **默认值开始决定责任。** FTC 把「默认开启」定性为未经同意的数据收集，责任落在平台；银行把「客户授权」当作默认，责任落在用户；Spotify 对词曲作者默认纳入，不作为即被参与。三种默认值对应三种责任分配，监管只在第一种上给出了明确口径。
3. **「谁核验 agent」有了答案，「谁赔付」仍没有。** 韩国、新加坡、美国（意见函）、香港的做法一致：银行或商户负责核验并留痕。赔付口径仍是逐家合同问题。
4. **「用了多少」正在让位于「验证了什么」。** 工程侧按用例分布报告工时降幅，教育侧出现按学习结果付款的合同，科研侧由厂商出资让外部实验室验证 AI 提出的假设。三处的共同瓶颈都是验证能力：实验室产能、学区的行政能力、仿真与现场评测的基础设施。

## §6 证据等级说明与分布

- 分级口径见 weekly-research-evidence §2：A 可核原始事实；B 具名披露或单一具名媒体；C 有限佐证或仅二手、仅标题；D 欠证或争议（不采用）。
- TOP5 的等级：第 1 条 A（Deloitte 调查数字为 B）；第 2 条 A（FTC 新闻稿、拟议同意令、Google 博客全文；芝加哥为 B）；第 3 条 B（条款、声明与公告多为媒体转述）；第 4 条 A（原帖），数字为厂商自述；第 5 条 B。
- 主控亲自打开原文核对的主张：Miravo 新闻稿全文、GitHub 仓库元数据、Miravo 评测文档全文、Anthropic 与 Arm 官方稿全文、Boston Dynamics 原帖全文、ABB RobotDriver 报道全文、ARC Advisory 博客全文、ctol.digital 分析稿前半、洛杉矶时报和解稿关键段、中国足式机器人出口许可报道全文。
- 分组读到原文的主张（A 级来源）：FTC 新闻稿与拟议同意令全文、Google 博客全文、Visa 新闻稿（转载全文）、JPMorgan Private Bank 新闻稿、Adobe 新闻稿（Business Wire 全文）、Silvaco 新闻稿（转载全文）、Schneider × AWS 新闻稿（转载全文）、NIST 页面、新疆教育厅答问（转载全文）、广东试点启动会（华南师大新闻网全文）、ABB 稿（转载全文）、Litmus README 与文档。
- 仍为单一媒体转述且原稿未取得的主要主张：Spotify 计价结构（Billboard）、银行条款（The Verge）、HSBC 声明（CTOL 转述）、Cadence × Renesas（IoT Insider）、中控 × 京博石化（中国工控网）、Emirates NBD（Business News This Week）。
- 不采用：美图 RoboNeo 接入 HappyWan 的价格数字（自媒体稿，行文时间线矛盾，D 级）；Agility「1.83 亿美元费用」（仅标题，仅记线索）；《Science》年度突破（窗外）。

## §7 本周 vs 上周

三列素材与逐对象清单见 `wow.md`。主线对照：

| 主线 | 上周（12-04~12-10） | 本周（12-11~12-17） | 走向 |
|---|---|---|---|
| 工业 agent 上线前怎么验 | 「决策可追溯」被列为项目目标；校验失败怎么办没有回答 | 开源仿真考场；设备侧安全限值；现场试点披露完成率与介入率 | 从「列为目标」到「有了部件」；回滚与责任划分仍空白 |
| 默认开启与责任 | 国会与加州官员追问银行条款是否有效 | 美国监管认定对儿童默认开启 AI 属未经同意；银行条款继续；赔付口径仍不统一 | 监管口径只出现在儿童隐私一处 |
| agent 支付怎么放行 | 新加坡银行在入口拦截，拦截可被绕过 | 汇丰封登录；发卡行与卡组织推出限额、支付密钥与意图凭证 | 从「不准进」到「凭令牌按限额进」 |
| agent 与设备、工程软件的接口 | 西门子把工程 agent 接口收敛到 MCP server | MCP 下沉到工程数据层并以只读为界；设备接口标准扩展到工业；厂商 SDK 并行 | 延续，并分成三条路线 |
| 内容「算不算 AI」 | 法院、平台、生成工具各给判定入口 | 标签与计费分开：平台用署名链计费；工具商提供关闭开关 | 从「怎么标」到「怎么分钱」 |
| 教育入口 | 学区加闸，家长起诉 | 监管要求提供不带 AI 的搜索；教师端 AI 的效果证据；按结果付款的采购 | 从「能不能关」到「开了之后学到什么」 |
| Agent 成交规模 | 新数据未核 | 多个「AI 影响」「AI 引荐流量」口径，均非 agent 直接成交额 | 口径分裂，仍无成交额 |

上期结转跟踪点：美国国会议员致函的监管答复与加州正式文件在窗口内没有公开条目；银行与商户条款原文未取得；西门子 Designcenter 校验失败处理、Rockwell × NVIDIA 的验证与回滚没有新披露；TIDAL 执行数量未取得；印度央行指引与香港「Know Your Agent」没有窗内跟进；教育部素养框架与中办国办原页未取得；假日 agentic 购物取得四个口径，均非 agent 直接成交额。

## §8 来源清单（仅列母稿直接引用；读取范围见各节）

**主线专题与工业**
- Litmus Miravo 新闻稿（ACCESS Newswire，12-17，全文）｜https://www.accessnewswire.com/newsroom/en/industrial-and-manufacturing/litmus-releases-miravo-an-open-source-factory-simulator-for-testing-industrial-ai-agents-in-1554945
- Miravo 文档「Evaluate Industrial Agents」（读取日 12-18，全文）｜https://miravo.litmus.io/docs/agent-testing/
- GitHub 仓库元数据（读取日 12-18）｜https://api.github.com/repos/litmusautomation/miravo
- Anthropic「Advancing the Model Hardware Standard with Arm」（12-16，全文）｜https://www.anthropic.com/news/model-hardware-standard-arm
- Arm Newsroom（12-16，全文）｜https://newsroom.arm.com/news/arm-anthropic-model-hardware-standard
- ARC Advisory Group（12-17，全文）｜https://www.arcweb.com/blog/arm-anthropic-extend-model-hardware-standard-connect-ai-agents-industrial-equipment
- Boston Dynamics「Actions and Agents for Long-Horizon Work」（12-16，全文）｜https://bostondynamics.com/blog/actions-and-agents-for-long-horizon-work/
- ctol.digital（12-17，前半）｜https://ctol.digital/news/boston-dynamics-atlas-hyundai-parts-sequencing-humanoid-robot-economics/
- Korea Herald（12-17，全文）｜https://www.koreaherald.com/article/10972825
- ABB OmniCore RobotDriver：Robotics & Automation News（12-16，全文）｜https://roboticsandautomationnews.com/2026/12/16/abb-launches-omnicore-robotdriver-for-physical-ai-developers/108826/；ABB 稿转载（12-15，全文）｜https://www.roboticstomorrow.com/news/2026/12/15/abb-robotics-launches-omnicore-robotdriver-expanding-access-for-physical-ai-developers/27524/
- Volvo × Hexagon：Herald Business（12-15，全文）｜https://biz.heraldcorp.com/article/10970337
- Schneider × AWS：MENAFN 转载新闻稿（12-14，全文）｜https://menafn.com/1112112784/Schneider-Electric-And-AWS-Unite-Cloud-AI-And-Factory-Control-To-Boost-Gulf-Manufacturing
- PTC Japan 新闻稿转载（12-16/17，全文）｜https://www.jiji.com/jc/article?k=000000059.000099939&g=prt
- Silvaco：GlobeNewswire 新闻稿经 Design&Reuse 转载（12-15，全文；链接见 `shards/A2/A2-part-02.md`）
- Cadence × Renesas：IoT Insider（12-18 转述 12-17 原稿，全文）｜https://www.iotinsider.com/industries/ai/agentic-ai-cuts-renesas-semiconductor-engineering-effort-by-94-in-cadence-evaluation/
- 中控 × 京博石化：中国工控网（12-16，全文）｜https://www.gongkong.com/news/202612/455819.html
- Emerson / AspenTech：AIM Media House（12-11，全文）｜https://aimmediahouse.com/manufacturing/emerson-puts-an-agent-inside-the-refinery-plan
- Agility Robotics：GlobeNewswire 商业进展新闻稿（12-16，经新浪香港转载读到前半；链接见 `shards/A1/A1-part-02.md`）
- 工业智能体专业赛：澎湃新闻（12-11，全文）｜https://www.thepaper.cn/newsDetail_forward_34674100
- 足式机器人出口许可：Robotics & Automation News（12-17，全文）｜https://roboticsandautomationnews.com/2026/12/17/china-to-impose-export-controls-on-certain-legged-robot-items/108840/

**教育科研**
- FTC 新闻稿（12-16，全文）｜https://www.ftc.gov/news-events/news/press-releases/2026/12/ftc-will-require-google-pay-record-1-billion-settle-charges-it-violated-childrens-privacy-law
- FTC 拟议同意令（12-16 提交，全文 29 页）｜https://www.ftc.gov/system/files/ftc_gov/pdf/2423011-Alphabet-StipulatedOrder.pdf
- Google 博客「Providing schools and parents controls for AI products」（12-16，全文）｜https://blog.google/products-and-platforms/products/education/ai-products-controls/
- EdSurge（12-16，全文）｜https://www.edsurge.com/news/google-reverses-course-and-will-allow-schools-to-separate-ai-from-search
- GovTech 转载 Chicago Tribune（12-15，全文）｜https://www.govtech.com/education/k-12/chicago-schools-use-third-party-web-filter-to-block-googles-ai
- 新疆教育厅答问（新疆日报，新浪财经转载，12-17，全文）｜https://finance.sina.com.cn/wm/2026-12-17/doc-inkemyvh6427541.shtml
- 海淀区发布会（央广网，腾讯网转载，12-14，全文）｜https://news.qq.com/rain/a/20261214A0HZ9600
- 广东县中 AI 试点（华南师范大学新闻网，事件 12-11，全文）｜https://news.scnu.edu.cn/73876
- NBER Working Paper 36146（摘要全文）｜https://www.nber.org/papers/w36146
- GovTech（Harvard 结果挂钩采购，12-15，全文）｜https://www.govtech.com/education/k-12/harvard-data-project-takes-aim-at-ed-techs-evidence-gap
- Duolingo：Yahoo Finance（12-15，关键段）｜https://finance.yahoo.com/technology/ai/articles/why-duolingo-duol-phasing-most-211257191.html
- CNA 评论（12-14，关键段）｜https://www.channelnewsasia.com/commentary/ai-cheating-south-korea-national-exam-suneung-smart-glasses-6714736
- EnterpriseAM（迪拜 AI 教师数字孪生，12-15，关键段）｜https://enterpriseam.com/ai/2026/12/15/a-uae-pilot-is-creating-ai-teacher-twins-for-home-tutoring/
- Mashable（Claude Conjectures，12-17，关键段）｜https://mashable.com/tech/anthropic-claude-conjectures-biology-grants
- Nature 新闻（12-16，关键段）｜https://www.nature.com/articles/d41586-026-04116-6
- NIST AI Risk Management Framework 页面｜https://www.nist.gov/itl/ai-risk-management-framework

**商业与公共服务**
- The Verge（12-17，全文）｜https://www.theverge.com/report/1057810/ai-agents-liability-banking-shopping-law
- CTOL Digital（HSBC，12-17，全文）｜https://ctol.digital/news/jpmorgan-ai-agents-hsbc-account-access-banking-safeguards/；The Guardian（12-17，仅标题）｜https://www.theguardian.com/business/2026/dec/17/hsbc-prevents-ai-agents-from-accessing-customer-accounts
- DigitalToday（韩国 FSS，12-17，全文）｜https://www.digitaltoday.co.kr/en/view/140642/fss-urges-banks-to-tighten-internal-controls-as-ai-agents-spread
- JPMorgan Private Bank 新闻稿（12-17，转载全文）｜https://www.morningstar.com/news/pr-newswire/20261217ny23332/jp-morgan-private-bank-launches-latest-ai-assistant
- Emirates NBD：Business News This Week（12-15，全文）｜https://businessnewsthisweek.com/technology/ai-agents-and-smart-payments-the-next-phase-of-dubais-digital-commerce-ecosystem/
- Mastercard × Wio：Ad Hoc News（12-17，摘要）｜https://www.ad-hoc-news.de/boerse/news/corporate-news/mastercard-stock-expands-uae-agentic-commerce-partnership-with-wio/70682431
- Stripe Vault for agents：The Paypers（12-11，全文）｜https://thepaypers.com/crypto-web3-and-cbdc/news/stripe-introduces-vault-for-agents-for-ai-agent-developers
- Visa 新闻稿（ZAWYA 转载，12-16，全文）｜https://www.zawya.com/en/press-release/companies-news/visa-expands-agentic-ready-program-to-acceptance-ecosystem-across-cemea-3008796
- AWS Policy Authoring：Unite.AI（12-15，全文）｜https://www.unite.ai/aws-adds-guardrails-controls-to-bedrock-agentcore-policy-authoring/
- Natural 意见函（PR Newswire，Yahoo Finance 转载，12-16，全文）｜https://finance.yahoo.com/technology/ai/articles/natural-urges-federal-regulators-recognize-225900443.html；FedScoop（12-15，全文）｜https://fedscoop.com/ai-agents-banking-system-cybersecurity-risks-occ-fed-fdic/
- Experian / Celent（Business Wire，Yahoo Finance 转载，12-16，全文）｜https://finance.yahoo.com/technology/ai/articles/celent-highlights-know-agent-key-130000364.html
- Adobe 新闻稿（Business Wire，12-16，全文）｜https://markets.ft.com/data/announce/full?dockey=600-202612160900BIZWIRE_USPRX____20261216_BW914579-1
- Salesforce 假日数据：Retail TouchPoints（12-15，全文）｜https://www.retailtouchpoints.com/news/salesforce-on-how-shoppers-brands-teamed-up-for-the-first-agentic-holiday-season/622731/
- Costco：Yahoo Finance（12-14，全文）｜https://finance.yahoo.com/markets/stocks/article/costco-says-ai-chatbots-lifted-website-traffic-boosting-sales-163532906.html
- BrightEdge（GlobeNewswire，Yahoo Finance 转载，12-16，全文）｜https://finance.yahoo.com/technology/ai/articles/brightedge-amazons-chatgpt-shopping-citations-140000783.html
- Walmart 首席执行官访谈：Storyboard18（12-16，全文）｜https://www.storyboard18.com/brand-marketing/walmart-ceo-says-ai-shopping-agents-will-transform-retail-advertising-ws-l-116882.htm
- NRF：PYMNTS（12-14，全文）｜https://finance.yahoo.com/technology/ai/articles/nrf-increases-focus-agentic-commerce-165300238.html
- GSA OneGov：Nextgov（12-11，全文）｜https://www.nextgov.com/artificial-intelligence/2026/12/federal-agencies-face-new-challenges-ai-pricing-shifts-tokens/417745/
- ServiceNow CSP：Technology Magazine（12-14，全文）｜https://technologymagazine.com/ai-and-machine-learning/articles/servicenow-craft-sharing-protocol-helps-ai-agents-learn
- 京东灵链：人民网（腾讯网转载，12-15，全文）｜https://news.qq.com/rain/a/20261215A09UAH00

**创意与内容**
- Billboard Pro（Spotify，12-16，grep 段落）｜https://www.billboard.com/pro/how-payments-from-spotify-ai-remixing-will-work/
- Digital Trends（YouTube Music，RSS 12-16，全文）｜https://www.digitaltrends.com/computing/youtube-music-adds-ai-generated-tags-for-songs-and-were-not-sure-about-it/
- Suno 博客索引｜https://suno.com/blog；PRS 诉讼：Yahoo Finance SG 转载 Forbes（12-15）｜https://sg.finance.yahoo.com/news/prs-joins-lawsuits-against-suno-163652582.html
- Business Standard（Adobe 关闭开关综述，12-17，grep 段落）｜https://www.business-standard.com/technology/tech-news/from-ai-adoption-to-opt-outs-why-companies-rethink-ai-use-in-creative-work-126121700856_1.html；TechCrunch（12-16，仅标题）｜https://techcrunch.com/2026/12/16/adobe-will-let-photoshop-and-lightroom-users-turn-off-generative-ai/
- exchange4media（三大唱片印度上诉，12-17）｜https://www.exchange4media.com/digital-news/sony-warner-universal-and-t-series-challenge-openais-india-copyright-win-161440.html
- Mishcon de Reya（Getty 评述，12-11）｜https://www.mishcon.com/news/getty-images-v-stability-ai-court-of-appeal-decision-exposes-limits-of-uk-copyright-law
- Canva：Social Samosa（12-15）｜https://www.socialsamosa.com/news-2/canva-expands-dream-lab-ai-video-image-audio-generation-capabilities-12913774
- 可灵：凤凰网（12-17、12-14）｜https://news.ifeng.com/c/8yw1zPxI0wd；https://feng.ifeng.com/c/8ysJkP9MNtP
- 芒果 TV：21 世纪经济报道（腾讯网转载，12-15）｜https://news.qq.com/rain/a/20261215A085RD00
- HBO Max × Spongeworthy：Türkiye Today（12-15，全文）｜https://www.turkiyetoday.com/culture/hbo-max-buys-3-ai-made-films-from-turkish-studio-in-rare-streaming-deal-3234561
- Roblox：Straits Times（12-16）｜https://www.straitstimes.com/life/entertainment/robloxs-new-ai-game-tool-pits-quality-against-quantity
- WPP：ContentGrip（12-12）｜https://www.contentgrip.com/wpp-ai-direct-ad-deals/

## §9 覆盖与局限

- **覆盖**：固定名单 171 项全部有终态行（173 行，含 2 个拆分行）。有动态 101 行，其中 49 行读到正文，52 行只读到标题或摘要；无动态 53 行；本次未取得 12 行；无窗内可核条目 3 行；边界、窗外或不纳入 3 行。四个一级行业均为「有料」。与上期（163 项中 99 项未取得正文或未扫描）相比，本期固定名单扫面完成，但「有动态」中约一半只到标题或摘要级，深写集中在 TOP5 与主线专题涉及的对象。
- **深度的分布**：主线专题四个对象与 TOP5 均读到官方原稿或具名媒体正文；商业侧的条款、声明与公告多为媒体转述，原稿未取得；教育侧中国省级与区级条目为官员发布会或答问口径，文件原文未读。
- **工具**：`WebSearch` 403 未使用；ftc.gov、Guardian、Business Wire、Cadence 新闻室、Rockwell 官网、Autodesk 新闻室、ZAWYA 等站点对直抓返回拦截或空响应，部分经 WebFetch 或转载页补到；PTC 英文原稿日期未核。
- **仍未回答的问题**：工业 agent 在现场验证失败后的回滚与责任划分；监管对「agent 错单谁赔」的统一口径；TIDAL 去变现的执行数量与版税池处理；假日 agent 的直接成交额。
- **厂商与机构口径**（未独立核实）：Atlas 的 98% / 9.5% / 每 20 分钟一次；Salesforce、Adobe、Costco、BrightEdge 的假日数据；中控 × 京博石化的效果数字；Deloitte 调查数字；Cadence × Renesas 的工时数字；新疆、海淀、广东的课时与账号数。
- **不采用**：美图 RoboNeo 价格数字（D 级）；Agility「1.83 亿美元费用」（仅标题）；《Science》年度突破（窗外）。
