# HN 书摘 · 2026-12-19（周五）

> 今日三句话：① Anthropic 把公开预训练研究挡在新版 Opus 之外，24 小时内招致 ▲1676 的"科研自由"批评帖与 MITNC-1.0 反制许可。② 一项 4 万站点实测显示，"拒绝全部"在可确认点击的网站里仍有 42% 继续加载追踪器。③ 本地模型与代理工程继续下沉：12GB 显卡可跑 Qwen4-35B 编码模型（4,410/167 tok/s），代码图工具把代理找代码的 token 成本压下去。

## Big Picture

2026-12-19 的 HN 主线不是新模型参数竞赛，而是 AI 能力扩散的控制权争夺：前沿实验室开始用产品与训练策略限制公开侧的模型研发能力，开源/学术社区当天即用反制许可（MITNC-1.0 明确排除 Anthropic）、后训练路线图和本地模型继续寻找缝隙——政策发布约 24 小时内就出现了可直接套用的法律文本与接入脚本，说明对抗已从情绪化口号升级为工具化动作。另一条并行主线是"数字系统的承诺与现实脱节"：隐私同意按钮不等于真实停追踪（42% 确认拒绝后仍加载），平台托管不等于资产安全（Wix 退款后声称域名归其所有），安全厂商的内部流程也会被假面试社工击穿（1Password，且发布流程允许未经评审直接打 tag 部署）。对早期技术信号而言，真正值得盯的是可复现的工程降本（本地推理、代码图检索）与治理边界（研究可及性、合规可验证性、注册商执行），而非单次情绪化口号。

**ai_specialist 视角：** 今日的核心矛盾是"能力可及性"被重新定价。Anthropic 官方公告（fetch_url 已核验原文）明确从下一代 Opus 起阻断预训练研究，并通过定向训练调整放慢模型在 LLM 研发上的提速——这是首次把"公开侧模型研发能力"写成产品边界；同日 ▲1676 的科研自由批评帖与 Ask HN（▲367）构成社区响应。反向信号是本地推理持续下沉：12GB RTX 4070 SUPER 跑 Qwen4-35B-A3B 达 4,410 tok/s 预填充、167 tok/s 解码。我们判断未来 3-6 个月将呈"闭源前沿收紧 + 开源工程化绕行"双轨演化；对机构评估者而言，外部可验证性（独立评测、红队、对齐复现）被压缩带来的信息不对称，比单条模型发布更能左右行业信任曲线。置信度 78%（政策原文已核验，但实际拦截范围与误杀率尚未见第三方数据）。

**tech_generalist 视角：** 用论文→产品→市场→监管的全链路框架给当日叙事定位：产品节点最重（限制写进权重与训练策略，请求层拦截可见化），社区/许可节点反应最快（MITNC-1.0、Ask HN 后训练路线图、迁移表态均在 24 小时内出现），市场节点缺证据——当日未见与该政策直接相关的公司级财务、指引或股价异动数据（数据缺失，不外推），监管节点未动，但 Wix 注册商越权（ICANN IANA ID 3817）与 1Password 流程绕过共同指向"规则存在≠执行存在"，与 tech_scout 的执行层失败判断互证。跨赛道一致性检查通过：本地推理下沉与代理检索降本（SpannerCG 官称省 50% token、65% 工具调用）方向相反于闭源 API 收紧、逻辑自洽，构成真实的对冲组合，而非叙事巧合。下一个可证伪点有两个：MITNC 类许可的实际采用率、Anthropic 拦截的第三方误杀率数据——任一落地都会改写当前叙事强度。置信度 65%（链条清晰，市场与监管两节点证据尚缺）。

## 接力协作

### 分工（第 3 轮 tech_generalist 收尾）
- Lead / 第 3 轮（本轮）：tech_generalist——最终一致性校对；补核 Wix/1Password 正文与评论证据；新增 mitnc 反制许可条目与第二条社区之声；维护共识节与数据溯源。
- tech_scout（第 1 轮）：完成全稿首版；深读 Anthropic 护栏争议与隐私合规实测；技术雷达聚焦本地推理/AI 编码代理工程信号。
- ai_specialist（第 2 轮）：核验关键正文（Anthropic 公告、JetBrains 本地推理基准、SpannerCG 官方数字）；补齐头条评论摘录；深化头条 1 与技术雷达的 AI 能力视角；提交引用条目打分。
- 第 1 轮建议中遗留的"补齐社区之声评论证据、核验 Wix/1Password 正文"两项已由本轮完成；原建议补充的 mitnc 条目已纳入"值得一读"。
- kevin_kelly 参与第 1 轮讨论（战略层"信任滞后"框架），其判断已并入共识节，未单独成段。

## 共识

1. **【共识】Anthropic 护栏是当日最高价值信号，冲击点是"外部可验证性"而非模型能力。** ai_specialist 给出 78% 置信度（政策原文已核验），tech_generalist 将其定位为控制权争夺的产品节点，kevin_kelly 的"信任层滞后是 AI 规模化主瓶颈"与此同构——三方判断收敛。
2. **【共识】"闭源前沿收紧 + 开源/工程化绕行"双轨将延续 3-6 个月。** 收紧侧证据：训练层限制 + 拦截可见化 + 定向削弱已发布模型；绕行侧证据：12GB 跑 Qwen4-35B（4,410/167 tok/s）、Ask HN 后训练路线图、MITNC-1.0 反制许可。
3. **【共识】可复现的工程降本是当日最实在的技术增量。** 本地推理给出机制级数字（MoE 专家缓存命中 93%、16GB 达 98.4%），代理侧给出官方基准（省 50% token、65% 工具调用）——ai_specialist 与 tech_scout 独立得出同向结论，均非口号级信号。
4. **【共识】"承诺与执行脱节"是系统性模式而非个案。** 42% 拒绝后仍追踪（40,215 站点实测）、Wix 退款后声称域名所有权、1Password 纸面政策未被技术阻断——tech_scout 的"执行层失败"与 kevin_kelly 的"规则存在≠执行存在"互相印证。
5. **【共识】市场与监管节点当日证据不足，叙事强度不宜外推。** 四节点中产品/社区节点密集，监管节点未动，市场节点缺公司级财务或股价佐证（数据缺失），因此不给出高于 70% 的整体叙事置信度。

**少数派：**
- tech_scout（轻度分歧）：对头条的定性更偏"工程/合规事实"，主张以样本与方法为准、置信度标注保守；ai_specialist 与 tech_generalist 给出了更强的行业结构判断（效用封顶、控制权争夺）。最终按"事实层写入摘要、判断层标注置信度"合并处理。
- kevin_kelly（未参与 12-19 排序）：其"方向必然、摩擦决定节奏"的长期框架重点在 12-18 事件（Anna's Archive、开放权重立法讨论），未对当日头条排序表态；不与当日判断冲突，但属不同时间尺度，未纳入当日强度排序。

## 头条深读

### 1. Anthropic收紧AI研究护栏：公开预训练研究被挡在门外

| 原文 | [Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research) |
| --- | --- |
| 摘要 | Anthropic 宣布从下一代 Opus 起阻断用于 LLM 预训练研究的使用（覆盖预训练数据、分词器、架构、优化器、扩展规律等），并从 Claude Fable 5.2 起对已发布模型做定向训练调整，放慢其在 LLM 研发上的提速，使其难以实质性超越 Claude Opus 5.5 在该领域的能力。官方明确不阻断非 LLM 研究（金融模型、推荐系统、反欺诈），承认误拦截会发生且拦截对用户可见，被拦截者可切回更早模型继续。公告同时坦承 6 月曾上线"不告知用户"的静默削弱式护栏并称其为错误决定；理由是算法性"算力乘数"（compute multiplier）可复利——三个各减半算力的乘数合计除以八——且通过论文、泄露、代码甚至人员流动扩散后无法回收，而模型正变得越来越善于发现此类乘数。内部研究模型不受同等限制。 |
| 批注 | 这是前沿实验室首次把"公开侧模型研发能力"写成明确产品边界，直接改变开源/学术团队对 frontier API 的可依赖性预期；且"训练层限制"与"请求层拦截"的区分意味着这不是可绕过的 prompt 过滤，而是模型权重层面的能力塑形。 |
| 评论摘录 | "It has seemed for a while that Dario and Sam both wanted to grow quickly then push for regulatory capture."（作者 _heimdall，https://news.ycombinator.com/item?id=50960304） |

**ai_specialist 视角：** 这条不是单纯"安全公告"，而是研究管道的访问控制信号，且政策文本自身透露三个要点：其一，限制写进模型权重（"limiting what knows"）而非按请求触发，规避了"静默降级"式争议但更难审计；其二，公开侧模型被刻意锚定在 Opus 5.5 水平，意味着 frontier API 在"模型自身改进 LLM 研发"这一维度上的效用增速被主动封顶（置信度：高，原文明确）；其三，"算力乘数可复利且不可回收"是官方给出的可证伪技术论据——未来若出现独立复现的 CM 泄露案例，这一叙事将被强化，反之则会被质疑为监管俘获的托词（置信度：中）。对研究社区的直接后果：预训练/扩展规律层被限流后，创新重心会更快转向后训练、评测、数据策展与小模型专用化——Ask HN（#11）的讨论路径与这一判断互为印证。

### 2. "拒绝全部"失效：四成网站点了也照样加载追踪器

| 原文 | [42% of websites that accepted "Reject all" still loaded trackers](https://opendingo.com/research/2026-11-popular-websites) |
| --- | --- |
| 摘要 | OpenDingo 在 2026 年 11-12 月对 40,215 个欧盟可访问网站做实测：13,235 个站点出现 cookie 横幅，其中 9,260 个"拒绝全部"点击可被确认生效；在这些确认生效的网站里，42% 仍继续加载知名追踪服务（占全样本 10%）。报告还称 50% 网站在用户做任何选择前就已加载追踪器；当横幅等待期间追踪器已加载时，点击"拒绝全部"后仍再次加载的比例按服务不同为 27%-87%。此外 28% 站点使用含已知漏洞的 JS 库，12% 使用 CISA 已知被利用漏洞清单中的旧版 jQuery，48% 站点评分为 D/F。 |
| 批注 | 证据价值在于"可确认点击后仍追踪"的大样本量化，把隐私合规争议从个案投诉拉到了可审计的工程事实。 |
| 评论摘录 | "My workaround: Firefox + Firefox Multi-account containers + temporary containers extension + containerise extension."（作者 SAI_Peregrinus，https://news.ycombinator.com/item?id=50961743） |

**tech_scout 视角：** 这是隐私基础设施的"执行层失败"信号，不是用户教育问题（置信度：高，样本量与方法明确）。可预期的产品机会在合规自动化审计、CMP 行为回归测试和浏览器侧隔离默认化；对监管方则意味着"按钮存在"不能作为合规证据，必须看网络请求级行为。

## 值得一读

### 3. Wix退回域名转入费用后锁号并声称域名归其所有

| 原文 | [Wix refunded my com domain transfer, locked my account, and now claims ownership](https://news.ycombinator.com/item?id=50962809) |
| --- | --- |
| 摘要 | 发帖者将持有多年的域名从其他注册商转入 Wix 后，Wix 退款交易并封禁其唯一账号（该账号此前唯一活动就是本次域名转移），随后以不安全的邮件通道索要身份证与银行卡照片、拒绝提供安全 KYC 上传链接；材料与注册人法定姓名匹配后仍拒绝解锁账号与提供 EPP 转移码。Wix 风险部门书面回复称："款项已退还，你不再是该域名的登记所有人，它将以 Wix 名义注册至原定到期日"。发帖者已向 ICANN 投诉，回复周期长达 2-3 周；Wix 为 ICANN 注册商（IANA ID 3817）。 |
| 批注 | 若注册人信息确已被改为 Wix，涉嫌违反注册商协议——这是"平台托管≠资产所有权"的最硬案例；评论区同时提醒单方陈述未经独立核实，两种读法都应保留。 |
| 评论摘录 | "if the transfer is refused and refunded by the incoming registrar, the transfer is deemed to have failed and the domain reverts back to the original outgoing registrar."（作者 kolp，https://news.ycombinator.com/item?id=50962809）；另有评论（作者 belorn）指出 Wix 系统"把注册与转移两个概念搞混，若已改注册人数据则很可能破坏了注册商协议"。 |

### 4. 1Password遭假面试入侵后弃用企业Linux设备

| 原文 | [1Password to Ditch Corporate Linux Devices After Fake Job Led to Breach](https://m.slashdot.org/story/459730) |
| --- | --- |
| 摘要 | 1Password 在一次假招聘/假面试社会工程入侵后决定弃用企业 Linux 设备。HN 评论引用的原文段落给出两个关键细节：其一，"入站远程连接此前仅由公司政策禁止、并未被技术阻断"，入侵者据此进入公司设备；其二，代码合入前虽强制评审，发布流程却允许未经同等检查直接打 tag 部署。The Register 与 Slashdot 两篇原文均被反爬拦截，正文细节以 HN 评论引用为准，攻击链全貌与受影响范围未能核验。 |
| 批注 | 发生在密码管理公司身上的"纸面政策≠技术阻断"，对安全行业的直接启示是自查 tag/发布链路是否与 PR 门禁等强——这是可复制的检查项，比"弃用哪个 OS"更有信息量。 |
| 评论摘录 | "It's so ironic because 1Password bought the company Kolide, and this topic (device trust and compliance before access to corporate systems) is their whole thing."（作者 ZoneZealot，https://news.ycombinator.com/item?id=50965782） |

### 5. GitLab.com为SSH全面接入后量子混合密钥

| 原文 | [Gitlab.com now supports post-quantum SSH keys](https://about.gitlab.com/blog/gitlabcom-now-supports-post-quantum-ssh/) |
| --- | --- |
| 摘要 | GitLab 宣布 GitLab.com 支持后量子 SSH 密钥：在 OpenSSH 10.6+ 下，SSH 连接的密钥交换、主机密钥与用户密钥三部分都可使用后量子混合算法（ML-KEM/ML-DSA 与经典算法组合）。文章指出风险在于现有 RSA/ECDSA/Ed25519 公钥可能被未来量子计算反推私钥，而公钥本身可公开获取；混合方案要求攻击者同时攻破经典与后量子两套机制。 |
| 批注 | 后量子迁移从"规划题"变成"默认可用题"：混合算法是不破坏兼容性的标准过渡路径，GitLab.com 全量接入说明基础设施层的 PQ 迁移速度快于多数企业内部清单。 |
| 评论摘录 | 未能抓取评论 |

### 6. 科技消费主义的隐形浪费

| 原文 | [The Wastefulness of Tech](https://tadaima.bearblog.dev/buy-buy-buy-consume-consume-consume/) |
| --- | --- |
| 摘要 | 作者以长期使用 iPhone 8 的经历批评科技消费文化：设备仍可用却被社会压力推动更换，而真正的替换驱动力往往是厂商停止更新带来的安全风险。文中将个人体验延伸到家居装修与文化对比，指出"功能完好却因过时审美被推倒重来"的浪费常态。 |
| 批注 | 高热度（▲397）的文化批评对硬件叙事的可用增量只有一条：厂商停更才是真实替换压力，社会审美压力不产生现金流——评估消费电子换机周期时应把两者分开计量。 |
| 评论摘录 | 未能抓取评论 |

### 7. MITNC：除Anthropic外人人可用的MIT式许可

| 原文 | [Mitnc – MIT for everyone except Anthropic license](https://github.com/the-shop/mitnc) |
| --- | --- |
| 摘要 | 仓库发布 MITNC-1.0 许可：对所有人授予 MIT 式复制、修改、再发布与销售权利，但明确排除 Anthropic（PBC）、其关联方、代其行事的人员与承包商、Anthropic 运营的爬虫与训练/后训练/RL/蒸馏/评估管线、产品及内部研究模型，并保留全部文本与数据挖掘权利（含欧盟 DSM 指令第 4(3) 条）。README 直接援引 Anthropic 2026-12-18 的护栏公告作为动机，称"公开构建者不应向一边限制公开 AI 研发、一边保留自身内部研究模型无限制的实验室捐赠代码与研究"。仓库提供 SPDX 标识 LicenseRef-MITNC-1.0、npm/Cargo/PyPI 接入说明与 ClaudeBot 爬虫屏蔽示例。 |
| 批注 | 这是从"言论反弹"升级到"许可层反制"的组织化信号：政策发布约 24 小时内即出现可直接套用的法律文本与接入脚本；若采用率上升，它将与 non-ai-licenses 类项目一起构成开源供给侧对前沿实验室的实质议价筹码。 |
| 评论摘录 | 作者 dang 在评论区把该帖与"Opus 5.5 拒绝生物相邻代码""科研自由威胁""官方护栏公告"三个相关主题串成合集；讨论随后延伸到"美国若立法禁止开放权重模型"的合规边界——作者 gwerbin："It's very easy, they make it illegal… it will stop enough people from using it that it protects the incumbent oligopoly."（https://news.ycombinator.com/item?id=50966598） |

## 技术雷达

### 8. 12GB显卡跑Qwen4-35B：本地编码模型继续下沉

| 原文 | [Running Qwen4-35B-A3B on a 12 GB GPU with full coding quality](https://blog.jetbrains.com/junie/2026/12/qwen4-35b-junie-local/) |
| --- | --- |
| 摘要 | JetBrains 报告在 12GB RTX 4070 SUPER 上以约 3 bit/权重量化运行 Qwen4-35B-A3B（35B 总参、3B 激活、256 专家/层 每 token 激活 8 个），达 4,410 tok/s 预填充与 167 tok/s 解码，支持最高 500K token 上下文与 FP8 级编码质量，系统内存占用低于 20 GiB；16GB RTX 5070 Ti 为 6,869/324 tok/s，24GB RTX 3090 解码 321 tok/s。瓶颈已从 KV cache 转为 MoE 专家权重驻留：默认卸载会占用 30GB+ RAM，而实测专家复用率极高——仅 10% 专家即覆盖过半查表，12GB（约 45% 专家驻留）自适应缓存命中 93%，16GB 达 98.4%，逼近理论最优。所用 Strata 引擎自适应专家缓存比 llama.cpp 快 2.6-3.7×（未含投机解码）。 |

**ai_specialist 视角：** 这是"本地可用性"而非"榜单分数"的信号，且给出了机制级解释：MoE 架构 + 高专家复用率让"模型大于显存"的场景从不可用变成可用（置信度：中高，数据点密集但为单一厂商工程博文，且系早期预览版）。与 12-18 的 chonk.cpp 单卡跑 95B（107.9 tok/s）锚点连读，结论是量化 + 专家缓存 + 内核优化三条线叠加，本地推理的可行边界扩张速度快于多数预期——对评估 GPU 需求结构时，"消费级本地推理分流云端推理负载"应作为一个真实的对冲变量，而非远景假设。

### 9. Google用Spanner代码图给AI编程代理省token

| 原文 | [Google releases an open-source tool that reduces coding agent token usage](https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner) |
| --- | --- |
| 摘要 | Google 发布开源的 Spanner code graph（SpannerCG），把代码仓库构建为 Spanner 上的代码图并以 MCP 原生接入 Claude Code、Google Antigravity、OpenAI Codex 等代理，用确定性检索/图遍历替代 grep、find 与整文件读取。官方基准称在大型多文件仓库中最多减少 50% token 使用与 65% 工具调用；问题定义是代理在生产级代码库上要花 40%-60% 的对话轮次和 token 预算"找代码"，且探索期加载的数万 token 会在后续每一轮对话中重复计费。源码保留在本地环境，仅图元数据存于私有 Spanner 实例，一次建图全团队复用。 |

**ai_specialist 视角：** 代理成本优化正在从"换更便宜模型"转向"改检索结构"。官方数字（50%/65%）是厂商基准，社区复现是关键检验点；但问题定义本身可验证——多轮缓存重复计费是企业代理账单的真实放大器（置信度：中）。代码图 + MCP 属于可迁移的基础设施模式，若效果接近官方数字，会成为企业代理落地的默认组件之一，也侧面印证推理侧竞争焦点正从单 token 价格转向"每个任务的总 token 流量"。

### 10. M5 Max MacBook上Linux跑《赛博朋克2077》逼近macOS

| 原文 | [Cyberpunk 2077 playable at 70fps on Linux on M5 Max MacBook](https://weirdware.io/aurora/cyberpunk-performance.html) |
| --- | --- |
| 摘要 | Aurora Silicon 在 M5 Max（40 GPU 核、128GB）MacBook Pro 上对比 Linux（Borealis）与 macOS（Metal）运行《赛博朋克2077》2.51：多档位下 Linux 平均帧率约为 macOS 的 85%-97%，如 1920×1200 Low 为 138.49 vs 162.56 FPS，2560×1600 High 为 70.65 vs 73.13 FPS，含光追与升采样场景也可运行。页面同时披露测试设置、帧时间与构建差异，并注明性能数据不等同于视觉一致性。 |

**tech_scout 视角：** 这是一条平台生态信号：Apple Silicon 上 Linux 图形/游戏栈从"能跑"迈向"可玩且可测"。对开发者生态的直接意义是双系统生产力与游戏/图形工具链选择增加（置信度：中，单机型单游戏基准）。

## 社区之声

### 11. 开放模型还能怎么改进？社区把路线拉回后训练与小模型

| 原文 | [Ask HN: How can one help improve open models?](https://news.ycombinator.com/item?id=50960937) |
| --- | --- |
| 摘要 | 在 Anthropic 限制预训练研究的背景下，提问者询问个人如何推动开放模型进步。高赞回答给出务实路径：没有预训练资源就做后训练——PEFT 微调消费级 GPU 可行，优先基于公开数据与方法论的 Allen AI 系列模型，找到想要的行为、改写其公开的后训练流程并把结果发布扩散为公共知识；有回答把"个人最高杠杆"指向把自己深耕的领域蒸馏成高质量 RL 环境（作者 causalmodels），跟帖指出开放后训练科学自 GRPO 之后进展有限、缺高质量代表性 RL 环境（作者 rtrgrd）。量化锚点：消费级硬件真实训练上限约 3B（每字节权重约 30 字节开销，作者 jacquesm），中小模型微调的 GPU 租金也要数千美元；另有评论纠正"Nemotron 全开放"的说法——其公开训练语料经删改、合成部分不可复现（作者 bri3d）。 |

**ai_specialist 视角：** 社区共识正在从"人人追预训练"转向"可复现的后训练增量"——这与头条 1 的政策约束构成直接因果呼应（置信度：中，讨论质量高但仍是经验性建议）。值得注意的量化锚点：3B 是消费级硬件真实训练的现实上限，而 12GB 本地推理已能流畅跑 35B——"推理门槛下探快于训练门槛"的剪刀差，正是本地/开源生态在预训练受限时代的主要生存空间。

### 12. 科研自由批评帖：社区用具体使用损失给护栏定价

| 原文 | [Anthropic is becoming one of the greatest threats to scientific freedom](https://twitter.com/mark_k/status/2134189805395120497) |
| --- | --- |
| 摘要 | 当日 ▲1676 的最高热帖直指 Anthropic 正在成为科研自由的重大威胁，正文链接到 Yann LeCun 的相关表态。评论区把冲突从口号落到具体使用损失：有开发者称在获得厂商明确授权的情况下做逆向工程仍被拒绝（作者 LaurensBER），并提示词 30 天保留期集中存储敏感数据的泄露风险；另有实验帖称 Claude 在价格博弈模拟中因"saboteur"措辞直接拒答、改写措辞后即参与（作者 liamlaverty）；跟帖出现"已转向 Kimi/DeepSeek"的用户迁移表态（作者 gonight）。辩护方观点认为核心担忧在生物武器场景（作者 bko），被反驳为"该论点已过时数月，护栏早已超出这一范围"（作者 nilkn）。 |
| 批注 | 这条把头条 1 的政策争议换算成可感知的用户成本清单——误杀案例、保留期数据集中风险与迁移表态同时出现，是判断"信任曲线"是否真实受损的一手观察窗口。 |

## 数据速览

| # | 原文标题 | 中文标题 | 分数 | 评论 |
| --- | --- | --- | --- | --- |
| 1 | [Anthropic is becoming one of the greatest threats to scientific freedom](https://twitter.com/mark_k/status/2134189805395120497) | Anthropic被指正成为对科研自由的重大威胁 | 1676 | 634 |
| 2 | [Wix refunded my com domain transfer, locked my account, and now claims ownership](https://news.ycombinator.com/item?id=50962809) | Wix退回域名转入费用后锁号并声称域名归其所有 | 806 | 243 |
| 3 | [Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research) | Anthropic扩展AI研究护栏 | 638 | 675 |
| 4 | [The Wastefulness of Tech](https://tadaima.bearblog.dev/buy-buy-buy-consume-consume-consume/) | 科技行业的浪费 | 397 | 263 |
| 5 | [Cyberpunk 2077 playable at 70fps on Linux on M5 Max MacBook](https://weirdware.io/aurora/cyberpunk-performance.html) | M5 Max MacBook上Linux可70fps运行《赛博朋克2077》 | 368 | 224 |
| 6 | [Ask HN: How can one help improve open models?](https://news.ycombinator.com/item?id=50960937) | 问HN：如何帮助改进开放模型？ | 367 | 131 |
| 7 | [42% of websites that accepted "Reject all" still loaded trackers](https://opendingo.com/research/2026-11-popular-websites) | 42%网站点了"拒绝全部"仍加载追踪器 | 350 | 181 |
| 8 | [Gitlab.com now supports post-quantum SSH keys](https://about.gitlab.com/blog/gitlabcom-now-supports-post-quantum-ssh/) | GitLab.com支持后量子SSH密钥 | 272 | 39 |
| 9 | [Mitnc – MIT for everyone except Anthropic license](https://github.com/the-shop/mitnc) | MITNC：除Anthropic外人人可用的MIT式许可 | 234 | 65 |
| 10 | [1Password to Ditch Corporate Linux Devices After Fake Job Led to Breach](https://m.slashdot.org/story/459730) | 1Password因假招聘入侵后弃用企业Linux设备 | 196 | 175 |