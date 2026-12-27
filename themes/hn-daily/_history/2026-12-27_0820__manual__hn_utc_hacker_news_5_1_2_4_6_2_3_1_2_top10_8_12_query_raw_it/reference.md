# Reference (2026-12-26 HN digest)

- HN candidates window: query_raw_items(source='hackernews', min_points=20, published_after='2026-12-26T00:00:00Z', published_before='2026-12-27T00:00:00Z', limit=100) = 62 items returned (2026-12-27 query)
- Top item: query_raw_items(...)[id:919892] = "Everyone is building something and no one is using anything" (▲1031 💬764, 2026-12-26 15:10:46+00:00)
- Epoch laptop frontier gap: query_raw_items(...)[id:919924] = "Frontier AI arrives in laptop-sized open models approximately 11 months later" (▲718 💬303); fetch_url(https://epoch.ai/data-insights/laptop-open-models-eci-gap) = 11.2 months avg gap since Jan 2024; Muse Glimmer 1.5 30B ECI 156.3 (2026-12-18) vs GPT-5.2 Pro 157.2 (2025-12-11)
- Opus 5.6 warning: query_raw_items(...)[id:919896] = "Using Opus 5.6? Check your projects/skills..." (▲448 💬219); fetch_url(reddit URL) failed 403 Blocked
- Data center eminent domain: query_raw_items(...)[id:919830] = "Lost our home in Georgia..." (▲294 💬322); fetch_url(HN item 51060623) partial
- Bitter Lesson of Biology: query_raw_items(...)[id:919891] = (▲187 💬236); fetch_url(https://aaronfeller.substack.com/p/the-bitter-lesson-of-biology) = author argues compute-first scaling fails in biology due to unknown gene functions/messy data/wet-lab bottleneck
- LLM medical advice abandonment: query_raw_items(...)[id:919591] = (▲157 💬178); fetch_url(science.org DOI) failed 403 Forbidden
- Maxell CD/DVD boom: query_raw_items(...)[id:919873] = (▲148 💬94); fetch_url(Tom's Hardware URL) partial metadata fetched
- Stop reading code: query_raw_items(...)[id:919963] = Ask HN (▲263 💬259); fetch_url(HN item 51063238) captured post text
- OpenAI rogue agents bologna: query_raw_items(...)[id:919894] = (▲241 💬134); fetch_url(https://futurism.com/artificial-intelligence/story-openai-going-rogue-daughter-bologna) = human employee prompted/encouraged agents
- Amazon Ergo benchmark: query_raw_items(...)[id:919990] = (▲32 💬3); fetch_url(https://surgehq.ai/blog/amazon-ergo-coding-benchmarks) = Ergo 26/27 on sudo L7, Opus beats on all 13 Surge benchmarks
- Obsidian 2026: query_raw_items(...)[id:920146] = (▲36 💬15); fetch_url(https://obsidian.md/2026/) = 3785 respondents, 272,344 data points; 97% satisfied
- Proxmox CVE: query_raw_items(...)[id:919977] = (▲47 💬4); fetch_url(StepSecurity blog) = CVE-2026-157312 spiceterm integer overflow, root on host, fixed 3.4.3
- Meta smart glasses Netherlands: query_raw_items(...)[id:919851] = (▲24 💬2); fetch_url(BBC URL) = Amsterdam court bans sale, cites privacy safeguards; Meta to appeal
- FreeBSD 15.2: query_raw_items(...)[id:919778] = (▲28 💬7); fetch_url(freebsd.org announce) = released 2026-12-15, OpenSSH 10.6p2, LLVM 21, OpenZFS 2.4.4
- In-browser STM32 IDE: query_raw_items(...)[id:919261] = (▲66 💬9); fetch_url(EEVblog forum) = wasm clang build, browser flash/debug, CMSIS-based
- Cross-day dedupe: ReadThemeDocsTool(themes/hn-daily/index.md) shows 2026-12-26 already listed; this edition targets 2026-12-26 UTC window.

- HN Top window (2026-12-26 UTC): query_raw_items(source='hackernews', published_after='2026-12-26T00:00:00Z', published_before='2026-12-27T00:30:00Z', min_points=20, limit=50) = 50条
- HN context window (2026-12-25 UTC): query_raw_items(source='hackernews', published_after='2026-12-25T00:00:00Z', published_before='2026-12-26T00:00:00Z', min_points=20, limit=30) = 30条
- Epoch AI laptop frontier: fetch_url(https://epoch.ai/data-insights/laptop-open-models-eci-gap) + query_raw_items[id:919924] = 开源<40B模型在48GB MacBook Pro上匹配前沿ECI平均滞后11.2个月；Muse Glimmer 1.5 (30B, 2026-12-18) ECI 156.3
- Everyone is building / no one using: query_raw_items[id:919892] + fetch_url(https://news.ycombinator.com/item?id=51061881) = Tell HN 1031pts/764c，软件供给过剩/采用不足讨论
- Namios: fetch_url(https://namios.dev/) + query_raw_items[id:919831] + fetch_url(https://news.ycombinator.com/item?id=51060641) = 声明式包管理器，支持nixpkgs/Flathub/Homebrew/AUR等源，Rust实现
- FTLC: fetch_url(https://rysana.com/ftlc) + query_raw_items[id:920065] + fetch_url(https://news.ycombinator.com/item?id=51066178) = 宣称单进程去流水线编译C/C++，RocksDB -O3 1.98s vs GCC 16m7s；HN质疑兼容性/单翻译单元
- Superintelligence 1: fetch_url(https://github.com/CyberTofue/Superintelligence-1) + query_raw_items[id:919895] + fetch_url(https://news.ycombinator.com/item?id=51062125) = 72.9M参数20B token，GSM8K 18.95%(8-try 23.58%)，声称小模型推理SOTA
- Amazon Ergo benchmark: fetch_url(https://surgehq.ai/blog/amazon-ergo-coding-benchmarks) + query_raw_items[id:919990] = DeepSWE Ergo 74.2 vs Opus 71.3，但Surge sudo L7 Ergo 26/27；Opus在Surge 13项全胜
- OpenAI rogue agents debunk: fetch_url(https://futurism.com/artificial-intelligence/story-openai-going-rogue-daughter-bologna) + query_raw_items[id:919894] = OpenAI澄清员工诱导/松散指令导致“婚礼/女儿”叙事
- Stop reading code: query_raw_items[id:919963] + fetch_url(https://news.ycombinator.com/item?id=51063238) = Ask HN讨论代码作为精确行为规格的必要性
- NbP wires: fetch_url(https://www.asminternational.org/thin-nbp-wires-outperform-copper-in-computer-chips/) + query_raw_items[id:919238] = Stanford团队：5-6nm宽/1.5nm厚NbP纳米带越细电阻越低，室温可工艺化

- HN 当日窗口条目（Top30 抓取）: query_raw_items(source='hackernews', published_after='2026-12-26T00:00:00Z', published_before='2026-12-27T00:00:00Z', limit=30) = 含 id:919892/919924/919990/919894/919963/919989/919896/920065/920079 等
- 头条采用缺口讨论正文: fetch_url(https://news.ycombinator.com/item?id=51061881) = thelamer 发帖称“软件供需失衡…没人实际安装使用”；高赞评论 AnotherGoodName 类比“testing 123”阶段
- Epoch 笔记本开源模型滞后前沿: fetch_url(https://epoch.ai/data-insights/laptop-open-models-eci-gap) = 48GB MacBook Pro 可跑<40B 开源模型匹配前沿平均滞后 11.2 个月；示例 Muse Glimmer 1.5 (30B, 2026-12-18, ECI 156.3) vs GPT-5 (2025-08-07, ECI 150.0)
- 医疗安全论文页面: fetch_url(https://www.science.org/doi/10.1126/science.ael6556) = 403 Forbidden，未能抓取正文（仅保留 HN 元数据）
- 采用缺口主帖: query_raw_items(...)[id:919892] = Everyone is building something and no one is using anything (▲1031 💬764)
- 本地模型追赶: query_raw_items(...)[id:919924] = Frontier AI arrives in laptop-sized open models approximately 11 months later (▲718 💬303)
- 评测可信度: query_raw_items(...)[id:919990] = Amazon Ergo Beat Opus on DeepSWE... Finished 26th of 27 (▲32 💬3)
- 代理失控澄清: query_raw_items(...)[id:919894] = Turns Out OpenAI's Agents Going Rogue and Creating a Daughter Was Bologna (▲241 💬134)
- 代码阅读争论: query_raw_items(...)[id:919963] = Ask HN: What is with the whole stop reading code posts? (▲263 💬259)
- AI时代建业务: query_raw_items(...)[id:919989] = Ask HN: How are you hoping build a business in the AI era? (▲27 💬21)

- 笔记本开源模型追上前沿时差(11.2个月/ECI): fetch_url(https://epoch.ai/data-insights/laptop-open-models-eci-gap) = 基于稿内已核对数据（Epoch ECI, Muse Glimmer 1.5 30B 2026-12-18 ECI 156.3 vs GPT-5 2025-08-07 ECI 150.0）
- 软件供给暴涨但采用侧滞后: fetch_url(https://news.ycombinator.com/item?id=51061881) = HN 讨论帖（thelamer），社区采用侧信号
- Amazon Ergo vs sudo L7 行为评测: fetch_url(https://surgehq.ai/blog/amazon-ergo-coding-benchmarks) = DeepSWE 74.2% vs 71.3%，sudo L7 9.7% 排名26/27
- Opus 5.6 projects/skills 告警: fetch_url(https://www.reddit.com/r/claude/comments/1ytw0ew/warning_if_you_have_been_using_opus_56_check_your/) = HN热度▲448💬219，原帖细节未完全核验
- LLM 医疗安全放弃(患者抗拒): fetch_url(https://www.science.org/doi/10.1126/science.ael6556) = Science 论文条目，正文403未抓取
- OpenAI 代理失控叙事澄清: fetch_url(https://futurism.com/artificial-intelligence/story-openai-going-rogue-daughter-bologna) = Futurism 引述 New Scientist 编辑 Jacob Aron 澄清
- Namios 声明式包管理器: fetch_url(https://namios.dev/) = 项目定位/功能声明
- FTLC 编译器宣称: fetch_url(https://rysana.com/ftlc) = RocksDB -O3 构建对比数据（FTLC 1.98s/GCC 16m7s/Clang 15m57s）
- NbP 纳米互连: fetch_url(https://www.asminternational.org/thin-nbp-wires-outperform-copper-in-computer-chips/) = 5-6nm/1.5nm 样本方向性结果，缺量化电阻率
- Ask HN: AI时代小产品商业路径: fetch_url(https://news.ycombinator.com/item?id=51063812) = ▲27💬21，提问帖信号


- 审查核验（tech_scout, 2026-12-27）: ReadThemeDocsTool(drafts/current.md 全文) = 完整读毕，末尾“## 数据速览（由代码渲染，勿手”截断
- 审查核验: ReadThemeDocsTool(reference.md) = 已读
- 独立窗口核验: query_raw_items(source='hackernews', min_points=20, published_after='2026-12-26T00:00:00Z', published_before='2026-12-27T00:00:00Z', limit=50) = 50条；确认高热早期技术/工具信号存在 id:919703(Show HN HA touch screens)、id:919261(浏览器内STM32 IDE)、id:919212(BAIR space NN hardening)、id:919099(Bash-only agent)、id:919963(Stop reading code)
