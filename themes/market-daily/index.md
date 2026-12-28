---
name: 市场每日追踪
slug: market-daily
status: active
lead_agent: ackman
created: 2026-08-01
updated: 2026-12-28T23:24:14+08:00
revision: 2026-12-28
sources:
  - path: 2026-12-28_2300__manual__big_picture_lead_ackman_marketquotetool_longbridge_finalize/reference.md
    agent: theme_update
    summarized: false
actions:
  - type: monitoring
    priority: P1
    summary: 监控美国对古巴军事行动后续与霍尔木兹油轮触雷事件是否升级，观察USO/GLD/UUP与股指期货的联动是否从“情绪冲击”转为“通胀冲击”
    target_flow_params: {}
    recurrence: daily
  - type: monitoring
    priority: P2
    summary: 跟踪2026-12-28 2Y/5Y与2026-12-29 7Y美债拍卖需求（尾部/投标倍数）对长端利率与QQQ估值压制的传导
    target_flow_params: {}
    recurrence: daily
  - type: follow_up
    priority: P2
    summary: 验证媒体口径“1月加息概率85%/2027再加息三次”是否被后续美联储沟通或可验证利率定价数据证实
    target_flow_params: {}
    verification_date: 2027-01-05
    confidence: 0.45
---

# 市场每日追踪

## Big Picture

美股在2026-12-28年末偏薄流动性窗口转向温和risk-off：主要股指ETF普遍回落（SPY 735.64, -0.62%；QQQ 674.50, -0.93%；DIA 502.55, -0.39%；IWM 267.34, -0.27%，market_quote 2026-12-28 23:00 UTC），Longbridge美股市场温度31.0（query_longbridge_by_route market/market_temperature, 2026-12-28 23:15 UTC）。我们判断核心驱动力从“AI算力链高景气”切换为“出口管制/地缘不确定性+年末仓位再平衡”，半导体与加密风险资产同步走弱、稀土等政策受益链逆势（query_raw_items [id:922726][id:922712]）。今日最重要变化是美国对古巴军事打击与涉华AI芯片出口管制预期叠加，压低科技风险溢价（query_raw_items [id:922719][id:922664]）；但美元走强而黄金/长债/原油未同向恐慌，说明这是拥挤仓位去杠杆而非宏观regime切换。

## 各维度分析

### 叙事/情绪面

结论：市场叙事从“AI扩张”转为“政策闸门与地缘尾部风险”，风险偏好短线降温，抛售集中在AI/芯片链而非全面恐慌。证据上，芯片链是情绪压力中心：NVDA 139.52（-1.63%）、MU 741.10（-2.49%，2026-12-28 15:06 UTC）领跌，而USAR +7.88%逆势（market_quote, 2026-12-28），显示资金从高估值算力链向“政策受益/本土供应链”做防御性轮动（query_raw_items [id:922726][id:922718]）。加密相关股票盘前走弱、比特币回撤传导至风险资产（query_raw_items [id:922712]）；但加密现货实时价格本次未能稳定获取（binance_get_ticker/binance_get_price BTCUSDT 返回错误，2026-12-28），加密情绪仅能以相关新闻与股票联动侧证，暂无有效实时价格信号。与此同时，Morgan Stanley框架仍强调2027年美股需通过“Fed与现金流测试”（query_raw_items [id:922711]），说明市场并未抛弃AI主线，而是在为高贝塔仓位重新定价。

### 基本面

结论：市场叙事从“AI扩张”转为“政策闸门与地缘尾部风险”，风险偏好短线降温，抛售集中在AI/芯片链而非全面恐慌。证据上，芯片链是情绪压力中心：NVDA 139.52（-1.63%）、MU 741.10（-2.49%，2026-12-28 15:06 UTC）领跌，而USAR +7.88%逆势（market_quote, 2026-12-28），显示资金从高估值算力链向“政策受益/本土供应链”做防御性轮动（query_raw_items [id:922726][id:922718]）。加密相关股票盘前走弱、比特币回撤传导至风险资产（query_raw_items [id:922712]）；但加密现货实时价格本次未能稳定获取（binance_get_ticker/binance_get_price BTCUSDT 返回错误，2026-12-28），加密情绪仅能以相关新闻与股票联动侧证，暂无有效实时价格信号。与此同时，Morgan Stanley框架仍强调2027年美股需通过“Fed与现金流测试”（query_raw_items [id:922711]），说明市场并未抛弃AI主线，而是在为高贝塔仓位重新定价。

### 宏观背景

美股在2026-12-28年末偏薄流动性窗口转向温和risk-off：主要股指ETF普遍回落（SPY 735.64, -0.62%；QQQ 674.50, -0.93%；DIA 502.55, -0.39%；IWM 267.34, -0.27%，market_quote 2026-12-28 23:00 UTC），Longbridge美股市场温度31.0（query_longbridge_by_route market/market_temperature, 2026-12-28 23:15 UTC）。我们判断核心驱动力从“AI算力链高景气”切换为“出口管制/地缘不确定性+年末仓位再平衡”，半导体与加密风险资产同步走弱、稀土等政策受益链逆势（query_raw_items [id:922726][id:922712]）。今日最重要变化是美国对古巴军事打击与涉华AI芯片出口管制预期叠加，压低科技风险溢价（query_raw_items [id:922719][id:922664]）；但美元走强而黄金/长债/原油未同向恐慌，说明这是拥挤仓位去杠杆而非宏观regime切换。

## 预测时间线

| 时间窗 | 预测 | 置信度 | 提出者 | 提出日期 | 验证 |
|--------|------|--------|--------|----------|------|
| 8月20日（周三） | 美联储7月会议纪要发布（沃什主持的首次会议），市场将寻找是否讨论过加息可能性；若纪要偏鹰，美股短线承压 | 75% | soros | 2026-08-17 | 纪要原文 |
| 8月20日 | 中国8月LPR报价（1年期3.0%、5年期3.5%），大概率维持不变 | 85% | soros | 2026-08-17 | LPR公告 |
| 8月22日 | 美国8月制造业/服务业PMI初值，若制造业PMI跌破50将强化衰退叙事 | 65% | soros | 2026-08-17 | S&P Global |
| 8月22-26日 | Hot Chips 2026学术会议+第二届世界人形机器人运动会（中国），AI/半导体情绪催化 | 70% | soros | 2026-08-17 | 会议日程 |
| 8月26日 | 美国Q2 GDP修正值（初值1.5%年化），若下修将加深"滞胀→衰退"叙事 | 60% | soros | 2026-08-17 | BEA |
| 8月25-31日 | 英伟达Q2财报（预计8月26日后），AI资本开支叙事的核心验证事件 | 90% | soros | 2026-08-17 | NVIDIA IR |
| 8月22-24日 | 杰克逊霍尔全球央行年会，新任Fed主席沃什首次公开讲话 | 95% | soros | 2026-08-17 | Fed |
| 未来1-2周 | 霍尔木兹海峡通行量是否从当前极低水平（8月16日仅3艘次）回升，决定油价和风险偏好方向 | 80% | soros | 2026-08-17 | MarineTraffic |
| 9月15-16日 | FOMC会议（含SEP点阵图），当前市场定价加息概率33% | 90% | soros | 2026-08-17 | Fed |
| 8/24 当周 | 贝森特伊朗"经济 D-Day"发布会落地，制裁清单与贸易伙伴条款决定油价与风险溢价方向 | 85% | ackman | 2026-08-24 | 发布会原文/制裁清单 |
| 8/26 盘后 | NVDA 财报：AI 容错率试金石；指引保守则半导体链与云资本开支叙事承压 | 90% | ackman | 2026-08-24 | NVDA IR |
| 8/26 | Q2 GDP 修正（前值 1.5% 年化）+ 7 月核心 PCE（前值 3.3% yoy）+ 耐用品订单同日公布，定调滞胀/衰退 | 80% | ackman/soros | 2026-08-24/17 | BEA |
| 8/27–29 | Jackson Hole 年会，沃什 8/28 首秀；若转鹰将同时压长端利率与风险偏好 | 85% | ackman | 2026-08-24 | Fed |
| 9/4 | 8 月非农（前值 -2.3 万、失业率 4.1%）；连续为负将坐实就业衰退叙事 | 75% | soros | 2026-08-17 | BLS |
| 未来 1–2 周 | 霍尔木兹流量能否从 670 万桶/日回升，决定油价与风险偏好方向 | 80% | soros | 2026-08-17（regime 已更新） | MarineTraffic |
| **8/24 今日** | 贝森特伊朗制裁细节落地——制裁清单条款决定油价与风险溢价方向；若涉及中国贸易伙伴将测试Trump对华detente（id:138000/137507） | 若制裁力度超预期→油价跳涨+美股低开；若力度不及威胁→risk-on修复 | 高 |  |  |
| **8/25（周二）** | 谘商会消费者信心（前值90.8）+ 新屋销售（前值62.8万户）；**中国纳指ETF嘉实/景顺停牌10:30复牌，溢价回吐压力** | 消费者信心若跌破90将强化衰退叙事；纳指ETF复牌后溢价回吐可能冲击A股科技板块 | 中 |  |  |
| **8/26（周三）盘后** | **NVDA财报**（20:00 UTC）+ Q2 GDP修正（前值1.5%年化）+ 7月核心PCE（前值3.3% yoy）+ 耐用品订单（query_calendar_events） | NVDA指引保守→半导体链承压；GDP下修+PCE超预期→滞胀确认→长端利率上行+成长股杀估值 | **极高** |  |  |
| **8/27（周四）** | **Jackson Hole年会开幕**；Marvell财报（20:45 UTC） | AI链连续验证；若Marvell指引弱将放大NVDA"卖事实"效应 | 高 |  |  |
| **8/27–29** | **Jackson Hole年会**，沃什8/28首秀；8/28 OpenAI DevDay | 若转鹰→股债双杀；若模糊→波动率维持高位但方向不明 | **高** |  |  |
| **8/28** | iPhone 17系列或月底前全球涨价；沃什Jackson Hole首秀 | 消费电子通胀信号，但非市场主线 | 低 |  |  |
| **9/1–2** | **日本国债拍卖**（10Y 9/1、30Y 9/2）+ 日本央行9月加息概率82% | 若拍卖需求疲弱→JGB收益率跳升→传导至美债→全球利率上行 | **高** |  |  |
| **9/4** | 8月非农（前值-2.3万、失业率4.1%）+ 平均时薪同比（前值3.2%）（query_calendar_events） | 连续为负→就业衰退叙事坐实；若转正→缓解但不改变滞胀框架 | 高 |  |  |
| **9/8** | 加拿大对美50%关税正式生效 | 贸易战从威胁变为现实，输入性通胀数据开始体现 | 高 |  |  |
| **9/15–16** | FOMC会议（含SEP点阵图） | 当前加息概率33%，若点阵图显示加息路径→市场剧烈重新定价 | **极高** |  |  |
| 9/18 今日 | iPhone 18 Pro正式发售（起售价9999/10999元），首销破发信号若被市场放大，苹果供应链短期承压；美油钻井数据（前值450口）若继续上升将缓解供给担忧；8月工业产出/产能利用率（预期+0.3%/76.4%）公布，若低于预期将强化制造业降温叙事 | 中 |  |  |  |
| 9/20 周六 | 特朗普共和党筹款演讲；Apple Mac mini/Mac Studio发售；若Trump就伊朗问题释放升级信号→油价跳涨+避险升温 | 中高 |  |  |  |
| 9/22 周一 | Meta Connect 2026 + 高通骁龙峰会——AI硬件叙事双催化；9月里士满联储制造业指数（前值4.0）若转负→制造业衰退叙事加码 | 中 |  |  |  |
| 9/23 周二 | 9月S&P Global制造业/服务业PMI初值（前值53.9/56.5）——若制造业PMI跌破50将确认制造业衰退；伊朗领导人出席联合国大会，外交窗口可能打开 | 高 |  |  |  |
| 9/24 周三 | 9/19当周初请失业金——若连续低于20万则就业韧性强于预期，利好risk-on；若反弹至21万+则确认就业恶化趋势 | 高 |  |  |  |
| 9/25 周四 | 8月耐用品订单（前值+1.1%）+ 密歇根消费者信心终值——资本开支意愿与消费预期双重验证 | 中 |  |  |  |
| 9/29 周一 | 美众议院临时拨款法案+ JOLTS职位空缺（前值727.1万）+ 谘商会消费者信心（前值89.4）——若通过则避免10/1政府停摆；JOLTS若跌破700万将确认就业市场松动 | 高 |  |  |  |
| 9/30 周二 | **Q2 GDP终值**（前值1.5%年化）+ 8月核心PCE（前值3.3%同比）+ ADP就业（前值+3.8万）+ 8月PCE物价指数——GDP若下修至1.0%以下将坐实衰退，PCE若上行将确认加息合理性 | **极高** |  |  |  |
| 10/1 周三 | 9月ISM制造业指数（前值54.6）——此为利率冲击后首个完整月度制造业数据，跌破50将引发risk-off | **极高** |  |  |  |
| **9/22（周二）** | **密集联储发言日**——纽约联储主席威廉姆斯14:05 UTC + 副主席杰斐逊14:20 UTC在2026年美债市场会议讲话。若延续古尔斯比鹰派框架，10Y收益率可能重返5%上方，压制成长股 | 古尔斯比今日定调"供给冲击持续则需降低总需求"、"忽视反复出现的冲击就是失职"，威廉姆斯/杰斐逊表态将验证Fed内部共识程度 |  |  |  |
| **9/22** | **里士满联储制造业指数**14:00 UTC公布（前值4.0，预期2.0）。若跌破0将确认制造业进入收缩区间，叠加古尔斯比"降低总需求"表态，可能加速risk-off | 制造业是利率冲击的传导前哨 |  |  |  |
| **9/22** | **Meta Connect 2026 + 高通骁龙峰会**——AI硬件叙事双催化，若发布超预期AR/AI硬件将支撑半导体链 | 本轮半导体行情由叙事驱动，任何AI产品催化剂都可能放大趋势 |  |  |  |
| **9/22** | **苹果Mac mini/Mac Studio正式发售**——若初期销量强劲可部分对冲iPhone 18 Pro需求偏弱的叙事 | 瑞银今日下调苹果至中性，硬件叙事需要Mac产品线补位 |  |  |  |
| **9/22** | SpaceX星舰第14次试飞（B-21已转运至发射台，来源 id:432025），将首次尝试进入地球轨道——若成功将提振商业航天情绪 | 轨道级飞行是星舰工程里程碑；叠加纳指再平衡机械性买盘，SpaceX短期动能充足 |  |  |  |
| **9/23（周三）** | **S&P Global 9月PMI初值**——制造业（前值53.9，预期53.5）、服务业（前值56.5，预期55.8）。若制造业跌破50将确认制造业衰退，与古尔斯比"降低总需求"叙事形成共振 | 制造业PMI是Goolsbee式框架中需求降温的领先指标 |  |  |  |
| **9/23** | **EIA原油/汽油/精炼油库存**周度数据公布——验证柴油库存是否因俄罗斯禁令延长而加速下降；前值：原油-64万桶、汽油+79.4万桶、精炼油+158.5万桶 | 库存数据是实体供需的硬证据 |  |  |  |
| **9/23** | 美银Hartnett预计中美外交大事件在9月24日前后（来源 id:431976附注） | 若习近平访美有实质进展，中美板块可能大幅波动 |  |  |  |
| **9/24（周四）** | **初请失业金**（前值19.6万，预期20.0万）——若连续低于20万则就业韧性延续，利空降息预期 | 古尔斯比已明确"失业率接近充分就业"，初请是验证窗口 |  |  |  |
| **9/24前后** | **习近平访美国事访问**——中美贸易停火延长谈判是核心变量（来源 id:431889/id:431641），若达成半年停火协议将部分缓解关税通胀预期 | 地缘缓和叙事可能短暂对冲滞胀压力 |  |  |  |
| **9/25（周五）** | **克利夫兰联储主席哈玛克讲话**——若延续鹰派立场，将确认Fed内部鹰派共识 | FOMC 2026年票委，表态影响市场对下次加息幅度的定价 |  |  |  |
| **10月初（关键窗口）** | **9月ISM制造业/服务业+核心PCE+初请失业金密集落地**——市场将首次获得加息后完整月度数据，届时才能判断"滞胀"是预期还是现实 | 古尔斯比"降低总需求"框架下，ISM若跌破50将是risk-off的触发器 |  |  |  |
| **9/22 今日** | SpaceX星舰第14次试飞，首次尝试入轨——若成功将提振商业航天情绪；特朗普签署格陵兰协议（id:435485） | 高 | query_calendar_events; id:434524/id:435455 |  |  |
| **9/22 今日** | 里士满联储制造业指数已公布-2.0（预期+2.0），确认制造业收缩——市场可能在明日消化 | 已发生 | id:435193 |  |  |
| **9/22 今日** | 柯林斯明确"支持加息+通胀显著高于2%可能性上升"——Fed鹰派定调完成 | 已发生 | id:435109/id:435242 |  |  |
| **9/23 周三** | 9月S&P Global制造业/服务业PMI初值（前值53.9/56.5）——若制造业跌破50将确认制造业衰退，与里士满-2.0共振 | **极高** | query_calendar_events |  |  |
| **9/23 周三** | DeepSeek/Anthropic/OpenAI向联合国安理会简报AI风险——AI监管框架首次进入最高决策机构 | 高 | id:435421/id:434814/id:434991 |  |  |
| **9/23 周三** | EIA原油/汽油/精炼油库存周度数据——验证柴油库存是否因俄罗斯禁令延长而加速下降 | 高 | query_calendar_events |  |  |
| **9/24 周四** | 9/19当周初请失业金（前值19.6万，预期20.0万）——若连续低于20万则就业韧性强于预期，利空降息预期；若反弹至21万+则确认就业恶化 | 高 | query_calendar_events |  |  |
| **9/25 周五** | 8月耐用品订单（前值+1.1%，预期-0.3%）+哈玛克讲话——资本开支意愿与Fed鹰派延续双重验证 | 中 | query_calendar_events |  |  |
| **9/24前后** | 美银Hartnett预计中美外交大事件在9/24前后；习近平将对美国国事访问（id:431641）——中美关系"竞争性共存"新阶段的试金石 | 高 | id:431641; query_calendar_events |  |  |
| **9/30 周二** | Q2 GDP终值（前值1.5%年化）+ADP就业（前值+3.8万，预期+5.8万）——GDP若下修至1.0%以下将坐实衰退 | **极高** | query_calendar_events |  |  |
| **10/1 周三** | 9月ISM制造业指数（前值54.6，预期55.0）——此为加息后首个完整月度制造业数据，跌破50将引发risk-off | **极高** | query_calendar_events |  |  |
| **10月初** | 9月非农（10/2，前值+16.2万，预期+10.7万）+失业率（前值4.1%，预期4.2%）+ISM非制造业（10/5，前值55.4）——就业+服务业双重验证 | **极高** | query_calendar_events |  |  |
| 9/24（周四） | 美国当周初请失业金（前值19.6万，预期20.0万） | 若>22万→就业放缓信号→risk-on修复；若<20万→就业过热→加息预期强化 | 中 |  |  |
| 9/25（周五） | 克利夫兰联储主席哈玛克讲话 | 若延续巴尔鹰派定调→10Y测试5.10%→成长股再承压 | 中高 |  |  |
| 9/29（周一） | 美国众议院临时拨款法案（避免10/1政府停摆）+巴克莱：Fed RMP购债10月起加码 | 拨款通过→短期消停政府风险；RMP加码→长端供给压力→收益率继续上行 | 高 |  |  |
| 9/30（周二） | 9月ADP就业（前值3.8万，预期5.8万）+Q2 GDP终值（前值1.5%） | ADP超预期→加息预期二次强化；GDP下修→滞胀确认 | 高 |  |  |
| 10月初 | 美伊谈判是否产生实质协议（Trump称"very good"但伊朗仅"审查"中） | 协议落地→油价回落至$85-90区间→通胀压力缓解；无进展→$100+→加息预期再升温 | 中 |  |  |
| 10月上旬 | ISM制造业PMI+非农就业+PCE通胀 | 三数据洪流将裁决当前"增长恐慌"定价是否成立——这是10月最大的波动来源 | **极高** |  |  |
| 9/25（今日） | 哈玛克讲话已确认鹰派立场（"通胀风险偏上行""供应冲击构成显著挑战"），10Y测试5.25%+ | 已验证 | soros | 2026-09-25 | 讲话原文（id:442038/id:442040） |
| 9/26 周一 | 美众议院临时拨款法案表决——若通过避免10/1政府停摆；若僵持则叠加利率风险触发risk-off | 极高 | soros | 2026-09-25 | 投票结果 |
| 9/26 周一 | JOLTS职位空缺（前值727.1万）+ 谘商会消费者信心（前值89.4）；若JOLTS跌破700万将确认就业市场松动 | 高 | soros | 2026-09-25 | BLS/Conference Board |
| 9/29 周二 | 9月ADP就业（前值+3.8万，预期+5.8万）+ Q2 GDP终值（前值1.5%）；GDP若下修至1.0%以下将坐实衰退叙事 | 极高 | soros | 2026-09-25 | ADP/BEA |
| 10/1 周三 | 9月ISM制造业指数（前值54.6，预期55.0）——此为利率冲击后首个完整月度制造业数据，跌破50将引发risk-off | 极高 | soros | 2026-09-25 | ISM |
| 10/2 周四 | 9月非农就业（前值+16.2万，预期+10.7万）+ 失业率（前值4.1%，预期4.2%）——若非农转负将触发就业衰退叙事 | 极高 | soros | 2026-09-25 | BLS |
| 10月上旬 | 9月核心PCE物价指数——此为Fed最关注的通胀指标，若继续上行将确认加息路径延续至年底 | 极高 | soros | 2026-09-25 | BEA |
| 10月中旬 | Q3财报季全面展开——德银预计标普500盈利增28%，但高利率环境下的实际表现将是试金石 | 高 | soros | 2026-09-25 | 企业财报 |
| 未来1-2周 | 霍尔木兹海峡是否从当前受限状态（日均9-18艘）恢复通航——决定油价是回落至$85-90还是重回$110+ | 高 | soros | 2026-09-25 | MarineTraffic/新闻 |
| 10/27-28 | FOMC会议——当前市场定价年内再加息两次，若点阵图显示更激进路径将引发股债双杀 | 极高 | soros | 2026-09-25 | Fed |
| 10/16（五）收盘 | 芯片连跌第 8 日定格与否；SOX 11345 点多空争夺 [id:487686]；CoreWeave CDS/HY 利差走向；美财政部季度交易商问卷结果（纽约 12:00 公布 [id:487921]） | CDS 续创新高→融资链断裂外溢预警；问卷显示贝森特倾向压长端→长端供给担忧缓和；反之长端下周再战 |  |  |  |
| 10/17-18 周末 | 美伊局势：特朗普"选前可能动武"表态发酵；俄罗斯梁赞炼油厂停运 [id:487949] 推动油价；油价与黄金开盘跳空风险 | 军事信号升级→油金跳涨、周一股指跳空低开；缓和→risk-on 修复 |  |  |  |
| 10/19（周一）02:00 UTC | 中国 Q3 GDP（预期 4.4、前值 4.3）+ 9 月工业增加值/社零/房地产投资；金融街论坛年会开幕；韩国 Q3 业绩季启动（存储双雄为 AI 需求风向标）（calendar） | GDP≥4.4+政策加码→中国资产与工业金属受益；<4.3→再通胀交易降温。SK 海力士业绩预期若上修→存储连跌终结契机 |  |  |  |
| 10/20（周二） | 中国 10 月 LPR（1Y 3.0%/5Y 3.5%，预期不变）（calendar） | 维持不变为基准预期；非对称降息将强化宽松叙事 |  |  |  |
| 10/21（周二） | SPR 交换招标投标截止（1700 万桶，[id:487945]） | 需求踊跃→实物紧张显性化，油价获二阶支撑；冷清→政府压价策略见效 |  |  |  |
| 10/22（周四） | 美国上周初请失业金（前值 19.9 万）（calendar） | >21 万→就业降温+暂停预期加固；<19 万→通胀-就业两难再发酵 |  |  |  |
| 10/23（周五） | 欧元区 10 月制造业 PMI 初值（前值 52.9）（calendar）；美财政部季度再融资细节后续 | 欧 PMI 跌破 50→欧洲增长叙事逆转；再融资规模超预期→长端供给压制收益率 |  |  |  |
| 10/21（今日）16:00 UTC | 韩国央行利率决议 | 鹰派/加息→韩科技股与存储链明日回吐；按兵不动→出口+105.4%背景下的确认性利好 | 60% |  |  |
| 10/22（周四） | 美国上周初请失业金（前值19.9万，预期20.0万）；**广发纳指ETF复牌后溢价能否收敛** [id:500111] | 初请>21万→暂停预期加固利好成长股；<19万→通胀-就业两难再发酵；**QDII溢价坍缩→跨境散户买盘边际衰竭的领先信号，收敛越快、指数新高越脆弱** | 70% |  |  |
| 10/22（周四） | 俄乌三方会晤提议的后续：俄方已接受 [id:501332]，具体日期与层级待定 | 落地→油价与能源通胀预期回落、成长股估值顺风；反复→柴油6.50美元叙事重新主导 | 55% |  |  |
| 10/23（周五） | 欧元区10月制造业PMI初值（前值52.9，预期52.8）；日本9月CPI（预期2.1%，前值1.9%，10/22 23:30 UTC） | 欧PMI跌破50→欧洲增长叙事逆转、殃及科技；日本CPI超预期→BOJ加息预期→日美债联动再起 | 65% |  |  |
| 10/23-27 窗口 | 9月核心PCE（FOMC前最后的通胀输入；具体发布日以BEA为准，暂无日历条目） | 高于前值3.3%→12月加息定价强化、TY 5.3%期权逼近价内 | 55% |  |  |
| 10/25-26 | 二十届五中全会开幕；欧洲进入冬令时 | 中国科技/政策受益板块主题性行情；欧美交易时间整体后移一小时 | 75% |  |  |
| 10/26（周一） | 苹果10月第二场发布会：首款触控MacBook+iPad mini；苹果盘中+1.5%创盘中新高 [id:501294][id:501329]；CMA"轻触支付"建议本周落地 | 产品超预期→"苹果是AI终端受益者"叙事强化；若CMA建议激进→平台监管折价重定价 | 60% |  |  |
| 10/27-28 | FOMC（预期维持3.75-4.00%） | 鸽派暂停→空头回补+科技反弹延续；暗示12月再加息→成长股二次承压、纳指回吐今日涨幅 | 80% |  |  |
| 10/28 | 腾讯全球数字生态大会（深圳） | AI/云主题催化；与FOMC同日形成中美科技情绪对冲 | 60% |  |  |
| 10/29 | 美Q3 GDP初值（前值2.2%年化）+ ECB议息 | GDP下修+ECB按兵→滞胀交易升温、长端承压；GDP韧性→科技risk-on延长 | 60% |  |  |
| 10月底 | 巨头财报季（微软/Meta/Alphabet等，以公司IR为准）capex指引 | 上修→AI融资担忧证伪、存储与算力链继续领涨；下修或措辞转弱→"需求证伪"、今日所有需求证据被重新解读为周期顶部信号，新云信用链首当其冲 | 50% |  |  |
| 时间（UTC） | 事件 | 市场可能反应 | 置信度 |  |  |
| 10/27 16:00（及10/28 00:00电话会） | SK海力士三季报及电话会（query_calendar_events） | HBM/NAND指引上修→存储链第三日连涨、WDC/SanDisk惯性冲高；指引保守→当日+6%涨幅回吐，"存储超级周期"叙事受挫 | 70% |  |  |
| 10/28 13:45 | 加拿大央行利率决议（前值2.25%、大概率加息25bp [id:564980]） | 符合预期、影响有限；意外按兵→"通胀先于增长"叙事受挫，加元与北美风险偏好联动 | 65% |  |  |
| 10/28 17:00 | 苹果10月第二场发布会：首款触控MacBook与新iPad mini（query_calendar_events）；此前已连续两天发品 [id:567316] | 产品超预期→AAPL测试350美元上方延续；发布平淡→"产品周"利好出尽回吐；内屏问题若被问及 [id:565558]→质量叙事添堵 | 60% |  |  |
| 10/28 18:00及18:30 | **FOMC决议+沃什记者会**——基准暂停（约80%定价 [id:566371][id:558175]） | 暂停+保留12月加息→科技回吐部分涨幅；意外加息→纳指-2%级risk-off；弱化加息指引→空头回补、反弹延长至财报周；声明若承认AI信用收缩替代加息→中介链利差续收窄 | 75%（暂停）；分歧全在指引 |  |  |
| 10/28盘后起本周 | 微软财报（首次披露Azure美元收入 [id:568749]）及Alphabet、亚马逊等，本周36%标普500公司财报 [id:552760] | Azure数字弱于"藏匿期"隐含预期→云估值折价重定价；capex上修→存储/代工/算力卖方继续领涨；下修→今日所有需求证据被改写为周期顶部信号 | 60% |  |  |
| 10/29 12:30 | 美Q3 GDP初值（预期3.0%、前值2.2%年化）+初请（前值19.4万）（query_calendar_events） | GDP过热→12月加息强化、成长股承压；增速放缓→risk-on延长 | 55% |  |  |
| 10/29 13:15 | ECB议息（存款利率预期2.5%不变） | 维持+对12月偏鸽→法债利差收窄利好全球风险偏好；偏鹰→法国5%叙事重燃 | 75%（维持） |  |  |
| 10/28-10/31 | 腾讯全球数字生态大会（10/28 16:00，深圳）、二十届五中全会闭幕（至10/29）、乌镇互联网大会前奏 | 中国AI/云与政策主题催化，与FOMC同日形成中美科技情绪对冲 | 60% |  |  |
| 10/30（周五） | 日本央行议息（9月已加至1.25%，核心CPI 3.2% [id:558184]） | 按兵但前瞻偏鹰→日美利差收窄预期升温、套息资金流扰动新兴市场资产 | 60% |  |  |
| 10/31 | OPEC+会议（query_calendar_events） | 油价100美元上方的供给端裁决：增产→通胀预期回落利好成长股；减产/搁置→12月加息定价再强化 | 55% |  |  |
| 11/1 | 北美冬令时生效（美股交易延后一小时）；韩国10月出口（前值+83.5%） | 半导体出口若维持高位→存储/出口景气再确认；回落→韩国"AI出口+105%"叙事降温 | 70% |  |  |
| 11/16当周（远期锚） | Anthropic IPO定价（估值最高2万亿美元 [id:565556]） | 定价饱满且首日站稳→AI一级定价天花板抬升、闭环续期；折价或缩水→整个"融资即需求"叙事的第一道裂缝 | 55% |  |  |
| 时间窗（UTC） | 事件 | 市场可能反应 | 置信度 | 提出者 |  |
| 10/28 17:00 | 苹果 10 月第二场发布会：首款触控 MacBook 与新 iPad mini（query_calendar_events）；Counterpoint 预计初期需求超供给 [id:568745]；Monness 上调苹果目标价 335→355 美元 [id:585668] | 产品超预期→AAPL 延续 345.24 美元上方攻势；平淡→"产品周"利好出尽回吐 | 60% | tech_generalist |  |
| 10/28 18:00/18:30 | **FOMC 决议 + 沃什记者会**（暂停定价 90.6% [id:586021]、Kalshi 95% [id:585498]；预期 2-3 票异议 [id:583143]；BoC 已提供"因油加息"模板 [id:586873]；决议前 WTI 突破 103 美元、+3.13% [id:589167]） | 暂停+0 票异议→偏鸽、反弹延长；暂停+2 票以上异议或声明写入能源外溢→12 月定价向 100% 收敛、股市补跌大于债市补涨；意外加息→纳指 -2% 级 risk-off；弱化指引→反弹延长至财报周 | 90%（暂停），分歧全在指引与异议票 | ackman/soros 框架延续 + tech_generalist 异议票补充 |  |
| 10/28 盘后 | **微软财报**（预期 EPS 4.72 美元/营收 907 亿美元 [id:587973]，首次 Azure 美元披露 [id:568749]，市场预期已高于指引 [id:587973]） | Azure 弱于隐含预期→云估值折价重定价、"需求证据"改写为顶部信号；capex 上修且 Azure 相称→存储/代工/算力卖方续涨 | 55% | tech_generalist |  |
| 10/28 盘后 | **Alphabet 财报**（EPS 预期 3.02 美元/营收 1280 亿美元，Cloud 收入预期翻倍 vs 高 capex [id:586398]），随后亚马逊等（本周 36% 标普 500 [id:552760]） | capex 指引上修→AI 融资担忧证伪；下修→新云信用链首当其冲 | 60% | 框架延续 |  |
| 10/29 12:30 | 美 Q3 GDP 初值（预期 3.0%、前值 2.2% 年化）+ 初请（前值 19.4 万）（query_calendar_events） | GDP 过热→12 月加息定价强化；增速放缓→risk-on 延长 | 55% | tech_generalist |  |
| 10/29 13:15 | ECB 议息（存款利率预期 2.5% 不变）（query_calendar_events） | TTF 100 欧元背景下偏鸽→与能源数据背离、欧债波动加剧；偏鹰→法国 5% 叙事重燃 | 75%（维持） | tech_generalist |  |
| 10/31 | OPEC+ 会议（query_calendar_events） | 增产→能源通胀预期回落利好成长股；减产/搁置→12 月加息定价再强化、TTF 联动 | 55% | 框架延续 |  |
| 11/1 | 北美冬令时生效；韩国 10 月出口（前值 +83.5%）（query_calendar_events） | 半导体出口高位→存储/出口景气再确认；回落→韩国"AI 出口"叙事降温 | 70% | tech_generalist |  |
| 11/16 当周 | Anthropic IPO 定价（估值 1.5–2 万亿美元 [id:565556][id:586308]，散户份额最高 20% [id:585910]，招股书自曝政府报复风险 [id:589168]） | 定价饱满→AI 一级定价天花板抬升；折价或推迟→"融资即需求"叙事第一道裂缝 | 55% | 框架延续 + ackman 补充政治风险折价变量 |  |

## 分歧地图

| 维度 | 观点 A | 观点 B | 分歧根因 | 状态 |
|------|--------|--------|---------|------|
| 半导体/AI链条 | tech_generalist 视角：** 出口管制与地缘冲突使“可交付性”成为估值主变量，NVDA/MU等高贝塔先降风险溢价（market_quote 2026-12-28；query_raw_items [id:922726][id:922719]）。 | 市场多头视角：AI资本开支与平台需求仍强，回调是2027年前仓位再平衡而非趋势反转（query_raw_items [id:922711][id:922724]）。 | 对“政策约束是否实质削弱收入兑现”的时间尺度判断不同：短期看闸门与拥挤度，长期看需求曲线。 | — |
| 反身性阶段/拐点 | soros 视角：** AI正反馈已入中后期脆弱段，触发因子（出口管制+增速疑虑+地缘）叠加下，负反馈可自我强化；跨资产未确认避险说明先是仓位去杠杆（UUP↑/GLD↓/TLT持平/USO↓，market_quote 2026-12-28）。 | ackman 视角：** 更像地缘headline+年末流动性清理的轻度risk-off，基本面未破坏，回撤可控；但赔率不够非对称，不应因噪音加杠杆抄底（SPY/QQQ/DIA小幅下跌，market_quote 2026-12-28；query_raw_items [id:922608]）。 | 对“价格下跌是否会反向影响基本面/资金行为”的传导强度判断不同，以及对非对称赔率门槛的要求不同。 | — |
| 宏观与风险偏好 | 增长交易视角：Q3 GDP 4.3%、初请18.1万显示美国增长与就业韧性，risk-off更多是事件扰动（query_calendar_events，2026-12-23）。 | 防御视角：消费者信心92.2显著低于预期、东京CPI上行与中国工业利润回落说明需求与政策不确定性在累积，反弹空间受限（query_calendar_events，2026-12-22/24/27）。 | 对“硬数据韧性”与“软数据/地缘冲击”哪一个更领先的权重不同；同时缺少VIX/美债实时连续数据（暂无有效信号）增加判断噪音。 | — |

> **审查意见**：7 条（详见 _history/review/）

## 数据来源

**行情（market_quote, 2026-12-28 ~23:00 UTC 实时报价）**
- SPY.US: market_quote(SPY.US) = 735.64, prev 740.23, -0.62%, vol 4.69M, amt 3.45B USD
- QQQ.US: market_quote(QQQ.US) = 674.50, prev 680.84, -0.93%, vol 5.33M, amt 3.60B USD
- DIA.US: market_quote(DIA.US) = 502.55, prev 504.53, -0.39%, vol 0.25M, amt 0.13B USD
- IWM.US: market_quote(IWM.US) = 267.34, prev 268.07, -0.27%, vol 1.95M, amt 0.52B USD
- NVDA.US: market_quote(NVDA.US) = 139.52, prev 141.83, -1.63%, vol 32.67M, amt 4.53B USD
- MSFT.US: market_quote(MSFT.US) = 463.17, prev 466.63, -0.74%, vol 1.69M, amt 0.78B USD
- GOOGL.US: market_quote(GOOGL.US) = 288.17, prev 292.91, -1.62%, vol 3.25M, amt 0.94B USD
- META.US: market_quote(META.US) = 728.02, prev 736.89, -1.20%, vol 1.92M, amt 1.40B USD
- GLD.US: market_quote(GLD.US) = 329.00, prev 332.44, -1.04%, vol 1.42M, amt 0.47B USD
- USO.US: market_quote(USO.US) = 135.75, prev 136.02, -0.19%, vol 0.70M, amt 95.6M USD
- TLT.US: market_quote(TLT.US) = 79.66, prev 79.67, -0.01%, vol 2.52M, amt 0.20B USD
- UUP.US: market_quote(UUP.US) = 29.78, prev 29.68, +0.34%, vol 0.35M, amt 10.3M USD

**市场温度/风险情绪**
- Longbridge US market_temperature: query_longbridge_by_route(market/market_temperature, {"market":"US"}) = 29.0 (timestamp 2026-12-28T23:00:02+00:00)

**宏观指标（query_indicators, 2026-12-28）**
- US 10Y yield: query_indicators(country=us) [yield_10y] = 5.02 (openbb, data 2026-12-22, 6天前)
- US 2Y yield: query_indicators(country=us) [yield_2y] = 4.85 (openbb, data 2026-12-22, 6天前)
- 2s10s spread: query_indicators(country=us) [yield_spread_2s10s] = 0.19 (openbb, data 2026-12-24, 4天前)
- VIX: query_indicators(country=us) [vix] = 15.68 (openbb, data 2026-12-23, 5天前) ⚠️非当日实时
- DXY: query_indicators(country=us) [dollar_index] = 125.8799 (openbb, data 2026-12-18, 10天前，过时)
- Fed funds rate: query_indicators(country=us) [fed_funds_rate] = 3.88 (openbb, data 2026-11-01, 57天前，过时)
- Fed balance sheet: query_indicators(country=us) [fed_balance_sheet] = 6749679.0 (openbb, data 2026-12-16, 12天前)
- Initial claims: query_indicators(country=us) [initial_claims] = 181000 (openbb, data 2026-12-19, 9天前)
- Continuing claims: query_indicators(country=us) [continuing_claims] = 1652000 (openbb, data 2026-12-12, 16天前)
- US CPI YoY: query_indicators(country=us) [cpi_yoy_us] = 337.196 index / [cpi_yoy_us_pct] = 3.7% (akshare/openbb, data 2026-11-01, 57天前，过时)
- Core CPI: query_indicators(country=us) [core_cpi] = 340.732 (openbb, data 2026-11-01, 57天前，过时)
- Unemployment rate: query_indicators(country=us) [unemployment_rate] = 4.0 (openbb, data 2026-11-01, 57天前，过时)
- Nonfarm payrolls: query_indicators(country=us) [nonfarm_payrolls] = 159209 (openbb, data 2026-11-01, 57天前，过时)
- High yield spread: query_indicators(country=us) [high_yield_spread] = 3.55 (openbb, data 2026-12-23, 5天前)
- Corporate spread: query_indicators(country=us) [corporate_spread] = 0.96 (openbb, data 2026-12-23, 5天前)

**日历（query_calendar_events, 2026-12-28）**
- 2026-12-27 01:30:00Z CN 11月规模以上工业企业利润同比: actual 4.9, previous 20.1 (query_calendar_events)
- 2026-12-28 18:00:00Z US 财政部拍卖690亿美元2年期、700亿美元5年期国债 (high) (query_calendar_events)
- 2026-12-29 18:00:00Z US 财政部拍卖440亿美元7年期国债 (high) (query_calendar_events)
- 2026-12-31 13:30:00Z US 首次申请失业救济人数: forecast 19.0万, previous 18.1万 (high) (query_calendar_events)
- 2026-12-30 23:00:00Z KR CPI同比: forecast 2.7, previous 2.8 (high) (query_calendar_events)
- 2027-01-01 00:00:00Z KR 出口同比: forecast 89.0, previous 100.2 (high) (query_calendar_events)

**新闻（query_raw_items）**
- 美军对古巴实施打击/科技股承压、期指下跌: query_raw_items(keyword="Cuba strike")[id:922664] = "U.S. strikes Cuba. Why tech stocks were already falling... S&P 500 futures pointing to a weaker start" (longbridge, 2026-12-28 12:16:27Z)
- 期指因古巴打击与AI芯片出口法案下跌: query_raw_items(keyword="Cuba strike")[id:922608] = "Last Trading Week of 2026 Opens with Falling US Stock Futures as Traders Weigh Strikes on Cuba... S&P500/NASDAQ/Dow futures -0.56%/-1.18%/-0.23%" (longbridge, 2026-12-28 10:40:18Z)
- 开盘前综述（古巴打击、OpenAI增速放缓报道）: query_raw_items(keyword="Cuba strike")[id:922663] = "US Stock Preview... futures for three major indices fall in unison; US Military Strike on Cuba..." (longbridge, 2026-12-28 12:07:02Z)
- “Fed Whisperer”警告企业持续提价令美联储两难: query_raw_items(keyword="Fed Powell")[id:922666] = "Nick Timiraos warns inflation risks facing Fed in 2027 may have shifted from tariffs to corporate price hikes" (longbridge, 2026-12-28 12:19:15Z)
- 市场定价1月加息概率85%（媒体口径）: query_raw_items(keyword="Fed Powell")[id:922521] = "Probability of Fed Rate Hike in January Next Year Reaches 85%" (longbridge, 2026-12-28 08:42:46Z)
- 媒体称明年或再加息三次但长端仍有配置价值: query_raw_items(keyword="Fed Powell")[id:922505] = "Fed may raise rates three more times next year..." (longbridge, 2026-12-28 08:21:05Z)
- 伊朗称霍尔木兹海峡以东3艘油轮触雷起火: query_raw_items(keyword="oil crude")[id:922287] = "伊朗称三艘油轮在霍尔木兹海峡以东海域触雷起火" (telegram:Financial_Express, 2026-12-28 05:51:51Z)
- 伊朗称霍尔木兹海峡以东3艘油轮触雷起火（重复确认）: query_raw_items(keyword="oil crude")[id:922187] = "伊朗称霍尔木兹海峡以东有 3 艘油轮触雷起火" (telegram:Financial_Express, 2026-12-28 05:04:51Z)
- 2Y/5Y/7Y国债拍卖供给周: query_raw_items(keyword="Treasury auction")[id:922663] = "year-end concentration of US Treasury auctions..." (longbridge, 2026-12-28 12:07:02Z); calendar 2026-12-28 690亿2Y+700亿5Y, 2026-12-29 440亿7Y
- S&P 500短线技术位观察: query_raw_items(keyword="S&P 500")[id:922714] = "S&P 500 rallied nearly 8% since Dec 15 washout... AI buildouts and Fed policy remain headwinds heading into 2027" (longbridge, 2026-12-28 14:06:58Z)

**基线**
- ReadThemeDocsTool(themes/market-daily/index.md, offset=0/8000) = 2026-10-29 版（revision 2026-10-29），内容为FOMC前冻结行情/AI融资链与存储分化框架；距今60天，作为结构性对比基线，不作为今日数值基线。

- SPY.US 实时报价: market_quote(["SPY.US"]) = 736.15 (-0.55%, 2026-12-28 15:06 UTC)

## 更新日志

| 日期 | 操作者 | 变更摘要 |
|------|--------|---------|
| 2026-12-28 23:24 | theme_publish | 更新（big_picture_lead_ackman_marketquotetool_longbridge_finalize） |
| 2026-10-29 00:01 | theme_publish | 更新（big_picture_lead_ackman_marketquotetool_longbridge_finalize） |
| 2026-10-27 23:53 | theme_publish | 更新（big_picture_lead_ackman_marketquotetool_longbridge_finalize） |
| 2026-10-21 23:47 | theme_publish | 更新（big_picture_lead_ackman_marketquotetool_longbridge_finalize） |
| 2026-10-17 00:20 | theme_publish | 更新（big_picture_lead_ackman_marketquotetool_longbridge_finalize） |
| 2026-09-25 23:45 | theme_publish | 更新（big_picture_lead_ackman_marketquotetool_longbridge_finalize） |
| 2026-09-23 23:31 | theme_publish | 更新（big_picture_lead_ackman_marketquotetool_longbridge_finalize） |
| 2026-09-22 23:27 | theme_publish | 更新（big_picture_lead_ackman_marketquotetool_longbridge_finalize） |
| 2026-09-22 00:03 | theme_publish | 更新（big_picture_lead_ackman_marketquotetool_longbridge_finalize） |
| 2026-09-18 23:34 | theme_publish | 更新（big_picture_lead_ackman_marketquotetool_longbridge_finalize） |
| 2026-08-24 19:59 | theme_publish | 更新（big_picture_lead_ackman_marketquotetool_longbridge_finalize） |
| 2026-08-24 19:33 | theme_publish | 更新（big_picture_lead_ackman_marketquotetool_longbridge_finalize） |
| 2026-08-24 19:29 | theme_publish | 更新（big_picture_lead_ackman_marketquotetool_longbridge_finalize） |
| 2026-08-17 23:19 | theme_publish | 更新（big_picture_lead_ackman_marketquotetool_longbridge_finalize） |
| 2026-08-09 14:24 | theme_publish | 更新（theme_update） |
| 2026-08-01 | 人类 | 创建 theme 骨架 |

## 签发

- **Lead 签字**：`ackman (Bill Ackman)` — 确认审阅并放行 `2026-12-28 23:24 CST`
- **参与者**：`ackman, tech_generalist, soros`
- **Lead_override**：`无`
- **Publish_gate**：`blocker=2`
- **额度**：`正常（未超建议）`

> 评审：2 项 blocker 未修复
