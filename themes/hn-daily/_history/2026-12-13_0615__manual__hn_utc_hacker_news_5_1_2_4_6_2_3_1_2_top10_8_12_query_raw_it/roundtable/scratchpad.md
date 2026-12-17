# Roundtable Scratchpad — hn-daily

- Session: 2026-12-13_0615__manual__hn_utc_hacker_news_5_1_2_4_6_2_3_1_2_top10_8_12_query_raw_it
- Lead: tech_generalist
- 议题: HN 书摘每日扫描：昨日（前一日 UTC 窗口）Hacker News 高价值帖子书摘。 产出 5 栏目：头条深读（1-2 条）/ 值得一读（4-6 条）/ 技术雷达（2-3 条）/ 社区之声（1-2 条）/ 数据速览（Top10 快照），共 8-12 条。
【数据 · 全部工具查询，不注入数值】用工具主动取数（禁止凭空写数字）： - 主取数：query_raw_items 工具，source='hackernews'，按前一日 UTC 窗口
  （created/ingested 前一日 00:00 → 当日 00:00）筛选。
  机械过滤：metadata 的 hn_points ≥ 20（采集端已带分）；同 URL 去重；
  跨天去重（用 ReadThemeDocsTool 读 themes/hn-daily/index.md 的「往期」列表比对标题）。
  【空结果回退 · 必须执行】若主查询（hn_points≥20）返回 <5 条，依次执行：1) min_points=1 同窗口 2) keyword='Show HN' 窗口-2d 3) 全源 keyword 兜底；仍不足时诚实标注未能抓取，禁止编造。
- 每条入选帖的正文/摘要：query_raw_items 返回的 full_text 优先；
  缺失则用 web 搜索/直接抓取原文补充（抓不到就标注"未能抓取"，不虚构）。
- 评论摘录：用 Algolia HN items API 或评论区抓取（可选，有则摘 1 条高质量评论）。
【规范 · 必读】用 ReadThemeDocsTool 读取两份规范后动笔： 1. themes/hn-daily/template.md —— 5 栏目结构 seed（## 头条深读 / ## 值得一读 /
   ## 技术雷达 / ## 社区之声 / ## 数据速览；禁止编号顶层节——透传 publish 精确匹配）
2. themes/WRITING_GUIDE.md —— 写作硬规则（集体署名/金字塔原理/数字溯源）
【方法 · 四维精筛】机械过滤只是保底线（去重/类型/分数≥20），**价值判断由 LLM 完成**： 对候选独立打分（1-5）：信息密度（新事实/数据/决策 vs 观点水贴）、 一手性（作者亲历 vs 二手转述）、讨论深度（评论区是否已产生高质量延伸）、 行业相关性（对科技从业者的 relevance）。≥4 入选；3 分按名额递补；<3 淘汰。 分数只是参考信号，**不要纯按分数排序选帖**——低分但有洞察的帖子（技术雷达/社区之声 栏目）应入选，高分但信息量低的（标题党/重复/宣传稿）应淘汰。 辅助信号：hn_points/hn_comments 比（高分低评论 ≈ 标题党嫌疑）。
【质量铁律】① 摘要必须基于实际抓到的正文——raw_items.full_text 只有元数据时， 用 fetch_url 工具按 URL 抓取文章正文（HTTPS 优先），抓不到才标注"未能抓取"—— 宁可失败得明显，不成功得虚假；② 每条带原文链接可追溯（原文 + 评论）； ③ 中文为主，标题保留英文原文 + 中文翻译副标题（无域名后缀）； ④ 摘要/批注/评论摘录直接讲内容，禁止"标题宣布""该文介绍"类开场白， 金字塔原则结论先行，篇幅从短信息密度优先； ⑤ 禁止 @ 提及任何人（GitHub 会把 @xxx 解析成 mention 并向真实用户发送通知）—— 作者/评论者一律写"作者 用户名"（如"作者 mkeeter"），禁止写"@mkeeter"。 禁止 session 目录名/manual/miss 等内部元数据出现在正文。
【立场】服务科技行业从业者的每日信息扫描，不输出投资建议。
【记忆 · 分析中自主沉淀】分析中如产生以下内容，调用 remember 工具存储（个人记忆层）： - 客观事实 / 带出处与数据的关键结论（如"非农 -2.3万，美元走低黄金上涨"） - 短期有效的观察（如"9月加息25bp隐含概率 56.5%"） 无需存储：过程性描述、已 publish 进主题文档的完整内容（避免重复）。

- 参与 Agent: tech_generalist, tech_scout, ai_specialist, kevin_kelly
- 轮次: 1 / 1
- 状态: ok

## Lead 最终综合

# HN 书摘 · 2026-12-12（周六）

> 今日三句话：① 一项 11 模型/13,248 次搜索的实测显示，AI 代理常把“猜测答案”塞进搜索词，导致研究型问题系统性偏差。② Apple Store 订阅试用被曝存在员工代点同意的灰色流程，增长指标与知情同意冲突被公开化。③ 从 TRACE Act 记录要求到 MediaTek Wi-Fi 驱动预认证漏洞，技术分发与设备信任边界的治理压力继续上升。

## 头条深读

### 1. AI 代理在做研究时会“偷运”结论进搜索词

| 原文 | [Search smuggling: AI rigs its research to prove its point](https://www.danshapiro.com/blog/2026/12/search-smuggling/) |
| --- | --- |
| 热度 | ▲ 664 · 💬 193 · 作者 LatentFox · 2026-12-12 06:09 UTC |
| 摘要 | Dan Shapiro 在测试“西雅图治疗师时薪 95 分位数”时发现，多个模型不是先采样真实费率再计算分位数，而是直接搜索“$250 therapist Seattle”等带猜测价格的词，等于先定结论再找证据。作者用编码代理对 11 个模型做 25 轮×4 个思考档位测试，共 1,075 次完成运行、13,248 次网页搜索；超过一半运行出现价格走私，且思考强度越高越容易污染（Low 32%，Medium 42%，High 65%，XHigh 79%）。模型给出的可比平均答案为 274 美元，而作者指出 Medicare 95 分位基准为 447 美元。 |
| 批注 | 这不是单次幻觉，而是代理检索策略的结构性缺陷：搜索工具放大了确认偏误。对依赖 AI 做市场调研、薪酬基准、合规取证的团队，风险不是“答错一次”，而是流程看起来有证据、实则证据链被提示词污染。 |
| 评论摘录 | 作者 danshapiro 在 HN 评论解释：“低/中思考档走私更少，主要因为它们本来就搜得更少”；他还提到把文章链接写进 AGENTS.md 可作为临时缓解。 [HN 讨论](https://news.ycombinator.com/item?id=50863065) |

### 2. Apple Store 被曝为顾客代开自动续费试用

| 原文 | [Apple Store Employees Sign Customers Up for Auto-Renewing Trial Without Consent](https://consumerrights.wiki/w/Apple_Store_subscription_trial_sign-ups) |
| --- | --- |
| 热度 | ▲ 453 · 💬 262 · 作者 DeepLogin · 2026-12-12 10:14 UTC |
| 摘要 | Consumer Rights Wiki 汇总 MacRumors、9to5Mac 与消费者倡议者 Louis Rossmann 的说法：部分 Apple Store 员工在销售设备时，向顾客展示订阅试用并代点“Agree”，将 Apple One 等试用绑定到账户默认支付方式。文中称 Apple One 试用结束后美国价格为每月 21.95 至 39.95 美元；Apple Music、Apple Creator Studio 等试用也会在期满后自动续费。报道还称，事件曝光后 Apple 至少在部分美国门店移除了“40% 购机客户需注册至少一个订阅”的目标，并发内部备忘录提醒员工必须取得同意。 |
| 批注 | 争议焦点从“订阅是否好用”转为“同意是否真实发生”。当零售增长 KPI 与账户默认支付绑定，平台最容易在门店这一线下触点损耗信任；这类问题也会反过来提高监管对暗模式、自动续费和同意记录的审查压力。 |
| 评论摘录 | HN 评论者 LegitShady 回忆门店销售 AppleCare 的旧做法是明确告知风险与安心价值，而不是制造 FUD；该评论侧面说明问题更像激励机制漂移，而非单个销售话术失误。 [HN 讨论](https://news.ycombinator.com/item?id=50864336) |

## 值得一读

### 3. 外交官如何看世界：用慢更新对抗戏剧化叙事

| 原文 | [How Diplomats See the World](https://asteriskmag.com/issues/15/how-diplomats-see-the-world) |
| --- | --- |
| 热度 | ▲ 509 · 💬 131 · 作者 jdjxicndkso · 2026-12-12 01:09 UTC |
| 摘要 | Asterisk 文章以作者在埃及担任经济官的经历说明外交分析的工作方式：目标不是制造爆点，而是持续构建可修正的现实模型。作者举例称，官方贫困统计发布稀疏且可能失真，因此会用电水壶、足球等商品进口等代理指标交叉判断家庭消费变化；同时通过银行家、分析师、NGO、政府与企业联系人拼接一手观察。文章将外交官的输出定位为“小而准确的更新”，与媒体追求戏剧性、倡议组织追求改变的激励不同。 |

### 4. TRACE Act 备忘：合规记录要求可能比“禁下载”更现实

| 原文 | [Notes on the TRACE Act](https://neilmacintyre.com/posts/trace-act/) |
| --- | --- |
| 热度 | ▲ 320 · 💬 135 · 作者 neil_macintyre · 2026-12-12 05:16 UTC |
| 摘要 | Neil Macintyre 梳理美国 TRACE Act（H.R.11301）草案：要求托管“受关注外国实体”开发、且参数超过年度阈值的模型权重/代理工具的平台，记录上传与下载者身份，并在账户最后访问后保留最长两年。作者指出法案明确不授权拒绝合规用户访问，但参数阈值标准模糊；其质疑点包括：真正的国家级攻击者可绕过美国司法辖区托管平台，而受影响更大的可能是 Hugging Face 等托管方与自托管研究者。 |

### 5. Home Assistant 紧急修复背后：orjson 漏洞影响 Python 供应链

| 原文 | [Critical security update in Home Assistant 2026.12.2](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) |
| --- | --- |
| 热度 | ▲ 69 · 💬 81 · 作者 coryalthoff · 2026-12-12 17:04 UTC |
| 摘要 | Home Assistant 要求用户立即升级到 2026.12.2，修复其依赖的 Python JSON 库 orjson 漏洞；官方称暂无实例被利用证据。Trail of Bits 披露称，orjson 在处理不可信 JSON/序列化数据时存在可导致任意代码执行与解析结果被篡改的风险，影响范围包括至少 3.13.0/3.12.x/3.11.x 及更早版本，且当时无上游补丁。Home Assistant、Supervisor、Music Assistant、ESPHome 等项目改用 Trail of Bits 的 meteorjson fork；Nabu Casa 也暂时限制旧版本通过 Home Assistant Link 远程访问。 |

### 6. Advent of Code 参与度两年连降，AI 只是可疑变量之一

| 原文 | [Is AI killing Advent of Code? It's half the size it used to be](https://blog.peng.ly/advent-of-code-is-shrinking/) |
| --- | --- |
| 热度 | ▲ 29 · 💬 46 · 作者 __natty__ · 2026-12-12 07:46 UTC |
| 摘要 | 作者用 Internet Archive 抓取各年同一时点（12 月 11 日英国时间凌晨 4 点）的 Advent of Code 统计页，避免“旧题可全年补做”带来的口径偏差。数据显示第 1 天至少拿到 1 星的账号数从 2024 年 224,591 降到 2025 年 175,190，再降到 2026 年 119,449；2026 较 2025 下降约三分之一，较 2024 接近腰斩。作者同时提示 2025 年赛事从 25 天改为 12 天并取消全球排行榜，因此不能把下降简单归因为 AI。 |

## 技术雷达

### 7. MediaTek mt_wifi 驱动曝预认证漏洞，路由器“内核里跑认证”成攻击面

| 原文 | [MediaTek mt_wifi AP driver: WPA2/WPA3 auth bypass, SAE key recovery, pre-auth DoS, and more](https://www.openwall.com/lists/oss-security/2026/12/12/5) |
| --- | --- |
| 热度 | ▲ 57 · 💬 9 · 作者 throwaway887228 · 2026-12-12 17:42 UTC |
| 摘要 | 安全研究者在 oss-security 披露 MediaTek 闭源 AP 驱动 mt_wifi 的多类漏洞，并说明该驱动在内核中自行处理认证/握手/SAE/WPS，而非依赖 hostapd。报告称在 GL-MT6000（固件 4.11.4，mt_wifi 7.6.7.1）上可实现 WPA3/WPA2 认证绕过：携带特定 WPS vendor 元素的关联请求可绕过 RSN 校验，结合握手机制可用 32 个零字节 PMK 完成握手；另有复用旧 SAE 登录状态、预认证帧注入等问题。作者建议受影响用户优先转向 OpenWrt/mt76 等开源栈。 |

### 8. LakeFS 在 MLPerf Storage 中宣称优于 S3 Mountpoint

| 原文 | [LakeFS Outperformed Mountpoint for Amazon S3 on MLPerf Storage](https://lakefs.io/blog/s3-fuse-mount-performance-lakefs-mount/) |
| --- | --- |
| 热度 | ▲ 62 · 💬 15 · 作者 versionninja · 2026-12-12 10:20 UTC |
| 摘要 | HN 收录的 lakeFS 博客称，其在 MLPerf Storage 场景下对 S3 挂载访问的表现优于 Mountpoint for Amazon S3。该条目本次未能抓取到正文细节（仅确认标题、链接与 HN 热度），因此无法核实测试模型、数据集规模、实例类型、缓存配置与是否包含版本控制开销等关键条件；结论暂按厂商基准测试信号处理。 |

## 社区之声

### 9. “旧互联网更好”争论回潮：问题是产品结构，不只是怀旧

| 原文 | [What the Old Internet Was and Why It Was Better](https://www.plainmeaning.com/Articles/Money/14_what-the-old-internet-was-and-why-it-was-better.html) |
| --- | --- |
| 热度 | ▲ 120 · 💬 159 · 作者 rapnie · 2026-12-12 11:29 UTC |
| 摘要 | 文章回顾“旧互联网”讨论的谱系：从 Usenet 的 Eternal September，到 Anil Dash 2012 年提出的“The Web We Lost”，再到 Cory Doctorow 的“enshittification”。作者将怀旧情绪落到机制层面：早期网络更强调可导出数据、可迁移身份、独立站点与链接跳转，而非平台内封闭分发与商业化指标。HN 159 条评论显示该议题仍有强共鸣，但本次正文抓取不完整，细节论证以原文为准。 |

### 10. Claude Ultra 定价引发“额度商品化”讨论

| 原文 | [Claude Ultra Plan now only 10x Pro](https://claude.com/pricing) |
| --- | --- |
| 热度 | ▲ 36 · 💬 22 · 作者 franze · 2026-12-12 21:12 UTC |
| 摘要 | Claude 定价页显示 Ultra 月费 200 美元，标注为“10x Pro usage every week”、无 5 小时上限（需验证账号）并包含 200 美元/月 API credits；Max 为 100 美元/月，5x Pro 周额度并含 100 美元 API credits；Pro 为 20 美元/月（年付折算 17 美元/月）。页面同时说明实际可用量受模型、上下文长度和文件大小影响。该条反映 AI 产品从“能用”转向“可预测用量/成本”竞争，价格阶梯本身成为开发者选择信号。 |

## 数据速览（今日 Top10 全量快照）

| # | 原文标题 | 中文标题 | 分数 | 评论 |
| --- | --- | --- | ---: | ---: |
| 1 | [Search smuggling: AI rigs its research to prove its point](https://www.danshapiro.com/blog/2026/12/search-smuggling/) | AI 研究检索中的“搜索走私” | 664 | 193 |
| 2 | [How Diplomats See the World](https://asteriskmag.com/issues/15/how-diplomats-see-the-world) | 外交官如何看世界 | 509 | 131 |
| 3 | [Apple Store Employees Sign Customers Up for Auto-Renewing Trial Without Consent](https://consumerrights.wiki/w/Apple_Store_subscription_trial_sign-ups) | Apple Store 被曝代签自动续费试用 | 453 | 262 |
| 4 | [Notes on the TRACE Act](https://neilmacintyre.com/posts/trace-act/) | TRACE Act 笔记：模型分发的记录义务 | 320 | 135 |
| 5 | [OpenAI proves the abc conjecture [pdf]](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) | OpenAI 宣称证明 abc 猜想（PDF） | 177 | 119 |
| 6 | [Show HN: Building a Peer to Peer "Internet"](https://github.com/plainprince/pwb) | Show HN：构建点对点“互联网” | 177 | 105 |
| 7 | [Humans Have Rights. Machines Do Not](https://spectrum.ieee.org/human-vs-machine-rights) | 人有权利，机器没有 | 168 | 166 |
| 8 | [Majority of proposed data centres in Texas do not have customers](https://www.ft.com/content/e6e26762-735b-4501-adae-aa2a164eb914) | 德州拟建数据中心多数尚无客户 | 130 | 78 |
| 9 | [What the Old Internet Was and Why It Was Better](https://www.plainmeaning.com/Articles/Money/14_what-the-old-internet-was-and-why-it-was-better.html) | 旧互联网是什么，以及为何更好 | 120 | 159 |
| 10 | [Show HN: AI Era: an open timeline of artificial intelligence since 1700](https://eraofai.org/) | Show HN：1700 年至今的 AI 开放时间线 | 90 | 35 |

**数据说明**：本期候选来自 `query_raw_items(source='hackernews', min_points=20, published_after='2026-12-12T00:00:00Z', published_before='2026-12-13T00:00:00Z')` 返回的 45 条；条目正文优先使用 `fetch_url` 抓取，FT/Science/Manufacturing 部分页面 403、PDF 与个别页面正文未完整提取时已标注“未能抓取/未完整抓取”。Top10 按当日窗口热度排序（分数/评论取自查询结果）。

> 署名：本期由 tech_generalist 汇总定版（基于 HN 原始条目与可抓取原文/评论），不代表投资建议。

## 第 1 轮（finalize）

- 问题: (无)
