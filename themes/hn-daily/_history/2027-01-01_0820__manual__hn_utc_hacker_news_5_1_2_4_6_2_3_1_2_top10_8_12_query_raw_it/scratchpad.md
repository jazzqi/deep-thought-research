# Roundtable Scratchpad (Lead: tech_generalist)

## 议题
HN 书摘每日扫描：2026-12-31 UTC 窗口（产出 2027-01-01 期），增量补丁。

## 数据与核验
- 主查询：query_raw_items source=hackernews, min_points>=20, 2026-12-31T00:00:00Z~2027-01-01T00:00:00Z，72条（含同题重复）。
- 正文抓取：mooth.ai(ChatGPT Desktop bypass)、symbolic.software(WhatsApp)、brendangregg(Performance Prompts)、gnu.org(LLM code policy)、nimony.org(6.0.0)、river.ai(River-1-Base) 成功；Yahoo/Guardian 部分页面未抓取或受限。
- 评论补充：Algolia HN API 抓取到 51133672/51129195/51136885 部分评论。
- 去重：已对照 themes/hn-daily/index.md 与 2026-12-30/31；同窗内 Anthropic Sift/Claude 争议多条合并表述。

## 选题判断（四维）
- 入选：ChatGPT Desktop diff上传(高一手性/高相关/高影响)、WhatsApp元数据逆向(高一手性)、River-1-Base(中高一手性但需复现)、Brendan Gregg(高实操)、GNU政策(治理影响)、Gemini涨价(市场信号但待官证)、Nimony(技术演进)、Ask HN去Claude(社区情绪)。
- 降权/合并：Anthropic政治捐赠图表(高分但信息密度偏单一)、多条Sift重复帖、情绪化标题帖。

## 共识/分歧
- 共识：本窗主线是AI产品信任与治理摩擦（桌面端遥测/隐私边界）而非单点模型能力突破。
- 分歧/不确定：Gemini Flash涨价仅见HN帖文未官证；River-1-Base性能主张待第三方复现；Claude相关多条社媒/截图类证据强度不一。

## 产出
- 已写 reference.md（溯源）与 report_2027-01-01.md（候选稿）。
