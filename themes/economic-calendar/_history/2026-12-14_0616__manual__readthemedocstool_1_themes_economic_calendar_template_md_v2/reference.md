- 目标周窗口(2026-12-21~2026-12-27): query_calendar_events(days=30,lookback_days=0,importance=high,medium,country=None) = 命中周内高重要性事件：CN 12月LPR(1Y/5Y, 2026-12-21 01:00Z, prev 3.0/3.5)、US Q3 GDP年化季环比终值(2026-12-23 13:30Z, prev 4.3, forecast缺失)、US 初请失业金(2026-12-24 13:30Z, prev缺失)、US 芯片法案期限/国会问询等政策事件
- 美国CPI(2026-11): query_indicators(category=macro,time_range=30d,limit=30,country=us) = cpi_yoy_us_pct 3.7 (2026-11-01, source akshare, 42天前)
- 美国11月CPI细项: query_calendar_events(days=7,lookback_days=14,importance=high,medium,country=None)[实际已发布] = CPI YoY 3.7%(prev 3.7, fc 3.7), Core CPI YoY 2.9%(prev 2.6, fc 2.9), CPI MoM -0.1%(prev 0.4, fc -0.1), Core MoM 0.2%(prev 0.3, fc 0.2)
- 美国11月非农/失业率: query_calendar_events(days=7,lookback_days=14,importance=high,medium,country=None) = 非农 -6k(prev 165k, fc 90k), 失业率 4.0%(prev 4.1, fc 4.1), 平均时薪YoY 3.0%(prev 3.1, fc 3.0)
- FOMC December 2026: query_fomc(lookback_days=30,lookahead_days=120,limit=10) = 2026-12-09 决议目标区间4.00–4.25% (as of 2026-12-09), vote 12-0, SEP median 2026 fed funds 4.1, 2027 4.6, longer run 3.4; statement_url/SEP url已返回
- 美股风险偏好快照: market_quote(symbols=["SPY.US","QQQ.US"]) = SPY 705.29 prev 703.50 +0.25%, QQQ 640.57 prev 632.60 +1.26% (2026-12-14报价时点)
- 地缘/航运风险线索: query_raw_items(limit=10,source=telegram:Financial_Express)[id:878457] = 巴林外长称伊朗对商船袭击升级，推高航运与保险成本；[id:878461] 乌无人机袭击俄沃罗涅日合成橡胶厂引发大火
- 美墨/G20贸易线索: query_raw_items(limit=10,source=telegram:Financial_Express)[id:878455] = 墨西哥总统称尚未与美国达成贸易协议但谈判继续；[id:878464] 拉夫罗夫抵达迈阿密参加G20
- 中国11月数据(已发布): query_calendar_events(days=7,lookback_days=14,importance=high,medium,country=None) = 官方制造业PMI 49.4(prev 49.3,fc 49.4), 非制造业PMI 49.7, 综合PMI 50.0, RatingDog制造业PMI 51.6; CPI同比0.6%(prev 0.7,fc 0.6); 贸易顺差1175.4亿美元(prev 1052.8,fc 1220)
- 日本数据(已发布): query_calendar_events(days=7,lookback_days=14,importance=high,medium,country=None) = 工矿业生产环比 -1.6%(prev 2.0,fc 2.2), 失业率2.4%
- 数据缺口: 10Y/2Y UST、DXY、Brent、Gold、USDCNH 无可用实时路由返回（search_routes未命中；longbridge market/quote不支持对应符号）=> 正文标注⚠️缺数据

# Reference (W52 2026-12-21~2026-12-27)

- US CPI YoY (2026-11): query_indicators(category='macro', country='us', time_range='30d') = 3.7% (source akshare, data 2026-11-01)
- SPY 行情快照: market_quote(['SPY.US','QQQ.US']) = SPY 705.29 prev 703.50 (+0.25%), QQQ 640.57 prev 632.60 (+1.26%) (2026-12-14)
- US calendar (2026-12-21~2026-12-27 window, high/medium): query_calendar_events(country='US', days=14, lookback_days=0, importance='high,medium') = 含GDP终值(2026-12-23, prev 4.3, forecast null), 初请(2026-12-24, prev/forecast null), 核心PCE YoY(2026-12-23, prev 3.3), PCE YoY(2026-12-23, prev 3.8), 耐用品订单(2026-12-23, prev 0.2%) 等
- CN calendar (2026-12-21~2026-12-27 window): query_calendar_events(country='CN', days=14, lookback_days=0, importance='high,medium') = 12月1Y LPR(2026-12-21, prev 3.0%), 5Y LPR(2026-12-21, prev 3.5%), 11月工业企业利润YoY单月(2026-12-27, prev 20.1%), Swift人民币占比(2026-12-24, prev 2.95%)
- UK calendar: query_calendar_events(country='GB', days=14, ...) = 三季度GDP季环比终值(2026-12-22, prev 0.7%), YoY终值 prev 1.9%
- EU calendar: query_calendar_events(country='EU', days=14, ...) = 12月消费者信心指数初值(2026-12-21, prev -16.9)
- JP calendar: query_calendar_events(country='JP', days=14, ...) = 12月东京CPI YoY(2026-12-25 local/2026-12-24 23:30Z, prev 2.8%), 11月失业率(2026-12-25 local, prev 2.4%)
- 背景引用（来自当前稿上下文，未本次工具复核的数值标注为“稿内既有”）: FOMC 2026-12-09 目标区间4.00-4.25%、SEP中值2026 4.1%/2027 4.6%/长期3.4%；11月非农-6万/失业率4.0%/时薪同比3.0%；11月CPI YoY 3.7%/环比-0.1%/核心CPI YoY 2.9%；中国11月CPI 0.6%、制造业PMI 49.4%。

- Polymarket 2027-01 加息25bp概率77.5%（7日+24pp）/维持20.5%/隐含19.4bp、异议0人60%/1人28%: query_fomc_market(meeting='', days=30, source='polymarket') = asof 2026-12-13
- Polymarket 2027-03 加息25bp 56.5%/维持38%（隐含12.5bp）、2027-04 维持66.5%/加息25bp 19.5%: query_fomc_market(meeting='', days=30, source='polymarket') = asof 2026-12-13
- 目标周事件复核（12-21 LPR前值3.0/3.5、12-23 GDP终值前值4.3、12-24初请、12-21芯片法案期限、12-21 SpaceX/QTS质询、12-22/23腾讯QClaw停止运营）: query_calendar_events(days=21, lookback_days=0, importance='high,medium', limit=200) = 事件列表
- 美国12/12当周初请（12-17公布）前值19.3万人、预测19.1万人: query_calendar_events(days=21, lookback_days=0, importance='high,medium', limit=200) = 事件条目
- 美国参议院12-18休会、MATCH芯片法案表决窗口关闭: query_calendar_events(days=21, lookback_days=0, importance='high,medium', limit=200) = 事件条目
- 前一周政策锚点：英国央行12-17利率前值4.0%预测4.0%、欧央行12-17再融资利率前值2.65%预测2.9%、日本央行12-17决议: query_calendar_events(days=21, lookback_days=0, importance='high,medium', limit=200) = 事件条目
- 原始新闻条目2026-12-07~12-15窗口: query_raw_items(published_after=2026-02-07→实际2026-12-07, published_before=2026-12-15, limit=30) = NO_DATA（库中暂无，无 [id:N] 条目可打分）


- 交叉审查独立核验（ackman, 2026-12-14）: query_raw_items(source='telegram:Financial_Express', limit=30) = 观察到 [id:878377] 美中央司令部称伊朗“五船触雷”说法不实（2026-12-13 19:43:42Z），与稿内“伊朗袭击升级”单边线索形成同日对冲；[id:878457] 未在本次返回页内但稿内引用巴林外长表态（需确认是否仍成立）；无其他改变W52宏观主轴的重大突发。
- 交叉审查独立核验: query_calendar_events(country='US', days=14, lookback_days=0, importance='high,medium') = 确认12-23同日除GDP终值外还有PCE YoY(3.8%)/核心PCE YoY(3.3%)/核心PCE环比(0.3%)/耐用品订单(0.2%)等；12-24初请前值字段缺失；12-17初请前值19.3万预测19.1万。
- 交叉审查独立核验: query_calendar_events(country='CN', days=14, lookback_days=0, importance='high,medium') = 确认12-21 1Y/5Y LPR前值3.0/3.5，无预测；12-27工业企业利润前值20.1%。
- 交叉审查独立核验: query_raw_items(keyword='LPR') = 返回历史LPR相关条目（含[id:872191]中信证券预计2027年降息1次10bp带动LPR下行，2026-12-11），可作为LPR持平基准的边际背景；keyword多词OR查询（Fed rate CPI GDP unemployment / China LPR PMI stimulus）超时未返回。

- 2026-12-21~27 目标周日历窗口（high/medium）: query_calendar_events(days=7, lookback_days=14, importance='high,medium') = 返回至2026-12-20，目标周内未见额外高/中宏观硬数据（已见12-17 ECB/US claims、12-16美零售/欧PMI初值在前一周）
- 美联储2027-01加息概率（市场快讯口径）: query_raw_items(source='telegram:Financial_Express')[id:878452] = "美联储明年 1 月加息 25 个基点的概率为 82.7%"（CME FedWatch口径，2026-12-13）
- 12-09 FOMC利率/SEP: query_calendar_events(...) = Policy Rates actual 4.125% (prev 3.875, forecast 4.125); 2027 median 4.6; 2026 median 4.1; longer run 3.4
- 11月非农/失业率/时薪: query_calendar_events(...) = NFP -6.0 (prev 165, fc 90); 失业率4.0% (prev4.1, fc4.1); AHE y/y 3.0%
- 11月CPI: query_calendar_events(...) = CPI y/y 3.7% (fc 3.7); CPI m/m -0.1% (fc -0.1); core y/y 2.9%
- 中国11月CPI/PMI: query_calendar_events(...) = CPI y/y 0.6% (fc 0.6); 官方制造业PMI 49.4
- 12-17初请前值锚: query_calendar_events(...) = 12/12当周初请预测缺失，前值19.3万人（12-10公布实际19.3万）
