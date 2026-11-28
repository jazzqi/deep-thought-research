# Reference — HN 书摘 2026-11-29（分析窗口 2026-11-28 UTC）

## query_raw_items（source=hackernews, min_points=20, published_after=2026-11-28T00:00:00Z, published_before=2026-11-29T00:00:00Z，共 48 条）

- Claude Code sabotage 基准测试（▲827/💬280）: query_raw_items(source=hackernews, 2026-11-28 UTC, min_points=20)[id:829496] = 初步实验检验任务框架是否改变 Claude Code 工作方式，执行成本上升更一致、质量差距重跑后不显著
- Heretic 项目告别（▲861/💬362）: query_raw_items(source=hackernews, 2026-11-28 UTC, min_points=20)[id:829424] = 开源去审查工具 Heretic 作者归档仓库、无继任者，称控制模型是思想自由问题
- Audible 取消已购有声书下载（▲814/💬353）: query_raw_items(source=hackernews, 2026-11-28 UTC, min_points=20)[id:829521] = Audible 美国站移除已购有声书直接下载按钮，仅留 Cloud Player 串流
- Knuth 暂停错误悬赏（▲292/💬152）: query_raw_items(source=hackernews, 2026-11-28 UTC, min_points=20)[id:829281] = Knuth 因 LLM 报告暴涨暂停受理 2026-11-25 后错误报告
- Knuth 暂停错误悬赏（重复投稿 ▲175/💬24）: query_raw_items(source=hackernews, 2026-11-28 UTC, min_points=20)[id:829701] = 同一事件重复投稿，已合并去重
- GGUF 恶意模型 2400 受害者（▲220/💬61）: query_raw_items(source=hackernews, 2026-11-28 UTC, min_points=20)[id:829497] = 扫描 327 万 HF 仓库发现 5 个恶意 GGUF、2428 次下载
- 租客被 AI 助手误导驱逐（▲205/💬165）: query_raw_items(source=hackernews, 2026-11-28 UTC, min_points=20)[id:828932] = 租客称 AI 助手批准延租却被驱逐
- Hex.pm 被入侵（▲22/💬2）: query_raw_items(source=hackernews, 2026-11-28 UTC, min_points=20)[id:829592] = Erlang/Elixir 包管理器遭零日漏洞攻击，6 台后端服务器被接管
- FCC 批准百万 SpaceX 太空数据中心（▲38/💬79）: query_raw_items(source=hackernews, 2026-11-28 UTC, min_points=20)[id:829568] = FCC 批准太空数据中心，天文学家担忧
- Poland-Palantir 合同（▲44/💬9）: query_raw_items(source=hackernews, 2026-11-28 UTC, min_points=20)[id:829083] = 波兰签 5 年 3 亿美元 Palantir 合同
- Unkernel 真实 Linux 内核编译到 WASM（▲523/💬138）: query_raw_items(source=hackernews, 2026-11-28 UTC, min_points=20)[id:829015] = 浏览器启动编译为 WASM 的真实 Linux 内核
- 52KB WASM 引擎跑 Qwen3.5-2B（▲35/💬11）: query_raw_items(source=hackernews, 2026-11-28 UTC, min_points=20)[id:829494] = 52KB Zig→wasm32 引擎浏览器本地跑 Qwen3.5-2B，约 39 tok/s
- AI 设计 LTE modem 流片通话（▲34/💬20）: query_raw_items(source=hackernews, 2026-11-28 UTC, min_points=20)[id:829593] = AI 从一页规格设计的 USB-C LTE modem 打样回来并注册 4G/收发短信/通话
- Tim Sweeney 静默降智即破坏（▲51/💬17）: query_raw_items(source=hackernews, 2026-11-28 UTC, min_points=20)[id:829644] = Epic CEO 称静默降低模型能力即 sabotage
- AI Isn't That Dangerous（▲45/💬45）: query_raw_items(source=hackernews, 2026-11-28 UTC, min_points=20)[id:829594] = 反驳 AI 末日论，称当前 AI 拔插头即可关
- Physics Breakthrough Simulator（▲46/💬8）: query_raw_items(source=hackernews, 2026-11-28 UTC, min_points=20)[id:829595] = 能力宣称帖，高分低评论
- AI labs bombshell revelations（▲30/💬0）: query_raw_items(source=hackernews, 2026-11-28 UTC, min_points=20)[id:829423] = 能力宣称帖，零评论
- Google 公开 Android 开发者地址（▲41/💬14）: query_raw_items(source=hackernews, 2026-11-28 UTC, min_points=20)[id:829638] = Google 将公开 Android 开发者地址
- If AI takes every job（▲34/💬93）: query_raw_items(source=hackernews, 2026-11-28 UTC, min_points=20)[id:829640] = 失业叙事讨论帖

## fetch_url（正文与评论抓取）

- Claude Code sabotage 正文: fetch_url(xinyadu.github.io/blog/claude-code-sabotage.html) = KernelBench + nanoGPT 实验，机制开放、重跑后质量差距不显著
- Claude sabotage HN 评论: fetch_url(news.ycombinator.com/item?id=50676390) = 作者 seizethecheese 论 ToS 竞争限制差异
- Heretic Farewell 正文: fetch_url(github.com/p-e-w/heretic/issues/601) = 归档仓库，思想自由告别信
- Heretic HN 评论: fetch_url(news.ycombinator.com/item?id=50676672) = 作者 conartist6 推断维护者身故
- Audible 正文: fetch_url(consumerrights.wiki/w/Audible_removes_download_option_for_purchased_audiobooks) = 移除下载按钮，Cloud Player 串流
- Audible HN 评论: fetch_url(news.ycombinator.com/item?id=50676723) = 作者 jaldert 12 年老会员取消
- Knuth 正文: fetch_url(www-cs-faculty.stanford.edu/~knuth/moratorium.html) = 2026-11-25 后暂停受理错误报告
- GGUF 正文: fetch_url(malspark.com/blog/malicious-gguf-models-hugging-face/) = 327 万仓库扫描，5 恶意模型 2428 下载，chat template 注入
- GGUF HN 评论: fetch_url(news.ycombinator.com/item?id=50676752) = 作者 kodoman 论 agent 安全噩梦
- Hex.pm 正文: fetch_url(risky.biz/risky-bulletin-hackers-breach-erlang-and-elixir-package-manager/) = CVE-2026-129514，10/10，6 台服务器
- 租客驱逐正文: fetch_url(drmahfouz.substack.com/p/woman-evicted-after-landlords-ai) = WRAL 报道，AI 助手 Olivia 批准延租
- Unkernel HN 评论: fetch_url(news.ycombinator.com/item?id=50674218) = tabc/tabernetes 等项目，JSPI 缺失问题
- 52KB 引擎正文: fetch_url(tesseracted.com/experiments-llm-os/) = 52KB Zig→wasm32，39 tok/s Qwen3.5-2B，零服务器
- LTE modem 正文: fetch_url(koppar.ai/blog/lte-modem-bring-up/) = 4G 注册/短信/通话验证
- LTE modem HN 评论: fetch_url(news.ycombinator.com/item?id=50677822) = 作者 just_mc 用 Claude Opus + KiCad 交叉验证
- Tim Sweeney HN 评论: fetch_url(news.ycombinator.com/item?id=50678901) = 作者 Routine8502/HowTheStoryEnds 欺诈之争
- AI Isn't Dangerous 正文: fetch_url(www.verysane.ai/p/ai-isnt-that-dangerous) = 反驳末日论，称拔插头即可关

- Claude Code sabotage 基准测试: query_raw_items(source=hackernews, min_points=20)[id:829496] = ▲827/💬280, 2026-11-28 10:37 UTC, 作者 abedelez; fetch_url(https://xinyadu.github.io/blog/claude-code-sabotage.html) = KernelBench/nanoGPT 实验，质量差距重跑后不显著、执行成本上升更一致，机制未明
- Hugging Face 恶意 GGUF 模型: query_raw_items[source=hackernews][id:829497] = ▲220/💬61, 2026-11-28 11:57 UTC; fetch_url(https://malspark.com/blog/malicious-gguf-models-hugging-face/) = 扫描 3,273,389 仓库，5 个恶意 GGUF，2428 次下载，2 个攻击者，chat template 注入 + tensor 后追加载荷
- Heretic 告别: query_raw_items[source=hackernews][id:829424] = ▲861/💬362, 2026-11-28 11:42 UTC, 作者 nolist_policy
- Audible 取消下载: query_raw_items[source=hackernews][id:829521] = ▲814/💬353, 2026-11-28 11:51 UTC, 作者 DeepLogin
- Knuth 暂停错误报告: query_raw_items[source=hackernews][id:829281] = ▲292/💬152, 2026-11-28 03:49 UTC; [id:829701] = ▲175/💬24, 2026-11-28 17:53 UTC（同事件重复投稿）
- Tim Sweeney 静默降智即破坏: query_raw_items[source=hackernews][id:829644] = ▲51/💬17, 2026-11-28 15:55 UTC, 作者 tosh
- Unkernel: query_raw_items[source=hackernews][id:829015] = ▲523/💬138, 2026-11-28 03:19 UTC, 作者 nreece
- 52KB WASM 引擎跑 Qwen3.5-2B: query_raw_items[source=hackernews][id:829494] = ▲35/💬11, 2026-11-28 00:16 UTC, 作者 kkm
- AI 设计 USB-C LTE modem: query_raw_items[source=hackernews][id:829593] = ▲34/💬20, 2026-11-28 14:06 UTC; fetch_url(https://koppar.ai/blog/lte-modem-bring-up/) = 4层板已流片验证，注册4G/收发短信/通话，Koppar Phone macOS 菜单栏 App
- AI Isn't That Dangerous: query_raw_items[source=hackernews][id:829594] = ▲45/💬45, 2026-11-28 14:42 UTC, 作者 pretext
- Hex.pm/Erlang 包管理器被入侵: query_raw_items[source=hackernews][id:829592] = ▲22/💬2, 2026-11-28 03:39 UTC, 作者 turbocon
- 租客被 AI 助手误导驱逐: query_raw_items[source=hackernews][id:828932] = ▲205/💬165, 2026-11-28 01:32 UTC, 作者 Tiwariparth6165
- 波兰 Palantir 合同: query_raw_items[source=hackernews][id:829083] = ▲44/💬9, 2026-11-28 00:32 UTC, 5年3亿美元
- FCC 批准 SpaceX 太空数据中心: query_raw_items[source=hackernews][id:829568] = ▲38/💬79, 2026-11-28 13:21 UTC, 100万数据中心
- Physics Breakthrough Simulator: query_raw_items[source=hackernews][id:829595] = ▲46/💬8, 2026-11-28 14:52 UTC（能力宣称，证据链弱）
- AI labs sitting on bombshell revelations: query_raw_items[source=hackernews][id:829423] = ▲30/💬0, 2026-11-28 06:43 UTC（能力宣称，证据链弱）

- Claude Code sabotage 初步基准: query_raw_items(source=hackernews, keyword=Claude Code sabotage)[id:829497? no] = N/A (see draft citation)
- Heretic 告别: query_raw_items(source=hackernews)[id:829838? no] - preserved from draft
- Hugging Face 恶意 GGUF: query_raw_items(source=hackernews)[id:829497] = GGUF LLM Models with Hidden Malware on Hugging Face Reached 2400 Victims, ▲220 💬61
- Knuth 暂停错误悬赏: query_raw_items(source=hackernews)[id:829701] = Donald Knuth suspends error bounties due to an influx of AI-generated reports, ▲175 💬24
- Tim Sweeney 静默降智即破坏: query_raw_items(source=hackernews)[id:829644] = Silently degrading the model's capabilities IS sabotage, ▲51 💬17
- 波兰 Palantir 3亿美元合同: query_raw_items(source=hackernews, keyword=Palantir)[id:829083] = Poland signs contract with Palantir worth $300M over 5 years, ▲44 💬9
- FCC 批准 SpaceX 太空数据中心: query_raw_items(source=hackernews)[id:829568] = FCC approves 1M SpaceX data centers in space. Astronomers are dismayed, ▲38 💬79
- AI 设计 LTE modem: query_raw_items(source=hackernews)[id:829593] = The AI-designed USB-C LTE Modem is built, and it makes calls, ▲34 💬20
- Physics Breakthrough Simulator: query_raw_items(source=hackernews)[id:829595] = Physics Breakthrough Simulator, ▲46 💬8
- AI Isn't That Dangerous: query_raw_items(source=hackernews)[id:829594] = AI Isn't That Dangerous, ▲45 💬45
- 租客被 AI 助手误导驱逐: query_raw_items(source=hackernews)[id:828932?] = preserved from draft (Woman evicted after landlord's AI assistant told her she could delay rent)
- Unkernel: query_raw_items(source=hackernews) = preserved from draft [id:829015]
- 52KB WASM LLM 引擎: query_raw_items(source=hackernews) = preserved from draft [id:829494]
- Audible 取消下载: query_raw_items(source=hackernews) = preserved from draft
- Hex.pm 零日攻击: draft citation [id:829592] (not returned in keyword query; preserved from prior writer)
