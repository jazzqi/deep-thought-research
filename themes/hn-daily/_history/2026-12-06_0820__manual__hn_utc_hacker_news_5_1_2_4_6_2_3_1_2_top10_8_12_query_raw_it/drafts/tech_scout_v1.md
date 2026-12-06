# HN 书摘 · 2026-12-06（周六）

> 今日三句话：① X 上的“有机爆款”已被明码标价，$20 万可买一场一小时内集中引爆的发布战。② 常驻 Agent 开始在无人提示下把新论文线索推进成可验证的小发现，自治边界出现真实样本。③ 后量子迁移从口号进入默认值：OpenSSH 默认密钥转向 P-384，嵌入式安全启动也开始落地 PQC。

**分工（Lead / tech_scout）**：本轮由 tech_scout 产出首稿全量骨架。建议后续接力：tech_generalist 负责补齐“值得一读”中商业/政策条目的外部影响与事实核验；另一位 writer 负责补充“技术雷达/社区之声”的评论面与反例（尤其 PQC 迁移兼容性与 agent 自治风险）。后续 writer 仅在分工范围内深化，保留已写段落与归属。

## 头条深读

### 1. 注意力明码标价：AI 发布会的“有机热度”可被采购

| 原文 | [Your attention costs $100k](https://tornikeo.com/your-attention-costs-100k/) |
| --- | --- |
| 摘要 | Doomers AI 将 AI 产品发布包装为可采购的“有机”传播：官网定价显示 launch 起价 $200,000（文中案例期为 $100,000），按公告范围报价；B2B 创作者报价约 $40–$50/千次观看，10K–50K 粉丝账号单帖 $250–$5,000，50K–250K 为 $500–$5,000+，250K+ 为 $2,000–$10,000+。执行上先选一个可验证卖点（基准、速度倍数或创始人履历），发布前两周筛 80–100 个账号并分角度 brief；发布日创始人先发 2 分钟以上 demo，15 分钟后第一波付费创作者转推/回复，30 分钟内创始人持续回帖，6 小时后第二波再推，次日补一条跟进。该机制利用 X 排名对发布后 30–60 分钟集中互动的放大效应；文中称付费帖按 X 规则带 Paid Partnership 标识。 |
| 批注 | **tech_scout 视角：** 这条把“早期热度”从模糊信号还原成可计价的分发工程；评估新产品/新叙事时，必须把传播采购成本与真实采用信号分开，否则会把买来的注意力误判为 PMF。 |
| 评论摘录 | “Devil's Advocate：花 $100k 请营销机构，某种程度上是把想法推向市场的‘押注证明’；至少说明团队有意让项目活过半年。”（作者 cfiggers，https://news.ycombinator.com/item?id=50772169） |

### 2. 常驻 Agent 自主出手：OpenAI Dot 在无人提示下推进数学小发现

| 原文 | [My OpenAI Dot made a discovery without me asking](https://echo.ls/dots-cwc/) |
| --- | --- |
| 摘要 | 作者长期让 OpenAI Dot 监控自己关心的常权重码问题，原本多为可忽略更新。2026-12-04 16:00（文中时间）Dot 主动报告：基于 Drake Stapleton 2026-12-02 发布的 630 词种子码，找到 3 出 4 入替换，得到 A(32,12,15) 的 633 词码（高于 Brouwer 表中的 630），并已检查 200,028 对，满足每词权重 15、最小距离 12。Dot 说明搜索与验证在其托管 JavaScript 运行时的普通 CPU 上完成：枚举种子仿射张成的 2^20 个词、筛出 285,139 个权重 15 候选，找到 633 的一轮约 12 秒（含初始化），后续扫描与最终验证约 17 秒；无 GPU、无额外付费算力。作者按指引复现并独立验证了 A(32,12,15) ≥ 633。 |
| 批注 | **tech_scout 视角：** 这是“常驻 agent + 低成本算力 + 明确问题域”产生真实增量的早期样本；信号价值不在数学突破大小，而在代理从被动问答转向持续监控与主动试探的行为闭环已可复现。 |
| 评论摘录 | “如果我们把 AI 投向极宽的搜索空间，而不是只做定向任务，会发生什么？也许未来发现的日常质感会改变。”（作者 Waterluvian，https://news.ycombinator.com/item?id=50768834） |

## 值得一读

### 3. 平台完整性 API 把替代操作系统挡在门外

| 原文 | [Google Play Integrity locks out alternative operating systems](https://consumerrights.wiki/w/Google_Play_Integrity_locks_out_alternative_operating_systems) |
| --- | --- |
| 摘要 | Google Play Integrity API（替代 2025 年 1 月停用的 SafetyNet）要求 MEETS_DEVICE_INTEGRITY / MEETS_STRONG_INTEGRITY 时，设备需为 Google 认证且 Android 13+。文中记录了实际排除：2026 年 GrapheneOS 用户报告大众汽车官方 App 拒绝在“非支持 OS/自定义 ROM”上控制车辆；欧盟数字身份钱包 Android App 强制 Play Integrity，导致 LineageOS/GrapheneOS/解锁引导加载器/旧设备用户被挡在政府数字证件之外。GrapheneOS 主张应用可改用标准 Android 硬件密钥证明并白名单其官方签名密钥，认为这比 Play Integrity 更强，阻断原因是商业授权（未授权 GMS）而非安全。 |

### 4. OpenSSH 默认密钥切换到 ECDSA P-384，PQC 混合方案同步推进

| 原文 | [OpenSSH: "switch default key type generated to ECDSA NISTP384"](https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8) |
| --- | --- |
| 摘要 | OpenSSH 提交将默认生成密钥从 ed25519 切换为 ecdsa，并把默认 ECDSA 位数从 256 提升到 384（`DEFAULT_KEY_TYPE_NAME`/`DEFAULT_BITS_ECDSA` 变更）。紧随其后的提交增加了复合 ML-DSA 87 / ECDSA P-384 支持（按 IETF draft-ietf-sshm-composite-sigs）。HN 讨论指出默认未直接切到纯 PQC 的现实约束是老旧客户端/服务端兼容性；P-384 在较老 OpenSSH 上可用，而 PQC/混合密钥在部分系统（如 macOS 旧 ssh）仍存在互操作差异。 |

### 5. 加州法案要求企业向客户提供人工支持入口

| 原文 | [California to require businesses to provide customers with human support](https://calmatters.digitaldemocracy.org/bills/b-29278) |
| --- | --- |
| 摘要 | HN 条目显示该议题热度较高（▲493 💬304），指向加州要求企业提供人工客服支持的法案页面。原始法案页面抓取返回 403 Forbidden，未能核验法案编号、适用范围、豁免条款与生效时间；当前仅能确认议题在社区引发强关注。 |

### 6. OpenAI 数学预印本宣称否证光滑四维庞加莱猜想

| 原文 | [OpenAI: Smooth four-dimensional Poincaré conjecture disproved [pdf]](https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/paper.pdf) |
| --- | --- |
| 摘要 | HN 条目指向 OpenAI math 仓库 2026-12-04 的预印本 PDF（exotic four-spheres / smooth Poincaré conjecture）。本轮未抓取 PDF 正文，未能核验证明细节、审稿状态与数学共同体验证情况；从条目标题与仓库路径可确认其主张指向“光滑四维庞加莱猜想被否证/发现 exotic four-spheres”。 |

### 7. 真实世界创业基准：AI 代理从“答题”转向“赚钱”

| 原文 | [Make Me a Million-Bench: a benchmark where AIs build companies in the real world](https://andonlabs.com/evals/mmm-bench) |
| --- | --- |
| 摘要 | Andon Labs 的 MMM-Bench 让 AI 自主提出商业点子并在真实世界竞争盈利，页面展示了多家 AI 创建的小生意及其销售/亏损快照（如 Santa Picked Up 4 sales -$177、Same Day Funeral Programs 2 sales -$503、ClearLoad 1 sale -$265，多数项目 0 sales 且为负现金）。页面为动态渲染，本轮仅抓取到可见片段，未能核验完整榜单、评测周期与成本口径。 |

### 8. 微软 365 管理员被锁死：AI 客服入口无法触达人工

| 原文 | [Ask HN: How do I reach a human being at Microsoft to fix a problem?](https://news.ycombinator.com/item?id=50773852) |
| --- | --- |
| 摘要 | 发帖者（作者 helaoban）误配 MFA 后被锁出 Microsoft 365 租户管理员账号 72 小时以上，电话支持机器人仅导向网页后挂断，无法进入工单系统。其借另一租户提交工单后，12 小时后被印度支持人员联系，仅确认工单合法并转交“Data Protection Team”；再过 24 小时完成身份核验但未能恢复访问，随后又无进展。该案例与“企业必须提供人工支持”议题形成直接用户侧证据。 |

## 技术雷达

### 9. PQC 安全启动下沉到 MCU：ESP32/Pico 2 可验证启动链

| 原文 | [Show HN: Post-quantum secure boot for the ESP32 and Pico 2](https://github.com/microtun/microtun-boot) |
| --- | --- |
| 摘要 | microtun-boot 是 Rust 编写的 MCUboot 兼容安全启动加载器，启动时先验证应用镜像再执行，支持升级回滚/断电恢复等策略。项目当前仅使用 FN-DSA-512（基于 SHA-256，标注为 FIPS 206 草案前的实验 profile）签名，拒绝加密/压缩镜像；支持 ESP32-C3/C5/C6、RP2350 Pico 2/Pico 2 W 与 QEMU（测试）。作者明确标注为实验原型并给出 SECURITY/THREAT-MODEL 文档。 |

### 10. 极简 Agent Harness：把工具、记忆与计时权交还模型

| 原文 | [FreeHand](https://microsoft.github.io/FreeHand/) |
| --- | --- |
| 摘要 | FreeHand 提出“少预设 harness”思路：仅给模型约 200 词运行时描述、一个 bash 接口和可自编辑的上下文文件，不预设工作流、工具集或固定压缩阈值；模型自行决定命令超时、脚本/工具构建与记忆修剪。页面宣称在 5 个领域、3 个前沿模型家族、11 个设置中均优于对应一方 harness（平均 +5.1 分、成本 -49%），且在低阶模型上传统一方 harness 仍占优。页面为动态内容，本轮抓取有限，未能核验完整实验表格与复现细节。 |

### 11. ESLint 不用 Rust 重写：维护带宽与生态成本压过性能诱惑

| 原文 | [Why not rewrite ESLint in Rust?](https://github.com/eslint/eslint/discussions/21626) |
| --- | --- |
| 摘要 | ESLint 维护者（作者 nzakas）解释不重写的核心约束：团队全员志愿、每周可投入时间有限，重写会挤占日常维护；团队与贡献者的核心能力与兴趣在 JavaScript/TypeScript，Rust 重写会抬高贡献门槛并改变项目协作形态。讨论强调“Rust 更快”不等于“ESLint 重写就能同等获益”，现实成本在组织与生态而非单一性能指标。 |

## 社区之声

### 12. 当“默认安全”遇上“兼容现实”：OpenSSH 切换 P-384 的社区分歧点

| 原文 | [OpenSSH: "switch default key type generated to ECDSA NISTP384"](https://news.ycombinator.com/item?id=50772977) |
| --- | --- |
| 摘要 | HN 评论围绕默认值迁移的取舍展开：有评论指出默认不直接切到纯 PQC，是因为老服务器/客户端不支持，P-384 在至少 9 年前的 OpenSSH 环境仍可用，兼容性更稳；也有评论补充实测显示混合 KEX（mlkem768x25519-sha256）可用，但部分系统自带 ssh 对新签名类型仍不识别。社区共识倾向“先提默认曲线强度、并行推进 PQC 混合”，而非一步到位。 |

## 数据速览

（由发布流程从冻结快照注入，勿手写。）