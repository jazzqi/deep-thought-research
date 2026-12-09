## 审查结论（tech_scout / 早期技术信号视角）

### 🚫 blocker
- **关键数据与 query_raw_items 不一致，影响可信度/可溯源**：多处 HN 热度数字与本轮窗口原始记录冲突，且稿内数字也与 reference 不一致，读者无法复核。
  - Anneal：稿称 “HN 735 分/206 评论”（头条 #1、参考口径也混乱）；`query_raw_items` 记录为 [id:863541] `https://github.com/google/anneal`（2026-12-09T03:30:24Z，条目元数据 Points:27 #Comments:5，同时列表头显示 ▲626/💬187）。需统一为可核验口径（以实际 HN 页面/抓取字段为准），并在文内注明统计时点。
  - HashiCorp：稿称 “HN 335 分/111 评论”；`query_raw_items` 为 [id:866529] ▲93/💬20（Points:34 #Comments:1，2026-12-09T17:01:47Z）+ [id:866276] ▲34/💬2。需修正。
  - OpenAI 用水用电：稿称 “HN 讨论（101 评论）”；`query_raw_items` [id:867214] ▲64/💬59（Points:64 #Comments:56）。需修正。
  - 这类数字错误会直接削弱“信号强度”判断的证据基础，属于必须返工。

- **评论引文可追溯性不足（疑似未核验原文）**：头条 #1 引 “作者 joshlf_ …”（链接到 `item?id=50818064`）、#2 引 “peterldowns …”（`item?id=50825254`）均给了链接，但正文未提供可复核摘录来源说明，且与条目评论量元数据存在矛盾（50818064 在记录中仅 5 条评论、50825254 仅 1 条评论）。若不能确认真实评论内容/用户名，应降级为“HN 讨论关注点”并删除直接引语，避免伪引。

- **“数据速览”栏目空缺**：文末仅写 “（由代码注入 Top10 快照）”但无实际内容。HN 书摘的 Top10 快照是读者核对覆盖面的基线，缺失=不可交付。至少应补齐本窗口 Top10（含分数/评论/链接/ID）。

- **reference.md 与正文来源映射混乱，无法作为审计底稿**：reference 中存在错误映射（如 “OpenAI How much water…” 被记到 `keyword='HashiCorp CI')[id:867214]`）、重复/矛盾条目（Anneal/HashiCorp 多次重复且数值不一）、未在正文出现的抓取记录。reference 应只保留正文实际引用条目，并逐条对齐 `query_raw_items(...)[id:N] = 摘要` 格式；当前状态无法支持事实审计。

### ⚠️ concern
- **技术雷达漏掉了更贴近“新工具/新库/新论文/开源基础设施”的早期信号**（本窗口可见且可溯源）：
  - [id:863976] Daemonless.io（▲111/💬13，`https://daemonless.io/`，2026-12-09）：“160+ native FreeBSD OCI containers”，属于开发者/部署生态新工具信号，适合雷达。
  - [id:865311] SQLite 3.55.0（▲56/💬4，`https://www.sqlite.org/changes.html`）真实工具发布，开发者生态直接相关。
  - [id:865761] “Quantum attacks on ECC within the block times of most cryptocurrencies”（▲123/💬104，arXiv，2026-12-09）是与 #4/#量子讨论强相关的论文信号；雷达/值得一读应至少提及，用于校准“PQC 迁移紧迫性”讨论（避免只剩观点文）。
  - [id:866133] Hetzner 威胁锁定 BetterStack 服务器（▲111/💬59，`https://betterstack.com/blog/hetzner-locks-our-servers/`）是控制面/云依赖/可退出性的真实运维案例，可与 HashiCorp 事件形成“控制面单点风险”交叉验证（reference 已抓取但正文未用）。
  - [id:866275] SwiftCrossUI（▲50/💬7）/ [id:867264] Olo（▲37/💬14）属于新库/新桌面项目，可作为低置信度雷达尾条。
  - 建议：雷达优先“工具/库/论文/Show HN”，把 Kodak/LibreOffice 这类成熟品类再定价放“值得一读/社区之声”更贴题。

- **AI infra / 开发者生态方向覆盖有缺口**：今日 HN 有明显 AI 监管/治理噪声，但 infra 侧可见信号被低估。
  - [id:865748] OpenAI 与 Google 扩展云服务覆盖（longbridge 条目，需交叉原始来源）若能证实，对“多云/算力供给/供应商锁定”是 infra 信号；目前正文未提。
  - [id:866087] Theta 入选合理，但缺少“生态采用”证据（GitHub/复现/社区使用）会让读者误判为近期开箱可用；建议明确标注“原型/研究信号，无广泛采用证据”。
  - [id:864162] Expresso 很好，但可补一个“可追踪指标”：wafer.space run#2 流片结果/开源 repo issue/复刻项目数，避免只停留在酷炫叙事。

- **“Show HN/新项目”缺席未说明**：本窗口扫描未见明确标注 Show HN 的高分条目（基于 `query_raw_items` 结果），建议在雷达开头加一句“本窗口无显著 Show HN（≥20分）入选/未检出”，这是比沉默更好的信号说明。

- **部分事实表述需收紧措辞**：
  - #2 “HashiCorp CI 系统被入侵”标题偏强；官方通告表述为 “unauthorized access to HCP Terraform environment / CI systems” 且调查中。建议用官方措辞，避免过度定性。
  - #3 Kodak “寿命可达 500 年”建议标注“公司宣称/档案标准条件下”，并保留原文条件。
  - #5 AISI 结论很好，但应补“测试时间窗口/靶场范围/最难靶场未完成”这三个限制条件（稿中提到后两者，可再显式化），防止被读成“已全面追平”。

- **语言/格式整体克制，但有少量可读性问题**：
  - “数据速览”占位句会让版面显得未完成；建议要么补齐要么删去栏目标题。
  - 个别句子偏长（Big Picture 首段、#2 摘要）可拆分，提升扫读效率；emoji 仅用于分级/栏目语义不多，整体可控。

### 🔧 nit
- 建议在文首元信息中补一行“窗口：2026-12-09 00:00:00Z–2026-12-10T00:00:00Z；来源：HN（min_points>=20）”，与其他 HN 书摘口径一致。
- 建议每条保留 `HN id`（不仅评论链接）便于后续 rescore/复核，如 `id:863541`、`id:866529`。
- “共识/分歧”段落可加 1 行“未覆盖但值得跟踪”的尾注（Daemonless/SQLite/ECC论文），不改变主线但补齐早期信号面。
- reference 建议去掉与正文无关的 fetch 记录和重复段，保留最小可审计集合。

### ✅ pass
- **主线选择有判断力**：把 Anneal（形式化验证工程化）+ HashiCorp（控制面/供应链）+ AISI（开源权重攻防扩散）作为主轴，符合“能力扩散快于验证/治理”的早期技术叙事，方向感好。
- **早期信号标注意识到位**：多处给出 S 曲线定位、采用门槛、可追踪 PMF/指标（CI 集成、双栈 PQC、state 可迁移等），这是 tech_scout 视角应有的增量。
- **链接基本齐全**：正文所选条目均有原文链接；AISI/Soghoian/Anneal/HashiCorp/Theta/Expresso/GPUI 等可直接溯源。
- **克制不过度炒作**：对 Theta、OpenAI 用水数字、PQC“弱点未公开”等都做了边界说明，没有把探索性信号写成确定性趋势。  

**审查结论：** 主线判断可用，但在“数据可核验性（HN分数/评论/引文）+ 技术雷达覆盖（工具/论文/Show HN 缺口）+ reference 审计一致性”三点上未达发布标准；修复上述 blocker 后可复审通过。