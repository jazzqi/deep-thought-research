# reference.md（2026-12-09 HN 书摘）

## 数据来源
- query_raw_items(source='hackernews', min_points=20, published_after='2026-12-09T00:00:00Z', published_before='2026-12-10T00:00:00Z', limit=200) = 48 条返回（含重复/同题多条）；用于 Top10 与候选筛选
- query_raw_items(source='hackernews', min_points=20, window 2026-12-09 UTC) [id:867214] = OpenAI “How much water and electricity does AI use?” (Points 64, Comments 59, 2026-12-09T21:02:22Z)
- query_raw_items(source='hackernews', min_points=20, window 2026-12-09 UTC) [id:866529] = HashiCorp HCSEC-2026-64 HCP Terraform unauthorized access (Points 34, Comments 1, 2026-12-09T17:01:47Z)
- query_raw_items(source='hackernews', min_points=20, window 2026-12-09 UTC) [id:866276] = HashiCorp status incident (Points 22, Comments 2, 2026-12-09T16:22:52Z)
- query_raw_items(source='hackernews', min_points=20, window 2026-12-09 UTC) [id:866133] = Hetzner threatened to lock out BetterStack (Points 20, Comments 7, 2026-12-09T15:41:11Z)
- query_raw_items(source='hackernews', min_points=20, window 2026-12-09 UTC) [id:863541] = Anneal – Formal verification for Rust programs in Lean 4 (Points 27, Comments 5, 2026-12-09T03:30:24Z)
- query_raw_items(source='hackernews', min_points=20, window 2026-12-09 UTC) [id:864167] = Intel 8087 chip logarithm algorithms (Points 23, Comments 2, 2026-12-09T06:28:47Z)
- query_raw_items(source='hackernews', min_points=20, window 2026-12-09 UTC) [id:864162] = Building a networking switch ASIC chip (Points 22, Comments 0, 2026-12-09T03:59:54Z)
- query_raw_items(source='hackernews', min_points=20, window 2026-12-09 UTC) [id:867044] = GPUI Has Its Own Repository (Points 27, Comments 9, 2026-12-09T19:05:35Z)
- query_raw_items(source='hackernews', min_points=20, window 2026-12-09 UTC) [id:866700] = Kimi K3.1 Pro performs comparably to Claude Mythos 5 on our new cyber ranges (Points 20, Comments 0, 2026-12-09T18:24:12Z)
- query_raw_items(source='hackernews', min_points=20, window 2026-12-09 UTC) [id:867127] = Google Says 13 Quantum Computers Could Crack a Bitcoin Key in 21 Seconds (Points 26, Comments 14, 2026-12-09T21:04:49Z)
- query_raw_items(source='hackernews', min_points=20, window 2026-12-09 UTC) [id:866005] = Why are we taking AI executives seriously? (Points 209显示/元数据Points未在正文重复字段；HN条目ID 50822944, Comments 104, 2026-12-09T14:23:33Z)
- query_raw_items(source='hackernews', min_points=20, window 2026-12-09 UTC) [id:866958] = LibreOffice downloads and donations surge as Europe grows wary of US tech (Points 33, Comments 9, 2026-12-09T19:55:07Z)
- query_raw_items(source='hackernews', min_points=20, window 2026-12-09 UTC) [id:867215] = Backblaze customer found tracking pixel sent user file names to LinkedIn (Points 34, Comments 1, 2026-12-09T21:12:15Z)

## 正文抓取
- fetch_url(https://openai.com/index/how-much-water-and-electricity-does-ai-use/) = 抓取成功（OpenAI 2026-12-09 报告页，含中位/均值/90分位电力/水/排放数据）
- fetch_url(https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-9-2026/78844) = 抓取成功（HCSEC-2026-64，含12/7发布、12/9更新、HCP Terraform未授权访问、服务暂停、自管产品不受影响）
- fetch_url(https://github.com/google/anneal) = 抓取成功（Google Anneal README：Rust形式化验证到Lean 4，alpha质量）
- fetch_url(http://www.righto.com/2026/12/intel-8087-logarithm-microcode.html) = 抓取成功（Ken Shirriff：8087对数微码、CORDIC+有理多项式、Briggs历史）
- fetch_url(https://essenceia.github.io/projects/expresso/) = 抓取成功（4天设计全ASIC以太网交换芯片，wafer.space/GF180nm）
- fetch_url(https://zed.dev/blog/gpui-own-repository) = 抓取成功（GPUI独立仓库，Apache 2.0，crates.io发布）
- fetch_url(https://betterstack.com/blog/hetzner-locks-our-servers/) = 抓取成功（BetterStack称Hetzner威胁锁服，促使其自建云）
- fetch_url(https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges) = 抓取成功（AISI：Kimi K3.1 Pro在新网络靶场与Claude Mythos 5相当；开权重；未拒绝任务）
- fetch_url(https://decrypt.co/384889/google-13-quantum-computers-crack-bitcoin-21-seconds) = 抓取成功（Google Quantum AI/KTH论文理论估算：13台量子机联网21秒恢复Bitcoin私钥；硬件不存在）
- fetch_url(https://www.theguardian.com/us-news/2026/dec/08/iran-war-navy-suicides) = 抓取成功（美国海军确认伊朗战争期间14名水手自杀、124次自杀未遂）
- fetch_url(https://www.theregister.com/software/2026/12/08/libreoffice-downloads-and-donations-surge-as-europe-grows-wary-of-us-tech/5315394) = 抓取成功（页面标题/片段确认LibreOffice下载与捐赠增长）
- fetch_url(https://arstechnica.com/information-technology/2026/12/backblaze-customer-found-a-tracking-pixel-that-sent-user-file-names-to-linkedin/) = 抓取失败（HTTP 405），摘要基于HN条目元数据与标题，不虚构正文细节

## 去重/筛选说明
- GameStop比特币出售同题重复：[id:863043] 与 [id:863156]，Top10仅保留分更高条目。
- HashiCorp事件同题多条：[id:866529]/[id:866276]/[id:866360]/[id:866224?no] 实际为866529/866276/866360等，正文合并为1条事件解读。
- 未入选示例：纯政治/低技术信息密度条目、标题党嫌疑条目、未抓到正文且元数据不足以支撑摘要的条目。

- HN 2026-12-09 UTC窗口 Top条目: query_raw_items(source='hackernews', min_points>=20, published_after='2026-12-09T00:00:00Z', published_before='2026-12-10T00:00:00Z') = 50 items (top: Anneal id:863541 ▲626, Kodak microfilm id:863977 ▲453, GameStop BTC id:863043 ▲297)
- HN 2026-12-08 UTC窗口 Top条目: query_raw_items(source='hackernews', min_points>=20, published_after='2026-12-08T00:00:00Z', published_before='2026-12-09T00:00:00Z') = 30 items (top: Ten years ago id:860697 ▲1512, Nano Banana 3 id:862265 ▲1278, Ask HN burned out id:862199 ▲1094)
- Anneal仓库说明: fetch_url(https://github.com/google/anneal) = Google开源Rust形式化验证器，Lean 4证明，alpha阶段
- HashiCorp安全通告: fetch_url(https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-9-2026/78844) = 2026-12-07发布/2026-12-09更新，HCP Terraform未授权访问，服务暂停
- Kodak新闻稿: fetch_url(https://www.kodak.com/en/company/press-release/kodak-revives-microfilm-for-long-term-records-preservation/) = 2027年起通过Genus全球发售微缩胶片产品，寿命500年
- AISI博客: fetch_url(https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges) = Kimi K3.1 Pro在新网络靶场与Claude Mythos 5相当，2026-12-08发布
- Soghoian文章: fetch_url(https://soghoian.net/blog/internet-needs-new-locks/) = 2026-12-09更新，NSA推动PQC迁移但算法选择存疑
- Expresso项目: fetch_url(https://essenceia.github.io/projects/expresso/) = 4天solo ASIC tapeout，100Mbps以太网交换机开源
- Theta项目: fetch_url(https://weightspacelabs.ai/theta/) = 3B参数权重空间基础模型，训练于5万开源模型
- HN评论页: fetch_url(https://news.ycombinator.com/item?id=50818064) = Anneal作者joshlf_回应规范驱动开发与规格意图对齐难题
- HN评论页: fetch_url(https://news.ycombinator.com/item?id=50825254) = HashiCorp事件下客户抱怨无法apply/无法访问state与审计日志
- HN评论页: fetch_url(https://news.ycombinator.com/item?id=50826435) = Kimi/AISI帖讨论AI武器化与核类比局限
- HN评论页: fetch_url(https://news.ycombinator.com/item?id=50826306) = Soghoian帖讨论secp256k1作为canary与迁移激励
- HN评论页: fetch_url(https://news.ycombinator.com/item?id=50822944) = AI高管监管言论讨论监管俘获/真实风险/营销动机

- Anneal – Formal verification for Rust programs in Lean 4: query_raw_items(source='hackernews', keyword='Anneal')[id:863541] = HN条目 ▲626/💬187 (Points:27 #Comments:5)；URL https://github.com/google/anneal
- HashiCorp HCSEC-2026-64 HCP Terraform 未授权访问: query_raw_items(source='hackernews', keyword='HashiCorp CI')[id:866529] = HN条目 ▲93/💬20 (Points:34 #Comments:1)；URL https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-9-2026/78844
- Kimi K3.1 Pro performs comparably to Claude Mythos 5 on AISI cyber ranges: query_raw_items(source='hackernews', keyword='Kimi K3.1')[id:866700] = HN条目 ▲57/💬21 (Points:20 #Comments:0)；URL https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges
- OpenAI How much water and electricity does AI use?: query_raw_items(source='hackernews', keyword='HashiCorp CI')[id:867214] = HN条目 ▲64/💬59 (Points:64 #Comments:56)；URL https://openai.com/index/how-much-water-and-electricity-does-ai-use/
- Why are we taking AI executives seriously? (HN讨论): query_raw_items(source='hackernews', keyword='HashiCorp CI')[id:866005] = HN条目 ▲209/💬104 (Points:21 #Comments:18 meta)；URL https://news.ycombinator.com/item?id=50822944
- Anneal HN评论核验: fetch_url(url='https://news.ycombinator.com/item?id=50818064') = 作者 joshlf_ 评论“Now that proofs are ~free...”确认规格意图是核心难点
- HashiCorp HN评论核验: fetch_url(url='https://news.ycombinator.com/item?id=50825254') = 作者 peterldowns 评论确认无法执行 apply/无法访问审计日志与state
- AISI Kimi K3.1 Pro正文核验: fetch_url(url='https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges') = 确认Kimi K3.1 Pro(2026-10发布/11开放权重)与Claude Mythos 5(2026-06)在新cyber ranges表现相当；未完成最难range；未拒绝任务
- Kimi AISI HN讨论核验: fetch_url(url='https://news.ycombinator.com/item?id=50826435') = 线程存在，讨论聚焦攻防能力扩散与武器化风险
- OpenAI水电 HN讨论核验: fetch_url(url='https://news.ycombinator.com/item?id=50828791') = 线程存在，讨论聚焦归因口径（平均vs边际）与局地影响

- HashiCorp CI系统被入侵（2026-12-08 UTC窗口）: query_raw_items(source="hackernews", min_points>=20, published_after="2026-12-08T00:00:00Z", published_before="2026-12-09T00:00:00Z")[id:861570] = ▲704/💬302
- Zoom自研视频编解码器零日RCE（2026-12-08 UTC窗口）: query_raw_items(source="hackernews", min_points>=20, published_after="2026-12-08T00:00:00Z", published_before="2026-12-09T00:00:00Z")[id:859491] = ▲296/💬49
- LibreOffice下载与捐赠创新高（2026-12-08 UTC窗口）: query_raw_items(source="hackernews", min_points>=20, published_after="2026-12-08T00:00:00Z", published_before="2026-12-09T00:00:00Z")[id:862263] = ▲248/💬66
- CNAS《Sovereign Agents: The Pathway to Irreversible Loss of Control》（2026-12-07 UTC窗口）: query_raw_items(source="hackernews", min_points>=20, published_after="2026-12-07T00:00:00Z", published_before="2026-12-08T00:00:00Z")[id:855303] = ▲148/💬122
- ECC/P-256叙事簇（2026-12-04 UTC窗口）: query_raw_items(source="hackernews", keyword="P-256 ECC")[id:851403] = ▲975/💬658
- ECC/P-256叙事簇（2026-12-04 UTC窗口）: query_raw_items(source="hackernews", keyword="P-256 ECC")[id:851906] = ▲495/💬219
- ECC/P-256叙事簇（2026-12-04 UTC窗口）: query_raw_items(source="hackernews", keyword="P-256 ECC")[id:852016] = ▲340/💬117
- ECC/P-256叙事簇（2026-12-04 UTC窗口）: query_raw_items(source="hackernews", keyword="P-256 ECC")[id:850058] = ▲364/💬79
- ECC/P-256叙事簇（2026-12-04 UTC窗口）: query_raw_items(source="hackernews", keyword="P-256 ECC")[id:850905] = ▲332/💬170

- HN Anneal 条目(2026-12-09 UTC窗口, id:863541, 735分/206评论): query_raw_items(source=hackernews,min_points=80) = 上下文确认；原文核验 fetch_url(https://github.com/google/anneal)
- HashiCorp HCSEC-2026-64 公告(2026-12-07发布/2026-12-09更新): fetch_url(https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-9-2026/78844) = HCP Terraform 未授权访问，服务暂停；自管产品/已发布制品验证未受影响
- AISI Kimi K3.1 Pro vs Claude Mythos 5 评测(2026-12-08): fetch_url(https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges) = 开源权重模型在新网络靶场达 Mythos 5 同级；未拒绝任务；最难靶场未完成
- NSA PQC 迁移评论文(2026-12-09): fetch_url(https://soghoian.net/blog/internet-needs-new-locks/) = NSA 2026-12-02 建议立即迁移PQC；OpenAI/Anthropic确认发现弱点但未公开算法
- OpenAI AI用水用电口径(2026-12-09): fetch_url(https://openai.com/index/how-much-water-and-electricity-does-ai-use/) = 基于2026-07真实请求；中位0.33Wh/0.002mL数据中心水；90分位2.7Wh/1.0mL
- HN 讨论“Why are we taking AI executives seriously?”: fetch_url(https://news.ycombinator.com/item?id=50822944) = 700分/666评论；主线争论监管俘获vs真实担忧vs营销
