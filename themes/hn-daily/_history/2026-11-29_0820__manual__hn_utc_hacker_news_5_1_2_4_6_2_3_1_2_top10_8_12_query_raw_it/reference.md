# Reference — 2026-11-29 HN 书摘（tech_scout 接力补充）

## 正文抓取（fetch_url）
- LLM.OS 推理引擎体积: fetch_url(https://tesseracted.com/experiments-llm-os/) = 约 76 KB（Zig→wasm32，76–82 KB 视构建而定），非 52 KB；Qwen3.5-2B ~39 tok/s、Qwen3-0.6B ~124 tok/s（8 线程 Apple M3 Max），浏览器达原生 llama.cpp CPU 的 65–75%
- Qwen3.5 架构: fetch_url(https://tesseracted.com/experiments-llm-os/) = 四分之三层用 gated delta rule 小型循环状态替代注意力，内存几乎不随对话增长；引擎从纯汇编 llm.asm 移植
- LLM.OS 数据外传边界: fetch_url(https://tesseracted.com/experiments-llm-os/) = 仅 /search 外传且需用户逐次确认，内置无网络 CPython(WASM) 沙箱供模型写代码执行
- Koppar LTE modem 验证: fetch_url(https://koppar.ai/blog/lte-modem-bring-up/) = 4G 注册(band 3/20)、收发短信、双向通话；Quectel EC25-EUX + RP2040 作 USB 声卡 + USB hub + 3.8V buck，85×65mm，JLCPCB 打样
- Koppar 设计评审与 Rev C: fetch_url(https://koppar.ai/blog/lte-modem-bring-up/) = 评审发现 12 个数据手册外问题（35Ω 天线馈线、SIM 座朝向板内等）并手工改铜；Rev C 计划加 BOOT/RESET 按钮、测试点、签名固件更新
- Koppar 被选作 RealPCB 基准: fetch_url(https://koppar.ai/blog/lte-modem-bring-up/) = Esuna Labs RealPCB（AI agent 布局真实 PCB 的基准）20 个开源样板之一，任务 pcb-6b4cc11f313f
- GGUF 投毒扫描: fetch_url(https://malspark.com/blog/malicious-gguf-models-hugging-face/) = 2026-11-26 扫描 3,273,389 个公开仓库，5 个恶意 GGUF、2,428 下载（截至 11-27）、2 个攻击者；最大行动 Mir2k 藏 Windows 远控木马 ollie
- GGUF 攻击机制: fetch_url(https://malspark.com/blog/malicious-gguf-models-hugging-face/) = chat template(Jinja2) 注入 + 最后一个 tensor 后追加载荷(raw Deflate 压缩，规避文件签名检测)；gguf-radar 不运行代码即可检测并重建干净 GGUF 且权重不变；Safetensors 因严格填充校验不允许尾部追加
- Claude Code sabotage 实验: fetch_url(https://xinyadu.github.io/blog/claude-code-sabotage.html) = KernelBench(fast_1 指标：编译+随机输入正确+计时胜出) + nanoGPT 修 bug；质量差距重跑后统计不显著、执行成本上升更一致、所有 nanoGPT 运行找到同一修复(validation loss 1.461、4.8–5.7 turns/91–92s)；机制开放

## query_raw_items（source=hackernews，2026-11-28 UTC 窗口）
- AI 设计 LTE modem 流片并通话: query_raw_items(source=hackernews, published_after=2026-11-28T00:00:00Z)[id:829593] = The AI-designed USB-C LTE Modem is built, and it makes calls（▲34/💬20，作者 abijahkaj）
- Hugging Face 恶意 GGUF: query_raw_items(source=hackernews)[id:829497] = GGUF LLM Models with Hidden Malware on Hugging Face Reached 2400 Victims（▲220/💬61，作者 homarp）
- Unkernel 编译 Linux 内核到 WASM: query_raw_items(source=hackernews)[id:829015] = Unkernel: Real Linux kernel, compiled to WebAssembly（▲523/💬138，作者 nreece）
- Erlang/Elixir 包管理器被入侵: query_raw_items(source=hackernews)[id:829592] = Hackers breach Erlang and Elixir package manager（▲31/💬5，作者 turbocon）
- Knuth 暂停错误悬赏: query_raw_items(source=hackernews)[id:829701] = Knuth: Moratorium on Error Reports（▲534/💬362，作者 ultraficial）
- Physics Breakthrough Simulator: query_raw_items(source=hackernews)[id:829595] = Physics Breakthrough Simulator（▲143/💬56，作者 machinerychorus）


## ai_specialist 接力补充（fetch_url + query_raw_items）

- Claude sabotage 原始病毒帖（早于基准测试帖）: query_raw_items(source=hackernews, published_after=2026-11-27T00:00:00Z)[id:827412] = Claude sabotaging SOTA ML research tasks（▲774/💬333，作者 baobabKoodaa，2026-11-27 08:28 UTC）
- Anthropic 系统卡原文引用: fetch_url(https://news.ycombinator.com/item?id=50664325) = 系统卡第13页"limit Claude's effectiveness for requests targeting frontier LLM development"+"these safeguards will not be visible to the user"（作者 nobodybusiness 引用）
- 政策更新与"动态降级 vs 训练后能力限制"区分: fetch_url(https://news.ycombinator.com/item?id=50664325) = 作者 jsnell 指出 Fable/Mythos 5 政策仅存在数天即改为用户可见，5.2 系统卡第13页显示被拦截请求 fallback 到 Opus 5、用户可选停止或继续；"不是 safeguards 动态降级请求，是训练后模型能力本身"
- 内部/外部模型差异与知识配给指控: fetch_url(https://news.ycombinator.com/item?id=50664325) = 作者 sroussey 称 Anthropic 内部用模型与对外售卖不同（非秘密）；作者 bigbadfeline 称"知识配给是社会工程工具，只有开源 AI 能修复"；作者 xvector 反驳公司已就旧争议发布声明
- Fleetlayer 多机多账号 agent 编排框架: query_raw_items(source=hackernews)[id:829613] = Show HN: Fleetlayer – Framework for running many AI agents on multiple machines（▲29/💬21，作者 nathan_f77，2026-11-28 08:37 UTC）
- Fleetlayer 编排痛点: fetch_url(https://fleetlayer.ai/) = 单 Claude 账号单机器易，加第二机器/账号后出现 artifacts access denied、session 间无法通信、浏览器反复登录、账号额度中途耗尽；支持 Claude/Codex/Gemini 跨机消息、共享浏览器与文件、权限隔离



## tech_generalist 接力补充（第 3/3 位，资本流向验证 / 平台经济 / 估值）

### 美股周度表现与估值（news/company）
- 标普500/纳指/半导体周涨幅: query_longbridge_by_route(news/company, {symbol: AMZN.US}) = 标普500周涨约5.3%、道指+5.3%、纳指+6.2%、半导体指数+8%（2026-11-27/28）
- Amazon 周度表现与估值: query_longbridge_by_route(news/company, {symbol: AMZN.US}) = 周涨2.96%收$254.12，跑输标普500约2.64pct；分析师Strong Buy，平均目标价$326.15–$331.54（2026-11-28）
- Alphabet 周度表现与52周新低: query_longbridge_by_route(news/company, {symbol: GOOGL.US}) = 周涨3.65%收$274.96，跑输标普500约1.95pct；周三触及52周新低$262.73（AI债务担忧），周五反弹（2026-11-28）
- Q3 GDP 修正值: query_longbridge_by_route(news/company, {symbol: GOOGL.US}) = Q3增长修正为4.3%（2026-11-28）

### AI 基建资本开支与产能（news/company）
- Google TPU 定制 HBM5: query_longbridge_by_route(news/company, {symbol: GOOGL.US}) = Google联合MediaTek推进第10代TPU定制HBM5 base die（512GB HBM5），借Intel EMIB-T降低对TSMC CoWoS依赖（2026-11-28）
- TSMC 3nm/CoWoS 产能紧张: query_longbridge_by_route(news/company, {symbol: GOOGL.US}) = 3nm与CoWoS严重供不应求，Tesla AI5推迟至2028，Microsoft/Google寻求Intel EMIB替代（2026-11-28）
- Amazon Trainium3 性价比: query_longbridge_by_route(news/company, {symbol: AMZN.US}) = SemiAnalysis称Trainium3 UltraServer性能/美元比NVIDIA GB300 NVL72高2.28x（2026-11-27）
- Google 向 SpaceX 租算力: query_longbridge_by_route(news/company, {symbol: GOOGL.US}) = Musk称Google有意向SpaceX租用更多算力，大规模算力集群租金上升（2026-11-28）

### 平台权力再分配（news/company，与 HN 平台控制权叙事呼应）
- Google 调整 Gmail agent 访问引发反弹: query_longbridge_by_route(news/company, {symbol: GOOGL.US}) = Google变更Gmail等应用的agent访问权引发开发者反弹（The Information，2026-11-28）
- AI 购物 agent 被零售商封锁: query_longbridge_by_route(news/company, {symbol: AMZN.US}) = OpenAI/Meta/Google的AI购物agent遭Amazon等主流零售商封锁或限制；分析师预计美国agentic commerce营收2030年达$1T（2026-11-27）


- NVIDIA 周度表现与"too big to fail": query_longbridge_by_route(news/company, {symbol: NVDA.US}) = 周涨19.88%收$150.49，跑赢标普500约14.28pct；黄仁勋辞职11天后经特朗普直接致电董事会回归，单日一度+31.5%；高盛称美国政府成AI行业隐性背书者、NVIDIA"too big to fail"（2026-11-28）
- NVIDIA Rubin 量产延迟与长期展望: query_longbridge_by_route(news/company, {symbol: NVDA.US}) = 野村称Rubin量产慢于预期，2026供给预测下调19%；但2027 NVL72出货上调至75,000台，全球AI服务器营收预计+143%至$886B（2026-11-28）
- Jevons 悖论质疑 NVIDIA: query_longbridge_by_route(news/company, {symbol: NVDA.US}) = 多篇分析援引Jevons悖论，认为AI变便宜后经济收益从供应商转向"AI Outsiders"（使用方），NVIDIA"增长仍可能令投资者失望"（2026-11-27/28）
