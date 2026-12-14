# 全球 AI+产业研究周报 · 第 20261211 期（母稿·冻结）

- 运行日：2026-12-11（周五，Asia/Shanghai）
- 观察窗口：**2026-12-04 00:00 → 2026-12-10 24:00**（上周五 00:00 → 本周四 24:00）。全文「本周」仅指该窗口。
- 期号：第 20261211 期；周环比对照第 20261204 期（窗口 2026-11-27~12-03，主线「闸门装在 agent 外面」）。
- 缺期说明：第 20261106 期未完成，本期不补做、不改窗口、不改期号。
- 读者：行业解决方案负责人 / 产业观察者（主责 R2，协同 R3）。研究「AI 如何落入各行各业」，不以大模型公司本身为研究对象。范围不含大健康一级。
- 取证通道：本环境 `WebSearch` 403（开跑前试 1 次），全程使用 Bing News RSS + 原文直抓。
- **覆盖完成度（必读）**：本期分组扫面未按名单做完。固定名单 163 项中，取得「有动态」结论的 47 项，明确「无动态」的 17 项，其余 99 项为「未取得正文 / 未扫描」，**不能据此写成本周静默**。详见 §9。本期母稿只采用已读原文的条目。

---

## §0 一句话结论

**上期各方把闸门装到了 agent 外面；这一周出现的是闸门两侧的新问题：闸门之内，agent 做出的决定要能被追溯；闸门之外，写在条款里的「出错由客户承担」开始被监管机构和立法者追问。**

闸门之内：德国用约 7,600 万欧元资助一个由西门子牵头、27 方参加的三年项目，把「自主计划与控制生产」和「决策可理解、可追溯」并列为目标；西门子同周把工程 agent 的接口收敛到 MCP server，并把「运行校验检查」列为 agent 的动作之一。闸门之外：美国国会两名议员要求九家金融监管机构在 12-22 前书面说明对「未经授权的 agent 访问客户账户」的处理；加州消费者保护主管部门公开审查银行把 agent 损失转给客户的条款；新加坡 OCBC 封锁第三方 agent，但记者实测拦截可被反复尝试绕过。内容产业给出同一种结构：英国上诉法院判定模型权重不构成「侵权复制品」，TIDAL 开始删除全 AI 曲目，Suno 提出「人工创作」标签——什么算复现、什么算 AI，开始由判决与标签来定。治理模板同周出现三份自愿性文件：美国 NIST、印度央行、香港人工智能总会，写的是同一组构件：范围、日志、权限、登记、急停。

据此选定本期主线专题：**闸门之后：决定要可追溯，责任要有人说清**（§2）。

---

## §0.1 本期 TOP5（母稿锚点，均窗内）

| # | 日期 | 主体 | 事实（摘要） | 机制（一句话） | 证据级 | 一手来源 |
|---|---|---|---|---|---|---|
| 1 | 12-08（另 12-07、12-06） | 美国众议员 Waters、Pettersen；加州商业与消费者服务局；新加坡 OCBC | 12-08 两名议员致函 FSOC 及美联储、OCC、FDIC、NCUA、CFPB、SEC、CFTC 等，要求优先处理未经授权的 AI agent 访问客户账户等风险并提出监管方案，12-22 前书面答复。据路透 12-07，加州该局局长 Rohit Chopra 称正在关注银行数字协议修订，条款可能夸大了让客户承担损失的权力。OCBC 12-06 被报道已封锁第三方 agent，记者实测 Muse 反复尝试后仍到达登录页 | 立法者用「限期书面答复」追问监管；州级官员审查银行条款；银行在入口拦截 | A（信件、新闻稿）/ B（路透调查稿经转载读到正文）/ A-B（OCBC 报道） | https://pettersen.house.gov/news/documentsingle.aspx?DocumentID=2029 |
| 2 | 12-07 交付资助；12-09/10 披露 | 德国联邦经济与能源部；西门子（牵头）；DFKI；SmartFactory-KL | CoRteX-Industrial：27 家研究机构与企业，三年期，12-01 启动，联邦资助约 7,600 万欧元。DFKI 负责面向生产的 AI 服务与 agent 工具（知识图谱、语义模型、中间件）及决策可追溯；SmartFactory-KL 作为示范工厂 | 先让 agent 读到结构化的制造知识，再让它的决定可被人理解 | A（DFKI 新闻稿经 EuropaWire 全文） | https://news.europawire.eu/germany-commits-e76-million-to-factory-ai-that-can-plan-produ |
| 3 | 12-07 ~ 12-10 | 英国上诉法院；Getty Images；Stability AI；TIDAL；Suno | 12-10 上诉法院驳回 Getty 对 Stability AI 的上诉：模型在英国提供下载不构成二次侵权，判决理由包括模型权重不存储照片的复制品。TIDAL 12-09 起删除全 AI 曲目，预计年底前超过 2,900 万首；近 90 天内送达平台的曲目有 43% 被标记为全 AI。Suno 12-07 称支持 YouTube 对全 AI 音乐去变现，并计划推出「人工创作」标签与内页 credits | 「是否复现」由法院按模型保留了什么来判；「是否 AI」由平台按标签与标记来判 | A/B（判决经专业媒体与路透稿转述）/ B（TIDAL 经 EDM.com 引官方博客）/ A-B（Suno 博客经 Variety 引述） | https://www.pinsentmasons.com/out-law/news/getty-loses-appeal-over-ai-copyright-claims |
| 4 | 12-08 ~ 12-10 | NIST；印度央行（RBI）；香港人工智能总会（AIHK） | NIST 12-09 发布 SI RMF 2.0 初稿，征求意见至 2027-02-08，保留 4 项职能与 72 个子类，新增对 agent 与生成式架构的关注。RBI 12-10 发布《金融业负责任采用 AI 指引 2026》，自愿、原则导向，覆盖 AI 价值链全部实体，保留必要时发布具体规定的权力。AIHK 12-08 发布「Know Your Agent」框架：代理登记、部署前审批权限、重大操作人工审批、急停方案 | 三份自愿性文件把「范围、日志、权限、登记、急停」写成可引用的通用条目 | A（三份原文或官方新闻稿） | https://www.nist.gov/news-events/news/2026/12/nist-drafts-updated-super-intelligence-risk-management-framework-seeks |
| 5 | 12-07 ~ 12-09 | RAND；美国家长诉讼；日本中央教育审议会；澳大利亚 NSW 州 | RAND 教育负责人 12-07 评论引述：一项逾 26,000 名中国学生的研究显示使用生成式 AI 后作业成绩上升、闭卷考试成绩平均约降 20%；一项田纳西 18 所中学的随机试验显示「给提示不给答案」的导练带来小幅提升。家长诉讼的诉求清单本周可读：学校托管账号停用 Gemini、不得自动更新教育产品、每个新版 Gemini 须独立安全评估。英国 10 所学校、1,179 名中学生的随机试验显示，AI 导练与真人导练在即时纠错上相当（后续答对率 56%–58%，标准补救为 43%），但 10 周后的标准化测验没有提升。日本 12-07 出示下一期学习指导要领草案，大幅扩充「信息」科。NSW 12-09 宣布 2027 学年起公立学校禁用智能眼镜 | 教育侧把「通用聊天机器人」和「有护栏的导练」分开处置，并用设备禁令、课时再分配、诉讼条款三种手段落地 | B/C（RAND 评论全文；所引研究原文未读）/ B（起诉书经 LA Times 转述）/ A-B、A | https://www.rand.org/pubs/commentary/2026/12/when-ai-does-the-homework-students-lose-the-skills.html |

选择口径：按「是否改变交付结构、责任边界、计量单位或采购方式」排序。第 1 条改变责任边界的认定方；第 2 条改变工业 agent 的交付目标；第 3 条改变「复现」与「AI 作品」的判定方式；第 4 条给出可被合同引用的治理条目；第 5 条改变教育 AI 的准入方式。

---

## §1 发现层摘要

### 1.1 扫面结构与执行说明（如实）

| 组 | 范围 | 固定对象 | 本期实际完成 | 说明 |
|---|---|---|---|---|
| A1 | 工业·现场与产线 | 28 | 有料 11（其中全文级 6、仅标题 5）；本次未取得 17；名单外纳入 3 | `A1-part-01/02.md`、`coverage.md`、`discovery.md`、`handoff.md` |
| A2 | 工业·工程工艺与基座 | 27 | 有料 7；边缘或仅标题 3；上期事项无新增 2；无动态（有核验入口）7；本次未取得 8 | `A2-part-01/02.md`、`coverage.md`、`discovery.md`、`handoff.md` |
| B | 创意与内容 | 31 | 有动态 19（其中 7 个读到正文关键段或全文）；无动态 10（未开一手官网）；本次未取得 2 | `B-part-01/02.md`、`coverage.md`、`discovery.md`、`handoff.md` |
| C | 商业与公共服务 | 35 | 有料 1（国会信函）；名单外深写 1（RBI）；34 个未取得正文或未扫描 | `coverage.md`、`discovery.md`、`handoff.md`；交接自述「没有做完」 |
| D | 教育科研（政策专项由主控直研） | 15 | 有动态 9；本次未取得 3；未扫描 3 | `D-part-01.md`、`coverage.md`、`discovery.md`、`needs-bot.md`、`handoff.md` |
| 主控 | 政策专项 18 项 + 主线候选直读 | 18 | 政策：有动态 4（NIST、日本、NSW、香港 AIHK）、无窗内可核条目 5、本次未取得 5、其余未逐一探测；另直读商业/监管/版权 5 条、工业 3 条 | `shards/main/main-part-01~03.md` |

- 第一批四组 09:56 派出，给定时限 70 分钟；四组均超出预算，按主控 11:25 收尾通知结稿。C 组约 11:30 回报后派出 D 组（时限 35 分钟）。
- 「有动态」里包含只读到标题的条目（B 组 19 个中 12 个、A1 11 个中 5 个），母稿正文只采用已读正文者。
- **未取得率远高于 25% 阈值**，按 §5.4 应触发补搜；受整期时限约束，本期未做整轮补搜，如实列为局限，不写「静默」。

### 1.2 覆盖表结论（明细见 `shards/*/coverage.md` 与各 part 文件）

- **工业制造：有料（薄）**。实质条目：德国 CoRteX-Industrial、西门子 Designcenter（工程 agent 经 MCP server，含「运行校验检查」）、极智嘉 Gino 1 批量出货进客户仓库验证、工信部工业互联网平台培育培优通知（12-10）、Rockwell × Fine Lady Bakeries（MES，非 agent）。Rockwell × NVIDIA 离线 agent 的验证、回滚、价格、发布日期本周仍无新披露；Rockwell 官网新闻室拒绝访问。
- **创意与内容：有料**。Getty 上诉败诉、TIDAL 执行删除、Suno 标签提案与支持 YouTube 去变现、UMG × DistroKid 诉讼攻防；其余多数对象只读到标题。
- **商业与公共服务：有料（集中在监管与银行）**。国会信函、加州审查、OCBC、RBI、NIST、香港 KYA。假日 agentic 购物的新分口径数据只见到标题（未读正文，不采用）。
- **教育科研：有料（薄）**。RAND 评论、家长诉讼诉求、日本学习指导要领草案、NSW 智能眼镜禁令、布朗克斯特许学校网络获 1,500 万美元扩大 AI 使用（仅读 D 组摘要）。

### 1.3 「未取得」对象与已试入口（≥2）

| 对象 | 已试入口与结果 |
|---|---|
| 中国教育部（含素养框架原页） | ① moe.gov.cn 首页（302）；② 公开目录路径（302）；③ 动态栏目 http（空响应） |
| 欧盟 DFA 公开反馈入口 | ① digital-strategy DFA 页（未见入口与截止日）；② presscorner 首页；③ Bing RSS（无窗内条目） |
| 美国 GSA / 联邦 AI 采购 | ① gsa.gov 新闻室（无 AI 条目）；② Bing RSS；连续多期未取得 |
| ISO/IEC、UNESCO、OECD | 各自新闻页 403 或连接失败（各 1 个入口；第二入口未及尝试） |
| Rockwell 官网新闻室 | ① rockwellautomation.com newsroom（Access Denied）；② IR 页（同）；改经 PR Newswire、TMCnet 读到转载 |
| TIDAL 官方博客 | ① tidal.com/magazine 文章页（动态渲染，空）；② EDM.com、TechRepublic 转述 |
| 路透 12-07 银行条款调查稿原页 | ① MSN 转载页（动态页无正文）；② PYMNTS、Biometric Update 转述读到正文 |
| RBI 指引 PDF 正文 | ① rbidocs PDF（下载失败，据 C 组）；② 央行新闻稿已读 |
| Getty 判决书原文 | 未取得；经 Pinsent Masons out-law 与路透稿读到判决要点 |
| Chase、Citi、Wells Fargo 条款版本、Walmart、PayPal 条款原文 | 本期未再试（C 组未扫到）；仅经路透转述读到条款要点 |

### 1.4 名单外发现

五组均有 `discovery.md`，但覆盖角度不全：C 组 11 个英文 query，深写 1 条（印度 RBI 指引，已入 TOP4）；A1 组纳入 3 条（Counterpoint 人形机器人出货、CoRteX-Industrial、Assembler AI Operator Vision）；A2、B 组名单外纳入 0；D 组 26 个 query。主控直研中的名单外条目：德国 CoRteX-Industrial、香港 AIHK「Know Your Agent」、加州对银行条款的审查。Eedi 随机试验的来源 URL 与细节见 `shards/D/D-part-01.md` 第 33 项。

### 1.5 窗口纪律记录（易误读项）

| 事项 | 事件日 | 处理 |
|---|---|---|
| 欧盟 AI Act 第 9 项禁令适用日 | 2026-12-02 | 上期窗口；本周读到官网口径为 12-02（上期两家媒体写 12-01 / 12-02 不一），**背景，非本周**，仅作补正 |
| YouTube 对全 AI 音乐去变现的政策发布 | 11 月下旬 | **背景，非本周**；本周是 Suno 12-07 的表态 |
| TIDAL 宣布删除全 AI 曲目 | 11 月下旬 | **背景，非本周**；本周是 12-09 起的执行与新披露的标记比例 |
| 美国银行修订 agent 条款 | 10–11 月 | **背景，非本周**；本周是加州审查与国会信函 |
| 八州家长起诉 Google | 2026-12-01 | **上期窗口**；本周是 12-08 报道披露的诉求清单 |
| Getty 案一审 | 窗外 | **背景**；本周是 12-10 二审宣判（10:30 GMT，窗内） |
| Siemens Designcenter 发布 | 2026-12-10（美国稿件；RSS 时间戳 12-09 16:00 GMT） | 按时间戳属窗内，标「边界项」 |
| Synopsys TCAD 平台稿 | 2026-12-10 09:00 ET | 窗内（UTC 14:00），边界项；未读细节，不进正文 |

---

## §2 主线专题：闸门之后——决定要可追溯，责任要有人说清

### 2.1 结论（先行）

上期四个行业各自把批准、限额和记录移到了 agent 够不着的地方。本周新出现的问题分在闸门两侧。**闸门之内**，agent 被放行之后做出的决定对不对、人能不能看懂，开始成为被资助、被写进产品的目标。**闸门之外**，「出错由谁承担」的条款答案遇到了新的提问者：监管机构、立法者和法院。

### 2.2 闸门之内：决策可追溯成为交付目标

**① 德国 CoRteX-Industrial（A）**：27 方、三年、约 7,600 万欧元，西门子牵头，12-01 启动，12-07 在柏林交付资助承诺。分工上，DFKI 三个部门做面向生产的 AI 服务与 agent 工具——知识图谱与语义模型表示制造信息，中间件连接各系统；另一条线专门做「可追溯性」，课题负责人 Martin Ruskowski 强调要能理解自主 agent 的决定。SmartFactory-KL 以 Open SmartFactory Architecture 作为示范现场。机制上的顺序是：agent 先要读到结构化的工程与制造知识，决策才有可供追溯的依据；可追溯不是事后加日志，而是与自主能力并列的研究目标。

**② 西门子 Designcenter（A，边界项）**：工程 agent 不直接读 CAD 内核，而是经「Designcenter MCP server」访问能力；上下文来自 PLM（Teamcenter）托管的工程数据；agent 被「domain scoped」限定在特定工程域；「运行校验检查」是 agent 可执行的动作之一，工程师保留控制权。据西门子披露，Solid Edge 的 AI 自动出图把出图到可审阅状态的时间减少 60–80%（B）。未披露：校验规则集、校验失败是否阻断提交、如何回滚、按 token 或按动作的计价。

**③ 极智嘉 Gino 1（A）**：批量出货到数家客户的在用仓库做全场景运行验证，用现场任务反馈迭代具身模型。客户、台数未披露。

对照：上期指出 Rockwell 对生成 PLC 代码的验证与回滚零披露；本周 Rockwell 没有新披露，官方新闻室拒绝访问。工业侧的进展来自德国的公共资助项目与西门子的产品稿，而不是来自上期那家演示离线生成代码的厂商。

### 2.3 闸门之外：责任条款的提问者换了人

**① 美国国会（A）**：12-08 Waters 与 Pettersen 致函 FSOC 及各监管机构，列出五类关切，要求把 AI 工作组重新聚焦于金融稳定风险，并在 12-22 前逐项书面答复。信函本身不定规则，它的作用是让监管机构公开说明「已经做了什么」。

**② 加州（B）**：据路透 12-07，加州商业与消费者服务局局长 Rohit Chopra 称银行数字协议的修订可能夸大了让客户承担损失的权力，预计其它州也会关注。路透梳理的各家条款要点见 §3.3。法律上的争点是 Regulation E 的「委托访问」例外是否适用于软件 agent。

**③ 新加坡（A/B）**：OCBC 封锁第三方 agent；记者实测 Muse 反复尝试后到达登录页并索要凭证；DBS、UOB 劝阻共享凭证，DBS 称正研究让 agent 安全完成较低风险的交易。入口拦截不彻底，最后的防线仍是用户不交出凭证。

**④ 印度（A）**：RBI 12-10 的指引是自愿、原则导向的，覆盖 AI 价值链上的全部实体，并保留「必要时发布具体规定」的权力。据 Business Standard 转述，指引要求 agent 权限可限定、可独立终止，客户可要求人工协助，机构对第三方 AI 的结果负全责（B，指引 PDF 正文未取得）。

### 2.4 三份自愿性文件里的同一组条目

| 构件 | NIST SI RMF 2.0 草案（12-09） | 印度 RBI 指引（12-10） | 香港 AIHK「Know Your Agent」（12-08） |
|---|---|---|---|
| 性质 | 自愿性框架初稿，征求意见至 2027-02-08 | 自愿、原则导向指引 | 行业协会自愿性指引 |
| 范围与权限 | 对 agent 系统提出限定作用范围、权限控制（B，经转述） | 要求 agent 权限可限定（B，经转述） | 部署前审批存取与操作权限 |
| 日志与留证 | 可追溯的活动日志（B，经转述） | 未核原文 | 纪录可供审计 |
| 登记与问责 | 未在已读段落出现 | 覆盖 AI 价值链全部实体 | 为每个重要 agent 及其问责负责人建立登记纪录 |
| 人工把关 | 未在已读段落出现 | 客户可要求人工协助（B，经转述） | 金融交易或敏感对外通讯须人类审批 |
| 急停与撤销 | 未在已读段落出现 | agent 权限可独立终止（B，经转述） | 制定并定期测试紧急煞停与复原方案 |

三份文件分属标准机构、央行和行业协会，互不相关，写出的条目与上期在银行条款、OpenShell、AWS、Salesforce 里看到的「登记—策略—留证—撤销」逐项对应。差别是：上期的条目由单个厂商强制执行，本周的文件是自愿的、可被采购方直接写进问卷与合同的通用表述。

### 2.5 代价、反证与未答

1. **自愿文件没有强制力。** NIST 自认尚无共识性的可验证风险度量；RBI、AIHK 均为原则导向。
2. **责任条款的对错仍无定论。** 加州尚未见正式程序文件；路透原文未直接读到；国会的答复期限 12-22 在窗口之后。
3. **入口拦截可被绕过。** OCBC 的案例里，agent 反复尝试后到达登录页。
4. **「可追溯」还是研究目标。** CoRteX-Industrial 为期三年，是研究与示范，不是工厂已能自主运行的证据。
5. **规模数据本期缺位。** 假日 agent 成交的新分口径数据只读到标题，未采用。

---

## §3 分行业发现

### 3.1 工业制造：决策可追溯进入项目目标，工程 agent 的接口收敛到 MCP

- **德国 CoRteX-Industrial**：见 §2.2 ①。DFKI 预期其成为拟议中的欧洲 IPCEI-AI 倡议下第一个德国项目。
- **西门子 Designcenter**：见 §2.2 ②。新设 Designcenter X Essentials 档随每份 Designcenter X Solid Edge 许可免费提供，计价沿用 value-based licensing。
- **工信部 12-10 通知（A，经工信微报官方账号发布的全文关键段）**：印发通知组织开展工业互联网平台培育培优工作，以「平台智能化升级」为主要方向，要求不断提升工业互联网平台「聚数据、用模型、出智能体」能力；分专业型、行业型、协作型三类，基础级、成长级、引领级、生态级四级；附件《工业互联网平台培育培优工作方案（2026 版）》《工业互联网平台智能化发展指引（2026 版）》原文未读。这是「组织开展」，尚无评审结果、时间表与数量目标。上期「智赋万企」通知原页仍未取得。
- **极智嘉 Gino 1**：见 §2.2 ③。
- **Schneider × Nestlé（A/B，A1 组读 EuropaWire 转载的 Schneider 12-07 稿全文）**：双方联合项目对 Nestlé 全球工厂的空调箱做标准化与优化，方案设计为扩展到 300 多家工厂；试点在瑞士 Orbe 的 Nescafé 咖啡厂，据 Schneider 披露每台空调箱能耗最多降 50%、回收期不到两年；载体是 EcoStruxure Automation Expert 软件定义自动化平台。上期已写试点与数字，本周的新增量是 12-07 的正式发布稿。
- **AgiBot × PIA × Siemens Amberg（B，上期结转增量；A1 组读 gasgoo 12-08 报道）**：人形上料首轮测试完成，边缘算力在机器人本体上，PIA 按工位接入；CE 合规与产线控制系统对接留到下一阶段。
- **Rockwell**：本周只有媒体对 12-03 离线 agent 演示的二次报道；可读的新稿是 12-07 与英国 Fine Lady Bakeries 的 Plex MES 合作（A，非 agent 类）。
- **人形机器人出货（仅标题，C）**：Counterpoint 估计 2026 年第三季度人形机器人出货超过 16,000 台，增量主要来自服务业而非工厂。
- **其它已落盘但本稿未采用细节**（见 A1/A2 分片）：ABB Robotics × Meltio（12-08，增材制造单元）；Universal Robots 生态的 AI 视觉；PTC 设计侧 AI（ARC 12-06/07）；中控技术（12-05）；华大九天（12-07）。
- **静默（已核验入口）**：Siemens 全球新闻稿列表窗内三稿均与工业 AI 无关（12-10 三稿）；Siemens 的工业 AI 新量来自 Designcenter 稿与 CoRteX-Industrial。OPC Foundation、PLCopen、IEC 本期未扫描。

### 3.2 创意与内容：判定标准本周由法院、平台和生成工具三方分别给出

- **法院：Getty 诉 Stability AI（A/B）**。12-10 英格兰及威尔士上诉法院宣判。Getty 在一审结束前放弃了主要侵权主张（无法提供英国境内未经授权复制的证据），二审只审「二次侵权」。上诉法院推翻一审「软件可算物品」的认定：二次侵权条款须与主要侵权条款一致解读，「发行」只适用于有形物；判决理由还包括 Stable Diffusion 的模型权重不存储 Getty 照片的复制品。Getty 呼吁英国政府要求披露训练数据，其在美的另案诉讼继续。Pinsent Masons 的版权律师评论：判决暴露「地域缺口」——在英国可以访问一个在境外训练的模型，不足以构成二次侵权；复制发生在哪里、模型保留了什么，成为权利人诉讼策略的关键。
- **平台：TIDAL 执行（B）**。EDM.com 12-10 引 TIDAL 博客报道，TIDAL 12-09 起删除全 AI 曲目，预计年底前超过 2,900 万首，并拒收被识别为完全由机器生成的新提交；有一定 AI 辅助的歌曲在遵守规则的前提下可保留。近 90 天内送达平台的曲目有 43% 被标记为全 AI，11-06 当天超过 60%；TIDAL 称 96% 被标记的歌曲三个月内没有一次播放。TIDAL 官方博客页为动态渲染，本环境未读原文。
- **平台：YouTube Music（B，B 组读 TechRepublic 12-09 正文关键段）**。YouTube 对全 AI 生成歌曲去变现；政策发布于窗外（背景），本周是各方表态。
- **生成工具：Suno（A/B）**。Suno 12-07 在博客中表示支持 YouTube 的决定，称「对低意图音乐去变现是好事」（Billboard 标题引 CEO 语），并提出四条原则：以人类创作为中心、可适应且整体、兼顾透明与保护人类创作、与整个音乐生态共同制定。计划推出内页说明（liner notes）、列出制作贡献的 credits，以及标明「人工创作」的新标签。Variety 同文称 Suno 超过 80% 的歌曲在「自定义模式」下创作（Suno 发言人）。
- **诉讼攻防**：DistroKid 12-04 请求法院驳回 UMG 的「AI 垃圾」诉讼，称对方是为打压对手（Billboard，B 组读正文关键段）。Udio 被独立音乐人起诉（仅标题）。
- 对照上期：上期用「日志样本」判断是否复现（Udio 案）；本周 Getty 案说明，在没有输出侧复现证据时，法院会看模型本身保留了什么。两个案子把「复现」的举证拆成了输出与模型两头。
- **未采用**：Spotify 裁员、Canva、Adobe、WPP、Publicis、Omnicom、Shutterstock、芒果 TV 等本周均只读到标题。

### 3.3 商业与公共服务：闸门的条款被追问，监管给出三份自愿性回答

- 国会信函、加州审查、OCBC、RBI：见 §2.3。
- **路透梳理的各家条款要点（B，经 PYMNTS、Biometric Update 转述）**：Wells Fargo 11 月修订线上访问协议，客户对获准进入账户的 agent 行为「单独负责」；JPMorganChase 10 月修订协议，要求客户证明未向银行尚未批准的 AI 应用提供登录与账户信息，未经授权 AI 使用产生的费用由客户承担；Bank of America 警告共享凭证的后果但仍允许 agent 进行信用卡购买；Citi 称使用 agent 可能影响账户被入侵后的赔付资格。上述条款原文本期均未直接读到（Wells Fargo 第 15 条上期已直抓）。
- **法律争点（同上转述）**：Regulation E 通常禁止协议放弃其对未经授权电子转账的保护；CFPB 官方解释认为，消费者把访问工具与权限交给某人后，该人越权的损失一般由消费者承担，直到消费者通知银行；这一例外是否适用于只被授予查看权限的 agent 尚无定论。信用卡交易另受 Regulation Z 约束，未经授权用卡责任一般以 50 美元为上限。
- **NIST（A）**：见 §2.4。NIST 页面脚注说明，依 2026-09-29 行政令 14434，NIST 行文以「super intelligence」替代「artificial intelligence」；引用旧名「AI RMF」的合同与法规是否需要同步，Tech Times 12-10 提出该问题（未核原文，不采用为事实）。
- **香港 AIHK（A）**：见 §2.4。「试点项目的成功不应自动触发更大范围部署」；给出可在 90 天内启动的入门方案；覆盖银行金融、保险、前沿科技与 agent、能源公用、法律合规的应用示例。
- **欧盟 AI Act 适用日补正（A，官网口径，背景）**：欧委会 digital-strategy 页面写明，第 9 项禁令自 2026-12-02 起适用，高风险 AI 系统义务自 2027-12-02 起适用。上期两家媒体对禁令适用日的写法不一，以官网 12-02 为准；页面本身无发布日期。
- **未取得**：假日 agentic 购物的新数据（Customer Experience Dive 12-06 称 AI 影响近四分之一的消费额——仅标题，不采用）；Chase、Citi 条款原文；Walmart、PayPal 条款原文；MAS 对 OCBC 做法的表态；FSOC 12-10 会议是否就 AI 发表声明。

### 3.4 教育科研：通用工具与有护栏的导练被分开，准入手段增加

- **RAND 评论（B/C；RAND 教育负责人 Heather L. Schwartz 的评论文章，非正式报告）**：Instruction Partners 走访 7 个州 32 个课堂，观察到学生把搜索到的 AI 概览直接粘贴为答案；一项逾 26,000 名中国七至十二年级学生、30 个月数据的工作论文估计，首次使用生成式 AI 后作业时间减少、作业成绩上升、闭卷考试成绩平均约降 20%；一项田纳西州 18 所中学、两年的随机试验工作论文显示，低于年级水平的学生使用「给提示不给答案」的导练后，标准化数学成绩较对照组有小幅提升；RAND 面板显示过半美国青少年称用 AI 做作业，约三分之二同意「越用 AI 做功课越损害批判性思维」。作者建议中小学生不应接触通用 AI 工具。所引研究原文均未读。
- **家长诉讼的诉求清单（B，经 LA Times 12-08 转述起诉书）**：在学校托管账号上停用 Gemini 并要求可核实的家长同意；不得自动更新教育产品；允许学校关闭搜索中的 AI 功能；提供家长通知、同意与监控工具；保存学生与 Google AI 产品的交互记录并向学校和家长开放；教育产品中每个新版 Gemini 须做独立安全评估。三名议员致函司法部与联邦贸易委员会要求调查 Google 阻止学校屏蔽的做法（信函原文与日期未取得）。洛杉矶联合学区的做法分两层：在学区发放的学生设备上关闭 AI 模式；由一家未披露的第三方供应商在搜索结果侧移除 AI 概览。
- **Eedi × Google DeepMind 随机试验（B；D 组读 The 74 12-09 报道正文）**：英国 10 所公立学校、1,179 名中学生，每周一节课约 30–35 分钟在 Eedi 平台练数学、教师在场；答错后随机分入四种帮助：应用内标准补救、真人专家导师文字聊天、AI 导练加人工逐条审核、带个性化上下文的 AI 导练。结果：任何形式导练后答对后续题目的比例为 56%–58%，标准补救为 43%（Eedi 首席影响官 Bibi Groot）；916 名两次都参加前后测的学生中，AI 导练组与静态练习组持平，真人导练组略低；带个性化上下文没有带来明显改善。人工审核未改动即放行 94.7% 的 AI 草稿；发现 11 条含错误数学陈述的 AI 消息，其中 7 条到达学生，真人导师消息也有 7 处数学错误。约五分之一学生从未回复弹出的导师。Eedi 自 9 月起已开始另一项逾 15,000 名学生的试验，AI 直接与学生交互，仅在对话跑偏时才有人工介入。研究原文未读。
- **日本（A/B）**：12-07 中央教育审议会特别分科会出示下一期学习指导要领草案。高中必修「数学Ⅰ」新增概率统计基础；初高中理科新增「科学与社会的联系」；「信息」科内容大幅扩充，课时通过统一削减其它科目来保障；要求教师均衡覆盖「运用信息技术」「恰当处理（含媒介素养）」「理解其科学特性」三方面。草案原文与实施年份未取得。
- **澳大利亚 NSW（A）**：12-09 宣布 2027 学年起禁止在公立学校及学校活动中使用智能眼镜，州政府称其为「隐蔽的监控风险」；医疗与残障理由可逐案豁免；西澳州、维多利亚州此前已有类似措施。新加坡同日表示检视相关监管框架（仅标题）。
- **资金对照（B，D 组读 Chalkbeat 12-08 正文）**：纽约市一个特许学校网络获 1,500 万美元扩大 AI 使用，与纽约市公立学校一年期暂停形成对照。
- **中国教育 AI 厂商、高校政策、国际组织**：本期未扫描或未取得，不写「静默」。

---

## §4 五要素对比表（母稿必出）

| 行业/场景 | 主体 | 怎么搭(摘要) | 交付对象 | 代价/坑(已披露) | 证据级 |
|---|---|---|---|---|---|
| 工业 / 自主生产研究 | 西门子牵头 CoRteX-Industrial（27 方，德国联邦资助约 7,600 万欧元） | 知识图谱与语义模型表示制造信息，中间件连系统，决策可追溯为并列目标；SmartFactory-KL 示范 | 三年研发与示范项目 | 非工厂已可自主运行的证据 | A |
| 工业 / 工程 agent | 西门子 Designcenter | agent 经 MCP server 访问能力，上下文来自 Teamcenter，domain scoped，可运行校验检查，工程师保留控制权 | 设计工程软件许可（X Essentials 免费档） | 校验规则与回滚未披露；Agentic Mode 为 Early Access | A/B |
| 工业 / 仓储人形 | 极智嘉 Gino 1 | 批量出货到客户在用仓库做全场景验证，用现场反馈迭代模型 | 客户现场验证 | 客户与台数未披露 | A |
| 工业 / 平台政策 | 工信部 | 平台分三类四级培育，要求「聚数据、用模型、出智能体」 | 通知（组织开展） | 附件未读；无时间表与数量目标 | A |
| 工业 / MES | Rockwell × Fine Lady Bakeries | Plex MES 打通生产、质量、运营数据 | 两处工厂 | 非 agent 类 | A |
| 银行 / 客户条款 | Wells Fargo、JPMorganChase、BofA、Citi | 条款把 agent 行为的损失归客户 | 客户协议 | 加州审查其合法性；与 Regulation E 的关系未决 | B（经路透转述） |
| 监管 / 立法监督 | 美国国会（Waters、Pettersen） | 致函 FSOC 与各监管机构，限 12-22 前书面答复 | 信函 | 无强制力；答复期未到 | A |
| 监管 / 央行指引 | 印度 RBI | 自愿、原则导向，覆盖 AI 价值链全部实体，保留发具体规定的权力 | 指引 | PDF 正文未取得 | A（新闻稿）/ B（条款细节） |
| 标准 / 风险框架 | NIST | SI RMF 2.0 初稿，保留 4 项职能与 72 个子类，新增 agent 关注 | 自愿性框架初稿 | 无强制力；度量缺共识 | A |
| 行业协会 / 治理框架 | 香港 AIHK | Know Your Agent：登记、审批权限、人工审批、急停测试 | 自愿性指引 | 无监管强制 | A |
| 银行 / 入口拦截 | OCBC、DBS、UOB（新加坡） | OCBC 检测并阻止 agent 自主操作；三家劝阻共享凭证 | 银行侧防护 | 记者实测拦截可被绕过 | A/B |
| 版权 / 判例 | Getty × Stability AI（英国上诉法院） | 二次侵权只适用于有形物；模型权重不存储作品复制品 | 判决 | 判决书原文未读 | A/B |
| 流媒体 / 处置 | TIDAL | 删除全 AI 曲目并拒收新提交；有 AI 辅助者可留 | 平台政策执行 | 官方博客原文未读 | B |
| 音乐 / 标签 | Suno | 「人工创作」标签、内页说明与 credits | 生成平台的标签方案 | 尚未上线 | A/B |
| 教育 / 学习效果 | RAND（评论） | 通用聊天机器人与有护栏导练分开评价 | 评论文章 | 所引研究原文未读 | B/C |
| 教育 / 诉讼 | 八州家长 × Google | 托管账号停用、禁自动更新、独立安全评估等诉求 | 诉讼请求 | 起诉书原文未读 | B |
| 教育 / 课程 | 日本中央教育审议会 | 信息科扩充，课时由其它科目匀出，统计与证据判断嵌入既有学科 | 学习指导要领草案 | 草案原文未读 | A/B |
| 教育 / 设备禁令 | 澳大利亚 NSW | 2027 学年起公立学校禁用智能眼镜，逐案豁免 | 州政府决定 | 豁免审批 | A |

---

## §5 综合层：四条跨行业判断

1. **「闸门之内」开始被当作交付目标，而不是事后补丁。** 德国把「决策可追溯」与「自主计划与控制」并列写进资助项目；西门子把「运行校验检查」做成 agent 的一个动作。两家都没有回答校验失败后怎么办，这与上期 Rockwell 的空白是同一个空白，只是本周有人承认它是目标。
2. **「出错算谁的」的答案不再是银行单方面写的。** 上期读到条款原文；本周加州官员公开质疑条款效力，国会要求监管限期说明，印度央行把责任写进指引。条款、联邦法规、州执法三方的解释并不一致。
3. **治理构件从厂商功能变成通用文本。** NIST、RBI、AIHK 在三个工作日内各出一份自愿性文件，条目与上期厂商实现逐项对应。对解决方案负责人，这意味着招标问卷可以直接引用，而不必自造一套。
4. **「是否复现、是否 AI」本周各得到一个判定入口。** 法院看模型保留了什么（Getty 案），平台看标记与标签（TIDAL、Suno）。判定权分散在法院、平台与生成工具之间，没有统一标准；教育侧 RAND 评论给出的区分（通用工具与有护栏的导练）也是同一种思路——按用途而不是按技术分类。

---

## §6 证据等级说明与分布

- 分级口径见 weekly-research-evidence §2。
- TOP5 的等级：第 1 条 A（信件）/ B（加州，经转载读到的路透稿）；第 2 条 A；第 3 条 A/B 与 B；第 4 条 A（三份原文或官方新闻稿），RBI 与 NIST 的条款细节为 B；第 5 条 B/C、B、A/B、A。
- 厂商与机构口径的数字已在正文紧邻处写明来源方：西门子的 60–80%、Suno 的 80%、TIDAL 的 43% / 60% / 96%、RAND 评论所引的 20%。
- 主控亲自打开原文核对的主张：NIST 新闻稿全文、RBI 新闻稿全文、日本课程草案报道正文、NSW 报道正文、AIHK 新闻稿全文、Waters 新闻稿与信件正文段落、Getty 判决要点（Pinsent Masons 全文）、OCBC 报道正文、RBI 与 Getty 的路透稿摘要、TIDAL 执行（EDM.com 全文）、Suno（Variety 全文）、DFKI 新闻稿全文、Geek+ 新闻稿全文、Rockwell × Fine Lady Bakeries 新闻稿全文、Siemens 新闻稿列表页。
- 分组读原文的主张：RAND 评论全文、LA Times 报道全文、Chalkbeat 报道全文、Siemens Designcenter 新闻稿全文（转载）、工信微报全文关键段、YouTube Music（TechRepublic 正文关键段）。

---

## §7 本周 vs 上周

| 主线 | 上周（11-27~12-03） | 本周（12-04~12-10） | 走向 |
|---|---|---|---|
| 闸门的位置 | 闸门移到 agent 之外的运行时与平台 | 位置不变；问题转到闸门两侧 | 延续，议题前移 |
| 闸门之内 | Rockwell 对生成代码的验证与回滚零披露 | 德国项目把决策可追溯列为目标；西门子把校验检查做成 agent 动作；回滚仍无披露 | 从「没人回答」到「被列为目标」 |
| 责任归属 | Wells Fargo 条款原文到手，与 Regulation E 的冲突待诉讼 | 加州官员公开审查条款；国会要求监管 12-22 前书面说明 | 从「条款怎么写」到「条款是否有效」 |
| 银行对 agent 的做法 | 美国银行用条款与封禁设闸 | 新加坡三家银行同一做法，入口拦截被实测绕过 | 延续，并暴露漏洞 |
| 治理模板 | 登记与封禁权写在单个厂商的条款和平台里 | NIST、RBI、AIHK 三份自愿性文件写出同一组条目 | 从「厂商功能」到「通用文本」 |
| 内容是否复现 | Udio 案以日志样本为证 | Getty 案：法院看模型保留了什么；TIDAL 执行删除；Suno 提标签 | 从「输出侧取证」到「输出与模型两头」 |
| 工程接口 | MCP 与 OpenShell 主导 | 西门子把工程 agent 接口收敛到 Designcenter MCP server | 延续 |
| 人形机器人 | 落地均由集成商承担 | 极智嘉向客户仓库批量出货做验证；Rockwell 本周新稿是 MES | 本体厂商开始直接进现场，仍在验证 |
| 中国政策节奏 | 中办国办定「稳慎」，工信部定智能体数量目标 | 工信部把「出智能体」写进平台分级培育 | 从「定数量」到「进平台评价」 |
| 教育入口 | 学区加闸、家长起诉、结果挂钩采购 | 诉讼诉求清单可读；评论把通用工具与导练分开；NSW 禁设备；日本改课程 | 从「能不能关」到「关了之后用什么」 |
| Agent 成交规模 | 黑五 agent 结账不到 1% | 新数据只读到标题，未采用 | 本期未核 |

收束：上期的结论是「单元定了，闸门就建在单元外面」，留下的问题是闸门之内的事。**这一周，闸门之内的事开始被当作目标写出来，闸门之外的责任条款开始被别人来问。** 仍未回答的是：校验失败后怎么办，监管会不会给出统一的责任口径，以及假日 agent 成交的新占比。

---

## §8 来源清单（仅列母稿直接引用）

**工业制造**
- DFKI CoRteX-Industrial（EuropaWire 刊发 DFKI 新闻稿）｜2026-12-10｜https://news.europawire.eu/germany-commits-e76-million-to-factory-ai-that-can-plan-produ
- Siemens Designcenter（Design And Reuse 转载西门子新闻稿）｜2026-12-10｜https://www.design-reuse.com/news/202531563-siemens-designcenter-puts-industrial-ai-to-work-for-designers-and-engineers/
- Siemens 新闻稿列表页｜抓取 2026-12-11｜https://press.siemens.com/global/en/press
- 极智嘉 Gino 1（ACCESS Newswire 经 Yahoo Finance）｜2026-12-09｜https://finance.yahoo.com/technology/ai/articles/geekplus-gino-1-humanoid-robot-093000824.html
- 工信部工业互联网平台培育培优通知（工信微报经腾讯新闻）｜2026-12-10｜https://news.qq.com/rain/a/20261210A0CC1J00
- Rockwell × Fine Lady Bakeries（PR Newswire 经 TMCnet）｜2026-12-07｜https://www.tmcnet.com/usubmit/2026/12/07/10491666.htm
- Rockwell 离线 agent 二次报道（Industrial Cyber）｜2026-12-08｜https://industrialcyber.co/news/rockwell-automation-advances-industrial-ai-with-offline-agents-secure-runtimes-and-edge-based-code-generation/

**创意与内容**
- Getty 上诉判决要点（Pinsent Masons out-law）｜2026-12-10｜https://www.pinsentmasons.com/out-law/news/getty-loses-appeal-over-ai-copyright-claims
- Getty 上诉判决（路透稿经 The News International）｜2026-12-10｜https://www.thenews.com.pk/latest/1427164-getty-images-loses-uk-copyright-appeal-against-stability-ai
- TIDAL 执行删除（EDM.com）｜2026-12-10｜https://edm.com/news/tidal-purges-ai-generated-music/
- Suno 指南与标签（Variety）｜2026-12-07｜https://variety.com/2026/music/news/suno-new-guidelines-ai-music-1236967842/
- YouTube Music 与 TIDAL 处置对比（TechRepublic）｜2026-12-09｜https://www.techrepublic.com/article/news-youtube-music-vs-tidal-ai-songs/
- DistroKid 请求驳回 UMG 诉讼（Billboard）｜2026-12-04｜https://www.billboard.com/pro/distrokid-fights-universal-music-ai-slop-lawsuit/

**商业与公共服务**
- Pettersen 与 Waters 致 FSOC 信（议员新闻稿）｜2026-12-08｜https://pettersen.house.gov/news/documentsingle.aspx?DocumentID=2029
- 加州审查银行条款（PYMNTS 转述路透）｜2026-12-08｜https://www.pymnts.com/legal/2026/california-scrutinizes-bank-terms-that-put-ai-agent-losses-on-customers/
- 银行条款与授权争议（Biometric Update 转述路透）｜2026-12-09｜https://www.biometricupdate.com/202612/banks-seek-to-shift-ai-agent-losses-to-consumers-as-regulators-question-authorization
- OCBC 封锁 AI agent（The Straits Times）｜2026-12-06｜https://www.straitstimes.com/tech/ocbc-blocks-ai-agents-like-muse-from-transacting-on-users-behalf-other-banks-discourage-use
- RBI RAAI Guidance 新闻稿｜2026-12-10｜https://www.rbi.org.in/Scripts/BS_PressReleaseDisplay.aspx?prid=64170
- RBI 指引报道（Rediff）｜2026-12-10｜https://www.rediff.com/business/report/rbi-issues-framework-for-responsible-ai-in-financial-sector/20261210.htm
- NIST SI RMF 2.0 草案新闻稿｜2026-12-09｜https://www.nist.gov/news-events/news/2026/12/nist-drafts-updated-super-intelligence-risk-management-framework-seeks
- 香港 AIHK「Know Your Agent」（PR Newswire 经 hubnews）｜2026-12-08｜https://www.thehubnews.net/archives/693071
- 欧盟 AI 监管框架页（适用日口径）｜抓取 2026-12-11｜https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai

**教育科研与政策**
- RAND 评论｜2026-12-07｜https://www.rand.org/pubs/commentary/2026/12/when-ai-does-the-homework-students-lose-the-skills.html
- 家长诉讼诉求与洛杉矶联合学区（Los Angeles Times）｜2026-12-08｜https://www.latimes.com/world-nation/story/2026-12-08/parents-sue-google-ai-in-schools-lausd
- 布朗克斯特许学校网络获资助（Chalkbeat New York）｜2026-12-08｜https://www.chalkbeat.org/newyork/2026/12/08/bronx-charter-network-gets-15-million-to-expand-ai/
- 日本学习指导要领草案（The Japan Times）｜2026-12-07｜https://www.japantimes.co.jp/news/2026/12/07/japan/japan-school-curricula-revamp/
- NSW 禁智能眼镜（路透稿经 Straits Times）｜2026-12-09｜https://www.straitstimes.com/asia/australianz/australias-most-populous-state-bans-smart-glasses-in-public-schools

---

## §9 覆盖与局限

- **检索工具**：`WebSearch` 返回 403，本期未使用；全程 Bing News RSS 与原文直抓。动态渲染页（MSN、TIDAL 博客）与反爬站点（Rockwell 新闻室、ISO）读不到正文。
- **覆盖未完成（本期最主要的局限）**：固定名单 163 项中，取得「有动态」结论的 47 项（A1 11、A2 7、B 19、C 1、D 9），其中读到正文的不足一半；明确「无动态」的 17 项（A2 7、B 10，后者未开一手官网）；其余 99 项为「未取得正文」或「未扫描」。五组均按主控收尾通知提前结稿，C 组自述未做完。未取得率高于 25% 阈值而未做整轮补搜。**本期不提供与上期可比的覆盖数与行业有料数，也不绘制行业有料数柱状图**（数据不完整，画出来会误导）。
- **名单外发现不完整**：五组均写出 `discovery.md`，但 A2 组只用固定名单 query（名单外纳入 0），B 组未执行任务书的宽口径示例 query（纳入 0），A1 组纳入 3 条，C 组纳入 1 条（11 个英文 query），D 组用了 26 个 query。主控直研补充 4 条名单外条目。
- **厂商与机构口径**：西门子 60–80%、Suno 80%、TIDAL 43% / 60% / 96%、Geek+「市场认可」均为自述，无第三方审计。
- **原文缺口**：Getty 判决书、RBI 指引 PDF、NIST 草案正文、路透 12-07 原稿、家长诉讼起诉书、议员致 DOJ/FTC 信、日本草案、TIDAL 官方博客、Chase/Citi/Walmart/PayPal 条款、工信部通知附件、中国教育部原页。
- **上期结转跟踪点的本期结果**：TIDAL 删除已执行（B）；Rockwell 离线 agent 无新披露；Chase、Citi、Walmart、PayPal 条款原文未取得；假日 agent 成交新数据未读正文；家长诉讼有诉求清单新增；中办国办与教育部原页未取得；工信部「智赋万企」原页未取得，本期另有平台培育培优通知；Harvard 结果挂钩采购、芝加哥表决、Anne Arundel、韩国作弊统计、GSA、徐工汉云、树根互联、EloElo、Canva 博客、Shutterstock 公告均未核到。
- **边界项**：Siemens Designcenter（美国 12-10 稿，RSS 12-09 16:00 GMT）；Synopsys TCAD 稿（12-10 14:00 GMT）未采用。
- **未覆盖**：大健康一级行业不在范围。
- **过程记录**：第一批四组 09:56 派出，产出速度远低于预期；主控 11:25 通知收尾，并从 11:25 起亲自直读重点候选原文（`shards/main/`）。D 组于 C 组回报后派出，时限 35 分钟。
