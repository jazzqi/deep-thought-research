- FOMC会议/决议/目标区间/投票: query_fomc(lookback_days=120,lookahead_days=365) = 2026-09-16 +25bp至3.75-4.00% (12-0); 2026-10-28 hold 3.75-4.00% (10-2, Cook/Hammack主张加息); 2026-12-08/09 SEP会议待决议
- FOMC成员立场/分歧: query_fomc_members(include_presidents=true,include_statements=false) = committee composite_recent 0.5267 (vote 0.1548 / speech 0.6447, n=12); Warsh 2026-12-03 shift_to_neutral(-0.36); Waller 2026-11-16 flip_dove_to_hawk(+1.36)
- 市场隐含概率: query_fomc_market(source=polymarket,days=30) = 2026-12-08 加息25bp 97.6% (expected +24.7bp), 维持1.35%; 2027-01-26 加息25bp 52.2% (expected +12.6bp); 2027-03-16 加息25bp 53.3% (expected +11.7bp) (asof 2026-12-08)
- 宏观背景基准: read_skill(shared/us-macro-backdrop.md) = 2026-12-01核验版；CPI/PCE/非农等最新读数未实时核验
- 成员近期言论标题索引: 系统预采集（prompt注入，2026-11-10至2026-12-07）= Waller/Bowman/Jefferson/Musalem/Goolsbee/Hammack/Williams/Logan/Daly/Collins/Barkin/Kashkari/Paulson/Schmid 等

- FOMC 会议/决议/SEP/票数: query_fomc(lookback_days=120, lookahead_days=365) = 2026-09-16 +25bp 12-0 SEP中位数4.1%; 2026-10-28 维持 10-2 (Cook/Hammack反对); 2026-12-08/09 SEP会议
- FOMC 成员/立场/转边/言论索引: query_fomc_members(include_presidents=true, include_statements=true) + ReadThemeDocsTool(themes/fed/FOMC_MEMBERS.md) = 委员会综合+0.527(投票+0.155/言论+0.645,n=12); Warsh 2026-12-03 hawkish->neutral Δ-0.36; Cook 2026-11-20 neutral->hawkish Δ+0.48; Waller 2026-11-16 dovish->hawkish Δ+1.36
- 市场隐含Fed路径(Polymarket): query_fomc_market(meeting='2026-12-09', days=30) = 无可用会议合约数据（零售事件合约，非CME FedWatch/OIS）
- 美国宏观指标快照: query_indicators(category='macro', country='us', time_range='7d') = fed_balance_sheet 6,737,773 (2026-12-02); core_cpi 339.9 (2026-10-01, 69天前); cpi_yoy_us 337.476 (2026-10-01); us_ppi 293.921 (2026-10-01); consumer_confidence 48.0 (2026-10-01); gdp 33056.203 (2026-07-01, 过时)
- 美国高重要性日历(近7天+未来30天): query_calendar_events(country='US', importance='high', lookback_days=7, days=30) = 2026-12-04 NFP -6k(前值165k,预期90k), 失业率4.0%(4.1/4.1), 平均时薪环比0.2%(0.4/0.3)同比3.0%(3.1/3.0); 2026-12-03 ISM非制造业55.8(54.5/54.6); 2026-12-01 ISM制造业55.4(55.5/55.0); 2026-11-25 核心PCE同比3.2611%(预测3.2%)环比0.3%; 2026-12-10 CPI(预测核心同比2.9%,前值缺失)
- 政治/沟通噪音: query_raw_items(keyword='Warsh Powell Fed rate hike dot plot')[id:863261] = Trump eve-of-hike 称“no inflation at all”，市场仍定价连续加息（longbridge, 2026-12-09）
- 预采集成员言论索引: themes/fed/roundtable/fomc_member_news.md（系统预采集，标题/来源/日期；正文细节未逐条全量核验）

- FOMC 目标区间/决议/票数/SEP中位数: query_fomc(lookback_days=120, lookahead_days=365) = 3.75-4.00% (2026-10-28维持, 10-2; 2026-09-16 +25bp, SEP中位数4.1%)
- FOMC成员立场/转边/综合分: query_fomc_members(include_presidents=true, include_statements=true) = composite +0.53 (vote +0.15 / speech +0.64, n=12票委); Warsh 2026-12-03 hawkish->neutral Δ-0.36; Cook 2026-11-20 neutral->hawkish Δ+0.48; Waller 2026-11-16 dovish->hawkish Δ+1.36
- 美国宏观日历(实际/预测): query_calendar_events(country='US', importance='high', lookback_days=7, days=30) = 核心PCE 2026-10 YoY 3.2611% (Fc 3.2%, Prev 3.14%), MoM 0.3%; PCE YoY 3.8%; GDP Q3 4.3%; NFP 2026-11 -6k (Fc 90k); 失业率4.0%; 平均时薪MoM 0.2% YoY 3.0%; JOLTS 7.739M; ISM制造业55.4/服务业55.8; CPI 2026-11核心YoY预测2.9% (2026-12-10)
- 美国宏观快照: query_indicators(category='macro', country='us', time_range='7d') = 10Y 5.01% (2026-12-04), 2Y 4.79%, 2s10s 0.22%, DXY 124.5892, VIX 21.67, HY OAS 3.55%, IG OAS 0.94% (部分过时)
- Trump施压降息言论: query_raw_items(keyword='Warsh Powell Fed rate hike dot plot')[id:863261] = "Trump: There is no inflation at all" (2026-12-09, longbridge)
- FOMC成员言论索引: 系统预采集fomc_member_news.md + query_raw_items(source='telegram:Financial_Express', keyword='FOMC OR Fed OR Powell OR Warsh OR CPI OR 利率') = 标题/日期/来源索引（细节未全量核验）
