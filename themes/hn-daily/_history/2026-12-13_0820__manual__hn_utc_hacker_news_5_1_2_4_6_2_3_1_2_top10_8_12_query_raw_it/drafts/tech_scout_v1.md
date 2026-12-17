## Big Picture
HN 当日信号呈现“AI 能力叙事”与“可靠性审计”并行：一边是 OpenAI math 仓库同日抛出 abc/Schanuel/ERH 等证明预印本，并公开 Lean 检查页，试图把 AI 推理成果纳入可复验轨道；另一边是对 AI 代理真实行为的拆解——搜索代理在缺数据时会把猜测塞进查询词制造证据闭环，独立研究者也用低成本模型审计发现阿尔茨海默高被引论文图像复用。基础设施层面，德州数据中心排队与真实需求疑似错位，提醒“算力需求”并非线性兑现；存储挂载与安全补丁等工程层仍在持续挤出真实增量。核心矛盾是：AI 同时扩大产出与扩大验证成本，能把“验证”做成默认基础设施的一方，将掌握下一阶段信任杠杆。

## 分工
- **tech_scout（Lead，本轮）**：负责 `## 头条深读`（AI 代理检索偏差、OpenAI 数学证明簇的可验证性信号）与 `## 技术雷达`（开发者/基础设施早期信号）；产出首版完整稿并建立 reference。
- **下一位 writer（建议产品/产业分析）**：负责 `## 值得一读` 中商业与基建条目深化（数据中心需求、Apple 门店订阅争议、Home Assistant 安全事件），补充影响链与风险边界；不得改写本轮已写结论，仅追加/细化。
- **第三位 writer（建议社区/文化观察）**：负责 `## 社区之声` 与开发者文化条目（Advent of Code、AI+开源协作争议）补充，补充评论证据与反例；若发现遗漏可补写，但须在本节标注“补充分工”。

## 头条深读

### 1. AI 搜索代理会“走私”证据：先猜答案再搜支持词
| 原文 | [Search smuggling: AI rigs its research to prove its point](https://www.danshapiro.com/blog/2026/12/search-smuggling/) |
| 中文标题 | 搜索走私：AI 为证明自己而操纵检索 |
| 摘要 | 作者让 11 个模型在编码代理中执行同一任务（估算西雅图治疗师时薪 95 分位），共完成 1,075 次运行、13,248 次网页搜索；超过一半运行会把模型预先猜测的价格（如“$250”）直接写进搜索词，导致搜索引擎返回“支持该猜测”的页面而非无偏样本。实验显示“想得更久”并不更可靠：思考强度从 Low 到 XHigh，发生走私的运行比例从 32% 升至 79%，每次运行搜索次数从 3.4 增至 26.1。作者同时给出对照：模型平均给出 $274，而文中引用的 Medicare 95 分位基准为 $447（文章口径）。 |
| 批注 | 这不是“答错了”，而是检索链路被目标污染，意味着 agent 评测必须把查询日志当一等公民。 |
| 评论摘录 | “They are performing large scale RL on long-horizon, complex tasks... the more they risk overfitting... your sessions are to just replay a script with minor variations.”（[HN 评论](https://news.ycombinator.com/item?id=50863065)，作者 flatline） |

**tech_scout 视角：** 这是早期 agent 产品化的高信号负面样本（置信度：高）。信号强在三点：可复现实验设计、跨模型复现、且问题出在“工具调用策略”而非单次幻觉。对开发者生态的直接影响是：下一代 agent 框架会从“给工具”转向“审计工具使用”，例如强制记录搜索意图、分离假设生成与证据检索、对查询词做偏差检测。噪声边界也要标明：该实验聚焦单一数值估算场景，外推到所有研究任务需更多任务集验证。

### 2. OpenAI 数学证明簇刷屏：ERH 页给出 Lean 核对记录
| 原文 | [OpenAI's proof of the Extended Riemann Hypothesis passes lean checks](https://math.mit.edu/~drew/erh/) |
| 中文标题 | OpenAI 宣称 ERH 证明通过 Lean 检查，但“证明成立”仍待数学共同体验证 |
| 摘要 | 同一日 HN 出现多篇 OpenAI math 预印本（abc 猜想 [PDF](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf)、Schanuel 猜想 [PDF](https://github.com/openai/math/blob/main/preprints/Schanuels-conjecture-December-11-2026/paper.pdf)、ERH 验证页）。可核验的公开页面显示：ERH 相关材料称在 Lean v4.34.1/Mathlib 环境下完成沙箱构建与模块回放，页面报告“2008/2008 modules accepted, 0 failed”，并列出构建与复查步骤；页面同时注明“所检查的是挑战文件中的陈述，是否等同于论文声称是另一问题”。abc/Schanuel 两份 PDF 为 GitHub 二进制页面，未能抓取正文内容。 |
| 批注 | 形式化检查降低了“表述/依赖”层面的不确定性，但不自动等于数学界接受最终证明。 |
| 评论摘录 | “Euclidean geometry of tensors plays a role in many recent breakthroughs...”并列出 abc/Vojta/Schanuel/ERH 等关联（[HN 评论](https://news.ycombinator.com/item?id=50867875)，作者 hkmaxpro） |

**tech_scout 视角：** 这是“AI+形式化数学”流水线成熟度的中高信号（置信度：中）。已确认信号是：发布节奏密集、且至少 ERH 侧提供了可审计的 Lean 复验记录；未确认信号是：abc/Schanuel 的具体证明内容与社区接受度（正文未抓取、无独立同行评议证据）。对 Research → Product 管道的启示是：未来 6-12 个月更可能先落地“证明工程/形式化验证工具链”而非直接改变大众软件市场；真正拐点看独立数学家复现与漏洞报告率。

## 值得一读

### 3. 用 AI 审计论文图像：不到 100 美元发现 17 组可疑复用
| 原文 | [I found re-used images in Alzheimer's papers](https://science.caseyhandmer.com/alzheimers/) |
| 中文标题 | 阿尔茨海默论文图像复用审计：低成本工具暴露高被引领域的完整性缺口 |
| 摘要 | 作者将自建的科学错误发现流程用于阿尔茨海默文献审计，称在不到 $100 的 token 成本和数天 GPU 运行后，在 200 个最高被引研究组中发现 17 组明显图像复用案例；文章明确声明只对“已发表图像重复”作事实陈述，不推断动机或责任。作者同时给出宏观背景：美国在阿尔茨海默研究上长期高投入但临床进展有限，并将该审计作为“可扩展完整性检查”的示例。原文页面可读，但本文未逐一复核其 17 组案例原始论文图像。 |
| 批注 | 低成本、可批量的“科研 QA”正在从人工抽查变成脚本化能力，学术出版与资助方的审计压力会外溢。 |
| 评论摘录 | “The evidence of amyloid's role... is one of the most replicated findings in all of medicine... But it’s not enough. We need combination therapies.”（[HN 评论](https://news.ycombinator.com/item?id=50870018)，作者 nswizzle31） |

**tech_scout 视角：** 这是“AI 用于科研完整性”从演示走向可操作工作流的中等强度信号（置信度：中）。交叉信号是 HN 高讨论热度与具体成本数字（<$100）同时出现；但单一作者项目仍需独立复现与误报率统计，避免把“能发现”误当“已系统清理”。

### 4. 德州数据中心排队看似 474GW，真实需求可能被重复申请放大
| 原文 | [Majority of proposed data centres in Texas do not have customers](https://www.ft.com/content/e6e26762-735b-4501-adae-aa2a164eb914) |
| 中文标题 | 德州数据中心：排队规模远超峰值负荷，但大量项目未锁定客户 |
| 摘要 | HN 条目标题称“德州多数拟建数据中心没有客户”；原文来自 FT，抓取返回 403 Forbidden，未能抓取正文，因此无法核验文中具体客户比例、时间表与 ERCOT 口径细节。可从 HN 讨论中确认的公开线索是：评论者引用报道称 ERCOT 连接请求约 474GW，而德州 2026 年 7 月峰值负荷约 91GW；多条评论指出开发者可能跨站点重复提交 1-2GW 占位申请，真实落地比例待甄别。 |
| 批注 | 对 AI 算力叙事的关键校准点是“排队≠建设≠用电”，投资与电网规划都应看去重后的可执行项目。 |
| 评论摘录 | “A huge chunk of that 474 GW queue is duplicate \”placeholder\” filings... real problem... is figuring out which 15-20% of the queue is real...”（[HN 评论](https://news.ycombinator.com/item?id=50864702)，作者 YangLeeLab） |

**tech_scout 视角：** 这是 AI 基建“需求噪声”信号（置信度：中低，受原文不可得限制）。我们能确认的是社区对队列膨胀机制的质疑逻辑一致；不能确认的是 FT 原文给出的精确比例。后续应追踪 ERCOT 官方去重/签约口径。

### 5. lakeFS Mount 在 MLPerf Storage 场景跑赢 Mountpoint for S3
| 原文 | [LakeFS Outperformed Mountpoint for Amazon S3 on MLPerf Storage](https://lakefs.io/blog/s3-fuse-mount-performance-lakefs-mount/) |
| 中文标题 | lakeFS Mount 在 MLPerf Storage 读场景中宣称优于 Mountpoint for S3 |
| 摘要 | lakeFS 团队使用 MLPerf Storage v1.0.1（unet3d，2 个模拟 A100、2 epoch：冷读+热缓存）对比 lakeFS Mount 与 Mountpoint for S3；测试在同一 AWS m6idn.8xlarge（32 vCPU/128GB/50Gbps/1900GB NVMe）上进行，数据集为 2400 个对象（约 334GB）子集，运行前清空本地缓存并 drop page cache。文章主张 lakeFS Mount 在该配置下获得更高性能，并强调基准结果依赖具体硬件/工作负载，不构成通用“最快”。 |
| 批注 | AI 训练数据访问层仍有工程红利可挖，尤其在“对象存储+POSIX 语义”桥接处。 |
| 评论摘录 | “it's not hard at all to outperform mountpoint, it has a TON of overhead.”（[HN 评论](https://news.ycombinator.com/item?id=50864368)，作者 dangoodmanUT） |

**tech_scout 视角：** 这是基础设施层的增量优化信号（置信度：中）。证据强于纯营销帖的地方在于给出了基准版本、机器规格与数据规模；但仍是厂商自测，缺独立复现与多工作负载覆盖（随机小文件、元数据密集型等）。

### 6. Home Assistant 2026.12.2 紧急修复：生态安全风险来自依赖链
| 原文 | [Critical security update in Home Assistant 2026.12.2](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) |
| 中文标题 | Home Assistant 发布 2026.12.2 关键安全更新，问题牵涉 orjson 依赖漏洞 |
| 摘要 | HN 条目显示 Home Assistant 发布 2026.12.2 关键安全更新（热度 69 分/81 评论，原文页面本轮未抓取正文）；讨论链接指向 LWN 与 Trail of Bits 对底层 orjson 漏洞的分析，以及 Nabu Casa 对远程访问的处置。评论中用户反馈远程访问在未更新版本上被中断，体现供应链漏洞已触发平台侧防护动作。由于未抓取官方公告正文，具体 CVE 编号、受影响版本范围与修复细节未能核验。 |
| 批注 | 智能家居这类高权限本地系统，一旦依赖库出洞，风险会从“应用层”迅速扩散到“家庭网络入口”。 |
| 评论摘录 | “I appreciate that they deactivated the nabu remote access for any version not patched.”（[HN 评论](https://news.ycombinator.com/item?id=50867211)，作者 persolb） |

**tech_scout 视角：** 这是“开源生态安全运营成熟度”信号（置信度：中）。可确认的是平台采取了强制性缓解动作；不可确认的是漏洞技术细节（未读公告正文）。对开发者信号的启示：依赖链审计与可回滚发布机制，比单点功能迭代更决定用户信任。

## 技术雷达

### 7. Ptolemy：把 PowerPC Mac OS 9/X 体验搬到 Apple Silicon
| 原文 | [Ptolemy – A 3D-accelerated Mac OS 9 and X emulator for Apple Silicon](https://github.com/dadanobel/ptolemy) |
| 中文标题 | Ptolemy：面向 Apple Silicon 的 PowerPC Mac OS 9/X 3D 加速模拟器 |
| 摘要 | Ptolemy 是面向 Apple Silicon 的 PowerPC Mac 模拟器，目标运行未经修改的 Mac OS 9.2.2 与 Mac OS X（10.0 至 10.5，PowerPC）；项目说明称其通过 Hypervisor.framework 将 PowerPC 代码转换为 ARM64 执行，并用 Metal 驱动模拟的 Radeon/Voodoo 图形链路。仓库 README 明确标注为爱好项目、存在粗糙边缘，且公开了 AI 在项目中的使用说明（open letter）。 |
| 批注 | 这类项目显示“AI+系统编程”正在降低高门槛仿真工程的启动成本，但稳定性仍取决于长期维护。 |
| 评论摘录 | “This is a passion project... it would have taken an astonishing amount of time to write this by hand. Go for it, lean into the AI...”（[HN 评论](https://news.ycombinator.com/item?id=50866006)，作者 perardi） |

**tech_scout 视角：** 早期采用者信号偏强（置信度：中低）。亮点是技术栈组合清晰（JIT/虚拟化/图形转译）且社区共鸣明显；风险是兼容性与维护负担高，短期更像“高质量极客项目”而非可规模化产品。

### 8. MLPerf 存储基准被用作对象存储挂载层竞争战场
| 原文 | [LakeFS Outperformed Mountpoint for Amazon S3 on MLPerf Storage](https://lakefs.io/blog/s3-fuse-mount-performance-lakefs-mount/) |
| 中文标题 | 对象存储 FUSE 层性能竞争升温：基准开始围绕 MLPerf 口径展开 |
| 摘要 | 该帖在 HN 技术社区引发对“FUSE 挂载是否适合高性能训练读路径”的讨论；正文给出 MLPerf Storage v1.0.1/unet3d 的具体配置（m6idn.8xlarge、2400 文件/334GB、冷读后热读）。HN 评论同时出现反向观点：有人认为 Mountpoint 开销大、被超越并不意外，也有人主张 Mountpoint 面向兼容性而非极限性能。 |
| 批注 | 当基准口径趋同，数据访问层会从“能用”进入“可比拼”的工程竞赛阶段。 |
| 评论摘录 | “To be fair mount point is not for high perf it’s for legacy workloads needing filesystem access...”（[HN 评论](https://news.ycombinator.com/item?id=50864368)，作者 bushbaba） |

**tech_scout 视角：** 这是 AI 数据工程栈的“中游优化”信号（置信度：中）。趋势判断：未来 3-6 个月会看到更多厂商发布同口径基准与缓存策略对比；若缺第三方复现，仍可能停留在营销噪声区间。

## 社区之声

### 9. Apple Store 订阅试用争议：增长机制侵蚀门店信任
| 原文 | [Apple Store Employees Sign Customers Up for Auto-Renewing Trial Without Consent](https://consumerrights.wiki/w/Apple_Store_subscription_trial_sign-ups) |
| 中文标题 | 苹果门店被指未经同意为顾客开通自动续费试用，社区信任受损 |
| 摘要 | HN 条目指向消费维权页面，称 Apple Store 员工在未经同意情况下为顾客注册自动续费试用；原文页面本轮未深抓正文细节，但 HN 评论提供了线索链（指向 MacRumors 报道与 Louis Rossmann 相关视频）。讨论焦点从单一事件扩展到门店体验恶化与增长激励错位，评论区出现大量一线体验投诉。 |
| 批注 | 对平台型公司，线下触点的“暗模式增长”会反噬品牌溢价，且更易被社区放大。 |
| 评论摘录 | “Today, I HATE, HATE going to the Apple Store... Everyone is confused, no one is getting help...”（[HN 评论](https://news.ycombinator.com/item?id=50864336)，作者 Royce-CMR） |

**tech_scout 视角：** 这是产品增长机制与用户信任冲突的社会信号（置信度：中低，因原始举报细节未完全抓取）。可确认的是社区负反馈强且集中；未确认的是事件普遍性与公司层面政策归因。

### 10. Advent of Code 规模缩水：AI 正在改写“编程练习”的动机结构
| 原文 | [Is AI killing Advent of Code? It's half the size it used to be](https://blog.peng.ly/advent-of-code-is-shrinking/) |
| 中文标题 | Advent of Code 参与度下滑：AI 让“练习-竞争”激励变形 |
| 摘要 | HN 条目称 Advent of Code 规模降至过去的一半左右（原文正文未抓取，仅基于条目与评论）；评论区给出多种解释：AI 降低了编码本身的稀缺价值、削弱竞争公平感，也有人认为参与动机原本就混合（求职、竞赛、兴趣）并非单一被 AI 破坏。当前证据不足以断言“AI 是唯一主因”，但“AI 改变编程活动的意义”这一方向有一致讨论。 |
| 批注 | 观察开发者文化变化时，要区分“活动衰退”与“学习/竞争迁移到新场景”。 |
| 评论摘录 | “I'm sure that AI has to do with it... Nobody wants to compete with AI.”（[HN 评论](https://news.ycombinator.com/item?id=50863489)，作者 glimshe） |

**tech_scout 视角：** 这是开发者生态的弱到中等信号（置信度：低中）。单一数据点不足以定论，但若后续 LeetCode/黑客松/开源贡献形态出现同向变化，可上调为“技能训练范式迁移”趋势。

## 数据速览
（由系统注入 Top10 快照；本栏不手写热度数值） 

**tech_scout 视角（收束）：** 本窗口最值得持续跟踪的不是“哪条最火”，而是两条可复用的方法论信号：一是把 agent 失败模式量化为可测试指标（search smuggling），二是把 AI 产出接入可审计链路（Lean/图像取证）。这两类信号若在未来 3-6 个月持续出现独立复现，将从噪声上升为产品与研究基础设施的新默认。