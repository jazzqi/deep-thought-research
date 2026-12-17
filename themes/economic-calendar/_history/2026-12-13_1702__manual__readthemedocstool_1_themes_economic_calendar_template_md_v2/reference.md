- SPY quote: market_quote(symbols=['SPY.US']) = 705.29 (prev 703.50, +0.25%, 2026-12-13)
- UUP (USD proxy) quote: market_quote(symbols=['UUP.US']) = 30.17 (prev 30.27, -0.33%, 2026-12-13)
- US CPI YoY: query_indicators(category='macro', country='us', time_range='7d') [cpi_yoy_us_pct] = 3.7% (source akshare, data 2026-11-01, stale 42d) ⚠️
- CN 10Y yield: query_indicators(category='bond', time_range='7d') [bond_10y_yield] = 1.5173% (akshare, 2026-12-11)
- CN 2Y yield: query_indicators(category='bond', time_range='7d') [bond_2y_yield] = 1.1093% (akshare, 2026-12-11)
- CN 10Y-2Y spread: query_indicators(category='bond', time_range='7d') [yield_spread_10y_2y] = 0.408% (akshare, 2026-12-11)
- FedWatch Sep: FactPack anchor = 维持59.9% / 加息40.1% / 降息0.0% (CME FedWatch 2026-08-26)
- Calendar high events (2026-12-14~2026-12-20 window): query_calendar_events(days=14, lookback_days=0, importance='high') = 28 total; in-window key items include US Cook hearing 2026-12-14, EU de Cos vote 2026-12-14, CN 11月70城房价/国新办11月经济运行发布会 2026-12-15, EU Dec Mfg PMI flash 2026-12-16 (prev 53.0 fcst 53.0), US Nov retail sales mom 2026-12-16 (prev 0.2% fcst 0.0%), ECB rates 2026-12-17 (deposit prev 2.5 fcst 2.75; main refi prev 2.65 fcst 2.9; marginal prev 2.9 fcst 3.15), US initial claims 2026-12-17 (prev 19.3万 fcst missing)
- Calendar medium events: query_calendar_events(days=14, lookback_days=0, importance='medium') = 278 matched (200 returned); key in-window: Japan Tankan Q4 2026-12-14 (mfg index prev 24 fcst 26), Canada CPI Nov 2026-12-14 (prev 3.1% yoy fcst 2.6%), US PPI Nov 2026-12-15 (yoy prev 6.5% fcst 5.8%), UK CPI Nov 2026-12-16 (yoy prev 3.6% fcst 3.8%), BOE rate 2026-12-17 (prev 4.0% fcst missing), BOJ rate 2026-12-18 (prev 1.25% fcst 1.5%), US housing starts/permits Nov 2026-12-17, US Michigan sentiment final 2026-12-18 (prev 55.7 fcst missing; calendar shows actual 55.7 but treated as unverified until confirmed)

- 日历事件(2026-12-11~2026-12-21, high+medium): query_calendar_events(days=8, lookback_days=2, importance="high,medium", country=null, limit=200) = 返回200条(总匹配255)，含美/中/欧/英/日/加/澳/新西兰等；关键前值/预测见正文时间线
- US CPI同比(最新可得): query_indicators(category="macro", time_range="7d", limit=20, country="us") = cpi_yoy_us_pct 3.7% (akshare, data 2026-11-01, 42天前)
- China macro指标快照: query_indicators(category="macro", time_range="7d", limit=20, country="china") = 无返回指标(0 indicators)
- SPY实时价: market_quote(symbols=["SPY.US","QQQ.US"]) = SPY 705.29 (prev 703.50, +0.25%, 2026-12-13时点); QQQ 640.57 (prev 632.60, +1.26%)
- BTC ticker: binance_get_ticker(symbol="BTCUSDT") = 工具执行失败(无数据返回)
- US10Y/US2Y/DXY/Brent/Gold/USDCNH: openbb路由(economy/fred_series)不可用; search_routes未命中; longbridge quote/indices路由不可用 -> 本稿标记缺失

- 2026-12-09 FOMC target range 4.00-4.25% (effective 2026-12-10), vote 12-0, SEP median fed funds 4.1%: query_fomc(lookback_days=120,lookahead_days=365) = 2026-12-09 meeting decision/SEP
- 2026-10-28 FOMC held at 3.75-4.00% (10-2 Cook/Hammack preferred +25bp): query_fomc() = 2026-10-28 meeting
- Polymarket (retail, non-CME) Jan 2027 hike 25bp 73.8% norm, hold 23.3%, expected +18.7bp, 7d +20pp (asof 2026-12-12): query_fomc_market(days=30,source='polymarket')
- US CPI Nov 2026: headline -0.1% m/m, +3.7% y/y; core +0.2% m/m, +2.9% y/y: query_calendar_events() actuals 2026-12-10
- US initial jobless claims week to 2026-12-05: 193k (prev 181k, forecast 191k): query_calendar_events() 2026-12-10
- US Nov retail sales forecast 0.0% m/m (prev +0.2%): query_calendar_events() 2026-12-16
- US Nov PPI forecast -0.2% m/m, +5.8% y/y (prev +0.3% m/m, +6.5% y/y); core 0.2% m/m: query_calendar_events() 2026-12-15
- China Nov CPI +0.6% y/y (forecast 0.6%, prev 0.7%); Nov activity data release 2026-12-15 02:00 UTC (industrial +4.8% prev, retail +0.4% prev, fixed asset inv -8.1% 1-11m prev): query_calendar_events()
- Eurozone Dec PMI flash forecast 53.0 manuf / 51.6 services / 51.9 composite (prev 53.0/51.4/51.9): query_calendar_events() 2026-12-16
- ECB rates 2026-12-17: deposit 2.50% prev, calendar forecast 2.75% (⚠️口径存疑); main refi 2.65% prev, forecast 2.90%; marginal 2.90% prev, forecast 3.15%: query_calendar_events()
- UK Nov CPI forecast 3.8% y/y (prev 3.6%), core 2.9% (prev 2.8%): query_calendar_events() 2026-12-16
- Japan Q4 Tankan large mfg outlook forecast 22 (prev 21), actual index forecast 26 (prev 24): query_calendar_events() 2026-12-14
- Equity snapshot 2026-12-13: SPY 705.29 (+0.25%), QQQ 640.57 (+1.26%): market_quote(['SPY.US','QQQ.US'])
- US CPI yoy 3.7% (2026-11-01 data point, 42d old): query_indicators(country='us',category='macro') snapshot


- SPY(现价/前收): market_quote(["SPY.US"]) = 705.29 / 703.50 (+0.25%), 2026-12-13 快照
- QQQ(现价/前收): market_quote(["QQQ.US"]) = 640.57 / 632.60 (+1.26%), 2026-12-13 快照
- TLT(现价/前收): market_quote(["TLT.US"]) = 81.78 / 81.55 (+0.28%), 2026-12-13 快照
- UUP(现价/前收): market_quote(["UUP.US"]) = 30.17 / 30.27 (-0.33%), 2026-12-13 快照
- GLD(现价/前收): market_quote(["GLD.US"]) = 340.79 / 338.15 (+0.78%), 2026-12-13 快照
- FOMC 决议(2026-12-09): query_fomc() = 目标区间 4.00-4.25% (4.125%), vote 12-0, SEP median 2026 end 4.1%, 2027 4.6%, longer run 3.4%
- Polymarket Fed 定价(2027-01-26 meeting, asof 2026-12-12): query_fomc_market(meeting='2027-01-26') = 加息25bp 73.8%(norm), 维持 23.3%(norm), 7d +20pp/-18pp, 预期变动 +18.7bp（零售事件合约，非CME FedWatch/OIS）
- 美国11月CPI(2026-12-10): query_calendar_events(US, lookback 14d) = CPI同比 3.7% (forecast 3.7%), 核心同比 2.9% (forecast 2.9%), CPI环比 -0.1%, 核心环比 0.2%
- 美国11月零售销售(2026-12-16): query_calendar_events(US) = 总体前值 0.2%/预测 0.0%; 去汽车前值 0.6%/预测 -0.1%; 去汽油前值 0.5%/预测 0.4%
- 美国11月PPI(2026-12-15): query_calendar_events(US) = PPI同比前值 6.5%/预测 5.8%; PPI环比前值 0.3%/预测 -0.2%; 核心环比前值 0.3%/预测 0.2%; 核心同比前值 5.0%/预测 5.0%
- 美国当周初请(2026-12-17 due, 前值 2026-12-12当周): query_calendar_events(US) = 前值 19.3万人, 预测缺失
- 中国11月数据(2026-12-15): query_calendar_events(CN) = 工业同比前值 4.8%; 社零同比前值 0.4%; 固投(1-11月) -8.1%; 城调失业率 5.1%; 70城房价发布(前值/共识缺失)
- 中国通胀(2026-12-09): query_calendar_events(CN) = CPI同比 0.6% (forecast 0.6%); PPI同比 5.3% (forecast 5.2%, 前值 5.7%)
- ECB利率(2026-12-17): query_calendar_events(EU) = 存款利率前值 2.50%/预测 2.75%; 主再融资前值 2.65%/预测 2.90%; 边际贷款前值 2.90%/预测 3.15%（口径存疑）
- 美国宏观基准: read_skill('shared/us-macro-backdrop.md') = 2026-09 基准：FFR 3.75-4.00%, 10Y 4.05%, CPI 3.6% YoY, Core PCE 3.2% YoY, 失业率 4.0%


- 审查核验(ackman): query_fomc_members(member='Cook',days=45,limit_per_member=3) = Lisa Cook仍在任(常任票委,hawkish,score 0.7334,asof 2026-12-12); recent statement 2026-12-11 'Inflation Has Broadened...At Least Two to Three More Rate Hikes Needed' (longbridge/news/308519326); stance change neutral->hawkish 2026-11-20 (medium). 未见库克被罢免/听证会的权威确认。
- 审查核验(ackman): query_raw_items(keyword='Cook Fed governor hearing remove', limit=10) = 未返回与“白宫就罢免库克听证会”直接相关条目；返回多条Fed加息/市场评论（含id:877739/877630/877814等）。
- 审查核验(ackman): query_raw_items(source='telegram:Financial_Express', keyword='Fed Cook hearing Trump Powell', limit=20) = 近24h未见Cook听证会相关快讯；主要为特朗普/G20/乌克兰等新闻。


- US calendar (Cook hearing/Lutnick/G20/retail/PPI/claims) verification: query_calendar_events(days=7,lookback_days=0,importance='high,medium',country='US') = includes 2026-12-13 16:00Z "关于特朗普罢免美联储理事库克的听证会将举行"(high) + "美联储理事库克拒绝参加12月14日的白宫听证会"(medium) + 2026-12-14 13:00Z "白宫就罢免美联储理事库克举行听证会"(high); also 2026-12-16 Lutnick Senate Banking/Nvidia export testimony (high), 2026-12-13/14 G20 Miami events.
- Recent news spot-check (limited by query timeout): query_raw_items(keyword="Lisa Cook Fed",limit=10) returned mostly unrelated market items (no direct Cook-hearing news in top results); query_raw_items(keyword="Cook refuse hearing",limit=5) returned unrelated items. Verification inconclusive from raw_items; calendar conflict remains.
- ECB/news spot-check: query_raw_items(keyword="ECB rate decision",limit=10) returned unrelated items; no confirming news for ECB hike expectation found in sampled results.
