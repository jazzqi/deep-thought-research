# Reference (2026-12-08 HN 书摘)

## 数据来源
- query_raw_items(source='hackernews', min_points=20, published_after='2026-12-07T00:00:00Z', published_before='2026-12-08T00:00:00Z', limit=100) = 65 items returned (UTC 前一日窗口)
- query_raw_items(id:855084)[id:855084] = Anonymous Lean proof of resolution of singularities (▲485 💬151, 2026-12-07 01:58:58Z)
- query_raw_items(id:858219)[id:858219] = They are vibecoding in the field (▲406 💬249, 2026-12-07 17:00:54Z)
- query_raw_items(id:857202)[id:857202] = No Internet, No Problem: LoRA for an Off-Grid Alpine Hut (▲422 💬147, 2026-12-07 10:46:20Z)
- query_raw_items(id:858193)[id:858193] = GitHub needs collective moderation primitives (▲172 💬88, 2026-12-07 16:54:26Z)
- query_raw_items(id:855988)[id:855988] = Hisense smart TVs fingerprint what you watch every 2.7 seconds (▲62 💬36, 2026-12-07 05:07:28Z)
- query_raw_items(id:857679)[id:857679] = I Found an RCE on www.google.com (▲117 💬40, 2026-12-07 12:47:01Z)
- query_raw_items(id:857142)[id:857142] = Maxwell made DeepSeek-v4.1-Flash on B200s faster than comparable GB300s (▲103 💬34, 2026-12-07 08:28:33Z)
- query_raw_items(id:857263)[id:857263] = Android 17 running in a browser tab on Linux compiled to WebAssembly (▲269 💬52, 2026-12-07 09:06:27Z)
- query_raw_items(id:858382)[id:858382] = Cohere Transcribe 2: Open-Weight Speech Recognition (▲74 💬25, 2026-12-07 19:49:54Z)
- query_raw_items(id:858380)[id:858380] = Thank You HN: Six Years of Mathematics (▲241 💬37, 2026-12-07 18:46:09Z)
- query_raw_items(id:855340)[id:855340] = Pelican Ride – a 3D ASCII pelican on a bicycle (▲686 💬151, 2026-12-07 03:41:28Z)
- query_raw_items(id:857843)[id:857843] = Materia-UI: A Final Fantasy VII UI component library (▲667 💬135, 2026-12-07 14:32:15Z)
- query_raw_items(id:857798)[id:857798] = Ask HN: Were you notified by DoorDash about its 274M-account data breach? (▲484 💬144, 2026-12-07 14:06:55Z)
- query_raw_items(id:857203)[id:857203] = RCE Exploit in TeamViewer (▲473 💬125, 2026-12-07 11:35:17Z)
- query_raw_items(id:857201)[id:857201] = So all software is free as in money now? (▲360 💬294, 2026-12-07 08:43:46Z)
- query_raw_items(id:855453)[id:855453] = FreeCAD 26.3 released (▲317 💬214, 2026-12-07 03:31:52Z)
- query_raw_items(id:857678)[id:857678] = Tesla and SpaceX end talks over blockbuster merger (▲280 💬440, 2026-12-07 12:12:10Z)

## 正文抓取
- fetch_url(https://www.math.ias.edu/~bhatt/resolutions/index.html) = 成功，获取 Bhatt/Kollár 页面正文（4.5M 行 Lean 代码、8 个 tar.gz、5 个 LLM 生成 PDF 说明）
- fetch_url(https://fig.blue/posts/they-are-vibecoding-in-the-field/) = 成功，作者 Nathan Fig 现场观察 Reef Futures 会议
- fetch_url(https://www.jakobmaier.at/posts/off-grid-lora-in-the-alps/) = 成功，LoRa 离网山屋传感器方案与实测
- fetch_url(https://blog.yossarian.net/2026/12/07/github-needs-collective-moderation-primitives) = 成功，William Woodruff 关于 GitHub 集体审核原语的论述
- fetch_url(https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/) = 部分抓取（页面动态内容多，正文有限）
- fetch_url(https://www.tomshardware.com/...hisense-smart-tvs-fingerprint...) = 部分抓取（页面含大量样式/联盟链接噪声，正文未完整提取）
- fetch_url(https://wasmdroid.dev/) = 失败（JS 渲染页，仅返回加载提示）
- fetch_url(https://cohere.com/blog/transcribe-2) = 成功，产品发布要点
- fetch_url(https://www.doubleai.com/research/gb300-speed-on-b200-hardware) = 成功，Maxwell/AgentX 基准测试说明
- fetch_url(https://simonkoeck.com/writeups/google-formbox-django-template-rce) = 成功，Formbox Django SSTI → RCE 漏洞链路
- fetch_url(https://hn.algolia.com/api/v1/items/50790089) = 成功，Lean 证明帖评论
- fetch_url(https://hn.algolia.com/api/v1/items/50797510) = 成功，vibecoding 帖评论
- fetch_url(https://hn.algolia.com/api/v1/items/50793627) = 成功，LoRa 帖评论

## 备注
- 窗口：2026-12-07T00:00:00Z ~ 2026-12-08T00:00:00Z（UTC 前一日）
- 去重：按 URL/标题与当日候选内去重；index.md 往期仅有日期列表，未发现同标题跨天冲突（本期为 2026-12-08 刷新）。
- 未能完整抓取正文：wasmdroid.dev（JS-only）、TeamViewer 公告页（动态渲染）、Hisense/Tom's Hardware（正文提取受噪声干扰，摘要基于 raw_items 元数据+标题信息，已标注不确定处）。

# Reference (tech_scout relay)

- Lean resolution of singularities (anonymous, IAS page): fetch_url(https://www.math.ias.edu/~bhatt/resolutions/index.html) = 4.5M-line Lean code posted 2026-12-06, compiled over days; PDFs generated; Bhargav Bhatt & János Kollár shared.
- Lean HN discussion: fetch_url(https://news.ycombinator.com/item?id=50790089) = 486 pts / 340 comments snapshot; discussion notes LLM-scale proof size.
- Maxwell/DeepSeek-V4.1-Flash on B200: fetch_url(https://www.doubleai.com/research/gb300-speed-on-b200-hardware) = Maxwell-optimized serving beats comparable GB300 setups; 3x vLLM peak throughput; 2x per-user speedup at 100+ concurrent sessions (AgentX).
- Maxwell HN discussion: fetch_url(https://news.ycombinator.com/item?id=50792703) = 103 pts / 34 comments; asks stack vs model optimization.
- Cohere Transcribe 2: fetch_url(https://cohere.com/blog/transcribe-2) = open-weight ASR, lowest WER on Open ASR Leaderboard; Nano 450M; Apache 2.0; timestamps/lang detect.
- Cohere Transcribe 2 HN: fetch_url(https://news.ycombinator.com/item?id=50799662) = 74 pts / 25 comments; users report strong real-world accuracy.
- GitHub moderation primitives: fetch_url(https://blog.yossarian.net/2026/12/07/github-needs-collective-moderation-primitives) = proposes shared blocklists/collective moderation for LLM spam PRs.
- GitHub moderation HN: fetch_url(https://news.ycombinator.com/item?id=50797440) = 172 pts / 88 comments; rate-limit/bot discussion.
- P-256 obituary: fetch_url(https://www.int08h.com/post/p-256-obituary/) = satirical/argumentative obituary framing P-256 security-margin concerns; mentions SafeCurves, RFC6979, CNSA context.
- P-256 HN: fetch_url(https://news.ycombinator.com/item?id=50794739) = 107 pts / 22 comments; SafeCurves validity debate.
- Vibecoding in the field: fetch_url(https://fig.blue/posts/they-are-vibecoding-in-the-field/) = reef conservationists using AI agents to build field tools; API/system-of-record implications.
- Vibecoding HN: fetch_url(https://news.ycombinator.com/item?id=50797510) = 406 pts / 249 comments; shadow IT/internal tools discussion.
- LoRa off-grid alpine hut: fetch_url(https://www.jakobmaier.at/posts/off-grid-lora-in-the-alps/) = EBYTE E32 868MHz + ESP32-C3, ~3km LOS, MQTT/dashboard plan.
- MFlashKV: fetch_url(https://github.com/MiniMax-AI/MFlashKV) = accelerator kernels read/write 4KiB NVMe blocks; CUDA/Ascend targets; KV offload design.
- wasmdroid: fetch_url(https://wasmdroid.dev/) = minimal JS shell page; HN title claims Android 17 in browser tab via WebAssembly (unkernel).
- Bento: fetch_url(https://takeitapart.app/) = local/open-source app to explain codebases and runnable lessons; uses existing AI plans.
- TeamViewer bulletin: fetch_url(https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/) = page shell fetched; details not fully extracted.
- HN window: query_raw_items(source='hackernews', limit=80) + query_raw_items(source='hackernews', min_points=20, published_after=2026-12-07T00:00:00Z, published_before=2026-12-08T00:00:00Z) = 2026-12-07 UTC window snapshot.


## kevin_kelly relay (2026-12-08)
- HN窗口元数据: query_raw_items(source='hackernews', min_points=20, published_after='2026-12-07T00:00:00Z', published_before='2026-12-08T00:00:00Z') = 65 items returned (used for trend clustering; no new fetch)
- Lean proof signal: query_raw_items(...)[id:855084] = Anonymous Lean proof of resolution of singularities (▲485 💬151, 2026-12-07 01:58:58Z)
- Vibecoding field signal: query_raw_items(...)[id:858219] = They are vibecoding in the field (▲406 💬249, 2026-12-07 17:00:54Z)
- LoRa off-grid signal: query_raw_items(...)[id:857202] = No Internet, No Problem: LoRA for an Off-Grid Alpine Hut (▲422 💬147, 2026-12-07 10:46:20Z)
- GitHub moderation signal: query_raw_items(...)[id:858193] = GitHub needs collective moderation primitives (▲172 💬88, 2026-12-07 16:54:26Z)
- Maxwell serving signal: query_raw_items(...)[id:857142] = Maxwell made DeepSeek-v4.1-Flash on B200s faster than comparable GB300s (▲103 💬34, 2026-12-07 08:28:33Z)
- Cohere ASR signal: query_raw_items(...)[id:858382] = Cohere Transcribe 2: Open-Weight Speech Recognition (▲74 💬25, 2026-12-07 19:49:54Z)
- AI skill relevance signal: query_raw_items(...)[id:858417] = Ask HN: Is AI "Skill" Irrelevant? (▲48 💬44, 2026-12-07 20:00:00Z window metadata)
- CNAS sovereign agents (discussion log): query_raw_items(source='hackernews', min_points>=20, 2026-12-07T00:00:00Z~2026-12-08T00:00:00Z)[id:855303] = Sovereign Agents: The Pathway to Irreversible Loss of Control (▲148 💬122)
- 正文依据：沿用本 session 已抓取页面（IAS/DoubleAI/Cohere/fig.blue/yossarian/jakobmaier/MFlashKV/wasmdroid/takeitapart/int08h/HN comments）；本轮未新增外部抓取。


- HN 2026-12-07 UTC 窗口 Top10/全量抓取: query_raw_items(source='hackernews', limit=80) = 66 items returned (2026-12-07T00:00:00Z~2026-12-08T00:00:00Z window)
- HN 2026-12-07 UTC 窗口 min_points>=20: query_raw_items(source='hackernews', min_points=20, published_after='2026-12-07T00:00:00Z', published_before='2026-12-08T00:00:00Z') = 50 items
- Lean 奇点消解匿名证明: query_raw_items(...)[id:855084] = ▲485 💬338; fetch_url(https://www.math.ias.edu/~bhatt/resolutions/index.html) = 4.5M行Lean代码/8个tar.gz/LLM生成PDF免责声明(2026-12-06发布)
- Maxwell/DeepSeek-V4.1-Flash B200优化: query_raw_items(...)[id:857142] = ▲103 💬34; fetch_url(https://www.doubleai.com/research/gb300-speed-on-b200-hardware) = AgentX峰值吞吐约vLLM 3x, 100+并发每用户约2x
- Cohere Transcribe 2: query_raw_items(...)[id:858382] = ▲74 💬25; fetch_url(https://cohere.com/blog/transcribe-2) = 开源权重ASR/450M Nano/Apache 2.0
- GitHub 集体治理原语: query_raw_items(...)[id:858193] = ▲172 💬88; fetch_url(https://blog.yossarian.net/2026/12/07/github-needs-collective-moderation-primitives) = LLM垃圾PR/共享封禁名单建议
- 田野 vibecoding: query_raw_items(...)[id:858219] = ▲406 💬249; fetch_url(https://fig.blue/posts/they-are-vibecoding-in-the-field/) = Reef Futures现场非工程用户用AI agent搭工具
- LoRa 离网山屋: query_raw_items(...)[id:857202] = ▲422 💬147; fetch_url(https://www.jakobmaier.at/posts/off-grid-lora-in-the-alps/) = 3km LoRa/ESP32-C3/5分钟ping稳定
- MFlashKV: query_raw_items(...)[id:858054] = ▲31 💬0; fetch_url(https://github.com/MiniMax-AI/MFlashKV) = NVMe 4KiB块I/O暴露给加速器内核
- Bento: query_raw_items(...)[id:858055] = ▲156 💬59; fetch_url(https://takeitapart.app/) = 本地macOS代码库拆解学习工具
- wasmdroid: query_raw_items(...)[id:857263] = ▲269 💬52; fetch_url(https://wasmdroid.dev/) = 页面仅JS加载壳，未获可核验技术细节
- P-256 讣告: query_raw_items(...)[id:858347] = ▲107 💬22; fetch_url(https://www.int08h.com/post/p-256-obituary/) = P-256生态广泛使用与迁移争议
- Ask HN AI Skill: query_raw_items(...)[id:858417] = ▲48 💬44; fetch_url(https://news.ycombinator.com/item?id=50796504) = 领域知识+模型能力决定产出
- TeamViewer RCE: query_raw_items(...)[id:857203] = ▲473 💬125; fetch_url(https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/) = 公告页JS壳; fetch_url(https://news.ycombinator.com/item?id=50793983) = HN评论称CVSS 10.0漏洞链/无已知利用/已发修复
- DoorDash 274M breach: query_raw_items(...)[id:857798] = ▲484 💬144; fetch_url(https://news.ycombinator.com/item?id=50795410) = HIBP通知但用户称未收到DoorDash直接通知
- HashiCorp 签名密钥: query_raw_items(...)[id:858166] = ▲54 💬4; fetch_url(https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk) = 2025-12-05两bot账号向12仓库推恶意分支/窃取CI密钥
- Linux TCP端口劫持: query_raw_items(...)[id:858494] = ▲137 💬11; fetch_url(https://www.openwall.com/lists/oss-security/2026/12/07/3) = CVE-2026-143532, 4.11~7.4-rc3, 非特权可劫持TCP端口
- 住宅代理回传基础设施: query_raw_items(...)[id:858119] = ▲148 💬103; fetch_url(https://arxiv.org/abs/2612.07426) = 17家RESIP逆向/3900后端IP/8个月
- Tesla/SpaceX终止并购谈判: query_raw_items(...)[id:857678] = ▲280 💬440; fetch_url(https://news.ycombinator.com/item?id=50794287) = HN讨论指治理/估值/中国业务等因素
- 软件免费叙事: query_raw_items(...)[id:857201] = ▲360 💬294; fetch_url(https://matduggan.com/so-all-software-is-free-as-in-money-now/) = 未抓取正文，仅元数据
- CNAS Sovereign Agents: query_raw_items(...)[id:855303] = ▲148 💬122; fetch_url(https://www.cnas.org/publications/reports/sovereign-agents) = 页面JS壳未抓取正文


- HN 2026-12-07 UTC 窗口核验（min_points>=20, 2026-12-07T00:00:00Z~2026-12-08T00:00:00Z）: query_raw_items(source='hackernews', min_points=20, published_after='2026-12-07T00:00:00Z', published_before='2026-12-08T00:00:00Z', limit=80) = 返回66条；Top含 Pelican Ride(686)、Materia-UI(667)、Lean proof(485)、DoorDash Ask HN(484)、TeamViewer RCE(473) 等
- Lean 奇点消解证明条目: query_raw_items(...)[id:855084] = "Anonymous Lean proof of resolution of singularities" (▲485 💬338, 2026-12-07 01:58:58Z)
- TeamViewer RCE 条目: query_raw_items(...)[id:857203] = "RCE Exploit in TeamViewer" (▲473 💬125, 2026-12-07 11:35:17Z)
- DoorDash 泄露通知缺口条目: query_raw_items(...)[id:857798] = "Ask HN: Were you notified by DoorDash about its 274M-account data breach?" (▲484 💬144, 2026-12-07 14:06:55Z)
- Linux TCP 端口劫持条目: query_raw_items(...)[id:858494] = "Unprivileged users can hijack TCP ports on Linux kernels since 4.11" (▲137 💬11, 2026-12-07 21:06:26Z)
- Cohere Transcribe 2 条目: query_raw_items(...)[id:858382] = "Cohere Transcribe 2: Open-Weight Speech Recognition – Cohere" (▲74 💬25, 2026-12-07 19:49:54Z)
- MFlashKV 条目: query_raw_items(...)[id:858054] = "Sparse attention offload to SSD from MiniMax" (▲31 💬0, 2026-12-07 09:07:25Z)
- GitHub 集体治理条目: query_raw_items(...)[id:858193] = "GitHub needs collective moderation primitives" (▲172 💬88, 2026-12-07 16:54:26Z)
- 田野 vibecoding 条目: query_raw_items(...)[id:858219] = "They are vibecoding in the field" (▲406 💬249, 2026-12-07 17:00:54Z)
- HashiCorp 签名密钥泄露条目: query_raw_items(...)[id:858166] = "Stolen HashiCorp release keys put Terraform and Vault users at risk" (▲54 💬4, 2026-12-07 10:15:31Z)
- Hex 安全事件跟进条目: query_raw_items(...)[id:858493] = "Security Incident Follow-Up" (▲24 💬5, 2026-12-07 18:57:37Z)
- Wireshark 5.0 条目: query_raw_items(...)[id:856437] = "Wireshark 5.0 connects packets to the processes behind them" (▲31 💬0, 2026-12-07 03:32:44Z)
- FreeCAD 26.3 条目: query_raw_items(...)[id:855453] = "FreeCAD 26.3 released, moving to three releases a year" (▲317 💬214, 2026-12-07 03:31:52Z)
- Little Snitch 7 条目: query_raw_items(...)[id:858121] = "Little Snitch 7 is available" (▲214 💬115, 2026-12-07 16:35:15Z)
- Bento/Take Software Apart 条目: query_raw_items(...)[id:858055] = "Bento: Take Software Apart" (▲156 💬59, 2026-12-07 15:30:00Z)
- NamiOS 条目: query_raw_items(...)[id:858118] = "NamiOS: Declarative, Opinionated and Polished Linux" (▲66 💬62, 2026-12-07 15:20:13Z)
- Android 17 WebAssembly 条目: query_raw_items(...)[id:857263] = "Android 17 running in a browser tab on Linux compiled to WebAssembly (unkernel)" (▲269 💬52, 2026-12-07 09:06:27Z)
- Low-Poly Helsinki Show HN 条目: query_raw_items(...)[id:857449] = "Show HN: Low-Poly Version of Helsinki" (▲126 💬38, 2026-12-07 09:06:16Z)
- Pelican Ride Show HN 条目: query_raw_items(...)[id:855340] = "Pelican Ride – a 3D ASCII pelican on a bicycle, rendered in a single <pre>" (▲686 💬151, 2026-12-07 03:41:28Z)
- Materia-UI 条目: query_raw_items(...)[id:857843] = "Materia-UI: A Final Fantasy VII UI component library" (▲667 💬135, 2026-12-07 14:32:15Z)
