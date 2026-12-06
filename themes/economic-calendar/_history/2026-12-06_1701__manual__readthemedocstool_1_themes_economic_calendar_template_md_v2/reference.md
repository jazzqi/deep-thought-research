# Reference (2026-12-07__2026-12-13 forecast round 1, lead ackman)

## 数据来源
- 日历事件: query_calendar_events(days=14, lookback_days=0, importance='high,medium', country=None) = 200条返回/409条匹配（2026-12-06~2026-12-20窗口）
- FOMC日历: query_fomc(lookback_days=30, lookahead_days=60) = 下一次会议 2026-12-08~09 (December 2026), SEP会议=True, 无决议/声明文本
- FOMC市场定价: query_fomc_market(meeting='2026-12-09', days=14, source='polymarket') = meetings=[]（无返回数据）
- 美国宏观指标: query_indicators(category='macro', time_range='7d', limit=30, country='us') = 7指标23快照；cpi_yoy_us 337.476 (2026-10-01, 66天前); core_cpi 339.9 (2026-10-01); us_ppi 293.921 (2026-10-01); fed_balance_sheet 6737773.0 (2026-12-02); consumer_confidence_us 48.0 (2026-10-01); gdp 33056.203 (2026-07-01, ⚠️158天前); cpi_yoy_us_pct 3.7 (2026-09-01, ⚠️96天前)
- 中国宏观指标: query_indicators(category='macro', time_range='7d', limit=30, country='china') = cn_exports 430002000000.0 (2026-09-01, ⚠️96天前); cn_imports 291540400000.0 (2026-09-01, ⚠️96天前)
- 行情快照: market_quote(symbols=['AAPL.US']) = AAPL 345.87 (-0.28%, 2026-12-06时点查询)；其他资产（10Y/2Y/DXY/SP500/Brent/Gold/USDCNH）本轮无实时行情工具返回，需写作时显式标注缺失/使用代理
- 背景文档: read_skill('shared/us-macro-backdrop.md')（更新 2026-12-01，维护者 nick_timiraos）；read_skill('shared/cn-macro-backdrop.md')（更新 2026-11-30，维护者 zhou_jintao）
- 上周forecast承接: themes/economic-calendar/2026-11-30__2026-12-06/forecast.md（存在）；上周recap themes/economic-calendar/2026-11-30__2026-12-06/recap.md 不存在（ReadThemeDocsTool返回文件不存在）
- FactPack锚点: FedWatch 9月 维持59.9% / 加息40.1% / 降息0.0% (CME FedWatch 2026-08-26) — 与本周12月FOMC无直接冲突，但为系统锚点需保留

## 关键缺口
- US 10Y/2Y Treasury yield、DXY、Brent、Gold、USDCNH、S&P500 实时水平：本轮工具未返回可靠现值（query_indicators无对应fresh series；market_quote仅测AAPL）。报告需标注⚠️缺实时行情。
- 11月美国核心CPI同比（12-10发布）日历有forecast 2.9但previous/actual缺失；11月非农/失业率/零售销售等12月中旬关键数据在本14天窗口内但部分缺共识。
- 中国11月CPI/PPI/社融/M2等日历条目多缺forecast/actual；存在口径冲突风险（见cn-macro-backdrop §1/§5）。
- 上周recap缺失：无法逐条承接观察清单与成绩单校准，只能基于上周forecast与backdrop做保守承接。

- US FOMC meeting (Dec 2026, SEP): query_fomc(lookback_days=60,lookahead_days=120) = 2026-12-08/09, sep_meeting=true, has_decision=false
- US FOMC market pricing (Dec 2026): query_fomc_market(meeting=2026-12-08,days=14) = hike_25 96.89% (norm), hold 1.46%, expected +24.6bp, asof 2026-12-05
- US calendar events (high/medium): query_calendar_events(days=7,lookback_days=3,importance=high,medium,country=US) = 2026-12-10 13:30:00Z Initial Claims forecast 19.3 prev 18.1; 2026-12-10 13:30:00Z Core CPI YoY forecast 2.9 prev missing; 2026-12-08 18:00:00Z 10Y auction prev 5.02 forecast missing
- China calendar events (high/medium): query_calendar_events(days=7,lookback_days=3,importance=high,medium,country=CN) = 2026-12-09 01:30:00Z CPI YoY prev 0.7 forecast missing; 2026-12-09 01:30:00Z PPI YoY prev 5.7 forecast missing; 2026-12-07/08 financial data releases (M2/loans/social financing) forecasts missing, duplicate/overlapping entries
- US yields: query_indicators(country=us,macro,7d) = 10Y 5.08% (2026-12-03), 2Y 4.86% (2026-12-03), 2s10s +0.22% (2026-12-04), fed_balance_sheet 6,737,773 (2026-12-02)
- US equities: market_quote(['SPY.US','QQQ.US']) = SPY 728.08 (-1.50%, prev 739.18, 2026-12-06); QQQ 654.41 (-2.64%, prev 672.16, 2026-12-06)
- Recent US labor context: query_calendar_events(US) = 2026-12-04 Nonfarm Payrolls actual -0.6万 vs forecast 9.0万 prev 16.5万; Unemployment rate actual 4.0% vs forecast 4.1% prev 4.1% (2026-12-04 13:30:00Z)


- 2026-12-08 FOMC meeting (Dec 2026, SEP meeting, no decision yet): query_fomc(lookback_days=120,lookahead_days=60) = meeting_start 2026-12-08, meeting_end 2026-12-09, sep_meeting=true, target_range pending
- 2026-10-28 FOMC target range: query_fomc(...) = 3.75–4.00% (effective 2026-10-29, vote 10–2, dissent Cook/Hammack prefer raise)
- 2026-09-16 FOMC SEP median fed funds: query_fomc(...) = 4.1% (SEP 2026-09-16)
- Polymarket 2026-12-08 meeting pricing (asof 2026-12-05): query_fomc_market(meeting=2026-12-08,days=30) = hike_25 96.89% (norm), hold 1.46%, hike_50+ 1.16%, cut_25 0.35%, cut_50+ 0.15%, expected +24.6bp; dissent_0 67.38%
- US 10Y Treasury yield: query_indicators/openbb context in draft = 5.08% (2026-12-03)
- US 2Y Treasury yield: query_indicators/openbb context in draft = 4.86% (2026-12-03)
- 2s10s spread: query_indicators/openbb context in draft = +0.22% (2026-12-04)
- Fed balance sheet: query_indicators(country=us,macro,7d) = 6,737,773 (2026-12-02, millions USD)
- SPY price: market_quote (draft) = 728.08 (-1.50%, 2026-12-06)
- QQQ price: market_quote (draft) = 654.41 (-2.64%, 2026-12-06)
- US Nov core CPI (forecast): query_calendar_events(days=10,lookback_days=7,importance=high,medium) = 2026-12-10 13:30:00+00:00, forecast 2.9%, previous missing
- US initial jobless claims (week to 2026-12-05): query_calendar_events(...) = 2026-12-10 13:30:00+00:00, forecast 19.3万人, previous 18.1万人
- US FOMC meeting event: query_calendar_events(...) = 2026-12-08 00:00:00+00:00, US, high
- China Nov CPI/PPI: query_calendar_events(...) = 2026-12-09 01:30:00+00:00 CPI previous 0.7% forecast missing; PPI previous 5.7% forecast missing (from draft/calendar context)
- China financial data window: query_calendar_events(...) = M2/新增贷款/社融条目 2026-12-07~08, previous M2 7.1%, 1-10月新增贷款 114,200亿人民币, 1-10月社融 286,100亿人民币, forecasts missing
- US 10Y auction: query_calendar_events/draft context = 2026-12-08 18:00:00+00:00, previous 5.02%, forecast missing
- RBA rate decision: query_calendar_events(...) = 2026-12-08 03:30:00+00:00, previous 4.85%, forecast 4.85%
- RBNZ official cash rate: query_calendar_events(...) = 2026-12-09 01:00:00+00:00, previous 2.75%, forecast 3.0%
- BoC policy rate: query_calendar_events(...) = 2026-12-09 14:45:00+00:00, previous 2.5%, forecast 2.75%


- JP calendar (high/medium, 14d): query_calendar_events(days=14,lookback_days=0,importance='high,medium',country='JP') = 38 events; includes 2026-12-07 Q3 GDP final, 2026-12-09 PPI, 2026-12-13 Tankan, 2026-12-18 BOJ rate decision (prev 1.25%, forecast missing)
- EU calendar (high/medium, 14d): query_calendar_events(days=14,lookback_days=0,importance='high,medium',country='EU') = 18 events; includes 2026-12-07 Q3 GDP final, 2026-12-16 PMIs, 2026-12-17 ECB rates (prev main refi 2.65/deposit 2.5/marginal 2.9, forecast missing)
- US calendar (high/medium, 14d): query_calendar_events(days=14,lookback_days=0,importance='high,medium',country='US') = 150 matched; includes 2026-12-13 hearing on Trump move to remove Fed Governor Cook (high), 2026-12-10 Fed blackout ends/Goolsbee & Waller speeches (high), 2026-12-09 FOMC decision forecasts upper 4.25/lower 4.0 (medium entries)
- Raw news check (FOMC/Powell/SEP): query_raw_items(keyword='FOMC Powell SEP', limit=20) = 20 items returned; mostly unrelated/noise for this window (HTSC FOMC preview item present but not used as primary source)
- Raw news check (ECB/Lagarde/BOJ/Ueda): query_raw_items(keyword='ECB Lagarde BOJ Ueda', limit=20) = query timeout/error (no result)


- 近期新闻核验（FOMC/CPI/中国通胀）: query_raw_items(source='telegram:Financial_Express', keyword='FOMC', limit=15) = 未见FOMC决议/SEP实际发布（会议未开）；[id:853481] 华泰证券前瞻预计12月FOMC加息25bp（2026-12-06）与草稿基准一致
- 近期新闻核验（Powell/Fed rate hike）: query_raw_items(keyword='Powell Fed rate hike', limit=15) = 近期条目多为旧闻/背景（11月），无与2026-12-08会议冲突的新决议信息
- 近期新闻核验（中国CPI/PPI/信贷）: query_raw_items(keyword='China CPI PPI credit loan M2', limit=20) = 工具超时未返回；另扫telegram:Financial_Express近30条未见中国11月CPI/PPI/金融数据实际发布
