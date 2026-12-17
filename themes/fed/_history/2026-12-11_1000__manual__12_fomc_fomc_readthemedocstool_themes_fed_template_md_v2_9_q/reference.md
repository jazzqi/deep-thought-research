
- Fed funds target range 4.00-4.25% (2026-12-09 decision, effective 2026-12-10, vote 12-0, SEP median 4.1%): query_fomc(lookback_days=120,lookahead_days=365) = 2026-12-09 decision
- 2027 FOMC meeting dates (Jan/Mar/Apr/Jun/Jul/Sep/Oct/Nov): query_fomc(lookback_days=120,lookahead_days=365) = schedule list
- 2027-01-26 Polymarket pricing (hike25 62.1%, hold 35.3%, expected +15.6bp, asof 2026-12-10): query_fomc_market(meeting=2027-01-26) = market probs
- Core CPI YoY Nov actual 2.9% forecast 2.9%: query_calendar_events(country=US,importance=high,medium,lookback_days=14) = 2026-12-10
- Nonfarm payrolls Nov actual -6k, forecast 90k, prev 165k; unemployment 4.0%; avg hourly earnings mom 0.2% yoy 3.0%: query_calendar_events = 2026-12-04
- Initial claims 2026-12-05 week 193k: query_calendar_events = 2026-12-10
- PCE Oct YoY 3.8% MoM 0.7%; Core PCE YoY 3.3% MoM 0.3%: query_calendar_events = 2026-11-25 (from current draft context)
- PPI Oct YoY 6.5% prev 6.3% forecast 6.6%: query_calendar_events = 2026-11-13
- ISM Manufacturing Nov 55.4 (prev 55.5, fc 55.0); ISM Services Nov 55.8: query_calendar_events = 2026-12-01/03
- JOLTS Oct 7.739m (prev 7.523m, fc 7.45m): query_calendar_events = 2026-12-01
- Michigan sentiment Dec prelim 55.7 (prev 51.5); 1Y inflation expectations 3.5% (prev 3.7%): query_calendar_events = 2026-12-04
- Retail sales Nov (2026-12-16) forecast 0.0% prev 0.2%: query_calendar_events = upcoming
- Fed balance sheet 6,737,773 USD mn (2026-12-02): query_indicators(country=us) = fed_balance_sheet
- US 10Y 5.01%, 2Y 4.79%, 2s10s +0.22%, DXY 124.5892, VIX 21.67, HY spread 3.55%: query_indicators(country=us) = 2026-12-04/07
- FOMC member stance shifts/divergences (Warsh shift_to_neutral 2026-12-03; Waller flip_dove_to_hawk 2026-11-16 etc): query_fomc_members/read_theme_docs FOMC_MEMBERS.md
- Political pressure headline: query_raw_items(keyword="Fed OR FOMC")[id:872172] = "Trump Blames the Fed..." (2026-12-11)
- Market drop headline: query_raw_items(keyword="Fed OR FOMC")[id:872338] = "Dow plunges..." (2026-12-11)


- Trump称“美联储正在扼杀市场”: query_raw_items(keyword="Fed Powell Warsh Trump CME CME暂停 利来国际", source="telegram:Financial_Express", limit=30)[id:872142] = 美国总统特朗普：美联储正在扼杀市场。(2026-12-11 00:31:38+00:00)
- CME FedWatch 2027-01加息25bp概率71.2%: query_raw_items(keyword="Fed Powell Warsh Trump CME CME暂停 利来国际", source="telegram:Financial_Express", limit=30)[id:871870] = 美联储明年1月加息25个基点的概率为71.2%（维持不变28.8%）。(2026-12-10 22:02:42+00:00)
- CPI后CME FedWatch 2027-01加息25bp概率80.4%: query_raw_items(keyword="Fed Powell Warsh Trump CME CME暂停 利来国际", source="telegram:Financial_Express", limit=30)[id:870665] = 美国CPI公布后：美联储明年1月加息25个基点的概率为80.4%（维持不变19.6%）。(2026-12-10 14:04:43+00:00)
- 美联储加息后市场/资产反应叙事: query_raw_items(keyword="Fed Powell Warsh Trump CME CME暂停 利来国际", source="telegram:Financial_Express", limit=30)[id:872041] = 鹰派信号引发市场剧烈博弈，全球资产定价再校准。(2026-12-10 23:44:02+00:00)
- 贝森特FSOC恢复以活动为基础监管框架: query_raw_items(keyword="Fed Powell Warsh Trump CME CME暂停 利来国际", source="telegram:Financial_Express", limit=30)[id:872078] = 美国财长贝森特：FSOC恢复2019年以活动为基础方法，关注市场活动风险而非个别企业。(2026-12-11 00:00:22+00:00)
