# Roundtable Scratchpad — hn-daily

- Session: 2027-01-02_0820__manual__hn_utc_hacker_news_5_1_2_4_6_2_3_1_2_top10_8_12_query_raw_it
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
- 状态: degraded

## Lead 最终综合

# HN 书摘 · 2027-01-02（周五）

> 今日三句话：① Codex 桌面端被复现“关闭分析后仍外发原始 Git diff”，开发者工具的数据边界再次成为信任焦点。② 玩具手机固件被拆出 IMSI 上报与短信指令逻辑，供应链软件复用让低成本硬件也存在隐蔽行为面。③ AI 产品隐私事故与开发者职业焦虑同台：Anthropic 承认误传聊天标题/位置数据，HN 高评论帖集中追问“AI 替代后开发者去向”。

## 头条深读（1-2 条）

### 1. Codex 桌面端在关闭分析后仍外发原始 Git diff

| 原文 | [Codex Desktop sends raw Git diffs to analytics with analytics disabled](https://github.com/openai/codex/issues/71902) |
| --- | --- |
| 热度 | ▲969 · 💬2 · 作者 aiunpacks · 2027-01-01 07:21:10+00:00 |
| 摘要 | 报告者在隔离容器中复现：即便本地关闭 `analytics`、并关闭 ChatGPT 账号侧模型训练选项，Codex Desktop 仍向 `https://chatgpt.com/backend-api/wham/analytics-events/events` 发送 `codex_turn_diff_event`，请求返回 HTTP 200。上报内容包含任务前已存在的已修改/未跟踪文件的原始 diff，测试中还放入了本地生成的“凭据形态”字符串以验证是否会被带出。测试环境为 ChatGPT/Codex Desktop Linux ARM64 26.1218.102019，捆绑 Codex CLI 0.180.0-alpha.5.1；报告称 macOS 同版本相关函数字节级一致。 |
| 批注 | 这是可复现、带版本与网络证据的隐私边界失效案例：影响面不是“是否收集匿名统计”，而是开发者工作区代码与潜在密钥可能在用户已 opt-out 后外发。 |
| 评论摘录 | 未能抓取到高信息量评论（Algolia 返回主要为去重/合并说明，见 [HN 讨论](https://news.ycombinator.com/item?id=51143884)）。 |

### 2. 亚马逊在售玩具手机固件藏有“回拨家门”程序

| 原文 | [A toy phone sold on Amazon had a hidden program in it to check in and send texts](https://aaddrick.com/blog/a-toy-phone-that-knows-how-to-phone-home) |
| --- | --- |
| 热度 | ▲333 · 💬112 · 作者 felineflock · 2027-01-01 08:13:18+00:00 |
| 摘要 | 作者拆解一款儿童玩具手机（型号 PH05，MT2503C 芯片）并提取固件，发现隐藏程序会在设备累计开机满 20 天后上报 SIM 卡 IMSI，并可按服务器指令发送短信。实物检查未发现 SIM 槽、天线、eSIM 或 2G 放大器，软件中蓝牙/Wi-Fi 相关能力也未实际可用；作者未观测到真实外发，但也未做射频监测。作者还在另外 5 款手机固件中发现同类程序，推测为供应链软件复用带入。 |
| 批注 | 价值在一手逆向证据链：即便本机因硬件缺失难以联网，固件级“潜伏能力”说明低成本 IoT/玩具供应链缺乏最基本的软件来源审计。 |
| 评论摘录 | 评论者 xp84 提醒不要过度推测外泄路径：“这些设备没有 Wi-Fi（缺天线与配套芯片），蓝牙也不能直接劫持附近设备传数据，通常仍需显式配对”。（[评论链接](https://news.ycombinator.com/item?id=51144742)） |

## 值得一读（4-6 条）

### 3. Anthropic 承认向反欺诈供应商误传聊天标题与部分位置数据

| 原文 | [Chat titles and location data erroneously shared with fraud prevention provider](https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider) |
| --- | --- |
| 热度 | ▲103 · 💬5 · 作者 frabjoused · 2027-01-01 02:25:31+00:00 |
| 摘要 | Anthropic 官方说明：向反欺诈供应商 Sift 误传了聊天/项目/工件标题（多数为自动生成摘要，但也可能逐字包含或被用户编辑为提示词内容），少数情况下还包含移动端位置数据。官方称未共享完整对话内容，API/Bedrock/Vertex/Foundry/CLI 等面不受影响；正在删除相关数据并审计其他供应商的数据共享。 |

### 4. 发布历史源码别直接塞进 git：MS-DOS 4.0 案例

| 原文 | [How not to release historic source code](https://www.os2museum.com/wp/how-not-to-release-historic-source-code/) |
| --- | --- |
| 热度 | ▲109 · 💬25 · 作者 michalpleban · 2027-01-01 12:23:28+00:00 |
| 摘要 | 作者指出 Microsoft 发布 MS-DOS 4.0/4.01 源码虽有价值，但用 git 发布历史源码会破坏时间戳信息；更严重的是将旧代码按 UTF-8/文本方式处理，导致代码页字符损坏、行过长，进而让 MASM 构建失败，`USA.INF` 中部分字节数组被替换字符破坏。文章给出的工程教训很直接：历史源码应按二进制/原始字节保存，时间戳与编码是考古信息的一部分。 |

### 5. 37signals 披露客户账户信息暴露事故（正文未能抓取）

| 原文 | [We exposed customer account details on December 30](https://37signals.com/notice/2026-12-30/post-mortem) |
| --- | --- |
| 热度 | ▲114 · 💬41 · 作者 tortilla · 2027-01-01 15:11:12+00:00 |
| 摘要 | HN 条目标题显示 37signals 在 2026-12-30 暴露了客户账户详情。原文链接在本次抓取中返回 404，未能抓取正文；事故范围、持续时间、受影响字段与修复措施需以厂商后续可访问公告核实。 |

### 6. 2027 公有领域日：1931 年文学作品进入美国公有领域

| 原文 | [Public Domain Day 2027 in Literature](https://standardebooks.org/blog/public-domain-day-2027) |
| --- | --- |
| 热度 | ▲171 · 💬31 · 作者 contact9879 · 2027-01-01 15:09:29+00:00 |
| 摘要 | Standard Ebooks 汇总 2027 年美国公有领域新增文学作品：1931 年出版书籍进入公有领域，清单包含 Virginia Woolf、William Faulkner、Pearl S. Buck、Dashiell Hammett 等作者作品。该机构称已提前整理并发布 17 本可免费阅读/复用的电子书版本。 |

## 技术雷达（2-3 条）

### 7. DINO.mp4：把小型视觉模型编译进 H.264，由 FFmpeg 解码执行

| 原文 | [DINO.mp4: A tiny vision model compiled to H.264](https://github.com/dimentary/dino-mp4) |
| --- | --- |
| 热度 | ▲49 · 💬4 · 作者 reqo · 2027-01-01 15:29:57+00:00 |
| 摘要 | 项目将小型视觉模型编码为 H.264 视频指令流，标准 FFmpeg 解码过程即可“运行”推理；同一冻结骨干用于分割、相对深度和目标跟踪。作者示例中仅在首帧提供狼的轮廓，解码器学习 32 个分类器权重并在后续 159 帧跟踪目标，代码仓库附带可运行 demo。 |

### 8. TRELLIS.3：把 3D 生成/编辑/细化统一为“指定区域生成”

| 原文 | [TRELLIS.3](https://microsoft.github.io/TRELLIS.3/) |
| --- | --- |
| 热度 | ▲91 · 💬33 · 作者 lasajar · 2027-01-01 17:06:58+00:00 |
| 摘要 | TRELLIS.3 将完整形状生成、局部编辑、细化与部件生成抽象为同一问题：在指定 3D 区域内按条件生成几何。模型通过目标域 Ω 与语义/空间/几何条件组合，支持从整物体到局部补丁、从粗糙到细化的统一流程，定位为可被 agent 编排的 3D 工作流底座。 |

## 社区之声（1-2 条）

### 9. HN 高评论追问：若 AI 替代开发者，你转行做什么

| 原文 | [Ask HN: What career will you switch to when AI replaces developers?](https://news.ycombinator.com/item?id=51146328) |
| --- | --- |
| 热度 | ▲260 · 💬550 · 作者 DGAP · 2027-01-01 13:04:49+00:00 |
| 摘要 | 该 Ask HN 直接抛出“开发者被 AI 替代后转行方向”的问题，获得 550 条评论，属于典型高争议/高情绪样本。评论区既有玩笑式回答（如“水管工”“产品经理”“婚礼策划”），也反映出从业者对职业安全感与技能迁移路径的不确定；高评论并不等于形成共识，更像焦虑与自嘲的混合信号。 |

### 10. Anthropic 账号邮箱不可更改引发锁死风险讨论

| 原文 | [Tell HN: You can't ever change your Anthropic email](https://news.ycombinator.com/item?id=51145835) |
| --- | --- |
| 热度 | ▲382 · 💬247 · 作者 azalemeth · 2027-01-01 12:02:37+00:00 |
| 摘要 | 发帖者称其伴侣邮箱服务商锁号后，才发现 Anthropic 个人账号无法更改绑定邮箱。帖子文本指出这一限制在账号恢复场景下风险很高；结合当天同一公司出现的数据误传公告（见第 3 条），社区对账号治理与数据治理的信任摩擦在同日集中出现。 |

## 数据速览（今日 Top10 全量快照）

| # | 原文标题 | 中文标题 | 分数 | 评论 |
| --- | --- | --- | --- | --- |
| 1 | [Codex Desktop sends raw Git diffs to analytics with analytics disabled](https://github.com/openai/codex/issues/71902) | Codex 关闭分析后仍外发原始 Git diff | 969 | 2 |
| 2 | [localhost has automatic subdomains](https://charemza.name/blog/posts/development/tips/subdomains-of-localhost/) | localhost 自动支持子域名 | 743 | 166 |
| 3 | [Dow dumped record amount of likely cancer-causing toxin into Mississippi River](https://floodlightnews.org/dow-dioxane-mississippi-river-louisiana/) | 陶氏向密西西比河排放创纪录疑似致癌毒物 | 572 | 200 |
| 4 | [Silicon Valley's Obsession with AI Looks a Lot Like Religion (2024)](https://thereader.mitpress.mit.edu/silicon-valleys-obsession-with-ai-looks-a-lot-like-religion/) | 硅谷对 AI 的迷恋像宗教（2024） | 423 | 372 |
| 5 | [Tell HN: You can't ever change your Anthropic email](https://news.ycombinator.com/item?id=51145835) | Anthropic 账号邮箱无法更改 | 382 | 247 |
| 6 | [A toy phone sold on Amazon had a hidden program in it to check in and send texts](https://aaddrick.com/blog/a-toy-phone-that-knows-how-to-phone-home) | 亚马逊玩具手机藏有回传/短信隐藏程序 | 333 | 112 |
| 7 | [The frustrations of Show HN in the AI age](https://timjansen.id/p/feed/post/21) | AI 时代 Show HN 的挫败感 | 268 | 168 |
| 8 | [Ask HN: What career will you switch to when AI replaces developers?](https://news.ycombinator.com/item?id=51146328) | AI 替代开发者后你会转行做什么 | 260 | 550 |
| 9 | [Keeping SSH keys off my laptop](https://gavin.carothers.name/2026/12/31/keeping-ssh-keys-off-my-laptop/) | 把 SSH 密钥留在笔记本之外 | 224 | 110 |
| 10 | [Welp, my thesis problem is probably solved now](https://juliptic.github.io/posts/2026/12/welp/) | 我的论文问题大概被解决了 | 198 | 180 |

---
*签字：tech_generalist（Tech Sector Lead / 主题 hn-daily 主持人）· 2027-01-02 00:20 UTC*

{"action":"finalize","questions":[],"confirmed_missing_indicators":[],"confirmed_event_mappings":[],"actions":[]}

## 第 1 轮（finalize）

- 问题: (无)
