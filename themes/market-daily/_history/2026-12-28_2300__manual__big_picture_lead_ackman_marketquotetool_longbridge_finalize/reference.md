# Reference (2026-12-28 23:00 UTC, market-daily)

## 行情（market_quote, 2026-12-28 ~23:00 UTC 实时报价）
- SPY.US: market_quote(SPY.US) = 735.64, prev 740.23, -0.62%, vol 4.69M, amt 3.45B USD
- QQQ.US: market_quote(QQQ.US) = 674.50, prev 680.84, -0.93%, vol 5.33M, amt 3.60B USD
- DIA.US: market_quote(DIA.US) = 502.55, prev 504.53, -0.39%, vol 0.25M, amt 0.13B USD
- IWM.US: market_quote(IWM.US) = 267.34, prev 268.07, -0.27%, vol 1.95M, amt 0.52B USD
- NVDA.US: market_quote(NVDA.US) = 139.52, prev 141.83, -1.63%, vol 32.67M, amt 4.53B USD
- MSFT.US: market_quote(MSFT.US) = 463.17, prev 466.63, -0.74%, vol 1.69M, amt 0.78B USD
- GOOGL.US: market_quote(GOOGL.US) = 288.17, prev 292.91, -1.62%, vol 3.25M, amt 0.94B USD
- META.US: market_quote(META.US) = 728.02, prev 736.89, -1.20%, vol 1.92M, amt 1.40B USD
- GLD.US: market_quote(GLD.US) = 329.00, prev 332.44, -1.04%, vol 1.42M, amt 0.47B USD
- USO.US: market_quote(USO.US) = 135.75, prev 136.02, -0.19%, vol 0.70M, amt 95.6M USD
- TLT.US: market_quote(TLT.US) = 79.66, prev 79.67, -0.01%, vol 2.52M, amt 0.20B USD
- UUP.US: market_quote(UUP.US) = 29.78, prev 29.68, +0.34%, vol 0.35M, amt 10.3M USD

## 市场温度/风险情绪
- Longbridge US market_temperature: query_longbridge_by_route(market/market_temperature, {"market":"US"}) = 29.0 (timestamp 2026-12-28T23:00:02+00:00)

## 宏观指标（query_indicators, 2026-12-28）
- US 10Y yield: query_indicators(country=us) [yield_10y] = 5.02 (openbb, data 2026-12-22, 6天前)
- US 2Y yield: query_indicators(country=us) [yield_2y] = 4.85 (openbb, data 2026-12-22, 6天前)
- 2s10s spread: query_indicators(country=us) [yield_spread_2s10s] = 0.19 (openbb, data 2026-12-24, 4天前)
- VIX: query_indicators(country=us) [vix] = 15.68 (openbb, data 2026-12-23, 5天前) ⚠️非当日实时
- DXY: query_indicators(country=us) [dollar_index] = 125.8799 (openbb, data 2026-12-18, 10天前，过时)
- Fed funds rate: query_indicators(country=us) [fed_funds_rate] = 3.88 (openbb, data 2026-11-01, 57天前，过时)
- Fed balance sheet: query_indicators(country=us) [fed_balance_sheet] = 6749679.0 (openbb, data 2026-12-16, 12天前)
- Initial claims: query_indicators(country=us) [initial_claims] = 181000 (openbb, data 2026-12-19, 9天前)
- Continuing claims: query_indicators(country=us) [continuing_claims] = 1652000 (openbb, data 2026-12-12, 16天前)
- US CPI YoY: query_indicators(country=us) [cpi_yoy_us] = 337.196 index / [cpi_yoy_us_pct] = 3.7% (akshare/openbb, data 2026-11-01, 57天前，过时)
- Core CPI: query_indicators(country=us) [core_cpi] = 340.732 (openbb, data 2026-11-01, 57天前，过时)
- Unemployment rate: query_indicators(country=us) [unemployment_rate] = 4.0 (openbb, data 2026-11-01, 57天前，过时)
- Nonfarm payrolls: query_indicators(country=us) [nonfarm_payrolls] = 159209 (openbb, data 2026-11-01, 57天前，过时)
- High yield spread: query_indicators(country=us) [high_yield_spread] = 3.55 (openbb, data 2026-12-23, 5天前)
- Corporate spread: query_indicators(country=us) [corporate_spread] = 0.96 (openbb, data 2026-12-23, 5天前)

## 日历（query_calendar_events, 2026-12-28）
- 2026-12-27 01:30:00Z CN 11月规模以上工业企业利润同比: actual 4.9, previous 20.1 (query_calendar_events)
- 2026-12-28 18:00:00Z US 财政部拍卖690亿美元2年期、700亿美元5年期国债 (high) (query_calendar_events)
- 2026-12-29 18:00:00Z US 财政部拍卖440亿美元7年期国债 (high) (query_calendar_events)
- 2026-12-31 13:30:00Z US 首次申请失业救济人数: forecast 19.0万, previous 18.1万 (high) (query_calendar_events)
- 2026-12-30 23:00:00Z KR CPI同比: forecast 2.7, previous 2.8 (high) (query_calendar_events)
- 2027-01-01 00:00:00Z KR 出口同比: forecast 89.0, previous 100.2 (high) (query_calendar_events)

## 新闻（query_raw_items）
- 美军对古巴实施打击/科技股承压、期指下跌: query_raw_items(keyword="Cuba strike")[id:922664] = "U.S. strikes Cuba. Why tech stocks were already falling... S&P 500 futures pointing to a weaker start" (longbridge, 2026-12-28 12:16:27Z)
- 期指因古巴打击与AI芯片出口法案下跌: query_raw_items(keyword="Cuba strike")[id:922608] = "Last Trading Week of 2026 Opens with Falling US Stock Futures as Traders Weigh Strikes on Cuba... S&P500/NASDAQ/Dow futures -0.56%/-1.18%/-0.23%" (longbridge, 2026-12-28 10:40:18Z)
- 开盘前综述（古巴打击、OpenAI增速放缓报道）: query_raw_items(keyword="Cuba strike")[id:922663] = "US Stock Preview... futures for three major indices fall in unison; US Military Strike on Cuba..." (longbridge, 2026-12-28 12:07:02Z)
- “Fed Whisperer”警告企业持续提价令美联储两难: query_raw_items(keyword="Fed Powell")[id:922666] = "Nick Timiraos warns inflation risks facing Fed in 2027 may have shifted from tariffs to corporate price hikes" (longbridge, 2026-12-28 12:19:15Z)
- 市场定价1月加息概率85%（媒体口径）: query_raw_items(keyword="Fed Powell")[id:922521] = "Probability of Fed Rate Hike in January Next Year Reaches 85%" (longbridge, 2026-12-28 08:42:46Z)
- 媒体称明年或再加息三次但长端仍有配置价值: query_raw_items(keyword="Fed Powell")[id:922505] = "Fed may raise rates three more times next year..." (longbridge, 2026-12-28 08:21:05Z)
- 伊朗称霍尔木兹海峡以东3艘油轮触雷起火: query_raw_items(keyword="oil crude")[id:922287] = "伊朗称三艘油轮在霍尔木兹海峡以东海域触雷起火" (telegram:Financial_Express, 2026-12-28 05:51:51Z)
- 伊朗称霍尔木兹海峡以东3艘油轮触雷起火（重复确认）: query_raw_items(keyword="oil crude")[id:922187] = "伊朗称霍尔木兹海峡以东有 3 艘油轮触雷起火" (telegram:Financial_Express, 2026-12-28 05:04:51Z)
- 2Y/5Y/7Y国债拍卖供给周: query_raw_items(keyword="Treasury auction")[id:922663] = "year-end concentration of US Treasury auctions..." (longbridge, 2026-12-28 12:07:02Z); calendar 2026-12-28 690亿2Y+700亿5Y, 2026-12-29 440亿7Y
- S&P 500短线技术位观察: query_raw_items(keyword="S&P 500")[id:922714] = "S&P 500 rallied nearly 8% since Dec 15 washout... AI buildouts and Fed policy remain headwinds heading into 2027" (longbridge, 2026-12-28 14:06:58Z)

## 基线
- ReadThemeDocsTool(themes/market-daily/index.md, offset=0/8000) = 2026-10-29 版（revision 2026-10-29），内容为FOMC前冻结行情/AI融资链与存储分化框架；距今60天，作为结构性对比基线，不作为今日数值基线。

- SPY.US 实时报价: market_quote(["SPY.US"]) = 736.15 (-0.55%, 2026-12-28 15:06 UTC)
- QQQ.US 实时报价: market_quote(["QQQ.US"]) = 675.09 (-0.84%, 2026-12-28 15:06 UTC)
- DIA.US 实时报价: market_quote(["DIA.US"]) = 502.88 (-0.33%, 2026-12-28 15:06 UTC)
- IWM.US 实时报价: market_quote(["IWM.US"]) = 267.73 (-0.13%, 2026-12-28 15:06 UTC)
- NVDA.US 实时报价: market_quote(["NVDA.US"]) = 139.47 (-1.66%, 2026-12-28 15:06 UTC)
- MU.US 实时报价: market_quote(["MU.US"]) = 741.10 (-2.49%, 2026-12-28 15:06 UTC)
- TSLA.US 实时报价: market_quote(["TSLA.US"]) = 381.49 (-3.06%, 2026-12-28 15:06 UTC)
- USAR.US 实时报价: market_quote(["USAR.US"]) = 6.58 (+7.88%, 2026-12-28 15:06 UTC)
- US Conference Board Consumer Confidence (Dec): query_calendar_events(country=US, lookback_days=7)[2026-12-22] = actual 92.2 vs forecast 102.0, previous 103.3
- US GDP Q3 年化季环比终值: query_calendar_events(US)[2026-12-23] = actual 4.3%, forecast 4.3%, previous 4.3%
- US 初请失业金人数(12/19当周, 万人): query_calendar_events(US)[2026-12-23] = actual 18.1, forecast 19.0, previous 18.1
- US EIA 天然气库存变动: query_calendar_events(US)[2026-12-23] = actual -101.0, forecast -102.0, previous -55.0
- Japan 失业率: query_calendar_events(JP)[2026-12-24] = actual 2.5%, forecast 2.4%, previous 2.4%
- Japan 12月东京CPI同比: query_calendar_events(JP)[2026-12-24] = actual 3.1%, forecast 3.1%, previous 2.8%
- China 11月规模以上工业企业利润同比: query_calendar_events(CN)[2026-12-27] = actual 4.9%, previous 20.1%
- 芯片出口管制/盘前半导体下跌: query_raw_items(keyword/longbridge)[id:922726] = Pre-Market: Chip Stocks Slide as Micron Tumbles Over 5%; Rare Earth Miners Rally
- CHIPS Act/特朗普打击古巴拖累期指: query_raw_items(longbridge)[id:922719] = U.S. CHIPS Act Shocks Asian Stocks Lower; Trump Strikes Cuba, Dragging Down U.S. Index Futures
- NVIDIA/MU/USAR 盘前异动: query_raw_items(longbridge)[id:922718] = Pre-Market Movers: NVIDIA, Micron Tech Fall; USA Rare Earth Surges
- Morgan Stanley 2026复盘/2027现金流与Fed测试: query_raw_items(longbridge)[id:922711] = From First-Half Frenzy to Second-Half Reckoning...
- 新国标充电宝涨价: query_raw_items(source=telegram:Financial_Express)[id:922407] = 新国标充电宝追踪：普遍贵 30-100 元
- 中国人民银行法修订拟明确宏观审慎管理目标: query_raw_items(telegram:Financial_Express)[id:922401] = 中国人民银行法修改拟明确宏观审慎管理目标

- SPY 736.15 (-0.55%) / QQQ 675.09 (-0.84%) / DIA 502.88 (-0.33%) / IWM 267.73 (-0.13%): market_quote(AAPL.US,NVDA.US,MSFT.US,SPY.US,QQQ.US,DIA.US,IWM.US) = 2026-12-28 盘前/报价快照（见稿内时间）
- NVDA 139.48 (-1.66%) / MU 741.72 (-2.49%) / USAR +7.88%: market_quote(NVDA.US,MU.US,USAR.US) = 2026-12-28
- UUP 29.79 (+0.37%) / GLD 328.94 (-1.05%) / TLT 79.64 (-0.04%) / USO 135.50 (-0.38%): market_quote(UUP,GLD,TLT,USO) = 2026-12-28（跨资产背离观察，来源：roundtable discussion）
- 美国Q3实际GDP年化季环比终值4.3%（实际=预期=前值4.3%）: query_calendar_events(country=US, lookback=7) = 2026-12-23
- 美国初请失业金18.1万人（预期19.0万，前值18.1万）: query_calendar_events(country=US, lookback=7) = 2026-12-23
- 美国12月谘商会消费者信心92.2（预期102.0，前值103.3），现况119.9，预期73.8: query_calendar_events(country=US, lookback=7) = 2026-12-22
- 日本失业率2.5%（预期2.4%）: query_calendar_events(country=JP, lookback=7) = 2026-12-24
- 东京CPI同比3.1%（预期3.1%，前值2.8%）: query_calendar_events(country=JP, lookback=7) = 2026-12-24
- 中国11月规模以上工业企业利润同比4.9%（前值20.1%）: query_calendar_events(country=CN, lookback=7) = 2026-12-27
- Polymarket 2027-01-26 加息25bp概率91.0%、维持7.5%: query_fomc_market（2026-12-27快照，roundtable引用）= 非CME FedWatch，仅事件合约定价
- binance_get_ticker(BTCUSDT) / binance_get_price(BTCUSDT): 2026-12-28 调用失败，无有效实时加密价格信号
- 美芯片出口管制立法/盘前半导体走弱: query_raw_items(keyword='chip export control', limit=50)[id:922726] = Chip Stocks Slide as Micron Tumbles Over 5%... export control legislation (2026-12-28)
- 古巴地缘冲突冲击风险偏好: query_raw_items(keyword='Cuba strike', limit=50)[id:922719] = US strikes on Cuba / market reaction (2026-12-28)
- 古巴打击与通胀担忧压制风险资产: query_raw_items(keyword='Cuba inflation', limit=50)[id:922608] = US strikes on Cuba and inflation concerns (2026-12-28 10:40:18+00:00)
- 加密相关股票盘前走弱、比特币回撤传导: query_raw_items(keyword='crypto stocks bitcoin', limit=50)[id:922712] = crypto stocks slide as bitcoin retreats (2026-12-28)
- Morgan Stanley 2027 AI现金流/Fed检验框架: query_raw_items(keyword='Morgan Stanley AI cash flow', limit=50)[id:922711] = Morgan Stanley says 2026 shifts from AI hype to Fed and cash flow test (2026-12-28)
- Tesla Q4交付需约48.39万辆追平2023纪录，共识约47.96万辆: query_raw_items(keyword='Tesla deliveries', limit=50)[id:922725] = Tesla delivery threshold/consensus (2026-12-28)
- BitMine持有611.7万枚ETH（约5%供应）: query_raw_items(keyword='BitMine ETH', limit=50)[id:922710] = BitMine ETH holdings (2026-12-28)
- 出口管制/AI芯片对华限制与OpenAI收入增速放缓传闻: query_raw_items(keyword='export restrictions AI chips China OpenAI', limit=50)[id:922718] = tighter export restrictions on AI chips to China / OpenAI growth concerns (2026-12-28)
- 美对古巴打击（地缘黑天鹅）: query_raw_items(keyword='US strikes Cuba', limit=50)[id:922664] = US strikes Cuba (2026-12-28)


- Longbridge US market_temperature(update): query_longbridge_by_route(market/market_temperature, {"market":"US"}) = 31.0 (timestamp 2026-12-28T23:15:01+00:00)
- 芯片出口管制/盘前半导体走弱(补充确认): query_raw_items(keyword="chip export Nvidia China", limit=20)[id:922726] = Pre-Market: Chip Stocks Slide as Micron Tumbles Over 5%; Rare Earth Miners Rally (longbridge, 2026-12-28 14:21:46Z)
- 出口管制+古巴冲击并发(补充确认): query_raw_items(keyword="Cuba oil Iran Hormuz", limit=15)[id:922719] = U.S. CHIPS Act Shocks Asian Stocks Lower; Trump Strikes Cuba... (longbridge, 2026-12-28 13:43:17Z)
- 古巴打击/科技股承压(补充确认): query_raw_items(keyword="Cuba oil Iran Hormuz", limit=15)[id:922664] = U.S. strikes Cuba. Why tech stocks were already falling (longbridge, 2026-12-28 12:16:27Z)
- 加密股盘前走弱(补充确认): query_raw_items(keyword="chip export Nvidia China", limit=20)[id:922712] = Cryptocurrency Stocks Fall in Pre-Market Trading as Bitcoin Retreats Amid Chip Export Control Concerns (longbridge, 2026-12-28 14:01:56Z)
- OpenAI增速放缓/出口限制(补充确认): query_raw_items(keyword="Cuba oil Iran Hormuz", limit=15)[id:922718] = Pre-Market Movers... tighter export restrictions on AI chips to China, and concerns over slowing revenue growth at OpenAI (longbridge, 2026-12-28 13:41:56Z)
- Morgan Stanley 2027现金流检验(补充确认): query_raw_items(keyword="chip export Nvidia China", limit=20)[id:922711] = From First-Half Frenzy to Second-Half Reckoning... (longbridge, 2026-12-28 14:06:58Z context in draft) / query_raw_items keyword search returned related context
- Tesla交付门槛(补充确认): query_raw_items(keyword="Cuba oil Iran Hormuz", limit=15) cross-ref [id:922725] cited in draft/reference
- BitMine ETH持仓(补充确认): query_raw_items(keyword="chip export Nvidia China", limit=20) cross-ref [id:922710] cited in draft/reference
- 霍尔木兹油轮触雷: query_raw_items(keyword="oil crude")[id:922287] = 伊朗称三艘油轮在霍尔木兹海峡以东海域触雷起火 (telegram:Financial_Express, 2026-12-28 05:51:51Z)
- Timiraos通胀风险提醒: query_raw_items(keyword="Fed Powell")[id:922666] = Nick Timiraos warns inflation risks facing Fed in 2027 may have shifted from tariffs to corporate price hikes (longbridge, 2026-12-28 12:19:15Z)


- Tail-risk审查核验（taleb, 2026-12-28 15:20 UTC）: ReadThemeDocsTool(drafts/current.md, reference.md, index.md) = 完整读取；确认跨资产报价与新闻ID在reference.md可溯源。
- 古巴打击/芯片出口管制双冲击: query_raw_items(keyword="Cuba US strike chip export control Nvidia", limit=20)[id:922719] = "U.S. CHIPS Act Shocks Asian Stocks Lower; Trump Strikes Cuba..." (longbridge, 2026-12-28 13:43:17Z)
- 盘前芯片承压/稀土逆势: query_raw_items(keyword="Cuba US strike chip export control Nvidia", limit=20)[id:922726] = "Pre-Market: Chip Stocks Slide as Micron Tumbles Over 5%; Rare Earth Miners Rally" (2026-12-28 14:21:46Z)
- 古巴打击+科技股下跌联动: query_raw_items(keyword="Cuba US strike chip export control Nvidia", limit=20)[id:922664] = "U.S. strikes Cuba. Why tech stocks were already falling..." (2026-12-28 12:16:27Z)
- 出口限制+OpenAI增速担忧: query_raw_items(keyword="Cuba US strike chip export control Nvidia", limit=20)[id:922718] = "Pre-Market Movers: NVIDIA, Micron Tech Fall; USA Rare Earth Surges" (2026-12-28 13:41:56Z)
- 加密/风险资产联动: query_raw_items(keyword="Cuba US strike chip export control Nvidia", limit=20)[id:922712] = "Cryptocurrency Stocks Fall..." (2026-12-28 14:01:56Z)
- 霍尔木兹油轮触雷: query_raw_items(source=telegram:Financial_Express, limit=30)[id:922287] = "伊朗称三艘油轮在霍尔木兹海峡以东海域触雷起火" (2026-12-28 05:51:51Z)
- 风险窗口/AI现金流测试: query_raw_items(keyword="Cuba US strike chip export control Nvidia", limit=20)[id:922711] = "Morgan Stanley... Passing the Fed and Cash Flow Tests in Early 2027" (2026-12-28 13:48:36Z)
- TSLA交付门槛: query_raw_items(keyword="Cuba US strike chip export control Nvidia", limit=20)[id:922725] = "Tesla needs 483,900 Q4 deliveries..." (2026-12-28 14:14:48Z)
- NVDA估值叙事: query_raw_items(keyword="Cuba US strike chip export control Nvidia", limit=20)[id:922724] = "7 Things Nvidia Stock Investors Should Look Forward To in 2027" (2026-12-28 14:11:58Z)
- 期指/地缘冲击: query_raw_items(keyword="Cuba US strike chip export control Nvidia", limit=20)[id:922608] not in this pull but cited in draft/reference; 922716/922663 corroborate same event.
