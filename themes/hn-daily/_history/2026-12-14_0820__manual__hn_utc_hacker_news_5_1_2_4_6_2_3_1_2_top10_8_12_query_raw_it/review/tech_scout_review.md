## 审查结论（tech_scout / 早期技术信号视角）

已读完整稿：`drafts/current.md`（全文 8311 chars）与 `reference.md`（4522 chars），并独立核验 `query_raw_items(source=hackernews, 2026-12-13T00:00:00Z~2026-12-14T00:00:00Z, min_points>=20)` 返回的当日窗口条目。

### 🚫 blocker
- **“HN 今日/本期”时间窗失真，主稿与当日 HN 窗口严重不匹配。** 稿件开头写“HN 今日信号…本期…”，但 10 条中至少 7 条不在 2026-12-13 UTC 窗口（示例：NSA [id:843021, 2026-12-02]、1Password [id:821485, 2026-11-25]、Ladybird [id:812723, 2026-11-23]、CMU [id:786159, 2026-11-16]、Buffett [id:832106, 2026-11-30]、Astra [id:875872, 2026-12-11]、Starship [id:780265, 2026-11-14]；GitHub Sponsors [id:870437, 2026-12-10] 亦非当日）。这会把旧闻包装成“今日 HN 日报”，属于事实框架错误，必须按当日窗口重选/重排。
- **关键条目不可溯源却仍上稿：NSA/Starship/Buffett 正文未抓取，不能作为完整信号条目发布。** 
  - #3 NSA：明确写“403 Forbidden，本轮复查仍不可读”，仅凭 HN 标题下判断，缺少原文事实支撑；应降级为“待核实线索”或移除。
  - #6 Buffett：CNBC 正文未提取，仅凭讨论页片段泛化结论，且与技术/早期信号主线弱相关。
  - #9 Starship：X 广播页无可用正文、无任务参数，结论只能算占位。
  HN 日报每条都应有可核验摘要与原文链接对应的事实点；“未能抓取正文”但保留成正式条目=溯源不合格。
- **遗漏当日窗口内更高信号的早期技术/AI infra/开发者生态条目，导致选题失真。** 当日窗口（已核验）里有多条应进入雷达/值得一读：
  - [id:877805] “Memory safe C and C++, checked at compile time” (▲314 💬214, https://safe-c-project.github.io/)：新工具链/语言安全方向，典型早期技术信号。
  - [id:878238] “Deterministic BitTorrent Infohashes for Open-Weight Models” (▲234 💬39, https://github.com/pirateface/pirateface_cli/blob/main/docs/PACKING_SPEC.md)：开源权重模型分发/可复现性基础设施，直接关系 AI 生态信任层。
  - [id:878370] “AI Hulud: A Live Malicious Campaign Targeting AI Agents Is Spreading” (▲53 💬24, https://www.air.security/blog-posts/ai-hulud)：AI 代理供应链/安全威胁，补足“代理能力前推但安全滞后”的证据。
  - [id:877979] “Opus and Sonnet keep breaking written rules in skills” (▲81 💬56, https://ajaychavda.com/blog/turn-off-superpowers-frontier-models)：代理可靠性/指令遵循真实故障信号。
  - [id:878299] Ask HN “Has anyone written a complex software system with Claude?” (▲38 💬68)：开发者一线采用摩擦。
  - [id:877621] Seagate HDD supply sold out / 提价 (▲273 💬211)：AI/数据基础设施供给与成本曲线信号。
  当前稿反而把版面给了旧模型发布 PR（Astra/Ergo）和非技术热榜（Buffett），漏掉了真正的“新工具/新库/协议/代理生态风险”。

### ⚠️ concern
- **“技术雷达”栏目名不副实。** 现有 #7-#9 以厂商模型发布与不可核验直播为主，缺少“新工具/新库/新论文/Show HN”形态。建议至少替换 2-3 条为当日可核验的工具/协议/论文信号（如 Safe-C、PirateFace PACKING_SPEC、eBPF+PostgreSQL tracing [id:878107]、Graphene transistors 报道 [id:877657] 需核实原始性后再用）。
- **AI infra/开发者生态被低估且被大厂叙事挤压。** Astra/Ergo 两条均为厂商自述基准，稿内虽有“营销摘要/不可复现”提示，但仍占雷达核心位置；而当日真实生态信号（开源权重分发规范、代理安全攻击、模型指令遵循失败、内存安全编译工具链、PWA 安装链路变化 [id:877581]）缺席。建议把“厂商 benchmark 宣称”降权，优先采用开发者可验证产物（repo/spec/benchmark reproduction/incident report）。
- **溯源粒度不够：正文有原文链接，但缺少 HN 讨论锚点/条目 ID。** 读者无法快速回到对应 HN 讨论验证热度与社区分歧。建议每条标题旁或元信息行补充 `HN: https://news.ycombinator.com/item?id=...` 与条目 ID；“评论摘录”应给出可核验评论链接/用户名。
- **评论摘录多处不可核验。** #2/#3/#4/#5/#6/#7/#8/#9 均为“未能抓取评论”，削弱社区信号价值。若抓取受限，应明确“未抓取”并不要写成“评论摘录”小节占位；至少保留 1-2 条可直接打开的 HN 评论锚点。
- **reference.md 存在重复与来源混乱。** 同一事实多次重复记录，且混入“窗口背景（讨论日志引用）ids 877621/877805...”但正文未使用；同时存在与正文不一致/不可追踪的记录方式。建议按正文条目逐条去重，统一格式为 `数据点: query_raw_items(...)[id:N] = ...` + `fetch_url(...) = ...`。
- **部分判断置信度表达偏松。** 如 #3/#9 在证据缺失时仍给出方向性解读，虽标了中低/低，但更稳妥做法是压缩为“信号待核实”，避免读者把占位当结论。

### 🔧 nit
- **“数据速览”占位文本不应入稿。** “（由发布管线注入 Top10 快照；本轮不手写热度数值）”属于流程备注，发布前应替换为实际速览或删除。
- **中文表达略有模板感，可更克制。** 如“慢变量突发可见的典型信号”“高杠杆点”“反面样本”等重复出现；可减少术语堆叠，每条保留 1 个核心判断 + 1 个可验证观察点。
- **视角标签略杂。** 条目中混入 kevin_kelly/ai_specialist/tech_generalist/tech_scout 多种口吻（且“共识”段提到 ai_specialist 但正文无对应署名），建议统一为本期栏目口径或明确标注来源角色。
- **小事实一致性可再收紧。** #1 写“2026-12-07 一笔 $1,000…”，若来自原文需在摘要中保留原文时间表述；#2 日期“2026-11-19 调查起点”应与官方原文措辞一致（避免转述漂移）。

### ✅ pass
- **#1 GitHub Sponsors 与 #2 1Password 两条主线选题成立，且与“开发者基础设施信任层”主题匹配。** 摘要包含关键数字/影响范围/官方回应，原文链接可打开，能支撑核心判断。
- **风险披露总体诚实。** 多处标注“未能抓取正文/未提取到评论/厂商自述”，没有把无法核验内容包装成确定事实，这一点应保留。
- **格式克制，无明显 emoji/花哨排版问题。** 表格结构清晰，读者可快速扫读。
- **Big Picture 方向判断基本可用。** “信任层承压、能力层扩张、安全/分发可信度滞后”作为框架成立，但需要用当日窗口证据重写支撑。 

**审查建议（优先级）：** 先按 2026-12-13 UTC 窗口重做选题池（保留 #1 可作为跨日后续仅在有新进展时提及），补入 Safe-C / open-weight 分发规范 / AI agent 恶意活动 / agent 指令遵循失败 / HDD 供给紧张等当日信号；删除或降级所有未抓取正文条目；最后统一补齐每条 HN id+讨论链接与 reference 去重。