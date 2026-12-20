
- Fed funds target 4.00-4.25% (effective 2026-12-10), decision 2026-12-09, vote 12-0: query_fomc() = 2026-12-09 FOMC statement/SEP (federalreserve.gov)
- SEP median fed funds: 2026 4.1, 2027 4.6, 2028 4.1, 2029 3.6, longer run 3.4: query_fomc() + query_calendar_events(country=US) = Economic Forecasts median (2026-12-09)
- CPI Nov YoY 3.7% (prev 3.7, f 3.7), Core CPI YoY 2.9% (prev 2.6, f 2.9), CPI MoM -0.1% (prev 0.4, f -0.1), Core MoM 0.2% (prev 0.3, f 0.2): query_calendar_events(country=US, lookback_days=14) = 2026-12-10 releases
- PPI Nov YoY 5.7% (prev 6.5, f 5.9), Core PPI YoY 4.9% (prev 5.0, f 5.1), PPI MoM -0.1% (prev 0.3, f -0.2), Core MoM 0.4% (prev 0.3, f 0.2): query_calendar_events() = 2026-12-15
- Nonfarm payrolls (Nov change): 数据缺失（工具未返回当月NFP变动实际值）; Unemployment rate: 4.0% (openbb, 2026-11-01, stale) / query_indicators
- Avg hourly earnings: 数据缺失（工具未返回）
- JOLTS: 数据缺失（工具未返回）
- Initial claims 181k (week 2026-12-12, prev 193k), continuing 1661k (week 2026-11-28): query_calendar_events() / query_indicators
- Retail sales MoM 0.0% (Nov, prev 0.2, f 0.0), control group 0.7%: query_calendar_events() = 2026-12-16
- ISM Manufacturing/Non-manufacturing: 数据缺失（工具未返回近期实际值）；ISM PMI 48.7 (akshare, 2025-09-02, stale)
- Michigan sentiment: 51.5 (openbb, 2026-11-01, stale); inflation expectations: 数据缺失
- PCE/Core PCE: 数据缺失（工具未返回11月实际值）
- Market pricing: 10Y 4.99%, 2Y 4.81%, 2s10s 0.17%, DXY 125.16 (9d stale), VIX 20.38, HY spread 3.71%: query_indicators(country=us)
- Polymarket Jan 2027: hike 25bp 82.3%, hold 15.5%, cut 0.45%, hike 50+ 1.2% (expected +20.8bp, 1d/7d delta as returned): query_fomc_market()
- FOMC members/stances/scorecards/stance_changes_30d: query_fomc_members() (DB, 2026-12-19 asof)
- Trump/Cook/Wash headlines: query_raw_items(keyword="Fed OR FOMC")[id:900434,id:900237,id:900602,id:900908,id:900948,id:901270] 

- Fed政策利率/SEP/会议表: query_fomc(lookback_days=120,lookahead_days=365) = 2026-12-09目标区间4.00-4.25%(12-0), SEP中值2026=4.1%/2027=4.6%/长期=3.4%; 2027会议日期表
- FOMC成员立场/转边: query_fomc_members(include_presidents=true) = composite_recent +0.495 (n=12票委); Warsh/Bowman/Cook/Warsh 30天转边; 多数样本thin
- 市场隐含利率定价: query_fomc_market(meeting='',days=30) = 2027-01加息25bp 82.3%(norm, +20.8bp, 7d +8pp) 2026-12-19; 2027-03 57.9%; 2027-04维持63.9% (Polymarket, 非CME)
- 美国宏观日历实际值: query_calendar_events(country='US',lookback_days=30,importance='high,medium') = 2026-12-10 CPI YoY 3.7%/Core YoY 2.9%/Core MoM 0.2%; 2026-12-15 PPI YoY 5.7%/Core YoY 4.9%/Core MoM 0.4%; 2026-12-04 NFP -6k/失业率4.0%/时薪MoM0.2%; 2026-12-16 零售0.0%/控制组0.7%; ISM Mfg 55.4/Services 55.8
- 美债/信用/波动率快照: query_indicators(country='us',category='bond') + query_indicators(category='macro') = 10Y 4.99% (2026-12-18), 2Y 4.81%, 2s10s +0.17%, HY OAS 3.71%, IG OAS 0.99%, VIX 20.38 (2026-12-17); DXY 125.16 (2026-12-08, ⚠️过时)
- Fed资产负债表: query_openbb_by_route(path='economy/fed_balance_sheet') = 2026-12-16 总资产6,749,679 USD百万 (H.4.1)
- 10Y国债拍卖: query_calendar_events(keyword='10-Year Note Auction') = 2026-12-08 高收益率4.977% 前值5.02%, 投标倍数2.64 前值2.46 (间接投标比例缺失)


- Trump称想解雇美联储理事库克（政治施压/独立性风险）: query_raw_items(source=telegram:Financial_Express, keyword="Cook DOJ subpoena")[id:900018,id:899819,id:898858] = 2026-12-18 Trump称“想解雇”Cook；白宫内部听证会，库克拒绝出席；哈塞特称司法部民事团队提供“证据”，将提交报告，去留由特朗普决定（法律程序状态未见法院裁决/正式罢免令）
- Trump表达对Fed主席Warsh不满并施压降息: query_raw_items(source=telegram:Financial_Express, keyword="Warsh Trump Fed")[id:900434] + roundtable/fomc_member_news.md = 2026-12-18 longbridge/telegram转引Trump对Warsh未降息表示失望（口头施压，二手）
- FOMC成员言论预采集核对: read_theme_docs_tool(path=themes/fed/_history/.../roundtable/fomc_member_news.md) = 2026-12-20 02:00 UTC刷新，窗口45天；含Warsh/Cook/Bowman/Williams等二手转引条目
