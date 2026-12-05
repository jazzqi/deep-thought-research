
- 美国联邦基金目标区间3.75-4.00%（2026-09-16加息后，2026-10-28维持）: query_fomc(lookback_days=120,lookahead_days=365) = 3.75-4.00%
- Fed资产负债表总规模: query_indicators(country=us,category=macro,time_range=30d) = 6,737,773 (百万美元, 2026-12-02)
- 美国10Y国债收益率当日跳水至5.0097%（非农后）: query_raw_items(keyword="debt ceiling Treasury TGA")[id:851963] = 10Y 5.0097% (2026-12-04 NY尾盘), 日内高5.1089%
- 美国财政部债务上限剩余空间: query_raw_items(keyword="debt ceiling Treasury TGA")[id:851811] = 距41.1万亿美元借款上限还差4993亿美元 (截至2026-12-03)
- Polymarket 12月加息25bp概率: query_fomc_market(days=30,source=polymarket) = 96.5% (2026-12-04)
- FOMC成员立场/转边: query_fomc_members(include_presidents=true,days=45) = committee composite +0.53 (vote +0.15/speech +0.65, n=12)


- FOMC 会议/声明/SEP/投票: query_fomc(lookback_days=120, lookahead_days=365) = 2026-09-16 target 3.75-4.00% (12-0), 2026-10-28 hold (10-2, Cook/Hammack prefer raise), 2026-12-08/09 next meeting SEP
- FOMC 成员立场/转边/记分卡: query_fomc_members(include_presidents=true, days=45, include_statements=false) = committee composite +0.5265 (vote +0.1548 / speech +0.6456, n=12 voters); Warsh hawkish->neutral -0.36 (2026-12-03); Waller dove->hawk +1.36 (2026-11-16)
- 市场隐含概率(零售事件合约): query_fomc_market(meeting=2026-12-09, days=30, source=polymarket) = 2026-12 +25bp 96.5% / hold 1.5% / +50bp 1.8%; 2027-01 +25bp 54.7% / hold 41.7% (asof 2026-12-04)
- 美国宏观日历/实际值: query_calendar_events(country=US, days=180, lookback_days=30, importance=high,medium, limit=200) = 2026-10 CPI m/m +0.4% (forecast 0.3%), core CPI m/m +0.3%; 2026-10 PCE y/y 3.8%, core PCE y/y 3.3%; 2026-11 unemployment 4.0%; 2026-11 ADP +76k; ISM mfg 55.4 / svcs 55.8
- Fed 资产负债表: query_indicators(country=us, category=macro, time_range=30d) = Fed balance sheet 6,737,773 (USD mn, 2026-12-02)
- 美国债务上限剩余空间: query_raw_items(keyword="debt ceiling Treasury TGA")[id:851811] = US Treasury says $4,993B left under $41.1T debt ceiling (2026-12-03)
- 非农后美债收益率波动: query_raw_items(keyword="debt ceiling Treasury TGA")[id:851963] = US 10Y yield fell to 5.0097% after NFP (2026-12-04)
