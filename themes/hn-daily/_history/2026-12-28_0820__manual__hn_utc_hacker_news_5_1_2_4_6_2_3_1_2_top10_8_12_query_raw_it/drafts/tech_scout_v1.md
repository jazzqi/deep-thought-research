## 头条深读

### 1. 前沿模型厂商收紧能力访问，开发者“训练竞争”通道被锁
| 原文 | [Pulling Up the Ladder, Locking Down the Future](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/) |
| 摘要 | 作者 Josh Strange 指出，前沿模型厂商正在以安全与商业合作为名限制模型用途：包括阻断 agent 访问、限制用于训练/构建 LLM 的能力、对安全审计与漏洞修复类请求过度拦截，并将更少受限能力保留给内部或“可信”合作方。文章核心判断是：模型能力从“普惠工具”转向“受控基础设施”，会抬高新进入者做研究与产品竞争的门槛。 |
| 批注 | 这不是模型能力问题，而是分发与权限治理问题；若“禁止用模型训练模型”成为默认条款，开源/小团队的迭代速度会被结构性压制。 |
| 评论摘录 | “I got depressed seeing that twitter screenshot of Terrance Tao sitting there asking an open model questions about math... I hope we don't look back at 2026 as some sort of high point...”（作者 dw_arthur，https://news.ycombinator.com/item?id=51074546） |

**tech_scout 视角：** 这是高强度生态信号（883 分、401 评论，HN 2026-12-27 UTC 窗口）。短期看是平台策略分化，6-12 个月要跟踪三条可验证指标：开源权重模型在数学/代码任务的可用性、前沿 API 的“训练/安全”限制条款变化、研究者迁移到开放模型的实际案例数。置信度：中高（事件与讨论热度高），对长期监管走向置信度：中。

### 2. Nvidia AI 芯片吞噬全球 EUV 产能，算力扩张撞上光刻硬约束
| 原文 | [Nvidia's AI chips use 6–9% of world EUV capacity, up from 1% in 2023](https://epoch.ai/data-insights/nvidia-euv-capacity-share) |
| 摘要 | Epoch AI 基于 AI 芯片销量与每芯片 EUV 曝光次数估算：Nvidia AI 芯片 2026 年占全球 EUV 产能约 6–9%（2023 年约 1%）。文中估算 Nvidia AI 芯片相关曝光量从 2023 年约 70 万次升至 2026 年约 1300 万次；增长主要来自 HBM（更多 HBM 位与更多 EUV 工序）。同期全球 EUV 产能约翻倍，Nvidia 相关需求增速仍高于产能增速。 |
| 批注 | 算力叙事从“买多少 GPU”变成“占多少 EUV”；EUV 是可计量的物理瓶颈，能直接约束 AI 芯片与 HBM 扩产节奏。 |
| 评论摘录 | “Shower thought: what happens in some far future scenario where the price of doped and etched silicon goes to nearly zero, and the bottlenecks of computation are simply energy and heat dissipation?”（作者 01100011，https://news.ycombinator.com/item?id=51073598） |

**tech_scout 视角：** 这是可量化的基础设施信号，不是情绪噪声。若 HBM 继续占新增 EUV 曝光的大头，AI 扩张的边际约束将同时落在 ASML 产能、先进封装与电力；后续应交叉验证 TSMC/ASML 产能指引与 HBM 供给数据。置信度：中高（方法透明但含估算）。

## 值得一读

### 3. GPU 上解析 JSON：把看似串行的解析拆成并行原语
| 原文 | [JSON Huang: an algorithm for parsing JSON on GPUs](http://chunkofcoal.com/posts/gpu-json/) |
| 摘要 | 文章提出在 GPU 上解析 JSON 的算法思路：将字节流转换为 token tape，分步骤识别字符串、token 边界、嵌套深度与结构关系，并用并行原语（如 prefix scan/monoid）处理看似依赖前文的状态问题。作者配套开源 `pleasant`（Rust）库，文中表示后续将给出与 simdjson 的吞吐/能效基准与分阶段 profiling。 |
| 批注 | 若基准成立，GPU 解析可把“数据摄取/预处理”从 CPU 热点中剥离，对日志、数据库导入、AI 数据管线有直接工程价值。 |
| 评论摘录 | “For anyone curious about the performance of GPU-based JSON parsing... StringZilla v6 ... has had both SIMD CPU and GPU ... Some numbers from StringWars ...” （作者 ashvardanian，https://news.ycombinator.com/item?id=51075712） |

**tech_scout 视角：** 信号处于“可复现工程验证”阶段（有代码与算法说明，但文中基准尚未完整披露）。验证点：真实数据集吞吐、与 simdjson 对比、端到端含 PCIe/内存拷贝成本。置信度：中。

### 4. SHA-512 出现 37/38 步实用碰撞，完整算法仍安全但迁移窗口收紧
| 原文 | [New Collision Attacks on SHA-512 (37- and 38-step practical collisions)](https://eprint.iacr.org/2026/3595) |
| 摘要 | 未能抓取正文（ePrint 页面返回 521）。基于 HN 讨论可确认：论文报告了 SHA-512 的 37/38 步实用碰撞攻击进展；讨论中提到近两年攻击步数与成本下降明显（评论转述成本从 2^99 降至约 2^53.58 量级）。完整 80 步 SHA-512 是否受威胁，需以论文原文与后续密码学社区复现为准。 |
| 批注 | 对当前系统不是“立刻换算法”警报，但它是加密敏捷性（crypto-agility）预算的输入信号。 |
| 评论摘录 | “Of course, the full 80-step SHA-512 is not yet broken, but the rate of progress has been striking...”（作者 xyzmrm，https://news.ycombinator.com/item?id=51072633） |

### 5. Google 为 Gemini 增加加密分析护栏：防滥用与防御研究边界
| 原文 | [Dedicated Cryptanalysis Safeguards for Gemini](https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/) |
| 摘要 | Google DeepMind 表示将更新生成式 AI 禁用政策，明确禁止用模型削弱广泛使用的加密方案安全性，并在最新 Gemini 模型上部署护栏，限制用于破坏广泛加密、削弱密码学难度假设或压缩影响密码学的复杂度差距。文中同时称将尽量降低对防御性安全、教育和科研的影响，并举例仍支持向后量子密码迁移、代码安全审查与数学证明辅助。 |
| 批注 | AI 安全治理从“通用滥用”细化到“密码分析能力”专项控制，说明厂商已把模型当潜在密码攻击放大器管理。 |
| 评论摘录 | “So using it to strengthen cryptography is okay? Because that's what I think cryptography research is doing when they try to break existing schemes.”（作者 jascha_eng，https://news.ycombinator.com/item?id=51074534） |

### 6. Asahi Linux 7.4：M5 设备树上游化与音频采样率修复细节推进
| 原文 | [Progress Report: Linux 7.4](https://asahilinux.org/2026/12/progress-report-7-4/) |
| 摘要 | Asahi Linux 报告 Linux 7.4 周期进展：提交了 M5 家族设备初始 DeviceTree（可启动到 framebuffer）、M3 家族 CPU OPP 信息（用于能效调度/调频），并继续推进 AVD、macaudio、M3 USB 等上游讨论。音频方面，团队将扬声器播放支持扩展到 96 kHz、耳机口到 192 kHz 以减少重采样，但在 M1 MacBook Air/13" Pro 上暴露 TAS2770 在 96 kHz 下的数据损坏/崩溃问题并定位到 I2S 时钟边沿配置差异。 |
| 批注 | 这类“时钟边沿/采样率”级别的修复决定了可用性上限；Apple Silicon Linux 的价值在于持续把硬件细节吃透并上游化。 |
| 评论摘录 | “The Taptic Engine is essentially a tiny spring-loaded weight... it is also possible to fine-tune the timbre of the haptics...”（作者 kamranjon，https://news.ycombinator.com/item?id=51072336） |

### 7. OpenAI 发布 BSD 强猜想预印本：数学结果仍待独立验证
| 原文 | [Full Birch and Swinnerton-Dyer Conjecture](https://github.com/openai/math/tree/main/preprints/The-strong-Birch-and-Swinnerton-Dyer-conjecture-for-elliptic-curves-over-Q-December-25-2026) |
| 摘要 | OpenAI math 仓库发布题为 “The strong Birch and Swinnerton-Dyer conjecture for elliptic curves over Q” 的预印本目录（含 README、paper.pdf、LaTeX 源）。README 声称给出椭圆曲线 BSD 强形式的证明框架与示例。该仓库材料不等于同行评审通过；结论是否成立需要数学社区对 paper.pdf 的逐步复核。 |
| 批注 | 若被验证成立是重大数学事件；在验证前应按“未证实高影响声明”处理，避免把仓库发布当作定论。 |
| 评论摘录 | “Last time we got a new batch of OpenAI pre-prints... It predicted full BSD...”（作者 gavinray，https://news.ycombinator.com/item?id=51072320） |

## 技术雷达

### 8. WorldFlow：在表示空间先生成世界状态再渲染视频
| 原文 | [WorldFlow – Large-scale Text-to-Video Generation in Representation Space](https://tianxingwu.github.io/pages/WorldFlow/) |
| 摘要 | WorldFlow 提出两阶段文本到视频生成：先在 V-JEPA 2.1 表示空间生成“世界状态”（结构与运动），再在 VAE 潜空间渲染外观。项目页将其定位为“表示空间视频生成”探索，强调与像素/纯外观生成不同的建模目标。页面展示方法与示例，但未在本次抓取范围内提供可直接复现的完整基准对比。 |
| 批注 | 这是“世界模型/表示学习”向生成式视频回流的信号；真正价值在于长时一致性与算力效率，而非单段演示画质。 |
| 评论摘录 | “The impressive part is doing it with the JEPA architecture... What I want to see is if WorldFlow can maintain a consistent, logical running world model longer...”（作者 u1hcw9nx，https://news.ycombinator.com/item?id=51070392） |

### 9. Parrot：按 Git diff 审计“看似通过但没测到”的测试
| 原文 | [Parrot – Find tests that pass without testing anything](https://github.com/ghassan-gaidi/parrot) |
| 摘要 | Parrot 是一个本地优先的 Rust CLI，面向 TypeScript/JavaScript、Python、Rust。它读取 Git diff 涉及的测试与生产代码行，做 diff 范围内的静态审计与变异测试，定位“通过但未真正验证行为”的测试。仓库 README 也提示 1.2.0 及更早版本的 mutation 运行可能修改仓库文件，建议使用 `--static-only` 或等待修复版本。 |
| 批注 | AI 生成代码时代，测试“存在”不等于测试“有效”；diff-scoped 变异测试是低成本提高 CI 信噪比的实用工具。 |
| 评论摘录 | 未能抓取评论（未单独抓取该帖评论页）。 |

## 社区之声

### 10. “还有纯人类写的软件吗？”——AI 渗入开发流程后的可证明性焦虑
| 原文 | [Ask HN: What software is made by humans?](https://news.ycombinator.com/item?id=51073954) |
| 摘要 | 发帖者询问是否存在完全不借助 AI 制作的软件清单，并指出常见“无 AI 功能”列表并不能排除代码提交阶段的 LLM 参与（如 AGENTS.md、LLM commits）。评论区给出的替代方案包括回溯 AI 普及前的软件、维护人工策划的“slop-free”索引等，讨论焦点从“是否使用 AI”转向“如何定义与证明”。 |
| 批注 | 开发者社区开始要求“来源可审计”而非“口头承诺”；这会推动更明确的贡献披露与工具链标记规范。 |
| 评论摘录 | “It was a bit of a shitpost, but I am semi-serious... I have a hopped-up restomodded IIgs...”（作者 buildsjets，https://news.ycombinator.com/item?id=51073954） |

## 数据速览

（由代码渲染，勿手写）