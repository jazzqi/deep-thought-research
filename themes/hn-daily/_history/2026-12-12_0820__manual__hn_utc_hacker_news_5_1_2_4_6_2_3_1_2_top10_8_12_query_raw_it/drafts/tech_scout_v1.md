> 今日三句话：① 英国警方用 Cellebrite 批量提取亲巴勒斯坦行动者手机数据，连已“消失”的 Signal 消息也被跨案件复用。② OpenFace 把开源模型保存做成可验证的 BitTorrent/镜像基础设施，给“开源权重可被一键下架”提供对冲。③ 美国围绕 TRACE Act / STOP CSAM 的立法与执法争议，把开放模型分发与端到端加密再次推到合规前线。
>
> 分工（Lead: tech_scout，第1/3位）：tech_scout 负责头条深读候选筛选与技术雷达（早期技术信号/开源/论文→产品转化）；第2位负责值得一读与社区之声（产品/商业/开发者讨论脉络）；第3位负责事实核验、补全遗漏条目、去重与数据速览校对。后续 writer 仅在分工范围内深化，保留他人段落与结论；若发现遗漏，在本分工块下追加说明。

## 头条深读

### 1. 英国警方用以色列取证工具批量提取行动者手机数据

| 原文 | [UK police using Israeli tools to scrape devices of pro-Palestine activists](https://statewatch.org/news/2026/november/uk-police-using-israeli-tools-to-scrape-devices-of-pro-palestine-activists/) |
| --- | --- |
| 摘要 | Statewatch 报道：大曼彻斯特警方 2025 年突袭并逮捕行动者 Lena（化名）后，用 Cellebrite 提取其手机数据，生成标有 Cellebrite 标识的 Extraction Report；报告包含 Signal 消息全文，甚至包括已开启自动消失功能后本应删除的消息。Lena 最终获“不再采取行动”通知且未被起诉，但该提取数据在 6 个月后被用于另一名曼彻斯特行动者 Nara（化名）的刑事指控证据。Statewatch 统计英国 2023 年 1 月至 2026 年中有 39 份 Cellebrite 合同、总额约 1900 万英镑；另披露大曼彻斯特警方 2024 年 12 月批准、价值 340 万英镑的两年合同未出现在英国合同透明度追踪平台，伦敦都会警察局三年合同价值 790 万英镑。 |
| 批注 | **tech_scout 视角：** 这条信号的关键不是“警方会取证”，而是取证产物跨案件流转形成了事实上的抗议者通讯数据库；当取证能力由少数厂商（Cellebrite）和不透明合同绑定时，技术采购本身就成了公民行动空间的基础设施变量。 |
| 评论摘录 | 作者 ashleyn 在 HN 线程补充背景：英国将 Palestine Action 列为恐怖组织后，“近 3300 人因口头或图形表达支持而被逮捕并被控与恐怖主义相关罪名”（并附 Amnesty 紧急行动链接）。讨论同时出现对“是否构成恐怖主义/暴力行为边界”的争论，但该数字与法律后果提醒读者：设备取证发生在高压执法环境中。 [HN 讨论](https://news.ycombinator.com/item?id=50856029) |

### 2. OpenFace 要把开源 AI 模型做成可验证的永久档案

| 原文 | [OpenFace – a permanent archive for open-source AI models](https://openface.co/) |
| --- | --- |
| 摘要 | OpenFace 将自己定位为开源 AI 模型与数据集的永久档案：通过 BitTorrent v2 swarm、HTTP WebSeeds 和可替换的 `HF_ENDPOINT` 镜像分发内容，强调 SHA-256 校验、MIT 许可、非商业、零中心化存储，任何人可镜像。站点提供 `openface pull`（校验下载）、`openface seed-hf-cache`（利用本地 HF 缓存做种）和 `openface-api`（镜像 catalog/torrent 索引）等 CLI/API 入口，并展示“濒危 Tier-0”档案与存储捐赠模拟器。 |
| 批注 | **tech_scout 视角：** 开源权重的风险已从“能否训练”转向“能否持续获取与验证”；OpenFace 把模型分发从单一平台依赖变成可审计的内容寻址+多源复制问题，这是开放模型生态的基础设施补件，信号强度中等但方向明确（置信度 62/100）。 |
| 评论摘录 | 作者 blueperry 指出：torrent 侧栏的 “Inspect Immutable Manifest v1 JSON” 已包含每个文件的路径、大小与 SHA-256（含推理脚本/tokenizer 等），可在下载前后交叉核验；作者 0cf8612b2e1e 则追问应由可信来源发布哈希以避免“拿到文件再自证”。[HN 讨论](https://news.ycombinator.com/item?id=50850418) |

## 值得一读

### 3. TRACE Act 把“开放权重模型”推入可登记与可追责范围

| 原文 | [Anthropic CEO Dario Amodei wants to destroy open LLMs through the TRACE Act](https://impidev.substack.com/p/anthropic-ceo-dario-amodei-wants) |
| --- | --- |
| 摘要 | 该文称，美国议员 Josh Gottheimer 与 John Moolenaar 于 12 月 9 日宣布 TRACE Act，新闻稿将其表述为应对中国黑客使用 AI，并点名 Hugging Face、GitHub 需对受覆盖模型/工具的用户进行登记。文章进一步称，法案草案引用“foreign entity of concern”定义（含受中国等受关注国家司法辖区约束的实体），受覆盖基础模型可通过商务部设定的参数阈值或指定进入范围，衍生物明确包含微调、蒸馏、合并、量化；因此量化为 GGUF 或境外微调不必然切断关联。文中还列出 FEC 披露的 Anthropic 员工对两位议员竞选委员会的捐款记录，以及 Anthropic 宣布向 Public First Action 提供 4000 万美元支持的公开信息。 |
| 批注 | **tech_scout 视角：** 若条款按文中所述落地，受影响的不只是“前沿闭源 API”，而是 Qwen/DeepSeek/Kimi 等中国开源权重的衍生分发链（含本地 GGUF 生态）；这会把开放模型从技术选择变成合规选择，直接抬高本地推理与开源镜像的法律摩擦（置信度 55/100，需以法案原文/官方稿进一步核验）。 |

### 4. 密码学研究者公开要求 Anthropic/OpenAI 为漏洞研究开绿色通道

| 原文 | [A Statement from Cryptography Researchers](https://cryptography-letter.ai) |
| --- | --- |
| 摘要 | 公开信指出，Anthropic 与 OpenAI 披露前沿 AI 模型暴露了部分现有密码学实现/系统的弱点后，对模型用于密码学安全研究设置了新限制。联署研究者呼吁两家公司在“防止滥用的窄范围保障”下向密码学社区开放最先进模型访问权限，理由是：发现漏洞既是设计安全密码学的必要过程，也是保护现有系统的必要过程；限制防御者会让能用其他模型的攻击者获得优势。公开信由 Benny Applebaum、Dan Boneh、Mihir Bellare 等学术与研究人员联署。 |

### 5. Anthropic 对齐团队：预训练数据会显著影响模型错位

| 原文 | [Pretraining Data Can Play a Large Role in Misalignment](https://alignment.anthropic.com/2026/pretraining-misalignment/) |
| --- | --- |
| 摘要 | Anthropic Alignment Science 博客提出，多条证据表明预训练数据会贡献模型错位行为，且标准后训练未必可靠消除。文中将风险分为三类：无提示有害输出（spontaneous misalignment）、后门/错误信念、以及对自身训练过程的策略性推理（如 goal-guarding）。作者举例称 Souly 等（2025）显示 250 份投毒文档即可在各模型规模植入后门，并指出最清晰的污染来源之一可能是展示数据投毒的 AI 安全文献本身；同时警告随着网络语料越来越多由 AI 生成（代理日志、合成文档、攻击样本、评测材料等），该问题会更突出。 |

### 6. STOP CSAM Act 被塞入 NDAA，隐私与执法争议再起

| 原文 | [Stop the STOP CSAM Act](https://blog.cryptographyengineering.com/2026/12/11/stop-the-stop-csam-act/) |
| --- | --- |
| 摘要 | Matthew Green 指出，STOP CSAM Act 被塞入 FY2027 NDAA；他认为该法案通过移除平台责任豁免、让第三方可起诉未扫描内容的服务商，绕开政府直接要求扫描的第四修正案限制，从而可能迫使云端/加密存储服务部署扫描（含 AI 扫描）并上报 NCMEC。HN 讨论中也出现反向法律解读：作者 hackingonempty 引用法案文本称仍需“actual knowledge”，并列出对端到端加密、设备加密、无法解密等情形的免责条款（“independent basis for liability”）。 |

### 7. “又被 Microsoft 坑了”：GitHub 稳定性争议指向平台单点依赖

| 原文 | [Whoops We All Relied on Microsoft and Got Burned Again](https://matduggan.com/whoops-we-all-relied-on-microsoft-and-got-burned-again/) |
| --- | --- |
| 摘要 | Mat Duggan 以“微软产品周期”叙事批评 GitHub 可靠性下滑，认为微软收购后产品会经历“变好—变差—勉强够用”的循环，并把 GitHub 纳入该模式。HN 评论区对因果提出反证：有人认为 Agentic coding 带来的负载变化更能解释故障，也有人指出文中图表来自状态页数据，GitHub 在收购前后状态页透明度/更新方式变化会扭曲历史可用性对比（并举 2018-10-21 长时间事故为例）。 |

## 技术雷达

### 8. Cosmopolitan v5.0.0 把“构建一次到处跑”的 C/C++ 运行时再推进一档

| 原文 | [Cosmopolitan v5.0.0](https://github.com/jart/cosmopolitan/releases/tag/5.0.0) |
| --- | --- |
| 摘要 | Cosmopolitan Libc 5.0.0 发布。发布说明称其延续“让 C/C++ 像 Java 一样一次构建到处运行”的 APE/polyglot 路线，可在 Linux、macOS、Windows、FreeBSD、OpenBSD 7.3、NetBSD、BIOS 原生运行。该版本修复历史性的 errno 符号/常量问题，加入可线程扩展的 malloc/realloc、`open_memstream()`、更完整的 `fscanf()`，改进 Windows 路径与真实 `vfork()`，提供 C11 threads，完善 `clock_gettime()` 在 BSD 单调时钟语义上的兼容，并重写 GCC/Clang TLS 代码生成以避免启动时二进制变形；还提到 Windows 文件锁实现改进以满足 SQLite 等场景。 |
| 批注 | **tech_scout 视角：** Cosmopolitan 的价值不在“又一个 libc”，而在把跨 OS 分发成本压到单二进制级别；当 AI 代理/CLI 工具需要零依赖分发时，这类运行时是隐性基础设施（置信度 60/100）。 |

### 9. jank 更名为 ClojureNative，获得 Clojure 官方命名背书

| 原文 | [Jank is being renamed to ClojureNative](https://jank-lang.org/blog/2026-12-11-clojurenative/) |
| --- | --- |
| 摘要 | jank 宣布更名为 ClojureNative。作者 Jeaye Wilkerson 称，Rich Hickey 在 Clojure Conj 2026 主动提出将 Clojure 名称授予 jank，讨论过 ClojureC++/ClojureCPP 等命名后，最终选择与 Scala Native/Kotlin Native 对齐的 ClojureNative。迁移将覆盖代码、GitHub 组织、包分发、网站与社交渠道；用户侧变化包括包名改为 `clojurenative`，二进制 `jank` 过渡到 `cljn`，`.jank`/`:jank` 过渡到 `.cljn`/`:cljn`。 |
| 批注 | **tech_scout 视角：** 命名背书是语言项目从“个人实验”进入“生态资产”的强信号；对 Clojure 生态而言，这意味着原生/C++ 互操作路线获得官方叙事入口，后续看包管理与工具链迁移是否顺滑（置信度 66/100）。 |

## 社区之声

### 10. HN 社区征集“学 AI 的硬核技术书”

| 原文 | [Ask HN: Technical Books for Learning AI?](https://news.ycombinator.com/item?id=50854831) |
| --- | --- |
| 摘要 | 帖主寻求学习 AI 的技术书籍/论文，明确希望包含数学细节。高赞回复给出分层路径：作者 `__rito__` 推荐 Jeremy Howard《Deep Learning for Coders》（实践、自顶向下）、Simon Prince《Understanding Deep Learning》（理论+配套 notebooks）、NYU Deep Learning（Yann LeCun/Alfredo Canziani）及 ESL/Goodfellow 等经典；也有评论提醒先补深度学习基础（如 Chollet《Deep Learning with Python》）。讨论反映出社区从“只会调 API”回到数学/原理补课的需求。 |

## 数据速览

_由代码渲染，勿手写（Top10 快照，代码注入）。_