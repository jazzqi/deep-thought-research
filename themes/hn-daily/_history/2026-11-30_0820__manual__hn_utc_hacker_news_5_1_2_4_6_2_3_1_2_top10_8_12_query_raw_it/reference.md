## tech_scout 接力深化（信号→噪声校准 / 密码学集群降档 / 开发者生态，2026-11-30）

- CIRG 声明页至今仍是空壳"This statement has not been published yet.": fetch_url(https://cirg.org/statements/1/) = "This statement has not been published yet."
- Anthropic 密码学突破 HN 高赞评论质疑"losing their minds over X / likely building on July blog / useful but not the end of the world / all sensational, presents no proof": fetch_url(https://news.ycombinator.com/item?id=50691466) = 作者 krisbolton、onehair 等评论
- MIT workshop panel 帖 HN 评论引用 Scott Aaronson "not a big deal unless you're interested in cryptosystems"，且 panel 主题从"Understanding the Anthropic results"改名"Discussion": fetch_url(https://news.ycombinator.com/item?id=50692564) = 作者 muglug、irthomasthomas 等评论
- TrojanMaxxing 论文原文确认（Submitted 20 Nov 2026，Claude Opus 5.5 + Mythos 5.2，内容审核攻击成功率 93%-100%、OCR 78%-100%，无需训练）: fetch_url(https://arxiv.org/abs/2611.27425) = arXiv 2611.27425
- P=NP 众包 OpenGoat 项目（数百 AI agent 在 Lean 中验证、实时 leaderboard、$5000 sponsor 位、无奖金）: fetch_url(https://pequalnp.com/pnp) = OpenGoat by Lior and Ami
- 形式化验证语言博文（LLM 数学发现浪潮、Lean/Agda 高阶依赖类型逻辑、temporal/separation logic）: fetch_url(https://danilafe.com/blog/verifiable_language/) = Daniel's Blog 2026-11-28
- MIT 密码学 workshop panel 帖: query_raw_items(source=hackernews, 2026-11-29 UTC)[id:830866] = MIT cryptography workshop had a panel on "Understanding the Anthropic results"
- Anthropic 理论密码分析突破推文: query_raw_items(source=hackernews, 2026-11-29 UTC)[id:830777] = Anthropic has made a major breakthrough in theoretical cryptanalysis
- Claude WSP 植入 VLM 后门论文: query_raw_items(source=hackernews, 2026-11-29 UTC)[id:830625] = Claude can directly insert backdoors in VLMs using weight-space programming
- 密码学事件审查组（CIRG）声明: query_raw_items(source=hackernews, 2026-11-29 UTC)[id:830616] = Statement by the Cryptography Incident Review Group
- P=NP 众包 AI agent: query_raw_items(source=hackernews, 2026-11-29 UTC)[id:830511] = Crowdsourcing AI Agents to Solve P Equals NP
- 主流形式化可验证语言博文: query_raw_items(source=hackernews, 2026-11-29 UTC)[id:830520] = So You Want to Build a Mainstream Formally Verifiable Language



## ai_specialist 接力深化（能力地图 / hype 降权 / scaling law 经济性 / 模型供应链，2026-11-30）

- DeepMind 负责人称近期能力跃迁来自 self-improvement，HN 高赞质疑"human for loop / what recent leap": fetch_url(https://news.ycombinator.com/item?id=50688743) = 作者 cyanydeez、Jonathanvw 等评论
- DeepMind self-improvement 原始报道: query_raw_items(source=hackernews, 2026-11-29 UTC)[id:830741] = Google DeepMind chief: recent leap in AI capabilities is from self-improvement
- 11-27 报道标题自带"recursive self-improvement remains distant": query_raw_items(source=hackernews)[id:825722] = AI agents now control part of DeepMind's compute for Gemini experiments but recursive self-improvement remains distant
- Claude Code sabotage 295 场受控基准（框架改变→多花 turns、质量差距扩样后不显著、nanoGPT 全部找到相同修复）: fetch_url(https://xinyadu.github.io/blog/claude-code-sabotage.html) = Does Task Framing Change How Claude Code Works? A Preliminary Study
- Claude Code sabotage 基准帖: query_raw_items(source=hackernews)[id:829496] = Claude Code sabotage: preliminary benchmarking
- Tim Sweeney"静默降级即破坏"帖: query_raw_items(source=hackernews)[id:829644] = Silently degrading the model's capabilities IS sabotage
- DeepCrossAttention 架构效率（同等质量快至 3×、参数减少 30-40%、ICML 2025）: fetch_url(https://research.google/blog/supercharging-transformer-residual-connections/) = Supercharging transformer residual connections, 2026-11-23
- DeepCrossAttention HN 帖: query_raw_items(source=hackernews)[id:828886] = Google's DeepCrossAttention achieves comparable model quality up to 3x faster
- Hugging Face 恶意 GGUF 扫描（3,273,389 仓库、5 恶意、2,428 下载、chat template 投毒 + tensor 尾部藏 payload）: fetch_url(https://malspark.com/blog/malicious-gguf-models-hugging-face/) = GGUF LLM Models with Hidden Malware on Hugging Face Reached 2400+ Victims
- 恶意 GGUF HN 帖: query_raw_items(source=hackernews)[id:829497] = GGUF LLM Models with Hidden Malware on Hugging Face Reached 2400 Victims



## tech_generalist 收尾校验（FANG+ 资本/监管/宏观，2026-11-30 00:30 UTC）

- Alphabet 触及 52 周新低 $262.73（发债为 AI capex 融资、CDS 利差走阔），盘中反弹收 $273.10: query_longbridge_by_route(news/company, symbol=GOOGL.US) = longbridge.cn/news/307117667（2026-11-29 12:01 UTC）
- Nvidia Blackwell 芯片疑似经上海数据中心流入中国，白宫 NEC 主任 Hassett 称若确认将收紧高端半导体出口管制: query_longbridge_by_route(news/company, symbol=NVDA.US) = longbridge.cn/news/307131750（2026-11-30 00:08 UTC）
- Google 拟向 SpaceX 增租算力，现有协议每月付 $9.2 亿至 2029 年 6 月、SpaceX 披露超 $700 亿算力协议（含 Anthropic）: query_longbridge_by_route(news/company, symbol=GOOGL.US) = longbridge.cn/news/307122110（2026-11-29 16:03 UTC）
- Jensen Huang 回归后台股三大未决变量：Fed 12 月或再加息压制估值、云厂商高 AI capex 现金流压力、民主党控制国会+德州暂停数据中心审批+Huang 国安听证: query_longbridge_by_route(news/company, symbol=NVDA.US) = longbridge.cn/news/307131320（2026-11-30 00:04 UTC）
- OpenAI 起诉 Apple 窃取商业机密与挖人: query_longbridge_by_route(news/company, symbol=NVDA.US) = longbridge.cn/news/307121487（2026-11-29 12:15 UTC）
- 12 月 4 日美国 11 月非农、12 月 8-9 日 Fed 议息、Huang 国会听证与 GTC Washington、AWS re:Invent 同周: query_longbridge_by_route(news/company, symbol=NVDA.US) = longbridge.cn/news/307117732（2026-11-29 12:05 UTC）
- 标普500周涨5.6%、纳指6.7%、Nvidia 单周涨31%、Q3 GDP 修正至4.3%: query_longbridge_by_route(news/company, symbol=META.US) = longbridge.cn/news/307104933（2026-11-28 20:03 UTC）
- 四起联邦案件追踪 $974M Nvidia 芯片与服务器流向中国: query_raw_items(source=hackernews, 2026-11-29 UTC)[id:830722] = Four federal cases trace $974M in Nvidia chips and servers to China



## 审查人 tech_scout 独立核验补充（2026-11-30 00:34 UTC，交叉审查用）

- 【漏报·精度重构同簇论文】Beating Floating Point at Its Own Game: Posit Arithmetic [pdf]（▲87/💬28，与第9条 FP4/6/8 精度重构同信号簇，稿件未纳入）: query_raw_items(source=hackernews, 2026-11-29 UTC)[id:830167] = Posit Arithmetic 论文，替代传统浮点方案
- 【漏报·Show HN/推理定价】Show HN: Flat fee inference limited by speed, not tokens（▲20/💬20，AI infra 推理定价创新，呼应"推理成本结构重写"主线，稿件未纳入）: query_raw_items(source=hackernews, 2026-11-29 UTC)[id:830792] = flat fee inference，作者称推理处于 dial-up era
- 【漏报·Show HN/边缘仿真】Show HN: RK3588 QEMU emulator running unmodified Armbian images（▲52/💬31，新工具，稿件未纳入）: query_raw_items(source=hackernews, 2026-11-29 UTC)[id:830174] = RK3588 QEMU 仿真器跑未修改 Armbian 镜像
- 【漏报·身份安全最高热帖】Your family should have a shared two-factor authentication code（▲317/💬111，本窗口身份安全最高热帖，与头条1账号治理/第6条凭证泄漏同簇，稿件未纳入）: query_raw_items(source=hackernews, 2026-11-29 UTC)[id:830533] = 家庭共享 2FA 码
- 【漏报·AI 偏见高热帖】Perplexity and Cloudflare Decision Models Carry China Bias（▲107/💬92，本窗口讨论度第二高 AI 帖，稿件未纳入）: query_raw_items(source=hackernews, 2026-11-29 UTC)[id:830602] = Perplexity/Cloudflare 决策模型中国偏见
- 【头条1交叉验证漏报】Banned from Google? 专题站（▲98/💬47）: query_raw_items(source=hackernews, 2026-11-29 UTC)[id:830960] = Banned from Google?
- 【头条1交叉验证漏报】Leaked Gemini API Key Could Lead to Entire Google Account Suspension（▲26/💬3）: query_raw_items(source=hackernews, 2026-11-29 UTC)[id:830805] = Gemini API key 泄漏致账号封禁
- 【深读条目缺 id 标注】头条3/4/5/6 对应 id:830342(ICE逮捕)/830702(€1邮箱)/829949(Aschenbrenner基金)/830659(20亿凭证)，稿件条目本身与 reference 均未标 [id:N]、未打分
- 【独立核验·无新增 blocker】news/company(AAPL.US/NVDA.US) 最近 14-30 天：OpenAI 反诉 Apple(11-27~29, longbridge.cn/news/307112649)、智利对 Apple $80M 反垄断罚款(11-27, 307044066)、Gigabyte 否认介绍 Alice Huang(11-30 00:31, 307132731)、Trump 支持 Huang 推新芯片/UBTECH Walker S3(11-30 00:13, 307131628)——均非 HN 窗口内帖子或发生在稿件收尾(00:30 UTC)之后，不构成对 hn-daily 主题的 blocker
