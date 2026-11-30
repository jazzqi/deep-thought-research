## tech_scout 交叉审查（hn-daily / 2026-12-01_0615__manual__hn_utc_hacker_news_5_1_2_4_6_2_3_1_2_top10_8_12_query_raw_it）

审查范围：已用 `ReadThemeDocsTool` 读完 `drafts/current.md` 全文（11760 chars）与 `reference.md`（16602 chars），并独立核验 `query_raw_items(source='hackernews', min_points>=20, limit=80)` 与 `query_raw_items(source='hackernews', published_after='2026-11-30T00:00:00Z', limit=60)`。以下按严重度分级。

### 🚫 blocker

- **无。** 本稿所列 11 条均有原文链接与摘要，且对证据不足处做了披露（DoorDash 403、ML-KEM 未发论文、geohot 轶事）。未发现观点被事实直接推翻或重大近期事件被完全漏报到需要阻塞发布的程度。

### ⚠️ concern

- **“技术雷达”栏目名实不符，漏掉了本窗口真正的工具/库/论文/Show HN 信号。** 当前“技术雷达”仅放了 geohot 体感（#7）、5090 晶体管可视化（#8）、Dario 治理文（#9），更像观点/宏观信号，不是新工具/新库/新论文/Show HN。建议至少补 2-3 条真实雷达项，并把 #7-#9 移到更合适栏目（如“社区之声/治理观察”）。可从本窗口候选中选：
  - `[id:834804]` [Show HN: Device, a free open-source DAW for Mac, Windows and Linux](https://devicedaw.github.io/)（▲20/💬4）——开源跨平台 DAW，开发者生态/创作工具信号。
  - `[id:834009]` [Open-source, GPU-first EM simulation and automated meshing for KiCad](https://github.com/0xSufi/fieldforge)（▲22/💬2）——GPU-first EDA/仿真工具链，硬件设计闭环早期信号。
  - `[id:833979]` [AlexNot, a pure-symbolic ARC-AGI solver on par with last year's Top 3 winners](https://ncase.me/alexnot-paper/AlexNot2026.pdf)（▲27/💬5）——纯符号 ARC-AGI 论文，值得作为“非 LLM 路线”对照信号。
  - `[id:834419]` [Show HN: Symphony – sandboxed coding agents you manage like tickets](https://symphony.stavros.io)（▲22/💬7）——agent harness/编排工具，和 #4 主题直接相关。
  - `[id:834655]` [Show HN: Dictate, an iPhone dictation keyboard that cleans up text on-device](https://github.com/satviksinha/dictate)（▲20/💬3）——端侧隐私/本地 AI 应用信号。

- **AI infra / 开发者生态方向有被低估的遗漏。** `reference.md` 已记录但正文未收录的高相关信号：
  - `[id:834948]` [Homomorphically Encrypted Llama3-8B at 2 tokens/sec](https://www.jeremykun.com/2026/11/30/belfort-fhe-llama/)（▲20/💬9，见 reference）——FHE 推理是 AI infra+隐私计算的重要早期信号；虽有 8xB200/45GiB key/单用户限制，但“可运行加密 LLM 推理”比很多 Demo 更有工程含义。建议纳入技术雷达或值得一读，并明确约束条件。
  - `[id:831725]` [Researchers make AI text generation up to 7.5x faster without changing output](https://arxiv.org/abs/2611.33896)（▲26/💬1）——推理加速论文，属于 AI infra 效率信号；若纳入需核对论文方法与适用场景。
  - `[id:834701]` [Netflix Turns Low-Fidelity Media into Production-Grade HDR with GlowNet](https://netflixtechblog.com/how-netflix-turns-low-fidelity-media-into-production-grade-hdr-with-glownet-a13b8b1ae8da)（▲37/💬19）——生产级 ML 管线案例，偏应用 infra，可作为“AI 落地工程”补充。

- **DoorDash #6 证据边界披露正确，但“条目价值”偏弱，建议降级或补核。** 当前摘要实质是“403 未抓取 + 标题复述”，虽有链接和未核验说明，但信息增量很低。建议二选一：① 移出正文/降为一句数据速览备注；② 若能通过其他可公开来源补齐方法、基线、质量指标，再保留。按“真实摘要与原文链接可溯源”要求，它勉强过线，但不宜占“值得一读”正式条目。

- **ML-KEM #2 的证据层级应再收紧表述。** 文中已写“单一媒体报道 + Aaronson 博客补充”，这是好的；但标题仍沿用 Guardian 的“cracked quantum-resistant ML-KEM encryption”强表述。建议在摘要首句显式加“媒体称/据报道”，并把“影响 ML-KEM”限定为“若论文成立，可能影响基于 RingLWE/ModuleLWE 的部分 PQC 方案/ML-KEM 安全假设”，避免读者把媒体标题当已确认事实。`[id:834633]` Aaronson 原文是更稳的一级解读来源，应在正文中作为主锚点。

- **nvdriver #1 可补一个关键反证以平衡 hype。** HN 讨论热度很高（窗口内 ▲57/💬30，reference 另记历史抓取 744/381），但评论里对“无文档硬件细节、稳定性、游戏/显示支持、法务风险”的质疑很集中。当前批注已提法务/稳定性，建议在摘要或批注中补一句“项目 README 自述聚焦 headless LLM inference/crypto mining 场景，非通用桌面/游戏驱动替代”，避免读者误解为通用可用。

- **数据速览存在可追溯性瑕疵。** “采集时间 2026-11-30 22:59 UTC 前后”“实际深读/核验 11 条”没有对应工具调用记录或 reference 锚点；“候选池 80+65”也未解释去重/筛选规则。建议改为可审计表述，例如“基于两次 `query_raw_items` 抓取（命令/参数见 reference）”并给出实际入选条目数与筛选标准。

### 🔧 nit

- **格式克制总体合格，但“技术雷达”下混入非雷达内容**，影响栏目语义。建议按栏目契约重排：头条深读=高影响/高不确定；值得一读=有证据的工程/研究；技术雷达=工具/库/论文/Show HN；社区之声=轶事/治理/平台争议。
- **少量中文可更自然。** 如“单点演示、媒体披露与可复现工程证据之间仍有明显落差”可保留；“Research→Product/Production 的关键门槛”中英混排略硬，建议统一为“从研究到产品/生产落地的关键门槛”。全文整体可读性尚可，无 emoji 堆砌问题。
- **引用一致性小问题。** #8 标题写“1968”，正文也沿用 1968，但 reference 备注“title in list shows 1968; article URL slug says 1972”。建议在文中加一句括注说明来源口径差异，避免被读者挑错。
- **评论摘录格式可统一。** 大多数条目有“作者/链接”，#11 评论摘录未附 HN 评论链接（仅写 item 链接语境），建议补具体 comment anchor 或明确“来自帖内讨论”。

### ✅ pass

- **证据边界意识较好。** 对 DoorDash 403、ML-KEM 未发论文、geohot 个人经验、Claude 轶事、Apple 账号单方陈述均做了不确定性标注，符合早期信号审查要求。
- **来源链接基本完整。** 正文 11 条均有原文链接；多数条目有 HN 讨论链接或说明未能抓取评论。
- **多视角结构清晰。** tech_scout/ai_specialist/tech_generalist 分工明确，置信度标注有助于区分信号强度与证据成熟度。
- **无明显 emoji/格式堆砌。** 表格、分节、引用克制，中文表达总体自然。

**审查结论：** 可在补齐“技术雷达”真实工具/论文/Show HN 缺口、收紧 ML-KEM 表述、处理 DoorDash 低信息量条目后发布；当前无事实性 blocker，但栏目契约与早期信号覆盖存在明显 concern。