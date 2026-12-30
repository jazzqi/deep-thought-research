- Google Gemini 测试环境代码外泄事件: query_raw_items(source=hackernews,published_after=2026-12-29T00:00:00Z,min_points=20)[id:923543] = "Google says attacker copied Gemini 4 Hydrogen and Carbon code" (▲1377 💬718)
- Google 安全公告正文: fetch_url(https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) = 2026-12-24/25 入侵独立测试环境，利用员工凭据复制 Gemini 4 Hydrogen/Carbon 代码；无模型篡改/无客户用户训练数据访问
- Anthropic 下线欺诈防护测试: query_raw_items(...)[id:923064] = "Removing a fraud prevention test from Claude" (▲1082 💬754)
- Anthropic 支持页说明: fetch_url(https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) = 测试期 2026-12-15~27，<10% Free/Pro/Max/Ultra；收集设备标识(哈希)/硬件/系统安全/网络/地区/设备管理等；未读聊天文档输入；已删除数据并移除代码
- Anthropic Umber Finch 报道: query_raw_items(...)[id:923460] = "Anthropic removes Claude feature that silently scanned your devices" (▲509 💬206); fetch_url(https://www.theverge.com/ai-artificial-intelligence/1063167/anthropic-claude-umber-finch-module-device-scanner) = WildVariable 发现 153 次原生系统查询/136 字段报告
- Sony PS 隐私政策更新: query_raw_items(...)[id:923461] = "Sony updates PlayStation privacy policy with AI rules users can't opt out of" (▲581 💬328); fetch_url(https://www.notebookcheck.net/New-PlayStation-Privacy-Policy-lets-Sony-train-AI-on-personal-data-with-no-opt-out.1488073.0.html) = Version 10 (08.2026) 生效 2026-09-29，晚至 12 月通知；可用个人信息训练AI/ML；无专门退出开关
- glibc 本地提权漏洞: query_raw_items(...)[id:923723] = "A 26-year-old glibc bug that gives you root without a password" (▲128 💬26); fetch_url(https://wakefield.co/research/glibc-local-privilege-escalation) = CVE-2026-136270；OUTPUT_CHARSET 未在 setuid 清理，导致 su 错误消息格式化漏洞，可本地提权
- Marlin-4B 小模型发布: query_raw_items(...)[id:923621] = "Marlin-4B, 2.6 GB model beating Mistral 24B and Gemma 12B at 115T/s" (▲411 💬109); fetch_url(https://github.com/simeronAI/marlin) = Apache-2.0，Qwen3.5-4B 蒸馏，2.6GB Q4_K_M，作者称 66.0% 6-exam avg/114.9 tok/s M4 Max
- OpenUncensored: query_raw_items(...)[id:923109] = "OpenRouter for Uncensored Models" (▲688 💬233); fetch_url(https://openuncensored.com) = OpenAI兼容API，宣称83个未审查模型/代理市场定位
- Humane 复盘: query_raw_items(...)[id:923080] = "Humane" (▲335 💬126); fetch_url(https://www.yanirnulman.com/humane) = 前员工 Yanir Nulman 复盘 2019-2026 Ai Pin 历程
- Kanti TTS: query_raw_items(...)[id:923588] = "Show HN: Kanti TTS – 254KB CPU-Only, Open-Source Neural TTS Model" (▲207 💬77); fetch_url(https://kantiai.com/) = 254KB 含引擎/词典/规则，C99/WASM，24kHz，Apache-2.0，可在ESP32-C3运行
- Rogue AI 叙事反驳: query_raw_items(...)[id:923160] = "Not One Case: How Every Single \"Rogue AI\" Incident Was Prompted to Go Rogue" (▲436 💬213); fetch_url(https://emeraldbook.org/news/dec-2526-2/) = 认为“失控”案例源于人类配置/提示/权限
- Langlands/Lean 声称仓库: query_raw_items(...)[id:923533] = "Langlands reciprocity..." (▲264 💬181), [id:923542] (▲149 💬3); fetch_url(https://github.com/constantterm/gln) = 匿名仓库声称 Lean 证明多项重大数学猜想，需独立验证
- Anthropic 信任讨论: query_raw_items(...)[id:923332] = "Ask HN: Did Anthropic succeed in their quest to become the most hated company?" (▲68 💬39)
- Claude 律师感帖子: query_raw_items(...)[id:923587] = "I'm starting to feel like I need a lawyer present when talking to Claude" (▲873 💬389)
- ConfusedTCP: query_raw_items(...)[id:923734] = "ConfusedTCP..." (▲69 💬11)

- Google Gemini 测试环境代码被拷贝: query_raw_items(keyword="Anthropic Claude trust", limit=30)[id:923773]=Top 20 US Stock Turnover on December 30: Google Drops Over 1% as Code for Two Gemini 4 Models Stolen (2026-12-29 22:12:13+00:00)
- Google Gemini 测试环境代码被拷贝: query_raw_items(keyword="Anthropic Claude trust", limit=30)[id:923725]=Alphabet Discloses Cyber Intrusion in Google Cloud Test Environment Involving Hosted Gemini AI Models (2026-12-29 20:29:47+00:00)
- Anthropic 移除 Claude 桌面端扫描测试: query_raw_items(keyword="Anthropic Claude trust", limit=30)[id:923699]=Anthropic Pulls Claude 'Spyware' That Scanned User Devices (2026-12-29 19:24:54+00:00)
- Claude 信任侵蚀（社区）: query_raw_items(keyword="Anthropic Claude trust", limit=30)[id:923742]=Trust in Claude Is Eroding (HN 68pts/18cmt, 2026-12-29 20:46:58+00:00)
- Claude 信任侵蚀（社区）: query_raw_items(keyword="Anthropic Claude trust", limit=30)[id:923687]=Anthropic: The Terrible, Horrible, No Good, Bad Company (HN 229pts/102cmt, 2026-12-29 18:35:08+00:00)
- OpenUncensored 未审查模型 API: query_raw_items(keyword="OpenUncensored", limit=20)[id:923109]=OpenRouter for Uncensored Models (HN 688pts/233cmt, 2026-12-29 01:30:04+00:00)
- OpenUncensored 未审查模型 API: query_raw_items(keyword="OpenUncensored", limit=20)[id:923596]=Ask HN: With cheap cracked LLMs – will jailbreaking "freemium" services bloom? (HN 64pts/59cmt, 2026-12-29 14:28:09+00:00)
- Marlin-4B 仓库信息: fetch_url(https://github.com/simeronAI/marlin)=README 显示 Apache-2.0, Marlin-4B 2.6GB Q4_K_M, 66.0% 6-exam avg, 114.9 tok/s M4 Max (2026-12-30 抓取)
- 头条评论抓取状态: fetch_url(https://news.ycombinator.com/item?id=923543)=ConnectError (2026-12-30 抓取失败)
- 头条评论抓取状态: fetch_url(https://news.ycombinator.com/item?id=923064)=ConnectError (2026-12-30 抓取失败)


- Google Gemini 测试环境代码被拷贝（Gemini 4 Hydrogen/Carbon，2026-12-24~25，员工凭据入侵独立云测试环境）: query_raw_items(source='hackernews', published_after='2026-12-29T00:00:00Z', published_before='2026-12-30T00:00:00Z')[id:923543] = https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/ (▲1377 💬718, 2026-12-29 14:16:35Z)
- Anthropic 移除 Claude Desktop 反欺诈测试（2026-12-15~27，<10% Free/Pro/Max/Ultra，设备指纹/哈希ID/网络状态等）: query_raw_items(source='hackernews', published_after='2026-12-29T00:00:00Z', published_before='2026-12-30T00:00:00Z')[id:923064] = https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude (▲1082 💬754, 2026-12-29 01:18:53Z)
- PlayStation 隐私政策 Version 10（生效 2026-09-29，AI/ML 训练无专门退出）: query_raw_items(source='hackernews', published_after='2026-12-29T00:00:00Z', published_before='2026-12-30T00:00:00Z')[id:923461] = https://www.notebookcheck.net/New-PlayStation-Privacy-Policy-lets-Sony-train-AI-on-personal-data-with-no-opt-out.1488073.0.html (▲581 💬328, 2026-12-29 11:37:46Z)
- glibc OUTPUT_CHARSET 本地提权漏洞（文中称 CVE-2026-136270，26年历史）: query_raw_items(source='hackernews', published_after='2026-12-29T00:00:00Z', published_before='2026-12-30T00:00:00Z')[id:923723] = https://wakefield.co/research/glibc-local-privilege-escalation (▲128 💬26, 2026-12-29 20:01:30Z)
- Humane 前员工复盘（2019-2026）: query_raw_items(source='hackernews', published_after='2026-12-29T00:00:00Z', published_before='2026-12-30T00:00:00Z')[id:923080] = https://www.yanirnulman.com/humane (▲335 💬126, 2026-12-29 01:13:50Z)
- “Rogue AI”事件多为提示/配置诱导: query_raw_items(source='hackernews', published_after='2026-12-29T00:00:00Z', published_before='2026-12-30T00:00:00Z')[id:923160] = https://emeraldbook.org/news/dec-2526-2/ (▲436 💬213, 2026-12-29 04:13:21Z)
- Marlin-4B（2.6GB Q4_K_M，仓库自报 6项均值66.0%，M4 Max 114.9 tok/s）: query_raw_items(source='hackernews', published_after='2026-12-29T00:00:00Z', published_before='2026-12-30T00:00:00Z')[id:923621] = https://github.com/simeronAI/marlin (▲411 💬109, 2026-12-29 15:45:09Z)
- Kanti TTS（254KB C99/WASM，24kHz，Apache-2.0）: query_raw_items(source='hackernews', published_after='2026-12-29T00:00:00Z', published_before='2026-12-30T00:00:00Z')[id:923588] = https://kantiai.com/ (▲207 💬77, 2026-12-29 14:34:56Z)
- Anthropic 信任争议评论文（Osano）: query_raw_items(source='hackernews', published_after='2026-12-29T00:00:00Z', published_before='2026-12-30T00:00:00Z')[id:923687] = https://osano.ai/words/anthropic-is-evil (▲229 💬102, 2026-12-29 18:35:08Z)
- OpenUncensored（未审查模型聚合）: query_raw_items(source='hackernews', published_after='2026-12-29T00:00:00Z', published_before='2026-12-30T00:00:00Z')[id:923109] = https://openuncensored.com (▲688 💬233, 2026-12-29 01:30:04Z)
- Trust in Claude Is Eroding（信任争议共振）: query_raw_items(source='hackernews', published_after='2026-12-29T00:00:00Z', published_before='2026-12-30T00:00:00Z')[id:923742] = HN item (▲68 💬18, 2026-12-29 window)
- 26年 glibc 漏洞关联讨论（ConfusedTCP）: query_raw_items(source='hackernews', published_after='2026-12-29T00:00:00Z', published_before='2026-12-30T00:00:00Z')[id:923734] = https://openwall.com (▲69 💬11, 2026-12-29 window)


- 交叉审查核验（tech_scout, 2026-12-30）：query_raw_items(source=hackernews,published_after=2026-12-29T00:00:00Z,min_points=80)[id:923543]=Google says attacker copied Gemini 4 Hydrogen and Carbon code (▲1377/💬718, 2026-12-29 14:16:35Z) 与稿件一致
- 交叉审查核验（tech_scout）：query_raw_items(...)[id:923064]=Removing a fraud prevention test from Claude (▲1082/💬754)；[id:923461]=Sony PS privacy AI rules (▲691/💬389，稿件写▲581/💬328，存在热度口径偏差)；[id:923109]=OpenRouter for Uncensored Models (▲688/💬233)；[id:923460]=Anthropic removes Claude feature silently scanned devices (▲625/💬244，稿件写▲509/💬206，偏差)
- 交叉审查核验（tech_scout）：query_raw_items(...)[id:923160]=Rogue AI prompted (▲458/💬234)；[id:923621]=Marlin-4B (▲411/💬109)；[id:923588]=Kanti TTS (▲207/💬77)；[id:923687]=Anthropic terrible company (▲229/💬102)；[id:923723] 在本次min_points=80列表未返回（稿件称▲128/💬26，低于阈值但可能真实）；[id:923742] 未在本次列表返回（稿件称68/18，需确认）
