# FOMC 成员图谱（FOMC MEMBERS）

> **本文件由数据库生成（D136），请勿手工编辑。**
> 机器可读数据：`GET /api/fomc/committee-brief`（聚合，推荐）、`GET /api/fomc/statements`（批量言论）、`GET /api/fomc/members`；Agent 工具 `query_fomc_members`（支持逗号分隔多人）。
> 生成时间：2026-12-18 21:00 UTC；名单来源：federalreserve.gov/monetarypolicy/fomc.htm + federalreservehistory.org/people/current-fed-leaders。
> 「最新言论/立场」来自 `fomc_member_statements`（每条可追溯 raw_items）；「鹰/鸽」来自 D137 stance 快照（LLM 分类）；「综合」来自 D138 记分卡（统一当前立场 = 言论+投票按时间衰减×可靠性加权，附样本量与状态）。

---

## 近 30 天立场变化（转边预警）

| 日期 | 成员 | 变化 | Δ分 | 级别 | 依据 |
|------|------|------|-----|------|------|
| 2026-12-18 | 凯文·沃什 | 中性→鹰 | +0.39 | medium | neutral→hawkish，分数 0.15→0.54（Δ+0.39）；近 30 天高置信支持言论 21 条 |
| 2026-12-18 | 米歇尔·鲍曼 | 鹰→中性 | -0.38 | medium | hawkish→neutral，分数 0.47→0.08（Δ-0.38）；近 30 天高置信支持言论 0 条 |
| 2026-12-03 | 凯文·沃什 | 鹰→中性 | -0.36 | medium | hawkish→neutral，分数 0.51→0.15（Δ-0.36）；近 30 天高置信支持言论 0 条 |
| 2026-11-20 | 莉萨·库克 | 中性→鹰 | +0.48 | medium | neutral→hawkish，分数 0.13→0.61（Δ+0.48）；近 30 天高置信支持言论 1 条 |

## 委员会综合立场（D138 记分卡）

> 口径：`综合 = 统一当前立场（言论+投票，时间衰减×可靠性）`；`近期 = 180 天 / τ45 时间衰减`；`长期画像 = 0.6×投票 + 0.4×言论，730 天 / τ365`；样本 n 为按「成员+日期」去重后的事件数。仅统计当前票委。

| 口径 | 综合 | 投票轴 | 言论轴 | 票委数 |
|------|------|--------|--------|--------|
| 近期（180d/τ45） | 0.499 | 0.236 | 0.617 | 12 |
| 长期（730d） | 0.204 | 0.058 | 0.422 | 12 |

### 言行不一（投票 vs 言论）

| 成员 | 投票轴 | 言论轴 | 差值 | 判定 |
|------|--------|--------|------|------|
| 洛里·洛根 | +0.24 | +0.83 | -0.59 | 言论比投票更鹰（表态强于行动） |
| 安娜·保尔森 | +0.20 | +0.69 | -0.49 | 言论比投票更鹰（表态强于行动） |
| 迈克尔·巴尔 | +0.20 | +0.78 | -0.58 | 言论比投票更鹰（表态强于行动） |

## 当前委员会成员

> 当年 12 位 FOMC 票委（7 理事 + 纽约联储主席 + 4 位轮值地区联储主席）。

| 中文名 | 姓名 | 职位/机构 | 最新言论/立场（日期+来源） | 鹰/鸽 | 综合（投票/言论/样本） |
|--------|------|----------|--------------------------|--------|------------------------|
| 凯文·沃什 | Kevin Warsh | 主席 / Board of Governors（常任票委） | 2026-12-18 longbridge：The Fed is rethinking how it signals interest rates. What could replace the ‘dot plot’? | 鹰（+0.54/1.00） ⚠️shift_to_hawk | （+0.41，投 +0.20，言 +0.45，n=11） |
| 菲利普·杰斐逊 | Philip N. Jefferson | 副主席 / Board of Governors（常任票委） | 2026-12-10 telegram:Financial_Express：美联储传声筒：美联储巴塞尔协议 III 规则预计以 4 比 3 通过 | 鹰（+0.49/0.31） | （+0.39，投 +0.20，言 +0.50，n=9/样本少） |
| 米歇尔·鲍曼 | Michelle W. Bowman | 负责监管事务的副主席 / Board of Governors（常任票委） | 2026-12-18 longbridge：The Fed is Rethinking Its Interest Rate Signaling: What Could Replace the Dot Plot? | 中性（+0.08/0.84） ⚠️shift_to_neutral | （+0.22，投 +0.20，言 +0.20，n=11） |
| 克里斯托弗·沃勒 | Christopher J. Waller | 理事 / Board of Governors（常任票委） | 2026-12-17 longbridge：Summary of Post-December Rate Hike Comments! Fed Officials Turn Aggressively Hawkish, with… | 鹰（+0.68/1.00） | （+0.59，投 +0.20，言 +0.65，n=15） |
| 杰罗姆·鲍威尔 | Jerome H. Powell | 理事 / Board of Governors（常任票委） | 2026-12-10 telegram:Financial_Express：美联储传声筒：美联储巴塞尔协议 III 规则预计以 4 比 3 通过 | — | （+0.23，投 +0.20，言 —，n=4/样本少） |
| 莉萨·库克 | Lisa D. Cook | 理事 / Board of Governors（常任票委） | 2026-12-18 telegram:theblockbeats：哈塞特：美联储可能操之过急，特朗普将决定美联储理事库克去留 | 鹰（+0.73/0.52） ⚠️shift_to_hawk | （+0.63，投 +0.36，言 +0.73，n=11） |
| 迈克尔·巴尔 | Michael S. Barr | 理事 / Board of Governors（常任票委） | 2026-12-15 telegram:Financial_Express：美联储巴尔金警告美国经济面临网络风险 | 鹰（+0.81/0.30） | （+0.57，投 +0.20，言 +0.78，n=8/样本少） ⚠️言行不一 |
| 约翰·威廉姆斯 | John C. Williams | FOMC 副主席 / 纽约联储主席（常任票委） | 2026-12-18 longbridge：New York Fed President Williams: AI-Driven Inflation May Require Higher Interest Rates | 鹰（+0.60/1.00） | （+0.56，投 +0.20，言 +0.60，n=13） |
| 安娜·保尔森 | Anna Paulson | 费城联储主席（2026 票委；下次 2029） | 2026-11-21 longbridge：Philadelphia Fed President Paulson: Does Not Rule Out Consecutive Rate Hikes, Emphasizes "… | 鹰（+0.69/0.73） | （+0.58，投 +0.20，言 +0.69，n=9/样本少） ⚠️言行不一 |
| 贝丝·哈马克 | Beth M. Hammack | 克利夫兰联储主席（2026 票委；下次 2028） | 2026-12-18 longbridge：Multiple Federal Reserve Officials Expect Further Rate Hikes in 2027 as AI Investment Beco… | 鹰（+0.74/0.96） | （+0.67，投 +0.40，言 +0.75，n=14） |
| 尼尔·卡什卡利 | Neel Kashkari | 明尼阿波利斯联储主席（2026 票委；下次 2029） | 2026-12-14 longbridge：Federal Reserve Officials Musalem Says "Several" Rate Hikes Needed to Bring Inflation Down… | 鹰（+0.60/0.47） | （+0.49，投 +0.24，言 +0.62，n=8/样本少） |
| 洛里·洛根 | Lorie K. Logan | 达拉斯联储主席（2026 票委；下次 2029） | 2026-11-13 telegram:Financial_Express：美国达拉斯联储主席洛丽·洛根表示，美联储应将为维持市场正常运作而购买的资产，与为货币政策操作而持有的资产区分开来，以便在金融市场承压时期更清楚地传达其意图。 | 鹰（+0.80/0.41） | （+0.65，投 +0.24，言 +0.83，n=9/样本少） ⚠️言行不一 |

## 地区联储主席（全部 12 位，含非 2026 票委）

> 所有地区联储主席都参加 FOMC 讨论并提交 SEP 预测；**非票委的言论是
> 判断未来投票倾向 / 政策转向的先行信号**，需持续跟踪。

| 中文名 | 姓名 | 职位/机构 | 最新言论/立场（日期+来源） | 鹰/鸽 | 综合（投票/言论/样本） |
|--------|------|----------|--------------------------|--------|------------------------|
| 苏珊·柯林斯 | Susan M. Collins | 波士顿联储主席（非 2026 票委；2028 轮值票委） | 2026-11-14 longbridge：Fed's Collins: Steady, Gradual Interest Rate Hikes Are Appropriate | 鹰（+0.77/0.38） | （+0.76，投 —，言 +0.76，n=3/样本少） |
| 约翰·威廉姆斯 | John C. Williams | FOMC 副主席 / 纽约联储主席（常任票委） | 2026-12-18 longbridge：New York Fed President Williams: AI-Driven Inflation May Require Higher Interest Rates | 鹰（+0.60/1.00） | （+0.56，投 +0.20，言 +0.60，n=13） |
| 安娜·保尔森 | Anna Paulson | 费城联储主席（2026 票委；下次 2029） | 2026-11-21 longbridge：Philadelphia Fed President Paulson: Does Not Rule Out Consecutive Rate Hikes, Emphasizes "… | 鹰（+0.69/0.73） | （+0.58，投 +0.20，言 +0.69，n=9/样本少） ⚠️言行不一 |
| 贝丝·哈马克 | Beth M. Hammack | 克利夫兰联储主席（2026 票委；下次 2028） | 2026-12-18 longbridge：Multiple Federal Reserve Officials Expect Further Rate Hikes in 2027 as AI Investment Beco… | 鹰（+0.74/0.96） | （+0.67，投 +0.40，言 +0.75，n=14） |
| 托马斯·巴尔金 | Thomas I. Barkin | 里士满联储主席（非 2026 票委；2027 轮值票委） | 2026-12-15 longbridge：Federal Reserve Official Barkin Warns: Technological Dependence Is Bringing New Vulnerabil… | 鹰（+0.56/0.91） | （+0.56，投 —，言 +0.56，n=5/样本少） |
| 谢丽尔·维纳布尔 | Cheryl Venable | 亚特兰大联储主席（非 2026 票委；2027 轮值票委） | 2026-12-15 telegram:Financial_Express：“美联储传声筒”澄清美联储点阵图低点传闻：并非博斯蒂克遗留旧预测 | — | （+0.00，投 —，言 +0.00，n=1/样本少） |
| 奥斯坦·古尔斯比 | Austan D. Goolsbee | 芝加哥联储主席（非 2026 票委；2027 轮值票委） | 2026-12-18 longbridge：Fed's Warnings on AI-Driven Inflation Grow Louder | 鹰（+0.62/1.00） | （+0.61，投 —，言 +0.60，n=10） |
| 阿尔贝托·穆萨莱姆 | Alberto G. Musalem | 圣路易斯联储主席（非 2026 票委；2028 轮值票委） | 2026-12-18 telegram:Financial_Express：美国亚特兰大联储候选人退出，该行或错失 2027 年投票权 | 鹰（+0.83/0.67） | （+0.86，投 —，言 +0.86，n=4/样本少） |
| 尼尔·卡什卡利 | Neel Kashkari | 明尼阿波利斯联储主席（2026 票委；下次 2029） | 2026-12-14 longbridge：Federal Reserve Officials Musalem Says "Several" Rate Hikes Needed to Bring Inflation Down… | 鹰（+0.60/0.47） | （+0.49，投 +0.24，言 +0.62，n=8/样本少） |
| 杰弗里·施密德 | Jeffrey R. Schmid | 堪萨斯城联储主席（非 2026 票委；2028 轮值票委） | 2026-11-16 longbridge：International ／ Kansas City Fed President Schmid: Inflation Remains Overheated, Fed Needs … | 鹰（+0.74/0.31） | （+0.79，投 —，言 +0.78，n=6/样本少） |
| 洛里·洛根 | Lorie K. Logan | 达拉斯联储主席（2026 票委；下次 2029） | 2026-11-13 telegram:Financial_Express：美国达拉斯联储主席洛丽·洛根表示，美联储应将为维持市场正常运作而购买的资产，与为货币政策操作而持有的资产区分开来，以便在金融市场承压时期更清楚地传达其意图。 | 鹰（+0.80/0.41） | （+0.65，投 +0.24，言 +0.83，n=9/样本少） ⚠️言行不一 |
| 玛丽·戴利 | Mary C. Daly | 旧金山联储主席（非 2026 票委；2027 轮值票委） | 2026-11-19 longbridge：[External Economy] Fed Governor Waller Suggests a 50-Basis-Point Rate Hike in December; Sa… | 鹰（+0.65/0.63） | （+0.62，投 —，言 +0.62，n=5/样本少） |

## 候补成员（Alternates）

| 中文名 | 姓名 | 职位/机构 |
|--------|------|----------|
| 谢丽尔·维纳布尔 | Cheryl Venable | Interim President / Atlanta |
| 奥斯坦·古尔斯比 | Austan D. Goolsbee | President / Chicago |
| 苏什米塔·舒克拉 | Sushmita Shukla | First Vice President / New York |
| 托马斯·巴尔金 | Thomas I. Barkin | President / Richmond |
| 玛丽·戴利 | Mary C. Daly | President / San Francisco |

---

## FOMC 票委轮换（2027-2029）

| 年份 | 票委联储 | 候补 |
|------|---------|------|
| 2027 | Atlanta, Chicago, New York, Richmond, San Francisco | Boston, Cleveland, Kansas City, New York, St. Louis |
| 2028 | Boston, Cleveland, Kansas City, New York, St. Louis | Chicago, Dallas, Minneapolis, New York, Philadelphia |
| 2029 | Chicago, Dallas, Minneapolis, New York, Philadelphia | Atlanta, Cleveland, New York, Richmond, San Francisco |

> 纽约联储以第一副主席作为主席的候补；理事为常任票委。

## 数据源

- 成员/投票权/轮换：federalreserve.gov/monetarypolicy/fomc.htm
- 完整领导名单/Board 职衔：federalreservehistory.org/people/current-fed-leaders
- 会议决议/票数：FOMC 声明原文 + FRED DFEDTARU/DFEDTARL
- 成员言论：raw_items 预采集（`scripts/extract_fomc_member_news.py`）
