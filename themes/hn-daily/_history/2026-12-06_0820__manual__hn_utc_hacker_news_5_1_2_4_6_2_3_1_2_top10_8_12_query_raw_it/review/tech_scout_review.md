## 审查结论（tech_scout / 早期技术信号视角）

审查范围：已用 `ReadThemeDocsTool` 读完 `drafts/current.md` 全文（12892 chars）与 `reference.md` 全文；并独立用 `query_raw_items(source='hackernews', min_points=20, 2026-12-05T00:00:00Z~2026-12-06T00:00:00Z)` 复核当日窗口（66 条）。已将漏收候选追加到 `reference.md`，并对 4 条漏收高信号条目做了 Rescore（852572/853153/852571/852915，均 P2）。

### 🚫 blocker
- **正文漏收 reference 已核验的高信号安全事件（可溯源断裂）**：`reference.md` 明确写入“incremental patch adds verified high-signal items (attention market manipulation, router supply-chain backdoor, OpenEMR exploitation)”，但正文无对应条目。缺失至少两条：`[id:852915]` 二手 5G 路由器出厂前带 Tailscale 后门（▲185 💬99，https://blog.euhe.eu/posts/second-hand-router-backdoor/，reference 已有 fetch 细节）；`[id:853126]` OpenEMR 被大规模利用（▲115 💬40，https://www.vulncheck.com/blog/openemr-under-siege，reference 已有 1,053 attacks/8 CVEs 细节）。这会让读者无法从正文追溯“供应链后门/医疗系统在野利用”两条真实风险信号。
- **Top9 工具信号缺失，技术雷达不完整**：`[id:852572]` BetterSPICE（▲236 💬89，https://bspicesim.com/）是当日 Top9 且属于开源 EDA/SPICE 仿真器（硬件设计工具链/开发者生态），正文完全未收录；当前“技术雷达”却收了热度更低的条目（如 76 分 PQC secure boot）。对 HN 日报而言，Top10 级工具漏收属于结构性遗漏。

### ⚠️ concern
- **PQC 主线缺少最关键的实操反例帖**：`[id:852571]` “What broke when I enabled PQC for Git and SSH”（▲199 💬78，https://nordlenord.github.io/my-shared-notes/?id=f86ed9e6f4ac17225617717a5a14255f）只在共识里被提及，正文无条目。该帖是“默认值迁移”之外的落地摩擦证据（Git/SSH 实际启用后会坏什么），应与条目 4/12 并列，否则 PQC 叙事偏“宣告/讨论”，缺“实操失败面”。
- **AI infra/开发者生态信号覆盖偏薄**：正文 AI 侧集中在数学宣称/benchmark/FreeHand，但漏了当日明确的 agent 工具链产品信号：`[id:853153]` OpenAI `mcpfs` MCP Filesystem Tools（▲105 💬54，https://github.com/openai/mcpfs）；`[id:853205]` Mistral Vibe coding agent（▲95 💬27，https://mistral.ai/products/vibe/）。这两条比“catpassword/部分治理争议”更贴近 AI infra 与开发者工作流落地，建议至少入技术雷达或数据速览后的“未入选但值得跟踪”。
- **Show HN/新库覆盖不足**：除 microtun-boot 外，窗口内还有可核验的早期工具信号未体现：`[id:853376]` Ibex（C++ engine for Polars/standalone DSL，▲22 💬7，https://ibexlang.org/polars.html）；`[id:853223]` Drop the FFN（TinyStories 列注意力 Transformer 实验仓库，▲23 💬1，https://github.com/jiaminres/drop-the-ffn）。不要求全收，但“技术雷达”应说明筛选口径或补 1-2 条代表性 Show HN/新库。
- **条目 5 事实边界可再收紧**：原文页 403 未核验（已披露）是好的，但摘要首句“加州立法要求企业向客户提供人工客服入口”仍像已核验法条结论。建议改为“据 CalMatters 法案页标题/条目描述（原文 403 未核验细则）+ HN 高共鸣讨论，存在该方向立法信号”，并避免推断适用范围/生效时间。
- **条目 3 评论缺失但未标注降级影响**：写“未能抓取评论”透明，但该条热度很高（▲780 💬403）。建议补一句“评论未抓取，批注仅基于原文与已知政策背景”，避免读者误以为社区态度已被审阅。

### 🔧 nit
- **热度口径混用**：Big Picture 写“加州强制人工客服法案（HN 实时 636 分/372 评论）”，条目 5 写“抓取时点 ▲636 💬372（冻结快照 ▲493 💬304）”，reference/快照又有不同点数。建议统一为“冻结快照 ▲X 💬Y（抓取时点 ▲X2 💬Y2）”一种格式，并在文首注明口径。
- **条目 1 同样存在实时/快照混写**：评论摘录括号内给“抓取时点 ▲986 💬429”，而 reference Top1 为 ▲871 💬395、query_raw_items 快照字段也不同。需统一口径，避免读者误判热度变化。
- **“Top10”语义不清**：reference 列了 Top10，但正文未覆盖 Top9 BetterSPICE、Top10 catpassword；若正文是“精选”而非“Top10 全收”，应在导语或数据速览处明确“按信号价值精选，非 Top10 全量复述”。
- **少量表达可更克制**：如“注意力黑市的‘明牌化’”“活体标本”略带修辞，可保留但建议在分析型日报中减少隐喻密度；事实句已足够有力。

### ✅ pass
- **原文链接与摘要可溯源性总体合格**：13 个正文条目均有原文链接；多数摘要含具体数字/机制/时间点（条目 1 定价与执行节奏、条目 2 633 词/200,028 对/12s+17s、条目 4 提交变更与互操作反例、条目 9 FN-DSA-512/支持硬件/实验标注）。
- **证据边界意识较好**：条目 5 明确 403 未核验、条目 6 明确未见同行评审/独立复现、条目 7 明确动态页面未核验完整榜单、条目 10 明确未核验完整实验表格。符合“无法核验就说明”的要求。
- **PQC 迁移判断有分层**：条目 4/12 把 KEX、签名、兼容性分开，且引用了 macOS 自带 ssh 反例；这比笼统“已进入 PQC 时代”更可靠。
- **AI 能力宣称克制**：条目 2/6/7/10 均把“可复现增量/预印本/负现金流/待复现”与“能力跃迁”区分开，符合早期信号审查应有的低置信度纪律。
- **中文表达与格式克制**：无 emoji 堆砌，表格结构统一，分工/共识/少数派标注清楚，可读性好。

### 建议的最小返工（优先级）
1. 补入 `852915`（路由器后门）与 `853126`（OpenEMR）或明确移出 reference 中“已补入正文”的说法（二选一，必须消除不一致）。  
2. 补入 `852572` BetterSPICE（Top9 工具）到技术雷达；至少在雷达中并列提及 `852571` PQC Git/SSH 踩坑。  
3. AI infra 雷达补一行 `853153 mcpfs` / `853205 Mistral Vibe` 的取舍说明（收录或明确为何不收）。  
4. 统一热度口径（快照 vs 抓取时点）并收紧条目 5 的法条表述。