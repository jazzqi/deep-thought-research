# Reference (zhou_jintao relay 1/3, 2026-12-07)

- 目标周日历(2026-12-14~2026-12-20, high/medium): query_calendar_events(days=14, lookback_days=0, importance='high,medium', country=None) = 含12-15中国11月活动数据、12-16美国11月零售销售/欧元区12月制造业PMI初值、12-17英国央行政策利率/欧洲央行三利率/美国初请失业金、12-18以色列组阁期限等
- 美国日历(前瞻): query_calendar_events(days=90, lookback_days=30, importance='high,medium', country='US') = 含12-08 FOMC会议、12-10美国11月核心CPI同比(前值缺失/forecast 2.9%)、12-10初请(前值18.1万/forecast 19.3万)、12-16零售销售环比(前值0.2%/forecast缺失)、12-17初请(前值/forecast缺失)
- 中国日历(前瞻): query_calendar_events(days=90, lookback_days=30, importance='high,medium', country='CN') = 含12-15 1-11月房地产开发投资(前值-21.6%)、11月规模以上工业增加值同比(前值4.8%)、11月社零同比(前值0.4%)、1-11月社零同比(前值1.0%)
- 欧元区日历: query_calendar_events(days=14, lookback_days=0, importance='high,medium', country='EU') = 12-16制造业PMI初值(前值53.0/forecast缺失)；12-17 ECB存款便利利率(前值2.5%/forecast缺失)、主要再融资2.65%、边际贷款2.9%
- 英国日历: query_calendar_events(days=14, lookback_days=0, importance='high,medium', country='GB') = 12-17央行政策利率(前值4.0%/forecast缺失)；12-16 CPI同比(前值3.6%/forecast缺失)；12-18零售销售(前值0.7%/forecast缺失)
- 日本日历: query_calendar_events(days=14, lookback_days=0, importance='high,medium', country='JP') = 12-16制造业PMI初值(前值53.6/forecast缺失)；12-18全国CPI同比(前值2.3%/forecast缺失)
- FOMC: query_fomc(lookback_days=60, lookahead_days=120) = 2026-10-27/28会议已决议维持3.75-4.00%(10-2,Cook/Hammack主张加息)；下一次2026-12-08/09(含SEP)，决议未出
- FOMC市场定价: query_fomc_market(meeting='2026-12-09') = Polymarket无返回数据（空）
- 美联储加息概率(新闻口径): query_raw_items(source='telegram:Financial_Express')[id:854401] = "美联储12月加息25个基点的概率为96.6%，加息50个基点概率3.4%" (CME FedWatch口径，2026-12-06 22:07:22+00:00)
- 地缘风险(霍尔木兹/中东): query_raw_items(source='telegram:Financial_Express')[id:854404] = 伊朗革命卫队称在霍尔木兹海峡电子战俘获第10架美军无人机 (2026-12-06 22:22:22+00:00)；[id:854400] 沙特联军称胡塞袭击沙特吉赞发电站 (2026-12-06 22:04:42+00:00)；[id:854393] 伊朗外长称未离开谈判桌 (2026-12-06 21:48:22+00:00)
- 美股风险偏好: market_quote(['SPY.US','QQQ.US']) = SPY 728.08 (-1.50%, prev 739.18, 2026-12-06)；QQQ 654.41 (-2.64%, prev 672.16)
- 美国宏观指标(库内): query_indicators(category='macro', country='us', time_range='7d') = CPI YoY 3.7%(2026-09-01,⚠️96天前)；Core CPI 339.9(2026-10-01,⚠️66天前)；Fed balance sheet 6,737,773(2026-12-02)；US PPI 293.921(2026-10-01,⚠️66天前)；consumer confidence 48.0(2026-10-01)
- 中国宏观指标(库内): query_indicators(category='macro', country='china', time_range='7d') = cn_exports 4300.02亿美元(2026-09-01,⚠️96天前)；cn_imports 2915.40亿美元(2026-09-01,⚠️96天前)（过时，不用于当前判断）
- 中国宏观背景: read_skill('shared/cn-macro-backdrop.md') = 2026-11-30更新；PPI/CPI存在两套序列口径冲突；内需通缩+输入性通胀并存；美联储加息周期约束中国宽松空间
- 美债/美元/商品即时行情: query_longbridge_by_route(market/quote, symbols US10Y.US/US2Y.US/DXY.US/XAUUSD.FX/USDCNH.FX/CL.FUT) = 未知路由，数据缺失；search_routes('treasury yield,10y,2y,dxy,美元指数') 无匹配
- 政策/市场叙事: query_raw_items(keyword='FOMC Fed CPI') [id:854273] Trump批评美联储高利率 (2026-12-06 18:53:43+00:00)；[id:854288] 本周关注FOMC与通胀数据 (2026-12-06 17:30:08+00:00)

- 目标周日历事件（2026-12-14~2026-12-20）: query_calendar_events(days=14, lookback_days=7, importance='high,medium', country=None, limit=200) = 返回685条匹配中200条；含中国11月活动数据(12-15)、美国11月零售(12-16)、BOE/ECB决议(12-17)、美国初请(12-17)、日本CPI(12-18)等
- FOMC会议日历: query_fomc(lookback_days=30, lookahead_days=60) = 下一次FOMC 2026-12-08/09（SEP会议），has_decision=False
- FOMC市场定价(Polymarket): query_fomc_market(meeting='2026-12-08', days=14) = 加息25bp 96.997%(norm), 维持1.652%, 加息50bp+1.051%, 降息25bp0.150%; 预期+24.7bp; 异议0人64.4%
- 美股风险偏好代理: market_quote(['SPY.US','QQQ.US']) = SPY 728.08 (-1.50%, prev 739.18, 2026-12-06); QQQ 654.41 (-2.64%, prev 672.16, 2026-12-06)
- 美国宏观指标快照: query_indicators(category='macro', country='us', time_range='7d', limit=20) = fed_balance_sheet 6,737,773 (2026-12-02); core_cpi 339.9 (2026-10-01, 66天前); cpi_yoy_us 337.476 (2026-10-01, 66天前); us_ppi 293.921 (2026-10-01, 66天前); 其余部分过时/口径待核
- 中国宏观指标快照: query_indicators(category='macro', country='china', time_range='7d', limit=20) = cn_exports/cn_imports 2026-09-01（96天前，过时）
- 地缘/航运风险线索: query_raw_items(source='telegram:Financial_Express', keyword='hormuz OR iran oil', limit=20)[id:853886] = 伊朗军队地面部队称边境全面战备（2026-12-06）
- 地缘/航运风险线索: query_raw_items(source='telegram:Financial_Express', keyword='hormuz OR iran oil', limit=20)[id:853719] = 美代理海军部长称已保护4000艘商船、19亿桶石油经海峡通行（2026-12-06）
- 地缘/航运风险线索: query_raw_items(source='telegram:Financial_Express', keyword='hormuz OR iran oil', limit=20)[id:853622] = 伊朗外长称伊美局势“随时可能失控”（2026-12-06）
- 地缘/航运风险线索: query_raw_items(source='telegram:Financial_Express', keyword='hormuz OR iran oil', limit=20)[id:853650] = 伊拉克提议组建地区代表团斡旋美以伊冲突（2026-12-06）


- 行情快照(ackman接力): market_quote(['SPY.US','QQQ.US']) = SPY 728.08 (-1.50%, prev 739.18, 2026-12-06 20:00:00-05:00); QQQ 654.41 (-2.64%, prev 672.16, 2026-12-06 20:00:00-05:00)
- 目标周日历复核(ackman接力): query_calendar_events(days=14, lookback_days=0, importance='high,medium', country=None, limit=200) = 返回391条匹配中200条；确认目标周关键事件：12-15中国11月工业/社零/固投/地产、12-16美国11月零售销售/欧元区12月制造业PMI初值、12-17 BOE利率/ECB三利率/美国初请、12-18日本11月全国CPI；另有12-13美国“特朗普罢免美联储理事库克听证会”(high)为周前风险事件。
- FOMC市场定价(沿用): query_fomc_market(meeting='2026-12-08', days=14) = 加息25bp 97.0%(norm), 维持1.7%, 预期+24.7bp (Polymarket, 2026-12-06)
- 地缘线索(沿用draft/reference): query_raw_items(source='telegram:Financial_Express', keyword='hormuz OR iran oil')[id:853886/853719/853622/853650] = 霍尔木兹护航/战备/外交斡旋并存


- 独立核验(ackman审查, 2026-12-06): query_raw_items(source='telegram:Financial_Express', keyword='FOMC rate hike decision Powell', limit=20) = 未见FOMC决议落地新闻；返回多条无关快讯（证监会/公司公告等），说明目标周前FOMC结果仍待12-08/09公布
- 独立核验(ackman审查): query_raw_items(keyword='Trump Fed Cook hearing', limit=20) = [id:854273] Trump批评美联储高利率(2026-12-06 18:53:43+00:00)；[id:854148] Trump指责美联储利率过高呼吁大幅降息(2026-12-06 15:37:33+00:00)；[id:854126] 同主题(2026-12-06 15:18:36+00:00)；未见Cook听证会新增进展新闻
- 独立核验(ackman审查): query_calendar_events(days=14, lookback_days=0, importance='high', country=None, limit=100) = 确认12-08 FOMC会议、12-10美国11月核心CPI同比(前值缺失/forecast 2.9%)与初请(前值18.1万/forecast 19.3万)、12-13特朗普罢免美联储理事库克听证会、12-15中国活动数据、12-16美国零售销售、12-17 BOE/ECB/美国初请、12-18以色列组阁期限


- 审查核验(US目标周日历): query_calendar_events(days=14, lookback_days=0, importance='high,medium', country='US', limit=100) = 2026-12-15 11月PPI同比(前值6.5%/forecast缺失, medium)、12月纽约联储制造业指数(前值7.8, medium)；2026-12-16 11月零售销售环比(前值0.2%, high)；2026-12-17 12月12日当周初请失业金(前值/forecast缺失, high)
- 审查核验(地缘快讯): query_raw_items(source='telegram:Financial_Express', limit=30) = [id:854404] 伊朗革命卫队称霍尔木兹海峡电子战俘获第10架美军无人机(2026-12-06)；[id:854400] 沙特联军称胡塞袭击沙特吉赞发电站(2026-12-06)；[id:854393] 伊朗外长称未离开谈判桌(2026-12-06)；[id:854401] CME口径美联储12月加息25bp概率96.6%(2026-12-06)
