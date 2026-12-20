- 当前政策利率/SEP/会议表: query_fomc(lookback_days=120,lookahead_days=365) = 2026-12-09 加息至4.00-4.25%（12-0），SEP中位数2026=4.1%/2027=4.6%/长期=3.4%；下次2027-01-26/27
- FOMC成员立场/转边: query_fomc_members(include_presidents=true) = committee composite_recent +0.495 (n=12 voters)；Warsh 2026-12-03 hawk->neutral -0.36, 2026-12-18 neutral->hawk +0.39；Bowman 2026-12-18 hawk->neutral -0.38；Cook 2026-11-20 neutral->hawk +0.48
- 市场定价: query_fomc_market(source=polymarket, days=30) = 2027-01 加息25bp 82.3%/维持15.5%/隐含+20.8bp (asof 2026-12-19, 7d +8pp)；2027-03 加息25bp 57.9%/维持36.5%/隐含+13.2bp
- 美国通胀/就业/零售/PMI: query_calendar_events(country=US, lookback_days=30) = CPI YoY 3.7%(2026-11), 核心CPI YoY 2.9%/MoM 0.2%(2026-12-10)；PPI YoY 5.7%/核心4.9%/核心MoM 0.4%(2026-12-15)；非农-6k/失业率4.0%/时薪MoM 0.2%(2026-12-04)；零售MoM 0.0%/控制组0.7%(2026-12-16)；ISM制造55.4(12-01)/非制造55.8(12-03)；JOLTS 7.739M(12-01)；初请181k(12-17)
- 长端利率/信用: query_indicators(category=macro,country=us) = US10Y 4.99% (2026-12-18), US2Y 4.81%/2s10s +0.17% (2026-12-17), HY OAS 3.71%/VIX 20.38 (2026-12-17)（部分为快照）


- FOMC政策利率/投票/SEP中位数: query_fomc() = 2026-12-09 加息至4.00-4.25%（12-0），SEP中位数2026=4.1%/2027=4.6%/2028=4.1%/2029=3.6%/长期=3.4%
- FOMC成员立场/转边/综合分: query_fomc_members() = 2026-12-20查询，composite_recent +0.495（n=12票委）；Warsh 2026-12-18 中性→鹰(+0.39)、2026-12-03 鹰→中性(-0.36)；Bowman 2026-12-18 鹰→中性(-0.38)；Cook 2026-11-20 中性→鹰(+0.48)
- 市场隐含概率: query_fomc_market() = Polymarket 2026-12-19 asof，2027-01-26 加息25bp 82.3%/维持15.5%/隐含+20.8bp(7d+8pp)；2027-03-16 加息25bp 57.9%/隐含+13.2bp；2027-04-27 维持64.5%/隐含+3.7bp（零售事件合约，非CME FedWatch/OIS）
- 宏观发布值（CPI/PPI/非农/零售/PMI/JOLTS/初请等）: query_calendar_events(country='US', days=30, lookback_days=30) = 2026-11 CPI YoY 3.7%/核心CPI YoY 2.9%/核心CPI MoM 0.2%（2026-12-10发布）；PPI YoY 5.7%/核心PPI YoY 4.9%/核心PPI MoM 0.4%（2026-12-15）；非农-6k/失业率4.0%/时薪MoM 0.2%（2026-12-04）；零售MoM 0.0%/控制组0.7%（2026-12-16）；ISM制造业55.4（2026-12-01）/非制造业55.8（2026-12-03）；JOLTS 7.739M（2026-12-01）；初请18.1万（2026-12-17）
- 利率/利差/风险溢价快照: query_indicators(country='us', category='macro') = 2026-12-18 US10Y 4.99%/2Y 4.81%（部分字段时效标记）；2026-12-17 2s10s +0.17%/HY OAS 3.71%/IG OAS 0.99%/VIX 20.38（来源见draft）
- 美元指数: query_indicators() = DXY 125.16（数据标记过时，2026-12-09附近快照，需更新）
