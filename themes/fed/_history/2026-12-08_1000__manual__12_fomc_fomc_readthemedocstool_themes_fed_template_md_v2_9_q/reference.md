# Reference (2026-12-08 fed roundtable)

- Fed funds target range (current): query_fomc() = 3.75–4.00% (effective 2026-10-29, FOMC statement 2026-10-28, vote 10–2; dissenters Lisa D. Cook, Beth M. Hammack preferred to raise)
- Previous meeting: query_fomc() = 2026-09-16 target 3.75–4.00%, vote 12–0, SEP median 4.1% (2026-09 SEP)
- Next meeting: query_fomc() = 2026-12-08/09 FOMC meeting (SEP meeting), decision not yet published
- Polymarket Dec 2026 decision pricing: query_fomc_market(meeting="", days=30) = hike 25bp 97.3% (norm 97.30%), hold 1.65%, hike 50bp+ 0.75%, cut 25bp 0.25%; expected +24.6bp; liquidity ~$4.1M total (2026-12-07)
- Polymarket Jan 2027 decision pricing: query_fomc_market() = hike 25bp 53.96% (norm), hold 41.86%, cut 25bp 1.61%, cut 50bp+ 0.96%, hike 50bp+ 1.61%; expected +13.4bp
- Polymarket Mar 2027 decision pricing: query_fomc_market() = hike 25bp 54.55%, hold 36.04%, cut 25bp 6.01%, cut 50bp+ 2.10%, hike 50bp+ 1.30%; expected +11.7bp
- Polymarket dissent (Dec): query_fomc_market() = 0 dissent 66.8%, 1 dissent 20.6%, 2 dissent 9.5%, 3 dissent 1.8%, 4+ 1.3% (low liquidity ~$37k total, thin)
- Committee stance (D138): query_fomc_members() = composite_recent 0.5267 (hawkish), vote_score_recent 0.1548, speech_score_recent 0.6447; n_members 12; data_quality thin 13 / ok 6
- Stance changes 30d: query_fomc_members() = Waller flip dovish->hawkish (delta +1.36, severity high, 2026-11-16, evidence longbridge id 857331 context not direct but listed); Cook neutral->hawkish (+0.48, 2026-11-20); Bowman neutral->hawkish (+0.45, 2026-11-16); Jefferson neutral->hawkish (+0.28, 2026-11-16); Warsh hawkish->neutral (-0.36, 2026-12-03); Cook hawkish->neutral (-0.26, 2026-11-16, cold start)
- US CPI YoY (index): query_indicators(country=us) = cpi_yoy_us 337.476 (openbb, 2026-10-01, 68天前, ⚠️ stale for current)
- US CPI YoY %: query_indicators(country=us) = cpi_yoy_us_pct 3.7 (akshare, 2026-09-01, ⚠️ 98天前)
- Core CPI index: query_indicators(country=us) = core_cpi 339.9 (openbb, 2026-10-01, 68天前)
- PCE YoY: query_calendar_events() = 2026-11-25 PCE YoY actual 3.8% (prev 3.6%, forecast 3.8%)
- Core PCE YoY: query_calendar_events() = 2026-11-25 Core PCE YoY actual 3.2611% (prev 3.1424%, forecast 3.2%); Core PCE MoM actual 0.3% (prev 0.3%, forecast 0.3%)
- PPI: query_indicators(country=us) = us_ppi 293.921 (openbb, 2026-10-01, 68天前) ; calendar no recent PPI MoM/YoY actual row found in returned window (data gap)
- Nonfarm payrolls: query_calendar_events() = 2026-12-04 Nov NFP actual -6k (prev 165k, forecast 90k); unemployment rate actual 4.0% (prev 4.1%, forecast 4.1%)
- Avg hourly earnings: query_calendar_events() = 2026-12-04 MoM actual 0.2% (prev 0.4%, forecast 0.3%); YoY actual 3.0% (prev 3.1%, forecast 3.0%)
- JOLTS: query_calendar_events() = 2026-12-01 JOLTS openings actual 7.739M (prev 7.523M, forecast 7.45M)
- Initial claims: query_calendar_events() = 2026-12-03 week initial claims actual 181k (prev 189k, forecast 195k); query_indicators initial_claims 181000 (2026-11-28)
- Continuing claims: query_indicators(country=us) = continuing_claims 1,730,000 (openbb, 2026-11-21, 17天前); calendar 2026-11-25 continued claims actual 1.697M
- Retail sales: query_calendar_events() = 2026-11-16? not in returned window; next 2026-12-16 Nov retail sales MoM prev 0.2% forecast missing actual pending (data gap for latest actual)
- ISM Manufacturing: query_calendar_events() = 2026-12-01 actual 55.4 (prev 55.5, forecast 55.0)
- ISM Non-manufacturing: query_calendar_events() = 2026-12-03 actual 55.8 (prev 54.5, forecast 54.5/54.6)
- Michigan sentiment: query_calendar_events() = 2026-12-04 prelim sentiment actual 55.7 (prev 51.5, forecast 53.0); 1y inflation expectations actual 3.5% (prev 3.7%)
- GDP: query_calendar_events() = 2026-11-25 Q3 real GDP annualized revised actual 4.3% (prev 3.4%, forecast 3.5%); GDP price index revised 1.9%
- Rates/market: query_indicators(country=us) = fed_funds_rate 3.88 (2026-11-01), 2Y 4.86%, 10Y 5.08%, 2s10s 0.22% (2026-12-04), DXY 123.9881 (2026-11-27, ⚠️), VIX 18.46 (2026-12-03), HY spread 3.48%, IG spread 0.93%
- Fed balance sheet: query_indicators(country=us) = 6,737,773 (2026-12-02, millions USD)
- FOMC member news precollected: read_theme_docs_tool(path="themes/fed/_history/.../roundtable/fomc_member_news.md") (2026-12-08 refresh, 45d window)
- FactPack anchor: FedWatch 9月 维持59.9% / 加息40.1% / 降息0.0% (CME FedWatch 2026-08-26) — stale relative to Dec meeting; used as anchor reference only

- 政策利率/会议/SEP日历: query_fomc(lookback_days=120,lookahead_days=365) = FF 3.75-4.00%（2026-10-29生效）；2026-10-28 维持 10-2（Cook/Hammack倾向加息）；2026-12-08/09 SEP会议
- FOMC成员立场/转边/记分卡: query_fomc_members(include_presidents=true,include_statements=true) = committee +0.527（vote +0.155/speech +0.645,n=12票委）；30天转边 Waller dove->hawk +1.36(2026-11-16), Cook neutral->hawk +0.48, Bowman neutral->hawk +0.45, Jefferson neutral->hawk +0.28, Warsh hawk->neutral -0.36(2026-12-03)
- 市场定价(事件合约): query_fomc_market(meeting=2026-12-08,source=polymarket) = +25bp 97.3% norm, hold 1.65%, +50bp 0.75%, cut 0.30%, implied +24.6bp (asof 2026-12-07); dissent_0 66.8% (thin liquidity)
- 宏观日历/实际值: query_calendar_events(country=US,days=180,lookback_days=45,importance=high,medium) = 核心PCE 3.3% y/y (2025-10,2026-11-25); PCE 3.8%; CPI m/m 0.4% (2026-10,2026-11-10); NFP -6k (2026-11,2026-12-04); 失业率4.0%; AHE m/m 0.2%; JOLTS 7.739m; ISM Mfg 55.4 / Svcs 55.8
- 市场指标: query_indicators(category=macro,country=us) = 10Y 5.08% (2026-12-03); 2Y 4.86% (2026-12-04); 2s10s +0.22%; HY OAS 3.48%; IG OAS 0.93%; DXY 123.99 (2026-11-27, stale); Fed assets 6.74T (2026-12-02)
- 成员言论预采集索引: 系统注入（Financial_Express/longbridge 标题索引，2026-11-10至2026-12-07）= Waller主张50bp/通胀走错方向; Williams不排除连续加息; Musalem称或需再加息4次; Goolsbee警告通胀过高/AI过热; Schmid称通胀过热需更多行动; Collins称稳步渐进加息; Daly称谨慎渐进加息; Barkin称方向明确但节奏需谨慎


- FOMC成员立场/转边/记分卡: query_fomc_members(include_presidents=true) = committee composite_recent 0.527 (vote 0.155 / speech 0.645, n=12 voters), 30d shifts: Waller dove->hawk +1.36 (2026-11-16, high), Cook neutral->hawk +0.48 (2026-11-20), Bowman neutral->hawk +0.45 (2026-11-16), Jefferson neutral->hawk +0.28 (2026-11-16), Warsh hawk->neutral -0.36 (2026-12-03) (2026-12-08)
- FOMC会议/政策基准: query_fomc() = target 3.75-4.00% (effective 2026-10-29), 2026-10-28 hold 10-2 (Cook/Hammack prefer raise), next 2026-12-08/09 SEP meeting (2026-12-08)
- 市场定价(Polymarket, 零售事件合约): query_fomc_market(meeting=2026-12-08) = hike_25bp 97.3% norm (prob 0.9735), hold 1.65%, hike_50bp+ 0.75%, cut 0.30%, expected +24.6bp; dissent_0 66.8% (thin liquidity) (asof 2026-12-07)
- 宏观日历/数据: query_calendar_events(country=US, days=180, importance=high,medium) = Core PCE 3.3% y/y (2025-10, actual 2026-11-25), PCE 3.8%; NFP -6k (2026-11, 2026-12-04), Unemp 4.0%, AHE 0.2% m/m; CPI m/m 0.4% (2026-10, 2026-11-10) vs 0.3% forecast; ISM Mfg 55.4, Services 55.8; Michigan 1y inflation 3.5% (2026-12 prelim)
- 利率/金融条件: query_indicators() = US10Y 5.08% (2026-12-03), US2Y 4.86% (2026-12-04), 2s10s +0.22%; HY OAS 3.48%, IG OAS 0.93% (2026-12-03); DXY 123.99 (2026-11-27, stale); VIX 18.46 (2026-12-04); Fed assets 6,737,773M USD (2026-12-02)
- 成员言论索引: themes/fed/_history/2026-12-08_1000__manual__12_fomc_fomc_readthemedocstool_themes_fed_template_md_v2_9_q/roundtable/fomc_member_news.md (pre-collected, 2026-12-08 refresh; used for cross-check, no new raw_item ids rescored)


- 2026-12-08 FOMC会议市场定价（加息25bp 97.3%, 维持1.65%, +50bp 0.75%, 预期+24.6bp, asof 2026-12-07）: query_fomc_market(meeting=2026-12-08, days=30, source=polymarket)
- 2026-12-08 FOMC异议合约（0人66.8% norm, 流动性薄）: query_fomc_market(meeting=2026-12-08, days=30, source=polymarket)
- 美国10Y/2Y/2s10s/HY OAS/IG OAS/VIX/DXY/Fed资产负债表（2026-12-02~04）: query_indicators(country=us, time_range=7d, limit=20)
- Fed政策基准/会议日历（2026-10-28维持3.75-4.00%，10-2；下次2026-12-08/09 SEP）: query_fomc(lookback_days=120, lookahead_days=365)
- FOMC成员立场/转边/委员会综合（composite +0.527, vote +0.155, speech +0.645, n=12）: query_fomc_members(include_presidents=true, include_statements=true)
- 市场叙事“12月加息已成定局/关注点转向点阵图”（2026-12-08）: query_raw_items(keyword="Fed Powell FOMC", limit=20)[id:858862,id:858860,id:858786,id:858991]
- 特朗普称若美联储加息将不满（2026-12-08，政治施压噪音）: query_raw_items(keyword="Fed Powell FOMC", limit=20)[id:858873,id:858848]
