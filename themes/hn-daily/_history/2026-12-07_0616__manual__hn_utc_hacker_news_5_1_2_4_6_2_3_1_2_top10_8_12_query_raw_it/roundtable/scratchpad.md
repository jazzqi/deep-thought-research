# Roundtable Scratchpad — hn-daily

- Session: 2026-12-07_0616__manual__hn_utc_hacker_news_5_1_2_4_6_2_3_1_2_top10_8_12_query_raw_it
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

> 今日三句话：① LLM 生成 UI 的“炫技噪声”被系统化拆解，提示词约束开始从审美走向工程规范。② Agent 记忆与本地模型两条线同时降本：前者用可检索事件日志替代重工程记忆栈，后者把“够用”门槛压到 24GB 消费级显卡。③ 后量子迁移进入默认值与启动链：OpenSSH 默认密钥转向 P-384、ML-DSA 混合签名落地提交，MCU 安全启动也出现 PQC 原型。

> **Big Picture**：本期（UTC 2026-12-06 00:00–2026-12-07 00:00 窗口）HN 的主线不是新模型发布，而是“工程现实回收叙事”。AI 侧，社区在同时做两件事：把 agent 能力落到可验证闭环（记忆检索、真实世界评测、本地可运行模型），又给能力边界加护栏（UI slop 规范、PR 审查流程反思、数学宣称待复核）。安全/基础设施侧，后量子迁移从论文与政策进入默认配置与兼容性摩擦；平台与监管侧，分发控制点与人工客服可达性继续对冲。核心矛盾：自动化带来的效率红利，正在被兼容性债务、信任成本与合规回摆重新定价。

**修订说明（增量补丁，距上次定版 0 天）**：基于 `query_raw_items(source='hackernews', published_after=2026-12-06T00:00:00Z, published_before=2026-12-07T00:00:00Z, min_points=20)` 返回 47 条（快照抓取时点）重排；同 URL/跨天标题与 `themes/hn-daily/index.md` 往期比对无新增重复入选。标【新增】为本轮补入/强化条目，标【基线】为沿用 2026-12-06 既有定版条目。

## 头条深读

### 1. 【新增】LLM UI “坏味道”清单：把炫技动效当成 bug 来修

| 原文 | [LLM UI Smells and How to Avoid Them](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb) |
| --- | --- |
| 热度 | ▲ 533 · 💬 242 · 作者 birep · 2026-12-06 13:36 UTC（query_raw_items[id:854086] 快照） |
| 摘要 | 作者 birep 将 LLM 生成界面的通病类比为电影里“无动机运镜”：视差滚动、紫色发光球、玻璃拟态、无意义 eyebrow 标签等装饰，若不服务于叙事/任务，就是噪声。文中给出三类成因：分布收敛（模型默认收敛到 2019–2024 年 Tailwind/Dribbble 式统计均值）、RLHF 偏好（快速评审更奖励“看起来费劲”的华丽输出）、上下文泄漏（实现细节/提示词意图被模型直接渲染到用户界面文案）。核心判断标准是“动机测试”：视觉元素是否帮助用户理解工具用途、当前位置或下一步动作；否则删除。 |
| 批注 | **tech_generalist 视角：** 这不是审美吐槽，而是 agent 时代的 UI 质量门槛。随着“让模型直接出前端”成为默认工作流，提示词里的设计约束会像 lint 规则一样可复用；团队若不把“无动机装饰=缺陷”写进规范，就会持续为模型的统计平均值买单。 |
| 评论摘录 | “作者在此。我没提交到 HN，也没打算上首页；这只是丢给 agent 修 slop UI 的 gist，不是面向大众的成文。”（作者 taylorfinley，https://news.ycombinator.com/item?id=50783703） |

### 2. 【基线】注意力明码标价：AI 发布会的“有机热度”可被采购

| 原文 | [Your attention costs $100k](https://tornikeo.com/your-attention-costs-100k/) |
| --- | --- |
| 热度 | ▲ 871 · 💬 395 · 作者 tornikeo · 2026-12-05 10:41 UTC（基线快照，见 2026-12-06 定版） |
| 摘要 | Doomers AI 将 AI 产品发布包装为可采购的“有机”传播：官网 launch 起价 $200,000（文中案例期 $100,000）；B2B 创作者报价约 $40–$50/千次观看，账号分层报价 $250–$10,000+。执行上发布前两周筛 80–100 个账号分角度 brief，发布日创始人先发 2 分钟以上 demo，15 分钟后第一波付费创作者转推/回复，30 分钟内持续回帖，6 小时后第二波再推，次日补跟进。机制利用 X 对发布后 30–60 分钟集中互动的放大效应；文中称付费帖按 X 规则带 Paid Partnership 标识。 |
| 批注 | **tech_generalist 视角：** 当 $20 万可买一小时集中引爆，社交“爆款”不再是纯需求信号，而是可计价分发工程。对产品判断应把传播采购成本与真实采用/留存拆开，避免把买来的注意力误判为 PMF。 |
| 评论摘录 | “花 $100k 请营销机构，某种程度上是把想法推向市场的‘押注证明’；至少说明团队有意让项目活过半年。”（作者 cfiggers，https://news.ycombinator.com/item?id=50772169） |

## 值得一读

### 3. 【新增】Agent 记忆的“苦涩教训”：别过度设计，先让模型自己查日志

| 原文 | [The bitter lesson for agent memory](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) |
| --- | --- |
| 热度 | ▲ 519 · 💬 164 · 作者 tosh · 2026-12-06 00:06 UTC（query_raw_items[id:853451] 快照） |
| 摘要 | Hatchery 将 agent 记忆问题类比为《记忆碎片》：模型会话间失忆，需要外部记忆维持上下文。文章用信息论框架定义记忆为“降低未来不确定性的过去信息”，并把记忆系统拆成编码、巩固、检索三环；批评开环、重规则的记忆抽取会在压缩时丢失任务相关信息。其主张是让 agent 在查询时对事件日志做 agentic search/SQL 检索，把压缩推迟到查询时；并提出 L0（上下文缓存）/L1（索引）/L2（事件日志）分层视图。作者在 HN 评论中补充，后续还在探索“睡眠期”权重更新方向。 |
| 批注 | **tech_generalist 视角：** 这条对 agent 产品栈的含义很直接：记忆系统的竞争点从“抽取多聪明”转向“检索是否可追溯、可验证、可按需压缩”。在模型能力持续上升时，过度手工设计的记忆管道更可能成为技术债。 |
| 评论摘录 | “把记忆定义为降低未来不确定性的信息后，很多复杂设计会坍缩；原则上可让模型每次查事件日志，但成本太高，于是提出 L0/L1/L2 折中。”（作者 gradienthiker，https://news.ycombinator.com/item?id=50779419） |

### 4. 【新增】本地模型“够用”门槛下移：24GB 显卡进入实用区

| 原文 | [Local models are good enough now](https://www.potluria.com/blog/local-models-are-good-enough-now) |
| --- | --- |
| 热度 | ▲ 451 · 💬 379 · 作者 potluri · 2026-12-06 12:32 UTC（query_raw_items[id:854074] 快照） |
| 摘要 | 作者 potluri 以 Qwen3.8-27B 为个人“够用”分界点，认为其在自己的问题空间可替代部分 Claude 订阅使用；并将 Inkling 2 Mini 视为另一个达到门槛的美国模型。文中给出本地可用的工程条件：量化后可在 24GB 显卡运行、支持图像输入、可容纳 8-bit KV cache 并覆盖 200K+ token 上下文；同时强调 4-bit 以下量化通常开始明显损失智能，且 24GB VRAM 能减少权重/上下文卸载带来的复杂度。作者也承认 $1000 级显卡并非人人可负担。 |
| 批注 | **tech_generalist 视角：** “够用”是任务边界函数，不是普适结论。对编码/文档/私有数据等可容忍审阅成本的场景，本地模型已具备经济性；但对高质量长链推理与低容错任务，前沿闭源模型仍是上限参照。HN 评论区的校准（Haiku 级而非 Sonnet/Opus 级）应与正文一起读。 |
| 评论摘录 | “Qwen3.8 27B 体感接近 Haiku；若你只用 Haiku 可能够用，但若依赖 Sonnet/Opus，别急着取消订阅买硬件，先用 OpenRouter 小额实测。”（作者 Aurornis，https://news.ycombinator.com/item?id=50783316） |

### 5. 【新增】Intel 确认 Alder/Raptor/Meteor Lake Hyper-Threading 缺陷“无硅修复”

| 原文 | [Intel confirms unfixable Hyper-Threading flaw in several CPUs](https://tldrdailynews.com/news/technology/technology/intel-confirms-unfixable-hyper-threading-flaw-in-alder-raptor-and-meteor-lake-cpus-blwieqih1m) |
| --- | --- |
| 热度 | ▲ 210 · 💬 103 · 作者 lucamark · 2026-12-06 07:53 UTC（query_raw_items[id:853840] 快照） |
| 摘要 | 据 TechPowerUp/Wccftech 报道汇总，Intel 在 2026 年 11 月规格更新中记录了影响 Alder Lake（ADL095）、Raptor Lake/Refresh（RPL081）、Meteor Lake（MTL085）及部分 Core Ultra 200U（ARL080）的 Hyper-Threading erratum：在特定微架构条件下，执行长延迟指令时，同一物理核上的一个逻辑线程可能延迟另一逻辑线程的指令执行。Intel 将该问题标为“No Fix”（无硅修复），但表示主板/固件更新可能缓解；尚未披露触发指令、发生频率与真实性能影响。 |
| 批注 | **tech_generalist 视角：** “无硅修复”意味着受影响机队的风险管理只能靠固件、调度策略或关闭 HT。对云厂商与延迟敏感业务，这类 erratum 的关键不是平均性能，而是尾延迟与可复现性；Intel 未披露触发条件前，运维侧只能按最坏情况预案。 |
| 评论摘录 | 未能抓取 HN 评论页正文（本轮未单独抓取该条评论页）。 |

### 6. 【新增】Minisign 2.0：把后量子签名带进“简单工具”范式

| 原文 | [Minisign 2 Is Here](https://00f.net/2026/12/04/minisign2/) |
| --- | --- |
| 热度 | ▲ 149 · 💬 19 · 作者 chmaynard · 2026-12-06 06:49 UTC（query_raw_items[id:853784] 快照） |
| 摘要 | Minisign 作者 Frank Denis 回顾其 2015 年为替代复杂 PGP 而设计的极简签名工具：固定现代算法、命令行简单、支持带签名的可信注释（trusted comments）以防降级攻击。文章指出 Ed25519 至今实用安全，但面对未来量子计算风险需要 PQC 路径；同时现实约束是多数 PQC 签名方案存在公钥/签名体积大、速度慢或后续被攻破等权衡，因此“没有 Ed25519 的即插即用替代品”。Minisign 2.0 的方向是在保持工具简单性的前提下引入后量子支持（正文后续细节本轮抓取受限）。 |
| 批注 | **tech_generalist 视角：** Minisign 的价值在“默认安全 + 低认知负担”。PQC 迁移若破坏这两个属性，就会把用户推回复杂工具链；因此签名工具的 PQC 竞争不只是算法强度，而是密钥尺寸、签名体积、验证速度与 UX 的总成本。 |
| 评论摘录 | 未能抓取 HN 评论页正文（本轮未单独抓取该条评论页）。 |

### 7. 【基线】加州法案要求企业向客户提供人工支持入口

| 原文 | [California to require businesses to provide customers with human support](https://calmatters.digitaldemocracy.org/bills/b-29278) |
| --- | --- |
| 热度 | ▲ 493 · 💬 304 · 作者 DeepLogin · 2026-12-05 08:00 UTC（基线快照；抓取时点曾见 ▲636 💬372） |
| 摘要 | 加州立法要求企业向客户提供人工客服入口。原始法案页面本轮抓取返回 403 Forbidden，未能核验法案编号、适用范围、豁免条款与生效时间；结论仅基于 HN 条目与评论证据。评论区高频案例显示客服机器人拒绝转人工、用户被流程锁死，构成监管介入的民意基础。 |
| 批注 | **tech_generalist 视角：** 这是 AI 客服降本的政策回吐信号。即便细则待核验，方向已清晰：企业需为“可触达人工”预留通道与 SLA，否则节省的人力成本会以合规与品牌损失形式回流。 |
| 评论摘录 | “唯一选项是支持机器人，它拒绝处理也拒绝转人工；最后靠新会话反复输入‘talk to human’才接通，真人一次解决。”（作者 ngruhn，https://news.ycombinator.com/item?id=50771319） |

### 8. 【新增】腾讯 HyMath：65 个未解数学问题的宣称需看“可复核轨迹”

| 原文 | [Tencent solves 65 unsolved math problems with open-weight models and traces](https://hy.tencent.ai/research/hymath?langVersion=en) |
| --- | --- |
| 热度 | ▲ 227 · 💬 32 · 作者 iamjs · 2026-12-06 16:04 UTC（query_raw_items[id:854181] 快照） |
| 摘要 | HN 条目标题称腾讯使用开源权重模型与推理轨迹“解决 65 个未解数学问题”。本轮 `fetch_url` 仅抓到页面壳（“Tencent Hy”），未能抓取正文细节；可确认信息仅限标题、链接、热度与评论量（▲227 💬32）。因此无法核验“未解问题”定义、问题来源、证明是否经第三方复核、以及“解决”是形式证明还是启发式答案。 |
| 批注 | **tech_generalist 视角：** AI-for-math 宣称的价值不在数量，而在可复核性。没有问题清单、证明轨迹与独立验证前，应将其归类为“待核验能力信号”，避免与已被数学共同体验证的结果混淆。 |
| 评论摘录 | 未能抓取 HN 评论页正文（本轮未单独抓取该条评论页）。 |

## 技术雷达

### 9. 【新增】OpenSSH 合并 ML-DSA-87 / ECDSA P-384 复合签名支持

| 原文 | [OpenSSH adds support for composite ML-DSA 87 / ECDSA p384](https://github.com/openssh/openssh-portable/commit/fc6f265302adcbf88c5b4273e9cc9f4e5f81ab94) |
| --- | --- |
| 热度 | ▲ 376 · 💬 122 · 作者 weeha · 2026-12-06 05:37 UTC（query_raw_items[id:853688] 快照） |
| 摘要 | OpenSSH portable 提交 `fc6f265`（2026-12-05）新增复合 ML-DSA-87 / ECDSA P-384 支持，变更覆盖 `Makefile.in`、`ssh-keygen`、`ssh-keyscan`、`sshd`、`sshkey.c/h` 等 20 个文件（+3/-1 等小幅接口扩展可见于 diff）。结合同窗口相邻提交（默认密钥切换到 ECDSA P-384），可见 OpenSSH 正在同时推进“默认强度提升”与“PQC 混合签名”两条路径。 |
| 批注 | **tech_generalist 视角：** 这是 PQC 迁移从“可选实验”走向“主线代码”的信号。但混合签名落地不等于生态就绪：客户端/服务端版本碎片、密钥管理脚本和硬件 token 支持会决定真实迁移速度。 |
| 评论摘录 | 未能抓取 HN 评论页正文（本轮未单独抓取该条评论页）。 |

### 10. 【新增】MAI Transcribe 2.5：语音识别竞争转向“关键词+时延+成本”三角

| 原文 | [MAI Transcribe 2.5: The new frontier of speech recognition](https://microsoft.ai/news/mai-transcribe-2-5/) |
| --- | --- |
| 热度 | ▲ 364 · 💬 117 · 作者 gmays · 2026-12-06 04:03 UTC（query_raw_items[id:853613] 快照） |
| 摘要 | 微软发布 MAI Transcribe 2.5，宣称在转写与说话人分离上全面优于 MAI Transcribe 2，支持最多 10,000 个关键词、65 种语言，定价 $0.10/小时音频，并称可在 6 秒内处理 1 小时音频。页面强调面向业务术语、噪声通话和多人会议等场景。页面为产品发布页，本轮未抓取到独立基准或第三方评测数据。 |
| 批注 | **tech_generalist 视角：** 语音模型的商业门槛已从“能转写”转为“能否在垂直词表、说话人分离、延迟和单价上同时达标”。10,000 关键词上限直指客服/医疗/会议纪要的专有名词痛点，但采购仍应要求同场景盲测。 |
| 评论摘录 | 未能抓取 HN 评论页正文（本轮未单独抓取该条评论页）。 |

### 11. 【基线】PQC 安全启动下沉到 MCU：ESP32/Pico 2 可验证启动链

| 原文 | [Show HN: Post-quantum secure boot for the ESP32 and Pico 2](https://github.com/microtun/microtun-boot) |
| --- | --- |
| 热度 | ▲ 76 · 💬 25 · 作者 dpeckett · 2026-12-05 12:50 UTC（基线快照） |
| 摘要 | microtun-boot 是 Rust 编写的 MCUboot 兼容安全启动加载器，启动时先验证应用镜像再执行，支持升级回滚/断电恢复。项目当前仅使用 FN-DSA-512（基于 SHA-256，标注为 FIPS 206 草案前实验 profile）签名，拒绝加密/压缩镜像；支持 ESP32-C3/C5/C6、RP2350 Pico 2/Pico 2 W 与 QEMU。作者明确标注为实验原型并提供 SECURITY/THREAT-MODEL 文档。 |
| 批注 | **tech_generalist 视角：** PQC 正从服务器协议层下探到设备启动链，意味着“抗量子”开始触达供应链底座。离生产默认仍有距离：签名体积、验证耗时、内存占用与硬件加速缺口都需要实测。 |
| 评论摘录 | 未能抓取 HN 评论页正文（本轮未单独抓取该条评论页）。 |

## 社区之声

### 12. 【新增】AI 写代码后，PR 还是正确的审查单元吗？

| 原文 | [Ask HN: Are PRs still the right way to review AI written code?](https://news.ycombinator.com/item?id=50780860) |
| --- | --- |
| 热度 | ▲ 21 · 💬 25 · 作者 davidest · 2026-12-06 04:08 UTC（query_raw_items[id:854197] 快照；HN 页抓取时点 ▲25 💬31） |
| 摘要 | 发帖者 davidest 指出 PR 的隐含前提是“提交者理解自己写的代码”，但 AI 参与后这一前提不再稳定，因此追问 PR 是否仍是合适抽象。评论区给出两条方向：作者 Nedomas 主张用更强机械验证（e2e、mutation tests、fuzzing、property-based testing，必要时形式化验证）替代对速度不友好的纯人工 PR 审查；作者 orsorna 认为 PR 仍是必要抽象，因为它表达“意图合并”的集合与讨论 staging area，而不仅是代码差异。 |
| 批注 | **tech_generalist 视角：** PR 不会消失，但“审查对象”会变：从逐行理解转向意图、风险边界与验证证据。AI 代码越多，团队越需要把测试/验证产物作为 PR 的一等公民，而不是把 PR 当作唯一安全阀。 |
| 评论摘录 | “现在靠人工 PR 审查已经不可能快起来；能让人保持理智的只有尽可能多的机械验证（e2e、mutation、fuzzing、PBT，必要时形式化验证）。”（作者 Nedomas，https://news.ycombinator.com/item?id=50780860） |

## 数据速览（Top10 快照）

| # | 原文标题 | 中文标题 | 分数 | 评论 |
| --- | --- | --- | --- | --- |
| 1 | [LLM UI Smells and How to Avoid Them](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb) | LLM UI 坏味道与规避方法 | 533 | 242 |
| 2 | [The bitter lesson for agent memory](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) | Agent 记忆的苦涩教训 | 519 | 164 |
| 3 | [Local models are good enough now](https://www.potluria.com/blog/local-models-are-good-enough-now) | 本地模型现在已经够用了 | 451 | 379 |
| 4 | [OpenSSH adds support for composite ML-DSA 87 / ECDSA p384](https://github.com/openssh/openssh-portable/commit/fc6f265302adcbf88c5b4273e9cc9f4e5f81ab94) | OpenSSH 新增 ML-DSA-87 / ECDSA P-384 复合签名支持 | 376 | 122 |
| 5 | [MAI Transcribe 2.5: The new frontier of speech recognition](https://microsoft.ai/news/mai-transcribe-2-5/) | MAI Transcribe 2.5：语音识别新前沿 | 364 | 117 |
| 6 | [Gaia unveils two-billion-star map of our galaxy and beyond](https://www.esa.int/articles/about-us/directorates/science/gaia/gaia-unveils-two-billion-star-map-of-our-galaxy-and-beyond) | Gaia 发布 20 亿恒星银河系地图 | 286 | 106 |
| 7 | [Tencent solves 65 unsolved math problems with open-weight models and traces](https://hy.tencent.ai/research/hymath?langVersion=en) | 腾讯称用开源权重模型与轨迹解决 65 个未解数学问题 | 227 | 32 |
| 8 | [Open Music Theory](https://viva.pressbooks.pub/openmusictheory/) | 开放音乐理论教材 | 220 | 72 |
| 9 | [Intel confirms unfixable Hyper-Threading flaw in several CPUs](https://tldrdailynews.com/news/technology/technology/intel-confirms-unfixable-hyper-threading-flaw-in-alder-raptor-and-meteor-lake-cpus-blwieqih1m) | Intel 确认多代 CPU 存在无法硅修复的超线程缺陷 | 210 | 103 |
| 10 | [Lutnick Meddled in Nvidia Probes So Much That His Deputies Went to FBI](https://newrepublic.com/post/218584/lutnick-intefered-nvidia-probes-deputies-fbi) | 报道称 Lutnick 过度干预 Nvidia 调查致下属求助 FBI | 187 | 91 |

> 数据快照：基于 `query_raw_items`（source=hackernews, 2026-12-06T00:00:00Z–2026-12-07T00:00:00Z, min_points=20）返回 47 条；分数/评论为入库快照值，非实时。正文抓取：已抓取 gist.github.com(birep)、hatchery.build、potluria.com、00f.net、github.com(OpenSSH commit/ActionRetro)、microsoft.ai、tldrdailynews.com、ecdlp.live、hazyresearch.stanford.edu、news.ycombinator.com(item 50783703/50783316/50779419/50780860)；未能抓取正文：hy.tencent.ai（动态壳）、ESA Gaia（404）、newrepublic.com（连接失败）。 

## 参考来源（数据溯源）
- HN 窗口候选集：query_raw_items(source='hackernews', min_points=20, published_after='2026-12-06T00:00:00Z', published_before='2026-12-07T00:00:00Z') = 47 条（含 [id:854086][id:853451][id:854074][id:853688][id:853613][id:853580][id:854181][id:853533][id:853840][id:854373] 等）
- LLM UI Smells 正文：fetch_url(https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb) = 成功
- Agent memory 正文：fetch_url(https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) = 成功
- Local models 正文：fetch_url(https://www.potluria.com/blog/local-models-are-good-enough-now) = 成功
- Minisign 2 正文：fetch_url(https://00f.net/2026/12/04/minisign2/) = 成功
- OpenSSH ML-DSA commit：fetch_url(https://github.com/openssh/openssh-portable/commit/fc6f265302adcbf88c5b4273e9cc9f4e5f81ab94) = 成功
- MAI Transcribe 2.5 页面：fetch_url(https://microsoft.ai/news/mai-transcribe-2-5/) = 成功（产品页）
- Intel HT flaw 汇总：fetch_url(https://tldrdailynews.com/news/technology/technology/intel-confirms-unfixable-hyper-threading-flaw-in-alder-raptor-and-meteor-lake-cpus-blwieqih1m) = 成功
- HN 评论页：fetch_url(https://news.ycombinator.com/item?id=50783703 / 50783316 / 50779419 / 50780860) = 成功
- 未能抓取：fetch_url(https://hy.tencent.ai/research/hymath?langVersion=en) 仅页面壳；fetch_url(https://www.esa.int/...Gaia...) = 404；fetch_url(https://newrepublic.com/post/218584/lutnick-intefered-nvidia-probes-deputies-fbi) = 连接失败
- 基线条目沿用：ReadThemeDocsTool(themes/hn-daily/2026-12-06.md)（2026-12-06 定版）

## 第 1 轮（finalize）

- 问题: (无)
