# Roundtable Scratchpad — hn-daily

- Session: 2026-12-29_0820__manual__hn_utc_hacker_news_5_1_2_4_6_2_3_1_2_top10_8_12_query_raw_it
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

# HN 书摘 · 2026-12-28（周一）

> 今日三句话：① Ansible Galaxy 遭零日入侵后下线，基础设施自动化供应链的信任链再次暴露单点风险。② 中国护照签发证书出现可实破 RSA 弱密钥，说明密码学实现缺陷仍在真实政务 PKI 中存活。③ Apple Silicon 上的 Linux 功耗优化取得 32%–64% 实测降幅，硬件可用性差距继续缩小。

## 头条深读（1-2 条）

### 1. Ansible Galaxy 官方注册表疑似遭零日入侵后下线

| 原文 | [Major Breach of Ansible's Official Registry](https://lava.security/blog/ansible-galaxy-compromise) |
| --- | --- |
| 热度 | ▲141 · 💬32 · 作者 geerlingguy · 2026-12-28 17:00 UTC（HN Points: 36） |
| 摘要 | Lava Security 称于 2026-12-26 发现攻击者利用零日漏洞入侵 Ansible Galaxy 生产基础设施，并于当日向 Red Hat 报告；Galaxy 随后下线，Ansible 社区团队于 2026-12-28 公开确认安全事件并表示调查期间保持离线。文章指出 Galaxy 承载数千集合与数亿次下载，风险在于受信任集合/角色可能被植入恶意更新，且版本固定也无法保证从被入侵注册表下载到的代码与原始审核版本一致。Lava 建议 2026-12-07 后下载过集合的组织做完整性核验，并在下线期间通过其免费工具扫描 GitHub 来源集合（不替代完整性校验）。 |
| 批注 | 这是直接命中 CI/CD 与基础设施自动化“上游信任”的供应链事件：影响面不止开发机，而是可能继承高权限自动化工作流的生产环境。 |
| 评论摘录 | 未能抓取到该帖高质量评论摘录（HN 评论页抓取超时）。 |

### 2. 中国护照签发证书出现可实破 RSA 弱密钥

| 原文 | [Insecure RSA Keys in China's Passport-Issuing Certificates](https://blog.hboeck.de/archives/911-Insecure-RSA-Keys-in-Chinas-Passport-issuing-certificates.html) |
| --- | --- |
| 热度 | ▲166 · 💬22 · 作者 hannob · 2026-12-28 11:07 UTC（HN Points: 28） |
| 摘要 | Hanno Böck 检查 ICAO 公布的护照签发证书后发现：中国 20 个证书使用的 RSA 密钥可被 Fermat 分解（素因子过近），另有 38 个证书存在共享素因子，可通过 GCD 直接恢复私钥。作者于 2026-10-24/26 向 ICAO 与 CNCERT 报告，ICAO 于 2026-12-18 回复已将受影响证书加入 CRL；文中还指出证书内嵌 CRL URL 返回 404，实际 CRL 路径不同。文章另提到朝鲜一个 CSCA 4096-bit RSA 密钥受 ROCA 影响（但不易实际破解）。 |
| 批注 | 价值不在“又一个密码学八卦”，而在于弱密钥出现在真实护照 PKI 证书链中，且暴露了撤销发布路径的运维失配。 |
| 评论摘录 | 作者 hannob 在 HN 评论中澄清：ICAO 要求不要公开披露的是整个问题，而非仅 CRL URL 子问题，他已调整博文措辞以免误解（https://news.ycombinator.com/item?id=51086855）。 |

## 值得一读（4-6 条）

### 3. M4 Max 在 Linux 上的续航优化：最高 2.8 倍

| 原文 | [M4 Max on Linux: up to 2.8× the battery life](https://axxzywastaken.github.io/aurora-feed/) |
| --- | --- |
| 热度 | ▲734 · 💬359 · 作者 cwaffles · 2026-12-28 00:56 UTC（HN Points: 27） |
| 摘要 | 作者在同一台 16 英寸 M4 Max MacBook Pro 上对比 Linux 修复前后功耗：空闲从 3.49W 降到 2.38W（-32%），轻度桌面从 5.50W 降到 3.04W（-45%），窗口视频从 8.83W 降到 3.16W（-64%），浏览器视频从 8.50W 降到 3.56W（-58%），持续滚动从 15.50W 降到 5.71W（-63%）。页面称空闲功耗低于同亮度 macOS（4.78W），且峰值 3D 性能（glmark2 4962）未下降、深度睡眠可用。 |

### 4. OpenSSH 10.7 发布：因 AI 辅助发现漏洞而提速发版

| 原文 | [OpenSSH 10.7 Released](https://www.openssh.org/releasenotes.html) |
| --- | --- |
| 热度 | ▲462 · 💬120 · 作者 hellcow · 2026-12-28 13:41 UTC（HN Points: 52） |
| 摘要 | OpenSSH 10.7 于 2026-12-28 发布（便携版因疏忽标为 10.7p2，但与 10.7p1 相同）。发布说明指出团队收到大量由 AI 模型发现或辅助的安全报告，虽需结合真实威胁模型人工甄别，但已出现不同研究者独立发现同一 AI 报告漏洞的情况，因此决定提高发布频率以更快交付修复。文档同时给出未来弃用方向：计划逐步移除压缩支持（先在服务端默认禁用）。 |

### 5. 40C3：仅凭局域网访问攻破 Starlink 用户终端

| 原文 | [A SpaceX Odyssey: Hacking the Starlink User Terminal](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) |
| --- | --- |
| 热度 | ▲251 · 💬51 · 作者 ersinesen · 2026-12-28 13:07 UTC（HN Points: 21） |
| 摘要 | 40C3 议程显示，该演讲展示了对 Starlink 用户终端的全链路攻击：无需侵入式物理接触，仅需局域网访问即可完成利用。议程摘要说明研究覆盖固件获取与分析、远程代码执行漏洞发现、针对 musl mallocng 的利用技术，以及通过内核漏洞逃逸应用沙箱，并包含向 SpaceX 披露与缓解措施。未能抓取到完整演讲正文/幻灯片细节。 |

### 6. FastAPI 官方支持 MCP 工具暴露

| 原文 | [FastAPI now supports MCP (powered by FastMCP)](https://fastapi.tiangolo.com/tutorial/mcp/) |
| --- | --- |
| 热度 | ▲171 · 💬44 · 作者 tiangolo · 2026-12-28 12:43 UTC（HN Points: 23） |
| 摘要 | FastAPI 文档新增 MCP 教程：安装 `fastapi[standard,mcp]` 后，可在应用中通过 `app.mcp()` 创建 MCP 服务（默认 `/mcp`），并用 `@mcp.tool` 将 Python 函数暴露为 AI 可调用工具。文档用“库存查询”示例说明了从普通函数到可被 AI 助手调用工具的最小路径。 |

## 技术雷达（2-3 条）

### 7. 自制 Game Boy FM 收音机卡带：用卡带总线直接出声

| 原文 | [FM Radio Cartridge for Game Boy](https://epbarger.github.io/electronics/2026/08/25/game-boy-fm-radio-cartridge.html) |
| --- | --- |
| 热度 | ▲156 · 💬23 · 作者 mindracer · 2026-12-28 04:39 UTC（HN Points: 21） |
| 摘要 | Evan Barger 介绍自制 Orange FM 卡带：基于 Silicon Labs SI4705，支持内置走线天线与外接天线/耳机双天线，板上包含 ATmega328、闪存与多颗逻辑芯片。设计有两路音频：一路经运放通过卡带总线注入 Game Boy 音频通道，另一路耳机放大输出立体声；作者称经历 7 版 PCB 迭代才达到满意的 FM 性能。 |

### 8. Time to DeClaude：一场围绕 Claude 的社区抵制与迁移索引

| 原文 | [Time to DeClaude](https://de-claude.net/) |
| --- | --- |
| 热度 | ▲435 · 💬79 · 作者 hdjY28 · 2026-12-28 20:36 UTC（HN Points: 100） |
| 摘要 | DeClaude 站点将自身定位为“取消 Claude、迁移到替代工具”的社区追踪页，聚合官方变更、HN 讨论、账号封禁/政策争议等更新条目，并提供替代工具导向。页面内容以链接与简短摘要形式组织，更像运动索引/舆情看板，而非单一技术论证文章。 |

## 社区之声（1-2 条）

### 9. “我累了”：AI 变革期的开发者疲劳感引发高共鸣

| 原文 | [I'm Exhausted](https://news.ycombinator.com/item?id=51083345) |
| --- | --- |
| 热度 | ▲1972 · 💬820 · 作者 eayurt · 2026-12-28 07:38 UTC（HN Points: 21） |
| 摘要 | 原帖正文未能抓取（HN 页面抓取超时），仅从 HN 元数据摘要可见作者表达长期从业后的疲惫，并提到 AI 带来的习惯变化。高评论量显示该情绪在社区有明显共振；评论区同时出现对 AI 泡沫/生产力叙事的反驳与对“bot 化讨论环境”的吐槽。未能完整核验原文论点细节。 |

## 数据速览（今日 Top10 全量快照）

| # | 原文标题 | 中文标题 | 分数 | 评论 |
| --- | --- | --- | --- | --- |
| 1 | [Anthropic engineer confirms putting a trojan in Claude Desktop](https://twitter.com/addyosmani/status/2137276318526148657) | Anthropic 工程师确认在 Claude Desktop 植入木马（争议帖） | 24 | 2 |
| 2 | [I'm Exhausted](https://news.ycombinator.com/item?id=51083345) | 我累了 | 21 | 2 |
| 3 | [Anthropic is stealing researchers' work worldwide–and banning their accounts](https://twitter.com/centendwiz/status/2137249654743941211) | 指控 Anthropic 窃取研究者成果并封号（争议帖） | 70 | 5 |
| 4 | [US Has Attacked Cuba](https://www.nytimes.com/live/2026/12/28/world/cuba-us-strikes-attack-military) | 美国袭击古巴（突发新闻） | 42 | 9 |
| 5 | [US Launches Strike on Cuba](https://www.cnn.com/2026/12/28/politics/live-news/us-cuba-trump-strike-intl-hnk) | 美国对古巴发动打击（突发新闻） | 20 | 9 |
| 6 | [M4 Max on Linux: up to 2.8× the battery life](https://axxzywastaken.github.io/aurora-feed/) | M4 Max 在 Linux 上续航最高提升 2.8 倍 | 27 | 4 |
| 7 | [Writing Leads to Thinking (and Not the Other Way Around)](https://www.historians.org/perspectives-article/how-writing-leads-to-thinking-february-2010/) | 写作带来思考，而非相反 | 21 | 2 |
| 8 | [OpenSSH 10.7 Released](https://www.openssh.org/releasenotes.html) | OpenSSH 10.7 发布 | 52 | 2 |
| 9 | [Time to DeClaude](https://de-claude.net/) | 是时候 DeClaude 了 | 100 | 20 |
| 10 | [I Give Up on Games](https://ivysly.com/blog/i-give-up-on-games) | 我放弃游戏了 | 29 | 14 |

## 第 1 轮（finalize）

- 问题: (无)
