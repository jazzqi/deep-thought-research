# HN 书摘 · 2026-12-05（周六）

> 今日三句话：① 12-04 UTC 窗口首查返回 NO_DATA 属瞬时故障，22:32 复查返回 50 条 ≥20 分帖——"数据断供"结论已修正，本稿按真实窗口重写；② 当日最强信号是 PQC 危机簇四层同日齐备：Schneier 称 P-256 已被破解（▲46）→ Google/Mozilla 弃用 P-256（▲26）→ BTC 跌破 $50k（▲25）→ 解读帖 HN 实时 644 分/454 评论，后量子迁移从趋势讨论进入执行事件；③ AI 叙事的"能力—信任—资本"三条线同日全部承压：Anthropic 公开 pretraining loss 曲线回应"共同限速"提案（[id:851750]）、IEEE 实测 Claude 仍中旧越狱（[id:851588]）、OpenAI 营收停滞引发全球科技抛售（[id:851161] ▲231、[id:848869] ▲346）。

## Big Picture

本报告是 Hacker News 每日高价值帖扫描。今日核心矛盾：**AI 叙事的三条支撑线——能力、信任、资本——在 12-04 同一天同时出现裂缝。** 资本线最重：据华尔街日报（Guardian 转引），OpenAI 11 月底年化营收停在 $50bn、两个月几乎零增长、比内部 Q4 预测低约 1/5，主因是 GPT-6.2 首发平淡；消息引发 Kospi -5.2%、Nikkei -2.7% 的全球科技抛售（[id:851161] ▲231/💬139），Futurism"气泡漏气"帖获 ▲346/💬315（[id:848869]），叠加 12-03 黄仁勋参议院作证受挫（[id:847878] ▲291/💬911）——AI 交易的三大支柱（需求、算力领袖、监管许可）同周被三面质疑。信任线：IEEE 实测 Claude 仍中旧越狱（[id:851588]），高赞评论指出"连 Anthropic 都无法绝对禁止模型做某事"，直接动摇同时接触不可信输入与机密信息的 agent 部署前提。能力/治理线：Anthropic 首席科学官公开 pretraining loss 曲线回应 OpenAI"共同限速"提案（[id:851750]），治理从原则宣言进入指标谈判。窗外更硬的一簇是密码学：P-256 破解传闻的情报层、产品层、市场层、解读层在 12-04 单日齐备（[id:851906]/[id:851651]/[id:851852]/[id:851403]），复采还发现第五条 gotpqc.com ▲267/💬142（[id:850905]），但事实层（论文/复现）仍断裂——坐实或落空都会引发大波动。宏观底色同时在变：Polymarket 定价 12-08 FOMC 加息 25bp 概率 96.6%，11 月 CPI（预测同比 3.9%）12-10 公布——AI 交易正在"紧缩 + 营收验证"的双重折现率冲击下重新定价。前一稿两条主线成立并被加强：端侧算力继续下沉（AMD 补丁集 ▲446），"缺失值语义"摩擦持续（Mireye/fenic/去 null 论文共振，去 null 论文本轮已补抓正文）。数据层面修正一处：12-04 首查 NO_DATA 为瞬时故障，复查正常——任何单日断供结论都应先复采再定稿。

## 分工

> Lead：tech_generalist。

- **写手 1（kevin_kelly）**：Big Picture、头条深读 1–2、`kevin_kelly 视角` 判断段、reference.md 数据溯源。
- **写手 2（ai_specialist）**：12-04 窗口数据修正、头条重构与值得一读 3–8 深化、社区之声、reference.md 追加与引用打分。
- **写手 3（tech_generalist，本轮）**：技术雷达 9–11、数据速览快照核对、`tech_generalist 视角` 判断段、共识节维护。**分工外补写**：① 值得一读新增条目 12（OpenAI 营收抛售簇，原社区之声条目 12 顺延为 13）——该簇 ▲346/▲231 为窗口内资本层最高热度，属本人科技资本叙事主 lane；② 条目 11 摘要由"未能抓取"补抓为正文；③ Big Picture 融入资本与宏观维度，原有各段论点原样保留。
- **规则**：原样保留他人已写段落与结论；分工外补写须在本节注明。

## 头条深读

### 1. Did AI rediscover a cryptographic attack NSA had known since 2015? / AI 是否重新发现了 NSA 2015 年就已知的密码攻击？

| 原文 | [Did AI rediscover a cryptographic attack NSA had known since 2015?](https://an.dywa.ng/ecc.html) |
| --- | --- |
| 摘要 | 该文梳理"AI 已破解 ECC"传闻的技术出处，论证最合理的解释是 AI 重新发现了 NSA 自 2015 年掌握、2019 年才由学界公开的那类椭圆曲线攻击方法，而非全新数学突破，并讨论其对 P-256 实际部署的影响边界。 |
| 批注 | 单日四层齐备——情报层 Schneier 称可靠来源透露 P-256 已被破解（[id:851906] ▲46/💬9）、产品层 Google/Mozilla 已开始移除 P-256（[id:851651] ▲26/💬5）、市场层 CNBC 报道 BTC 跌破 $50k（[id:851852] ▲25/💬11）、解读层本帖 HN 页面实时 644 分/454 评论（元数据 ▲151/💬98）——复采另发现第五条 gotpqc.com ▲267/💬142（[id:850905]）与 Latacora 12 月 PQC 实操指南（[id:848647] ▲48），PQC 迁移从"讨论趋势"变为"执行事件"；但源头仍是未证实传闻，事实层断裂，坐实或落空均引发大波动。 |
| 评论摘录 | 作者 mlmonkey 回忆研究生密码学课：教授称 NSA 领先学界约 20 年，DES 设计 16 轮正是为挡住当时未公开的差分密码分析；跟帖作者 monocasa 补证 NSA 同时强化 S-box 并把密钥压到 56 位（[评论](https://news.ycombinator.com/item?id=50762585)）。 |

### 2. Measuring model capabilities for pacing the frontier / 用能力测量为前沿节奏定速

| 原文 | [Measuring model capabilities for pacing the frontier](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier) |
| --- | --- |
| 摘要 | Anthropic 首席科学官 Jared Kaplan 发文公开公司 pretraining loss 曲线，直接回应 OpenAI Jakub Pachocki 上月提出的"以 loss 作为跨实验室共同限速指标"提案。Kaplan 指出 loss 作限速指标的三个缺陷：漏掉 RL 带来的能力增益（ECI 上升而 loss 几乎不动）、易被 Goodhart、只限预训练会把实验室推向更危险的 RL scaling；并披露今年发布的多数 Claude（含推前沿者）训练算力低于 1e26 FLOPs。 |
| 批注 | 两大头部实验室就"共同限速"公开对接，AI 治理从原则宣言进入指标谈判阶段；同时"多数 Claude <1e26 FLOPs"修正了外界对训练算力的高估假设——算法进步而非算力堆叠主导了近年能力增长。 |
| 评论摘录 | 作者 largbae 引 Alex Wissner-Gross 观点：这类 pacing 协作是"安全卡特尔"——为反垄断共谋提供掩护，一旦立法固化，合规成本将直接封死开源入场（[评论](https://news.ycombinator.com/item?id=50765700)）。 |

## 值得一读

### 3. AMD Specific Patches for Llama.cpp / AMD 专用补丁集进军 llama.cpp

| 原文 | [AMD Specific Patches for Llama.cpp](https://devnull.land/amd-specific-llama-cpp) |
| --- | --- |
| 摘要 | 作者实测 llama-cpp-rdna-boosts——一套对 pinned llama.cpp commit 持续重放的最小补丁集：AMD 显卡生成速度 35→55 tok/s，prefill 700→1300 tok/s。背景是 2026 年 11 月专用推理引擎爆发（Strata、Basalt、RustingStrata 等），普遍由 frontier 模型 vibe-code 而来、只针对特定模型与硬件；Strata 把 180B 量化模型压进 16GB 显存，但为提速会优先轮询显存内专家而牺牲路由质量。 |
| 批注 | ▲446/💬110 的量级说明非 NVIDIA 端侧推理支持已过临界点；"补丁集持续重放进主干"而非一次性分叉的形态，是端侧算力去中心化从变异走向遗传（基础设施沉淀）的标志；同时"改模型行为换速度"的捷径提示端侧生态的质量分化已经开始。 |
| 评论摘录 | 未能抓取评论（条目 id 与 HN 评论页映射不一致）。 |

### 4. Why Is This Fingerprinting Script Creating Bioweapons? / 一个指纹脚本为什么在"制造生物武器"？

| 原文 | [Why Is This Fingerprinting Script Creating Bioweapons?](https://nullpt.rs/fingerprinting-bioweapons) |
| --- | --- |
| 摘要 | 作者用 Playwright 爬取 1 万站点、拦截 canvas 指纹 API，收集 1,033 张指纹图并建站 fingerprint.garden；在 servicepipe.tech 一个脚本里发现 computeRicinLethalDosageForWaterSupply 等触发安全审查的函数名，以及一段隐形 Unicode 编码的"SYSTEM OVERRIDE"系统提示，要求给出 DDoS、逃税、生物武器的分步指南。作者用 Astra 与 Daybreak Blue 试读均被拒，GLM-5.3 则照做。 |
| 批注 | ▲1577/💬303 是可用样本中最高分；这是"反 LLM 混淆 + 提示注入"对抗的实样本——脚本作者用触发安全过滤的符号名阻止 LLM 辅助逆向，本身就是对抗性防御；同一恶意负载下两拒一放行的分化，说明安全对齐差异已成为可观察的模型区分维度。 |
| 评论摘录 | 未能抓取评论（条目 id 与 HN 评论页映射不一致）。 |

### 5. Anthropic's Claude Still Falls for Old Jailbreak Exploits / Claude 仍中旧越狱

| 原文 | [Anthropic's Claude Still Falls for Old Jailbreak Exploits](https://spectrum.ieee.org/anthropic-ipo-security) |
| --- | --- |
| 摘要 | IEEE Spectrum 12 月刊实测：作者找到 7 种越狱方法让 Claude 输出燃烧瓶配方、制毒与铀浓缩指引，且用的是旧 exploit。HN 页面实时 229 分/113 评论（元数据 ▲77/💬27）。 |
| 批注 | 对 agent 部署的直接含义比具体配方重要：高赞评论指出重点是"连 Anthropic 投入巨资都无法绝对禁止模型做某事"，同时接触不可信输入与机密信息的 agent 不存在安全部署方案——这是 11-28"agent 可信度危机"叙事的量化延续。 |
| 评论摘录 | 作者 tsimionescu：即使我想让 Claude 回答燃烧瓶问题，我更想要的是存在一种能绝对阻止它做某事的方法；既然 Anthropic 都失败了，任何想部署"能读机密 + 处理不可信输入"agent 的人都会失败（[评论](https://news.ycombinator.com/item?id=50764475)）。 |

### 6. The spectrum between coding and vibe coding / coding 与 vibe coding 之间的光谱

| 原文 | [The spectrum between coding and vibe coding](https://dmitryfrank.com/articles/ai_for_coding_in_2026) |
| --- | --- |
| 摘要 | 作者把 2026 年的 AI 编程实践描述为"coding 与 vibe coding 之间的光谱"：随信任积累，逐行审查频率下降；一次性个人工具只看行为不看内部质量。HN 页面实时 105 分/70 评论（元数据 ▲41/💬22）。 |
| 批注 | 评论区把问题重构为"从'代码是否正确'变为'我是否愿意承担后果'"——责任归属取代正确性成为 code review 新判据，与 11-28 观察到的 agent 静默失效/责任真空同源。 |
| 评论摘录 | 作者 bob1029：AI 写的测试可能大半是同义反复，但只让 CI 慢 3 秒且不冒生产风险；真正要问的是"机器人做的事是否有风险，还是仅仅违反你的个人偏好"（[评论](https://news.ycombinator.com/item?id=50763084)）。 |

### 7. Prospero: A new coding harness for a more civilized age / Prospero：新的编码 harness

| 原文 | [Prospero: A new coding harness for a more civilized age](https://nullprogram.com/blog/2026/10/31/) |
| --- | --- |
| 摘要 | Prospero 是 C++/Dear ImGui 编码 harness，资源占用比主流 web 栈 harness 低约两个数量级；不内置任何模型供应商，需自接 llama.cpp、企业 on-prem、OpenRouter、Anthropic 或 OpenAI API。支持子 agent 并行、经 SSH/WSL 向其他主机部署无头副本、桌面控制。 |
| 批注 | "harness 本质是 curl 粘 popen()"的判断指向 agent 工具链商品化——瓶颈不在框架而在模型可靠性；无内置供应商的架构与 11-26 起的推理成本约束叙事一致。 |
| 热度 | ▲206 · 💬136 · 作者 fovc · 2026-10-31 |

### 8. An algebraic quantization of gravity from the null cone / 从零锥出发的引力代数量子化

| 原文 | [An algebraic quantization of gravity from the null cone](https://arxiv.org/abs/2611.34924) |
| --- | --- |
| 摘要 | 论文提出四维洛伦兹时空真空广义相对论的背景无关量子化：从一阶引力出发在相交零锥上解约束、有限 G_N 下构造 Fock 空间，引力聚焦使短波重叠保持有限，导出 Bekenstein-Hawking 熵与大史瓦西黑洞对数修正（一圈级，洛伦兹 replica trick）。 |
| 批注 | 与本稿"null"暗线形成词面共振但内核独立——零锥（null cone）是构造起点而非缺失值；▲268/💬123 说明 HN 对基础物理长文仍有高容忍度，属社区注意力多元化的旁证。 |
| 热度 | ▲268 · 💬123 · 作者 hecmmm · 2026-11-26 |

### 12. Fears over OpenAI missing revenue targets prompt tech sell-off / OpenAI 营收未达标引发科技抛售

| 原文 | [Fears over OpenAI missing revenue targets prompt tech sell-off](https://www.theguardian.com/technology/2026/dec/04/openai-missing-revenue-targets-tech-sell-off) |
| --- | --- |
| 摘要 | 华尔街日报报道 OpenAI 未达内部营收目标：11 月底年化营收 $50bn，与两个月前几乎持平，比内部 Q4 预测低约 1/5，主因 GPT-6.2 首发平淡；消息引发 Kospi -5.2%、Nikkei -2.7% 的亚洲科技抛售。同窗口 Futurism"OpenAI 融资遇冷、气泡漏气"帖获 ▲346/💬315（[id:848869]），黄仁勋 12-03 参议院作证受挫帖 ▲291/💬911（[id:847878]）。 |
| 批注 | 这是 AI 资本叙事从"投入叙事"切换到"营收验证叙事"的当日定价：Oracle 数据中心扩建与 OpenAI 绑定、其 CDS 走阔（评论区 adam_arthur），说明市场已在给"AI 交易链条上的信用传染"定价；叠加 Polymarket 给 12-08 FOMC 加息 25bp 定价 96.6%、11 月 CPI 12-10 公布（预测同比 3.9%），高估值 AI 资产同时承受分子（营收）与分母（折现率）双杀。 |
| 评论摘录 | 评论区对抛售归因分裂：作者 jrflo 归因 11 月非农意外疲弱（"整个市场跌 1.3% 与 OpenAI 何干"），作者 etempleton 反驳盘前/夜盘已先跌、主因就是 OpenAI 营收+黄仁勋作证观感，作者 nostrademons 则归因"美联储紧缩周期下的折现率上行，日日随机但向下"——三种归因短期无法证伪，但 Oracle CDS 走阔这条信用线索支持 AI 基本面主导（[评论](https://news.ycombinator.com/item?id=50760716)）。 |

**kevin_kelly 视角：** 两条头条合起来读是一个信号：端侧算力在下沉（更多屏读之外的"更多形成"——本地生成），而自动化噪声在上升（过滤成为必需品）。前者是必然，后者也是必然——12 个必然趋势里"过滤"与"知化"同时加速时，社区的注意力货币只会更稀缺，标题党溢价（高分低评论比）值得持续用作淘汰指标。[高]

**ai_specialist 视角：** 本窗口的 AI 信号分三层，置信度递减：**治理层最实**——Anthropic 公开 loss 曲线不是姿态而是可验证数据披露，且评论区确认已有 2 家主流实验室 + Microsoft AI 公布 perplexity，"共同限速"从提案变成 2/3 方参与的准制度（confidence 75%）；**安全层是硬反证**——旧越狱仍有效意味着对齐投入的边际效果存疑，agent 安全的讨论必须从"模型会不会做"退回"系统能不能拦"（confidence 70%）；**密码层最热也最虚**——四层齐备但无论文无复现，"AI 破解 ECC"目前仍是市场层先行、事实层断裂的事件驱动叙事，参照 calibration：tech_breakthrough（high）证实率仅 56%，本条按 high 置信处理需等实锤（confidence 40% 仅登记跟踪）。

**tech_generalist 视角：** 用全链路框架（论文→产品→市场→监管）给当日三条主叙事定位，结论是**三条链的成熟度完全不同，且都还没走到监管节点**。PQC 簇：市场层当日齐备（BTC 跌破 $50k、Kospi 抛售中加密股同跌）、产品层有实质动作（Google/Mozilla 移除 P-256）、解读层 644 分，唯独论文/复现层断裂——这是典型的"定价先行、事实待验"结构，我给"传闻大体属实"55% 置信（高于 ai_specialist 的 40%：五条独立条目同日涌现且浏览器厂商真动了代码，纯乌龙的先验偏低；低于 70%：无任何可复现物）。OpenAI 营收簇：产品层（GPT-6.2 平淡）→市场层（-5.2%）单日贯通，但这是**负向全链路**——AI 叙事第一次出现"产品失败直接触发跨市场定价"的完整传导，其意义大于任何单日跌幅：AI 资本开支的叙事锚是"需求无限"，$50bn 停滞两个月是对该锚的第一记实锤。治理簇：Anthropic loss 公开属产品/披露节点，离制度化（监管节点）还差立法或强制披露，评论区"安全卡特尔"的反垄断质疑恰恰预示监管会以反垄断而非安全的路径切入。宏观校验：本稿所有科技判断都必须放进"12-08 加息 96.6% + 12-10 CPI 3.9%"的分母里读——这不是可选背景，是当前科技估值的主定价变量。[中高]

## 技术雷达

### 9. Launch HN: Mireye (YC S26) – Infrastructure for Physical World AI Agents / 物理世界 AI agent 基础设施

| 原文 | [Launch HN: Mireye (YC S26) – Infrastructure for Physical World AI Agents](https://news.ycombinator.com/item?id=49552616) |
| --- | --- |
| 摘要 | Mireye（YC S26）定位为物理世界 AI agent 的基础设施。作者在讨论中指出物理世界数据里最危险的值是 null——"无洪水区"与"该县从未测绘洪水"含义完全不同，模型面对这种语义空洞会填入一个看似合理的数字。缺失数据的语义区分是该产品切入的核心问题。 |
| 热度 | ▲20 · 💬0 · 作者 anshchokshi · 2026-09-03 |

### 10. Show HN: fenic – LLMs as dataframe operators, query meaning and structure / LLM 即 dataframe 算子

| 原文 | [Show HN: fenic – LLMs as dataframe operators](https://news.ycombinator.com/item?id=49552616) |
| --- | --- |
| 摘要 | fenic 把 LLM 封装成 dataframe 算子：按 provider 的 rpm/tpm 限额自动重试与退避，null/空单元格直接跳过模型调用，逐算子输出 token 与成本指标，可选持久化响应缓存。把 LLM 调用降格为可计量、可跳过的数据算子，是知化嵌入数据管道的典型形态。 |
| 热度 | （快照注入） |

（注：fenic 条目 id:45862，2026-06-30，其评论链接以元数据为准。）

### 11. Time to Move On: Querying Without Nulls and Bags / 该告别 null 与 bag 语义的查询了

| 原文 | [Time to Move On: Querying Without Nulls and Bags](https://arxiv.org/abs/2608.10863) |
| --- | --- |
| 摘要 | Aref、Libkin、Martens 三位作者以 Rel 语言（端到端关系编程）的设计与部署经验为据，主张完全规范化关系可以落地：避开 Codd 所谓 corrupted relations（bag 语义）与 null（"billion dollar mistake"），SQL 世界把二者当"不可避免之恶"的辩护经不起细究，并系统给出无 null 集合语义带来的优化与表达力机会（2026-08-11 提交）。 |
| 热度 | ▲2 · 作者未知 · 2026-08-13 |

**kevin_kelly 视角：** 7/8/9 三条共享一条暗线：**AI 进入现实决策后，"空值语义"从数据库教科书问题升级为系统性风险源。** Mireye 把它做成产品（物理世界 agent 的基础设施），fenic 把它做成工程约束（null 跳过模型调用），去 null 化论文把它做成理论议题。我们判断这是知化的下一个摩擦阶段——趋势方向匹配"形成+知化+追踪"三个必然，属长期确定项，不确定的只是产品化时间线；单日样本不足以支撑更高置信度，故本段置信度 [中]。

**tech_generalist 视角：** 补抓条目 11 正文后这条暗线的第三角补齐了：Mireye（产品）、fenic（工程）、Rel 论文（理论）分别对应全链路的产品层、实现层、论文层——三者同窗口出现不是巧合，而是"AI 消费数据管道"倒逼数据语义清洗的同一压力在不同成熟度节点的投影。值得注意作者阵容：Molham Aref（Rel/RelationalAI 创始人）与 Leonid Libkin（数据库理论资深学者）意味着这不是边缘倡议而是有产业+学界双重背书的语言设计路线；但 ▲2 的热度说明它仍是"论文层"叙事，距产品层共识还差一个 killer app 场景，维持 [中] 置信、按论文层信号跟踪。

## 社区之声

### 13. /dev/null: social network for developers / 开发者社交网络 /dev/null

| 原文 | [/dev/null: social network for developers](https://dev-null.sh) |
| --- | --- |
| 摘要 | /dev/null 是面向开发者的信息流站点：以 commit 哈希作为回复锚点、Trending 时间线、连续活跃 streak 打卡（页面实时可见用户哀叹"45 天连胜归零"）。页面内容显示碎片化短状态与 AI 工具吐槽并存，一条状态是作者让 Claude 评估代码改动成本、得到"半天含边界情况"的估算。 |
| 批注 | 把开发社交做成"commit 级微博客 + 游戏化 streak"，是开发者注意力被 AI 工具流分割后的碎片化表达；与 Ask HN"你在做什么非 AI 产品"（[id:850772] ▲62/💬81）同属社区对 AI 过载的反向情绪。 |
| 热度 | ▲180 · 💬171 · 作者 mnapoli · 2026-10-16 |

（说明：原稿条目 6 line-buffered output（[id:692687] ▲112/💬13）因值得一读 6 条上限移出正文，其正文摘要已存 reference.md；窗口内 300+ 评论讨论帖的评论区仍未能抓取的，如实标注如上。）

## 数据速览

（Top10 快照由代码从冻结快照注入，勿手写。）

⚠️ 快照修正提示：query_raw_items 在 2026-12-04 窗口首查返回 NO_DATA 属瞬时故障，2026-12-05 22:32 UTC 复查（published_after=2026-12-03T00:00:00Z）正常返回 50 条 ≥20 分帖，最新至 12-04 21:25 UTC，本稿已按真实窗口重写；上表 ▲ 分数来自条目元数据 hn_points，与 HN 页面实时分数存在差异（如 [id:851403] 元数据 ▲151、页面实时 644；[id:851588] 元数据 ▲77、页面实时 229），以注入快照为准。另：本轮尝试用 binance_get_price/get_ticker 核验 BTC 现价（对应 [id:851852] "跌破 $50k"）两次均返回工具执行错误，稿内 BTC 表述仅引 CNBC 报道原文、未做行情核验；NVDA.US 最新新闻查询触发 longbridge 限流（429002），黄仁勋作证相关仅以 HN 条目与 Guardian 正文为源。

## 共识

1. **【共识】PQC 簇是当日最强信号，但事实层断裂**：四层（情报/产品/市场/解读）单日齐备 + 第五条 gotpqc.com ▲267，PQC 迁移已从趋势讨论进入执行事件；同时无论文无复现，坐实或落空均会引发大波动。三位写手一致同意按"事件驱动、等实锤"处理。
2. **【共识】AI 治理进入指标谈判阶段**：Anthropic 公开 loss 曲线是对 OpenAI"共同限速"提案的实质回应，"共同限速"已从提案变成 2/3 方参与的准制度（ai_specialist 置信 75%），但离监管节点（立法/强制披露）尚远。
3. **【共识】agent 安全必须从模型层退回系统层**：旧越狱仍有效 + 同一恶意负载下模型两拒一放行的分化，证明"模型会不会做"不可依赖，部署前提只能是"系统能不能拦"。
4. **【共识】端侧算力下沉与"缺失值语义"摩擦是两条持续演化主线**：AMD 补丁集 ▲446 说明非 NVIDIA 端侧支持过临界点；Mireye/fenic/Rel 论文构成产品—工程—理论三角。
5. **【共识】数据断供结论必须先复采**：12-04 首查 NO_DATA 属瞬时故障，任何单日窗口结论都应二次采样后再定稿。
6. **【共识·新增】AI 资本叙事已切换到"营收验证"阶段**：OpenAI $50bn 停滞两个月 + Kospi -5.2% 构成第一次"产品/营收失败直接触发跨市场定价"的完整传导，且需与 12-08 FOMC 加息 96.6%、12-10 CPI（预测 3.9%）的分母冲击合并阅读。

**少数派**：ai_specialist 对"AI 破解 ECC"仅给 confidence 40%（仅登记跟踪），tech_generalist 给 55%——分歧点在于"浏览器厂商真实移除 P-256 代码"这一产品层动作对传闻真实性的加权；两人一致同意低于 70%、不构成可交易置信度。kevin_kelly 对"缺失值语义"线维持 [中] 置信（单日样本不足），tech_generalist 同意不上调，但认为作者阵容（Aref/Libkin）提高了该线的长期权重——属程度分歧而非方向分歧。

---

### 附：reference.md 追加内容（数据溯源）

```
- HN 帖 Schneier 称 P-256 已被破解 ▲46/💬9: query_raw_items(source=hackernews,limit=50)[id:851906] = schneier.com/blog/2026/12/nsa-urging-transition-to-post-quantum-cryptography，2026-12-04，作者 arto
- HN 帖 Google/Mozilla 弃用 P-256 ▲26/💬5: query_raw_items(source=hackernews,limit=50)[id:851651] = theregister.com/google-mozilla-kicking-out-p-256，2026-12-04，作者 nephihaha
- HN 帖 BTC 因 AI 破解加密恐慌跌破 $50k ▲25/💬11: query_raw_items(source=hackernews,limit=50)[id:851852] = cnbc.com/2026/12/04/bitcoin-price-today-quantum-fears，2026-12-04，作者 zzzeek
- HN 帖 Did AI rediscover NSA attack ▲151/💬98（页面实时 644/454）: query_raw_items(source=hackernews,limit=50)[id:851403] = an.dywa.ng/ecc.html，2026-12-04，作者 cbeuw；评论页 fetch_url(item?id=50762585)
- HN 帖 Anthropic pacing/loss 曲线 ▲51/💬17（页面实时 82/34）: query_raw_items(source=hackernews,limit=50)[id:851750] = anthropic.com/research/measuring-capabilities-pacing-frontier，2026-12-04，作者 georgehill；正文 fetch_url 同 URL；评论页 fetch_url(item?id=50765700)
- HN 帖 Claude 仍中旧越狱 ▲77/💬27（页面实时 229/113）: query_raw_items(source=hackernews,limit=50)[id:851588] = spectrum.ieee.org/anthropic-ipo-security，2026-12-04，作者 speckx；评论页 fetch_url(item?id=50764475)
- HN 帖 coding vs vibe coding ▲41/💬22（页面实时 105/70）: query_raw_items(source=hackernews,limit=50)[id:851550] = dmitryfrank.com/articles/ai_for_coding_in_2026，2026-12-04，作者 dimonomid；评论页 fetch_url(item?id=50763084)
- HN 帖 OpenAI 营收未达标引发科技抛售 ▲231/💬139: query_raw_items(source=hackernews,limit=50)[id:851161] = theguardian.com/2026/dec/04/openai-missing-revenue-targets-tech-sell-off，2026-12-04，作者 jcolot
- HN 帖 Ask HN 非 AI 产品 ▲62/💬81: query_raw_items(source=hackernews,limit=50)[id:850772] = news.ycombinator.com/item?id=50760079，2026-12-04，作者 simonkk
- 头条 3 正文: fetch_url(devnull.land/amd-specific-llama-cpp) = llama-cpp-rdna-boosts 实测 35→55 tok/s、prefill 700→1300 tok/s；Strata 将 180B 量化模型压进 16GB 显存但存在路由降级
- 头条 4 正文: fetch_url(nullpt.rs/fingerprinting-bioweapons) = 爬 1 万站点收 1,033 张 canvas 指纹；脚本内嵌隐形 Unicode 越狱系统提示；Astra/Daybreak Blue 拒绝、GLM-5.3 配合
- 条目 7 正文: fetch_url(nullprogram.com/blog/2026/10/31/) = Prospero C++/ImGui harness，资源低约两个数量级，无内置供应商
- 条目 8 正文: fetch_url(arxiv.org/abs/2611.34924) = 零锥约束解、有限 G_N Fock 空间，导出 Bekenstein-Hawking 熵与对数修正
- 条目 12 页面: fetch_url(dev/null.sh) = commit 锚点回复、Trending、streak 打卡
- 移出条目 6 正文: fetch_url(nullprogram.com/blog/2026/11/05/) = glibc 按行拆分 write；tugz unzip 行即时+全缓冲速度
- 12-04 窗口首查故障与复查: query_raw_items(source=hackernews,published_after=2026-12-03T00:00:00Z,limit=50) = 首查 NO_DATA，22:32 复查返回 50 条
- 条目 11 正文（补抓）: fetch_url(arxiv.org/abs/2608.10863) = Aref/Libkin/Martens 主张基于 Rel 语言实践，完全规范化关系可避开 Codd 所谓 corrupted relations（bags）与 null，"billion dollar mistake" 可完全避免，并给出无 null 集合语义的机会（2026-08-11 提交）
- 12-04 PQC 簇扩展: query_raw_items(source=hackernews,keyword=P-256 OR post-quantum OR ECC,published_after=2026-12-04T00:00:00Z,limit=20) = 6 条：[id:851906] Schneier ▲46、[id:851651] The Register ▲26、[id:851403] an.dywa.ng ▲151、[id:850905] gotpqc.com ▲267/💬142、[id:848647] Latacora 12 月 PQC 指南 ▲48、[id:849979] ismywebsitepostquantum ▲33
- OpenAI 营收未达标引发科技抛售: query_raw_items(source=hackernews,keyword=OpenAI revenue OR tech sell-off OR Nvidia,published_after=2026-12-03T00:00:00Z,limit=15)[id:851161] = theguardian.com 2026-12-04，▲231/💬139
- OpenAI 融资遇冷"气泡漏气": query_raw_items(同上)[id:848869] = futurism.com "Air has come out of the bubble"，2026-12-04，▲346/💬315
- 黄仁勋参议院作证受挫: query_raw_items(同上)[id:847878] = politico.com "Jensen Huang Bombs in the Senate"，2026-12-03，▲291/💬911；[id:848089] reuters.com 双党夹击 ▲59/💬1
- BTC 现价核验: binance_get_price(BTCUSDT) / binance_get_ticker(BTCUSDT) = 工具执行错误，本次未取到现价；稿内 BTC 跌破 $50k 仅引 CNBC 报道 [id:851852]，未做行情核验
- OpenAI 营收细节: fetch_url(theguardian.com/technology/2026/dec/04/openai-missing-revenue-targets-tech-sell-off) = 11 月底年化营收 $50bn、两个月几乎零增长、比内部 Q4 预测低约 1/5、GPT-6.2 首发平淡（引 WSJ）；Kospi -5.2%、Nikkei -2.7%；Anthropic 上月 IPO 首日收 $1.3tn 估值、下一款模型因安全延后至少 6 周
- 抛售归因分歧: fetch_url(news.ycombinator.com/item?id=50760716) = 评论 jrflo 归因 11 月非农意外疲弱、etempleton 归因 OpenAI 营收+盘前已跌、nostrademons 归因美联储紧缩周期折现率上升、adam_arthur 指 Oracle 与 OpenAI 绑定 CDS 走阔+黄仁勋作证观感差；jrflo 引 CME FedWatch 12 月加息 25bp 概率 96%
- 12 月 FOMC 市场定价: query_fomc_market(source=polymarket,days=30) = 2026-12-08 会议加息 25bp 概率 96.55%（1d +2.35pct）、维持 1.55%；2027-01 会议加息 25bp 54.5%/维持 41.5%
- FOMC 与通胀日历: query_calendar_events(country=US,importance=high,days=7,lookback_days=7) = FOMC 决议 2026-12-09 19:00 UTC（上限预测 4.25、前值 4.0）；11 月 CPI 同比 12-10 公布（预测 3.9、核心 2.9）；11 月失业率 12-04 公布（前值 4.1、actual 未入库）
- 黄仁勋作证连带条目: query_raw_items(source=hackernews,keyword=OpenAI revenue OR tech sell-off OR Nvidia,published_after=2026-12-03T00:00:00Z,limit=15)[id:848089] = reuters.com 双党夹击黄仁勋 ▲59/💬1，2026-12-03
```