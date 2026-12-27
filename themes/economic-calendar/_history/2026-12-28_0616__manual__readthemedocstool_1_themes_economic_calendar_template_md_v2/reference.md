# W01 2027-01-04~01-10 预读 · 数据溯源（ackman，2026-12-27 会话）

## 行情快照
- 10Y UST 收益率: query_indicators(category='', time_range=7d, limit=50)[yield_10y] = 5.02%（openbb，2026-12-22）
- 2Y UST 收益率: query_indicators(category='', time_range=7d, limit=50)[yield_2y] = 4.85%（openbb，2026-12-22）
- 2s10s 利差: query_indicators(category='', time_range=7d, limit=50)[yield_spread_2s10s] = 0.19pct（openbb，2026-12-24）
- DXY 美元指数: query_indicators(category='', time_range=7d, limit=50)[dollar_index] = 125.8799（openbb，2026-12-18，⚠️9天前）
- S&P 500（SPY 代理）: market_quote(symbols=['SPY.US']) = last 740.23 / prev 734.44 / +5.79(+0.79%)（2026-12-27 实时，15分钟延迟口径）
- 原油: query_indicators(...)[crude_oil] = 86.64（openbb，2026-12-22，口径未标注 WTI/Brent）
- VIX: query_indicators(...)[vix] = 15.68（openbb，2026-12-23）
- USD/CNY（CNH 代理）: query_indicators(...)[usd_cny] = 6.6809（akshare，日期未标注）
- 黄金现货: query_indicators(...)[gold_price] = None（⚠️缺数据）
- 美国联邦基金利率: query_indicators(...)[fed_funds_rate] = 3.88（openbb，2026-11-01，56天前）
- 美国 CPI 同比: query_indicators(...)[cpi_yoy_us_pct] = 3.7（akshare，2026-11-01，11月读数）
- 美国初请失业金: query_indicators(...)[initial_claims] = 181000（openbb，2026-12-19 当周）
- 美国续请失业金: query_indicators(...)[continuing_claims] = 1652000（openbb，2026-12-12 当周）
- 美国失业率: query_indicators(...)[unemployment_rate] = 4.0（openbb，2026-11-01，11月）
- 高收益债利差: query_indicators(...)[high_yield_spread] = 3.55（openbb，2026-12-23）
- 投资级信用利差: query_indicators(...)[corporate_spread] = 0.96（openbb，2026-12-23）

## 目标周日历事件（query_calendar_events(days=14, lookback_days=0, importance=high/medium, country=US/CN/EU/JP)）
- 美国12月ISM制造业指数: query_calendar_events(days=14, importance=high) = 前值55.4 / 预期55.0，2027-01-05 15:00 UTC（另有01-04 medium 重复条目）
- 美国ISM制造业分项: query_calendar_events(days=14, importance=medium, country=US) = 就业54.2 / 新订单56.9 / 物价支付70.2（前值）
- 美国11月JOLTS: query_calendar_events(..., country=US) = 前值773.9万 / 预期761.5万，2027-01-05 15:00 UTC
- 美国12月ADP就业: query_calendar_events(days=14, importance=high) = 前值7.6万 / 共识⚠️缺失，2027-01-06 13:15 UTC
- 美国12月非农失业率: query_calendar_events(days=14, importance=high) = 前值4.0 / 预期4.1，2027-01-08 13:30 UTC
- 美国12月非农就业人口变动: query_calendar_events(..., country=US, importance=medium) = 前值-0.6万 / 共识⚠️缺失（私营就业前值0.6万/预期8.8万）
- 美国12月AHE同比: query_calendar_events(..., country=US) = 前值3.0% / 环比前值0.2%、预期0.3%
- 美国12月ISM非制造业指数: query_calendar_events(days=14, importance=high) = 前值55.8 / 预期55.1，2027-01-07 15:00 UTC
- 美国1月密歇根消费者信心初值: query_calendar_events(..., country=US) = 前值55.7/56.4 双口径 / 预期54.0，2027-01-08 15:00 UTC
- 中国12月CPI同比: query_calendar_events(days=14, importance=high) = 前值0.6 / 共识⚠️缺失，2027-01-06 16:00 UTC（另有01-09 medium 重复条目，日期存疑）
- 中国12月PPI同比: query_calendar_events(days=14, importance=high) = 前值5.3 / 共识⚠️缺失，2027-01-06 16:00 UTC
- 中国12月出口/进口同比（RMB）: query_calendar_events(..., country=CN, importance=medium) = 出口前值+23.4% / 进口前值+34.3%，2027-01-07 01:30 UTC
- 中国1-12月社融增量: query_calendar_events(days=14, importance=high) = 前值302100亿人民币，2027-01-08 16:00 UTC
- 中国1-12月新增人民币贷款: query_calendar_events(days=14, importance=high) = 前值116400亿人民币，2027-01-08 16:00 UTC
- 中国12月M2同比: query_calendar_events(days=14, importance=high) = 前值7.1%，2027-01-08 16:00 UTC
- 欧元区1月制造业PMI: query_calendar_events(days=14, importance=high) = 前值52.1 / 预期52.1，2027-01-04 09:00 UTC
- 欧元区调和CPI同比: query_calendar_events(..., country=EU, importance=medium) = 前值3.7 / 预期3.7；核心前值2.4 / 预期2.5，2027-01-06 10:00 UTC（01-08 另有初值重复条目）
- 欧元区11月失业率: query_calendar_events(..., country=EU) = 前值6.6 / 预期6.6，2027-01-07 10:00 UTC
- 日本1月制造业PMI: query_calendar_events(..., country=JP) = 前值54.8，2027-01-04 00:30 UTC
- 中国12月RatingDog制造业PMI: query_calendar_events(days=14, importance=high) = 前值51.6 / 共识⚠️缺失，2027-01-04 01:45 UTC
- CES 2027（1/6-1/9 拉斯维加斯）: query_calendar_events(days=14, importance=high) = 三星First Look 01-05、AMD 01-05、英特尔 01-05、黄仁勋主题演讲 01-05 20:00 UTC、英伟达分析师问答 01-06 16:30 UTC、联想Tech World 01-07 01:00 UTC
- 美国第120届国会开幕: query_calendar_events(days=14, importance=high) = 2027-01-03 17:00 UTC，民主党公布头100小时议程
- 涉华AI与芯片法案纳入2027财年NDAA: query_calendar_events(days=14, importance=high) = 2026-12-30 条目

## 上期承接
- W52 观察清单8条（PCE官方分项/美联储12月纪要/初请/中国利润/BOJ摘要/韩国全月出口/芯片管制签署/俄乌-中东溢价）: ReadThemeDocsTool(themes/economic-calendar/2026-12-21__2026-12-27/recap.md) = 逐条承接
- W52 成绩单: 同上 = 剔除数据不足项 3/3 命中；初请方向误判（低估就业韧性）
- FactPack FedWatch 9月锚点: 系统只读 FactPack = 维持59.9% / 加息40.1% / 降息0.0%（CME FedWatch 2026-08-26）


## 2027-01-04__2027-01-10 接力第 2 位（zhou_jintao）新增溯源
- SPY 代理报价: market_quote(symbols=["SPY.US"]) = 740.23 美元（+0.79%，2026-12-28 报告时点）
- GLD 黄金代理报价: market_quote(symbols=["GLD.US"]) = 332.44 美元（+0.34%，2026-12-28 报告时点）
- TLT 长债代理报价: market_quote(symbols=["TLT.US"]) = 79.67 美元（−0.28%，2026-12-28 报告时点）
- FXI 港股顺周期代理报价: market_quote(symbols=["FXI.US"]) = 31.77 美元（+0.79%，2026-12-28 报告时点）
- USD/CNY 在岸汇率: query_indicators(category=exchange_rate,country="",time_range=7d) = 6.6809（akshare，无日期，非 CNH）
- 美债收益率刷新: query_indicators(category=bond,country=us,time_range=7d) = 无新快照（沿用 openbb 2026-12-22/24 口径）
- 原始新闻扫描: query_raw_items(published_after=2026-12-20) = NO_DATA（本稿未引用任何 raw news 条目，无需引用打分）
- 美国12月密歇根消费者信心初值(1/8): query_calendar_events(days=14,country=US,importance=medium) = 前值 56.4 / 共识 54.0（时点字段缺失）
- 美国12月标普全球制造业PMI终值(1/4): query_calendar_events(days=14,country=US,importance=high) = 前值 52.2 / ⚠️缺共识


## 2027-01-04__2027-01-10 接力第 3 位（ackman）新增溯源
- 联邦基金目标区间: query_fomc(lookback_days=60, lookahead_days=120) = 4.00–4.25%（2026-12-09 决议，12–0 通过，2026-12-10 生效，SEP 中位数 4.1%，声明链接 federalreserve.gov/newsevents/pressreleases/monetary20261209a.htm）
- 下次FOMC会议: query_fomc(lookback_days=60, lookahead_days=120) = 2027-01-26/27（决议日 01-27，无 SEP；再下次 2027-03-16/17 带 SEP）
- 1月会议加息定价: query_fomc_market(meeting='', days=30, source=polymarket) = 加息25bp 91.5%/维持 7.5%（asof 2026-12-27，7d +6pp、1d +3pp，expected_bps +22.7，流动性 122 万美元）
- 3月会议定价: query_fomc_market(meeting='', days=30, source=polymarket) = 加息25bp 62.5%/维持 33.5%（asof 2026-12-27，7d +4.5pp）
- 1月会议异议定价: query_fomc_market(meeting='', days=30, source=polymarket) = 0人 63%/1人 27.5%/2人 5.65%（asof 2026-12-27）
- 2026-12-09 时1月加息概率: shared/us-macro-backdrop.md（2026-12-16 更新） = 66.6%（Polymarket 2026-12-09 口径）
- 目标周低重要度日历探测: query_calendar_events(days=14, lookback_days=0, importance=low, country=US, limit=80) = total_matched 235，首批80条为2026-12-28~12-30（含12-28 3M/5Y/2Y、12-29 7Y国债竞拍），目标周01-04起拍卖条目未进返回窗口
- 原始新闻扫描(第2轮): query_raw_items(published_after=2026-12-14, limit=20) = NO_DATA
- 原始新闻扫描(第3轮): query_raw_items(limit=15, 全量默认) = NO_DATA（本稿未引用任何 raw news 条目，无需引用打分）
- CES 2027 主题演讲时点: query_calendar_events(days=14, importance=high) = 黄仁勋主题演讲 01-05 20:00 UTC、三星 First Look/AMD/英特尔 01-05、英伟达分析师问答 01-06 16:30 UTC、联想 Tech World 01-07 01:00 UTC
- 美国12月密歇根消费者信心初值(双口径): query_calendar_events(days=14, country=US, importance=medium) = 时点 2027-01-08 15:00 UTC、前值 55.7/56.4 双口径、共识 54.0（第二轮 high 条目时点字段缺）


## 2027-01-04__2027-01-10 接力第 3 位（ackman，定稿轮）新增溯源
- 目标周事件复核: query_calendar_events(days=14, lookback_days=7, importance=high,medium, country="") = 目标周 01-04~01-08 全部 3 星事件时点与前值/共识与前稿一致（ISM 制造业 01-05 15:00 前值55.4/共识55.0、ADP 01-06 13:15 前值7.6万、中国CPI/PPI 01-06 16:00 前值0.6/5.3、欧元区调和CPI 01-06 10:00 前值3.7/核心2.4、ISM非制造业 01-07 15:00 前值55.8/共识55.1、非农失业率 01-08 13:30 前值4.0/共识4.1、中国M2/社融/贷款 01-08 16:00 前值7.1%/302100亿/116400亿）
- 美联储12月会议纪要时点: query_calendar_events(days=14, lookback_days=7, importance=high) = 2026-12-30 19:00 UTC 公布（high 级条目，由"按惯例推算"升级为日历源确认）
- 第120届国会开幕: query_calendar_events(...) = 2027-01-03 17:00 UTC，民主党公布头100小时议程（high 级）
- 台积电12月销售额: query_calendar_events(...) = 2027-01-08 05:30 UTC（high 级，AI链月度经营数据）
- Sutton数据中心禁令表决: query_calendar_events(...) = 2027-01-05 00:00 UTC（high 级，美银称AI行业"全民公投"）
- CES 2027 时点复核: query_calendar_events(...) = 三星 First Look 01-05 03:00、AMD 01-05 18:00、英特尔主题演讲 01-05 23:00、英伟达分析师问答 01-06 16:30、高通 CEO 演讲 01-06 17:00、CES 开幕 01-06 18:00（01-06~01-09）、联想 Tech World 01-07 01:00
- 原始新闻扫描(第4轮): query_raw_items(published_after=2026-12-14, limit=20) = NO_DATA（累计4轮均 NO_DATA，本稿仍未引用任何 raw news 条目，无需引用打分）
- 圆桌日志复核: ReadThemeDocsTool(roundtable/discussion_log.md) = ackman/dalio/zhou_jintao 视角完整、soros 仅数据溯源无判断正文


## 审查人 ackman 独立核验记录（W01 2027-01-04~10 交叉审查）
- 上期 recap 观察清单（8 条，含 PCE 官方分项闭环/FOMC 纪要/初请/工业企业利润/BOJ/韩国全月出口/芯片管制法案/俄乌停火）: ReadThemeDocsTool(themes/economic-calendar/2026-12-21__2026-12-27/recap.md) = 文件存在，§7「未来需持续观测清单」可读，与草稿"路径未命中"声明相悖
- 上期 forecast 记载 FOMC 2026-12-09 加息 25bp 至 4.00–4.25%（12-0）: ReadThemeDocsTool(themes/economic-calendar/2026-12-28__2027-01-03/forecast.md) = 与本稿联邦基金 3.88%（2026-11-01）口径矛盾
- 近 14 天宏观新闻独立核验: query_raw_items(published_after=2026-12-14, keyword='非农 OR CPI OR 美联储 OR Fed') = NO_DATA（库为空）
- 近 14 天全量新闻独立核验: query_raw_items(published_after=2026-12-10, keyword=null, limit=20) = NO_DATA（库为空，草稿"新闻库缺口"声明属实）

- 审查独立核验：FOMC 2026-12-09 决议加息至 4.00–4.25%（12–0，SEP 中位数 4.1，声明 12-09 生效 12-10）：query_fomc(lookahead_days=60) = 下一次会议 2027-01-26/27
- 审查独立核验：Polymarket 2027-01-26 会议 加息25bp 概率 91.5%、维持 7.5%（asof 2026-12-27，7d +6pp）：query_fomc_market(meeting=2027-01-26, days=30)
- 审查独立核验：目标周（01-04~01-10）日历源无美联储讲话、无美债拍卖（最近拍卖 12-28 财政部 2/5/7 年期 1830 亿美元）：query_calendar_events(country=US, days=14, lookback_days=7, importance=high,medium, limit=300)
- 审查独立核验：美联储 12 月会议纪要 2026-12-30 19:00 UTC（high）——当前稿未提及：query_calendar_events 同上[id:无，日历源非raw item]
- 审查独立核验：黄仁勋 CES 2027 主题演讲 01-05 20:00 UTC、AMD 01-05 18:00、Intel 01-05 23:00、Qualcomm 01-06 17:00（high/medium）——当前稿仅覆盖 CES 开幕与英伟达 01-06 投资者问答：query_calendar_events 同上
- 审查独立核验：标普全球服务业 PMI 前值 51.7、综合 PMI 前值 51.3（01-06 14:45）vs ISM 非制造业前值 55.8 的口径背离：query_calendar_events 同上
- 审查独立核验：密歇根信心初值时点可得 = 2027-01-08 15:00 UTC（两条条目前值 55.7 / 56.4、共识 54.0）——当前稿标"时点缺"不成立：query_calendar_events 同上
- 审查独立核验：新闻库 query_raw_items(published_after=2026-12-14) 独立返回 NO_DATA，与当前稿"新闻库缺口"声明一致，无法做 14–30 天重大新闻交叉核验：query_raw_items = NO_DATA
