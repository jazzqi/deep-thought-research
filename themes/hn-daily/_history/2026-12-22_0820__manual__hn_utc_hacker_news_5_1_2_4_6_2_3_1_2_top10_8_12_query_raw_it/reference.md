- HN窗口条目(2026-12-21 00:00Z~2026-12-22 00:00Z, source=hackernews, min_points>=20): query_raw_items(source='hackernews', min_points=20, published_after='2026-12-21T00:00:00Z', published_before='2026-12-22T00:00:00Z') = 74 items returned
- [id:905424] GPT‑Ada helps physicists make progress on decades-old problems: query_raw_items(...)[id:905424] = ▲300 💬135, openai.com/index/gpt-ada-physics; fetch_url(openai.com/index/gpt-ada-physics) confirms two preprints (cosmology De Luca/Silverstein/Torroba; particle physics Nathaniel Craig)
- [id:905571] 4k malicious agent skills on skills.sh deliver a Windows infostealer: query_raw_items(...)[id:905571] = ▲259 💬85, research.jfrog.com; fetch_url confirms ~9,100 malicious skills (3,778 surge.sh + 5,327 GitHub-kit), Windows infostealer, leaderboard poisoning
- [id:903542] Yubikey-Agent, Now with Post-Quantum SSH Keys: query_raw_items(...)[id:903542] = ▲201 💬38, words.filippo.io; fetch_url confirms v0.2.0 supports post-quantum SSH keys (ml-dsa mixes) on YubiKey 4/5/6
- [id:904487] Working on Servo and improving the web platform for everyone: query_raw_items(...)[id:904487] = ▲351 💬112, blogs.igalia.com; fetch_url confirms focus() perf issue led to HTML spec fix
- [id:903046] EY study: AI everywhere but value lost where work hasn't been redesigned: query_raw_items(...)[id:903046] = ▲312 💬215, ey.com; fetch_url confirms 95% AI use, only 35% workflows redesigned, 63% need redesign
- [id:905212] Brain adapts to robotic 'Third Thumb' almost instantly: query_raw_items(...)[id:905212] = ▲269 💬96, cam.ac.uk; fetch_url confirms Cambridge study, >100 participants, fMRI shows brain map incorporation
- [id:906149] Cursor/Antigravity/Positron zero-click RCE on folder open: query_raw_items(...)[id:906149] = ▲34 💬2, pluto.security; fetch_url confirms VS Code fork patch lag, CVE-2026-70094 demo context
- [id:905425] Darktable 5.8.0 Released: query_raw_items(...)[id:905425] = ▲241 💬61, darktable.org
- [id:905770] Ask HN: So, where is all the improvement?: query_raw_items(...)[id:905770] = ▲109 💬77, news.ycombinator.com/item?id=50993690; fetch_url confirms question on why AI coding gains not visible in products
- [id:905810] There's currently no reason to use Fable 5.2 or Opus 5.5: query_raw_items(...)[id:905810] = ▲375 💬212, micjm.com; fetch_url confirms Agent Duel leaderboard dominance analysis
- [id:906043] Don't cancel your subscriptions, open-source your traces: query_raw_items(...)[id:906043] = ▲220 💬61, jonat.li; fetch_url confirms commontraces proposal


- HN 窗口条目（Anthropic Opus/Sonnet 5.6）: query_raw_items(source='hackernews', keyword='Anthropic Opus 5.6', published_after='2026-12-21T00:00:00Z', published_before='2026-12-22T00:00:00Z', min_points=20)[id:905889] = 252分/162评，发布帖
- HN 窗口条目（Opus 5.6 tokenizer 反例）: query_raw_items(..., keyword='Anthropic Opus 5.6')[id:906279] = 120分/26评，能力反例
- HN 窗口条目（skills.sh 恶意技能）: query_raw_items(source='hackernews', keyword='skills.sh malicious', 2026-12-21窗口)[id:905571] = 259分/85评
- HN 窗口条目（GPT-Ada）: query_raw_items(source='hackernews', keyword='GPT-Ada physicists', 2026-12-21窗口)[id:905424] = 300分/135评
- HN 窗口条目（traces）: query_raw_items(source='hackernews', keyword='traces commontraces', 2026-12-21窗口)[id:906043] = 220分/61评; [id:906041] = 81分/10评
- HN 窗口条目（Yubikey PQC）: query_raw_items(source='hackernews', keyword='Yubikey-Agent post-quantum', 2026-12-21窗口)[id:903542] = 201分/38评
- HN 窗口条目（AI IDE RCE）: query_raw_items(source='hackernews', keyword='Cursor zero-click RCE AI IDEs', 2026-12-21窗口)[id:906149] = 34分/2评
- Anthropic 官方发布页: fetch_url(https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) = 2026-12-21 发布；同价升级；Opus 强化视觉/空间/仿真/3D；Sonnet 成为 Free 默认；生物/网络安全/加密/LLM预训练护栏；部分请求重定向旧模型
- JFrog 报告: fetch_url(https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) = 约9100恶意技能（3778 surge.sh + 5327 GitHub）；约1.01亿展示安装量；头部216,379；两阶段Windows infostealer；以太坊合约读C2；攻击持续

- HN 2026-12-21 UTC 窗口条目列表: query_raw_items(source='hackernews', min_points=20, published_after='2026-12-21T00:00:00Z', published_before='2026-12-22T00:00:00Z', limit=30) = 返回30条（总候选74条）；Top5: [id:904417] 1184/469, [id:905472] 847/439, [id:902893] 596/218, [id:902713] 568/269, [id:902894] 563/130
- Opus 5.6/Sonnet 5.6 发布事实: fetch_url(https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) [id:905889] = 同价发布；Opus提升视觉/空间/仿真/3D；Sonnet成claude.ai Free默认；Duet与3D Builds；高风险领域（生物/网络安全/加密/窄范围LLM预训练）护栏并部分重定向旧模型；12/21-1/3付费限额最高2x
- skills.sh 恶意技能投毒: fetch_url(https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) [id:905571] = 约9100恶意技能（3778 surge.sh + 5327 GitHub -kit）；约1.01亿展示安装量（疑似伪造）；头部216,379；Windows两阶段infostealer；以太坊合约读C2；攻击持续
- GPT-Ada 物理研究: fetch_url(https://openai.com/index/gpt-ada-physics/) [id:905424] = Voyager首个模型；两篇预印本：M-theory加速膨胀更简模型（含Casimir力）与标准模型粒子实时模拟减少伪影
- AI IDE 零点击RCE: fetch_url(https://pluto.security/blog/ai-ides-zero-click-rce/) [id:906149] = 打开文件夹可在信任提示前触发执行；影响Cursor/Antigravity/Positron等；VS Code已修复但下游分叉未同步
- 开源traces倡议: query_raw_items(...)[id:906043] = 220分/61评，jonat.li/share-your-traces，提议CC0共享agent traces
- commontraces上传入口: query_raw_items(...)[id:906041] = 81分/10评，commontraces.org
- 第三拇指研究: query_raw_items(...)[id:905212] = 269分/96评，Cambridge/Nature Communications
- Opus 5.6反例帖: query_raw_items(...)[id:906279] = 120分/26评，"can't write a tokenizer"
- Fable/Opus质疑帖: query_raw_items(...)[id:905810] = 375分/212评
- EY agent ROI研究: query_raw_items(...)[id:903046] = 312分/215评，标题称58%员工认为检查AI agent输出更费力
- Anthropic预训练封禁: query_raw_items(...)[id:902894] = 563分/130评，CNBC
- Anthropic开发者反弹: query_raw_items(...)[id:904417] = 1184分/469评，Mistral CEO Arthur Mensch X帖


- HN窗口复核(tech_scout审查, 2026-12-21T00:00:00Z~2026-12-22T00:00:00Z, source=hackernews, min_points>=20): query_raw_items(source='hackernews', min_points=20, published_after='2026-12-21T00:00:00Z', published_before='2026-12-22T00:00:00Z', limit=50) = 返回50条；确认Top/候选含[id:904487] Servo 351/112、[id:905669] Pi Roam 168/46、[id:905771] Google Antigravity mobile 67/39、[id:906039] Git 2.98.0 40/3 等未入稿条目
- [id:904487] Servo/web platform: query_raw_items(...)[id:904487] = ▲351 💬112，blogs.igalia.com/mrego/working-on-servo-and-improving-the-web-platform-for-everyone/（开发者生态/浏览器引擎基础设施信号）
- [id:905669] Pi Roam: query_raw_items(...)[id:905669] = ▲168 💬46，pi.dev/roam（agent远程/移动使用场景信号）
- [id:905771] Google Antigravity on Android and iOS: query_raw_items(...)[id:905771] = ▲67 💬39，antigravity.google/blog/antigravity-mobile/（AI IDE/agent产品扩展）
