
- FOMC会议/利率区间/投票: query_fomc(lookback_days=120,lookahead_days=365) = 2026-09-16 +25bp至3.75-4.00% (12-0), 2026-10-28 维持 (10-2, Cook/Hammack异议), 2026-12-08/09 SEP会议
- FOMC成员立场/转边/分歧: query_fomc_members(include_presidents=true,include_statements=true) = committee composite +0.53 (vote +0.15/speech +0.64, n=12); Warsh 2026-12-03 hawkish->neutral Δ-0.36; Cook 2026-11-20 neutral->hawkish Δ+0.48; Waller 2026-11-16 dovish->hawkish Δ+1.36
- 市场隐含概率: query_fomc_market(meeting=2026-12-08,source=polymarket) = hike_25 97.6% (norm, expected +24.7bp, liq~$1.09M), hold 1.35%; dissent_0 liq~$4.95k (薄流动性)
- 市场隐含路径: query_fomc_market(meeting=2027-01-26,source=polymarket) = hike_25 52.2%, hold 43.7%, expected +12.6bp
- 美国宏观日历实际值: query_calendar_events(country=US,days=14,lookback_days=45,importance=high,medium) = 2026-11-25 PCE YoY 3.8%/Core PCE YoY 3.2611%/Core PCE MoM 0.3%/GDP Q3 4.3%; 2026-12-04 NFP -6k/Unemp 4.0%/AHE MoM 0.2%; 2026-12-01 ISM Mfg 55.4; 2026-12-03 ISM Services 55.8; 2026-12-01 JOLTS 7.739M
- 市场利率/波动率快照: query_indicators(category=macro,country=us) = 10Y 5.01% (2026-12-04), 2Y 4.79% (2026-12-07), 2s10s 0.22, DXY 124.5892, VIX 21.67, HY OAS 3.55%, IG OAS 0.94% (2026-12-04)
- 政治施压/叙事噪音: query_raw_items(keyword="Fed OR FOMC",limit=10)[id:863228] = Trump urges Fed to cut rates (2026-12-09, longbridge); [id:862976] Trump urges Fed to cut rates (2026-12-09, longbridge); [id:862965] Trump urges Fed to cut rates (2026-12-09, longbridge)
