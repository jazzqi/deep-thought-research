# Reference (data provenance)
- FactPack anchor: FedWatch 9月 维持59.9% / 加息40.1% / 降息0.0% (CME FedWatch 2026-08-26) [FactPack provided]
- query_calendar_events(days=14, lookback_days=0, limit=200) = 200 events returned (total_matched 980), window 2026-12-27 to 2027-01-08; key highs: US FOMC minutes 2026-12-30 19:00 UTC, US initial claims 2026-12-31 13:30 UTC prev 18.1 forecast 19.0, KR CPI YoY 2026-12-30 23:00 UTC prev 2.8 forecast 2.7, KR exports 2027-01-01 prev 100.2 forecast 89.0, US ISM mfg 2027-01-05 prev 55.4 forecast 55.0, US unemployment 2027-01-08 prev 4.0 forecast 4.1, CN CPI YoY 2027-01-06 prev 0.6, CN PPI YoY 2027-01-06 prev 5.3, EU mfg PMI 2027-01-04 prev 52.1 forecast 52.1.
- query_indicators(time_range='7d', limit=30) = US 10Y 5.02% (2026-12-22, 5d ago), US 2Y 4.85% (2026-12-22), 2s10s 0.19 (2026-12-24), DXY 125.8799 (2026-12-18, ⚠️9d stale), WTI crude 86.64 (2026-12-22), VIX 15.68 (2026-12-23), HY spread 3.55 (2026-12-23), IG spread 0.96 (2026-12-23), initial claims 181k (2026-12-19), continuing claims 1.652m (2026-12-12), US CPI YoY index 337.196 (2026-11-01, stale), core CPI 340.732 (2026-11-01), fed funds 3.88% (2026-11), CN CPI YoY 0.6 (2026-11), CN PPI YoY 5.3 (2026-11), CN 10Y 1.5497% (2026-12-25), CN 2Y 1.121% (2026-12-25), USD/CNY 6.6809.
- market_quote(['SPY.US','QQQ.US']) = SPY 740.23 prev 734.44 (+0.79%, 2026-12-27), QQQ 680.84 prev 677.26 (+0.53%, 2026-12-27).
- binance_get_price('BTCUSDT') = tool error (unavailable at time of query); BTC not included in snapshot.
- read_theme_docs_tool('themes/2026-12-21__2026-12-27/recap.md') = prior week recap used for carry-forward (PCE official confirmation gap, FOMC minutes, jobless claims, China industrial profits/credit, BOJ follow-up, KR full-month exports, US chip export control bill, geopolitics).
- read_theme_docs_tool('themes/economic-calendar/template.md') and ('themes/WRITING_GUIDE.md') = structure/format rules loaded.

- SPY.US quote: market_quote(symbols=["SPY.US","QQQ.US"]) = 740.23 prev 734.44 (+0.79%), 2026-12-27
- QQQ.US quote: market_quote(symbols=["SPY.US","QQQ.US"]) = 680.84 prev 677.26 (+0.53%), 2026-12-27
- FOMC decision 2026-12-09: query_fomc(lookback_days=120,lookahead_days=365) = target 4.00–4.25%, vote 12-0, SEP median 4.1%, effective 2026-12-10
- FOMC decision 2026-10-28: query_fomc(...) = target 3.75–4.00%, vote 10-2 (Cook/Hammack prefer raise), effective 2026-10-29
- Polymarket Fed odds: query_fomc_market(days=30) asof 2026-12-26 = 2027-01-26 hike25 87.8% (norm), hold 10.4%, expected +22bp; 2027-03-16 hike25 61.1%, hold 33.8%, expected +14.4bp
- US CPI YoY: query_indicators(category=macro,country=us,time_range=7d) = 3.7% (akshare, 2026-11-01, 56天前, stale)
- US core CPI index: query_indicators(category=macro,country=us) = 340.732 (openbb, 2026-11-01, 56天前, stale)
- US consumer confidence: query_indicators(category=macro,country=us) = 51.5 (openbb, 2026-11-01, 56天前)
- Fed balance sheet: query_indicators(category=macro,country=us) = 6,749,679 (openbb, 2026-12-16)
- Calendar events: query_calendar_events(days=7,lookback_days=0,importance=high,medium,limit=200) = 132 events returned (2026-12-27 to 2027-01-03 window)
- CN macro snapshot: query_indicators(category=macro,country=china,time_range=7d) = cn_imports 306,729,700,000 (openbb 2026-11-01); cn_exports stale (2026-09-01)
- 12月FOMC会议纪要: query_calendar_events = 2026-12-30T19:00:00Z, US, high, previous/forecast N/A
- US initial claims: query_calendar_events = 2026-12-31T13:30:00Z, US, high, previous 18.1万人, forecast 19.0万人
- US continuing claims: query_calendar_events = 2026-12-31T13:30:00Z, US, medium, previous 165.2万人, forecast N/A
- China official manufacturing PMI: query_calendar_events = 2026-12-31T01:30:00Z, CN, medium, previous 49.4, forecast N/A
- China official non-manufacturing PMI: query_calendar_events = 2026-12-31T01:30:00Z, CN, medium, previous 49.7, forecast N/A
- Korea exports YoY: query_calendar_events = 2027-01-01T00:00:00Z, KR, high, previous 100.2%, forecast 89.0%
- Korea CPI YoY: query_calendar_events = 2026-12-30T23:00:00Z, KR, high, previous 2.8%, forecast 2.7%

- FOMC 12/9 decision (rate 4.00-4.25%, vote 12-0, SEP median 4.1%): query_fomc(lookback_days=120,lookahead_days=365) = 2026-12-09 decision
- Next FOMC meeting: query_fomc() = 2027-01-26/27, no SEP
- Market pricing Jan 2027 FOMC: query_fomc_market(meeting='',days=30) = hike 25bp 87.8% (norm), hold 10.4%, expected +22bp (asof 2026-12-26)
- Market pricing Mar 2027: query_fomc_market() = hike 25bp 61.1%, hold 33.8%, expected +14.4bp
- FOMC members stance (Warsh/Waller/Cook/Hammack/Powell): query_fomc_members(member='Powell,Warsh,Waller,Cook,Hammack',days=30) = Warsh hawkish 0.59, Waller hawkish 0.68, Cook hawkish 0.41, Hammack hawkish 0.74, Powell unclear
- US macro indicators (stale): query_indicators(country='us',category='macro') = CPI YoY 3.7% (2026-11-01, stale 56d), core CPI 340.732, Fed balance sheet 6.75T (2026-12-16), GDP 33067.8 (2026-07-01 stale 179d)
- China macro indicators (stale): query_indicators(country='china',category='macro') = exports 430B (2026-09-01 stale 117d), imports 306.7B (2026-11-01)
- Calendar events: query_calendar_events(days=14,lookback_days=7,importance='high,medium') = FOMC minutes 2026-12-30 19:00 UTC, US initial claims 2026-12-31 13:30 UTC (prev 18.1, fcast 19.0), KR CPI 2026-12-30 23:00 UTC, KR exports 2027-01-01 00:00 UTC etc.
- Market snapshot: market_quote(['SPY.US','QQQ.US']) = SPY 740.23 (+0.79%), QQQ 680.84 (+0.53%) (2026-12-27)
- Raw news: query_raw_items(keyword='Fed OR CPI OR payrolls OR PMI OR inflation') [id:920380] FOMC minutes/cross-year macro outlook; [id:920337] BOK removes "may continue to hike"; [id:920248] corporate pricing inertia pushes inflation; [id:919922] Capital Economics on gold/Fed hawkish pressure.

- SPY 报价（单点）: market_quote(symbols=["SPY.US"]) = 740.23 (2026-12-27)
- 经济日历（前后7天，高/中重要性）: query_calendar_events(days=7, lookback_days=7, importance="high,medium", limit=200) = 返回窗口内事件（含12/30 FOMC纪要、12/31美国初请、12/30韩国CPI、1/1韩国出口等）
- FOMC 会议/决议: query_fomc(lookback_days=30, lookahead_days=120, limit=10) = 2026-12-09加息至4.00–4.25%（12-0），SEP中位数4.1%，下次会议2027-01-26/27
- Polymarket FOMC 市场定价: query_fomc_market(meeting="2027-01-27", days=30, source="polymarket") = 未返回结构化会议明细（仅说明为零售事件合约定价）
- 美国11月CPI/核心CPI/非农（背景记忆校验点，未本次重拉原始序列）: query_indicators 既有记忆（2026-12-09/10）= CPI同比3.7%，核心CPI同比2.9%，非农-6万（需后续以官方序列复核）

- 2027-01-26 FOMC 加息25bp市场共识（定性，高概率）/会议信息: query_fomc(lookback_days=120,lookahead_days=365) = 2026-12-09 FOMC target 4.00-4.25%, SEP median 4.1%; next meeting 2027-01-26
- 2027-01-27再加息概率明细缺失: query_fomc_market(meeting="2027-01-27",days=30,source="polymarket") = meetings=[]
- US calendar events (2026-12-25~2027-01-01 window): query_calendar_events(days=7,lookback_days=2,importance="high,medium",country="US") = FOMC minutes 2026-12-30 19:00 UTC (high); Initial claims 2026-12-31 13:30 UTC prev 18.1 forecast 19.0 (high); Continuing claims prev 165.2 (medium); S&P/CS 20-city YoY prev 2.56 forecast 2.4 (medium); Chicago PMI prev 57.4 forecast 56.0 (medium)
- CN calendar events (2026-12-25~2027-01-01 window): query_calendar_events(days=7,lookback_days=2,importance="high,medium",country="CN") = NPCSC meeting 12/28-12/31 (high); Industrial profits Nov YTD prev 16.0 / Nov single-month prev 20.1 (high/medium); Official manufacturing PMI prev 49.4 (medium, 2026-12-31); Non-mfg PMI prev 49.7 (medium); RatingDog PMI prev 51.6 (medium, 2027-01-01)
- US macro snapshot: query_indicators(category="macro",time_range="7d",limit=20,country="us") = CPI YoY 3.7 (2026-11-01, stale>90d flag in tool); core CPI index 340.732 (2026-11-01); PPI 290.869 (2026-11-01); Fed balance sheet 6,749,679 (2026-12-16); GDP 33,067.806 (2026-07-01, stale)
- Equity proxy: market_quote(symbols=["SPY.US"]) = SPY 740.23 (2026-12-27)
- Macro backdrop context: read_skill("shared/us-macro-backdrop.md") = 2026-12-09 +25bp to 4.00-4.25%, 12-0 vote, SEP median 4.1% (2026-12-09)
- News scan: query_raw_items(keyword="FOMC minutes",limit=10) = [id:920380] BlockBeats macro outlook mentions FOMC minutes / PCE / rate bets (2026-12-27) (used as context only)


- Polymarket 2027-01-26 FOMC meeting pricing (cross-check): query_fomc_market(meeting="",days=30,source="polymarket") = hike25 87.8412% (norm), hold 10.4218%, cut25 0.3474%, hike50+ 0.8437%, cut50+ 0.5459%, expected +22.0bp; asof 2026-12-26 (review by ackman)
- Recent macro/news scan (no new breaking macro event overriding draft): query_raw_items(source="telegram:Financial_Express",limit=20) = mostly ETF premium/公司公告/国内杂讯 (2026-12-27); query_raw_items(keyword="FOMC OR Fed OR Powell",limit=15) includes [id:920380] cross-year macro outlook mentions FOMC minutes/PCE/rate bets, [id:920248] pricing inertia inflation/Fed dilemma (2026-12-27) 
