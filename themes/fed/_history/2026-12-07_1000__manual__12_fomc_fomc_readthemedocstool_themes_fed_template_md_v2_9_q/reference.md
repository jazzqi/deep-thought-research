- FOMC 会议/决议/目标区间/投票: query_fomc(lookback_days=120,lookahead_days=365) = 2026-09-16 +25bp 至 3.75–4.00% (12-0); 2026-10-28 hold 3.75–4.00% (10-2, Cook/Hammack dissent prefer hike); 下次 2026-12-08/09 SEP
- FOMC 成员立场/转边/记分卡: query_fomc_members(include_presidents=true,days=45) = committee composite_recent 0.5265 (vote 0.1548 / speech 0.6456, n=12); stance_changes_30d 含 Warsh hawk->neutral(2026-12-03,medium), Waller dove->hawk(2026-11-16,high) 等
- 市场隐含利率预期(Polymarket,事件合约/零售定价): query_fomc_market(days=30) = 2026-12-08 hike25 96.997% (norm), hold 1.65%, hike50 1.05%, expected +24.7bp; dissent 0人 64.4%; liquidity ~1.1-1.4M (decision)
- 美国宏观指标快照: query_indicators(country=us,time_range=7d) = fed_funds_rate 3.88%(2026-11-01); yield_10y 5.08%(2026-12-03); yield_2y 4.86%(2026-12-03); 2s10s 0.22%(2026-12-04); core CPI index 339.9(2026-10-01,滞后); unemployment 4.0%(2026-11-01); initial_claims 181k(2026-11-28)
- 美国日历事件(含actual): query_calendar_events(country=US,days=90,lookback_days=30,importance=high,medium,limit=200) = 2026-11-10 CPI MoM actual 0.4% (prev 0.6, fc 0.3), core MoM 0.3%; 2026-11-25 PCE YoY 3.8% actual, core PCE YoY 3.3%, core MoM 0.3%; 2026-12-01 ISM Mfg 55.4 actual; 2026-12-02 ADP 76k actual; 2026-12-03 ISM Services 55.8 actual; 2026-12-04 NFP -6k actual, unemployment 4.0%, AHE YoY 3.0% MoM 0.2%; 2026-12-10 CPI/Core CPI upcoming
- FOMC/Warsh相关新闻: query_raw_items(keyword="FOMC Powell Warsh",limit=20)[id:854609] = 美债市场波动恐将加剧 交易员对美联储 2027 年利率走向分歧显著 (telegram:Financial_Express,2026-12-07)
- FOMC/Warsh相关新闻: query_raw_items(keyword="FOMC Powell Warsh",limit=20)[id:853481] = 华泰证券 12 月 FOMC 前瞻：预计将加息 25bp (telegram:Financial_Express,2026-12-06)
- FOMC/Warsh相关新闻: query_raw_items(keyword="FOMC Powell Warsh",limit=20)[id:854273] = Trump blasts Fed for 'dead' housing market... (longbridge,2026-12-06)


- Fed funds target range / votes / next meeting: query_fomc(lookback_days=120,lookahead_days=365,limit=10) = 3.75-4.00% (2026-09-16 12-0 hike25; 2026-10-28 10-2 hold, Cook/Hammack dissent prefer hike); next 2026-12-08/09 SEP
- Market implied path (Polymarket, event contract/retail pricing, not CME FedWatch/OIS): query_fomc_market(meeting=2026-12-08,days=30) = 2026-12-08 hike25 96.997% norm (exp +24.7bp), hold 1.65%, hike50 1.05%; dissent_0 64.4% (thin liquidity)
- US rates snapshot: query_indicators(category=bond,country=us,time_range=7d) = 10Y 5.08% (2026-12-03), 2Y 4.86% (2026-12-03), 2s10s +0.22% (2026-12-04) [from existing draft snapshot]
- Sentiment snapshot: query_indicators(category=sentiment,country=us,time_range=7d) = VIX 18.46 (2026-12-03), HY OAS 3.48%, IG OAS 0.93% [from existing draft snapshot]


- FOMC 会议/决议/SEP/投票: query_fomc(lookback_days=120,lookahead_days=365) = 2026-09-16 +25bp to 3.75-4.00% (12-0); 2026-10-28 hold 3.75-4.00% (10-2 Cook/Hammack prefer hike); 2026-12-08/09 SEP meeting
- FOMC 成员立场/转边/记分卡: query_fomc_members(include_presidents=true,days=45) = composite_recent 0.5265 (vote 0.1548 / speech 0.6456, n=12); stance_changes_30d: Waller dove->hawk +1.36 (2026-11-16), Bowman neutral->hawk +0.45, Jefferson neutral->hawk +0.28, Cook neutral->hawk +0.48, Warsh hawk->neutral -0.36 (2026-12-03)
- 市场隐含概率(Polymarket,事件合约/零售定价,非CME FedWatch/OIS): query_fomc_market(days=30) = 2026-12-08 hike25 96.997% norm (hold 1.65%, hike50 1.05%, expected +24.7bp); 2027-01-26 hike25 54.8% norm (hold 41.5%); liquidity ~1.1-1.4M
- 美国宏观指标: query_indicators(country=us,time_range=7d) = fed_funds_rate 3.88% (2026-11-01); 10Y 5.08% (2026-12-03); 2Y 4.86% (2026-12-03); 2s10s 0.22% (2026-12-04); unemployment 4.0% (2026-11-01); initial_claims 181k (2026-11-28); continuing claims 1.73M (2026-11-21); Fed total assets 6.74T (2026-12-02)
- 美国日历(actual/forecast): query_calendar_events(country=US,days=90,lookback_days=30,importance=high,medium,limit=200) = 2026-10 CPI MoM 0.4% (fc 0.3); core CPI MoM 0.3%; PCE YoY 3.8% core 3.3% (2026-11-25); NFP -6k (2026-12-04, fc 90k); unemployment 4.0%; AHE MoM 0.2%; ISM Mfg 55.4; ISM Services 55.8; JOLTS 7.739M; ADP 76k; 2026-12-10 Core CPI YoY fc 2.9%
- 新闻: query_raw_items(keyword="FOMC Powell Warsh",limit=20)[id:854609] = 美债市场波动恐将加剧 交易员对美联储 2027 年利率走向分歧显著 (telegram:Financial_Express,2026-12-07)
- 新闻: query_raw_items(keyword="FOMC Powell Warsh",limit=20)[id:853481] = 华泰证券 12 月 FOMC 前瞻：预计将加息 25bp (telegram:Financial_Express,2026-12-06)
- 新闻: query_raw_items(keyword="FOMC Powell Warsh",limit=20)[id:854273] = Trump blasts Fed for 'dead' housing market... (longbridge,2026-12-06)

- 反身性循环判断（12月加息共识/路径交易拥挤）: query_fomc_market(days=30) = 2026-12-08 hike25 97.0% norm, expected +24.7bp, liquidity ~$1.1-1.4M; 2027-01 hike25 54.8% norm (2026-12-06)
- 委员会立场转边/言论轴偏鹰: query_fomc_members(include_presidents=true,days=45) = composite_recent 0.5265 (vote 0.1548 / speech 0.6456, n=12); stance_changes_30d Waller dove->hawk +1.36 (2026-11-16), Warsh hawk->neutral -0.36 (2026-12-03)
- 就业边际降温与通胀粘性并存: query_calendar_events(country=US,days=90,lookback_days=30,importance=high,medium,limit=200) = NFP -6k (2026-12-04), unemployment 4.0%, core PCE YoY 3.3% (2026-11-25), CPI MoM 0.4% (2026-11-10)
