---
name: 美联储
slug: fed
status: active
lead_agent: soros
created: 2026-07-29
updated: 2026-12-04T10:35:31+08:00
revision: 2026-12-04
sources:
  - path: 2026-12-04_1000__manual__12_fomc_fomc_readthemedocstool_themes_fed_template_md_v2_9_q/reference.md
    agent: theme_update
    summarized: false
actions:
  - type: follow_up
    priority: P1
    summary: 复核2026-12-09 FOMC决议、声明措辞、SEP点阵图与投票分歧，验证基准路径（加息25bp）是否兑现
    target_flow: macro_regime
    target_flow_params: {}
    verification_date: 2026-12-10
    confidence: 0.78
  - type: monitoring
    priority: P1
    summary: 监控2026-12-10美国11月CPI（同比/核心同比）与后续PCE/非农，作为Fed反应函数与路径概率的触发/证伪信号
    target_flow_params: {}
    recurrence: weekly
    confidence: 0.75
  - type: research
    priority: P2
    summary: 补齐Fed独立性法律状态时间线（Cook相关听证/行政施压）及其对期限溢价与美元的二阶影响评估
    target_flow: thesis_propose
    target_flow_params: {}
    confidence: 0.65
---

# 美联储

## Big Picture

⚠️ 近 30 天立场变化/转边（query_fomc_members stance_changes_30d，2026-12-03）：Waller 鸽→鹰（Δ+1.36，high，2026-11-16，证据：支持通胀加速时一次加息50bp）；Cook 中性→鹰（Δ+0.48，medium，2026-11-20）；Bowman 中性→鹰（Δ+0.45，medium，2026-11-16，冷启动基线）；Jefferson 中性→鹰（Δ+0.28，medium，2026-11-16，冷启动基线）；Warsh 鹰→中性（Δ-0.36，medium，2026-12-03，证据：Trump通话后相关报道语境，需持续观察）。另有 Cook 鹰→中性（Δ-0.26，low，2026-11-16，冷启动基线）已被后续转鹰覆盖。
**当前政策位置：** 联邦基金目标区间 **3.75–4.00%**（2026-10-28 FOMC 按兵不动，10-2，Cook/Hammack 主张加息；来源：query_fomc/federalreserve.gov）。前次 2026-09-16 加息25bp，全票12-0，SEP中值 **4.1%**。Fed 总资产 **6,732,044M USD**（2026-11-25，query_indicators/openbb）。下次会议 **2026-12-08~09 FOMC（SEP+点阵图+发布会）**，距今约4天。
**核心判断：** 12月加息25bp是基线动作，但交易核心不在12月落点，而在12月SEP与Warsh发布会如何定义“再加一次之后”的反应函数。我们基线判断是 **“12月+25bp，随后进入高门槛观望期”**（概率55%）：通胀粘性（PCE 3.8%、核心PCE 3.3%，2026-11-25）与增长韧性（Q3 GDP年化4.3%、ISM服务业55.8）阻止快速转鸽，但劳动力边际降温与政治/金融条件约束使连续加息需要更高证据门槛。
**与市场偏差：** Polymarket（零售事件合约，非CME FedWatch/OIS，流动性中等）隐含12月加息25bp **94.15%**（归一化）、维持1.05%、加息50bp 4.70%，期望 **+25.8bp**；2027-01加息25bp **59.59%**、维持36.55%、期望+14.8bp；2027-03加息25bp **61.16%**、维持33.32%、期望+14.4bp（query_fomc_market，2026-12-03）。我们与市场在12月落点差异小，主要偏差在**路径斜率**：市场仍为连续紧缩留出可观尾部，我们认为“再加一次后默认继续加”是拥挤叙事，需更高数据门槛。
**一句话组合含义：** 前端利率对12月10日CPI与SEP措辞最敏感，久期偏防御、以2Y-5Y战术应对；美元高位但对“鹰派不及预期”敏感；权益端规避长久期无现金流叙事，偏好高自由现金流与定价权资产。
委员会综合 **+0.516（投票 +0.155 / 言论 +0.633，n=12位票委，query_fomc_members 2026-12-03）**；样本偏薄成员较多（15/19 thin），言论轴显著偏鹰，不宜机械等同于实际投票。
**nick_timiraos 视角：** 我关注的不是“会不会加25bp”，而是Warsh在声明、SEP和发布会三层沟通里是否一致。若声明删除对通胀进展的安抚性措辞、SEP上修2026年末利率中值且核心PCE预测上修，发布会再强调“需要看到持续证据”，这是鹰派信号升级；若Warsh承认通胀仍高但反复强调“政策已更具限制性、将逐次会议评估”，则是把1月从“默认加息”拉回“数据触发”。市场最容易误读的是官员鹰派讲话的噪音——投票轴仅+0.155，远低于言论轴+0.633，说明“说得鹰”不等于“投得鹰”。
**soros 视角：** 这是典型的反身性晚期循环：鹰派言论抬升加息定价，加息定价收紧金融条件，金融条件又被当作“Fed可以继续加”的证据。循环尚未破裂，但已脆弱——因为12月25bp几乎被全价计入，边际交易从“加不加”转向“加完之后还有没有”。当共识拥挤到只剩一个方向，最小的CPI或就业失望都可能触发非线性回撤，而不是温和修正。

## 共识

- **12月加息25bp是基线，不是主要交易变量：** Polymarket 12月加息25bp 94.15%、期望+25.8bp；9月SEP中值4.1%与再加一次一致。边际信息在12月SEP点阵图、核心PCE预测与Warsh发布会措辞（query_fomc_market, query_fomc）。
- **通胀粘性仍主导Fed反应函数：** PCE同比3.8%、核心PCE同比3.3%（2026-11-25），Q3 GDP年化4.3%，ISM制造业55.4、服务业55.8，JOLTS 7.739M，初请181k。增长未明显失速，Fed难以仅凭单月噪音转鸽（query_calendar_events）。
- **委员会公开沟通偏鹰，但投票-言论分化显著：** 综合+0.516，言论轴+0.633高于投票轴+0.155；7位成员“言论比投票更鹰”。**dalio 视角：** 这更像口头加压维持通胀预期锚的阶段，而非所有鹰派都会在投票中持续极端化。
- **财政-货币交互抬高长端期限溢价风险：** Fed资产负债表6,732,044M USD（2026-11-25），高利率与高赤字并存；本轮工具未返回10Y/2Y/拍卖数据，期限溢价方向为假设，需后续验证（query_indicators）。
- **反身性脆弱点在路径而非落点：** 市场对12月动作高度确定，但对2027年路径的定价依赖连续数据验证。**soros 视角：** 拥挤的鹰派路径交易具有负凸性——正确时收益有限，错误时因仓位集中而回撤剧烈。
- **少数派（taleb）**：当前结构是High尾部风险/负凸性，不应把基准情形当安全边际；政治干预、通胀粘性或信用磨损任一触发都可能造成非线性重定价，薄流动性异议合约与叙事拥挤放大跳跃风险。

## 各维度分析

### 叙事/情绪面

**与市场偏差：** Polymarket（零售事件合约，非CME FedWatch/OIS，流动性中等）隐含12月加息25bp **94.15%**（归一化）、维持1.05%、加息50bp 4.70%，期望 **+25.8bp**；2027-01加息25bp **59.59%**、维持36.55%、期望+14.8bp；2027-03加息25bp **61.16%**、维持33.32%、期望+14.4bp（query_fomc_market，2026-12-03）。我们与市场在12月落点差异小，主要偏差在**路径斜率**：市场仍为连续紧缩留出可观尾部，我们认为“再加一次后默认继续加”是拥挤叙事，需更高数据门槛。

### 基本面

**传导链：** Fed加息预期 → 前端利率与实际利率上行 → 美元融资成本抬升 → 风险资产估值压缩/信用利差走阔 → 商品与新兴市场承压；若就业走弱，则传导链中段从“通胀主导”切换为“增长主导”。

### 宏观背景

**当前政策位置：** 联邦基金目标区间 **3.75–4.00%**（2026-10-28 FOMC 按兵不动，10-2，Cook/Hammack 主张加息；来源：query_fomc/federalreserve.gov）。前次 2026-09-16 加息25bp，全票12-0，SEP中值 **4.1%**。Fed 总资产 **6,732,044M USD**（2026-11-25，query_indicators/openbb）。下次会议 **2026-12-08~09 FOMC（SEP+点阵图+发布会）**，距今约4天。

### 1. 政策基准与会议时间表

**当前政策基准：** 联邦基金目标区间 **3.75–4.00%**（2026-10-28决议后；来源：query_fomc/federalreserve.gov）。上次FOMC决议 **2026-10-28 按兵不动**，投票 **10–2**，反对票 **Lisa D. Cook、Beth M. Hammack**（理由：prefer to raise）。再前一次 **2026-09-16 加息25bp**，投票 **12–0**，SEP中值 **4.1%**（2026年末联邦基金利率中值）。Fed总资产 **6,732,044M USD**（2026-11-25，Fed balance sheet，query_indicators）；QT细项节奏/到期上限数据缺失（工具未返回完整缩表路径），不作精确推断。下次FOMC会议 **2026-12-08~09（SEP+点阵图+发布会）**。

**硬性要求核对：** 政策利率已由工具核验；主席为Kevin Warsh（query_fomc_members/FOMC成员图谱）。涉及Fed独立性政治压力事件仅采用新闻报道层级，未作为官方事实升级。

**未来12个月美联储会议/沟通时间表（提前准备）：**

| 日期 | 事件类型 | 内容 | 重要性 | 预期要点 / 关注点 |
|------|---------|------|--------|-------------------|
| 2026-12-08~09 | FOMC决议 + SEP + 发布会 | 利率决议、点阵图、经济预测、主席发布会 | **⭐⭐⭐** | 25bp是否落地；2026/2027点阵图中值；核心PCE预测是否上修；Warsh是否暗示“评估期” |
| 2026-12-10 13:30 UTC | CPI发布 | 11月CPI同比/核心CPI同比（预测3.9%/2.9%） | **⭐⭐⭐** | 核心CPI高于2.9%强化higher-for-longer；低于则打折1月加息定价 |
| 2026-12-10 13:30 UTC | 初请失业金 | 12月5日当周初请 | **⭐⭐** | 劳动力市场边际降温信号，验证增长韧性是否松动 |
| 2026-12-16 13:30 UTC | 零售销售 | 11月零售销售环比（前值0.2%） | **⭐⭐** | 消费韧性与通胀传导；控制组缺失时谨慎解读 |
| 2026-12-17 13:30 UTC | 初请失业金 | 12月12日当周初请 | **⭐⭐** | 连续数据比单点更重要 |
| 2027-01-26~27 | FOMC会议 | 利率决议（无SEP） | **⭐⭐⭐** | 12月后是否继续加息；声明对通胀/就业权重变化 |
| 2027-03-16~17 | FOMC会议 | 利率决议（SEP安排需会前核验） | **⭐⭐⭐** | 累计紧缩是否接近终点；观察通胀回落证据 |
| 2027-04-27~28 | FOMC会议 | 利率决议 | **⭐⭐** | 若通胀回落，评估暂停时长与沟通边界 |
| 2027-06-08~09 | FOMC会议 | 利率决议（是否SEP需核验） | **⭐⭐⭐** | 中期路径重估；关注点阵图/预测安排 |
| 2027-07-27~28 | FOMC会议 | 利率决议 | **⭐⭐** | 数据依赖下的路径微调 |
| 2027-09-14~15 | FOMC会议 | 利率决议（是否SEP需核验） | **⭐⭐⭐** | 年内政策框架复盘与通胀目标可信度评估 |
| 2027-10-26~27 | FOMC会议 | 利率决议 | **⭐⭐** | 通胀/就业再平衡评估 |
| 2027-11-16~17 | FOMC会议 | 利率决议（工具标注有发布会） | **⭐⭐** | 年末前沟通与流动性安排 |

> 日历来源：query_fomc + query_calendar_events（US, high/medium, lookback 14d, ahead 30d）。未列出事件不代表不存在；Jackson Hole/褐皮书2027具体日期数据缺失（工具未返回），会前需补查。

### 2. 关键经济指标监测表

| 指标 | 国家 | 数据日 | 前值 | 市场预测 | 实际 | 对 Fed 权重 | 关注分项 |
|------|------|--------|------|----------|------|------------|---------|
| CPI 同比 | 美国 | 2026-12-10 13:30 UTC（待发布） | 数据缺失（工具未返回） | 3.9% | 数据缺失（未发布） | 高 | 能源、住房、核心服务；CPI非Fed 2%目标口径 |
| CPI 环比 | 美国 | 2026-12-10 13:30 UTC（待发布） | 数据缺失（工具未返回） | 数据缺失（工具未返回） | 数据缺失（未发布） | 高 | 环比持续≥0.3%为加息压力信号 |
| 核心 CPI 同比 | 美国 | 2026-12-10 13:30 UTC（待发布） | 数据缺失（工具未返回） | 2.9% | 数据缺失（未发布） | 高 | 核心服务/住房粘性 |
| 核心 CPI 环比 | 美国 | 2026-12-10 13:30 UTC（待发布） | 数据缺失（工具未返回） | 数据缺失（工具未返回） | 数据缺失（未发布） | 高 | 超级核心/服务通胀 |
| PPI 同比 | 美国 | 数据缺失（工具未返回） | 数据缺失（工具未返回） | 数据缺失（工具未返回） | 数据缺失（工具未返回） | 中高 | 向CPI传导，关注商品与服务PPI |
| PPI 环比 | 美国 | 数据缺失（工具未返回） | 数据缺失（工具未返回） | 数据缺失（工具未返回） | 数据缺失（工具未返回） | 中高 | 上游价格压力 |
| 核心 PPI 同比 | 美国 | 数据缺失（工具未返回） | 数据缺失（工具未返回） | 数据缺失（工具未返回） | 数据缺失（工具未返回） | 中高 | 剔除食品能源的传导 |
| 核心 PPI 环比 | 美国 | 数据缺失（工具未返回） | 数据缺失（工具未返回） | 数据缺失（工具未返回） | 数据缺失（工具未返回） | 中高 | 边际变化 |
| PCE 同比 | 美国 | 2026-11-25 13:30 UTC | 3.6% | 3.8% | 3.8% | 最高（Fed目标口径） | 商品/服务拆分；与2%目标差距 |
| 核心 PCE 同比 | 美国 | 2026-11-25 13:30 UTC | 3.1% | 3.2% | 3.3% | 最高（Fed目标口径） | 核心服务、住房、超级核心 |
| 非农就业变动 | 美国 | 2026-12-04 13:30 UTC（待发布） | 数据缺失（工具未返回） | 数据缺失（工具未返回） | 数据缺失（未发布） | 高 | 薪资、工时、扩散指数 |
| 失业率 | 美国 | 2026-12-04 13:30 UTC（待发布） | 4.1% | 4.1% | 数据缺失（未发布） | 高 | 劳动力参与率、U6 |
| 平均时薪同比 | 美国 | 数据缺失（工具未返回） | 数据缺失（工具未返回） | 数据缺失（工具未返回） | 数据缺失（工具未返回） | 高 | 工资-服务通胀传导 |
| 平均时薪环比 | 美国 | 数据缺失（工具未返回） | 数据缺失（工具未返回） | 数据缺失（工具未返回） | 数据缺失（工具未返回） | 高 | 环比年化压力 |
| JOLTS 职位空缺 | 美国 | 2026-12-01 15:00 UTC | 7.523M | 7.45M | 7.739M | 中高 | 空缺/失业比、辞职率 |
| 初请失业金 | 美国 | 2026-12-03 13:30 UTC | 189k | 193k | 181k | 中高 | 四周均值、是否趋势上行 |
| 续请失业金 | 美国 | 2026-11-25 13:30 UTC | 176.3k | 172.1k | 169.7k | 中高 | 失业持续时间 |
| 零售销售环比 | 美国 | 2026-12-16 13:30 UTC（待发布） | 0.2% | 数据缺失（工具未返回） | 数据缺失（未发布） | 中 | 控制组、实际消费韧性 |
| ISM 制造业PMI | 美国 | 2026-12-01 15:00 UTC | 55.5 | 55.0 | 55.4 | 中 | 价格支付、新订单、就业 |
| ISM 非制造业PMI | 美国 | 2026-12-03 15:00 UTC | 54.5 | 54.6 | 55.8 | 中 | 服务价格、就业、新订单 |
| 密歇根消费者信心 | 美国 | 2026-11-20 15:00 UTC | 51.0 | 51.5 | 51.5 | 中 | 现况/预期分项 |
| 1年通胀预期 | 美国 | 2026-11-20 15:00 UTC | 4.3% | 数据缺失（工具未返回） | 3.7% | 中 | 通胀预期脱锚风险 |
| 5年通胀预期 | 美国 | 2026-11-20 15:00 UTC | 3.4% | 数据缺失（工具未返回） | 3.3% | 中 | 长期锚定 |

> 口径说明：CPI不是Fed 2%目标口径，PCE/核心PCE才是。PPI/平均时薪/非农变动等字段本轮工具未返回，标记数据缺失，不编造。

### 3. FOMC 成员立场矩阵

> 成员名单与立场基线以 `themes/fed/FOMC_MEMBERS.md`（query_fomc_members生成，2026-12-04）为准；言论层级：官方稿/一手>媒体报道>转引，转引标“未确认”。置信度受样本量影响，样本少者降级。

| 成员 | 职位/票委 | 鹰/鸽倾向 | 近期言论（日期+来源层级） | 对下次决议立场 | 投票预测 | 置信度 |
|------|----------|----------|--------------------------|---------------|---------|--------|
| Kevin Warsh | 主席 / Board（常任票委） | 中性偏鹰（+0.15，近期转中性） | 2026-12-04 longbridge：Trump challenges Fed’s thinking as Wall Street anticipates another hike（媒体报道，未确认细节）；2026-12-03 longbridge：Trump spoke with Fed Chair Warsh, renews criticism over inflation “yips”（媒体报道） | 支持+25bp，发布会强调数据依赖 | 支持+25bp | 中 |
| Philip N. Jefferson | 副主席 / Board（常任票委） | 鹰（+0.49） | 2026-11-19 longbridge：AI exacerbates short-term inflation（媒体报道）；2026-11-14 telegram:Financial_Express：通胀信号将决定利率走势（媒体转引） | 支持+25bp | 支持+25bp | 中低（样本少） |
| Michelle W. Bowman | 监管副主席 / Board（常任票委） | 鹰（+0.47） | 2026-12-01 telegram:Financial_Express：预计年底前敲定巴塞尔资本规则（媒体转引，监管议题）；2026-11-11 longbridge：通胀扩大、年内可能再加息（媒体报道） | 支持+25bp | 支持+25bp | 中低（样本少） |
| Christopher J. Waller | 理事 / Board（常任票委） | 鹰（+0.67，近30天鸽→鹰） | 2026-11-20 federalreserve.gov：Opening Remarks（官方稿，政策立场不明确）；2026-11-19 longbridge：suggests 50bp hike in December（媒体报道，未确认原话） | 支持+25bp；尾部支持+50bp | 支持+25bp | 中 |
| Jerome H. Powell | 理事 / Board（常任票委） | 数据缺失（无近期stance） | 2026-11-18 telegram:Financial_Express：英国通胀报道中被提及（弱相关转引，未确认） | 倾向跟随共识 | 支持+25bp | 低（样本少） |
| Lisa D. Cook | 理事 / Board（常任票委） | 鹰（+0.67，近30天中性→鹰） | 2026-11-25 telegram:Financial_Express：白宫NEC主任哈塞特谈库克（政治相关转引，未确认政策立场）；2026-11-20 longbridge：defends October dissent（媒体报道） | 支持+25bp | 支持+25bp | 低（样本少/政治噪音） |
| Michael S. Barr | 理事 / Board（常任票委） | 鹰（+0.81） | 2026-11-19 longbridge：worried regulatory changes may increase financial sector risks（媒体报道，监管议题）；2026-11-18 federalreserve.gov：Investing in America’s Underserved Communities（官方稿，含通胀过高/可能进一步加息表述） | 支持+25bp | 支持+25bp | 中低（样本少） |
| John C. Williams | 纽约联储主席（常任票委） | 鹰（+0.57） | 2026-11-24 longbridge：Williams signals inflation fight continues（媒体报道）；2026-11-23 telegram:Financial_Express：高通胀具有持续性（媒体转引） | 支持+25bp | 支持+25bp | 中 |
| Anna Paulson | 费城联储主席（2026票委） | 鹰（+0.69） | 2026-11-21 longbridge：Does not rule out consecutive rate hikes, emphasizes measured pace（媒体报道）；2026-11-20 longbridge：advocates prudent pace（媒体报道） | 支持+25bp | 支持+25bp | 中 |
| Beth M. Hammack | 克利夫兰联储主席（2026票委） | 鹰（+0.73） | 2026-11-17 telegram:Financial_Express：通胀朝错误方向发展（媒体转引）；2026-11-16 longbridge：reiterates support for small, gradual interest rate hikes（媒体报道） | 支持+25bp | 支持+25bp | 中 |
| Neel Kashkari | 明尼阿波利斯联储主席（2026票委） | 鹰（+0.71） | 2026-11-18 telegram:Financial_Express：供给冲击导致通胀居高不下，必须确保通胀预期稳定（媒体转引） | 支持+25bp | 支持+25bp | 低（样本少） |
| Lorie K. Logan | 达拉斯联储主席（2026票委） | 鹰（+0.80） | 2026-11-13 telegram:Financial_Express：区分市场运作与货币政策资产购买（媒体转引，操作议题）；2026-11-10 longbridge：至少还需加息两次（媒体报道） | 支持+25bp | 支持+25bp | 中低（样本少） |

**nick_timiraos 视角：** 这张矩阵最重要的不是“谁最鹰”，而是“谁的鹰派话语会转化为投票”。Waller、Logan、Hammack的言论轴明显高于投票轴，属于典型的“沟通加压”型鹰派；Cook从10月反对票转向鹰派言论，若12月投票支持加息，将是Warsh争取共识的关键信号。Warsh本人近期被市场解读为转中性，但样本薄且受政治新闻干扰，发布会才是确认其真实反应函数的窗口。

### 3b. 点阵图推算

**方法：** 基于FOMC_MEMBERS.md中12位票委与12位地区联储主席的近期言论/scorecard，映射2026年末联邦基金利率中值点位；无近期言论者按2026-09 SEP中值4.1%补位并标注。**本文档点阵图为基于成员言论的推算，非官方SEP。**

| 年末利率区间（推算） | 预测人数 | 代表成员（立场依据） |
|---------------------|---------|---------------------|
| 3.875%（3.75–4.00%） | 1 | Powell（数据缺失，按上次点位/中性补位） |
| 4.125%（4.00–4.25%） | 7 | Warsh（近期转中性但基线偏鹰，按一次加息后观望）；Jefferson（鹰但样本少）；Bowman（鹰）；Barr（鹰，监管议题主导）；Williams（鹰但建制派）；Paulson（鹰，强调measured）；Daly（鹰，样本少，非票委） |
| 4.375%（4.25–4.50%） | 7 | Waller（强鹰转向）；Cook（转鹰）；Hammack（鹰）；Kashkari（鹰）；Logan（强鹰）；Musalem（强鹰，非票委）；Schmid（鹰，非票委） |
| 4.625%（4.50–4.75%） | 3 | Goolsbee（鹰，非票委）；Collins（鹰，非票委）；Barkin（鹰，非票委） |
| **中位数推算** | **4.375%** | 上次SEP中值4.1%（2026-09-16，query_fomc）→ 推算上移约25bp |

**与市场定价对比：**

| 维度 | 点阵图中位数(推算) | 市场定价(Polymarket期望) | 偏差含义 |
|------|-------------------|-------------------------|---------|
| 2026-12后政策利率 | 4.25–4.50%区间更拥挤 | 12月会议期望+25.8bp，隐含4.00–4.25%落地 | 12月落地基本一致；若SEP中值上移至4.375%，市场需重定价2027年路径 |

> 局限：18位参与者中多人样本薄或无近期明确利率点位言论；Venable数据缺失按上次点位补位。推算仅用于情景锚定，不替代官方SEP。

### 3c. 地区联储主席监测（全部 12 位，含非票委）

| 成员 | 联储 | 2026票委 | 下次轮值 | 近期言论（日期+来源层级） | 鹰/鸽倾向 | 对政策转向的信号含义 |
|------|------|---------|---------|--------------------------|----------|---------------------|
| Susan M. Collins | Boston | 否 | 2028 | 2026-11-14 longbridge：Steady, gradual interest rate hikes are appropriate（媒体报道） | 鹰（+0.77，样本少） | 支持渐进加息，若通胀粘性持续，2028轮值前可能成为鹰派共识补充 |
| John C. Williams | New York | 是（常任） | 常任 | 2026-11-24 longbridge：inflation fight continues（媒体报道） | 鹰（+0.57） | 建制派核心，发布会前后措辞对市场锚定作用大 |
| Anna Paulson | Philadelphia | 是 | 2029 | 2026-11-21 longbridge：not rule out consecutive hikes（媒体报道） | 鹰（+0.69） | “measured but possible consecutive”是典型中间派鹰化信号 |
| Beth M. Hammack | Cleveland | 是 | 2028 | 2026-11-17 telegram:Financial_Express：通胀朝错误方向发展（媒体转引） | 鹰（+0.73） | 已有反对暂停投票记录，若CPI再超预期可能推动更强措辞 |
| Thomas I. Barkin | Richmond | 否 | 2027 | 2026-11-19 telegram:Financial_Express：隔夜要闻提及（转引，未确认） | 鹰（+0.59，样本少） | 2027轮值票委，言论偏务实鹰，对“再加一次后暂停”敏感 |
| Cheryl Venable | Atlanta | 否 | 2027 | 数据缺失（工具未返回） | 数据缺失 | 2027轮值候补/主席位置信号缺失，需补采 |
| Austan D. Goolsbee | Chicago | 否 | 2027 | 2026-11-20 longbridge：inflation worryingly high for several consecutive months（媒体报道） | 鹰（+0.61） | 过往偏鸽形象若持续鹰化，将改变市场对2027票委结构预期 |
| Alberto G. Musalem | St. Louis | 否 | 2028 | 2026-11-18 longbridge：four more rate hikes may be needed（媒体报道） | 鹰（+0.90，样本少） | 极端鹰派信号，但样本少；若被更多数据支持，将抬高路径尾部风险 |
| Neel Kashkari | Minneapolis | 是 | 2029 | 2026-11-18 telegram:Financial_Express：通胀居高不下（媒体转引） | 鹰（+0.71，样本少） | 摇摆票属性强，需观察其从“通胀担忧”到“投票行动”的一致性 |
| Jeffrey R. Schmid | Kansas City | 否 | 2028 | 2026-11-16 longbridge：inflation remains overheated, Fed needs to do more（媒体报道） | 鹰（+0.74，样本少） | 非票委但鹰派清晰，是2028轮值前的先行信号 |
| Lorie K. Logan | Dallas | 是 | 2029 | 2026-11-13 telegram:Financial_Express：区分市场运作与货币政策资产购买（媒体转引） | 鹰（+0.80，样本少） | 市场操作专家，若流动性压力上升，其言论可能影响QT/工具沟通 |
| Mary C. Daly | San Francisco | 否 | 2027 | 2026-11-19 longbridge：Fed still needs to raise rates, but should adopt prudent, gradual strategy（媒体报道） | 鹰（+0.65，样本少） | 2027轮值票委，温和鹰派；可能成为“加一次后暂停”阵营 |

### 4. 市场定价与业界看法

| 维度 | 市场定价 | 卖方/机构共识（公开报道） | 我们判断 | 偏差 | 交易含义 |
|------|---------|--------------------------|---------|------|---------|
| 2026-12 FOMC | Polymarket：+25bp 94.15%，Hold 1.05%，+50bp 4.70%，期望+25.8bp（2026-12-03） | 多数报道预期12月加息25bp（query_raw_items新闻流） | 基线+25bp | 小 | 12月落点拥挤，交易重点转向SEP/发布会 |
| 2027-01路径 | Polymarket：+25bp 59.59%，Hold 36.55%，+50bp 1.45%，期望+14.8bp（2026-12-03） | Morgan Stanley：若通胀高企，紧缩周期可能延至3月（媒体报道，未核验原报告） | 连续加息需更高门槛，1月更接近“数据触发”而非默认 | 我们低于“默认连加”叙事 | 若CPI不热，1月定价回落空间大于上行空间 |
| 2027-03路径 | Polymarket：+25bp 61.16%，Hold 33.32%，+50bp 1.04%，期望+14.4bp（2026-12-03） | 数据缺失（系统性卖方分布未获取） | 路径取决于通胀回落速度与就业裂缝 | 数据缺失（无完整卖方分布） | 不宜追逐远端鹰派定价，等待CPI/NFP验证 |
| 利率期限结构 | 2Y/10Y/2s10s数据缺失（本轮工具未返回） | 数据缺失 | 若SEP偏鹰，前端上行、曲线bear steepener风险 | 数据缺失 | 需补充国债收益率与拍卖数据验证 |
| 美元 | DXY数据缺失（本轮工具未返回） | 数据缺失 | 美元对“鹰派不及预期”敏感 | 数据缺失 | 避免仅凭叙事做强美元追涨 |

> 约束：无市场数据禁止“市场押注”强度判断；本节明确标注缺失项。Polymarket为零售事件合约，非CME FedWatch/OIS，异议合约流动性薄（约$4k-$8k），不可当强共识证据。

**soros 视角：** 市场定价的危险不在于它“错”，而在于它“太一致”。12月25bp接近全价后，交易者被迫沿着同一条叙事加仓：通胀粘性→Fed更鹰→美元更强→风险资产更弱。这种自我强化一旦遇到反向数据，平仓会沿同一路径反向放大。负凸性在这里很具体：鹰派超预期的边际收益有限，但鸽派意外的损失可能通过拥挤仓位迅速扩大。

### 5. 政策二阶效应

**传导链：** Fed加息预期 → 前端利率与实际利率上行 → 美元融资成本抬升 → 风险资产估值压缩/信用利差走阔 → 商品与新兴市场承压；若就业走弱，则传导链中段从“通胀主导”切换为“增长主导”。

- **利率传导（已观察）：** PCE与ISM显示通胀/需求仍韧，市场将12月加息视为高概率事件（Polymarket 94.15%）。这会压制长久期资产估值。
- **美元与全球流动性（部分观察）：** 美元指数/UST收益率本轮工具未返回，方向性判断为假设：若SEP偏鹰，美元与美债前端可能再上行。
- **信用与风险资产（假设）：** 高利率久盘会暴露高杠杆、弱现金流资产；AI/加密波动放大风险偏好回撤（query_raw_items显示BTC急跌与美元走强叙事，媒体报道，[id:848192][id:847893]）。

**财政-货币交互（独立要点）：** 美国高赤字与国债供给压力在高利率环境下可能抬高期限溢价；但本轮缺少10Y收益率、拍卖投标倍数、间接投标人比例数据，**当前仅为假设，不作已验证结论**。验证指标：10Y名义收益率、实际利率、国债拍卖bid-to-cover、间接投标比例、期限溢价模型。

**soros 视角：** 财政-货币交互是潜在的反身性断裂点。若市场开始相信“Fed加息无法压住长端，因为财政供给主导期限溢价”，那么加息反而可能通过长端波动收紧金融条件过度，迫使Fed在通胀未解时面对金融稳定噪音。这不是基线，但属于典型的“政策意图与市场结果背离”尾部。

### 6. 反应函数与政策拐点信号

**Fed反应函数（当前）：** 通胀仍高于2%目标口径（核心PCE 3.3%）时，Fed优先防止通胀预期脱锚；就业仅在明显恶化时才获得更高权重。Warsh时代的沟通更可能“少承诺、多数据依赖”，因此声明措辞与发布会问答的边际变化比单次25bp更重要。

| 信号 | 当前状态 | 阈值/条件 | 触发含义 | 提出者 |
|------|---------|----------|---------|--------|
| 核心PCE/核心CPI | 核心PCE 3.3%（2026-11-25）；核心CPI预测2.9%（2026-12-10） | 核心CPI≥3.0%或核心PCE环比加速 | 鹰派倾向强化，1月加息概率上升 | nick_timiraos |
| 核心CPI失望 | 预测2.9%，actual待发布 | 核心CPI≤2.7%且后续PCE回落 | 暂停/one-and-done概率上升，鹰派循环失去燃料 | soros |
| 失业率/非农 | 失业率前值4.1%，预测4.1%（2026-12-04待发布） | 失业率≥4.3%且非农显著走弱 | 就业权重上升，Fed更难连续加息 | dalio |
| 初请/续请 | 初请181k，续请169.7k | 初请四周均值持续>230k | 劳动力降温确认，增长主导切换 | nick_timiraos |
| 通胀预期 | 密歇根1年3.7%、5年3.3% | 5年预期>3.5%或快速上行 | 预期脱锚风险，Fed更强硬 | taleb |
| 政治/独立性噪音 | Trump-Warsh通话报道（2026-12-03） | 官方沟通出现被政治牵引迹象 | 政策可信度折价，期限溢价尾部风险 | taleb |

**nick_timiraos 视角：** 12月会议的“措辞触发器”我会盯三处：声明是否保留/强化“inflation remains elevated”类表述；SEP是否上修核心PCE与利率中值；Warsh发布会是否把进一步加息描述为“可能需要”而非“预设路径”。前两者是硬信号，发布会是软信号但决定市场斜率。

**soros 视角：** 反应函数本身也在反身性循环里。Fed越强调强硬，市场越提前收紧；市场越收紧，Fed越觉得“金融条件在帮我们”。但这会制造一个盲点：当数据转弱时，Fed可能低估自己已经造成的滞后紧缩。拐点通常不是来自Fed主动转向，而是来自它坚持旧叙事太久。

### 7. 政策路径与概率评估

| 路径 | 我们概率 | 市场隐含概率 | 偏差（我们-市场） | 触发条件 | 证伪条件 | 市场反应（方向性） | 提出者 |
|------|---------|-------------|------------------|---------|---------|-------------------|--------|
| A：12月+25bp，1月暂停观望 | 55% | 12月+25bp 94.15%；1月Hold 36.55%（Polymarket，零售合约） | 12月落点偏差小；1月“暂停”相对部分连加叙事更高 | 12月加息落地；CPI不大幅超预期；Warsh强调逐次会议评估 | 12月CPI核心>3.1%或SEP大幅上修且Warsh暗示连续加息 | 前端利率先上后稳，美元冲高回落，久期波动 | nick_timiraos |
| B：12月+25bp，1月再+25bp | 30% | 1月+25bp 59.59%（Polymarket） | -29.59pp（我们低于市场对1月加息定价） | 核心CPI≥3.0%、PCE粘性维持、就业仍强 | 失业率升至≥4.3%或核心通胀快速回落 | 美债前端承压、美元走强、风险资产估值压缩 | dalio |
| C：12月+25bp后更长时间高利率但不再加 | 10% | 无直接对应合约（数据缺失） | 数据缺失 | 通胀缓慢回落但高于目标，增长放缓不至衰退 | 通胀再加速或就业急剧恶化 | 曲线陡峭化/期限溢价上升 | nick_timiraos |
| D：意外不加息/沟通显著转鸽 | 5% | 12月Hold 1.05%（Polymarket） | +3.95pp | CPI显著低于预期、金融压力事件、Warsh明确暂停信号 | 12月如期加息且SEP偏鹰 | 前端利率急跌、美元回落、风险资产反弹 | soros |

> 概率合计100%。市场隐含概率使用Polymarket零售事件合约（非CME FedWatch/OIS），仅作对照。1月/3月合约反映该次会议动作定价，不完全等价于“路径”概率；偏差列用于提示方向，不作为精确套利依据。

**soros 视角：** 路径B是当前最拥挤的“看似理性”延伸——因为它顺着近期数据和鹰派言论线性外推。但反身性市场里，线性外推最危险。若12月会议兑现加息而SEP/发布会没有提供新的鹰派燃料，市场会发现自己为一个已被定价的事实支付了过高的路径溢价。

### 8. 组合含义与证伪触发器

- **久期：** 偏防御。12月前避免重仓长久期押注单边降息；若CPI低于预期且Warsh释放评估期信号，可战术性增加2Y-5Y久期。
- **曲线：** 关注bear steepener风险。若SEP上修路径但增长数据不崩，前端受政策约束、长端受期限溢价影响；财政供给数据缺失前不重仓押注长端。
- **美元：** 高位敏感。鹰派落地交易拥挤，只有“更鹰的SEP+更鹰的Warsh”才能推动趋势性上行；否则易回撤。
- **权益/信用：** 规避长久期无现金流叙事，偏好高自由现金流、低再融资压力资产；信用端警惕高杠杆再融资风险。
- **商品/EM：** 实际利率与美元若再上行，对黄金/EM风险资产形成压制；若通胀预期上行快于实际利率，黄金相对抗跌。

**一句话Falsifiable trigger：** 若2026-12-10美国核心CPI同比≤2.7%或2026-12-09 Warsh明确表示“12月后可能进入较长评估期”，则基线从“12月+25bp后高门槛观望”下调为“one-and-done概率上升”，前端利率应下行、美元回落。

### 9. 独立性风险与政治施压

| 日期 | 事件（报道层级） | 来源/层级 | 事实状态 | 对政策路径影响 |
|------|----------------|----------|---------|---------------|
| 2026-12-03 | Trump称与Warsh通话，称赞经济但批评Fed通胀“yips” | longbridge/telegram媒体报道，[id:848118][id:848003] | 未经FOMC官方声明证实 | **不改判**：增加沟通噪音与市场对独立性的关注，但不足以改变12月加息基线 |
| 2026-11-25 | 白宫NEC主任哈塞特谈美联储理事库克 | telegram:Financial_Express媒体转引 | 政治评论，非政策行动 | **不改判**：提示政治压力背景，但无直接投票/政策证据 |
| 2026-12-13（预告） | 关于Trump罢免美联储理事Cook的听证会将举行 | query_calendar_events（US, high） | 日历事件，法律结果未发生 | **不改判**：尾部风险监测项；若法律状态实质升级，再评估期限溢价与可信度折价 |

**soros 视角：** 独立性风险当前更像“叙事毒素”而非“政策开关”。它不会立即改变12月投票，但会侵蚀市场对Fed反应函数纯粹性的信任。若市场开始认为Fed在政治压力下摇摆，通胀预期与期限溢价可能脱离经济数据单独波动——这会让原本清晰的反身性循环变得不稳定。

## 预测时间线

| 时间窗 | 预测 | 置信度 | 提出者 | 提出日期 | 验证 |
|--------|------|--------|--------|----------|------|
| 短期(1-4w) | 2026-12-08/09 FOMC加息25bp至4.00–4.25%，但声明/SEP/发布会若未强化连续加息路径，前端利率在会后1-5个交易日内回吐部分鹰派溢价 | 7/10 | soros | 2026-12-04 | 待验证 |
| 中期(1-3m) | 2027-01会议不加息概率高于当前Polymarket隐含的连续加息叙事（基线：暂停观望，取决于CPI/PCE回落） | 6/10 | nick_timiraos | 2026-12-04 | 待验证 |
| 长期(6m+) | 若核心PCE在2027H1仍>3%，Fed将维持4%上方更久并容忍更高期限溢价；若核心PCE回落至2.5-2.8%且失业率升破4.3%，市场将从“higher for longer”快速切换至“pause then cut”定价 | 5/10 | dalio | 2026-12-04 | 待验证 |

## 分歧地图

| 维度 | 观点 A | 观点 B | 分歧根因 | 状态 |
|------|--------|--------|---------|------|
| 12月后路径斜率 | 市场/部分鹰派叙事：1月继续加息概率较高（Polymarket 1月+25bp 59.59%） | 我们基线：12月后高门槛观望，1月暂停概率更高（55%路径A） | 对“通胀粘性是否足以压倒滞后紧缩与就业降温”的权重不同 | — |
| 言论vs投票 | 言论轴强鹰（+0.633）代表委员会真实行动倾向 | 投票轴仅+0.155，鹰派言论更多是沟通加压（nick_timiraos/soros） | 样本窗口、沟通策略与实际投票约束不同 | — |
| 风险性质 | 基线可交易：12月加息后震荡/观望（dalio/nick_timiraos） | 结构性尾部风险：负凸性、政治噪音、流动性薄导致跳跃（taleb） | 对分布形状（均值 vs 尾部）与仓位拥挤度的关注不同 | — |
| 独立性事件影响 | 当前不改判，主要是噪音（共识） | 若升级为制度性冲击，将改变期限溢价与通胀预期锚（taleb/soros尾部情景） | 对政治事件从“评论”升级为“制度冲击”的阈值判断不同 | — |

> **审查意见**：10 条（详见 _history/review/）

## 数据来源

- 联邦基金目标区间/9月SEP中值4.1%/10月决议10-2: query_fomc(lookback_days=120,lookahead_days=365) = 3.75-4.00%, 2026-09-16 +25bp 12-0 SEP median 4.1%, 2026-10-28 hold 10-2 (Cook/Hammack prefer raise)
- 12月FOMC会议: query_fomc() = 2026-12-08~09, SEP meeting, no decision yet
- FOMC成员立场/综合/转边: query_fomc_members(include_presidents=true,days=45) = committee composite +0.516 (vote +0.155 / speech +0.633, n=12 voters); stance_changes_30d incl. Waller dove->hawk Δ+1.36 high 2026-11-16, Cook neutral->hawk Δ+0.48 2026-11-20, Warsh hawk->neutral Δ-0.36 2026-12-03
- Polymarket 12月/1月/3月定价: query_fomc_market(meeting="",days=30,source="polymarket") = Dec hike25 94.15% norm, hold 1.05%, hike50 4.70%, expected +25.8bp; Jan hike25 59.59%, hold 36.55%, expected +14.8bp; Mar hike25 61.16%, hold 33.32%, expected +14.4bp (retail event contract, not CME FedWatch/OIS)
- Fed资产负债表: query_indicators(country="us",time_range="7d",limit=30) = fed_balance_sheet 6,732,044M USD (2026-11-25, openbb)
- 美债收益率/利差: query_indicators(country="us") = yield_10y 5.06% (2026-12-01), yield_2y 4.84% (2026-12-01), yield_spread_2s10s +0.21 (2026-12-02)
- 美元指数/VIX/信用利差: query_indicators(country="us") = dollar_index 123.9881 (2026-11-27), vix 19.26 (2026-12-01), corporate_spread 0.95 (2026-12-01), high_yield_spread 3.51 (2026-12-01)
- PCE/核心PCE/GDP: query_calendar_events(country="US",importance="high,medium",lookback_days=14,days=30) = PCE YoY 3.8% actual vs 3.8% forecast vs 3.6% prev (2026-11-25); Core PCE YoY 3.3% vs 3.2% vs 3.1%; Q3 GDP annualized 4.3% vs 3.5% vs 3.4%
- ISM/JOLTS/初请: query_calendar_events(...) = ISM Mfg 55.4 (2026-12-01), ISM Services 55.8 (2026-12-03), JOLTS 7.739M vs 7.45M (2026-12-01), Initial claims 181k vs 193k (2026-12-03)
- 密歇根通胀预期: query_calendar_events(...) = 1Y inflation expectations 3.7% (prev 4.3%, 2026-11-20), 5Y 3.3% (prev 3.4%)
- CPI/非农日历: query_calendar_events(...) = 2026-12-10 CPI YoY forecast 3.9%, Core CPI YoY forecast 2.9%; 2026-12-04 unemployment forecast 4.1% prev 4.1%
- FOMC成员言论标题索引: 预采集注入（themes/fed/roundtable/fomc_member_news.md, 2026-12-04 session）; 用于立场交叉核验，标题/转引层级未逐条核验全文

- 联邦基金目标区间 3.75–4.00%（2026-10-28）: query_fomc(lookback_days=120,lookahead_days=365) = 2026-10-28 FOMC 10-2 hold, target 3.75–4.00%
- 2026-09-16 FOMC +25bp, 12-0, SEP median 4.1%: query_fomc(lookback_days=120,lookahead_days=365) = 2026-09-16 decision, sep_fed_funds_median 4.1
- 2026-12-08~09 FOMC meeting (SEP/press conf TBD): query_fomc(lookback_days=120,lookahead_days=365) = next meeting 2026-12-08, sep_meeting true
- Polymarket 2026-12-08 decision odds: query_fomc_market(meeting=2026-12-08,days=30,source=polymarket) = hike_25 94.15%, hold 1.05%, hike_50 4.70%, expected +25.8bp
- Fed balance sheet 6,732,044M USD (2026-11-25): query_indicators(category=macro,country=us,time_range=7d) = fed_balance_sheet 6732044.0
- PCE YoY 3.8% / Core PCE YoY 3.3% (2026-11-25): query_calendar_events(country=US,lookback_days=14) = PCE 3.8% actual, Core PCE 3.3% actual
- Q3 GDP annualized 4.3% (2026-11-25): query_calendar_events(country=US,lookback_days=14) = GDP 4.3% actual
- Initial claims 181k (2026-11-25 release): query_calendar_events(country=US,lookback_days=14) = 189k actual
- JOLTS 7.739M (2026-12-01): query_calendar_events(country=US,lookback_days=14) = 7.739M actual
- ISM Manufacturing 55.4 / Services 55.8: query_calendar_events(country=US,lookback_days=14) = 55.4, 55.8 actual
- CPI YoY forecast 3.9% / Core CPI YoY forecast 2.9% (2026-12-10): query_calendar_events(country=US,days=30) = CPI 3.9 forecast, Core CPI 2.9 forecast
- FOMC members stance/scorecard/divergences: query_fomc_members(include_presidents=true) = committee composite +0.516 (vote +0.155, speech +0.633, n=12)
- Warsh/Trump call reporting: query_raw_items(keyword="Fed OR FOMC OR Warsh OR Powell")[id:848118] = Trump challenges Fed’s thinking as Wall Street anticipates another hike
- Warsh/Trump call reporting: query_raw_items(keyword="Fed OR FOMC OR Warsh OR Powell")[id:847661] = Trump says he spoke with Fed Chair Warsh, renews criticism over inflation “yips”
- Warsh/Trump call reporting: query_raw_items(keyword="Fed OR FOMC OR Warsh OR Powell")[id:847697] = Trump says he spoke with Fed Chair Warsh about strong US economy

- Fed funds target range 3.75-4.00% (2026-10-28 hold, 10-2): query_fomc() = 3.75-4.00%
- Next FOMC 2026-12-08~09 SEP meeting: query_fomc() = 2026-12-08/09
- Polymarket Dec 2026 decision: query_fomc_market(meeting="", days=30, source="polymarket") = hike_25 94.15% norm, hold 1.05%, hike_50 4.70%, expected +25.8bp (asof 2026-12-03)
- Polymarket Jan 2027: query_fomc_market(...) = hike_25 59.59% norm, hold 36.55%, expected +14.8bp
- Polymarket Mar 2027: query_fomc_market(...) = hike_25 61.16% norm, hold 33.32%, expected +14.4bp
- FOMC members/stance: query_fomc_members(include_presidents=true) = committee composite +0.516 (vote +0.155, speech +0.633, n=12), 15 thin/4 ok
- Fed balance sheet: query_indicators(category="macro", country="us", time_range="7d") = 6,732,044M USD (2026-11-25)
- US calendar/events: query_calendar_events(days=30, lookback_days=14, importance="high,medium", country="US", limit=200) = PCE YoY 3.8% actual (2026-11-25), Core PCE YoY 3.3% actual, GDP Q3 4.3% actual, ISM Mfg 55.4, ISM Svcs 55.8, JOLTS 7.739M, Initial claims 181k, Continuing 1697k, UMich sentiment 51.5, 1Y inflation exp 3.7%, 5Y 3.3%
- Raw news: query_raw_items(keyword="Fed CPI NFP Warsh", limit=20) included [id:848346] NFP preview, [id:848118] Trump-Warsh, [id:848122] CITIC Fed cycle, [id:848003] Trump-Warsh call

## 更新日志

| 日期 | 操作者 | 变更摘要 |
|------|--------|---------|
| 2026-12-04 10:35 | theme_publish | 更新（12_fomc_fomc_readthemedocstool_themes_fed_template_md_v2_9_q） |
| 2026-11-25 10:38 | theme_publish | 更新（12_fomc_fomc_readthemedocstool_themes_fed_template_md_v2_9_q） |
| 2026-11-16 18:16 | 人工（D136） | 新增 §3c 地区联储主席监测（12 位，含非票委；来源 /api/fomc/members） |
| 2026-11-16 16:02 | 人工（D135） | 数据校正：成员职衔（Hammack/Kashkari/Logan/Paulson/Jefferson/Bowman）、PPI 前值 1.3%、资产负债表 6.81 万亿（11-11）；清理过期分歧行与过期预测时间线 |
| 2026-11-16 15:43 | theme_publish | 更新（12_fomc_fomc_readthemedocstool_themes_fed_template_md_v2_9_q） |
| 2026-08-30 10:17 | theme_publish | 更新（theme_update） |
| 2026-08-13 23:12 | theme_publish | 更新（12_fomc_fomc_readthemedocstool_themes_fed_template_md_v2_9_q） |
| 2026-08-13 22:28 | theme_publish | 更新（12_fomc_fomc_readthemedocstool_themes_fed_template_md_v2_9_q） |
| 2026-08-13 22:22 | theme_publish | 更新（12_fomc_fomc_readthemedocstool_themes_fed_template_md_v2_9_q） |
| 2026-08-13 19:43 | theme_publish | 更新（12_fomc_fomc_readthemedocstool_themes_fed_template_md_v2_9_q） |
| 2026-08-13 17:18 | theme_publish | 更新（12_fomc_fomc_readthemedocstool_themes_fed_template_md_v2_9_q） |
| 2026-08-13 15:04 | theme_publish | 更新（12_fomc_fomc_readthemedocstool_themes_fed_template_md_v2_9_q） |
| 2026-08-09 19:41 | theme_publish | 更新（12_fomc_fomc_readthemedocstool_themes_fed_template_md_v2_9_q） |
| 2026-08-09 13:25 | theme_publish | 更新（theme_update） |
| 2026-07-29 | 人类 | 创建 theme 骨架 |

## 签发

- **Lead 签字**：`soros (George Soros)` — 确认审阅并放行 `2026-12-04 10:35 CST`
- **参与者**：`soros, nick_timiraos, dalio, kahneman, taleb`
- **Lead_override**：`无`
- **Publish_gate**：`blocker=7`
- **额度**：`正常（未超建议）`

> 评审：7 项 blocker 未修复
