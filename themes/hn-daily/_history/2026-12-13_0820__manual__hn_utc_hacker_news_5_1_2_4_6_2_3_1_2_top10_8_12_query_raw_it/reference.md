- HN窗口条目清单: query_raw_items(source='hackernews', published_after='2026-12-12T00:00:00Z', published_before='2026-12-13T00:00:00Z', min_points=20, limit=50) = 50 items returned
- Search smuggling 正文: fetch_url(url='https://www.danshapiro.com/blog/2026/12/search-smuggling/')[id:876821] = 作者实测11模型/1075次运行/13248次搜索，>50%运行将猜测价格塞入搜索词；思考强度越高越易污染
- Search smuggling 评论: fetch_url(url='https://news.ycombinator.com/item?id=50863065')[id:876821] = 高赞评论讨论模型对齐/上下文锚定与长任务RL过拟合
- OpenAI abc conjecture PDF页: fetch_url(url='https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf')[id:877354] = GitHub PDF二进制页，未提取正文
- abc conjecture HN评论: fetch_url(url='https://news.ycombinator.com/item?id=50867875')[id:877354] = 评论提及OpenAI math系列与Euclidean geometry of tensors关联，亦有归属争议提示
- Schanuel conjecture PDF页: fetch_url(url='https://github.com/openai/math/blob/main/preprints/Schanuels-conjecture-December-11-2026/paper.pdf')[id:877479] = GitHub PDF二进制页，未提取正文
- ERH验证页: fetch_url(url='https://math.mit.edu/~drew/erh/')[id:877532] = 声称Lean检查通过；2008模块replay通过；构建无错误
- Apple Store订阅试用 HN评论: fetch_url(url='https://news.ycombinator.com/item?id=50864336')[id:877094] = 评论指向MacRumors与Louis Rossmann线索，门店体验抱怨集中
- Alzheimer图像复用正文: fetch_url(url='https://science.caseyhandmer.com/alzheimers/')[id:877480] = 作者称<$100 tokens在200个高被引研究组中发现17组图像复用；声明仅指图像重复非指动机
- Alzheimer HN评论: fetch_url(url='https://news.ycombinator.com/item?id=50870018')[id:877480] = 研究者评论强调淀粉样蛋白证据基础广，但也有因果/资金偏斜争论
- Texas数据中心 HN评论: fetch_url(url='https://news.ycombinator.com/item?id=50864702')[id:877097] = 评论指出ERCOT队列含大量重复占位申请；FT原文403未抓取
- LakeFS vs Mountpoint正文: fetch_url(url='https://lakefs.io/blog/s3-fuse-mount-performance-lakefs-mount/')[id:877095] = MLPerf Storage v1.0.1/unet3d，m6idn.8xlarge，2400文件子集，冷读+热缓存对比
- Ptolemy仓库: fetch_url(url='https://github.com/dadanobel/ptolemy')[id:877279] = PowerPC Mac模拟器，Mac OS 9/OS X，Hypervisor.framework+Metal，作者公开说明AI参与
- Home Assistant安全更新 HN评论: fetch_url(url='https://news.ycombinator.com/item?id=50867211')[id:877405] = 指向orjson漏洞与Nabu Casa远程访问处置讨论
- Advent of Code HN评论: fetch_url(url='https://news.ycombinator.com/item?id=50863489')[id:876954] = 评论认为AI影响参赛动机/竞争性质，但也有非AI因素

- Search smuggling / agent 检索偏差（实验：11模型/1075次运行/13248次搜索；Low->XHigh 走私32%->79%）：query_raw_items(source=hackernews, keyword='search smuggling', 2026-12-12 window)[id:876821] = https://www.danshapiro.com/blog/2026/12/search-smuggling/
- OpenAI ERH Lean 检查页（Lean v4.34.1/Mathlib，2008/2008 modules accepted, 0 failed；声明“陈述等价性另问题”）：query_raw_items(source=hackernews, keyword='Extended Riemann Hypothesis lean', 2026-12-12 window)[id:877532] = https://math.mit.edu/~drew/erh/
- OpenAI abc conjecture 预印本（PDF，正文未抓取）：query_raw_items(source=hackernews, keyword='abc conjecture OpenAI', 2026-12-12 window)[id:877354] = https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf
- OpenAI Schanuel 猜想预印本（PDF，正文未抓取）：query_raw_items(source=hackernews, keyword='Schanuel conjecture OpenAI', 2026-12-12 window)[id:877479] = https://github.com/openai/math/blob/main/preprints/Schanuels-conjecture-December-11-2026/paper.pdf
- 德州数据中心排队/客户缺口（FT 正文 403 未抓取；HN 元数据 130分/78评论）：query_raw_items(source=hackernews, keyword='Texas data centres customers', 2026-12-12 window)[id:877097] = https://www.ft.com/content/e6e26762-735b-4501-adae-aa2a164eb914
- lakeFS Mount vs Mountpoint for S3（MLPerf Storage v1.0.1 unet3d，m6idn.8xlarge，2400对象/334GB）：query_raw_items(source=hackernews, keyword='LakeFS Mountpoint MLPerf', 2026-12-12 window)[id:877095] = https://lakefs.io/blog/s3-fuse-mount-performance-lakefs-mount/
- Alzheimer 论文图像复用审计（作者称<$100 token 成本，200个高被引组发现17组）：query_raw_items(source=hackernews, keyword='Alzheimer re-used images', 2026-12-12 window)[id:877097?] = https://science.caseyhandmer.com/alzheimers/


- Home Assistant 2026.12.2 官方公告（orjson漏洞、已发布2026.12.2、无被利用证据、Nabu Casa 对<=2026.12.1禁用远程访问）：fetch_url(https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) = 关键安全更新/Trail of Bits披露orjson漏洞/替换为meteorjson
- Casey Handmer Alzheimer 图像复用审计（17/200 高被引组；<$100 tokens+数天GPU；90%错误未发现主张；NIH约$124/秒）：fetch_url(https://science.caseyhandmer.com/alzheimers/) = 可核验方法与成本声明，个案未逐一复核
- ERH Lean 检查页（沙箱构建、2008/2008模块通过、语句等价性为独立问题）：fetch_url(https://math.mit.edu/~drew/erh/) = 核查状态页
- Advent of Code 规模数据（2026 day1 119449；2025 175190；2024 224591；同小时同比-32%）：fetch_url(https://blog.peng.ly/advent-of-code-is-shrinking/) = 统计口径与Archive对照
- Apple Store 自动续费争议原始页：fetch_url(https://consumerrights.wiki/w/Apple_Store_Employees_Sign_Customers_Up_for_Auto-Renewing_Trial_Without_Consent) = 404 未能抓取正文
- Egron 仓库页：fetch_url(https://github.com/Mehrdad-Dadkhah/egron) = 404 未能抓取正文


- （更正）Alzheimer 论文图像复用审计：query_raw_items(source=hackernews, keyword='I found re-used images in Alzheimer papers', 2026-12-12 window)[id:877480] = https://science.caseyhandmer.com/alzheimers/
- OpenAI 产品收入缺口（Bloomberg/WSJ 交叉信号，正文未抓取）：query_raw_items(source=hackernews, keyword='OpenAI revenue slowdown', 2026-12-12 window)[id:877174,id:877493] = 标题元数据
- Advent of Code 规模缩水：query_raw_items(source=hackernews, keyword='Advent of Code shrinking AI', 2026-12-12 window)[id:876954] = https://blog.peng.ly/advent-of-code-is-shrinking/
- Ptolemy 模拟器：query_raw_items(source=hackernews, keyword='Ptolemy Mac OS 9 emulator', 2026-12-12 window)[id:877279] = https://github.com/dadanobel/ptolemy
- Apple Store 订阅争议：query_raw_items(source=hackernews, keyword='Apple Store auto-renewing trial', 2026-12-12 window)[id:877094] = https://consumerrights.wiki/w/Apple_Store_subscription_trial_sign-ups

- AI搜索代理走私实验（11模型/1075次运行/13248次搜索，走私率32%→79%，搜索3.4→26.1次/运行，均值$274 vs Medicare 95分位$447）: fetch_url(https://www.danshapiro.com/blog/2026/12/search-smuggling/) = 原文抓取
- OpenAI ERH Lean检查页（Lean v4.34.1/Mathlib，2008/2008 modules accepted, 0 failed）: fetch_url(https://math.mit.edu/~drew/erh/) + query_raw_items(source=hackernews)[id:877532] = ERH页面核验
- OpenAI Schanuel/abc 预印本: query_raw_items(source=hackernews)[id:877479] = Schanuel PDF未抓取正文; query_raw_items(source=hackernews, earlier window) = abc/Schanuel/ERH同日聚集
- 阿尔茨海默论文图像复用审计（<$100 token+数天GPU，200个高被引研究组中发现17组）: fetch_url(https://science.caseyhandmer.com/alzheimers/) + query_raw_items(source=hackernews)[id:877480] = 原文抓取
- 德州数据中心排队/客户缺口（ERCOT连接请求~474GW vs 2026年7月峰值~91GW，评论引用）: query_raw_items(source=hackernews, earlier window, id:877097) = FT原文403未抓取，仅HN元数据/评论线索
- OpenAI产品收入目标缺口42%/收入放缓: query_raw_items(source=hackernews)[id:877493] = WSJ报道标题(401未抓取正文); query_raw_items(source=hackernews, earlier window, id:877174) = Bloomberg同题
- lakeFS Mount vs Mountpoint MLPerf Storage（v1.0.1 unet3d, m6idn.8xlarge 32vCPU/128GB/50Gbps/1900GB NVMe, 2400对象/334GB）: fetch_url(https://lakefs.io/blog/s3-fuse-mount-performance-lakefs-mount/) = 原文抓取
- Home Assistant 2026.12.2关键安全更新（orjson漏洞，Trail of Bits 2026-12-10披露，Nabu Casa禁用旧版远程访问）: query_raw_items(source=hackernews, earlier window) + 官方公告链接核对
- Ptolemy（Apple Silicon PowerPC Mac OS 9/X模拟器）: query_raw_items(source=hackernews, earlier window, id:877279) = HN元数据
- Apple Store订阅试用争议: query_raw_items(source=hackernews, earlier window) = 举报页404未抓取
- Advent of Code参与下滑（2026-12-11 04:00 UK: 119,449 vs 2025 175,190 vs 2024 224,591）: query_raw_items(source=hackernews, earlier window, id:876954) = 博文数据
- UVB-76/俄罗斯数字电台AI解码（背景核验）: fetch_url(https://100toolkit.com/blog/uvb-76/) = 原文抓取（未入选主稿）
- IKEA ALPSTUGA ESPHome修复（背景核验）: fetch_url(https://github.com/tuct/alpstuga-esphome) = 原文抓取（未入选主稿）
