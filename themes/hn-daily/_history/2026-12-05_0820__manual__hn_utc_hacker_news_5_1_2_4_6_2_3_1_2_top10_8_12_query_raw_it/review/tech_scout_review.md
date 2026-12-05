## 审查结论（tech_scout / 早期技术信号视角）

### 🚫 blocker
- **头条“PQC 迁移实操潮”集群证据不可溯源（正文缺条目）**：第 1 条摘要声称“HN 同窗还出现 P-256 ‘已被破’传闻、SSH/PGP 密钥升级指南、GitHub SSH PQC 配置与 PQC 检测工具等多条跟进帖”，但正文只给了 `an.dywa.ng` 一篇原文链接；未把关键跟进帖作为可溯源条目列出（无标题/链接/摘要/ID）。同窗可核验条目至少包括：[#852016 How to find and upgrade SSH and PGP keys using P‑256, ED25519, and Curve25519](https://news.ycombinator.com/item?id=50767789)（43pts/26c）、[#852083 Post-Quantum GitHub SSH](https://news.ycombinator.com/item?id=50767154)（23pts/9c）、[#851906 Bruce Schneier: I just heard from a reliable source that ECC P-256 was broken](https://news.ycombinator.com/item?id=50767100)（46pts/9c）、[#848647 The post-quantum right answers for December 2026](https://news.ycombinator.com/item?id=50754649)（48pts/18c）、[#849053 Keeping HTTPS Connections Safe in Chrome](https://news.ycombinator.com/item?id=50756729)（473pts/247c，Top10 级别且与 PQC/HTTPS 迁移直接相关）。当前写法让“实操潮”结论缺少一手落点，读者无法核验。

### ⚠️ concern
- **技术雷达漏掉高信号新工具/新基础设施条目（早期信号覆盖不足）**：雷达仅 2 条且第 10 条与第 3 条重复（同一 Wax 链接），实际有效雷达只有 Got PQC。建议替换/补入同窗可溯源工具信号：
  - [#852109 Show HN: AI tools that run in browser via WebGPU with no uploads](https://news.ycombinator.com/item?id=50766296)（Show HN，本地/浏览器推理、隐私与离线场景，AI infra/开发者生态方向）
  - [#848821 Certificate Transparency Search: All CT Logs, Free JSON API](https://news.ycombinator.com/item?id=50754944)（新工具/开发者基础设施）
  - [#848823 Memtest86 v9.10 adds NUMA support for multi-socket servers](https://news.ycombinator.com/item?id=50756380)（版本发布，infra/硬件运维信号）
  - [#849979 Is my website post-quantum?](https://news.ycombinator.com/item?id=50754468)（PQC 检测工具，与 Got PQC 形成产品化簇）
- **AI infra/系统方向被低估**：窗口内有明显开发者/infra 信号未入选正文：[#850216 An OS with no threads: The Actor Model](https://news.ycombinator.com/item?id=50758542)（237pts/120c，系统架构实验）、[#850058 How I almost found the eMudhra d=4 Private Key](https://news.ycombinator.com/item?id=50758376)（341pts/68c，密码工程/信任基础设施实战，且与当天 crypto trust 主线强相关）。若版面有限，至少应在雷达或 Big Picture 中挂名并给链接。
- **“评论摘录”大量占位，削弱可溯源性**：第 3/4/5/6/7/8/9/10/11/12 条均为“未能抓取评论（本轮未抓取该帖评论页）”。虽非“无摘要/无原文链接”，但不符合“每条有真实评论摘录可溯源”的预期。建议二选一：补抓 1 条真实 HN 评论（含作者+链接）；或将字段改为“评论状态：未抓取（待补）”并避免伪装成摘录，优先补 Top10/头条相关条目。
- **头条评论归属可能不严谨**：第 1 条写“（作者 mlmonkey，https://news.ycombinator.com/item?id=50762585）”，但该链接是帖子页而非具体评论 permalink；`mlmonkey` 若是评论者而非“作者”，表述应改为“评论者 mlmonkey”。建议核对并改为评论 permalink（`item?id=...` 的具体 comment id）以免误署。
- **Qwen 条目证据粒度可再实一点**：第 2 条给了模型卡指标，但“HN 评论集中在本地推理体验…”只引用 1 条评论且未体现“集中”分布（如吞吐/显存/指令遵循的正反例）。建议补 1 条反例评论 permalink，或收敛措辞为“有用户报告…”。

### 🔧 nit
- **第 10 条与第 3 条重复**：同一 Wax 文章重复入选，挤占雷达位。应删除重复，换成上述漏选工具/Show HN。
- **“数据速览”为空占位**：`（由代码渲染，勿手写）` 下无内容，发布前应由渲染器填充或移除占位说明，避免成品页显得未完成。
- **个别元信息可更精确**：第 1 条写“HN 评论集中在…”但未给该帖 HN 链接（正文只给原文链接）；建议在原文行旁补 HN 讨论链接 `https://news.ycombinator.com/item?id=50762585`（第 2 条同理补 `id=50755448`），提升一键溯源。
- **中文表达整体自然、克制**：无 emoji 堆砌，格式统一；“可跑性/可运维性/可回滚性”表述清楚，可保留。

### ✅ pass
- **事实边界把握较好**：P-256/ECC 头条明确标注“证据未闭合/非公开破译证明/可执行动作是盘点与迁移”，没有把传闻写成既成事实；Qwen 条目区分了“工程可用性提升”与“能力跃迁”，并保留了指令遵循边界。
- **核心条目摘要与原文链接完整**：第 1-9、11-12 条均有原文链接与具体摘要（含关键数字/机制：Qwen 评测与上下文、Weavon 99.93%/9.26MB/15.3x–49.7x、Anthropic loss/ECI/<1e26 FLOPs、GCP $76K/10h 延迟等）。
- **主线选择符合当天窗口**：P-256/PQC、Qwen4-35B-A3B、Anthropic pacing、GCP 成本护栏、Wasm/文档工具链均为 2026-12-04 窗口真实高信号，Big Picture 归纳连贯。
- **reference.md 有窗口与 ID 记录**：已记录主要条目 ID 与抓取来源，便于复核（但正文仍需把关键集群条目显式落到读者可见处）。