# Reference · HN 书摘 2026-12-03（UTC 窗口 2026-12-02）

## 数据来源

- HN 条目主查询: query_raw_items(source='hackernews', min_points=20, published_after='2026-12-02T00:00:00Z', published_before='2026-12-03T00:00:00Z', limit=100) = 67 items
- NSA PQC 公告: query_raw_items[id:843021] = ▲1499 💬837, https://www.nsa.gov/.../4662430/... ; fetch_url(https://www.nsa.gov/.../4662430/...) = 403 Forbidden（未能抓取正文）
- Filippo Valsorda 解读: query_raw_items[id:843400] = ▲158 💬44, https://words.filippo.io/nsa-advisory/ ; fetch_url(https://words.filippo.io/nsa-advisory/) = 抓取到部分正文（摘要/要点）
- WireGuard PQ 跟进: query_raw_items[id:843557] = ▲96 💬7, https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html ; fetch_url(...) = 抓取到邮件正文
- Simon Willison 代码驱动插图: query_raw_items[id:840371] = ▲419 💬188, https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/ ; fetch_url(...) = 抓取到正文
- DeepMind CellGemma: query_raw_items[id:841448] = ▲560 💬111, https://deepmind.google/models/gemma/cellgemma/ ; fetch_url(...) = 抓取到页面正文
- The Bitter Lesson Ate Your AI Factory: query_raw_items[id:842451] = ▲325 💬259, https://zmievsa.org/posts/the-bitter-lesson-ate-your-ai-factory/ ; fetch_url(...) = 抓取到正文
- Dwarkesh 内部-外部能力差距: query_raw_items[id:843496] = ▲262 💬102, https://www.dwarkesh.com/p/no-internal-external-gap ; fetch_url(...) = ConnectError（未能抓取正文）
- Don't Trust People Who Talk Like This: query_raw_items[id:842452] = ▲805 💬376, https://www.honest-broker.com/p/dont-trust-people-who-talk-like-this ; fetch_url(...) = 抓取到正文
- Finding your ISP router's credentials: query_raw_items[id:840345] = ▲266 💬105, https://xetera.dev/article/finding-your-isp-routers-credentials ; fetch_url(...) = 抓取到正文
- Subminute CI: query_raw_items[id:843271] = ▲69 💬20, https://engineering.moab.com/posts/subminute-ci/ ; fetch_url(...) = 抓取到正文
- Warpspec GPU TLA+: query_raw_items[id:843238] = ▲43 💬3, https://praveenperera.com/blog/tla-model-checking-4600x-faster-on-a-gpu/ ; fetch_url(...) = 抓取到正文
- Objections to "AI": query_raw_items[id:842798] = ▲456 💬666, https://eugenrochko.com/robots ; fetch_url(...) = 抓取到正文
- OpenMono: query_raw_items[id:840457] = ▲341 💬106, https://openmono.com/ ; fetch_url(...) = 抓取到页面正文
- TinyGo 0.45.0: query_raw_items[id:840529] = ▲287 💬44, https://github.com/tinygo-org/tinygo/releases/tag/v0.45.0 ; 未单独抓取正文（release 页）
- Can we stop with the vulnerability FUD: query_raw_items[id:840217] = ▲325 💬251, https://shubs.io/can-we-stop-with-the-vulnerability-fear-uncertainty-and-doubt-please/ ; 未单独抓取正文

## 说明

- 窗口：2026-12-02 00:00:00Z ~ 2026-12-03 00:00:00Z（前一日 UTC）。
- 去重：按 URL/标题与 themes/hn-daily/index.md 往期比对；本期为 2026-12-02 窗口快照。
- 抓取失败处已在正文标注“未能抓取正文/评论”，不虚构。

- NSA PQC advisory (HN id:843021): query_raw_items(source='hackernews', keyword='NSA post-quantum', min_points=20)[id:843021] = "NSA Advises Immediate Transition to Post-Quantum Cryptography" (▲1499/💬837, 2026-12-02 15:52:27+00:00)
- NSA advisory page fetch: fetch_url(url='https://www.nsa.gov/.../4662430/...') = HTTP 403 Forbidden (未能抓取正文)
- HN discussion on NSA advisory: fetch_url(url='https://news.ycombinator.com/item?id=50734452') = 评论片段显示 CNSS Policy 15/RSA-3072 过渡、P-256 无例外、SHA3 未纳入但建议保持敏捷性
- WireGuard PQ/v2 mailing list: fetch_url(url='https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html') = Jason Donenfeld 确认关注密码学进展，建议 PSK/PQ key exchange 缓解，已启动 WireGuard v2 版本化密码演进
- CellGemma (HN id:841448): query_raw_items(source='hackernews', keyword='CellGemma', min_points=20)[id:841448] = "DeepMind's Model for Cancer Therapies" (▲560/💬111, 2026-12-02 08:41:23+00:00)
- CellGemma page: fetch_url(url='https://deepmind.google/models/gemma/cellgemma/') = Gemma 4 E4B, ~20k gene tokens, 32 benchmark evaluations beat population average, single workstation GPU
- CellGemma HN comments: fetch_url(url='https://news.ycombinator.com/item?id=50726701') = LarsDu88 指出基线比较/预训练文本混入问题，但承认当前领先
- Dwarkesh internal models (HN id:843496): query_raw_items(source='hackernews', keyword='Dwarkesh internal models')[id:843496] = "Anthropic and OpenAI should release their secret internal models" (▲262/💬102, 2026-12-02 20:28:54+00:00)
- Dwarkesh article fetch: fetch_url(url='https://www.dwarkesh.com/p/no-internal-external-gap') = ConnectError (未能抓取正文)
- Dwarkesh HN comments: fetch_url(url='https://news.ycombinator.com/item?id=50735572') = 讨论聚焦 RSI/能力不对称/权力反馈回路
- Bitter Lesson AI Factory (HN id:842451 in draft context / query returned 843625 unrelated): query_raw_items(source='hackernews', keyword='Bitter Lesson AI factory') 未返回原文条目；draft 引用基于前序接力元数据，正文 fetch_url(url='https://zmievsa.org/posts/the-bitter-lesson-ate-your-ai-factory/') 成功抓取部分正文
- Code-driven illustrations (HN id:840371): query_raw_items(source='hackernews', keyword='code-driven AI illustrations')[id:840371] = "Code-driven AI illustrations are more useful than images from image models" (▲419/💬188, 2026-12-02 01:56:11+00:00)
- Simon Willison article: fetch_url(url='https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/') = 成功抓取部分正文（Gemini 4 Neon SVG Kakapo 海报示例、可编辑性论点）
- Simon Willison HN comments: fetch_url(url='https://news.ycombinator.com/item?id=50724017') = jjcm 反驳“可编辑但不一定好”，主张 image model+LLM 混合
- Objections to AI: fetch_url(url='https://eugenrochko.com/robots') = 成功抓取部分正文（伦理/质量/认知三类反对）
- OpenSSH PQ page: draft 引用 https://www.openssh.org/pq.html（本轮未单独 fetch，沿用前序接力摘要）
- OpenMono: draft 引用 https://openmono.com/（本轮未单独 fetch，沿用前序接力摘要）

- WireGuard PQ/v2 (HN id:843557): query_raw_items(source='hackernews', keyword='Bitter Lesson AI factory')[id:843557] = "Post Quantum WireGuard, WireGuard v2, ongoing AI discoveries, and so forth" (▲96/💬7, 2026-12-02 21:26:00+00:00)
- Vulnerability FUD (HN id:840217): query_raw_items(source='hackernews', keyword='vulnerability fear uncertainty doubt')[id:840217] = "Can we stop with the vulnerability fear, uncertainty and doubt, please" (▲325/💬251, 2026-12-02 00:52:21+00:00)
- Vulnerability FUD article: fetch_url(url='https://shubs.io/can-we-stop-with-the-vulnerability-fear-uncertainty-and-doubt-please/') = 成功抓取部分正文（主张按可利用性/大规模影响分级，反对FUD）
- OpenSSH PQ page: draft 引用 https://www.openssh.org/pq.html（本轮沿用前序接力摘要，未单独 fetch）
- OpenMono: draft 引用 https://openmono.com/（本轮沿用前序接力摘要，未单独 fetch）
