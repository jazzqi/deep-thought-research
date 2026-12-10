
- 联邦基金目标区间 4.00–4.25%: query_fomc() = 2026-12-09 决议（+25bp），生效 2026-12-10，vote 12-0；上次 2026-10-28 维持 3.75–4.00%（10-2，Cook/Hammack 主张加息）
- SEP 中位数（2026年末）4.1%: query_fomc() = 2026-09-16 SEP median 4.1；2026-12-09 SEP meeting has projection_url (median 未在字段直接返回，需人工确认)
- FOMC 下次会议: query_fomc() = 2027-01-26/27（无SEP标记）；后续 2027-03-16/17, 2027-04-27/28, 2027-06-08/09, 2027-07-27/28, 2027-09-14/15, 2027-10-26/27, 2027-11-16/17
- Polymarket 2027-01-26 定价: query_fomc_market() = 加息25bp 66.6%(norm) / 维持30.6% / 降息25bp 0.75% / 降息50bp+0.70% / 加息50bp+1.35%；expected_bps +16.8；1d +14.5pp toward hike25（流动性中等）
- Polymarket 异议(2027-01-26): query_fomc_market() = 0人57.3%/1人26.5%/2人4.5%/3人7.5%/4+4.3%（流动性薄，thin）
- 核心PCE 2026-10: query_calendar_events() = 同比 3.2611%（prev 3.14, fcst 3.2），环比 0.3%（2026-11-25 发布）
- PCE 同比 2026-10: query_calendar_events() = 3.8%（prev 3.6, fcst 3.8，2026-11-25）
- 非农 2026-11: query_calendar_events() = -6k（prev 165k, fcst 90k）；失业率 4.0%（prev 4.1, fcst 4.1）；时薪同比 3.0%/环比 0.2%（2026-12-04）
- JOLTS 2026-10: query_calendar_events() = 7.739M（prev 7.523M, fcst 7.45M，2026-12-01）
- 初请 11/28当周: query_calendar_events() = 181k（prev 189k, fcst 195k）；续请 11/21当周 1.73M（prev 1.697M, fcst 1.72M）
- ISM 2026-11: query_calendar_events() = 制造业 55.4（prev 55.5, fcst 55.0）；非制造业 55.8（prev 54.5, fcst 54.6）；制造业价格支付 70.2（prev 75.2）
- 零售销售 2026-10: query_calendar_events() = 0.2%（prev 0.5, fcst 0.2，2026-11-20）；11月零售待发布 2026-12-16（fcst 0.0）
- CPI 2026-11（核心同比）: query_calendar_events() = 2026-12-10 13:30Z 待发布，forecast 2.9，previous/actual 缺失（⚠️ 前值未返回）
- GDP Q3 2026 二次/终值: query_calendar_events() = 年化 4.3%（prev 3.4, fcst 3.5，2026-11-25）；终值 2026-12-23 待发布
- 市场快照: query_indicators(country=us) = 10Y 5.01%, 2Y 4.79%, 2s10s 0.22%, DXY 124.5892, VIX 21.67, HY OAS 3.55%, Corp OAS 0.94%, Fed BS 6.738T（2026-12-02/04）；fed_funds_rate 指标 3.88%（2026-11-01，⚠️ 滞后）
- FOMC 成员立场: query_fomc_members() = 委员会综合 +0.53（投票+0.15/言论+0.64, n=12）；转边 Warsh 2026-12-03 hawkish→neutral Δ-0.36 medium；Cook 2026-11-20 neutral→hawkish Δ+0.48；Waller 2026-11-16 dovish→hawkish Δ+1.36 high。多名成员样本薄（lean_status thin）。
- FOMC 成员新闻预采集: read_theme_docs_tool(path=roundtable/fomc_member_news.md) = Warsh 12/9 发布会要点（“再撤回一部分宽松”、不提供前瞻指引、2027改沟通）；Waller 称通胀过高/关注AI；Bowman/Jefferson/Musalem 等鹰派表态。 


- 联邦基金目标区间/决议: query_fomc(lookback_days=120,lookahead_days=365,limit=20,force_refresh=false) = 2026-12-09 加息至4.00–4.25% (12-0, effective 2026-12-10, SEP median 4.1%); 2026-10-28 3.75–4.00% (10-2)
- 市场加息定价: query_fomc_market(meeting="",days=30,source="polymarket") = 2027-01 加息25bp 66.63%(norm), 维持30.56%, 期望+16.8bp, Δ1d +14.5pp (2026-12-09 asof)
- 宏观日历实际值: query_calendar_events(country=US,days=45,lookback_days=14,importance=high,medium,limit=120) = 2026-11 NFP -6k (forecast 90k), 失业率4.0%, AHE +0.2% m/m; 核心PCE 3.3% (2026-11-25); ISM mfg 55.4 svc 55.8; JOLTS 7.739m
- 利率/美元/波动率/信用利差: query_indicators(country=us,time_range=7d,limit=30) = 10Y 5.01% (2026-12-04), 2Y 4.79%, 2s10s 0.22% (2026-12-07), DXY 124.5892, VIX 21.67, HY OAS 3.55%, IG OAS 0.94%, Fed balance sheet 6737773m (2026-12-02)
- FOMC成员立场/转边: query_fomc_members() / read_theme_docs_tool(themes/fed/FOMC_MEMBERS.md) = committee composite_recent +0.479 (vote +0.192, speech +0.530, n=2 ok); Waller dove->hawk Δ+1.36 2026-11-16; Warsh hawk->neutral Δ-0.36 2026-12-03

- 2027-01/03/04 FOMC 定价（hike25/hold/expected bps/delta/liquidity）: query_fomc_market(meeting="",days=30,source=polymarket) = 2027-01 hike25 66.633%(+14.5pp 1d, liq 87565.77) hold 30.561%(-13pp) exp +16.8bp; 2027-03 hike25 61.881% exp +14.7bp; 2027-04 hold 63.83% exp +3.8bp; dissent_0 57.32% (liq 2908)
- 2026-12-10 待发布数据（核心CPI/初请等）: query_calendar_events(country=US,days=7,lookback_days=2,importance=high,medium,limit=120) = 11月核心CPI同比 forecast 2.9 actual 缺失; 11月CPI环比 forecast -0.1 prev 0.4; 11月核心CPI环比 forecast 0.2 prev 0.3; 12/05当周初请 forecast 19.2 prev 18.1 actual 缺失; 11月零售环比 12-16 forecast 0.0
- 2026-12-08/09 实际值（单位劳动力成本/生产力/贸易帐/成屋销售）: query_calendar_events(...) = 非农单位劳动力成本Q3终值 -2.0%(prev -0.7, fc -1.5); 生产力终值 4.9%(prev 3.6, fc 4.5); 10月贸易帐 -1203亿美元(prev -1050, fc -1195); 11月成屋销售 349万户(prev 375, fc 365)
- FOMC 决议/成员/SEP: query_fomc(lookback_days=120,lookahead_days=365) + query_fomc_members() = 2026-12-09 +25bp 至4.00-4.25% 12-0，SEP中值4.1%；委员会综合+0.479（vote+0.192/speech+0.53,n=2）；转边Waller鸽转鹰Δ+1.36等
- 市场快照: query_indicators(country=us,time_range=7d,limit=30) = 10Y 5.01%/2Y 4.79%/DXY 124.59/VIX 21.67/HY OAS 3.55%/IG 0.94%（2026-12-04/07）


- 委员会综合+0.48（投票+0.19/言论+0.53，n=2票委样本充足）/近期转边: query_fomc_members() = Waller 鸽→鹰 Δ+1.36(2026-11-16), Cook 中性→鹰 Δ+0.48(2026-11-20), Warsh 鹰→中性 Δ-0.36(2026-12-03), Bowman/Jefferson 中性→鹰(2026-11-16)
- FOMC决议/利率区间/SEP中值/会议表: query_fomc(lookback_days=120,lookahead_days=365,limit=20,force_refresh=false) = 2026-12-09 +25bp 至4.00–4.25% 12-0，SEP median 4.1%(2026-09/2026-12)，下次2027-01-26/27
- Polymarket定价(2026-12-09): query_fomc_market(meeting="",days=30,source=polymarket) = 2027-01 hike25 66.633%(Δ1d +14.5pp, liq $87,565.77) hold 30.561% cut25 0.75% exp +16.8bp; 2027-03 exp +14.7bp; 2027-04 hold 63.8% exp +3.8bp; dissent 0人57.3% liq薄
- 美债/美元/波动/信用/Fed资产负债表: query_indicators(country=us,time_range=7d,limit=30) = 10Y 5.01%(2026-12-04), 2Y 4.79%(2026-12-04), 2s10s +0.22%(2026-12-07), DXY 124.59(2026-12-04), VIX 21.67(2026-12-04), HY OAS 3.55%, IG OAS 0.94%, Fed总资产 6,737,773M USD(2026-12-02), 续请 173.0万(2026-11-21)
- 美国宏观日历实际/预测: query_calendar_events(country=US,days=45,lookback_days=14,importance=high,medium,limit=120) = 核心PCE 3.3%/0.3%(2026-10,发布2026-11-25), PCE 3.8%, 非农 -0.6万(2026-11), 失业率4.0%, AHE 0.2%/3.0%, ADP 7.6万, Challenger 75,321, JOLTS 7.739m, CPI MoM 0.4%(2026-10), PPI YoY 6.5%/core 5.0%, ISM制造业55.4/服务业55.8, 零售0.2%, 密歇根1Y通胀预期3.5%; 待发布 2026-12-10 CPI核心YoY预测2.9%/MoM0.2% 初请19.2万
- 生产率/贸易/成屋销售: query_calendar_events(country=US,days=7,lookback_days=2,importance=high,medium,limit=120) = 非农生产力终值4.9%(2026Q3,2026-12-08), 单位劳动力成本-2.0%, 贸易帐-1203.0亿美元(2026-10), 成屋销售349.0万户(2026-11)
- 成员言论来源(预采集标题): themes/fed/FOMC_MEMBERS.md + roundtable注入标题索引(2026-12-10)；Warsh 2026-12-10“通胀仍过高但经济强劲”(longbridge,转引)；Trump批评加息(telegram/longbridge,二手)；Cook听证会2026-12-13(query_calendar_events)


- 特朗普批评加息“毁掉美国经济”(政治施压标题证据): query_raw_items(source=telegram:Financial_Express,keyword='Fed Warsh Cook Trump CPI',limit=20)[id:867826] = "美联储宣布加息 特朗普：加息“毁掉美国经济”" (2026-12-10 01:51:03+00:00)
- 美联储加息后市场反应/缓解紧缩担忧(背景): query_raw_items(source=telegram:Financial_Express,keyword='Fed Warsh Cook Trump CPI',limit=20)[id:868002] = "美联储加息落地缓解紧缩担忧，亚洲股市获 AI 板块提振" (2026-12-10 02:37:42+00:00)
- CPI发布前亚洲货币盘整(12-10待发布事件背景): query_raw_items(source=telegram:Financial_Express,keyword='Fed Warsh Cook Trump CPI',limit=20)[id:867845] = "美国 CPI 公布前，亚洲货币走势多呈盘整态势" (2026-12-10 01:57:02+00:00)
