> 今日三句话：① P-256/ECC “被破”传闻与 NSA PQC 迁移建议同日共振，工程侧可执行动作是先盘点密钥面再做混合迁移，而非把未证实攻击当既成事实。② Qwen4-35B-A3B 以 Apache-2.0 发布并进入可部署推理生态，开源中型多模态 MoE 的“可跑性”提升，但复杂任务可靠性仍受推理栈与指令遵循限制。③ Anthropic 用 loss/ECI 公开框架提醒：RL 可在 loss 几乎不变时抬升能力，前沿节奏不能只看预训练 loss；同时开发者工具链继续向更小、更可控的 Wasm/文档基础设施演进。
>
> 分工（接力写作）：tech_scout（Lead）负责头条深读与技术雷达，搭建全稿与事实骨架；ai_specialist（本轮）负责 AI/ML 条目深化（模型能力边界、评测/部署可用性、loss-vs-RL 节奏信号）并校准 hype/证据边界；tech_generalist 负责补全/校对值得一读与社区之声的产品与行业语境。后续接力仅在分工范围内增补，不改写他人已确认事实。

## 头条深读

### 1. P-256 疑云触发后量子迁移实操潮

| 原文 | [Did AI rediscover a cryptographic attack NSA had known since 2015?](https://an.dywa.ng/ecc.html) |
| --- | --- |
| 摘要 | 文章将 NSA 近期关于“影响现有密码系统的新发现”与 2015 年前后对 ECC 的异常态度联系起来，推测 NSA 可能早已知晓针对 256-bit 曲线的现实攻击路径，而非全新量子突破；文中同时指出该说法不影响 RSA，并强调 CNSA 1.0 仍保留 P-384/DH/RSA 等选项。作者给出的证据主要是历史政策信号（P-256 退出、对 ECC 迁移的劝退、对混合方案的抵制），并非公开的密码学破译证明。HN 同窗还出现 P-256 “已被破”传闻、SSH/PGP 密钥升级指南、GitHub SSH PQC 配置与 PQC 检测工具等多条跟进帖，说明社区已从“是否属实”转向“如何盘点与迁移”。 |
| 批注 | 这是高影响但证据未闭合的基础设施信号：对工程团队的可执行动作不是恐慌替换，而是先清点 P-256/Curve25519 使用面并准备 PQC/混合迁移路径。 |
| 评论摘录 | “My gut feeling was that the NSA is about ~20 years ahead of the rest of the world in Cryptography.”（作者 mlmonkey，https://news.ycombinator.com/item?id=50762585） |

**ai_specialist 视角：** “AI 重新发现攻击”目前更像叙事放大器而非可复现技术证据；在没有公开论文、可验证复现或受影响实现细节前，应把它归类为高优先级风险监测（P1 级关注），而不是能力突破结论。

### 2. Qwen4-35B-A3B 把中型开源模型推向“本地可跑”前线

| 原文 | [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) |
| --- | --- |
| 摘要 | Qwen4-35B-A3B 在 Hugging Face 以 Apache-2.0 发布，模型卡标注为 image-text-to-text（多模态）并给出评测结果（如 DeepSWE 61.8、GPQA Diamond 86.9、Terminal-Bench 4.1 为 21.2，后者来自 Artificial Analysis 外部评测）。模型卡同时显示 OpenRouter/推理提供方信息与量化/吞吐数据（如 BF16 safetensors 总参数约 56.8B、1M 上下文端点、FP8/BF16 提供方吞吐与延迟信息），表明其已进入可部署生态而非仅论文演示。HN 评论集中在本地推理体验：有用户报告在 RTX 6000 级硬件上可跑长上下文并获得较高吞吐，但也指出复杂指令遵循仍弱于更大模型。 |
| 批注 | 对开发者的实际意义是“可部署性”提升：开源 MoE 多模态模型开始在单机高端 GPU 上进入可用区间，但任务可靠性仍需按场景验收。 |
| 评论摘录 | “Coding seems alright, quite good actually... You just can't cheat on the knowledge.”（作者 gmerc，https://news.ycombinator.com/item?id=50755448） |

**ai_specialist 视角：** 这次发布的信号强度在“工程可用性”而非“能力跃迁”。模型卡给了可核对的评测与部署参数（许可证、模态、上下文、量化/吞吐、外部评测来源），说明开源竞争焦点继续下沉到中型 MoE 的成本-吞吐-可部署三角；但 HN 实测也暴露典型边界——复杂指令遵循与工具使用稳定性仍落后更大模型，不能把 benchmark 单点外推为通用 agent 可靠性。

## 值得一读

### 3. Wax 给 Wasm 手写代码提供可逆高层语法

| 原文 | [Wax: A User-Friendly Syntax for WebAssembly](https://tarides.com/blog/2026-11-26-wax/) |
| --- | --- |
| 摘要 | Tarides 为 wasm_of_ocaml 运行时（约 2.7 万行手写 WAT）打造了 Wax：一种 Rust 风格的 Wasm 语法，可与 WAT/二进制双向转换并生成字节级一致的指令。文章展示了函数、GC 结构体字段访问等写法如何映射到底层 Wasm 指令，目标是降低手写 Wasm 的维护成本而不牺牲对字节码的控制。 |

### 4. Weavon 用 9.3MB Rust 二进制逼近 Pandoc 兼容

| 原文 | [Show HN: Weavon, 99.93% Pandoc in 9.3 MB of Rust, 15-50x faster, PDF without TeX](https://github.com/weavon/weavon) |
| --- | --- |
| 摘要 | Weavon 自称是 Pandoc 3.13 的 Rust 替代实现，单一 9.26MB（ARM64）二进制，宣称在 1MB 输入上比 Pandoc 快 15.3x–49.7x，并在 65,937 个基线测试单元中匹配 65,891（99.93%）。项目还内置嵌入式 PDF 引擎、WASM 沙箱过滤器、MCP/LSP/预览等工具链能力，定位是“可替换 + 可嵌入”的文档转换基础设施。 |

### 5. Anthropic 用 loss/ECI 讨论前沿能力节奏

| 原文 | [Measuring model capabilities for pacing the frontier](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier) |
| --- | --- |
| 摘要 | Anthropic 回应 OpenAI 关于预训练 loss 作为“节奏指标”的提议，公开自家 loss 曲线并指出 loss 不能单独衡量能力：大规模 RL 可显著提升 ECI 等能力指标而几乎不改变 loss。文章还警告 loss 易被 Goodhart 化、且单限预训练会激励更多 RL，并给出算力口径观察（多数前沿模型训练算力低于 1e26 FLOPs）。 |

**ai_specialist 视角：** 这篇的价值不在“再发一条曲线”，而在把能力度量拆成两层：预训练压缩能力（loss）与后训练/推理期能力释放（ECI/AECI）。对行业判断的含义是：① 只盯 loss 会低估 RL 与推理时计算带来的真实能力增益；② 只限预训练会把竞争压力推向 RL，可能放大对齐与监控难度；③ 训练算力口径（<1e26 FLOPs 仍可推前沿）说明算法/数据/RL 效率已是主变量，单纯用 FLOPs 叙事会误判竞争门槛。

### 6. GCP 告警延迟 10 小时带来 7.6 万美元账单

| 原文 | [Google sent me to collections: GCP's 20-min AI alert fired 10h late ($76K bill)](https://www.reddit.com/r/googlecloud/comments/1yazk1p/google_sent_me_to_collections_20min_vertex_ai/) |
| --- | --- |
| 摘要 | 帖子描述 GCP 预算/告警未按预期及时触发，导致 Vertex AI 相关费用飙升到 7.6 万美元并进入催收流程（以发帖者陈述为准）。HN 讨论的共识不是“别用云”，而是预算告警不足以充当安全阀，工程侧需要硬上限、配额、熔断与独立计量来限制爆炸半径。 |

### 7. HN 招聘趋势可视化提供就业结构侧写

| 原文 | [HN Jobs Trends](https://hnjobs.mathieularose.com/) |
| --- | --- |
| 摘要 | HN Jobs Trends 将 Hacker News 招聘帖按时间与关键词做可视化，便于观察技术栈与岗位方向的起伏。页面本身信息密度低于交互图表，但作为长期序列工具，可用于交叉验证“某类技术是在扩张还是降温”。 |

### 8. Darling 把 macOS 兼容层推进到 WebKit/Steam 路线

| 原文 | [Darling: Steam, WebKit and the Road to Mac OS 9](https://blog.darlinghq.org/2026/12/03/steam-webkit-and-the-road-to-mac-os-9/) |
| --- | --- |
| 摘要 | Darling 项目更新了在 Linux 上运行 macOS 软件的兼容层进展，文章标题指向 Steam/WebKit 等复杂组件的推进路径。由于本轮未能抓取到正文细节，当前只能确认其作为兼容层工程进展信号，具体兼容范围与稳定性需以原文后续细节为准。 |

## 技术雷达

### 9. PQC 迁移检查工具开始产品化

| 原文 | [Got PQC?](https://www.gotpqc.com) |
| --- | --- |
| 摘要 | Got PQC 提供域名级 PQC 检测入口，并附带 HAProxy 启用后量子加密/TLS 终止的配置指引。它代表 PQC 从标准讨论进入“可扫描、可配置、可运维”的工具层，但检测覆盖范围与误报/漏报情况未在页面展开。 |

### 10. Wax 的价值在于“可逆”而不只是语法糖

| 原文 | [Wax: A User-Friendly Syntax for WebAssembly](https://tarides.com/blog/2026-11-26-wax/) |
| --- | --- |
| 摘要 | Wax 支持从 WAT/二进制反向生成高层语法，这让“阅读编译产物→修改→再落回字节码”成为可能。对 Wasm 运行时、编译器后端和安全审计场景，这种可逆性比单向 DSL 更关键，因为它降低了手写底层代码的审查门槛。 |

## 社区之声

### 11. 开发者在寻找“非 AI”产品的生存空间

| 原文 | [Ask HN: What non-AI products are you working on?](https://news.ycombinator.com/item?id=50760079) |
| --- | --- |
| 摘要 | 帖子发起者明确提出“很多产品并不需要 AI 功能”，评论区出现家庭照片私密分享、即时语音呼叫、食品塑料检测下单等具体项目。高赞回复显示一部分开发者在主动回避 AI 叙事，转向隐私、家庭协作和线下服务等可验证需求。 |

### 12. “我是在开发还是在高效搜索”仍是开发者身份焦虑

| 原文 | [Am I a developer or just a good Googler? (2013)](https://www.hanselman.com/blog/am-i-really-a-developer-or-just-a-good-googler) |
| --- | --- |
| 摘要 | 这篇 2013 年旧文被重新翻起，讨论开发者对“查资料是否算能力”的焦虑。结合当下 AI 编程工具普及的背景，这类旧帖回潮反映的是工具变强后对“理解与责任边界”的再确认，而非单纯怀旧。 |

## 数据速览

（由代码渲染，勿手写）