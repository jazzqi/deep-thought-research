# Reference — economic-calendar · 目标周 2026-12-07 ~ 2026-12-13

## 行情快照
- SPY.US 728.32（+1.62%，2026-11-29）: market_quote(symbols=["SPY.US","GLD.US","USO.US","TLT.US","UUP.US"]) = 728.32
- GLD.US 334.40（+2.12%，2026-11-29）: market_quote = 334.40
- USO.US 137.77（-1.52%，2026-11-29）: market_quote = 137.77
- TLT.US 81.27（-1.18%，2026-11-29）: market_quote = 81.27
- UUP.US 29.72（+0.41%，2026-11-29）: market_quote = 29.72
- 中国10Y国债收益率 1.5972%（2026-11-27）: query_indicators(country=china) = 1.5972
- 中国2Y国债收益率 1.2094%（2026-11-27）: query_indicators(country=china) = 1.2094
- 中国10Y-2Y利差 0.3878pp（2026-11-27）: query_indicators(country=china) = 0.3878
- 中国CPI同比 0.7%（2026年10月）: query_indicators(country=china) = 0.7
- 中国PPI同比 5.7%（2026年10月）: query_indicators(country=china) = 5.7
- 中国M2同比 7.1%（2026年10月）: query_indicators(country=china) = 7.1
- 中国制造业PMI 49.3（2026年10月）: query_indicators(country=china) = 49.3
- 中国社零同比 0.4%（2026年10月）: query_indicators(country=china) = 0.4

## 日历事件（目标周及承接）
- FOMC利率决策上限 前值4.0%/预测4.25%（12-09 19:00 UTC）: query_calendar_events(country=US, days=14) = 4.0/4.25
- FOMC利率决策下限 前值3.75%/预测4.0%（12-09）: query_calendar_events(country=US) = 3.75/4.0
- 美国11月CPI同比 前值3.7%（12-10）: query_calendar_events(country=US) = 3.7
- 美国11月核心CPI同比 前值2.6%（12-10）: query_calendar_events(country=US) = 2.6
- 美国11月CPI环比 前值0.4%/核心CPI环比前值0.3%（12-10）: query_calendar_events(country=US) = 0.4/0.3
- 中国11月CPI同比 前值0.7%（12-09）: query_calendar_events(country=CN) = 0.7
- 中国11月PPI同比 前值5.7%（12-09）: query_calendar_events(country=CN) = 5.7
- 中国11月出口同比(美元计) 前值35.2%/进口同比前值41.6%（12-07）: query_calendar_events(country=CN) = 35.2/41.6
- 中国1-10月社融增量 前值286100亿/新增贷款114200亿（12-07）: query_calendar_events(country=CN) = 286100/114200
- 美国12-08 10年期国债竞拍 前值高收益率5.02%/总金额420亿美元: query_calendar_events(country=US) = 5.02/420
- 美国10月贸易帐 前值-1050亿美元（12-08）: query_calendar_events(country=US) = -1050
- 英国10月GDP环比 前值0.2%/三个月GDP环比前值0.7%（12-11）: query_calendar_events(country=GB) = 0.2/0.7
- 美国10月核心PCE同比 实际3.26%（2026-11-25公布，前值3.1%/共识3.2%）: query_calendar_events(lookback_days=10) = 3.26
- 美国三季度实际GDP年化季环比修正值 实际4.3%（2026-11-25，前值3.4%/共识3.5%）: query_calendar_events(lookback_days=10) = 4.3

## FOMC 会议与定价
- 12-08 FOMC会议（含SEP点阵图，meeting_start 2026-12-08/end 12-09）: query_fomc(lookback_days=60, lookahead_days=90) = sep_meeting True
- 10-28 FOMC决议 目标区间3.75-4.00%、投票10-2、反对者Cook与Hammack(prefer to raise): query_fomc = 3.75-4.00%, 10-2
- Polymarket 12-08 加息25bp 94.36%/维持3.69%/加息50bp 1.65%/expected_bps 24.3/0人异议69.5%（2026-11-29）: query_fomc_market(meeting="", days=30, source="polymarket") = hike25 0.9436
- FOMC委员会综合立场分 0.233（偏鹰，2026-11-29）: query_fomc_members = composite_recent 0.233
- Waller 立场 dove→hawk 翻转 Δ+1.36（severity high，2026-11-16）: query_fomc_members = flip_dove_to_hawk
- Cook 立场 neutral→hawkish Δ+0.48（2026-11-20）: query_fomc_members = shift_to_hawk
- 主席Warsh 立场 hawkish 0.5444（baseline 0.55 强鹰，2026-11-29）: query_fomc_members = 0.5444
- 多名成员"言论比投票更鹰"（Warsh/Barr/Paulson/Hammack/Williams/Logan/Kashkari）: query_fomc_members = divergences

## 新闻事件（query_raw_items，引用即打分）
- CME 12月加息25bp概率98.9%、维持1.1%；1月累计加息25bp 33.8%/50bp 65.9%（2026-11-29）: query_raw_items(keyword="FOMC OR 加息 OR 美联储 OR CPI")[id:830849] = 加息98.9%
- 杰富瑞：12月会议可能是"鹰派程度的顶峰"与"市场的转折点"（2026-11-27）: query_raw_items[id:828696] = 鹰派顶峰/市场转折点
- 11月非农预期+9万（10月+16.5万）、失业率预期4.1%（2026-11-28）: query_raw_items[id:829577] = 非农+9万
- 欧元区11月通胀预计五个月来首次回落至3.8%（10月4.0%，2026-11-27）: query_raw_items[id:828449] = 欧元区通胀3.8%
- 白银较年内高点暴跌近70%、瑞银建议逢低买入、预计2027Q1美联储结束加息（2026-11-28）: query_raw_items[id:829462] = 白银暴跌70%
- 金价自1月见顶已暴跌30%（2026-11-28）: query_raw_items[id:829234] = 金价跌30%
- 欧洲央行副行长武伊契奇：下月利率决议或符合市场加息预期（2026-11-27）: query_raw_items[id:828714] = 欧央行或加息
- 前日本央行理事前田荣治：日央行可能12月加息后明年3月再加（2026-11-29）: query_raw_items[id:830846] = 日央行12月加息

- 目标周: 2026-12-07~2026-12-13 | session=2026-11-30_0616__manual__readthemedocstool_1_themes_economic_calendar_template_md_v2 | agent=ackman
- FOMC 12月会议(SEP): query_fomc(lookback_days=120, lookahead_days=365) = 2026-12-08~09, sep_meeting=True, sep_fed_funds_median=None, target_range_current=3.75-4.00% (2026-10-28, vote 10-2)
- Polymarket 12月FOMC: query_fomc_market(meeting="", days=30, source="polymarket") = 加息25bp 94.36%(norm), 维持3.69%, 加息50bp 1.65%, expected_bps 24.3, 0人异议69.5% (asof 2026-11-29)
- Polymarket 1月FOMC: query_fomc_market(...) = 加息25bp 53.34%, 维持41.38%, expected_bps 12.4 (asof 2026-11-29)
- 行情快照(ETF代理): market_quote(["SPY.US","TLT.US","UUP.US","GLD.US","USO.US"]) = SPY 728.32 +1.62%, TLT 81.27 -1.18%, UUP 29.72 +0.41%, GLD 334.40 +2.12%, USO 137.77 -1.52% (2026-11-29)
- 中国利率: query_indicators(country="china") = bond_10y_yield 1.5972% (2026-11-27), bond_2y_yield 1.2094% (2026-11-27), yield_spread_10y_2y 0.3878pp
- 中国通胀/货币: query_indicators(country="china") = cpi_yoy 0.7% (2026年10月份), ppi_yoy 5.7% (2026年10月份), m2_yoy 7.1% (2026年10月份)
- 美国指标过时警告: query_indicators(country="us") = cpi_yoy_us_pct 3.7 (2026-09-01, ⚠️89天前), nonfarm_payrolls_us 7.3 (2025-08-01, ⚠️过时), ism_pmi 48.7 (2025-09-02, ⚠️过时) — 不用于当前判断
- 日历事件: query_calendar_events(days=14, lookback_days=7, importance="high,medium") = 2026-12-07 CN出口前值35.2%/进口41.6%; 2026-12-08 FOMC会议; 2026-12-09 FOMC上限前值4.0%预测4.25%/下限前值3.75%预测4.0%, CN CPI前值0.7%/PPI前值5.7%; 2026-12-10 US CPI前值3.7%/核心2.6%, 初请前值缺失
- 数据缺口: US 10Y/2Y/DXY/USDCNH官方点位缺失; 多数事件共识缺失; 12月SEP中值未公布; 上周recap.md缺失
