# Reference (2026-12-09 HN Daily)

## 数据来源
- query_raw_items(source='hackernews', min_points=20, published_after='2026-12-08T00:00:00Z', published_before='2026-12-09T00:00:00Z', limit=100) = 54 items returned (window 2026-12-08 UTC)
- fetch_url(https://news.ycombinator.com/item?id=50805617) = HN post "Ten years ago I asked HN for help" (1407 pts, 236 comments, author throwAwayXYZ69)
- fetch_url(https://mrbruh.com/zoom/) = Zoom zero-day RCE writeup (zlt.dll, SPS/SEI buffer overflow, ~60-70h research, unpatched)
- fetch_url(https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844) = HashiCorp HCSEC-2026-64 bulletin (CI breach 2026-12-05, no evidence of compromised releases, Signore key not exfiltrated, Vault binaries verified)
- fetch_url(https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end) = fetch failed (429 Too Many Requests)
- fetch_url(https://news.ycombinator.com/item?id=50808749) = Ask HN "I'm burned out" (590 pts, 318 comments, author allanmacgregor)
- fetch_url(https://blog.documentfoundation.org/blog/2026/12/07/record-number-of-downloads-and-donations-for-libreoffice/) = LibreOffice downloads/donations record (Sep-Nov 2026 downloads +45.6% qoq, +61.6% yoy; donations txns >22k Nov)
- fetch_url(https://developers.cloudflare.com/changelog/post/2026-12-08-r2-pricing-update/) = Cloudflare R2 pricing update (Standard storage $0.015 -> $0.0185/GB-month, effective 2027-01-01 new / 2027-03-15 existing)

## 关键条目（用于定版）
- [id:860697] Ten years ago I asked HN for help: query_raw_items(...)[id:860697] = 1402 pts, 236 comments
- [id:861570] HashiCorp Has Been Breached: query_raw_items(...)[id:861570] = 704 pts, 302 comments
- [id:862147] Donald Knuth, Near the End: query_raw_items(...)[id:862147] = 605 pts, 455 comments (未抓取正文，429)
- [id:862199] Ask HN: I'm Burned Out: query_raw_items(...)[id:862199] = 584 pts, 314 comments
- [id:862522] Senators at Jensen Huang's Hearing Got $1.2M in Anthropic-Related Donations: query_raw_items(...)[id:862522] = 491 pts, 224 comments (duplicate of 862399)
- [id:859304] Allstate CEO: widespread tech outage was 'necessary' and done 'intentionally': query_raw_items(...)[id:859304] = 347 pts, 223 comments
- [id:862200/862263] LibreOffice downloads/donations record: query_raw_items(...)[id:862263] = 248 pts, 66 comments (duplicate coverage)
- [id:859491] Finding a zero-day RCE in Zoom's custom video codec: query_raw_items(...)[id:859491] = 315 pts, 57 comments
- [id:862265] Nano Banana 3: query_raw_items(...)[id:862265] = 228 pts, 105 comments
- [id:862148] Updates to R2 Pricing in 2027: query_raw_items(...)[id:862148] = 193 pts, 97 comments
- [id:862396] State of AI 2026 by OpenRouter: query_raw_items(...)[id:862396] = 91 pts, 32 comments
- [id:861137] Jeveration: query_raw_items(...)[id:861137] = 145 pts, 23 comments
- [id:862606] 90 Days to Black Friday: Rewriting Shopify's Storefront Renderer in Rust: query_raw_items(...)[id:862606] = 27 pts, 0 comments
- [id:862531] Updates to our Usage Policy and cyber safeguards for cryptanalysis: query_raw_items(...)[id:862531] = 39 pts, 18 comments

- OpenRouter State of AI 2026: query_raw_items(source='hackernews', published_after='2026-12-08T00:00:00Z', published_before='2026-12-09T00:00:00Z', min_points>=20)[id:862396] = State of AI 2026 by OpenRouter (47 pts, 15 comments)
- OpenRouter State of AI 2026 正文: fetch_url(https://openrouter.ai/state-of-ai/2026) = 2026-11周250T tokens；agentic API keys 11月占79%（2025-12为19%）；平均agentic请求86,200 tokens vs human 3,500；开源模型周份额11月9日73%（11月23日78%）；付费tokens 1-11月增长52x，支出增长8.4x，均价降84%
- HashiCorp CI breach: query_raw_items(...)[id:861570] = HashiCorp Has Been Breached (30 pts, 2 comments; HN条目显示▲704/💬302)
- HashiCorp 公告: fetch_url(https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844) = 2026-12-05发现CI异常；截至2026-12-08未发现已发布社区/企业版本被篡改；签名密钥未见外泄证据；Vault二进制完整性核验无问题
- Zoom zero-day RCE: query_raw_items(...)[id:859491] = Finding a zero-day RCE in Zoom's custom video codec (25 pts, 0 comments; HN条目显示▲315/💬57)
- Zoom zero-day 正文: fetch_url(https://mrbruh.com/zoom/) = 作者约60-70小时人工审计；定位zlt.dll自研H.264编解码；发现SPS/SEI帧处理相关漏洞链（未披露补丁状态）
- LibreOffice 下载/捐赠记录: query_raw_items(...)[id:862263] = Record number of downloads and donations for LibreOffice (219 pts, 62 comments)
- LibreOffice 博客: fetch_url(https://blog.documentfoundation.org/blog/2026/12/07/record-number-of-downloads-and-donations-for-libreoffice/) = 2026-09下载>4.5M，10-11月>5.5M接近6M；近6个月周均>1M下载；环比+45.6%（2026-09~11 vs 06~08），同比+61.6%（2026-09~11 vs 2025同期）；捐赠交易数9-10月破纪录
- NemesIIS: query_raw_items(...)[id:862645] = NemesIIS: Pre-Authentication Remote Code Execution in Microsoft IIS and ASP.NET (20 pts, 2 comments)
- NemesIIS 正文: fetch_url(https://www.slcyber.io/research/nemesiis) = Searchlight Cyber团队借助OpenAI Daybreak模型辅助发现；影响IIS+ASP.NET Framework默认配置；预认证、单HTTP请求、逻辑漏洞（非内存破坏）
- Anthropic crypto safeguards: query_raw_items(...)[id:862531] = Updates to our Usage Policy and cyber safeguards for cryptanalysis (21 pts, 8 comments)
- Anthropic crypto safeguards 正文: fetch_url(https://claude.com/changelog/cyber-safeguards-cryptanalysis) = 2026-12-08更新；禁止用于开发突破广泛部署密码学的新/改进方法；护栏覆盖Opus 5.5/Fable 5.2/Mythos 5.2；预计影响Opus<0.006%会话
- Niantic Vega: query_raw_items(...)[id:862523] = Vega (33 pts, 5 comments)
- Vega 正文: fetch_url(https://www.nianticspatial.com/blog/vega) = Niantic Spatial发布物理AI基础模型；宣称重建速度较前SOTA快15x；1分钟360视频1分钟重建，25英亩无人机测绘<2分钟
- Meta Muse Ember 1.1: query_raw_items(...)[id:862261] = Muse Ember 1.1: Pushing the Intelligence-Efficiency Frontier (20 pts, 2 comments)
- Muse Ember 1.1 正文: fetch_url(https://research.meta.ai/blog/muse-ember-1-1) = 相比Ember 1.0更强、每任务成本约降一半；256K上下文下生成token成本接近Ember 1.0在48K时；缓存输入读价降50%，新输入/输出降30%，取消长上下文溢价
- Ask HN I'm burned out: query_raw_items(...)[id:862199] = Ask HN: I'm Burned Out (133 pts, 64 comments; HN条目显示▲584/💬314)
- Ask HN burnout 评论页: fetch_url(https://news.ycombinator.com/item?id=50808749) = 高赞评论强调工作与身份边界、控制工作时间盒子

- OpenRouter State of AI 2026 关键指标（250T tokens/周, 2025-12-01 5.4T; agentic占比79% vs 19%; agentic请求86,200 tokens vs human 3,500; 开源权重周份额73%/78%; 闭源拿走近3/4支出; 2026-01~11月中旬付费tokens +52x, 支出+8.4x, 每token均价-84%）: fetch_url(https://openrouter.ai/state-of-ai/2026) = 页面正文摘录；query_raw_items(source='hackernews', published_after='2026-12-08T00:00:00Z', published_before='2026-12-09T00:00:00Z', min_points>=20)[id:862396]
- Anthropic cryptanalysis 护栏（2026-12-08；禁止开发突破广泛部署密码学的新/改进方法；已上线 Opus 5.5/Fable 5.2/Mythos 5.2；预计影响Opus <0.006%会话；允许加密工程常规工作）: fetch_url(https://claude.com/changelog/cyber-safeguards-cryptanalysis) = changelog正文；query_raw_items(...)[id:862531]
- Anthropic cryptanalysis 政策相关新闻/讨论: query_raw_items(...)[id:862690], [id:862710], [id:862577], [id:862644]
- Meta Muse Ember 1.1（约半成本/任务；256K上下文每生成token成本接近Ember 1.0在48K；缓存输入读价-50%，新输入/输出-30%，取消长上下文溢价；AA Intelligence 40.8/$0.077 vs Ember 1.0 36.1/$0.136）: fetch_url(https://research.meta.ai/blog/muse-ember-1-1) = 页面正文摘录；query_raw_items(...)[id:862261]
- Niantic Spatial Vega（现实世界基础模型；标准输入重建速度较前SOTA快15x；1分钟360°视频~1分钟重建；25英亩无人机测绘~2分钟）: query_raw_items(...)[id:862523]
- Coding agent 可靠性/过程记录失败案例: fetch_url(https://deepsense.ai/blog/harness-engineering-for-coding-agents-9-patterns-for-more-reliable-ai-assisted-development/) = 文章标题/主题摘录；query_raw_items(...)[id:861552]
- HashiCorp CI 入侵披露（HCSEC-2026-64，2026-12-05发现未授权活动，调查中）: query_raw_items(...)[id:861570]
- Zoom 自研视频编解码器零日RCE研究: query_raw_items(...)[id:859491]
- NemesIIS（IIS/ASP.NET预认证RCE，默认配置）: query_raw_items(...)[id:862645]
- LibreOffice 下载/捐赠创新高: query_raw_items(...)[id:862263], [id:862200]
- Cloudflare CLI (cf) 1.0 GA: query_raw_items(...)[id:862929]
- Ask HN: I'm Burned Out（agentic coding 采用摩擦）: query_raw_items(...)[id:862199]

- OpenRouter State of AI 2026 代理流量/成本数据: fetch_url(https://openrouter.ai/state-of-ai/2026) = 2026-11 最后一整周 250T tokens；agentic API keys token 占比 2025-12 19%→2026-11 79%；agentic 请求均值 86,200 tokens vs 人类 3,500 tokens；开源权重周 token 份额 2026-11-09 73%（11-23 周 78%）；2026-01~11月中旬付费 tokens +52x、支出 +8.4x、每 token 均价 -84%
- HashiCorp CI 入侵公告: fetch_url(https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844) = 2026-12-05 发现未授权活动；截至公告未发现已发布产品被篡改；Signore1 签名密钥未见泄露证据；2026-12-04~12-08 签名活动未见未授权成功记录
- Zoom 零日 RCE 分析: fetch_url(https://mrbruh.com/zoom/) = 作者称 60-70 小时逆向 zlt.dll 自研 H.264 编解码器，定位 SPS/SEI 解码链路漏洞路径；文中未见补丁时间线
- LibreOffice 下载/捐赠: fetch_url(https://blog.documentfoundation.org/blog/2026/12/07/record-number-of-downloads-and-donations-for-libreoffice/) = 2026-09 下载>450万，10-11月>550万接近600万；近6个月周均>100万；环比+45.6%（2026-09~11 vs 06~08），同比+61.6%；9-10月捐赠交易数创新高
- NemesIIS 预认证 RCE: fetch_url(https://www.slcyber.io/research/nemesiis) = 影响 IIS/ASP.NET Framework；默认配置下单 HTTP 请求可触发；预认证逻辑漏洞；OpenAI Daybreak 模型辅助发现
- Anthropic cryptanalysis 护栏: fetch_url(https://claude.com/changelog/cyber-safeguards-cryptanalysis) = 2026-12-08 更新；禁止用于突破广泛部署密码学新方法/改进方法；已在 Opus 5.5/Fable 5.2/Mythos 5.2 上线；预计影响 Opus <0.006% 会话
- Niantic Spatial Vega: fetch_url(https://www.nianticspatial.com/blog/vega) = 现实世界基础模型；标准输入重建速度较此前 SOTA 快15倍；1分钟360°视频可1分钟内重建；25英亩无人机测绘2分钟完成
- Meta Muse Ember 1.1: fetch_url(https://research.meta.ai/blog/muse-ember-1-1) = Ember 1.1(max) 40.8分/$0.077每任务 vs Ember 1.0(max) 36.1/$0.136；256K上下文每生成token成本接近旧版48K；缓存输入读取价-50%，新输入/输出-30%
- Cloudflare CLI GA: fetch_url(https://developers.cloudflare.com/changelog/post/2026-12-08-general-availability/) = 2026-12-08 发布 cf CLI 1.0 GA（正文抓取有限）
- HN 元数据（窗口 2026-12-08T00:00:00Z~2026-12-09T00:00:00Z）: query_raw_items(source='hackernews', min_points=20, published_after='2026-12-08T00:00:00Z', published_before='2026-12-09T00:00:00Z')[id:861570] = HashiCorp Has Been Breached（▲704 💬302）
- HN 元数据: query_raw_items(...)[id:862522] = Senators at Jensen Huang's Hearing Got $1.2M in Anthropic-Related Donations（▲491 💬224）
- HN 元数据: query_raw_items(...)[id:859491] = Finding a zero-day RCE in Zoom's custom video codec（▲315 💬57）
- HN 元数据: query_raw_items(...)[id:862199] = Ask HN: I'm Burned Out（▲584 💬314）
- HN 元数据: query_raw_items(...)[id:862531] = Updates to our Usage Policy and cyber safeguards for cryptanalysis（▲39 💬18）
- HN 元数据: query_raw_items(...)[id:861552] = Asked coding agents to record the problems while working, they recorded nothing（▲48 💬20）
- HN 元数据: query_raw_items(...)[id:862265] = Nano Banana 3（▲228 💬105）
- HN 元数据: query_raw_items(...)[id:862261] = Muse Ember 1.1（▲25 💬2）


- HN窗口核验(2026-12-08T00:00:00Z~2026-12-09T00:00:00Z, min_points>=20): query_raw_items(source='hackernews', published_after='2026-12-08T00:00:00Z', published_before='2026-12-09T00:00:00Z', min_points=20) = 54条；用于交叉审查覆盖度（OpenRouter/HashiCorp/Zoom/LibreOffice/NemesIIS/Anthropic cryptanalysis/Vega/Muse Ember/Cloudflare CLI/Ask HN burnout 等条目存在性确认）
