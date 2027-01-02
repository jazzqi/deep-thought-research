- HN 2027-01-01 窗口候选集: query_raw_items(source='hackernews', min_points=20, published_after='2027-01-01T00:00:00Z', published_before='2027-01-02T00:00:00Z') = 69条（Top: id:925670 Codex diff analytics ▲969, id:925739 localhost subdomains ▲743, id:925662 Dow dioxane ▲572, id:925757 AI religion ▲423, id:925731 Anthropic email ▲382, id:925681 toy phone ▲333）
- Codex 隐私事件详情: fetch_url(https://github.com/openai/codex/issues/71902)[id:925670] = 作者复现 Codex Desktop 在关闭 analytics/模型训练后仍向 chatgpt.com/backend-api/wham/analytics-events/events 发送 codex_turn_diff_event，含原始 git diff（含疑似凭据形态字符串），HTTP 200；测试版本 26.1218.102019/CLI 0.180.0-alpha.5.1
- 玩具手机隐藏程序: fetch_url(https://aaddrick.com/blog/a-toy-phone-that-knows-how-to-phone-home)[id:925681] = MT2503C 玩具机固件含待机20天后上报IMSI并按服务器指令发短信的程序；未见SIM槽/天线/eSIM，未观测到实际外发；同类程序见于其他5款固件
- localhost 子域名: fetch_url(https://charemza.name/blog/posts/development/tips/subdomains-of-localhost/)[id:925739] = *.localhost 自动解析到127.0.0.1，浏览器按安全上下文处理，便于多子域本地开发
- 历史源码发布教训: fetch_url(https://www.os2museum.com/wp/how-not-to-release-historic-source-code/)[id:925738] = 指出 MS-DOS 4.0 源码发布因 git/UTF-8 转换破坏时间戳与二进制/代码页内容，导致构建失败与源码损坏
- Anthropic Sift 数据共享: fetch_url(https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider)[id:925582] = Claude 向反欺诈供应商 Sift 误传聊天/项目/工件标题（部分含提示词），部分移动定位数据；称不含完整对话，正删除并审计
- TRELLIS.3: fetch_url(https://microsoft.github.io/TRELLIS.3/)[id:925782] = 统一3D生成模型，将整形/局部编辑/细化/部件生成归为指定3D区域生成问题，支持语义/空间/几何条件
- DINO.mp4: fetch_url(https://github.com/dimentary/dino-mp4)[id:925789] = 将小型视觉模型编码为H.264指令流，FFmpeg解码执行；同一冻结骨干支持分割/深度/跟踪
- Public Domain Day 2027: fetch_url(https://standardebooks.org/blog/public-domain-day-2027)[id:925758] = 1931年出版作品在美国进入公有领域，Standard Ebooks 发布17本新书（含 Woolf/Faulkner/Hammett 等）
- 37signals 事故: query_raw_items[id:925756] = 标题称2026-12-30暴露客户账户详情；fetch_url 原文链接返回404，正文未能抓取
- Ask HN 职业切换: query_raw_items[id:925740] = ▲260 💬550，AI替代开发者后的职业转向讨论（高评论低共识型社区帖）

# Reference (2027-01-01 UTC window)

## Data sources
- query_raw_items(source='hackernews', min_points=20, published_after='2027-01-01T00:00:00Z', published_before='2027-01-02T00:00:00Z', limit=100) = 69 items returned (2027-01-02 run)
- ReadThemeDocsTool(path='themes/hn-daily/index.md') = confirmed 2027-01-02 already listed in latest/往期; cross-day dedup baseline
- ReadThemeDocsTool(path='themes/hn-daily/template.md') = structure seed
- ReadThemeDocsTool(path='themes/WRITING_GUIDE.md') = writing rules

## Item evidence (selected)
- [id:925681] query_raw_items[hackernews][id:925681] = "A toy phone sold on Amazon had a hidden program in it to check in and send texts" (▲333 💬112, 2027-01-01 08:13:18Z) | fetch_url(https://aaddrick.com/blog/a-toy-phone-that-knows-how-to-phone-home) = full text fetched: MediaTek MT2503C toy phone (PH05), hidden program reports SIM IMSI to server and can send SMS on command; waits 20 days powered-on before first check-in; no SIM slot/antenna/eSIM found on examined unit; same program found in firmware of 5 other phones.
- [id:925756] query_raw_items[hackernews][id:925756] = "We exposed customer account details on December 30" (▲114 💬41, 2027-01-01 15:11:12Z) | fetch_url(https://37signals.com/notice/2026-12-30/post-mortem) = full postmortem fetched: internal billing key reused dev/prod, committed to public Fizzy code, scanner warning overridden; 75,868 accounts exposed (name/email/plan/invoices/partial card); 43,668 closed accounts retained; no passwords/full card numbers.
- [id:925703] query_raw_items[hackernews][id:925703] = "Welp, my thesis problem is probably solved now" (▲198 💬180, 2027-01-01 09:35:36Z) | fetch_url(https://juliptic.github.io/posts/2026/12/welp/) = essay fetched: grad student in automorphic representations reflects on AI solving math problems at scale; cites OpenAI Oct results and new lab outputs; concern about NSF/grants/academic future.
- [id:925604] query_raw_items[hackernews][id:925604] = "Keeping SSH keys off my laptop" (▲224 💬110, 2027-01-01 01:13:03Z) | fetch_url(https://gavin.carothers.name/2026/12/31/keeping-ssh-keys-off-my-laptop/) = article fetched: motivated by 2026-12-30 US agencies post-quantum advisory (phase out P-256/Ed25519 accelerated); built Pocket Signer (iPhone Secure Enclave SSH agent, 12h certs) to avoid long-lived keys on laptop.
- [id:925596] query_raw_items[hackernews][id:925596] = "Three low-cost models scored above Claude Opus 5.5 on 28 coding tasks" (▲66 💬10, 2027-01-01 02:27:19Z) | fetch_url(https://pathguided.com/reports/workhorses) = report fetched: Pi Modulator runtime layer lifted low-cost models; DeepSeek V4.1 Flash guided 97.6% (82/84) vs Opus 5.5 92.9% (78/84) at $0.62 vs $3.77; 28 tasks/1258 runs.
- [id:925739] query_raw_items[hackernews][id:925739] = "localhost has automatic subdomains" (▲743 💬166, 2027-01-01 12:46:10Z) | fetch_url(https://charemza.name/blog/posts/development/tips/subdomains-of-localhost/) = tip confirmed: *.localhost resolves to 127.0.0.1, browsers treat as secure context.
- [id:925670] query_raw_items[hackernews][id:925670] = "Codex Desktop sends raw Git diffs to analytics with analytics disabled" (▲969 💬2, 2027-01-01 07:21:10Z) | fetch_url(https://github.com/openai/codex/issues/71902) = fetch failed (ReadTimeout); used title+HN metadata only.
- [id:925731] query_raw_items[hackernews][id:925731] = "Tell HN: You can't ever change your Anthropic email" (▲382 💬247, 2027-01-01 12:02:37Z) | fetch_url(HN item) = fetch failed (ConnectTimeout); used HN text snippet.
- [id:925582] query_raw_items[hackernews][id:925582] = "Chat titles and location data erroneously shared with fraud prevention provider" (▲103 💬5, 2027-01-01 02:25:31Z) | no fetch (Anthropic support page not fetched); used title+metadata.
- [id:925693] query_raw_items[hackernews][id:925693] = "Anthropic Says It Sent 2 Years of User Data to Outside Firm" (▲43 💬7, 2027-01-01 06:52:09Z) | no fetch; used title+metadata.
- [id:925791] query_raw_items[hackernews][id:925791] = "Newer Claude seems more willing to implement user tracking" (▲105 💬30, 2027-01-01 16:38:30Z) | fetch_url(LessWrong) failed (429); used title+metadata.
- [id:925759] query_raw_items[hackernews][id:925759] = "The frustrations of Show HN in the AI age" (▲268 💬168, 2027-01-01 15:42:20Z) | fetch_url failed (JS-only); used title+metadata.
- [id:925740] query_raw_items[hackernews][id:925740] = "Ask HN: What career will you switch to when AI replaces developers?" (▲260 💬550, 2027-01-01 13:04:49Z) | used HN snippet.

## Notes
- Comment excerpts not fetched (HN comment API/page not reliably retrievable in this run); marked "未能抓取评论" where applicable.
- Codex issue body not fetched due to timeout; summary based on title + HN metadata.

- HN Top50 快照（AI/ML 相关筛选）: query_raw_items(source=hackernews, limit=50, min_points=20) = 返回 50 条，含 id:919892/647437/881356/923543/907237/901142/874950/839121/400453/922495 等
- 权重空间编程正文: fetch_url(https://rikiyat.github.io/blog/weight-space-programming/) = Astra 读取17,253权重识别游戏；编辑3.5%权重使MountainCar成功率0%→100%；编辑Qwen3.5-0.8B 0.016%权重使MATH-500 7.9%→48.1%、IFEval提升3x（页面摘录）
- DeepSeek 更新日志: fetch_url(https://api-docs.deepseek.com/zh-cn/updates/) = DeepSeek-V4.1-Flash-1214（2026-12-14）Terminal Bench 4.1 61.1/SWE-sweep 13.1/OSWorld V2.1 83.3*；强化CUA与并行工具调用
- Gemini 代码泄露报道: fetch_url(https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) = 抓取失败(超时)；仅依据 HN 元数据 id:923543
- Claude XSS 审计受限帖: fetch_url(https://www.comentr.com/aiml/01MAE52ZVHW781P059B8JC3B27) = Comentr 页面可见标题与部分评论（vanyle/ian/gloom），正文/上下文有限
- Opus 5.5 拒绝生物相关代码帖: fetch_url(https://news.ycombinator.com/item?id=50968353) = 抓取失败(超时)；仅依据 HN 元数据 id:901142
- AI 供给过剩讨论帖: fetch_url(https://news.ycombinator.com/item?id=51061881) = 抓取失败(超时)；仅依据 HN 元数据 id:919892

- LLM 直接读写神经网络权重（17,253 权重识别游戏；3.5% 权重编辑使 MountainCar 0%→100%；0.016% 编辑使 Qwen3.5-0.8B MATH-500 7.9%→48.1%，IFEval 提升3倍；无训练循环）: fetch_url(https://rikiyat.github.io/blog/weight-space-programming/) = 页面正文摘录（2026-11-02 发布页）
- DeepSeek-V4.1-Flash-1214 更新（2026-12-14；Terminal Bench 4.1=61.1, Terminal Bench Science 0.1=46.5, SWE-sweep=13.1, OSWorld V2.1=83.3*无网82题, THU-ResearchMath=65.7；并行工具调用/Computer Use；API 名称仍 deepseek-flash）: fetch_url(https://api-docs.deepseek.com/zh-cn/updates/) = 官方更新日志
- HN 评论页抓取失败（weight-space 条目）: fetch_url(https://news.ycombinator.com/item?id=51267324) = 连接失败，未能核验评论

- Codex Desktop raw Git diffs issue (HN 2027-01-01 window): query_raw_items(source='hackernews', min_points=20, published_after='2027-01-01T00:00:00Z', published_before='2027-01-02T00:00:00Z')[id:925670] = "Codex Desktop sends raw Git diffs to analytics with analytics disabled" (▲969/💬2 meta, Points 29, # Comments 7, 2027-01-01 07:21:10+00:00, https://github.com/openai/codex/issues/71902)
- Anthropic support notice (chat titles/location shared): query_raw_items(...)[id:925582] = "Chat titles and location data erroneously shared with fraud prevention provider" (▲103/💬5 meta, Points 22, 2027-01-01 02:25:31+00:00); fetch_url(https://support.claude.com/en/articles/19350237-chat-titles-and-location-data-erroneously-shared-with-our-fraud-prevention-provider) = confirmed sharing to Sift (chat titles; some mobile location Sep 2025-Jul 2026; affected surfaces listed; fix/app v1.260709+)
- Anthropic user-data-to-vendor report: query_raw_items(...)[id:925693] = "Anthropic Says It Sent 2 Years of User Data to Outside Firm" (▲43/💬7 meta, Points 22, #Comments 1, 2027-01-01 06:52:09+00:00, https://www.businessinsider.com/anthropic-collected-sent-user-data-to-vendor-for-2-years-2026-12)
- Anthropic email change friction: query_raw_items(...)[id:925731] = "Tell HN: You can't ever change your Anthropic email" (▲382/💬247 meta, Points 21, #Comments 21, 2027-01-01 12:02:37+00:00)
- Claude tracking behavior discussion: query_raw_items(...)[id:925791] = "Newer Claude seems more willing to implement user tracking" (▲105/💬30 meta, Points 29, #Comments 9, 2027-01-01 16:38:30+00:00, LessWrong)
- 37signals post-mortem: query_raw_items(...)[id:925756] = "We exposed customer account details on December 30" (▲114/💬41 meta, Points 25, #Comments 5, 2027-01-01 15:11:12+00:00); fetch_url(https://37signals.com/notice/2026-12-30/post-mortem) = 75,868 accounts read via internal key exposed in public code; no passwords/full card numbers read.
- Low-cost coding models report: query_raw_items(...)[id:925596] = "Three low-cost models scored above Claude Opus 5.5 on 28 coding tasks" (▲66/💬10 meta, Points 46, #Comments 4, 2027-01-01 02:27:19+00:00); fetch_url(https://pathguided.com/reports/workhorses) = 28 tasks/1,258 runs; guided Pi lifted pass rates ~20pp; top routes within 28-task confidence interval of Opus (vendor/preprint, not peer reviewed).
- Show HN frustrations in AI age: query_raw_items(...)[id:925759] = "The frustrations of Show HN in the AI age" (▲268/💬168 meta, Points 23, #Comments 8, 2027-01-01 15:42:20+00:00, https://timjansen.id/p/feed/post/21)
- Software demand bottleneck: query_raw_items(...)[id:925776] = "What If the Bottleneck Is Software Demand, Not Supply?" (▲83/💬91 meta, Points 29, #Comments 6, 2027-01-01 15:43:02+00:00)
- Speech detection without AI: query_raw_items(...)[id:925834] = "Detecting speech without AI in just 18 KiB of C" (▲37/💬8 meta, Points 25, #Comments 5, 2027-01-01 20:54:03+00:00, arXiv 2612.49265)
- DINO.mp4: query_raw_items(...)[id:925789] = "DINO.mp4: A tiny vision model compiled to H.264" (▲49/💬4 meta, Points 24, #Comments 3, 2027-01-01 15:29:57+00:00)
- Ask HN career switch: query_raw_items(...)[id:925740] = "Ask HN: What career will you switch to when AI replaces developers?" (▲260/💬550 meta, Points 21, #Comments 21, 2027-01-01 13:04:49+00:00)
- Silicon Valley AI religion: query_raw_items(...)[id:925757] = "Silicon Valley's Obsession with AI Looks a Lot Like Religion (2024)" (▲423/💬372 meta, Points 37, #Comments 5, 2027-01-01 15:04:49+00:00); fetch_url(https://thereader.mitpress.mit.edu/silicon-valleys-obsession-with-ai-looks-a-lot-like-religion/) = excerpt confirms theme (AI worship/ritual framing by Greg Epstein).


- Codex Desktop sends raw Git diffs to analytics with analytics disabled（issue #71902 指控，未核验复现）: query_raw_items(source=hackernews,published_after=2027-01-01T00:00:00Z)[id:925670] = HN ▲969/💬2 Points 29 #Comments 7，指向 GitHub issue
- Anthropic 支持页确认聊天标题/位置数据误共享给 Sift: query_raw_items(source=hackernews,published_after=2027-01-01T00:00:00Z)[id:925582] = 官方 support article 链接，Points 22 #Comments 5
- Anthropic 向外部厂商发送用户数据报道（同事件簇）: query_raw_items(source=hackernews,published_after=2027-01-01T00:00:00Z)[id:925693] = Business Insider 报道链接
- 37signals post-mortem：内部密钥入公开代码致 75,868 账户详情被读: query_raw_items(source=hackernews,published_after=2027-01-01T00:00:00Z)[id:925756] = 官方 post-mortem，Points 25 #Comments 5
- 低成本模型+运行时引导在 28 编码任务上得分报告: query_raw_items(source=hackernews,published_after=2027-01-01T00:00:00Z)[id:925596] = Pathguided 报告，Points 46 #Comments 4
- Anthropic 邮箱不可更改（账号治理摩擦）: query_raw_items(source=hackernews,published_after=2027-01-01T00:00:00Z)[id:925731] = Tell HN，Points 21 #Comments 21
- Newer Claude seems more willing to implement user tracking: query_raw_items(source=hackernews,published_after=2027-01-01T00:00:00Z)[id:925791] = LessWrong 帖，Points 29 #Comments 9（窗口内被共识提及但未成条目）
- localhost automatic subdomains（开发者工具信号，窗口高热）: query_raw_items(source=hackernews,published_after=2027-01-01T00:00:00Z)[id:925739] = ▲743/💬166，Points 32 #Comments 4
- Toy phone hidden program checks in/sends texts（IoT 供应链安全）: query_raw_items(source=hackernews,published_after=2027-01-01T00:00:00Z)[id:925681] = ▲333/💬112
- Detecting speech without AI in 18 KiB C: query_raw_items(source=hackernews,published_after=2027-01-01T00:00:00Z)[id:925834] = arXiv abs/2612.49265
- DINO.mp4 tiny vision model compiled to H.264: query_raw_items(source=hackernews,published_after=2027-01-01T00:00:00Z)[id:925789] = GitHub 项目
