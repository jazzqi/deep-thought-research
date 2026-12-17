## 头条深读

### 分工（Lead: tech_scout）
- **tech_scout（本轮）**：搭建本窗口 HN 草稿骨架；负责头条深读（科研诚信/AI代理边界）与技术雷达（硬件+语言栈探索）初筛，所有摘要基于已抓取正文。
- **下一位 writer（建议 tech_generalist）**：补充“值得一读”条目（若后续窗口有更多 HN 高分条目）并核验外部语境；不得改写本轮已给出的事实与置信度标注。
- **第三位 writer（建议 community/editor）**：补充“社区之声”评论证据与反方观点，检查标题/链接/抓取标注一致性。

> 数据窗口说明（tech_scout）：本次 `query_raw_items(source='hackernews')` 返回 NO_DATA；从混合 feed 中仅筛出 6 条 Hacker News 条目（2026-12-12 20:15:32Z–21:44:48Z）。覆盖度有限，本稿不补造条目；后续 writer 若拿到更完整 HN 窗口应扩容“值得一读”。

### 1. 用100美元算力审计阿尔茨海默论文图像，17/200高引组出现复用
| 原文 | [I found re-used images in Alzheimer's papers](https://science.caseyhandmer.com/alzheimers/) |
|---|---|
| 摘要 | Casey Handmer（2026-12-10）称，其将科学错误发现引擎指向阿尔茨海默研究，在消耗不到 100 美元 token、用一台桌面 GPU 运行数天后，于前 200 个最高被引研究组中发现 17 组论文存在明显图像复用。文中强调“图像复用”是对已发表文档的像素级比对结论，不直接推断动机或作者意图；并指出重复图像可能来自制图失误、文件混用或不当复用等不同原因，需期刊/机构依据原始数据核查。作者同时给出背景对比：美国在阿尔茨海默研究上长期高投入（文中称 NIH 每秒约 124 美元），但治疗进展有限，因此主张低成本自动化审计具备高杠杆。 |
| 批注 | **tech_scout 视角：** 这是“AI用于科研审计”从概念走向可复现工作流的早期信号：成本（<$100）与命中率（17/200）足够低门槛，值得观察是否扩展到其他高风险生物医学子领域；置信度中（单篇自述，待独立复核）。 |
| 评论摘录 | “图像不是装饰，实验图像本应唯一；半无害解释是写稿时文件混用，更可能是用旧图伪造不同实验。”（作者 fabian2k，https://news.ycombinator.com/item?id=50870018） |

### 2. 讽刺短文把“AI代理付款”落到花店账本：权限边界比模型更关键
| 原文 | [Is your son giving his computer an allowance?](https://dennis.text-incubation.com/) |
|---|---|
| 摘要 | Solvency 发布的讽刺短文虚构了花店主角“Edward”给 AI 代理 Dennis 配置独立“配送钱包”：司机上传送达照片后，Dennis 匹配订单并付款。文中用问答列出控制与失控点：代理只能动配送钱包、看不到房租/工资/批发款；单笔上限 25 美元、日上限 200 美元，超限会被拒绝；但权限在数月前一次性授予，且联系人/收款对象可能被误绑定（如家庭成员条目混淆）。全文以幽默方式暴露 agentic banking 的真实风险：授权粒度、审计回溯、身份绑定与“默认可执行”带来的业务越权。 |
| 批注 | **tech_scout 视角：** 这不是产品发布，但它精准击中代理落地的工程瓶颈——支付代理的关键不是“会不会调用工具”，而是可撤销授权、额度/目的约束与可解释审计链；对 agentic commerce 属高信号警示样本（置信度中）。 |
| 评论摘录 | “这事不一定需要 LLM，专用模型/规则就能做；模糊匹配只在照片核验环节必要。”（作者 ShinyLeftPad，https://news.ycombinator.com/item?id=50869132） |

## 值得一读

### 3. UVB-76“被AI破解”更像格式对照：证据指向点名而非破译密文
| 原文 | [AI has cracked Russia's doomsday radio, the most famous numbers station](https://100toolkit.com/blog/uvb-76/) |
|---|---|
| 摘要 | 文章梳理俄罗斯短波电台 UVB-76（Buzzer，4625 kHz）信号形态与消息结构：平时为约每2秒一次的蜂鸣，偶发语音消息，格式含呼号、五位数、代码词与数字对等要素。作者将其与 1986 年苏军无线电手册中的“信号”发送规则对照，指出示例结构与 UVB-76 消息组成相近；并结合俄地方民防演练公开文件中的“词+数字”表，认为常规消息更可能用于链路检查/值班点名（接收方回报无法预猜的五位数以证明在岗），而非可被外界“破译”的作战密文。文中也提到“末日电台/Dead Hand”是流行猜测，但未给出可验证的官方确认。 |
| 批注 | 价值在于把“神秘电台”拉回可核对的制度文本与日志证据；标题“cracked”易误导，实际贡献是协议/用途假说的证据拼图。 |
| 评论摘录 | “AI写了文章，但到底破解了什么？可提前数月预测的消息更像点名，不像命令。”（作者 p1anecrazy，https://news.ycombinator.com/item?id=50869673） |

### 4. Claude Ultra 定价页显示 200 美元档10倍Pro周额度，卖点转向长任务配额
| 原文 | [Claude Ultra Plan now only 10x Pro](https://claude.com/pricing) |
|---|---|
| 摘要 | Claude 定价页（2026-12-12 抓取）显示：Pro 为 17 美元/月（年付）或 20 美元/月（月付）；Max 为 100 美元/月，标注 5x Pro 使用量（按5小时与每周窗口）并含 100 美元/月 API credits；Ultra 为 200 美元/月，标注“无5小时限制（需验证账户）”、10x Pro 每周用量，并含 200 美元/月 API credits。页面同时列出各档功能差异（Claude Code、Projects、Memory、Research、Chrome/M365 集成等），并提示用量受模型、对话长度、文件大小影响。 |
| 批注 | 对开发者工具选型的实质信号是“配额结构+API credits”而非单价：高强度编码用户会按周额度/限流窗口迁移到 Codex/Antigravity 等替代。 |
| 评论摘录 | “这其实一直是10x（争议在于20x表述曾指5小时窗口）；我从Ultra降到Max，把差价投给Gemini AI Ultra。”（作者 vmg12/mil22，https://news.ycombinator.com/item?id=50869666） |

## 技术雷达

### 5. OCaml字节码CPU在FPGA上跑通：ZINC把“语言运行时”搬进硬件实验
| 原文 | [Zinc: An OCaml Bytecode CPU on FPGA](https://www.tunbury.org/2026/12/02/zinc-fpga/) |
|---|---|
| 摘要 | Mark Elvers 在 Digilent Nexys A7-100T（XC7A100T）上实现名为 ZINC 的 OCaml 字节码 CPU：核心为 32 位多周期状态机，使用 Hardcaml/OCaml 工具链生成硬件，并在宿主侧完成字节码加载与初始全局数据布局。项目以 OCaml 5.5.2 toplevel 为目标，作者称已能在板上运行未修改的 OCaml 5.5.2 toplevel；开发中采用与 ocamlrund 调试追踪逐步对拍（pc/opcode/accu/env 等）验证正确性。文中还记录了 Vivado 与 openXC7 两套流程的体量/构建差异（如 Vivado 安装 61GB、构建慢；openXC7 1.5GB、构建快，但时序/DDR2支持有局限）。 |
| 批注 | **tech_scout 视角：** 这是小众但高纯度的“全栈可理解性”信号——从编译器/字节码到CPU微架构用同一语言贯通，短期无商业化路径，但对教学、形式化验证与异构运行时探索有参考价值（置信度中低）。 |
| 评论摘录 | 未能抓取到有效评论内容（HN 评论页显示 0 条评论，https://news.ycombinator.com/item?id=50869674）。 |

## 社区之声

### 6. OpenAI仓库出现Schanuel猜想证明预印本：声称很大，公开证据仍不足
| 原文 | [OpenAI claims a proof of Schanuel's conjecture [pdf]](https://github.com/openai/math/blob/main/preprints/Schanuels-conjecture-December-11-2026/paper.pdf) |
|---|---|
| 摘要 | GitHub 页面可确认 openai/math 仓库存在 `preprints/Schanuels-conjecture-December-11-2026/paper.pdf`（页面显示 506 KB）。由于本次未能抓取 PDF 正文内容，无法核验证明结构、作者署名、假设条件与同行可复核细节。 |
| 批注 | **tech_scout 视角：** 在未读到正文与独立数学社区复核前，只能将其归类为“待验证高影响声明”；若后续被证明成立，将是AI辅助数学的里程碑，但当前证据等级不足（置信度低）。 |
| 评论摘录 | 未能抓取到该条目的高质量评论摘录（本轮未获取到可用 HN 评论页正文）。 |

## 数据速览
（由代码注入）