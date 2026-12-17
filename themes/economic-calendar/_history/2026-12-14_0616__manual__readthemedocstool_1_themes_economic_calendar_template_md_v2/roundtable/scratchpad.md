# Roundtable Scratchpad — economic-calendar

- Session: 2026-12-14_0616__manual__readthemedocstool_1_themes_economic_calendar_template_md_v2
- Lead: ackman
- 议题: 下周全球财经日历预读：重点事件识别、影响评估、数据指标预测与场景路径。
【规范 · 必读】用 ReadThemeDocsTool 读取两份规范后动笔： 1. themes/economic-calendar/template.md —— 报告结构 v2（TL;DR/行情快照/场景表三要素/
   对组合的含义/数据可用性声明等 13 节，缺节视为缺陷）
2. themes/WRITING_GUIDE.md 的「财经日历报告专项」节 —— 写作硬规则（数字带口径/
   禁内部元数据/验证闭环等）
未读取规范即写作视为流程缺陷。
【数据 · 全部自主查询】prompt 不注入日历数据。用 query_calendar_events 工具 查询未来 14 天事件（参数：days=14，可按 importance/country 过滤）。原则： - 3 星（high）必分析（重点主轴）；2 星（medium）分工发掘（指派 1 名参与者
  扫描识别有价值事件，提交圆桌共同分析）；1 星（low）噪音忽略。
前值/共识以工具返回为准，缺失标 ⚠️，禁止编造。
【目标周 · 代码锁定 禁止自行推断或修改】本周 = 2026-12-21（周一）至 2026-12-27（周日）。报告标题与所有日期表述必须以此为准；周历表头第二行必须逐字复制：| 周一 12-21 | | 周二 12-22 | | 周三 12-23 | | 周四 12-24 | | 周五 12-25 | | 周六 12-26 | | 周日 12-27 |。
【承接 · 硬性要求】用 ReadThemeDocsTool 读取上周 recap.md（路径 themes/2026-12-14__2026-12-20/recap.md）： ① 观察清单逐条承接进「日历外的已知未知」； ② 成绩单用于校准置信度。
【行情快照】用 QueryIndicatorsTool / MarketQuoteTool 拉取当前水平 （10Y/2Y 美债、DXY、SP500、Brent、Gold、CNH）写入快照节。
【格式三铁律】 ① 加粗后必须留空格（`**第一触发器：** 🇺🇸 美国 7 月 CPI`， 禁止 `**xxx：**🇺🇸` 无空格致加粗失效）； ② 高重要级的标题一律加粗（`**美国 Core CPI**`/ `**非农失业率**`/`**联邦基准利率**`）； ③ emoji 克制——只用于表格首列/章节标题/TL;DR 关键句， 长段落正文用国家全名（`美国`），禁止每句堆 emoji。数字带单位/时间/口径； 禁止 session 目录名/manual/miss 等内部元数据出现在正文。

- 参与 Agent: ackman, soros, dalio, zhou_jintao
- 轮次: 1 / 3
- 状态: degraded

## Lead 最终综合

{"action":"finalize","questions":[],"confirmed_missing_indicators":[],"confirmed_event_mappings":[],"actions":[],"lead_override":{"confirmed":true,"reason":"已读取WRITING_GUIDE、index/README、W50 recap与W51 forecast及模板；已拉取2026-12-07~2026-12-27高/中重要度日历与可得行情/指标快照。目标周2026-12-21~2026-12-27为圣诞周、日历稀疏（主轴：中国12月LPR、美国Q3 GDP年化终值、美国初请、美国芯片法案期限/政治事件），信息足以定版预读。W51 recap路径不存在，承接按W50 recap观察清单与W51 forecast执行；行情/部分指标缺口已按规范标注⚠️缺数据，不阻断发布。"}}

## 第 1 轮（finalize）

- 问题: (无)
