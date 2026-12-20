- Fed funds target range 4.00-4.25% (2026-12-09 FOMC, +25bp, 12-0; SEP median 2026=4.1/2027=4.6/long=3.4): read_skill('shared/us-macro-backdrop.md') + user-provided memory (2026-12-20) = 4.00-4.25%, SEP 4.1/4.6/3.4
- Polymarket 2027-01 Fed +25bp pricing 82.3% (norm, implied +20.8bp, 7d +8pp) as of 2026-12-19: user-provided memory (2026-12-20) = 82.3%; backdrop snapshot 2026-12-09 showed 66.6% (stale) — retail event contract, not CME
- US CPI YoY: query_indicators(category=macro, country=us, 7d) = 3.7% (akshare, 2026-11-01, 49 days old, ⚠️stale for current analysis)
- US Core CPI index: query_indicators(category=macro, country=us, 7d) = 340.732 (openbb, 2026-11-01, 49 days old)
- US PPI index: query_indicators(category=macro, country=us, 7d) = 290.869 (openbb, 2026-11-01, 49 days old)
- US consumer confidence (UMich proxy in indicators): query_indicators(category=macro, country=us, 7d) = 51.5 (openbb, 2026-11-01, 49 days old)
- Fed balance sheet: query_indicators(category=macro, country=us, 7d) = 6,749,679 (openbb, 2026-12-16)
- US GDP (stale): query_indicators(category=macro, country=us, 7d) = 33,056.203 (openbb, 2026-07-01, ⚠️172 days old)
- CN imports (stale context): query_indicators(category=macro, country=china, 7d) = 306,729,700,000 (openbb, 2026-11-01, 49 days old); exports 430,002,000,000 (2026-09-01, ⚠️110 days old)
- US calendar events (2026-12-18 lookback to 2026-12-27): query_calendar_events(days=7, lookback_days=2, importance=high,medium, country=US, limit=100) = 91 events returned (incl. Q3 GDP final 4.3% prev/forecast, Nov PCE/core PCE, durable goods, new home sales, jobless claims, consumer confidence)
- CN calendar events (2026-12-18 lookback to 2026-12-27): query_calendar_events(days=7, lookback_days=2, importance=high,medium, country=CN, limit=100) = 25 events returned (incl. 12-21 LPR 1Y 3.0/5Y 3.5 prev, industrial profits)
- US equity snapshot: market_quote(['SPY.US','QQQ.US']) = SPY 727.39 prev 716.80 +1.48%, QQQ 677.90 prev 667.39 +1.57% (2026-12-20)
- US 10Y/2Y/DXY/Brent/Gold/USDCNH: query_openbb_by_route/search_routes/list_routes attempts failed (no matching routes / provider errors) = ⚠️缺数据，未获取实时点位
- Telegram headlines context: query_raw_items(limit=15, source=telegram:Financial_Express) [id:901739,901728,901725,901726] used for geopolitical/policy risk context only (no macro print)


- EU calendar: query_calendar_events(days=7, lookback_days=2, importance=high,medium, country=EU, limit=50) = 2 events (Euro area Dec consumer confidence prelim -16.9 prev, no forecast)
- JP calendar: query_calendar_events(days=7, lookback_days=2, importance=high,medium, country=JP, limit=50) = 9 events (BOJ Ueda speech 2026-12-23 high; Oct minutes; Tokyo CPI Dec forecast 3.1% YoY, core-core 2.7%; unemployment 2.4%)
- GB calendar: query_calendar_events(days=7, lookback_days=2, importance=high,medium, country=GB, limit=50) = 4 events (Q3 GDP final q/q 0.7% prev, y/y 1.9% prev, no forecast)
- Geopolitical/policy context headlines (no macro print): query_raw_items(source=telegram:Financial_Express) [id:901728] US Senate blocked defense policy bill (Iran war powers dispute); [id:901739] same; [id:901725] Iran parliament approved oil minister; [id:901726] CICC note (market context, not macro data)

- SPY 报价: market_quote(["SPY.US","QQQ.US"]) = SPY last 727.39 prev_close 716.80 (2026-12-20 快照); QQQ last 677.90 prev_close 667.39 (2026-12-20 快照)
- US 宏观指标快照: query_indicators(country="us", category="macro", limit=20) = fed_balance_sheet 6749679.0 (2026-12-16); core_cpi 340.732 (2026-11-01, 49天前); cpi_yoy_us 337.196 (2026-11-01); us_ppi 290.869 (2026-11-01); gdp 33056.203 (2026-07-01, 过时)
- CN 宏观指标快照: query_indicators(country="china", category="macro", limit=20) = cn_imports 306729700000.0 (2026-11-01); cn_exports 430002000000.0 (2026-09-01, 过时)
- 美国日历事件: query_calendar_events(country="US", importance="high,medium", days=14, lookback_days=0) = 返回120条(总匹配131)；含Q3 GDP终值(2026-12-23 13:30 UTC, prev 4.3, forecast 4.3)、初请失业金(2026-12-24 13:30 UTC, prev缺)、核心PCE环比/同比(2026-12-23, prev 0.3%/3.2611%口径, forecast 0.2%/3.3%)等
- 中国日历事件: query_calendar_events(country="CN", importance="high,medium", days=14, lookback_days=0) = 返回49条；含LPR 1Y/5Y(2026-12-21, prev 3.0/3.5, forecast缺)、11月工业企业利润(2026-12-27, prev 20.1%/1-11月16.0%)
- 日本日历事件: query_calendar_events(country="JP", importance="high,medium", days=14, lookback_days=0) = 返回13条；含植田和男讲话(2026-12-23 16:00 UTC)、东京CPI(2026-12-24, prev 2.8/2.9/2.5, forecast 3.1/3.2/2.7)
- FOMC 市场定价: query_fomc_market(meeting="2027-01-28", source="polymarket") = meetings=[] (无返回)；报告中82.3%为前稿沿用值，标注待刷新
- 下周宏观展望/PCE-GDP检验加息预期: query_raw_items(keyword="PCE inflation Fed", limit=10)[id:901740] = "圣诞周PCE与GDP数据检验美联储1月加息预期..." (telegram:theblockbeats, 2026-12-20)
- 本周关键数据日程/圣诞周提前收盘: query_raw_items(keyword="PCE inflation Fed", limit=10)[id:901552] = "Final US Q3 GDP and November PCE Due on Same Day..." (longbridge, 2026-12-20)
- 中国2027 GDP基准预测背景: query_raw_items(keyword="PCE inflation Fed", limit=10)[id:901672] = "中国社科院：基准情形下明年我国GDP增速约为4.5%-4.6%" (telegram:Financial_Express, 2026-12-20)

- SPY 报价快照: market_quote(symbols=["SPY.US"]) = 727.39 (prev 716.80, +1.48%, 2026-12-20)
- QQQ 报价快照: market_quote(symbols=["QQQ.US"]) = 677.90 (prev 667.39, +1.57%, 2026-12-20)
- 2026-12-21~12-27 日历事件(高/中重要度): query_calendar_events(days=7, lookback_days=0, importance="high,medium", country=null, limit=80) = 80条返回/128条匹配（含LPR 3.0/3.5、GDP终值4.3%、PCE前值/预测、初请缺前值等）
- 2027-01 FOMC 市场定价: query_fomc_market(meeting="2027-01-27", days=14, source="polymarket") = meetings=[]（无返回数据，报告中沿用前稿82.3%并标待更新）
- 美国宏观指标快照: query_indicators(category=null, time_range="7d", limit=10, country="us") = 10Y 4.99%/2Y 4.81%/2s10s 0.17% (2026-12-17/18), VIX 20.38, HY spread 3.71, IG spread 0.99, Fed funds 3.88% (2026-11-01), CPI YoY 3.7% (2026-11-01), core CPI index 340.732 (2026-11-01), initial claims 181000 (2026-12-12), continuing 1683000 (2026-12-05), fed balance sheet 6.75T (2026-12-16)


- US calendar (2026-12-21~27, high+medium): query_calendar_events(days=7, lookback_days=0, importance="high,medium", country="US") = GDP终值 prev 4.3 forecast 4.3 (2026-12-23); 初请季调 prev 18.1万人 (12/19周); 核心PCE环比 prev 0.3 forecast 0.2 / 同比 prev 3.3 forecast 3.3; PCE环比 prev 0.3 forecast 0.0 / 同比 prev 3.8 forecast 3.7; 耐用品订单 prev 0.2 forecast -0.5; 消费者信心 prev 103.3 forecast 101.8/98.2(口径并存)
- CN calendar (2026-12-21~27, high+medium): query_calendar_events(days=7, lookback_days=0, importance="high,medium", country="CN") = 1Y LPR 3.0 / 5Y LPR 3.5 (2026-12-21); 11月规模以上工业企业利润同比(单月) prev 20.1 / 1-11月累计 prev 16.0 (2026-12-27)
- EU calendar: query_calendar_events(days=7, lookback_days=0, importance="high,medium", country="EU") = 消费者信心初值 prev -16.9 (2026-12-21)
- JP calendar: query_calendar_events(days=7, lookback_days=0, importance="high,medium", country="JP") = 植田和男讲话(2026-12-23); 东京CPI同比 prev 2.8 forecast 3.1, 除生鲜 prev 2.9 forecast 3.2, 除生鲜能源 prev 2.5 forecast 2.7 (2026-12-24)
- FOMC market pricing: query_fomc_market(meeting="", days=30, source="polymarket") = 2027-01-26 加息25bp 82.3%/维持15.5%/expected_bps +20.8 (asof 2026-12-19); 2027-03-16 加息25bp 57.9%/维持36.1%; 2027-04-27 维持63.9%


- 审查核验（ackman, 2026-12-20）: query_raw_items(source=telegram:Financial_Express, limit=20) = 近24h主要为QDII/ETF溢价停牌公告、个股公告、地震/地缘快讯（无新增美联储/PCE/就业/中国LPR重大数据发布）；query_raw_items(keyword="core PCE"/"Tokyo CPI"/"initial jobless claims") 返回历史/无关或旧条目，未发现草稿遗漏的14-30天内重大宏观事件。
