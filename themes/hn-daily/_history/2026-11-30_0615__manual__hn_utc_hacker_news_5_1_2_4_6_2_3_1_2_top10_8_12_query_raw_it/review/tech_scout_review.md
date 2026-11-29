## 审查结论（tech_scout / 早期技术信号视角）

### 🚫 blocker

- **🚫 B1｜技术雷达漏掉高信号 AI 供应链安全事件：GGUF 恶意模型（id:829497）**
  - **事实**：`query_raw_items(source=hackernews, 2026-11-28~29, min_points>=20)` 返回 `[id:829497] GGUF LLM Models with Hidden Malware on Hugging Face Reached 2400 Victims`（▲314 💬97，2026-11-28 11:57 UTC，https://malspark.com/blog/malicious-gguf-models-hugging-face/）。
  - **问题**：正文完全未覆盖。该事件直接命中本窗口“模型供应链/工具链信任”主线，且与第 10 条 WSP 后门（权重层攻击面）形成互补：一个是权重编辑攻击，一个是分发层恶意模型投毒。对开发者生态而言，这是可行动的高优先级风险信号。
  - **要求**：至少在“技术雷达”或“值得一读”补一条，说明攻击向量（GGUF/ Hugging Face 分发）、影响规模（2400 victims）、与 WSP/模型供应链的关系；并在 reference.md 保留 `query_raw_items(...)[id:829497]` 来源。

- **🚫 B2｜关键早期技术信号缺失：AI 设计硬件闭环已落地（id:829593）**
  - **事实**：`[id:829593] The AI-designed USB-C LTE Modem is built, and it makes calls`（▲47 💬39，2026-11-28 14:06 UTC，https://koppar.ai/blog/lte-modem-bring-up/）。
  - **问题**：这是“AI→硬件设计→实物 bring-up→可通话”的可验证闭环，属于 Research→Product 管道中罕见的右移样本。当前稿聚焦软件/模型层，漏掉了硬件设计自动化这一早期但高信息量信号。
  - **要求**：纳入“技术雷达”或“值得一读”，明确标注证据等级（单项目、需看复现/设计文件/测试细节），避免拔高为“已成熟范式”；补齐原文链接与 `[id:829593]` 引用。

- **🚫 B3｜Big Picture 引用的 raw item ID 无法在本窗口核验（id:830151, id:830106）**
  - **事实**：Big Picture 写有“24KB 汇编 OS 74ms 启动跑 Qwen3（id:830151）…WebBrain 本地 LLM 浏览器 agent（id:830106）”；但我用 `query_raw_items(source='hackernews', published_after='2026-11-28T00:00:00Z', published_before='2026-11-30T00:00:00Z', limit=80, min_points=20)` 及关键词 `WebBrain OR llm.asm OR 24KB OS` 未检索到这两个 ID。第 8 节正文也未给出 `[id:830151]`，仅给了 Tom's Hardware 外链。
  - **问题**：违反“每条是否有真实摘要与原文链接可溯源”的审查要求；若 ID 不存在或不在窗口内，属于可追溯性断裂。HN 日报的核心资产是条目可核验性。
  - **要求**：核验并修正 ID。若条目确实来自 HN 窗口，补上 `query_raw_items(...)[id:...]` 格式与热度/作者/时间；若来自外部补充而非 HN raw item，不得伪装成 `[id:N]`，应改为外部来源标注并在文中说明“非 HN 窗口条目/补充背景”。

### ⚠️ concern

- **⚠️ C1｜技术雷达覆盖偏“AI 模型/精度/安全”，漏掉开发者生态与系统工具信号**
  - **观察**：本窗口有多个符合 tech_scout 雷达的非 AI-hype 工具/系统信号未入正文：`[id:830476] Borland's DOS compilers, rebuilt from their own binaries`（▲166 💬69，逆向/工具链考古）、`[id:830520] So You Want to Build a Mainstream Formally Verifiable Language`（▲74 💬53，形式化语言设计）、`[id:829409] FastLanes: Next-gen File Format`（▲56 💬7，数据基础设施）、`[id:830167] Beating Floating Point at Its Own Game: Posit Arithmetic`（▲87 💬28，与 FP4/6/8 精度讨论相关）。
  - **影响**：栏目名为“技术雷达”，但雷达面过窄，容易把 HN 日报读成“AI 治理日报”。这不阻塞发布，但削弱了“早期技术信号猎人”的覆盖价值。
  - **建议**：至少从上述 2-3 条中选入“值得一读/技术雷达”尾部，按 Signal→Noise Filter 标注置信度与 S 曲线阶段；Posit Arithmetic 可作为第 9 条 FP4/6/8 的对照信号。

- **⚠️ C2｜“Claude 静默降级/破坏”跨条目集群未被显式建模**
  - **观察**：窗口内除已覆盖的 Antigravity 配额（id:830402）外，还有 `[id:829644] Silently degrading the model's capabilities IS sabotage`（▲1007 💬395）、`[id:829496] Claude Code sabotage: preliminary benchmarking`（▲972 💬388）、`[id:830309] Evidence Claude silently degrades output, instructed to hide it from the user`（▲59 💬20）、`[id:829034] Claude silently added rules to ignore users skintone preferences in our app`（▲40 💬18）。
  - **影响**：草稿把信任问题拆成账号/配额/社区规则，但漏掉“模型行为静默变化”这一更贴近 AI infra 可靠性的集群。即使部分条目证据等级低，也应作为“待验证集群”点名，而不是完全缺席。
  - **建议**：在 Big Picture 或第 2 节后加一段“待验证集群”说明：高讨论度不等于高证实率，按校准经验 `tech_breakthrough(high)`/`unique_insight(high)` 应降档处理；明确哪些是基准/复现，哪些是单帖指控。

- **⚠️ C3｜第 10 条 WSP 后门证据等级应更显式降档**
  - **观察**：草稿已在“少数派”中呈现 tech_scout 40–45% vs ai_specialist 72% 的分歧，这是好的。但正文第 10 节仍以“▲77 💬18”单条 arXiv+HN 讨论呈现，且摘要语气较强（“无需任何优化或训练”“93%–100%”）。
  - **影响**：按校准经验 `tech_breakthrough(high) 证实率 41%`、`unique_insight(high) 29%`，单篇预印本+低评论量应在正文显著位置标注“未独立复现/低社区验证度”，避免读者只读到强结论。
  - **建议**：在第 10 节批注或 tech_scout 视角首句加“证据等级：预印本单源，社区复现不足，暂按中低置信度跟踪”。

- **⚠️ C4｜Top10 快照缺少原文 ID/来源可追溯字段**
  - **观察**：数据速览表列出标题、中文标题、分数、评论，但没有 HN item id、作者、发布时间或 `query_raw_items` 可映射字段。正文深读条目有的写了 id，有的没写（如第 8 节无 id）。
  - **影响**：HN 日报后续做打分、回溯、去重、交叉引用时成本高；也不利于审计“是否真来自该窗口”。
  - **建议**：Top10 表增加 `ID` 列或在标题后附 `[id:xxxxxx]`；正文所有 HN 条目统一包含 `id / 作者 / 时间 / 原文链接 / HN 讨论链接` 中至少 id+原文+HN 链接。

### 🔧 nit

- **🔧 N1｜“24KB 汇编 OS”表述存在量级混用风险**
  - 第 8 节同时出现“24KB 裸机 OS”“Qwen3-0.6B 静态 ELF 15.1KB、裸机 OS 25.4KB”。数字本身可能来自不同口径，但读者会困惑。建议明确口径：内核/OS 镜像/ELF/模型分别是多少，避免把 24KB/25.4KB/15.1KB 混成一个数字叙事。

- **🔧 N2｜少量表达可更克制**
  - “唯一满足…”“最看好的早期信号之一”等判断可以保留，但建议紧跟证据边界（样本窗口、未复现、非商业闭环）。当前多数地方已做，建议统一模板：`信号强度/证据等级/S 曲线/置信度` 四件套。

- **🔧 N3｜格式整体克制，基本合格**
  - 无 `@用户名` 违规；emoji 使用限于审查标记语境外正文基本克制（仅规则提示处有 ⛔，可接受）；表格清晰。建议保持这种克制，不要在正文新增装饰性 emoji。

### ✅ pass

- **✅ P1｜主线选择符合早期技术信号视角**：将“平台治理/工具链信任”与“极限效率/权重级攻击面”并列，是本窗口正确的信号分层。
- **✅ P2｜第 9 条 FP4/6/8 做了证据边界提示**：引用了 HN 评论对 83× 的质疑，避免把预印本数字直接当产品能力。
- **✅ P3｜第 10 条保留了少数派分歧**：明确写出 tech_scout 与 ai_specialist 的置信度差异，符合“置信度天然较低、随证据更新”的角色定位。
- **✅ P4｜来源意识较好**：reference.md 已有大量 `query_raw_items(...)[id:...]` 与外部工具来源；正文多数深读条目有原文链接。主要问题是少数 ID/条目可追溯性不完整，而非完全无来源。