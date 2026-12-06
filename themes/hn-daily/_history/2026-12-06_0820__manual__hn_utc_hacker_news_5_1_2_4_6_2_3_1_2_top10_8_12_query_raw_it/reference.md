# Reference (2026-12-06 HN Daily)

- HN window 2026-12-05T00:00:00Z~2026-12-06T00:00:00Z (UTC), source=hackernews, min_points>=20: query_raw_items(source='hackernews', min_points=20, published_after='2026-12-05T00:00:00Z', published_before='2026-12-06T00:00:00Z') = 65 items returned
- Top1: query_raw_items(...)[id:852914] = "Attention Costs $100k" (▲871 💬395, tornikeo, 2026-12-05 10:41:53Z, https://tornikeo.com/your-attention-costs-100k/)
- Top2: query_raw_items(...)[id:852201] = "My OpenAI Dot made a discovery without me asking" (▲790 💬408, maplet, 2026-12-05 00:32:42Z, https://echo.ls/dots-cwc/)
- Top3: query_raw_items(...)[id:852765] = "Google Play Integrity locks out alternative operating systems" (▲780 💬403, DeepLogin, 2026-12-05 06:44:19Z, https://consumerrights.wiki/w/Google_Play_Integrity_locks_out_alternative_operating_systems)
- Top4: query_raw_items(...)[id:852883] = "California to require businesses to provide customers with human support" (▲493 💬304, DeepLogin, 2026-12-05 08:00:58Z, https://calmatters.digitaldemocracy.org/bills/b-29278)
- Top5: query_raw_items(...)[id:853110] = "OpenSSH: switch default key type generated to ECDSA NISTP384" (▲480 💬248, throw0101d, 2026-12-05 12:51:07Z, https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a8)
- Top6: query_raw_items(...)[id:852802] = "FreeHand" (▲365 💬168, jhack, 2026-12-05 05:29:40Z, https://microsoft.github.io/FreeHand/)
- Top7: query_raw_items(...)[id:852276] = "OpenAI: Smooth four-dimensional Poincaré conjecture disproved [pdf]" (▲252 💬157, xhevahir, 2026-12-05 01:56:13Z, https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/paper.pdf)
- Top8: query_raw_items(...)[id:852416] = "Make Me a Million-Bench..." (▲248 💬169, lukaspetersson, 2026-12-05 01:02:50Z, https://andonlabs.com/evals/mmm-bench)
- Top9: query_raw_items(...)[id:852572] = "BetterSPICE..." (▲236 💬89, zdw, 2026-12-05 04:52:49Z, https://bspicesim.com/)
- Top10: query_raw_items(...)[id:853127] = "Website where an animated cat generates your password" (▲213 💬70, thunderbong, 2026-12-05 13:49:49Z, https://www.catpassword.com)
- fetch_url(https://tornikeo.com/your-attention-costs-100k/) = confirmed Doomers AI launch pricing ($100k then $200k), 80-100 seeded accounts, X ranker 30-60min engagement window; TypeSafe AI launch case cited.
- fetch_url(https://echo.ls/dots-cwc/) = confirmed OpenAI Dot autonomously found A(32,12,15)>=633 constant-weight code improvement (Dec 4 2026), verified by author; used hosted JS runtime CPU ~12s+17s.
- fetch_url(https://consumerrights.wiki/w/Google_Play_Integrity_locks_out_alternative_operating_systems) = confirmed Play Integrity API replaced SafetyNet (2025), locks out GrapheneOS/LineageOS; examples VW app, EU Digital Identity Wallet; GrapheneOS argues hardware attestation alternative.
- fetch_url(https://blog.euhe.eu/posts/second-hand-router-backdoor/) = confirmed used Telstra 5G Modem 2 (Arcadyan AW1000) arrived with Tailscale node named after buyer, exit node + 192.168.1.0/24 subnet route, key expiry off, created 2025-11-25 12:59:03Z before sale.
- fetch_url(https://www.vulncheck.com/blog/openemr-under-siege) = confirmed VulnCheck canaries saw 1,053 OpenEMR attacks (Nov 9-27 2026) across 8 CVEs from 12 IPs; top CVE-2026-124469 SQLi 594 events; targeted sqlconf.php, webshells, persistence.
- fetch_url(https://calmatters.digitaldemocracy.org/bills/b-29278) = fetch failed (403 Forbidden), content not verified.
- Existing draft baseline: themes/hn-daily/2026-12-06.md (read 2026-12-06, revision 2026-12-06) used as base; incremental patch adds verified high-signal items (attention market manipulation, router supply-chain backdoor, OpenEMR exploitation) and Top10 snapshot.

- OpenAI math 预印本页面（Exotic four-spheres detected by Khovanov homology, 2026-12-04 edition, 含 paper.pdf/build/citation）: fetch_url(https://github.com/openai/math/tree/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026) = README 显示主张“构造光滑同伦四球面，否证光滑四维庞加莱猜想”，未见同行评审/独立复现信息
- MMM-Bench 页面快照（真实业务销售/亏损示例）: fetch_url(https://andonlabs.com/evals/mmm-bench) = 页面可见示例含 Santa Picked Up 4 sales -$177、Same Day Funeral Programs 2 sales -$503、ClearLoad 1 sale -$265，多数项目 0 sales 且为负现金；页面动态渲染，完整榜单/口径未核验
- FreeHand 项目页（harness 设计与宣称）: fetch_url(https://microsoft.github.io/FreeHand/) = 页面宣称“5 domains, 3 frontier model families, 11 settings”均优于对应一方 harness，平均 +5.1 分、成本 -49%；机制为 ~200 词运行时描述 + bash + 模型自管上下文；完整实验表格未抓取
- HN 条目元数据（2026-12-05 UTC 窗口）: query_raw_items(source='hackernews', published_after='2026-12-05T00:00:00Z', published_before='2026-12-06T00:00:00Z', min_points=20)[id:852201] = My OpenAI Dot made a discovery without me asking ▲790 💬408
- HN 条目元数据（2026-12-05 UTC 窗口）: query_raw_items(...)[id:852276] = OpenAI: Smooth four-dimensional Poincaré conjecture disproved [pdf] ▲252 💬157
- HN 条目元数据（2026-12-05 UTC 窗口）: query_raw_items(...)[id:852274] = OpenAI math papers: exotic four-spheres, smooth Poincaré conjecture false ▲97 💬1
- HN 条目元数据（2026-12-05 UTC 窗口）: query_raw_items(...)[id:852416] = Make Me a Million-Bench ▲248 💬169
- HN 条目元数据（2026-12-05 UTC 窗口）: query_raw_items(...)[id:852802] = FreeHand ▲365 💬168
- HN 条目元数据（2026-12-05 UTC 窗口）: query_raw_items(...)[id:853153] = OpenAI mcpfs: MCP Filesystem Tools ▲105 💬54
- HN 条目元数据（2026-12-05 UTC 窗口）: query_raw_items(...)[id:853205] = Mistral Vibe ▲95 💬27
- HN 条目元数据（2026-12-05 UTC 窗口）: query_raw_items(...)[id:853110] = OpenSSH default key type ECDSA NISTP384 ▲480 💬248
- HN 条目元数据（2026-12-05 UTC 窗口）: query_raw_items(...)[id:852571] = What broke when I enabled PQC for Git and SSH ▲199 💬78
- HN 条目元数据（2026-12-05 UTC 窗口）: query_raw_items(...)[id:853152] = Post-quantum secure boot for ESP32 and Pico 2 ▲76 💬25

- 加州人工客服法案 HN 热度（实时页）: fetch_url(https://news.ycombinator.com/item?id=50771319) = 636 points · 372 comments（抓取时点 2026-12-06 00:34 UTC 前后）；冻结快照条目 query_raw_items(source=hackernews, keyword='California human support')[id:852883] = ▲493 💬304, 2026-12-05 08:00:58Z
- 加州法案原文页核验: fetch_url(https://calmatters.digitaldemocracy.org/bills/b-29278 及 ca_202520260sb524) = HTTP 403 Forbidden，未能核验法案编号/细则
- 微软 M365 锁死帖正文: fetch_url(https://news.ycombinator.com/item?id=50773852) = 49 points · 30 comments；发帖者 helaoban 被锁 72h+，印度支持 12h 后联系、Data Protection Team 24h 后核验失败、再 24h 无进展；query_raw_items(...)[id:853225] = ▲30 💬24, 2026-12-05 14:21:32Z
- OpenSSH P-384 提交讨论: fetch_url(https://news.ycombinator.com/item?id=50772977) = 527 points · 269 comments；作者 adrian_b 称 P-384 被至少 9 年前 OpenSSH 支持；作者 sibman 实测 macOS 27.2.1 自带 ssh 不识别 ssh-mldsa44-ed25519、混合 KEX mlkem768x25519-sha256 可用；query_raw_items(...)[id:853110] = OpenSSH 默认密钥切换提交, 2026-12-05 12:51:07Z
- P-256 弃用报道: query_raw_items(source=hackernews, keyword='California human support')[id:851651] = The Register "Google, Mozilla kicking out P-256..." ▲33 💬6, 2026-12-04 17:59:22Z；fetch_url(https://news.ycombinator.com/item?id=50764421) = 33 points · 6 comments，评论指出 Mozilla 跟随 Google、CA/B Forum 单边性
- 注意力采购帖热度: fetch_url(https://news.ycombinator.com/item?id=50772169) = 986 points · 429 comments（抓取时点），作者 cfiggers "proof of stake" 评论、作者 wagram 引 Coase 1979 payola 论点
- Play Integrity 条目: query_raw_items(source=hackernews, 2026-12-05 UTC)[id:852765] = ▲780 💬403（据 discussion_log/kevin_kelly 记录）, https://consumerrights.wiki/w/Google_Play_Integrity_locks_out_alternative_operating_systems


- HN window 复核（tech_scout 审查）: query_raw_items(source='hackernews', min_points=20, published_after='2026-12-05T00:00:00Z', published_before='2026-12-06T00:00:00Z') = 66 items returned
- 漏收候选（技术雷达/AI infra）: query_raw_items(...)[id:852572] = BetterSPICE 开源 SPICE 仿真器 ▲236 💬89（Top9，正文缺失）
- 漏收候选（AI infra/开发者生态）: query_raw_items(...)[id:853153] = OpenAI mcpfs MCP Filesystem Tools ▲105 💬54
- 漏收候选（AI coding agent）: query_raw_items(...)[id:853205] = Mistral Vibe coding agent ▲95 💬27
- 漏收候选（PQC 实操）: query_raw_items(...)[id:852571] = What broke when I enabled PQC for Git and SSH ▲199 💬78（正文缺失，仅共识提及）
- 漏收候选（供应链安全）: query_raw_items(...)[id:852915] = 二手 5G 路由器带 Tailscale 后门 ▲185 💬99（reference 提及但正文缺失）
- 漏收候选（安全事件）: query_raw_items(...)[id:853126] = OpenEMR 被大规模利用 ▲115 💬40（reference 提及但正文缺失）
- 漏收候选（Show HN/新工具）: query_raw_items(...)[id:853376] = Ibex C++ engine for Polars/DSL ▲22 💬7
- 漏收候选（agent memory）: query_raw_items(...)[id:853451] = The bitter lesson for agent memory ▲28 💬2
