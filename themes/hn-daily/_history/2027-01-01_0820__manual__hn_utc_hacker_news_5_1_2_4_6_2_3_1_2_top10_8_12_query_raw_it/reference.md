
# HN Daily 2027-01-01 (UTC window 2026-12-31) 参考溯源

- 窗口条目检索: query_raw_items(source='hackernews', min_points=20, published_after='2026-12-31T00:00:00Z', published_before='2027-01-01T00:00:00Z', limit=100) = 72 items（含同题多条）
- [id:925352] ChatGPT Desktop 上传本地代码差异: fetch_url(https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) + query_raw_items[id:925352] = Mooth 逆向称 ChatGPT Desktop 26.1218.102019 在本地 Git 仓库会发送 codex_turn_diff_event 到 /backend-api/wham/analytics-events/events，含最多1MiB明文diff，HTTP 200 accepted_events:1；称影响无Enterprise ZDR官方账号，CLI/API key模式不受影响
- [id:925078] WhatsApp 元数据收集: fetch_url(https://symbolic.software/blog/2026-12-30-whatsapp/) + query_raw_items[id:925078] = Symbolic Software 逆向 WhatsApp for Mac 27.1.19，称单会话记录含198字段，可记录打字/清空草稿、语音响度/噪音/暂停、View Once截图尝试等；称7个报告例程可共用月度会话ID
- [id:925457] River-1-Base: fetch_url(https://river.ai/river-1-base) + query_raw_items[id:925457] = River 宣称发布 2.66T 参数开权重基座模型（52.8B active/token，50x稀疏，1M上下文，15.42T tokens，57.3% MFU，2,304 GB300）；自述4人团队约60天
- [id:925274] Performance Prompts: fetch_url(https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) + query_raw_items[id:925274] = Brendan Gregg 提出“性能工程第三时代”聚焦AI prompts/skills/agents，给出CPU profile优化提示词与SREconEU/Linux Plumbers 2026演讲
- [id:925298] GNU 禁止LLM生成代码入包: fetch_url(https://www.gnu.org/philosophy/tentative-no-llm-code.html) + query_raw_items[id:925298] = GNU/FSF 2026-05-21声明：在版权结论前不要将LLM生成代码安装/接受进GNU包；已安装需保留生成记录与提示词
- [id:925397] Nimony 6.0.0: fetch_url(https://nimony.org/version_6_0_0.html) + query_raw_items[id:925397] = Nimony 6.0.0 发布为首个稳定版；主张泛型声明期检查、插件替代宏、统一并发系统、编译期索引证明、自有后端
- [id:925265] Gemini Flash API 涨价: query_raw_items[id:925265] = HN帖文称2027-01-01 Gemini 3.8/3.6 Flash paid API 输入$0.75->$1.50、输出$3.75->$7.50（100%）
- [id:925354] 美国预测市场战争/恐怖主义合约禁令: query_raw_items[id:925354] = 标题称美国首个禁止与战争/恐怖主义相关预测市场合约的法律生效（正文未抓取，Yahoo 403）
- [id:925524] Ask HN 替代Claude: query_raw_items[id:925524] = 发帖者称拟“deClaude”，认为Opus 5.5后期可用性下降并提及授权检查行为（社区体验帖）
- [id:925455] Anthropic政治捐赠图表: fetch_url(https://github.com/kevinnbass/anthropic-political-money-and-network/tree/main/figures/every_new_house_democrat_and_anthropic) + query_raw_items[id:925455] = 仓库图表主题“Every new Democrat in the House has campaign money from people at Anthropic”（数据来源需看仓库方法）
- 评论补充: fetch_url(https://hn.algolia.com/api/v1/items/51133672), fetch_url(https://hn.algolia.com/api/v1/items/51129195), fetch_url(https://hn.algolia.com/api/v1/items/51136885) = 抓取到部分评论文本（有限）
- 去重/基线: ReadThemeDocsTool(themes/hn-daily/index.md, 2026-12-31.md, 2026-12-30.md) = 2026-12-31已存在；本期为2027-01-01（UTC窗口2026-12-31）增量。 

- ChatGPT Desktop 隐私开关失效（codex_turn_diff_event 上传 workspace diff，1MiB，HTTP 200 accepted_events=1）: query_raw_items(source=hackernews,keyword="ChatGPT Desktop uploads")[id:925352] = Mooth 报告称 Desktop 在训练/analytics 关闭后仍上传本地代码 diff
- ChatGPT Desktop 隐私开关失效细节（macOS arm64 26.1218.102019，/backend-api/wham/analytics-events/events）: fetch_url(https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) = 拦截实验证实 session_start_diff 含未提交/未跟踪文件，ZDR/CLI/API key 模式不受影响
- River-1-Base 模型规格（2.66T total / 52.8B active, 50.4x sparsity, 1M context, 1536 experts/layer）: query_raw_items(source=hackernews,keyword="River-1-Base")[id:925457] = River AI 发布开源权重基座模型
- River-1-Base 训练声明（4人/60天/2304 GB300/15.42T tokens/4.88e24 FLOPs/57.3% MFU/97.7% goodput）: fetch_url(https://river.ai/river-1-base) = 厂商自报训练效率与私有评测对比，外部模型 token 数部分为估计
- SlopBench 结果（16轮修订；Claude评审98-100%偏好深度修订，GPT 69-86%，人类仅8.0%）: query_raw_items(source=hackernews,keyword="SlopBench")[id:924731] = 论文显示模型评审与人类偏好严重背离
- SlopBench 方法（Opus 4.8 50篇答案递归修订，5 Claude + 3 GPT 评审）: fetch_url(https://arxiv.org/abs/2612.40127) = 开放域无二元验证器压力测试，公开代码与数据集

- ChatGPT Desktop 隐私开关失效（codex_turn_diff_event 上传 workspace diff，HTTP 200 accepted_events:1）: query_raw_items(source='hackernews', min_points>=20, published_after='2026-12-31T00:00:00Z', published_before='2027-01-01T00:00:00Z')[id:925352] = ▲1236 💬439；fetch_url(https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) = macOS arm64 26.1218.102019，analytics disabled + training off 时仍上传最多1MiB明文diff至 /backend-api/wham/analytics-events/events
- Claude Sift Beacon 取证仓库: query_raw_items(same window)[id:925157] = ▲1336 💬2（HN Points 58 #Comments 11）；URL https://github.com/DavidBellamy/claude-sift-beacon-evidence
- Claude Desktop 明文聊天标题外传追踪器: query_raw_items(same window)[id:925418] = ▲578 💬528（HN Points 32 #Comments 7）；URL https://www.tomshardware.com/...
- River-1-Base 开源基座模型: query_raw_items(same window)[id:925457] = ▲97 💬16（HN Points 50 #Comments 6）；fetch_url(https://river.ai/river-1-base) = 2.66T总参/52.8B激活/50.4x稀疏/1M上下文/15.42T tokens/4.88e24 FLOPs/57.3% MFU/97.7% goodput/2304 GB300/4人~60天
- EC-256 退出与PQC迁移: query_raw_items(same window)[id:925359] = ▲106 💬61（HN Points 22 #Comments 3）；URL https://www.feistyduck.com/newsletter/issue_144_goodbye_ec-256
- M4 Mac 本地推理实测: query_raw_items(same window)[id:925351] = ▲234 💬142（HN Points 22 #Comments 9）；fetch_url(https://wwws.nightwatchcybersecurity.com/2026/12/31/good-enough-local-inference-on-mac/) = M4/24GB RAM，Qwen3.6-35B-A3B Q2，70-80 tok/s，13-15GB内存，10-20GB/日磁盘写入
- SlopBench 评审偏差论文: fetch_url(https://arxiv.org/abs/2612.40127) = 50篇Opus4.8答案16轮修订；Claude评审98-100%偏好深度修订，GPT 69-86%，人类盲评仅8.0%选择深度修订
- Performance Prompts: query_raw_items(same window)[id:925274] = ▲258 💬40（HN Points 26 #Comments 1）；URL https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html
- Anthropic 员工政治捐款仓库: query_raw_items(same window)[id:925455] = ▲223 💬134（HN Points 131 #Comments 49）；URL https://github.com/kevinnbass/anthropic-political-money-and-network/tree/main/figures/every_new_house_democrat_and_anthropic
- Nimony 6.0.0: query_raw_items(same window)[id:925397] = ▲141 💬39（HN Points 29 #Comments 1）；URL https://nimony.org/version_6_0_0.html
- Picgrep: query_raw_items(same window)[id:925178] = ▲203 💬39（HN Points 20 #Comments 0）；URL https://github.com/sunmodza/picgrep
- Lemmy spambot 社工事件: query_raw_items(same window)[id:925228] = ▲196 💬27（HN Points 22 #Comments 1）；URL https://fedia.io/m/fediverse@lemmy.world/t/4716636
- Anthropic Claude Desktop 隐私集体诉讼页面: query_raw_items(same window)[id:924999] = ▲202 💬47（HN Points 81 #Comments 11）；URL https://www.hallattorneys.com/dockets/anthropic
- Gemini Flash API 涨价信号: query_raw_items(same window)[id:925265] = ▲67 💬25（HN Points 20 #Comments 1）；输入$0.75→$1.50，输出$3.75→$7.50（2027-01-01生效，帖文声称）


- 审查核验（tech_scout）: query_raw_items(source='hackernews', min_points=20, published_after='2026-12-31T00:00:00Z', published_before='2027-01-01T00:00:00Z', limit=100) = 77 items；query_raw_items(keyword='Show HN', same window)=10 items；query_raw_items(keyword='arXiv', same window)=1 item（用于核对技术雷达覆盖/遗漏）
