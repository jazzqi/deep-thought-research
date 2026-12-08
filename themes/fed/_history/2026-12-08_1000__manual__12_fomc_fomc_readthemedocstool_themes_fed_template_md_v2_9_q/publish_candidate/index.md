---
name: 美联储
slug: fed
status: active
lead_agent: soros
created: 2026-07-29
updated: 2026-12-08T10:32:10+08:00
revision: 2026-12-08
sources:
  - path: 2026-12-08_1000__manual__12_fomc_fomc_readthemedocstool_themes_fed_template_md_v2_9_q/reference.md
    agent: theme_update
    summarized: false
actions:
  - type: monitoring
    priority: P1
    summary: 监控2026-12-10美国11月CPI/核心CPI（核心CPI同比预测2.9%，日历）及后续PCE发布，对12月FOMC加息后路径与SEP解读的影响
    target_flow: macro_regime
    target_flow_params: {}
    recurrence: weekly
    confidence: 0.82
  - type: follow_up
    priority: P1
    summary: 验证2026-12-08/09 FOMC决议：是否+25bp至4.00–4.25%、SEP中值/分布与Warsh发布会措辞是否触发2027年1月再加息预期重定价
    target_flow: macro_regime
    target_flow_params: {}
    verification_date: 2026-12-10
    confidence: 0.8
  - type: monitoring
    priority: P2
    summary: 跟踪FOMC立场转边与治理风险：Warsh近30天鹰转中性、Waller/Cook/Bowman/Jefferson转鹰；关注2026-12-13库克罢免相关听证会进展（法律状态待确认）
    target_flow: macro_regime
    target_flow_params: {}
    recurrence: weekly
    confidence: 0.7
---

# 美联储

## Big Picture

⚠️ 近 30 天立场变化/转边：克里斯托弗·沃勒 鸽→鹰（+1.36，high，2026-11-16）；莉萨·库克 中性→鹰（+0.48，medium，2026-11-20）；米歇尔·鲍曼 中性→鹰（+0.45，medium，2026-11-16）；菲利普·杰斐逊 中性→鹰（+0.28，medium，2026-11-16）；凯文·沃什 鹰→中性（-0.36，medium，2026-12-03，shift_to_neutral）。近 30 天无其他跨阈值转边记录（来源：query_fomc_members / D137 stance_changes_30d，2026-12-08）。
**当前政策位置：** 联邦基金目标区间 3.75–4.00%（2026-10-29 生效；2026-10-28 FOMC 维持不变，投票 10–2，Cook/Hammack 主张加息 25bp；来源：FOMC statement/query_fomc）。QT 进度/资产负债表缩表节奏：数据缺失（工具未返回 QT 月度上限/实际 runoff 明细）；仅知 Fed 资产负债表 6.74T（2026-12-02，openbb）。下次会议 2026-12-08/09（SEP 会议，有点阵图/经济预测/发布会；query_fomc）。
**核心判断：** 未来 1-3 个月最可能路径是 **12月加息 25bp（至 4.00–4.25%）后进入数据依赖暂停**（我们主导概率 70%）——理由：通胀仍黏（核心 PCE 3.3% y/y、CPI 环比 0.4% 高于预期），但就业边际降温（11月非农 -6k、ADP +76k）限制连续激进加息；委员会综合偏鹰但分歧与“言行不一”抬高沟通波动。
**与市场定价的偏差：** 市场（Polymarket 事件合约，零售定价，非 CME FedWatch/OIS；asof 2026-12-07）定价 12月加息 25bp 97.3%（norm）、维持 1.65%、加息 50bp+ 0.75%、降息合计 0.30%，隐含 +24.6bp。我们判断 12月加息 25bp 70%、维持 20%、加息 50bp 8%、降息 2%（隐含约 +21bp）→ **我们比市场略少 3-4bp 的加息确定性，主要差异在“12月后是否继续加息/暂停时长”而非 12月方向**。
**一句话组合含义：** 偏防御的现金流折现纪律：前端/中短久期（2Y-5Y）优于长久期；警惕 bear steepener（期限溢价+财政供给）；美元偏强但拥挤不追；权益侧回避无自由现金流的长久期成长，偏好高现金回报/定价权资产。
委员会综合 +0.527（投票 +0.155 / 言论 +0.645，n=12 位票委；D138 近期 180d/τ45 口径，query_fomc_members 2026-12-08）。市场定价显示低异议（0 人异议 66.8% norm），但成员言论分散度高，需防“鹰派共识表象下的路径分歧”。
**nick_timiraos 视角：** 这次会议的“动作”已被市场提前写完（+25bp 几乎 price-in），真正决定资产价格的是**沟通三件套**：声明措辞是否保留进一步紧缩选项、SEP 点阵图中位数是否上移、以及沃什主席发布会如何界定“暂停”的条件。Fed 进入 data-dependent 阶段后，官员讲话的边际影响大于投票本身；当前 speech_score（+0.645）远高于 vote_score（+0.155），说明“嘴鹰、手谨慎”的沟通分层正在形成——这会放大 SEP/发布会的预期修正波动。12/10 CPI 在决议后发布，形成“先沟通、后验证”的窗口：若 CPI 证伪“通胀再加速”叙事，市场会迅速把本次加息解读为 one-and-done。
**soros 视角：** 当前是典型的“鹰派可信度”正反馈循环晚期：市场把 12月加息当作已结算事实（Polymarket 97.3%，expected +24.6bp），这种确定性本身压低了风险溢价、维持了偏紧金融条件（10Y 5.08%、HY OAS 3.48%、DXY 123.99），从而让 Fed 更容易“顺着市场”交付加息；但循环的燃料正在变质——就业负增长（NFP -6k）与通胀粘性（核心 PCE 3.3%）并存，且决议先于 12/10 CPI 发布。共识越拥挤，错误定价越脆弱：一旦 CPI/SEP 沟通打破“必须继续加息”的叙事，前端利率与美元的回摆会比上涨更快（负凸性）。

## 共识

- **（政策基准）** 我们确认当前政策利率为 3.75–4.00%（2026-10-29 生效），10月会议 10–2 维持、两位票委（Cook、Hammack）主张加息 25bp；12/8-9 为 SEP 会议，是路径重定价窗口（来源：FOMC statement/query_fomc）。
- **（12月动作）** 我们认为 12月加息 25bp 是基准情形（市场已高度定价），真正变量是 SEP 点阵图中位数、核心 PCE 预测上修幅度与发布会对“再加一次/暂停”的边界（来源：Polymarket + SEP 日历）。
- **（通胀 vs 增长）** 我们看到通胀粘性仍高于 2% 目标口径（核心 PCE 3.3% y/y），同时就业边际走弱（NFP -6k）——这不是“漂亮的去杠杆”，而是滞胀约束下的艰难平衡（来源：calendar PCE/NFP）。
- **（财政-货币交互）** 我们判断财政供给与高利率的 Fiscal Dominance 风险在抬升期限溢价；10Y 5.08%/2s10s +0.22% 反映“高名义增长+供给+通胀溢价”而非单纯增长乐观（来源：openbb yields）。
- **（反身性脆弱点）** 我们认为“加息确定性”本身已成为风险资产与利率定价的支点：决议在 12/10 CPI 之前、且市场对路径缺乏流动性充足的对冲工具，任何数据/措辞偏离都可能触发非线性重定价（来源：query_fomc_market、query_calendar_events）。
- **（少数派/待验证）** 少数派观点：若 12月 SEP 明确暗示“one-and-done”且后续就业继续恶化，市场可能快速把 2027 加息预期打回，长端利率下行；该路径目前证据不足，需 SEP 与后续 CPI/PCE 验证。

## 各维度分析

### 叙事/情绪面

**nick_timiraos 视角：** 这次会议的“动作”已被市场提前写完（+25bp 几乎 price-in），真正决定资产价格的是**沟通三件套**：声明措辞是否保留进一步紧缩选项、SEP 点阵图中位数是否上移、以及沃什主席发布会如何界定“暂停”的条件。Fed 进入 data-dependent 阶段后，官员讲话的边际影响大于投票本身；当前 speech_score（+0.645）远高于 vote_score（+0.155），说明“嘴鹰、手谨慎”的沟通分层正在形成——这会放大 SEP/发布会的预期修正波动。12/10 CPI 在决议后发布，形成“先沟通、后验证”的窗口：若 CPI 证伪“通胀再加速”叙事，市场会迅速把本次加息解读为 one-and-done。

### 基本面

**dalio 视角（传导链）：** 通胀粘性 → Fed 维持高名义利率/再加息 → 实际利率与贴现率上行 → 长久期资产估值压缩；同时财政赤字与再融资需求推高长端供给 → 期限溢价上行 → 美元偏强、全球美元流动性偏紧 → 新兴市场与高杠杆部门承压。若就业快速走弱，链条反转为“增长下行→风险溢价扩大→信用利差走阔”，但通胀未回落会限制 Fed 快速转向。

### 宏观背景

**当前政策位置：** 联邦基金目标区间 3.75–4.00%（2026-10-29 生效；2026-10-28 FOMC 维持不变，投票 10–2，Cook/Hammack 主张加息 25bp；来源：FOMC statement/query_fomc）。QT 进度/资产负债表缩表节奏：数据缺失（工具未返回 QT 月度上限/实际 runoff 明细）；仅知 Fed 资产负债表 6.74T（2026-12-02，openbb）。下次会议 2026-12-08/09（SEP 会议，有点阵图/经济预测/发布会；query_fomc）。

### 1. 政策基准与会议时间表

**当前政策基准：** 联邦基金目标区间 3.75–4.00%（数据日期：2026-10-28 决议，2026-10-29 生效；来源：FOMC statement/query_fomc）。上次 FOMC 决议：2026-10-28 维持不变；投票 10–2（反对：Lisa D. Cook、Beth M. Hammack，理由 prefer to raise）。上上次：2026-09-16 加息 25bp 至 3.75–4.00%，投票 12–0，SEP 中值 4.1%（2026-09 SEP）。QT 进度：数据缺失（工具未返回当前月度缩表上限、MBS/UST runoff 实际值）；仅观察到 Fed 资产负债表 6,737,773（百万美元，2026-12-02，openbb）。下次 FOMC 会议：2026-12-08/09（SEP 会议，决议/声明/点阵图待发布）。

**硬性说明：** 政策利率已由官方声明核验；QT 细项缺失不以定性替代。主席身份/机构事实：Kevin Warsh 为主席（FOMC_MEMBERS.md / query_fomc_members），Jerome H. Powell 为理事（同源）；本报告不对未核实人事传闻做结论。

**未来 12 个月美联储会议/沟通时间表（提前准备）：**

| 日期 | 事件类型 | 内容 | 重要性 | 预期要点 / 关注点 |
|------|---------|------|--------|-------------------|
| 2026-12-08/09 | FOMC 决议 + 发布会 + SEP | 利率决议、点阵图、经济预测、主席发布会 | **⭐⭐⭐** | 是否 +25bp；2026/2027 点阵图中位数；核心 PCE 预测是否上修；“再加一次”vs“暂停评估”措辞 |
| 2026-12-10 13:30 UTC | 美国 CPI（11月，日历条目） | 11月核心 CPI 同比（预测 2.9%）等 | **⭐⭐⭐** | 通胀是否回落到可容忍路径；服务/住房分项（分项数据缺失需发布后补） |
| 2026-12-10 16:00 UTC | Fed 静默期结束/官员讲话 | Goolsbee、Waller 等讲话（按日历） | **⭐⭐** | 对 SEP 的事后解读；是否强化“higher for longer” |
| 2026-12-16 13:30 UTC | 零售销售（11月） | 零售销售环比（预测缺失） | **⭐⭐** | 消费韧性是否支撑再加息 |
| 2026-12-17 13:30 UTC | 初请失业金 | 周度就业边际 | **⭐⭐** | 劳动力降温是否延续 |
| 2027-01-26/27 | FOMC 会议 | 利率决议（无 SEP） | **⭐⭐⭐** | 12月后是否暂停；数据依赖如何表述 |
| 2027-03-16/17 | FOMC 会议 | 利率决议（通常含 SEP，需核验） | **⭐⭐⭐** | 2027 路径中枢是否下移/上移（SEP 属性待官方日历确认） |
| 2027-04-27/28 | FOMC 会议 | 利率决议 | **⭐⭐** | 通胀回落/就业走弱的政策反应 |
| 2027-06-08/09 | FOMC 会议 | 利率决议 | **⭐⭐** | 中期通胀预期与财政供给压力 |
| 2027-07-27/28 | FOMC 会议 | 利率决议 | **⭐⭐** | 关注通胀是否回到 PCE 2% 路径 |
| 2027-09-14/15 | FOMC 会议 | 利率决议 | **⭐⭐** | 年内政策框架复盘（SEP 属性待核验） |
| 2027-10-26/27 | FOMC 会议 | 利率决议 | **⭐⭐** | 大选/财政变量前的风险管理（若适用） |
| 2027-11-16/17 | FOMC 会议 | 利率决议（有发布会标记） | **⭐⭐** | 年末流动性与政策沟通 |

> 说明：会议日期来自 query_fomc（federalreserve.gov 日历）；经济事件来自 query_calendar_events（US, high/medium, 180d）。未列出 Jackson Hole 具体日期：数据缺失（工具未返回），需后续核验。

**nick_timiraos 视角：** 12/8-9 是“沟通会议”而非“数据会议”：SEP+发布会会先给出路径框架，12/10 CPI 再决定市场是否相信这个框架。若声明保留进一步紧缩选项但发布会口头降温，属于典型的“鹰派文件、鸽派口吻”分层沟通；反之则是路径再定价风险。

**soros 视角：** 时间顺序本身制造了反身性缺口：市场先在 12/8-9 把“加息+路径”交易完毕，12/10 CPI 才提供关键验证。若 CPI 低于预期，市场会把已发生的加息重新叙事为“政策滞后/过紧”；若 CPI 高于预期，则会强化“Fed 被迫追赶通胀”的叙事。两种情况下，价格都可能过度反应，因为仓位已在决议前单边堆积。

### 2. 关键经济指标监测表

| 指标 | 国家 | 数据日 | 前值 | 市场预测 | 实际 | 对 Fed 权重 | 关注分项 |
|------|------|--------|------|----------|------|------------|---------|
| CPI 同比 | 🇺🇸 美国 | 2026-10（发布 2026-11-10） | 3.7%（2026-09，指标库，⚠️ 98天前） | 数据缺失（工具未返回） | 数据缺失（calendar 该行 actual 为空） | 高 | 住房/核心服务/能源；CPI≠PCE 2%目标口径 |
| CPI 环比 | 🇺🇸 美国 | 2026-10（2026-11-10） | 0.6% | 0.3% | 0.4% | 高 | 广谱再通胀风险；是否连续>0.3% |
| 核心 CPI 同比 | 🇺🇸 美国 | 2026-10（2026-11-10） | 2.6%（前值行） | 数据缺失（工具未返回） | 数据缺失（calendar 该行 actual 为空） | 高 | 核心服务/住房 |
| 核心 CPI 环比 | 🇺🇸 美国 | 2026-10（2026-11-10） | 0.3% | 0.2% | 0.3% | 高 | 超级核心/工资传导（分项缺失） |
| PPI 同比 | 🇺🇸 美国 | 2026-10（2026-11-13） | 6.3% | 6.6% | 6.5% | 中高 | 向 CPI/PCE 传导；商品/服务分项缺失 |
| PPI 环比 | 🇺🇸 美国 | 2026-10 | 数据缺失（工具未返回） | 数据缺失（工具未返回） | 数据缺失（工具未返回） | 中高 | 生产端通胀先行 |
| 核心 PPI（同比/环比） | 🇺🇸 美国 | 2026-10 | 数据缺失（工具未返回） | 数据缺失（工具未返回） | 数据缺失（工具未返回） | 中高 | 剔除食品能源/贸易服务 |
| PCE 同比 | 🇺🇸 美国 | 2025-10（发布 2026-11-25） | 3.6% | 3.8% | 3.8% | 最高（Fed 目标口径） | 与 2% 目标差距仍大 |
| 核心 PCE 同比 | 🇺🇸 美国 | 2025-10（发布 2026-11-25） | 3.1% | 3.2% | 3.3% | 最高（Fed 目标口径） | 服务通胀/住房服务 |
| 核心 PCE 环比 | 🇺🇸 美国 | 2025-10（发布 2026-11-25） | 0.3% | 0.3% | 0.3% | 最高 | 连续≥0.3% = 加息压力 |
| 非农就业变动 | 🇺🇸 美国 | 2026-11（2026-12-04） | +165k | +90k | -6k | 高 | 扩散度/政府vs私营（分项缺失） |
| 失业率 | 🇺🇸 美国 | 2026-11（2026-12-04） | 4.1% | 4.1% | 4.0% | 高 | 参与率/不充分就业（缺失） |
| 平均时薪 同比 | 🇺🇸 美国 | 2026-11（2026-12-04） | 3.1% | 3.0% | 3.0% | 高 | 工资-服务通胀传导 |
| 平均时薪 环比 | 🇺🇸 美国 | 2026-11（2026-12-04） | 0.4% | 0.3% | 0.2% | 高 | 边际降温但仍需观察 |
| JOLTS 职位空缺 | 🇺🇸 美国 | 2026-10（2026-12-01） | 7.523m | 7.45m | 7.739m | 中高 | 空缺/失业比（比值缺失） |
| 初请失业金 | 🇺🇸 美国 | 截至 2026-11-28（2026-12-03） | 189k | 195k | 181k | 中高 | 四周均值缺失 |
| 续请失业金 | 🇺🇸 美国 | 2026-11-21 周（2026-11-25） | 1,718k（前值口径见日历） | 1,710k | 1,697k | 中高 | 是否持续上行 |
| 零售销售 环比 | 🇺🇸 美国 | 2026-10（2026-11-17） | 0.8% | 0.1% | 0.2% | 中 | 控制组缺失（工具未返回） |
| ISM 制造业 PMI | 🇺🇸 美国 | 2026-11（2026-12-01） | 55.5 | 55.0 | 55.4 | 中 | 价格支付/新订单分项缺失 |
| ISM 非制造业 PMI | 🇺🇸 美国 | 2026-11（2026-12-03） | 54.5 | 54.6 | 55.8 | 中 | 服务通胀粘性线索 |
| 密歇根消费者信心（初值） | 🇺🇸 美国 | 2026-12 初值（2026-12-04） | 51.5 | 53.0 | 55.7 | 中 | 通胀预期联动 |
| 密歇根 1年通胀预期 | 🇺🇸 美国 | 2026-12 初值（2026-12-04） | 3.7% | 数据缺失（工具未返回） | 3.5% | 中 | 预期脱锚风险 |
| 密歇根 5年通胀预期 | 🇺🇸 美国 | 2026-12 | 数据缺失（工具未返回） | 数据缺失（工具未返回） | 数据缺失（工具未返回） | 中 | 长期锚定关键 |

> 口径说明：PCE 为 Fed 2% 通胀目标口径；CPI 仅作高频参考，不等同目标。部分同比/分项在 calendar 返回中缺 actual/forecast，已按规则保留行并标“数据缺失（工具未返回）”。

**nick_timiraos 视角：** 对 Fed 反应函数而言，当前最“有决定权”的不是单个 headline，而是三组阈值：①核心 PCE 环比是否连续 ≥0.3%（通胀粘性未破）；②失业率是否从 4.0% 快速抬升至 4.3%+（就业裂缝扩大）；③通胀预期（密歇根 1y）是否重新上行。12/10 CPI 将在 SEP 发布后 1 天到来，形成“先决议、后验证”的信息缺口：若核心 CPI 同比显著偏离 2.9% 预测，市场会把已定价的 25bp 重新解读为“政策误判/被迫追赶”。这也是为什么发布会措辞必须为后续数据留出“选项空间”。

**soros 视角：** 数据组合正在制造“叙事分叉点”。通胀侧（核心 PCE 3.3%、CPI 环比 0.4%）支持鹰派叙事；就业侧（NFP -6k、时薪环比 0.2%）支持过紧叙事。市场目前选择性放大前者、折价后者，这正是反身性循环的典型特征：先有立场，再筛选数据。若 12/10 核心 CPI 同比低于 2.9% 预测或细项显示服务降温，叙事会从“通胀未驯服”切换到“Fed 加息踩刹车过猛”；反之若高于预期，则会触发“更高更久/甚至 50bp 风险”的二次强化。关键不是数据本身，而是数据是否迫使共识改写。

### 3. FOMC 成员立场矩阵

| 成员 | 职位/票委 | 鹰/鸽倾向 | 近期言论（日期+来源层级） | 对下次决议立场 | 投票预测 | 置信度 |
|------|----------|----------|--------------------------|---------------|---------|--------|
| Kevin Warsh（凯文·沃什） | 主席 / Board of Governors（常任票委） | 鹰（+0.48/1.00，⚠️shift_to_neutral） | 2026-12-07 longbridge（新闻转引，未官方确认全文）：称本周FOMC可能是年末行情“发令枪”；2026-12-03 立场由鹰转中性（D137） | 倾向加息25bp，但沟通上可能强调数据依赖 | 支持 +25bp | 中（样本 n=9，言论轴+0.35） |
| Jerome H. Powell（杰罗姆·鲍威尔） | 理事 / Board of Governors（常任票委） | 数据缺失（无 stance 快照） | 2026-11-18 telegram:Financial_Express（新闻转引，未官方确认） | 数据依赖 | 倾向跟随主席/多数 | 低（n=4/样本少） |
| Philip N. Jefferson（菲利普·杰斐逊） | 副主席 / Board of Governors（常任票委） | 鹰（+0.49/0.40，⚠️shift_to_hawk） | 2026-11-19 telegram:Financial_Express（转引）；2026-11-19 longbridge：AI投资热潮推升通胀、未来生产率或缓解（转引） | 倾向加息/偏紧 | 支持 +25bp | 中低（样本少） |
| Michelle W. Bowman（米歇尔·鲍曼） | 负责监管事务的副主席 / Board of Governors（常任票委） | 鹰（+0.47/0.21，⚠️shift_to_hawk） | 2026-12-01 telegram:Financial_Express（转引）：预计年底前敲定巴塞尔资本规则 | 偏紧（监管/通胀双重鹰） | 支持 +25bp | 中低（n=8/样本少） |
| Christopher J. Waller（克里斯托弗·沃勒） | 理事 / Board of Governors（常任票委） | 鹰（+0.67/0.79，⚠️flip_dove_to_hawk） | 2026-11-19 longbridge（转引）：主张 50bp；称通胀走向错误；2026-12-07 longbridge：加息但下一步不明 | 强烈加息倾向（甚至偏50bp风险） | 支持 +25bp（尾部+50bp） | 中高（n=13） |
| Lisa D. Cook（莉萨·库克） | 理事 / Board of Governors（常任票委） | 鹰（+0.67/0.28，⚠️shift_to_hawk） | 2026-11-25 telegram:Financial_Express（转引，非政策讲话） | 10月已主张加息，12月可能继续偏鹰 | 支持 +25bp | 中低（n=10/样本少） |
| Michael S. Barr（迈克尔·巴尔） | 理事 / Board of Governors（常任票委） | 鹰（+0.81/0.39） | 2026-11-19 longbridge（转引）：担忧监管变化增加金融风险 | 偏紧/谨慎 | 支持 +25bp | 中低（n=8/样本少） |
| John C. Williams（约翰·威廉姆斯） | FOMC 副主席 / 纽约联储主席（常任票委） | 鹰（+0.55/1.00） | 2026-12-07 longbridge（转引）：不排除连续加息；2026-11-24 longbridge：可能需要进一步加息 | 倾向加息并保留后续选项 | 支持 +25bp | 中（n=10） |
| Beth M. Hammack（贝丝·哈马克） | 克利夫兰联储主席（2026 票委） | 鹰（+0.73/0.85） | 2026-11-17 telegram:Financial_Express（转引） | 10月已主张加息 | 支持 +25bp | 中（n=13） |
| Lorie K. Logan（洛里·洛根） | 达拉斯联储主席（2026 票委） | 鹰（+0.80/0.53） | 2026-11-13 telegram:Financial_Express（转引）：区分市场运作购债与货币政策资产 | 偏鹰/流动性纪律 | 支持 +25bp | 中低（n=9/样本少） |
| Neel Kashkari（尼尔·卡什卡利） | 明尼阿波利斯联储主席（2026 票委） | 中性偏鹰（低置信 +0.71） | 2026-11-18 telegram:Financial_Express（转引，信息极少） | 数据依赖 | 倾向 +25bp | 低（n=7/样本少） |
| Anna Paulson（安娜·保尔森） | 费城联储主席（2026 票委） | 鹰（+0.69/0.94） | 2026-11-21 longbridge（转引）：不排除连续加息，强调谨慎 | 倾向加息 | 支持 +25bp | 中（n=9） |

> 说明：以上覆盖主席+全体理事+2026 票委地区联储主席（12位票委）。鹰/鸽与综合分来自 query_fomc_members（D137/D138）；言论多为新闻转引，非官方稿原文，已标注“未官方确认”。“言行不一”成员（Logan/Barr/Paulson/Waller/Kashkari/Williams/Bowman）提示：言论比投票更鹰，不能简单外推为必然更激进行动。

**nick_timiraos 视角：** 解读这张矩阵要分三层权重：①主席/副主席（Warsh、Williams、Jefferson）决定声明与发布会语义边界；②票委（Hammack/Logan/Paulson 等）决定当次投票与异议结构；③非票委但强鹰的地区主席（Musalem/Schmid/Collins/Goolsbee）不投票却影响 SEP 与中期叙事。当前最关键的不是“谁最鹰”，而是 Warsh 在 12/03 从鹰转中性后的**措辞选择**：若发布会强调“再评估/谨慎/逐会而定”，可抵消 Waller 式强鹰噪音；若强调“通胀未被驯服、选项仍开放”，市场会把 2027 年再加息路径重新抬高。Waller 的 50bp 表态更像沟通层面的“上限锚定”，用于压住通胀预期，不等于委员会中位数会跟随。

**soros 视角：** 这张矩阵显示的不是稳定共识，而是“脆弱均衡”。Waller 的鸽→鹰翻转（+1.36）与 Warsh 的鹰→中性回摆（-0.36）说明反应函数对数据/政治噪音高度敏感；speech_score（+0.645）远高于 vote_score（+0.155）则意味着市场听到的是鹰派回声室。反身性风险在于：鹰派言论推高加息定价 → 金融条件收紧 → 经济降温 → 但 Fed 为维护信誉不敢轻易转向，直到数据足够差才被迫反转。此时“信誉”本身成了枷锁。

### 3b. 点阵图推算

**方法（推算，非官方 SEP）：** 以 2026-09 SEP 中值 4.1%（query_fomc）为锚，结合 D138 近期综合（委员会 +0.527，偏鹰）与成员言论（Waller/Logan/Hammack/Musalem 等偏更鹰；Warsh 近期转中性但仍偏鹰）做定性映射。无近期言论/低样本者按上次点位+中性假设处理。

| 年末利率区间（2026，推算） | 预测人数 | 代表成员（立场依据） |
|-------------|---------|---------------------|
| 3.75–4.00% | 2 | Powell（数据缺失/按上次点位中性假设）、Warsh（近期 shift_to_neutral，沟通偏谨慎） |
| 4.00–4.25% | 7 | Jefferson（偏鹰但样本少）、Bowman（偏鹰）、Barr（言论鹰）、Williams（不排除进一步加息）、Kashkari（低置信）、Paulson（不排除连续加息）、Cook（10月已 dissent for hike） |
| 4.25–4.50% | 6 | Waller（曾提50bp）、Hammack（10月 dissent for hike）、Logan（强鹰言论）、Musalem（非票委但SEP参与，强鹰）、Schmid（非票委，强鹰）、Goolsbee（非票委但鹰） |
| ≥4.50% | 3 | 预留给最鹰派/通胀上修情景（代表：部分地区联储主席，按上次点位+鹰派漂移假设；无逐人公开点位） |
| **中位数推算** | **4.125–4.375%（约 4.25%）** | 上次 SEP 中位数 4.1%（2026-09）→ **上移 1 档（+25bp）风险** |

**与市场定价对比：**

| 维度 | 点阵图中位数(推算) | 市场定价(事件合约) | 偏差含义 |
|------|-------------------|-------------------|---------|
| 2026 年末政策利率 | 约 4.25%（推算，低置信） | 12月会议隐含 +24.6bp（即 4.00–4.25%），后续路径未由本工具给出 | 市场对 12月已定价充分；对 2027 是否继续加息定价不足（需 SEP） |

> **声明：** 本点阵图为基于成员言论/记分卡的推算，非官方 SEP；覆盖逻辑按 19 位参与者框架但个体点位证据不足，置信度低。无言论者按上次点位/中性补位。

**nick_timiraos 视角：** 点阵图的价值不在“精确预测终点”，而在**中位数移动方向 + 分布离散度**。若 12月 SEP 中位数仅从 4.1% 小幅上移到 4.25% 且分布收敛，市场会读成“加完就停”；若中位数上移同时高尾加厚（≥4.5% 点增多），即便声明温和，前端也会重新定价 2027 年再加息风险。当前证据支持“上移 1 档”的风险，但样本薄、置信度低。发布会若被问及点阵图分散度，主席通常会把它解释为“不确定性高”，这本身就是防止市场过度锁定路径的沟通手段。

**soros 视角：** 点阵图是反身性循环的“官方锚”。一旦中位数上移，市场会把它当作客观路径并自我实现（融资成本上行、风险偏好下降）；但若后续数据迅速恶化，这个锚又会变成政策错误的证据，引发更猛烈的反向交易。因此我们更关注分布右尾（≥4.5%）是否扩张——右尾扩张代表“恐惧通胀失控”的叙事占上风，是尾部波动的燃料。

### 3c. 地区联储主席监测（全部 12 位，含非票委）

| 成员 | 联储 | 2026 票委? | 下次轮值年份 | 近期言论（日期+来源） | 鹰/鸽倾向 | 对政策转向的信号含义 |
|------|------|-----------|-------------|----------------------|----------|---------------------|
| John C. Williams | New York | 是（常任） | 常任 | 2026-12-07 longbridge（转引）；2026-11-24 longbridge | 鹰（+0.55） | 核心票委，若强调“进一步加息”则强化加息路径 |
| Anna Paulson | Philadelphia | 是 | 2029 | 2026-11-21 longbridge（转引） | 鹰（+0.69） | 支持连续加息选项，偏鹰执行派 |
| Beth M. Hammack | Cleveland | 是 | 2028 | 2026-11-17 telegram（转引） | 鹰（+0.73） | 已行动派（10月 dissent），对通胀容忍度低 |
| Neel Kashkari | Minneapolis | 是 | 2029 | 2026-11-18 telegram（转引） | 低置信偏鹰 | 样本少，信号价值有限 |
| Lorie K. Logan | Dallas | 是 | 2029 | 2026-11-13 telegram（转引） | 鹰（+0.80） | 关注流动性工具与通胀，偏紧 |
| Susan M. Collins | Boston | 否 | 2028 | 2026-11-14 longbridge（转引）：稳步渐进加息 | 鹰（+0.77） | 非票委但鹰，提示 2028 轮值后偏紧 |
| Thomas I. Barkin | Richmond | 否 | 2027 | 2026-11-19 telegram（转引）；2026-11-10 longbridge | 鹰（+0.59） | 2027 票委，温和鹰派，关注节奏 |
| Cheryl Venable | Atlanta | 否（候补/临时） | 2027（地区轮值） | 数据缺失 | 数据缺失 | 无法判断 |
| Austan D. Goolsbee | Chicago | 否 | 2027 | 2026-11-20 longbridge（转引）：通胀担忧高 | 鹰（+0.61） | 2027 票委；曾提 AI/需求过热，重要先行信号 |
| Alberto G. Musalem | St. Louis | 否 | 2028 | 2026-11-17/18 longbridge（转引）：可能需更多加息 | 鹰（+0.90） | 最鹰之一，影响点阵图右尾 |
| Jeffrey R. Schmid | Kansas City | 否 | 2028 | 2026-11-16 longbridge（转引）：通胀过热需更多行动 | 鹰（+0.74） | 非票委但强鹰，抬高点阵图 |
| Mary C. Daly | San Francisco | 否 | 2027 | 2026-11-19 longbridge（转引）：谨慎渐进加息 | 鹰（+0.65） | 2027 票委，偏“谨慎鹰” |

> 监测结论：非票委中 Musalem/Schmid/Collins/Goolsbee 偏鹰，意味着即便 2026 票委内部有分歧，2027 轮值与 SEP 参与者整体仍可能维持偏紧中枢。

**nick_timiraos 视角：** 2027 轮值票委（Barkin/Goolsbee/Daly/Atlanta席位）整体比 2026 更“可沟通但不鸽”，这意味着即便 2026 年末暂停，2027 年的反应函数也不容易快速转向降息。市场若只盯当次票委，会低估 SEP 里非票委的“影子投票”。

**soros 视角：** 非票委鹰派的存在提高了“鹰派叙事”的供给弹性：即使当次投票温和，市场仍能从 Musalem/Schmid/Goolsbee 的讲话中找到继续紧缩的理由。这会延长正反馈循环的寿命，但也让拐点更突然——因为一旦主席口径转变，这些外围声音会迅速从“主流”变成“少数派噪音”。

### 4. 市场定价与业界看法

| 维度 | 市场定价（工具） | 业界/卖方共识（可得信息） | 我们的判断 | 偏差 |
|------|------------------|--------------------------|-----------|------|
| 12月会议动作 | Polymarket：+25bp 97.3%，维持 1.65%，+50bp 0.75%（asof 2026-12-07，零售事件合约） | 数据缺失（未检索到系统卖方共识汇编） | +25bp 为基准，但发布会指引比动作更重要 | 方向一致，幅度上我们保留小概率维持/50bp 尾部 |
| 异议票 | Polymarket：0人 66.8%，1人 20.6%，2人 9.5% | 数据缺失 | 0-2人都可能；Cook/Hammack若再 dissent 方向不确定（已偏鹰） | 市场低估沟通噪音 |
| 利率路径（2027） | 数据缺失（工具未返回 CME/OIS 曲线） | 数据缺失 | 若核心PCE不回落，2027 Q1仍有再加息风险；若就业恶化则暂停 | 无法量化偏差（缺市场曲线） |
| 长端利率 | 10Y 5.08%、2Y 4.86%、2s10s +0.22%（2026-12-03/04） | 数据缺失 | 期限溢价受财政供给+通胀粘性支撑，bear steepener风险高于bull steepener | 数据缺失 |
| 美元/信用 | DXY 123.99（2026-11-27，⚠️11天前）；HY OAS 3.48%、IG 0.93%（2026-12-03） | 数据缺失 | 美元偏强但不追；信用利差偏紧，未充分定价滞胀尾部 | 信用补偿不足 |

> 约束：无 CME FedWatch/OIS/掉期曲线数据，禁止把 Polymarket 等同于机构定价；所有“市场押注”强度判断以已获取数据为限。

**nick_timiraos 视角：** 市场与 Fed 的最大 gap 不在 12月“加不加 25bp”，而在**加完之后的反应函数**。Polymarket 把 12月动作定价到 97.3%，但没有提供可信的期限结构路径；这会制造“动作确定、路径不确定”的错觉。我们应盯三处收敛信号：①SEP 中位数是否验证“再加一档”的隐含路径；②声明是否删除/弱化“进一步收紧”类措辞（若出现）；③发布会对“通胀进展不足”与“就业降温”的排序。若 Fed 只给动作不给路径，前端利率波动会转移到 2027 年会议定价与长端期限溢价。反过来，若主席明确把门槛抬高到“需要连续更好的通胀数据才再动”，则市场会向我们 B 路径收敛。

**soros 视角：** 这里的反身性核心是“价格即叙事”。97.3% 的加息概率不是纯预测，而是仓位与风险管理共同制造的现实：交易员因为别人都定价了 25bp 而不敢逆向，做市与对冲盘进一步压缩了反向空间。结果是市场把“可能”变成“必须”。这类循环在晚期最危险：上行空间被锁死（加息已 price-in），下行空间却因 CPI/SEP 意外而敞开。HY OAS 3.48% 与 VIX 18.46 说明信用与波动率市场尚未为“政策误判/滞胀”尾部收足保费，属于典型的负偏态结构（小赚、偶发大亏）。

### 5. 政策二阶效应

**dalio 视角（传导链）：** 通胀粘性 → Fed 维持高名义利率/再加息 → 实际利率与贴现率上行 → 长久期资产估值压缩；同时财政赤字与再融资需求推高长端供给 → 期限溢价上行 → 美元偏强、全球美元流动性偏紧 → 新兴市场与高杠杆部门承压。若就业快速走弱，链条反转为“增长下行→风险溢价扩大→信用利差走阔”，但通胀未回落会限制 Fed 快速转向。

- **财政-货币交互（独立要点）：** 美国处于 Fiscal Dominance 风险上升阶段：财政赤字/发债供给（结构性，数值未在本轮工具刷新）与货币紧缩（FF 3.75-4.00%、QT 细节缺失）在前端收紧、在长端通过期限溢价“打架”。验证指标：10Y 5.08%（2026-12-03，已观察）；10Y拍卖高收益率 5.02%、bid-to-cover 2.46（2026-11-10，低于前次2.77，已观察）；间接投标人比例数据缺失（工具未返回）。**区分：** 10Y高位与拍卖bid-to-cover走弱=已验证；“财政主导迫使Fed转向”=假设（未发生）。
- **资产负债表/流动性：** Fed资产负债表 6.74T（2026-12-02）显示仍处高位但方向需QT细项确认；SOFR/RRP/准备金数据缺失（工具未返回）。
- **信用与美元：** HY OAS 3.48% 偏低，说明信用市场尚未定价滞胀/衰退；DXY 123.99（11/27，偏旧）若叠加加息预期可能维持强势，但需刷新。

**nick_timiraos 视角：** 沟通本身也是二阶变量：若 SEP/发布会被解读为“终点更高且更久”，前端利率上行会先 tightening financial conditions，Fed 可能在后续会议用更温和措辞“口头回调”；这是一种“用沟通替代部分行动”的策略，但前提是通胀预期不脱锚。

**soros 视角：** 二阶效应里最重要的是“金融条件-增长-政策预期”回路：市场相信 Fed 会更鹰 → 长端利率/美元走强 → 实体融资成本上升 → 增长数据走弱 → 市场又开始押注 Fed 被迫停下。这个回路现在处于上半场（收紧主导），但 NFP -6k 已经给出下半场的种子。若 12/10 CPI 不支持继续加息，回路会快速翻转；翻转时最脆弱的是拥挤的美元多头与低补偿信用（HY OAS 3.48%）。反之，若 CPI 再度偏热，则回路继续上行，受伤的是长久期资产与高杠杆再融资者。

### 6. 反应函数与政策拐点信号

**反应函数（我们观察到的规则）：** Fed 在“通胀高于2%（PCE口径）”与“就业边际降温”之间权衡；当前通胀权重仍高于增长权重（核心PCE 3.3%、CPI环比0.4%），但NFP -6k提高了对过度紧缩的敏感度。前置门槛：核心PCE环比持续≥0.3%或通胀预期上行 → 倾向加息/维持高利率；就业明显恶化（失业率快速上行、初请持续走高）→ 暂停/转向讨论。

| 信号 | 当前读数 | Fed 可能解读 | 行动阈值/触发 | 监测频率 |
|------|----------|-------------|--------------|---------|
| 核心 PCE 同比/月环比 | 3.3% y/y；0.3% m/m（2025-10，11/25发布） | 通胀粘性，距2%远 | m/m 连续≥0.3% → 加息压力；<0.2% 连续3月 → 暂停 | 月度 |
| CPI 环比/核心环比 | 0.4% / 0.3%（2026-10） | 再通胀风险 | 核心环比>0.3% 持续 → 鹰派占优 | 月度 |
| 非农/失业率 | -6k / 4.0%（2026-11） | 就业降温但失业率未飙升 | 失业率>=4.5%或非农连续负值 → 暂停/降息讨论 | 月度/周度 |
| 初请/续请 | 181k / 1,697k | 尚未失控 | 初请趋势>260k 且续请上行 → 衰退风险 | 周度 |
| 通胀预期（密歇根1y） | 3.5%（2026-12初值） | 较前值3.7%回落 | >4%或快速上行 → 强鹰 | 月度 |
| 金融条件（10Y/HY OAS） | 10Y 5.08%；HY 3.48% | 条件偏紧但信用仍松 | HY OAS>500bp → 金融稳定担忧 | 日/周 |

**Regime 切换先行监测：** 若12月SEP上修核心PCE且点阵图中位数上移，同时NFP继续疲弱，则进入“滞胀式紧缩”regime（对股债双杀风险最高）；若核心PCE回落且就业走弱，则进入“增长主导”regime（Fed暂停概率上升）。

**nick_timiraos 视角：** 沟通层面的“拐点信号”同样重要：①声明从“通胀仍高”转向更多提及“就业风险平衡”时，通常先于实际暂停；②发布会若反复使用“谨慎/逐会评估/totality of data”而回避给出路径暗示，说明委员会在为暂停争取空间；③若主席主动强调“可能需要进一步收紧”并容忍市场上调终点利率，则是鹰派延续信号。当前更接近第②种过渡态，但需以 12/9 文本为准。措辞层面，哪怕只出现“extent and timing”等老式 data-dependent 表达，也应被视为“给暂停留门”，而非中性废话。

**soros 视角：** 反身性拐点通常不是“基本面反转”，而是“市场对基本面的解释反转”。当前最可能的触发器有三类：①**数据触发**——12/10 核心 CPI 同比显著低于 2.9%（或核心环比回落），打破“通胀再加速”叙事；②**沟通触发**——SEP/发布会把“再加息”表述为条件很高的选项，削弱单边押注；③**市场触发**——10Y 快速上冲或信用利差突然走阔，迫使 Fed 从抗通胀转向防金融条件失控。反向触发器同样明确：CPI 上行 + SEP 中位数上移 + 主席拒绝暂停暗示，会把循环推向更危险的“加息惯性”末段。

### 7. 政策路径与概率评估

| 路径 | 我们概率 | 市场隐含概率 | 偏差 | 触发条件 | 证伪条件 | 市场反应（预期） | 提出者 |
|------|---------:|-------------:|-----:|----------|----------|------------------|--------|
| A. 12月加息25bp，指引偏鹰（保留再加息） | 45% | 97.3%（仅12月+25bp合约，非完整路径） | -52.3pct（口径不同，路径vs单次） | 核心PCE维持≥3.2%；CPI环比不回落；SEP中位数上移 | 12月维持不变或声明强调就业下行风险主导 | 前端利率上、美元偏强、长久期股承压 | dalio |
| B. 12月加息25bp，但指引“one-and-done/数据依赖暂停” | 25% | 数据缺失（无路径合约） | N/A | 加息落地但发布会强调就业放缓、通胀逐步回落 | SEP点阵图继续上移且主席强硬 | 曲线牛陡/短端回落、风险资产喘息 | dalio |
| C. 12月维持不变（意外鸽） | 20% | 1.65% | +18.35pct | NFP疲弱扩散、金融条件急收紧、委员会担忧滞后效应 | 如期+25bp | 美元跌、利率急跌、金/久期资产反弹 | dalio |
| D. 12月加息50bp（意外鹰） | 8% | 0.75% | +7.25pct | CPI/PCE再超预期、通胀预期跳升、Waller式强鹰主导 | 仅+25bp或不变 | 股债双杀、信用利差走阔 | dalio |
| E. 降息（极尾部） | 2% | 0.30%（合计） | +1.7pct | 急性金融事故/失业率飙升 | 无 | 风险资产先跌后分化、美元先涨后跌 | dalio |

> 概率合计 100%。市场隐含概率来自 Polymarket 单次会议决策合约（零售定价，非 CME FedWatch/OIS），与路径概率不可直接一一对应；偏差列仅作提示。

**nick_timiraos 视角：** 我们的分歧核心在“路径”而非“动作”。A+B 合计 70%（都加息25bp）与市场方向一致，但我们把 20% 概率留给“维持不变”的意外鸽，原因是就业负增长（-6k）与通胀粘性并存时，Fed 更可能选择“加一次后把选择权留给数据”。若 12/9 发布会出现“pause/hold/assess/extent and timing”语义强化（相对“further tightening”），应快速把权重从 A 向 B/C 迁移；若点阵图中位数上移且主席拒绝给暂停暗示，则把权重从 B 向 A/D 迁移。

**soros 视角：** 从反身性看，A 路径是“循环延长”，B/C 是“循环破裂/降温”。市场当前把几乎全部权重压在 A 的动作层（+25bp），却没有为 B/C 的路径层买足保险；这意味着若出现 B（加息但鸽派指引）或 C（不加），价格调整会是“仓位挤压”而非“温和再定价”。D（50bp）概率低但凸性最大，Waller 的 50bp 言论提供了叙事模板；一旦 CPI 意外上行，市场会迅速把 D 从尾部拉到前景。我们应把注意力放在“哪条路径会迫使共识改写”，而不是重复确认 25bp。

### 8. 组合含义与证伪触发器

**dalio 视角（组合含义）：** 在短周期紧缩后期+长期债务高企+财政供给扩张的组合下，我们不应押注“漂亮去杠杆”。组合应偏向：现金流确定、低再融资风险、对高利率不敏感的资产；久期上以 2Y-5Y 为主，避免长端在期限溢价上行时的资本损失。

- **久期/曲线：** 中短久期（2Y-5Y）相对占优；10Y 以上谨慎。若 SEP 偏鸽可战术性加久期，但需看到核心PCE环比回落。
- **美元：** 偏强（利差+避险），但 DXY 数据偏旧（2026-11-27）不追高。
- **权益：** 回避高杠杆、负现金流、长久期成长；关注能穿越高利率的自由现金流与定价权。
- **信用：** HY OAS 3.48% 过紧，不提供足够滞胀补偿；偏好上游质量/短久期信用。
- **商品：** 黄金受实际利率与财政风险双向拉扯，FOMC 前不追；能源受增长与地缘共同驱动（本轮未深挖）。

**一句话 Falsifiable trigger：** 若 2026-12-09 FOMC 声明/SEP 显示目标区间维持 3.75–4.00%（不加息）或 2026 年末 SEP 中位数低于 4.1%，则本报告“12月加息25bp为基准、点阵图上移风险”的判断失效，需转向“暂停/增长主导”路径并下调前端利率预期。

**nick_timiraos 视角：** 交易上要把“决议日”与“数据验证日”拆开：12/9 先交易 Fed 沟通（声明/SEP/发布会），12/10 再交易 CPI 对该沟通的证伪。若 12/9 偏鹰但 12/10 核心 CPI 明显低于预期，利率与美元的回摆会很快；反之则会强化“higher for longer”。这也是为什么我们不把 97.3% 的动作定价当作“无风险”。

**soros 视角：** 组合上要为“共识破裂”买不对称性，而不是在 97.3% 共识里追拥挤方向。具体做法：①保留流动性/短久期作为防御核心；②避免在 FOMC-CPI 窗口（12/8-12/10）集中做方向性杠杆；③若要表达观点，优先用凸性工具（期权/波动率）而非线性仓位押注单一路径。反身性一旦反转，最先受伤的是“低波动+高杠杆+拥挤”资产（信用利差过紧、美元单边拥挤、长久期成长）。

### 9. 独立性风险与政治施压

- **施压/事件时间线（已观察）：** 2026-11-13 日历显示“关于特朗普罢免美联储理事库克的听证会将举行”（2026-12-13，calendar 条目）；2026-11-25 telegram 提及白宫国家经济委员会主任哈塞特（转引，非政策事实）。Warsh 作为主席面临政治沟通压力（backdrop 记录）。2026-12-08 市场新闻显示特朗普称“若美联储加息将不满”（query_raw_items [id:858873][id:858848]，telegram/longbridge 转引）。
- **法律/制度状态：** 数据缺失（工具未返回法院裁决/法律程序最新状态）。不得将“推动罢免/听证会安排”表述为“已罢免/已完成”。
- **对路径概率影响：** **不改判**。当前基准仍由通胀/就业数据与委员会投票驱动；政治施压仅增加沟通噪音与风险溢价尾部，不构成12月决议方向的可验证证据。

**nick_timiraos 视角：** 政治压力对 Fed 的真实影响通常先体现在沟通复杂度（主席发布会被迫回应独立性问题），而非当次投票。除非出现可核验的法律/人事变动，否则不应把政治噪音计入基准利率路径，只能作为风险溢价尾部。

**soros 视角：** 政治施压是“信誉循环”的外部冲击源。若市场开始相信 Fed 在政治压力下会偏鸽，通胀预期与期限溢价可能上行，反而迫使 Fed 更鹰以证明独立性；这也是反身性悖论。当前证据仅到“口头施压/听证会安排”，不足以改变基准路径，但足以提高发布会沟通失误的市场敏感度。

## 预测时间线

| 时间窗 | 预测 | 置信度 | 提出者 | 提出日期 | 验证 |
|--------|------|--------|--------|----------|------|
| 预测日期 | 预测内容 | 当前概率 | 验证日期 | 实际结果 | 验证状态 |
| 2026-12-08 | FOMC 将联邦基金目标区间上调 25bp 至 4.00–4.25%（基准情形） | 70% | 2026-12-09 | 待公布 | ⏳ 待验证 |
| 2026-12-08 | 2026-12 FOMC 异议票 <=2 人，且无降息异议 | 65% | 2026-12-09 | 待公布 | ⏳ 待验证 |
| 2026-12-08 | 2026-12 SEP 年末联邦基金中位数 >=4.1%（较 2026-09 不下移） | 60% | 2026-12-09 | 待公布 | ⏳ 待验证 |
| 2026-12-08 | 2026-12-10 美国 11月核心 CPI 同比 >=2.8%（若发布口径一致） | 55% | 2026-12-10 | 待公布 | ⏳ 待验证 |

## 分歧地图

| 维度 | 观点 A | 观点 B | 分歧根因 | 状态 |
|------|--------|--------|---------|------|
| 议题 | 共识 | 少数派 | 关键分歧点 | — |
| 12月是否加息 | 加息25bp是基准（市场97.3%） | 维持不变20%（我们） | 就业降温是否足以压过通胀粘性 | — |
| 12月后路径 | 数据依赖、可能暂停 | 继续加息（Waller/部分鹰派）或快速暂停（增长派） | 核心PCE是否回落至<0.2% m/m | — |
| 通胀主导还是增长主导 | 通胀仍主导但边际变弱 | 增长下行将主导（NFP -6k） | 失业率是否突破4.3%并上行 | — |
| 长端利率驱动 | 财政供给+通胀溢价推高期限溢价 | 增长放缓将压低长端 | 10Y能否在5.3%上方站稳/回落至4.7%下 | — |

> **审查意见**：3 条（详见 _history/review/）

## 数据来源

- Fed funds target range (current): query_fomc() = 3.75–4.00% (effective 2026-10-29, FOMC statement 2026-10-28, vote 10–2; dissenters Lisa D. Cook, Beth M. Hammack preferred to raise)
- Previous meeting: query_fomc() = 2026-09-16 target 3.75–4.00%, vote 12–0, SEP median 4.1% (2026-09 SEP)
- Next meeting: query_fomc() = 2026-12-08/09 FOMC meeting (SEP meeting), decision not yet published
- Polymarket Dec 2026 decision pricing: query_fomc_market(meeting="", days=30) = hike 25bp 97.3% (norm 97.30%), hold 1.65%, hike 50bp+ 0.75%, cut 25bp 0.25%; expected +24.6bp; liquidity ~$4.1M total (2026-12-07)
- Polymarket Jan 2027 decision pricing: query_fomc_market() = hike 25bp 53.96% (norm), hold 41.86%, cut 25bp 1.61%, cut 50bp+ 0.96%, hike 50bp+ 1.61%; expected +13.4bp
- Polymarket Mar 2027 decision pricing: query_fomc_market() = hike 25bp 54.55%, hold 36.04%, cut 25bp 6.01%, cut 50bp+ 2.10%, hike 50bp+ 1.30%; expected +11.7bp
- Polymarket dissent (Dec): query_fomc_market() = 0 dissent 66.8%, 1 dissent 20.6%, 2 dissent 9.5%, 3 dissent 1.8%, 4+ 1.3% (low liquidity ~$37k total, thin)
- Committee stance (D138): query_fomc_members() = composite_recent 0.5267 (hawkish), vote_score_recent 0.1548, speech_score_recent 0.6447; n_members 12; data_quality thin 13 / ok 6
- Stance changes 30d: query_fomc_members() = Waller flip dovish->hawkish (delta +1.36, severity high, 2026-11-16, evidence longbridge id 857331 context not direct but listed); Cook neutral->hawkish (+0.48, 2026-11-20); Bowman neutral->hawkish (+0.45, 2026-11-16); Jefferson neutral->hawkish (+0.28, 2026-11-16); Warsh hawkish->neutral (-0.36, 2026-12-03); Cook hawkish->neutral (-0.26, 2026-11-16, cold start)
- US CPI YoY (index): query_indicators(country=us) = cpi_yoy_us 337.476 (openbb, 2026-10-01, 68天前, ⚠️ stale for current)
- US CPI YoY %: query_indicators(country=us) = cpi_yoy_us_pct 3.7 (akshare, 2026-09-01, ⚠️ 98天前)
- Core CPI index: query_indicators(country=us) = core_cpi 339.9 (openbb, 2026-10-01, 68天前)
- PCE YoY: query_calendar_events() = 2026-11-25 PCE YoY actual 3.8% (prev 3.6%, forecast 3.8%)
- Core PCE YoY: query_calendar_events() = 2026-11-25 Core PCE YoY actual 3.2611% (prev 3.1424%, forecast 3.2%); Core PCE MoM actual 0.3% (prev 0.3%, forecast 0.3%)
- PPI: query_indicators(country=us) = us_ppi 293.921 (openbb, 2026-10-01, 68天前) ; calendar no recent PPI MoM/YoY actual row found in returned window (data gap)
- Nonfarm payrolls: query_calendar_events() = 2026-12-04 Nov NFP actual -6k (prev 165k, forecast 90k); unemployment rate actual 4.0% (prev 4.1%, forecast 4.1%)
- Avg hourly earnings: query_calendar_events() = 2026-12-04 MoM actual 0.2% (prev 0.4%, forecast 0.3%); YoY actual 3.0% (prev 3.1%, forecast 3.0%)
- JOLTS: query_calendar_events() = 2026-12-01 JOLTS openings actual 7.739M (prev 7.523M, forecast 7.45M)
- Initial claims: query_calendar_events() = 2026-12-03 week initial claims actual 181k (prev 189k, forecast 195k); query_indicators initial_claims 181000 (2026-11-28)
- Continuing claims: query_indicators(country=us) = continuing_claims 1,730,000 (openbb, 2026-11-21, 17天前); calendar 2026-11-25 continued claims actual 1.697M
- Retail sales: query_calendar_events() = 2026-11-16? not in returned window; next 2026-12-16 Nov retail sales MoM prev 0.2% forecast missing actual pending (data gap for latest actual)
- ISM Manufacturing: query_calendar_events() = 2026-12-01 actual 55.4 (prev 55.5, forecast 55.0)
- ISM Non-manufacturing: query_calendar_events() = 2026-12-03 actual 55.8 (prev 54.5, forecast 54.5/54.6)
- Michigan sentiment: query_calendar_events() = 2026-12-04 prelim sentiment actual 55.7 (prev 51.5, forecast 53.0); 1y inflation expectations actual 3.5% (prev 3.7%)
- GDP: query_calendar_events() = 2026-11-25 Q3 real GDP annualized revised actual 4.3% (prev 3.4%, forecast 3.5%); GDP price index revised 1.9%
- Rates/market: query_indicators(country=us) = fed_funds_rate 3.88 (2026-11-01), 2Y 4.86%, 10Y 5.08%, 2s10s 0.22% (2026-12-04), DXY 123.9881 (2026-11-27, ⚠️), VIX 18.46 (2026-12-03), HY spread 3.48%, IG spread 0.93%
- Fed balance sheet: query_indicators(country=us) = 6,737,773 (2026-12-02, millions USD)
- FOMC member news precollected: read_theme_docs_tool(path="themes/fed/_history/.../roundtable/fomc_member_news.md") (2026-12-08 refresh, 45d window)
- FactPack anchor: FedWatch 9月 维持59.9% / 加息40.1% / 降息0.0% (CME FedWatch 2026-08-26) — stale relative to Dec meeting; used as anchor reference only

- 政策利率/会议/SEP日历: query_fomc(lookback_days=120,lookahead_days=365) = FF 3.75-4.00%（2026-10-29生效）；2026-10-28 维持 10-2（Cook/Hammack倾向加息）；2026-12-08/09 SEP会议
- FOMC成员立场/转边/记分卡: query_fomc_members(include_presidents=true,include_statements=true) = committee +0.527（vote +0.155/speech +0.645,n=12票委）；30天转边 Waller dove->hawk +1.36(2026-11-16), Cook neutral->hawk +0.48, Bowman neutral->hawk +0.45, Jefferson neutral->hawk +0.28, Warsh hawk->neutral -0.36(2026-12-03)
- 市场定价(事件合约): query_fomc_market(meeting=2026-12-08,source=polymarket) = +25bp 97.3% norm, hold 1.65%, +50bp 0.75%, cut 0.30%, implied +24.6bp (asof 2026-12-07); dissent_0 66.8% (thin liquidity)
- 宏观日历/实际值: query_calendar_events(country=US,days=180,lookback_days=45,importance=high,medium) = 核心PCE 3.3% y/y (2025-10,2026-11-25); PCE 3.8%; CPI m/m 0.4% (2026-10,2026-11-10); NFP -6k (2026-11,2026-12-04); 失业率4.0%; AHE m/m 0.2%; JOLTS 7.739m; ISM Mfg 55.4 / Svcs 55.8
- 市场指标: query_indicators(category=macro,country=us) = 10Y 5.08% (2026-12-03); 2Y 4.86% (2026-12-04); 2s10s +0.22%; HY OAS 3.48%; IG OAS 0.93%; DXY 123.99 (2026-11-27, stale); Fed assets 6.74T (2026-12-02)
- 成员言论预采集索引: 系统注入（Financial_Express/longbridge 标题索引，2026-11-10至2026-12-07）= Waller主张50bp/通胀走错方向; Williams不排除连续加息; Musalem称或需再加息4次; Goolsbee警告通胀过高/AI过热; Schmid称通胀过热需更多行动; Collins称稳步渐进加息; Daly称谨慎渐进加息; Barkin称方向明确但节奏需谨慎


- FOMC成员立场/转边/记分卡: query_fomc_members(include_presidents=true) = committee composite_recent 0.527 (vote 0.155 / speech 0.645, n=12 voters), 30d shifts: Waller dove->hawk +1.36 (2026-11-16, high), Cook neutral->hawk +0.48 (2026-11-20), Bowman neutral->hawk +0.45 (2026-11-16), Jefferson neutral->hawk +0.28 (2026-11-16), Warsh hawk->neutral -0.36 (2026-12-03) (2026-12-08)
- FOMC会议/政策基准: query_fomc() = target 3.75-4.00% (effective 2026-10-29), 2026-10-28 hold 10-2 (Cook/Hammack prefer raise), next 2026-12-08/09 SEP meeting (2026-12-08)
- 市场定价(Polymarket, 零售事件合约): query_fomc_market(meeting=2026-12-08) = hike_25bp 97.3% norm (prob 0.9735), hold 1.65%, hike_50bp+ 0.75%, cut 0.30%, expected +24.6bp; dissent_0 66.8% (thin liquidity) (asof 2026-12-07)
- 宏观日历/数据: query_calendar_events(country=US, days=180, importance=high,medium) = Core PCE 3.3% y/y (2025-10, actual 2026-11-25), PCE 3.8%; NFP -6k (2026-11, 2026-12-04), Unemp 4.0%, AHE 0.2% m/m; CPI m/m 0.4% (2026-10, 2026-11-10) vs 0.3% forecast; ISM Mfg 55.4, Services 55.8; Michigan 1y inflation 3.5% (2026-12 prelim)
- 利率/金融条件: query_indicators() = US10Y 5.08% (2026-12-03), US2Y 4.86% (2026-12-04), 2s10s +0.22%; HY OAS 3.48%, IG OAS 0.93% (2026-12-03); DXY 123.99 (2026-11-27, stale); VIX 18.46 (2026-12-04); Fed assets 6,737,773M USD (2026-12-02)
- 成员言论索引: themes/fed/_history/2026-12-08_1000__manual__12_fomc_fomc_readthemedocstool_themes_fed_template_md_v2_9_q/roundtable/fomc_member_news.md (pre-collected, 2026-12-08 refresh; used for cross-check, no new raw_item ids rescored)


- 2026-12-08 FOMC会议市场定价（加息25bp 97.3%, 维持1.65%, +50bp 0.75%, 预期+24.6bp, asof 2026-12-07）: query_fomc_market(meeting=2026-12-08, days=30, source=polymarket)
- 2026-12-08 FOMC异议合约（0人66.8% norm, 流动性薄）: query_fomc_market(meeting=2026-12-08, days=30, source=polymarket)
- 美国10Y/2Y/2s10s/HY OAS/IG OAS/VIX/DXY/Fed资产负债表（2026-12-02~04）: query_indicators(country=us, time_range=7d, limit=20)
- Fed政策基准/会议日历（2026-10-28维持3.75-4.00%，10-2；下次2026-12-08/09 SEP）: query_fomc(lookback_days=120, lookahead_days=365)
- FOMC成员立场/转边/委员会综合（composite +0.527, vote +0.155, speech +0.645, n=12）: query_fomc_members(include_presidents=true, include_statements=true)
- 市场叙事“12月加息已成定局/关注点转向点阵图”（2026-12-08）: query_raw_items(keyword="Fed Powell FOMC", limit=20)[id:858862,id:858860,id:858786,id:858991]
- 特朗普称若美联储加息将不满（2026-12-08，政治施压噪音）: query_raw_items(keyword="Fed Powell FOMC", limit=20)[id:858873,id:858848]

## 更新日志

| 日期 | 操作者 | 变更摘要 |
|------|--------|---------|
| 2026-12-08 10:32 | theme_publish | 更新（12_fomc_fomc_readthemedocstool_themes_fed_template_md_v2_9_q） |
| 2026-12-07 10:30 | theme_publish | 更新（12_fomc_fomc_readthemedocstool_themes_fed_template_md_v2_9_q） |
| 2026-12-05 10:32 | theme_publish | 更新（12_fomc_fomc_readthemedocstool_themes_fed_template_md_v2_9_q） |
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

- **Lead 签字**：`soros (George Soros)` — 确认审阅并放行 `2026-12-08 10:32 CST`
- **参与者**：`soros, nick_timiraos, dalio, kahneman, taleb`
- **Lead_override**：`确认提交：增量补丁轮：现有index已含完整结构与核心判断；本轮已用query_fomc/query_fomc_members/query_fomc_market/query_calendar_events/query_raw_items核验政策基准、成员转边、市场定价与近14天事件。18237字为既有定版正文长度，非空稿；无阻断性信息缺口，分歧已记录，可定版。`
- **Publish_gate**：`blocker=6 / lead_override 放行（原: blocker=6）`
- **额度**：`正常（未超建议）`
