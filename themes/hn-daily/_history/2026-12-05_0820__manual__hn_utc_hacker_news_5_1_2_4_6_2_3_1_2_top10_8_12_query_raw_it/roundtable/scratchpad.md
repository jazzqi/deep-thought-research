# Roundtable Scratchpad — hn-daily

- Session: 2026-12-05_0820__manual__hn_utc_hacker_news_5_1_2_4_6_2_3_1_2_top10_8_12_query_raw_it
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

# HN 书摘 · 2026-12-04（周五）

> 今日三句话：① 256 位 ECC 安全边界被重新审视：一篇技术分析把 NSA 2015 年的算法取舍与“近期发现”联系起来，推动 P-256 迁移讨论升温。② Anthropic 公开前沿能力节奏指标，主张预训练 loss 可作参考但不足以单独“限速”，RL 与 ECI 缺口必须纳入。③ 工程侧信号密集：Qwen4-35B-A3B 发布、银行表单未提交即外传哈希敏感数据、eMudhra 小私钥事件暴露密钥审计盲区。

## 头条深读（1-2 条）

### 1. 256 位椭圆曲线旧伤重提：NSA 2015 年取舍与 AI 复现风险

| 原文 | [Did AI rediscover a cryptographic attack NSA had known since 2015?](https://an.dywa.ng/ecc.html) |
| --- | --- |
| 热度 | ▲711 · 💬508 · 作者 cbeuw · 2026-12-04 16:00 UTC |
| 摘要 | NSA 公告称“近期发现”影响当前使用的部分椭圆曲线密码（ECC），但不涉及 RSA，也与此前模块格 PQC 的量子攻击讨论分开。文章根据公开线索推断：这更可能是对 2015 年前后已被 NSA 预判的 ECC 弱点的再发现，而非全新意外；证据包括 CNSA 1.0 在 2015 年保留 P-384（192-bit 安全级别）却移除 P-256，同时允许 RSA-3072/DH-3072（128-bit），以及 NSA 当时建议厂商不要大举迁移到 ECC、等待 PQC。若该推断成立，256-bit 曲线（含曾广泛默认的 Curve25519/P-256 场景）面临的风险是“昂贵但可行的定向解密”，对历史抓取流量的保密性构成压力。 |
| 批注 | 把“算法公告—历史政策—工程迁移”三条线索拼成可检验假说，价值在于给 TLS/SSH/证书生态提供明确的迁移优先级问题：P-256 该多快退场。 |
| 评论摘录 | “我不认为这是‘再发现’。更像是把此前分散在不同地方的点连了起来，因为没有单个人能搜索这么大的空间。”（作者 SoftTalker，[评论链接](https://news.ycombinator.com/item?id=50763559)） |

### 2. 前沿能力“限速”不能只看预训练损失：Anthropic 公开 loss 曲线与 ECI 缺口

| 原文 | [Measuring model capabilities for pacing the frontier](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier) |
| --- | --- |
| 热度 | ▲51 · 💬17 · 作者 georgehill · 2026-12-04 19:32 UTC |
| 摘要 | Anthropic 公开自家预训练 loss 曲线，回应 OpenAI 提议用 loss 作为各实验室前沿节奏的“共同限速”指标。文中承认 loss 对研究有用（可预测预训练后模型强度），但指出三项缺陷：它忽略强化学习（RL）阶段带来的能力跃迁，Epoch Capabilities Index（ECI）可大涨而 loss 几乎不变；指标可被 Goodhart 化，实验室可让 loss 看起来更差而不削弱模型；若只限制预训练，激励会转向扩大 RL，风险可能更高。文章还强调算法进步主导能力增长，多数当年发布的前沿 Claude 模型训练算力低于 1e26 FLOPs，部分远低于此。 |
| 批注 | 一手披露了“loss 下降≠能力全貌”的治理边界，为 AI 能力评估提供了可操作的反例：单一指标限速会把竞争挤到更难观测的 RL 侧。 |
| 评论摘录 | “正如文中所说，预训练 loss 也不是 agentic 能力的好代理——而这在我看来才是目前最大的经济影响。具体来说，预训练 loss 还能再降一个数量级，但 ECI 未必跳升；而此时 ECI 的一次跳升成本也高得多。”（作者 knuppar，[评论链接](https://news.ycombinator.com/item?id=50767489)） |

## 值得一读（4-6 条）

### 3. Qwen4-35B-A3B 发布：百万上下文 MoE 多模态模型进入开源竞争

| 原文 | [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) |
| --- | --- |
| 热度 | ▲963 · 💬236 · 作者 Philpax · 2026-12-04 02:12 UTC |
| 摘要 | Qwen4-35B-A3B 在 Hugging Face 以 Apache-2.0 发布，定位为 image-text-to-text 的 MoE 模型（A3B 激活规模命名）。模型卡与接入信息显示其支持最长 1,048,576 token 上下文（OpenRouter 端点信息），并给出基准成绩：DeepSWE 61.8、GPQA Diamond 86.9、Terminal-Bench 4.1 为 21.2（Artificial Analysis 口径）。发布页同时暴露了推理侧参数（如 bf16/fp8 端点、吞吐与首 token 延迟），为成本/性能对比提供了可核对入口。 |

### 4. 银行申请表未提交也会外传：8 家机构向 X/Reddit 发送哈希化敏感信息

| 原文 | [US banks are sharing Social Security numbers with advertising giants Reddit, X](https://www.melurna.com/research/psa-online-forms-can-collect-your-data-even-if-you-never-hit-submit/) |
| --- | --- |
| 热度 | ▲594 · 💬232 · 作者 DeepLogin · 2026-12-04 12:37 UTC |
| 摘要 | Melurna 研究在两个月内发现 8 家美国银行或信用合作社的在线申请表，在用户未提交时就将输入数据哈希后发送给第三方：一例向 X（analytics.twitter.com）发送姓名、邮箱、社会安全号（SSN）的哈希；另 7 例向 Reddit（alb.reddit.com）发送邮箱、电话、SSN、驾照号、护照号或军人证号等哈希。文章解释 SHA-256 哈希可被持有同一邮箱的平台注册方通过“同值比对”反向关联身份，因此“哈希化”不等于匿名化。 |

### 5. eMudhra 小私钥险情复盘：badkeys 差点提前抓到 d=4 的 ECDSA 密钥

| 原文 | [How I almost found the eMudhra d=4 Private Key](https://blog.hboeck.de/archives/910-How-I-almost-found-the-eMudhra-d4-Private-Key.html) |
| --- | --- |
| 热度 | ▲341 · 💬68 · 作者 hannob · 2026-12-04 09:15 UTC |
| 摘要 | 作者复盘 eMudhra 证书机构签发证书对应私钥过小的事件：受影响 ECDSA p384r1 私钥的 d 值极小（其中一个为 4，其他也可落入单字节）。badkeys 本可检测此类问题——2025 年 11 月已有 issue 提议检查小私钥值，作者也写过生成常见曲线小值密钥的脚本，但最终未将该检测纳入生产路径，错过提前发现。文章把问题归结为检测策略选择（块名单 vs 算法检测）与覆盖范围决策的工程缺口。 |

### 6. Thunderbird 从桌面客户端扩展为产品家族：MZLA 更名 Thunderbird Technologies

| 原文 | [Our next chapter: Thunderbird Technologies Corporation](https://blog.thunderbird.net/2026/12/our-next-chapter-thunderbird-technologies-corporation/) |
| --- | --- |
| 热度 | ▲68 · 💬14 · 作者 abraham · 2026-12-04 18:12 UTC |
| 摘要 | Thunderbird 宣布 MZLA Technologies Corporation 更名为 Thunderbird Technologies Corporation，以统一品牌覆盖桌面之外的产品线。文中回顾 2020 年在 Mozilla Foundation 下成立 MZLA 的背景，并列出近年扩展：Android 版 Thunderbird、邮件服务 Thundermail、Web 端 Thunderbird 体验、文件加密分享 Send、日程工具 Appointment。更名信号是组织定位从“单一邮件客户端”转向隐私与开放导向的产品组合。 |

## 技术雷达（2-3 条）

### 7. Weavon：用 Rust 重写的 Pandoc 兼容转换器，主打体积与速度

| 原文 | [Show HN: Weavon, 99.93% Pandoc in 9.3 MB of Rust, 15-50x faster, PDF without TeX](https://github.com/weavon/weavon) |
| --- | --- |
| 热度 | ▲54 · 💬18 · 作者 deyvium · 2026-12-04 16:03 UTC |
| 摘要 | Weavon 以“Pandoc 3.13 兼容替代”为目标发布单二进制 Rust 实现，README 称 ARM64 剥离后约 9.26 MB，在 1 MB 输入上速度为 Pandoc 3.13 的 15.3x–49.7x，基线测试 65,937 单元通过 65,891（99.93%）。项目宣称支持 129 种格式、Lua 5.4、citeproc、嵌入式 PDF 1.7、WASM 过滤器、MCP/LSP/预览等能力，并提供 MIT/Apache-2.0 双许可；兼容边界以其 known differences 为准。 |

### 8. Memtest86+ v9.10：多路服务器 NUMA 支持与更广 CPU/ECC 兼容

| 原文 | [Memtest86 v9.10 adds NUMA support for multi-socket servers](https://github.com/memtest86plus/memtest86plus/releases/tag/v9.10) |
| --- | --- |
| 热度 | ▲143 · 💬9 · 作者 FiderHi · 2026-12-04 04:17 UTC |
| 摘要 | Memtest86+ v9.10 新增多路/多节点服务器 NUMA 支持，发布说明称最高可带来 2 倍速度提升。该版本还扩展了旧款 CPU（Zen 前 AMD、早期 Intel Core/HEDT）内存控制器信息支持，并在更多现代 AMD CPU 上启用 ECC 支持；默认关闭 SMT 线程，同时修复 ARM64 与 USB 相关问题，Windows 安装包加入 EV Authenticode 签名。 |

## 社区之声（1-2 条）

### 9. 非 AI 产品也在被认真构建：家庭照片私享、老年友好相册等需求浮现

| 原文 | [Ask HN: What non-AI products are you working on?](https://news.ycombinator.com/item?id=50760079) |
| --- | --- |
| 热度 | ▲62 · 💬81 · 作者 simonkk · 2026-12-04 12:52 UTC |
| 摘要 | 帖子抛出“哪些产品完全不需要 AI 功能”的提问，评论区给出具体非 AI 场景。高赞回复中，作者 Slaul 描述为新生儿家庭做的私密照片分享应用：按家庭圈层（祖父母/叔姨、直系亲属等）分发精选照片流，而非全量相册；也有评论者提出用 Google Photos 共享相册替代，另有作者 alain34 提到面向高龄父母的简化照片查看站点 m.emori.es。讨论显示“隐私边界清晰、操作负担低”的家庭内容分发仍有产品空间。 |

## 数据速览（今日 Top10 全量快照）

| # | 原文标题 | 中文标题 | 分数 | 评论 |
| --- | --- | --- | --- | --- |
| 1 | [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen4-35B-A3B 发布 | 963 | 236 |
| 2 | [I Quit Big Tech to Build with AI – Both the Doomers and Hype Crowd Are Wrong](https://drawsolve.com/blog/building-with-ai) | 离开大厂用 AI 创业：末日派与炒作派都错了 | 827 | 433 |
| 3 | [Did AI rediscover a cryptographic attack NSA had known since 2015?](https://an.dywa.ng/ecc.html) | AI 是否重新发现了 NSA 2015 年已知的密码攻击？ | 711 | 508 |
| 4 | [US banks are sharing Social Security numbers with advertising giants Reddit, X](https://www.melurna.com/research/psa-online-forms-can-collect-your-data-even-if-you-never-hit-submit/) | 美国银行在表单未提交时向 Reddit、X 共享社保号哈希 | 594 | 232 |
| 5 | [Richest 0.01% of Americans now hold their largest share of wealth in US history](https://bsky.app/profile/steverattner.bsky.social/post/3n3txzafd7s2j) | 美国最富 0.01% 财富占比创历史新高 | 546 | 400 |
| 6 | [Google sent me to collections: GCP's 20-min AI alert fired 10h late ($76K bill)](https://www.reddit.com/r/googlecloud/comments/1yazk1p/google_sent_me_to_collections_20min_vertex_ai/) | GCP 20 分钟 AI 告警延迟 10 小时触发 7.6 万美元账单并被催收 | 510 | 300 |
| 7 | [Keeping HTTPS Connections Safe in Chrome](https://blog.google/security/keeping-https-connections-safe-in-chrome/) | Chrome 如何持续保障 HTTPS 连接安全 | 473 | 247 |
| 8 | [Intellectual Debt After Generative AI](https://www.noemamag.com/intellectual-debt-after-generative-ai/) | 生成式 AI 之后的“智识债务” | 434 | 322 |
| 9 | [Avoiding embarrassment is getting expensive](https://tornikeo.com/avoiding-embarrassment/) | 避免尴尬的成本正在变高 | 432 | 249 |
| 10 | [CleanYourTV: Remove Ads and Bloat from Android TV and Google TV](https://cleanyour.tv) | CleanYourTV：清理 Android/Google TV 广告与臃肿软件 | 374 | 139 |

## 第 1 轮（finalize）

- 问题: (无)
