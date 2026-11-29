# Roundtable Scratchpad — economic-calendar

- Session: 2026-11-29_1701__manual__readthemedocstool_1_themes_economic_calendar_template_md_v2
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
【目标周 · 代码锁定 禁止自行推断或修改】本周 = 2026-11-30（周一）至 2026-12-06（周日）。报告标题与所有日期表述必须以此为准；周历表头第二行必须逐字复制：| 周一 11-30 | | 周二 12-01 | | 周三 12-02 | | 周四 12-03 | | 周五 12-04 | | 周六 12-05 | | 周日 12-06 |。
【承接 · 硬性要求】用 ReadThemeDocsTool 读取上周 recap.md（路径 themes/2026-11-23__2026-11-29/recap.md）： ① 观察清单逐条承接进「日历外的已知未知」； ② 成绩单用于校准置信度。
【行情快照】用 QueryIndicatorsTool / MarketQuoteTool 拉取当前水平 （10Y/2Y 美债、DXY、SP500、Brent、Gold、CNH）写入快照节。
【格式三铁律】 ① 加粗后必须留空格（`**第一触发器：** 🇺🇸 美国 7 月 CPI`， 禁止 `**xxx：**🇺🇸` 无空格致加粗失效）； ② 高重要级的标题一律加粗（`**美国 Core CPI**`/ `**非农失业率**`/`**联邦基准利率**`）； ③ emoji 克制——只用于表格首列/章节标题/TL;DR 关键句， 长段落正文用国家全名（`美国`），禁止每句堆 emoji。数字带单位/时间/口径； 禁止 session 目录名/manual/miss 等内部元数据出现在正文。

- 参与 Agent: ackman, soros, dalio, zhou_jintao
- 轮次: 1 / 3
- 状态: ok

## Lead 最终综合

我已读取全部规范、日历数据、行情指标、上周 forecast 与 index 归档状态。关键判断已清晰，无需追问，直接 finalize。

核实要点：
- **共识达成**：本周（11-30~12-06）核心为"就业数据周 + 加息共识最后验证"，周五 12-04 非农为唯一总开关；soros（反身性/仓位不对称，置信度 58）、dalio（债务周期/最后一次加息，62）、zhou_jintao（康波/融资成本）、ackman（闭眼测试/反转侧非对称性）观点已在 forecast 中充分表达并收敛。
- **分歧已识别**：非农落点可预测性（soros 拒测 vs 其余给区间）、加息"最后一次"判断权重、黄金是"反转期权"还是"避险配置"——均可记录进分歧地图。
- **数据缺口确证**：`query_indicators` 中 nonfarm_payrolls_us（485 天前）、adp_employment（451 天前）、ism_pmi（453 天前）严重过时，恰为本周第一触发器与三道预演指标；上周 W48 recap.md 经多路径确认不存在（index 标注"⏳ 待补"），承接链断裂。
- **无参与者提交 event→indicator 映射建议**，confirmed_event_mappings 保持空。

{"action": "finalize", "questions": [], "confirmed_missing_indicators": ["nonfarm_payrolls_us", "adp_employment", "ism_pmi"], "confirmed_event_mappings": [], "actions": [{"type": "follow_up", "priority": "P1", "summary": "周五12-04非农（前值16.5万/共识10.1万）与失业率4.1%验证'温和降温'基准：落8~12万且不破4.1%则95%加息定价维持，跌破8万或失业率≥4.2%则基准被推翻", "verification_date": "2026-12-04", "confidence": 0.7}, {"type": "monitoring", "priority": "P2", "summary": "监控加息共识反转信号：关注2Y收益率/美元/黄金在非农公布后48h内的反应，若Fed官员引用弱数据调整措辞才算越过反应函数门槛", "recurrence": "weekly"}, {"type": "follow_up", "priority": "P2", "summary": "补建W48(2026-11-23~29)recap.md：index标注待补且文件不存在，其观察清单无法承接进本期'日历外的已知未知'，需补齐以闭合跨周成绩单"}]}

## 第 1 轮（finalize）

- 问题: (无)
