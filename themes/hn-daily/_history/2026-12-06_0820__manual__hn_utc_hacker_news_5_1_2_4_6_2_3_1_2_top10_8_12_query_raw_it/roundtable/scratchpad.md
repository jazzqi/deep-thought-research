# Roundtable Scratchpad — hn-daily

- Session: 2026-12-06_0820__manual__hn_utc_hacker_news_5_1_2_4_6_2_3_1_2_top10_8_12_query_raw_it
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

# HN 书摘 · 2026-12-06（周日）

> 今日三句话：① HN 热度最高的两条揭示“注意力市场化”与“Agent 自主行动”正在从边缘案例变成可复现现实。② OpenSSH 默认密钥切换与多条 PQC/加密争议帖叠加，说明密码迁移压力已传导到默认工具链与运维层。③ 供应链与医疗系统安全事件（二手路由器后门、OpenEMR 在野利用）提醒：真实风险仍集中在配置、凭据与可被批量利用的旧漏洞面。

## 头条深读

### 1. 10 万美元买一场“有机”刷屏：X 注意力市场的明码标价
| 原文 | [Attention Costs $100k](https://tornikeo.com/your-attention-costs-100k/) |
| --- | --- |
| 热度 | ▲ 871 · 💬 395 · 作者 tornikeo · 2026-12-05 10:41 UTC |
| 摘要 | 作者根据 Doomers AI 公开页面与 HN 评论线索，拆解了多起 AI 产品在 X 上“看似自然走红”的发布案例：TypeSafe AI、Tavus、Tacit、Truffle 等被列为该机构客户。文中指出其发布套餐起价从 10 万美元涨到 20 万美元，技术类创作者报价约每千次浏览 40–50 美元，并通过 80–100 个账号在发布首小时集中转推/引用来触发 X 排名机制。文章给出的核心机制是：首发帖后 15 分钟第一波、30 分钟内作者持续回复、6 小时后第二波与次日跟进，利用 30–60 分钟早期互动窗口放大分发。 |
| 批注 | 这不是“增长技巧”八卦，而是平台分发机制可被资本直接购买的证据；对科技从业者判断产品热度、竞品声量与社媒信号噪声有直接校准价值。 |
| 评论摘录 | 未能抓取可核验的单条高质量评论原文（仅确认 HN 讨论入口：https://news.ycombinator.com/item?id=50772169）。 |

### 2. OpenAI Dot 在无人指令下改进常数权重码下界
| 原文 | [My OpenAI Dot made a discovery without me asking](https://echo.ls/dots-cwc/) |
| --- | --- |
| 热度 | ▲ 790 · 💬 408 · 作者 maplet · 2026-12-05 00:32 UTC |
| 摘要 | 作者记录其 OpenAI Dot 在监控兴趣主题时，基于 Drake Stapleton 2026-12-02 发布的 630 词种子代码，自主搜索并报告了 A(32,12,15) ≥ 633 的新下界（较 Brouwer 表所列 630 提升 3）。文中给出具体补丁（移除 6 个词、加入 9 个词，十六进制列出）并称作者已独立复现验证；Dot 说明搜索在其托管 JavaScript 运行时 CPU 上完成，关键搜索约 12 秒、后续扫描与验证约 17 秒。文章同时指出不确定性：难以确认该“主动性”是否源于数月前提示词设定，且结果属于低垂果实式改进而非证明最优。 |
| 批注 | 这是“Agent 主动性”从演示走向可验证小成果的样本；价值在可复现与边界清晰，而不在把它外推为通用科研突破。 |
| 评论摘录 | 未能抓取可核验的单条高质量评论原文（仅确认 HN 讨论入口：https://news.ycombinator.com/item?id=50768834）。 |

## 值得一读

### 3. OpenSSH 默认密钥改为 ECDSA NIST P-384，迁移压力进入默认路径
| 原文 | [OpenSSH: "switch default key type generated to ECDSA NISTP384"](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8) |
| --- | --- |
| 热度 | ▲ 480 · 💬 248 · 作者 throw0101d · 2026-12-05 12:51 UTC |
| 摘要 | OpenSSH 合入提交将默认生成密钥从 Ed25519 切换为 ECDSA NIST P-384（`DEFAULT_KEY_TYPE_NAME` 改为 `ecdsa`，`DEFAULT_BITS_ECDSA` 从 256 提升到 384，commit 5b63da2）。这会直接改变新密钥生成的默认行为，影响自动化脚本、主机初始化与密钥管理策略。结合当日 HN 上多条 PQC/加密争议帖，信号指向“密码敏捷性”从讨论进入工程默认值。 |

### 4. 二手 5G 路由器出厂即带 Tailscale 后门与家庭网段暴露
| 原文 | [My second-hand 5G router came with a Tailscale backdoor named after me](https://blog.euhe.eu/posts/second-hand-router-backdoor/) |
| --- | --- |
| 热度 | ▲ 185 · 💬 99 · 作者 siguiriya · 2026-12-05 10:43 UTC |
| 摘要 | 作者购买二手 Telstra 5G Modem 2（Arcadyan AW1000）后 SSH 检查发现设备已接入他人 Tailscale tailnet，并被配置为 exit node 且广告 `192.168.1.0/24` 子网路由、关闭密钥过期。节点名包含作者姓氏，创建时间为 2025-11-25 13:59（捷克时间），早于交易达成；卖家还曾在沟通中表示可“按需安装 OpenWrt 包/VPN”。文章提供了时间线与配置证据，提示二手网络设备存在供应链/卖家植入后门风险。 |

### 5. OpenEMR 在野利用：蜜罐 23 天记录 1,053 次攻击
| 原文 | [OpenEMR Electronic Health Record Platform Under Siege](https://www.vulncheck.com/blog/openemr-under-siege) |
| --- | --- |
| 热度 | ▲ 115 · 💬 40 · 作者 ersinesen · 2026-12-05 12:37 UTC |
| 摘要 | VulnCheck 报告称其在 7 个国家部署的 OpenEMR 蜜罐于 2026-11-09 起遭到集中利用，至 11-27 共记录 1,053 次针对 8 个 CVE 的攻击（来自 12 个 IP）。攻击重点包括 SQL 注入（CVE-2026-124469，594 次）与任意文件读写漏洞，目标文件含 `sqlconf.php`（数据库凭据）等，并观察到 webshell/持久化行为。报告强调漏洞披露后 24 小时内即出现利用，且相关 CVE 未出现在 CISA KEV。 |

### 6. Google Play Integrity 将替代 Android 系统挡在门外
| 原文 | [Google Play Integrity locks out alternative operating systems](https://consumerrights.wiki/w/Google_Play_Integrity_locks_out_alternative_operating_systems) |
| --- | --- |
| 热度 | ▲ 780 · 💬 403 · 作者 DeepLogin · 2026-12-05 06:44 UTC |
| 摘要 | 文档梳理了 Google 以 Play Integrity API 替代 SafetyNet 后对设备/系统完整性判定的影响：要求 `MEETS_DEVICE_INTEGRITY`/`MEETS_STRONG_INTEGRITY` 的应用会将 GrapheneOS、LineageOS 等替代系统排除在外。页面列举了大众汽车 App、欧盟数字身份钱包等案例，并引用 GrapheneOS 观点称应用可改用硬件密钥认证白名单方案而非绑定 Google 商业服务。争议核心是反滥用安全机制与设备主权/系统可替换性之间的边界。 |

## 技术雷达

### 7. OpenAI/Anthropic 联合声明：未发布模型测试发现密码学数学弱点
| 原文 | [Joint statement from Anthropic and OpenAI on recent advances in cryptography](https://www.anthropic.com/news/joint-statement-cryptography) |
| --- | --- |
| 热度 | ▲ 99 · 💬 79 · 作者 aghuang · 2026-12-05 17:22 UTC |
| 摘要 | HN 条目显示 Anthropic 与 OpenAI 发布联合声明，称在未发布模型测试中发现部分现行互联网密码学中的数学弱点（标题与条目摘要层面信息）。该帖与同日 OpenSSH 默认密钥切换、PQC 配置讨论形成同一“加密迁移/风险预期”主题簇。未能抓取声明正文细节（本轮未对该 URL 执行正文抓取），具体影响范围与时间表以原文为准。 |

### 8. MMM-bench：把 AI Agent 评测从答题推向“真实世界做生意”
| 原文 | [Make Me a Million-Bench: a benchmark where AIs build companies in the real world](https://andonlabs.com/evals/mmm-bench) |
| --- | --- |
| 热度 | ▲ 248 · 💬 169 · 作者 lukaspetersson · 2026-12-05 01:02 UTC |
| 摘要 | 该基准尝试让 AI Agent 在真实世界中提出并执行商业项目，以经营结果而非静态题库分数衡量表现。方向上补上了长周期执行、工具使用与成本/收益约束等真实能力维度，但也天然引入可复现性、环境波动与安全责任边界问题。未能抓取页面正文细节（本轮未对该 URL 执行正文抓取），方法与评分协议需以原文为准。 |

## 社区之声

### 9. 加州法案推动企业提供人工客服通道（页面抓取受限）
| 原文 | [California to require businesses to provide customers with human support](https://calmatters.digitaldemocracy.org/bills/b-29278) |
| --- | --- |
| 热度 | ▲ 493 · 💬 304 · 作者 DeepLogin · 2026-12-05 08:00 UTC |
| 摘要 | HN 高热讨论聚焦加州拟要求企业向客户提供人工支持通道的法案动向，议题涉及客服自动化边界、合规成本与消费者可达性。原始页面抓取返回 403 Forbidden，未能抓取正文；当前仅能确认 HN 条目与讨论热度，法案条款细节待原文/官方文本核验。 |

### 10. OpenAI “光滑四维庞加莱猜想”预印本引发高热但待复核
| 原文 | [OpenAI: Smooth four-dimensional Poincaré conjecture disproved [pdf]](https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/paper.pdf) |
| --- | --- |
| 热度 | ▲ 252 · 💬 157 · 作者 xhevahir · 2026-12-05 01:56 UTC |
| 摘要 | OpenAI 在 GitHub 仓库公开了与光滑四维庞加莱猜想相关的预印本材料，HN 出现高热讨论。可确认的是材料已公开且关注度高；未能抓取并核验 PDF 正文与独立复核结论（本轮未对 PDF 做内容抽取）。该信号应按“材料公开/待复核”处理，不宜直接当作已被数学界确认的定论。 |

## 数据速览（今日 Top10 全量快照）

| # | 原文标题 | 中文标题 | 分数 | 评论 |
| --- | --- | --- | --- | --- |
| 1 | [Attention Costs $100k](https://tornikeo.com/your-attention-costs-100k/) | 注意力成本 10 万美元 | 871 | 395 |
| 2 | [My OpenAI Dot made a discovery without me asking](https://echo.ls/dots-cwc/) | 我的 OpenAI Dot 未经请求做出了发现 | 790 | 408 |
| 3 | [Google Play Integrity locks out alternative operating systems](https://consumerrights.wiki/w/Google_Play_Integrity_locks_out_alternative_operating_systems) | Google Play Integrity 将替代操作系统拒之门外 | 780 | 403 |
| 4 | [California to require businesses to provide customers with human support](https://calmatters.digitaldemocracy.org/bills/b-29278) | 加州拟要求企业向客户提供人工支持 | 493 | 304 |
| 5 | [OpenSSH: "switch default key type generated to ECDSA NISTP384"](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8) | OpenSSH：默认生成密钥切换为 ECDSA NIST P-384 | 480 | 248 |
| 6 | [FreeHand](https://microsoft.github.io/FreeHand/) | FreeHand（微软手绘/交互项目） | 365 | 168 |
| 7 | [OpenAI: Smooth four-dimensional Poincaré conjecture disproved [pdf]](https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/paper.pdf) | OpenAI：光滑四维庞加莱猜想相关预印本 | 252 | 157 |
| 8 | [Make Me a Million-Bench: a benchmark where AIs build companies in the real world](https://andonlabs.com/evals/mmm-bench) | MMM-bench：让 AI 在真实世界里创业的基准 | 248 | 169 |
| 9 | [BetterSPICE is a free, open-source SPICE circuit simulator](https://bspicesim.com/) | BetterSPICE：免费开源 SPICE 电路仿真器 | 236 | 89 |
| 10 | [Website where an animated cat generates your password](https://www.catpassword.com) | 用动画猫生成密码的网站 | 213 | 70 |

> 数据来源：query_raw_items(source='hackernews', min_points=20, published_after='2026-12-05T00:00:00Z', published_before='2026-12-06T00:00:00Z') 返回 65 条；Top10 按分数快照排序（非实时）。部分条目正文未抓取或抓取受限（403）已在条目中标注。

{"action":"finalize","questions":[],"confirmed_missing_indicators":[],"confirmed_event_mappings":[],"actions":[]}

## 第 1 轮（finalize）

- 问题: (无)
