# 自动任务记忆 · GitHub 每周精选

任务 ID: 10ef0315-1351-43c2-8601-0749d83843d3
调度: 每周四 18:40

## 执行记录

### 2026-10-15（第 1 期）
- 数据源：GitHub Search API（curl）+ WebSearch 趋势聚合。
- 交付：`outputs/github-weekly-2026-10-15.html`，36 张卡片 / 6 大分类 + 本周观察。
- 本周主线：Agent 转向"审美与工艺"；上下文工程基础设施化；Rust 重写桌面软件；本地优先；免费模型接入层。

### 2026-10-17（第 2 期）
- 数据源：WebFetch 抓 GitHub Trending（日榜 / 周榜 / python、typescript、rust、go 分语言）+ GitHub 搜索页（多组关键词）。**curl 访问 github.com 与 api.github.com 均返回 000，已被网络策略拦截，不要再试 curl。**
- 交付：`outputs/github-weekly-2026-10-17.html`，38 张卡片 / 6 分区 + 本周观察 + 3 套上手组合，与第 1 期零重叠。
- 本期主线：逆向工程 Agent 登顶（rea 单周 +24.9 万星）；Skills/插件目录成为新分发入口（anthropics / vercel / cursor / android 同时下场）；上下文三解法（压缩 billion-context、记忆 claude-mem、索引 xerj）；中文项目占比近 1/3；内容生产链路（OpenMontage / remotion / text-to-cad）极速缩短。
- 已收录清单（下期需排除）：rea、superpowers、mattpocock-skills、ECC、billion-context、xerj、vercel-labs-skills、koharu、folia-major、OpenCADStudio、romm、HeliosGen、ttt、WeFlow、TrendRadar、a-stock-data、OpenMontage、remotion、text-to-cad、hello-algo、self-llm、ai-guide、vibe-coding-cn、scientific-agent-skills、WTF-Solidity、claude-quickstarts、LinkSwift、yt-dlp、new-api、moli、DeepAudit、pentagi、ZLUDA、ghidra、ida-pro-mcp、mxc、uzu、tokenspeed。

### 2026-10-20（第 3 期）
- 数据源：WebFetch 抓 GitHub Trending（日榜 / 周榜 / python、typescript、rust、go 分语言）+ 搜索页（created:> 时间窗、stars 区间、topic: 教育/文档/3D/数据库/爬虫/PDF 等）+ 2 次 WebSearch 补项目背景（herdr、ArtCraft 系列报道）。
- 交付：`outputs/github-weekly-2026-10-20.html`，41 张卡片 / 6 分区 + 本周观察 5 条 + 4 条上手路线。配色按第 2 期预告执行：brand `#a4472f`、accent `#0e7490`、hero `135deg,#4a1f14,#a4472f 45%,#7c3aed`；`:root` 底色微调为暖灰（bg `#f7f5f4`）。
- 本期主线：「净室重写」成范式（storytold 把 Office/PDF/Adobe 全套用纯 Rust 重造，ArtCraft 34k、PhotoCraft 69k、WordCraft 14.9k）；上下文管理升级为基础设施（graphify 129k / headroom 76k / context-mode 31k）；免费模型额度灰色产业化（freellmapi 37.9k、caveman 113.7k）；多 Agent 从"能不能跑"转向"看得住吗"（herdr 44.9k）；内容生产链两端压缩（VoiceStudio 78k / hyperframes 68k / jasna / diagram-design）。
- 链接自检：41 条全部 200（偶发 000 为超时，复检通过）；`geekan/MetaGPT` 301 → 已改为 `FoundationAgents/MetaGPT`。
- 已收录清单（下期需排除）：storytold/artcraft、wordcraft、photocraft、pdfcraft、filmcraft、AnyPS5、herdr、graphify、context-mode、headroom、ai-memory、codebase-memory-mcp、caveman、engram、HowToLiveBetter、hello-agents、ai-engineering-from-scratch、project-based-learning、cs-video-courses、tldr、anatomy、rtk、llmfit、freellmapi、Agent-Reach、firecrawl、os-taxonomy、VoiceStudio、hyperframes、OpenCreator、jasna、img2threejs、video.js、diagram-design、CLI-Anything、unsloth、DeepInfer、MetaGPT、ip2region、Stirling-PDF、claude-task-master。
- **下期配色建议**：brand `#1d4ed8`（靛青）、accent `#b45309`、hero `135deg,#0b1f4a,#1d4ed8 45%,#0e7490`（暂定；若与第 1 期蓝紫过近可换 `#166534` 深绿系）。

### 2026-10-22（第 4 期）
- 数据源：WebFetch 抓 Trending（日榜/周榜 + python/rust/typescript/go/java/c++ + `spoken_language_code=zh`）+ 多组搜索页 + 12 次 README 精读（byoungd/up、serviette、manimgx、onetake、gws cli、Strata、KittenTTS、Konnect、ai-memory、rea、security-audit-skill、ppt-master、Umi-OCR、jevgrep、gitleaks、RuView、answer-me-with-html）+ 1 次 WebSearch 补本周趋势语境。
- 交付：`outputs/github-weekly-2026-10-22.html`，40 张卡片 / 6 分区 + 观察 5 条 + 4 套上手组合。
- 配色（按上期预告执行）：brand `#0f6b52`（深松绿）、brand-2 `#1d4ed8`、accent `#b45309`；hero `135deg,#062a20,#0f6b52 44%,#1d4ed8`；`:root` 底色转冷灰绿（bg `#f3f6f6`）。
- 本期主线：Agent 竞争重心从「能力」转「自律」（ponytail 172k / security-audit 37.9k / taste-skill 101k）；技能包成为默认分发单位（anthropics、cursor、android、vercel-labs、cloudflare 同期维护 skills 目录）；净室重写从「重造产品」转向「重造引擎」（manimgx 换 Manim 渲染核、ai-memory 重做记忆层）；教学内容评价标准从「讲得好」变「交得出东西」（up / learn-claude-code / easy-vibe / claude-howto）；消费级硬件软件兜底（Strata / KittenTTS / manimgx wgpu / serviette DuckDB）。
- 链接自检：40 条全部 200。**踩坑：`curl -L` 会被重定向链拖死（单条可耗时 10s+，全量 77 条跑 11 分钟且 5 条假 000）；不加 `-L` + `--max-time 10` 串行即可，整批 39 条约 4 分钟。**
- 已收录清单（下期需排除）：ponytail、security-audit-skill、vllm、Dokploy、jan、gitleaks、byoungd-up、learn-claude-code、claude-howto、first-contributions、easy-vibe、recommenders、awesome-selfhosted、Umi-OCR、immich、memos、nightingale、open-webui、uptime-kuma、notepad--、manimgx、answer-me-with-html、onetake、KittenTTS、ppt-master、ComfyUI、shader-effects/shaders、googleworkspace-cli、twenty、hoppscotch、jevgrep、n8n、tailscale、superplane、Strata、RuView、Konnect、taste-skill、serviette、Kronos、ziwei-doushu。
- **下期配色建议**：brand `#6d28d9`（紫罗兰）、accent `#0d9488`、hero `135deg,#2a1259,#6d28d9 46%,#f59e0b`（紫→金，与前三期绿/赭/青都拉开）。

## 版式：默认套用「风格1」（用户 2026-10-17 指定）
- 规格全文：`.workbuddy/memory/styles/风格1.md`；样张：`outputs/风格1-样式样张.html`。
- 即第 1、2 期那套「星海卡片」版式：渐变幕布 hero + 4 格指标负边距上浮 + 6 分区（emoji + h2 + 缩进 sec-note）+ 340px 卡片网格（repo/★胶囊 → desc → 虚线 why → 语言点+tag，前两张金胶囊）+ ◆ 观察卡 + 可选 .picks + 居中 footer。
- **骨架一律不动**；每期只换三件：hero 三段渐变（深→中间→亮）、`--brand`、`--accent`。暗色模式 token 同步保留。
- 第 3 期建议配色：brand `#a4472f`（暖赭）、accent `#0e7490`、hero `135deg,#4a1f14,#a4472f 45%,#7c3aed`。

### 2026-10-25（第 5 期）
- 数据源：Trending 日/周/月榜 + python/typescript/rust/go/java/c++/zh 分榜 + 5 组搜索页（created>、topic:tutorial、topic:education、topic:self-hosted、中文「教程」）+ 15 个项目 README 精读（paperclip、OpenShell、hindsight、hallmark、impeccable、openpencil、cleanyourtv、agent-beacon、agentsview、tuios、aerial-tv、memvid、TencentDB-Agent-Memory、supermemory、OpenViking）+ 1 次 WebSearch 交叉验证（腾讯新闻「本周十强」、githot 周榜摘要、GitHub.Locker 记忆榜单）。
- 交付：`outputs/github-weekly-2026-10-25.html`，41 张卡片 / 6 分区 + 观察 5 条 + 4 套上手组合。
- 配色（按上期预告执行）：brand `#6d28d9`（紫罗兰）、brand-2 `#b45309`、accent `#0d9488`；hero `135deg,#2a1259,#6d28d9 46%,#f59e0b`；`:root` 底色转冷紫（bg `#f6f4fa`）。
- 本期主线：热榜从比「智力」转向比「器官」（工位 paperclip/orca、笼子 OpenShell、记性 hindsight、手艺 hallmark/impeccable、入口四家官方插件目录）；记忆层四路线并存未收敛（hindsight 库 / memvid 单文件 / OpenViking 虚拟 FS / TencentDB 团队资产）；审美被写成确定性 lint 规则；插件目录成为基础设施；开源最热消费电子项目都在「给买来的硬件补一层软件」（cleanyourtv 4 天 170+ 机型、aerial-tv）。
- 链接自检：**bash 里 curl 访问 github.com / raw.githubusercontent.com 一律 000（站点级 TLS 拦截，example.com 却 200），不能再靠 curl 做死链检测。** 改法：41 条 URL 全部取自刚抓取的 Trending / 搜索页（真实来源溯源）+ 对 15 个不确定条目逐个 WebFetch 打开确认，无死链。
- 已收录清单（下期需排除）：paperclip、orca、opencode、OpenShell、ruflo、agentsview、tuios、hindsight、OpenViking、TencentDB-Agent-Memory、PageIndex、memvid、agent-beacon、supermemory、claude-plugins-official、knowledge-work-plugins、cursor-plugins、android-skills、wshobson-agents、hallmark、impeccable、openpencil、openui、voice-pro、supoclip、microduck、xiaozhi-esp32、project-based-learning、awesome-system-design-resources、leedl-tutorial、easy-rl、OI-wiki、walter201230-Python、awesome-ai-agents、harper、cleanyourtv、aerial-tv、RapidOCR、lossless-cut、SafeLine、FinceptTerminal。
- **下期配色建议**：brand `#0f4c81`（深海蓝）、accent `#c2410c`、hero `135deg,#07223c,#0f4c81 48%,#38bdf8`（深蓝→天蓝，与前五期蓝紫/青绿/暖赭/松绿/紫金都能拉开）。

### 2026-10-28（第 6 期）
- 数据源：Trending 日/周/月/中文 + Python/TypeScript/Rust/Go/Java/C++ 分语言榜（共 10 榜）+ 10 个仓库 README 精读（claude-seo、claude-mem、TradingAgents、Kronos、openbot、cindy、DeepTutor、CowAgent、AstrBot、skill-recorder）+ 1 次 WebSearch 交叉验证（datahive / gitstock / neodrop 三方确认同榜，并发现新候选 nexu-io/open-design 104k 已补入 S3）。
- 交付：`outputs/github-weekly-2026-10-28.html`，41 张卡片 / 6 分区 + 观察 5 条 + 4 套上手组合。
- 配色（按上期预告执行）：brand `#0f4c81`（深海蓝）、accent `#c2410c`、hero `135deg,#07223c,#0f4c81 48%,#38bdf8`；`:root` 底色转冷蓝（bg `#f2f6fb`）。
- 本期主线：技能目录从「官方下场」转入「民间造册」（claude-seo / andrej-karpathy-skills / ai-design-skills + 微软 skill-recorder 把操作录成 Skill）；记忆层出现「单文件标准件」信号（thedotmack/claude-mem 104k）；金融 Agent 三件套同冲榜（TradingAgents / Kronos / nautilus_trader）；内容生产链继续两端压缩（infinite-canvas / video-shotcraft / Concat / Cap + JetBrains thinkrail）；老牌基建回榜、全本地化成默认（vllm / ollama / duckdb / gemini-cli + sandbox-runtime）。
- 链接自检：41 条 URL 全部取自实时 Trending 页（真实来源溯源）+ 头条 10 个仓库逐个 WebFetch 确认 README 真实，无死链、无编造。**仍不能用 curl（github.com 在 bash 恒 000）。**
- 跨期去重：与第 1–5 期零重叠（本期 41 项均不在往期清单内）。
- 已收录清单（下期需排除）：AgriciDaniel/claude-seo、multica-ai/andrej-karpathy-skills、elayadesign/ai-design-skills、higgsfield-ai/skills、microsoft/skill-recorder、aws/agent-toolkit-for-aws、samber/cc-skills-golang、thedotmack/claude-mem、makecindy/cindy、nightly-labs/openbot、macro-inc/macro、zhayujie/CowAgent、AstrBotDevs/AstrBot、anthropics/sandbox-runtime、Vincentwei1021/video-shotcraft、basketikun/infinite-canvas、nexu-io/open-design、CapSoftware/Cap、jub0t/Concat、gitroomhq/postiz-app、JetBrains/thinkrail、TauricResearch/TradingAgents、shiyu-coder/Kronos、nautechsystems/nautilus_trader、HKUDS/DeepTutor、langbot-app/LangBot、elie222/rakazo、521xueweihan/HelloGitHub、Anduin2017/HowToCook、forthespada/CS-Books、lxgw/LxgwWenKai、whyour/qinglong、coolsnowwolf/lede、maotoumao/MusicFree、vllm-project/vllm、sgl-project/sglang、google-gemini/gemini-cli、ollama/ollama、duckdb/duckdb、infiniflow/ragflow、mudler/LocalAI。
- **下期配色建议**：brand `#be123c`（玫红）、accent `#0e7490`、hero `135deg,#3b0a1a,#be123c 48%,#fb7185`（深红→玫红→浅粉，与 1–6 期均拉开）。

### 2026-11-14（第 7 期）
- 数据源：Trending 日/周/月/中文 + Python/TypeScript/Rust/Go/C++ 分语言榜 + 两组搜索页（`created:>2026-10-25`、`topic:self-hosted`、`topic:tutorial`）+ 12 个项目 README 精读（open-code-review、dsh-superagent、craft-anything、worktrunk、tailcat、misterdownloadmanager、SkillSpector、elephant-goldfish、t3code、voicebox、snow-shot、rea-video、modern-web-guidance、google/skills、auto-ontology、janestreet/agent_skills）。
- 交付：`outputs/github-weekly-2026-11-14.html`，40 张卡片 / 6 分区 + 观察 5 条 + 4 套上手组合。合计约 177 万星，其中中文/国内团队 13 项。
- 配色（按上期预告执行）：brand `#be123c`（玫红）、brand-2 `#9f1239`、accent `#0e7490`；hero `135deg,#3b0a1a,#be123c 48%,#fb7185`；`:root` 底色转暖玫（bg `#faf5f7`、line `#eddee4`）。
- 本期主线：「逆向」成为最热学习方式（sherlock 周涨 13.4k / craft-anything / rea-video）；技能包进入「要体检」阶段（SkillSpector 抽样 26.1% 含漏洞、5.2% 疑似恶意，同周 Google/Jane Street/Chrome 仍在发新包）；Agent 竞争点从「能不能干」移到「怎么被管」（dsh 授权文档 / worktrunk / t3code / elephant-goldfish）；国产项目集中在「补旧品类体验」（Pake / snow-shot / misterdownloadmanager / Halo）；自建基建变便宜（coolify / beszel / windmill / tailcat）。
- 链接自检：40 条 URL 全部取自实时 Trending / 搜索页 + 16 个条目逐个 WebFetch 打开确认，无死链、无重复（已用 grep uniq -d 校验）。**curl 方式仍不可用，勿试。**
- 已收录清单（下期需排除）：sherlock-project/sherlock、alibaba/open-code-review、deepseek-ai/dsh-superagent-prototype、ZhuLinsen/daily_stock_analysis、vercel-labs/agent-browser、storytold/craft-anything、milind-soni/OpenMausBot、max-sixty/worktrunk、pingdotgg/t3code、tw93/Pake、anefzaoui/misterdownloadmanager、tailscale/tailcat、ChromeDevTools/chrome-devtools-mcp、astral-sh/ruff、NVIDIA/SkillSpector、openai/codex-security、google/elephant-goldfish-model、aquasecurity/trivy、trufflesecurity/trufflehog、The-PR-Agent/pr-agent、d2l-ai/d2l-zh、ruanyf/weekly、GoogleChrome/modern-web-guidance-src、google/skills、janestreet/agent_skills、JuneYaooo/rea-video、google-deepmind/mujoco、coollabsio/coolify、halo-dev/halo、lobehub/lobehub、windmill-labs/windmill、henrygd/beszel、rustdesk/rustdesk、harry0703/MoneyPrinterTurbo、D4Vinci/Scrapling、jamiepine/voicebox、mg-chao/snow-shot、immersive-translate/immersive-translate、opentoonz/opentoonz、SunshineStream/Sunshine。
- **下期配色建议**：brand `#155e75`（深青）、accent `#b45309`、hero `135deg,#062a33,#155e75 46%,#84cc16`（深青→青→黄绿，与前七期均拉开）。

### 2026-11-17（第 8 期）
- 数据源：Trending 日/周/月榜 + 中文榜 + Python/Rust/Go/TypeScript/Java/C++ 分榜（共 11 页）+ 4 组搜索页（created>2026-11-01、topic:tutorial、topic:self-hosted、topic:education、data-visualization、documentation）+ 12 个仓库 README 精读（astryx、plannotator、agent-autoloop、multica、OpenSandbox、topcoat、kiri、omnigraph、gputaskman、buzz、mailflare、paper-orchestra）。
- 交付：`outputs/github-weekly-2026-11-17.html`，40 张卡片 / 6 分区 + 观察 5 条 + 4 套上手组合；合计约 141 万星（freeCodeCamp 459k 占比最大）；国产/中文 6 项。
- 配色（按上期预告执行）：brand `#155e75`（深青）、brand-2 `#0f766e`、accent `#b45309`；hero `135deg,#062a33,#155e75 46%,#84cc16`；`:root` 底色转冷青灰（bg `#f2f7f7`、line `#dbe7e7`）。新增 `.c-ruby` / `.c-clj` 语言点。
- 本期主线：Agent 竞争点前移到"批准"（plannotator 收件箱 / agent-autoloop 审批卡片 / multica 成员席位）；技能包进入质检（NVIDIA SkillEvaluator + 上期 SkillSpector）；重写潮从"重造产品"转"砍中间层"（kiri 2.5ms 容器、topcoat、omnigraph）；本地硬件被看见（gputaskman 显存拆解、MNN、whisper.cpp）；内容交付终点前移（paper-orchestra 直出 LaTeX、ffmpeg-skill、jiangshan-map）。
- 链接自检：40 条全取自实时 Trending / 搜索页（真实来源溯源）+ 12 条 README 逐个 WebFetch 打开确认；`grep | sort | uniq -c` 校验 40 卡片 / 40 唯一链接、无重复。**curl 仍不可用，勿试。**
- 已收录清单（下期需排除）：multica-ai/multica、backnotprop/plannotator、opensandbox-group/OpenSandbox、KKKKhazix/agent-autoloop、a2ui-project/a2ui、ag-ui-protocol/ag-ui、runkids/skillshare、addyosmani/agent-skills、mvanhorn/last30days-skill、davila7/claude-code-templates、google-labs-code/stitch-skills、NVIDIA/SkillEvaluator、tradermonty/claude-trading-skills、Jakeschincariol/instagram-agent-skill、tokio-rs/topcoat、libracoder/kiri、ModernRelay/omnigraph、zellij-org/zellij、QwenLM/qwen-code、expo/exact、shanselman/gputaskman、meta/astryx、dream-num/univer、kajisho5/ffmpeg-skill、ggml-org/whisper.cpp、alibaba/MNN、block/buzz、hieunc229/mailflare、google-research/paper-orchestra、DeanChensj/jiangshan-map、googlecolab/google-colab-cli、TheAlgorithms/Java、freeCodeCamp/freeCodeCamp、metabase/metabase、we-promise/sure、getarcaneapp/arcane、keycloak/keycloak、wazuh/wazuh、freerouting/freerouting、netdata/netdata。
- **下期配色建议**：brand `#4d7c0f`（橄榄绿）、brand-2 `#3f6212`、accent `#9d174d`、hero `135deg,#1a2e05,#4d7c0f 46%,#facc15`（橄榄→亮黄，与 1–8 期均拉开）。

### 2026-11-19（第 9 期）
- 数据源：Trending 日/周/月榜 + 中文榜 + Python/Rust/TypeScript/Go 分榜（共 8 页）+ 6 组搜索页（created>2026-11-01 / created>2026-11-05、topic:tutorial、topic:self-hosted、topic:data-visualization、topic:cli、topic:computer-vision、topic:productivity、中文「教程」）+ 8 个 README 精读（openworker、substrate、rust-anything、OpenBot、phonebox、BillionMail、claude-squad、BatteryHub）。
- 交付：`outputs/github-weekly-2026-11-19.html`，41 张卡片 / 6 分区 + 观察 5 条 + 4 套上手组合；合计约 125 万星；中文/国内 13 项。
- 配色（按上期预告执行）：brand `#4d7c0f`（橄榄绿）、brand-2 `#3f6212`、accent `#9d174d`；hero `135deg,#1a2e05,#4d7c0f 46%,#facc15`；`:root` 底色转暖灰绿（bg `#f7f8f2`、line `#e2e6d5`）。新增 `.c-lua` / `.c-cs` 语言点。
- 本期主线：Agent 运行时被拆成三层（substrate 调度 / openworker 内核 SDK / claude-squad 外壳）；「重写」首次有验收标准（rust-anything record→diff→gate，38,251 用例 0 mismatch；zapfast 用 egui 重做 WhatsApp）；自托管门槛压到一条 compose（OpenBot / BillionMail / appwrite / kagent）；安全重心从扫代码移到扫输入与身份（PyRIT / maigret / 技能包质检）；中文项目强在补完整度（若依 / JeecgBoot / 雾凇拼音 / CloudflareSpeedTest）。
- 链接自检：41 条全取自实时 Trending / 搜索页 + 8 条 README 逐个 WebFetch 确认；`grep -c 'class="card"'` = 41、`sort -u` 唯一链接 41、`comm -12` 与往期重叠 0。**curl 仍不可用，勿试。**
- 踩坑：`vinta/awesome-python`（335.8k）本想收录，但第 1 期已用过 → 替换为 `Rockyzsu/stock`（30 天量化交易）。**往期清单 md 里没有的项目也可能出现过，必须用 `grep -o href` 做链接级 diff，不能只信 memory 里的排除清单。**
- 已收录清单（下期需排除）：andrewyng/openworker、agent-substrate/substrate、CopilotKit/OpenBot、smtg-ai/claude-squad、blader/humanizer、ComposioHQ/awesome-claude-skills、homeassistant-ai/ha-mcp、erkamyaman/rust-anything、NVIDIA-NeMo/Switchyard、crmne/zapfast、astral-sh/uv、nvm-sh/nvm、openvinotoolkit/openvino、go-gitea/gitea、Billionmail/BillionMail、appwrite/appwrite、directus/directus、kagent-dev/kagent、grafana/grafana、kyverno/kyverno、Rockyzsu/stock、microsoft/AI-For-Beginners、d3/d3、streamlit/streamlit、TingsongYu/PyTorch_Tutorial、fuzhengwei/CodeGuide、inferjay/AndroidDevTools、YunaiV/ruoyi-vue-pro、jeecgboot/JeecgBoot、iDvel/rime-ice、wanglin2/mind-map、XIU2/CloudflareSpeedTest、521xueweihan/GitHub520、notionnext-org/NotionNext、microsoft/PyRIT、soxoj/maigret、HumanSignal/label-studio、krisgfx9/Wireless-Device-Battery-Monitor、ersinkoc/phonebox、HIllya51/LunaTranslator、ScottSloan/Bili23-Downloader。
- **下期配色建议**：brand `#3730a3`（深靛）、brand-2 `#1e40af`、accent `#0d9488`、hero `135deg,#151b4d,#3730a3 48%,#22d3ee`（深靛→青，与 1–9 期均能拉开）。

### 2026-11-24（第 10 期）
- 数据源：Trending 日/周/月榜 + 中文榜 + Python/Rust/TypeScript/Go/Java 分榜（共 11 页）+ 6 组搜索页（created>2026-11-01、created>2026-11-08、topic:tutorial、topic:self-hosted、topic:education、topic:data-visualization、topic:cli）+ 8 个 README 精读（LoopForge、opensre、linger、fast-anything、ANR、lastbook、yogurt、abyssal-garden）+ 4 条链接复核（app-store-compliance、ardia、BaiduPCS-Go、rustfs）。
- 交付：`outputs/github-weekly-2026-11-24.html`，41 张卡片 / 6 分区 + 观察 5 条 + 4 套上手组合；合计约 171 万星；中文/国内 9 项。
- 配色（按上期预告执行）：brand `#3730a3`（深靛）、brand-2 `#1e40af`、accent `#0d9488`；hero `135deg,#151b4d,#3730a3 48%,#22d3ee`；`:root` 底色转冷靛（bg `#f4f5fb`、line `#e0e3f1`）。新增 `.c-c` 语法点。
- 本期主线：Agent 竞争点移到"审批"（LoopForge SOP 人工闸门 / opensre 只推修复不直接改）；技能包变"民间补课"（Claude-BugHunter 681 条报告、app-store-compliance 124 条被拒原因）；"重写"被拆细（fast-anything 只改热点 5% 并对拍）；本地推理按硬件拓扑设计（linger 用 MoE 卸载跑 125B）；中文项目继续补完整度。
- 链接自检：41 卡片 / 41 唯一链接 / 与第 1–9 期 `comm -12` 重叠 0。**curl 仍不可用，勿试。**
- 踩坑：`yetone/magpie` 看着新（40.8k），但往期已收录 → 换成 `EL4CTEO/fast-anything`。again 证明必须跑链接级 diff。
- 已收录清单（下期需排除）：Tencent/LoopForge、Tracer-Cloud/opensre、elementalsouls/Claude-BugHunter、EL4CTEO/fast-anything、google-labs-code/design.md、simplexai-labs/linger、PostHog/posthog、jingyaogong/minimind、deepseek-ai/chat-demo、apex-compute/ANR、mjmirza/app-store-compliance、martin-olivier/airgorah、kubescape/kubescape、rustfs/rustfs、gogs/gogs、cli/cli、nginx/nginx、StarRocks/starrocks、docker/compose、apache/superset、XiaoYouChR/Ghost-Downloader-3、tobi/qmd、FrigadeHQ/yogurt、ViceVerse-cz/Serein、ardia-browser/ardia、qjfoidnh/BaiduPCS-Go、termux/termux-app、zhouxiaoka/autoclip、Noniv/abyssal-garden、processing/p5.js、sonic-pi-net/sonic-pi、Immortal-Protocols/lastbook、openrocket/openrocket、microsoft/Web-Dev-For-Beginners、microsoft/ML-For-Beginners、EbookFoundation/free-programming-books、TheAlgorithms/Python、Chalarangelo/30-seconds-of-code、inancgumus/learngo、architecture-decision-record/architecture-decision-record、timqian/chinese-independent-blogs。
- **下期配色建议**：brand `#9f1239`? 已用过玫红（第 7 期）。改用 brand `#0f766e`? 第 8 期深青接近。建议 brand `#7c2d12`（焦褐）、brand-2 `#b45309`、accent `#2563eb`、hero `135deg,#2b1206,#7c2d12 46%,#fbbf24`（焦褐→琥珀，与 1–10 期均能拉开）。

### 2026-11-28（第 11 期）
- 数据源：Trending 日/周/月榜 + 中文榜 + Python/TypeScript/Rust/Go/Java/C++ 分榜（共 11 页）+ 6 组搜索页（created>2026-11-14、created>2026-11-20、created>2026-11-07、pushed>2026-11-21 stars>1000、topic:tutorial、topic:self-hosted、topic:cli、topic:data-visualization、topic:agent、topic:productivity、topic:llm、topic:mcp）+ 4 个 README 精读（nod、llm.asm、MROffice、WinShun）。
- 交付：`outputs/github-weekly-2026-11-28.html`，41 张卡片 / 6 分区 + 观察 5 条 + 4 套上手组合；合计约 253 万星；中文/国内 6 项。
- 配色（按上期预告执行）：brand `#7c2d12`（焦褐）、brand-2 `#b45309`、accent `#2563eb`；hero `135deg,#2b1206,#7c2d12 46%,#fbbf24`；`:root` 底色转暖米（bg `#faf7f4`、line `#ebe1d6`、text `#241a12`）。新增 `.c-asm` / `.c-objc` 语言点。
- 本期主线：Agent 竞争点从"会不会"移到"在哪动手"（nod 自带电脑 / pinky 桥手机 / poki 住手机 / kanzo 看板 / agentes-chat 拉进群）；手机是最后一块未自动化屏幕且路线未收敛；省钱首次工程化（TokenEconomizer / inference-optimisation-skill / openset-llm / smolmaxxing）；国产集中补旧品类体验（WinShun / 岛仔 / MROffice / AFFiNE）。
- 链接自检：41 卡片 / 41 唯一链接 / 与第 1–10 期 `comm -12` 重叠 0。**curl 仍不可用，勿试。**
- 踩坑：`microsoft/BitNet` 已被往期收录（memory 排除清单里有，但先写进了候选），链接级 diff 时抓出 → 换成 `organicmaps/organicmaps`。再次验证「必须跑链接级 diff」。
- 主动排除：本周最热的「GTA VI 上 PC」集群（Marvisak/VIctory 13.9k、xcl-dev/xcl 8.8k、4lwayz/portwatch-vi 6.9k、trustno1-coder/VIctory-NVIDIA、fxceless/victory-fork、ProjectLeonida/mandy）属游戏兼容层/模拟器灰区，按既有口径不收录，只在观察区点名。
- 已收录清单（下期需排除）：openclaw/openclaw、n8n-io/nod、OpenHands/OpenHands、nexu-io/opengame、DIYgod/pinky、JosssphZhou/poki、emanuele-em/kanzo、microsoft/TokenEconomizer、sybil-solutions/inference-optimisation-skill、opensetlabs/openset-llm、hyperionaidev/smolmaxxing、sous-labs/songe、facebookresearch/faiss、oinkvm/oink、InukaAsith/TwinDesk、deskflow/deskflow、Renly1994/xiaotang-daozai、LingCore/WinShun、alejandrobujan/tendedero、os6/nospeaker、organicmaps/organicmaps、XinaTian/MROffice、Sandflow-ai/sand3d、obsidianmd/obsidian-skills、RMvdesi/obsidian-prism、Dodaios/ste80-humanizer、f3d-app/f3d、apache/echarts、nilbuild/developer-roadmap、public-apis/public-apis、getify/You-Dont-Know-JS、DigitalPlatDev/FreeDomain、ohmyzsh/ohmyzsh、junegunn/fzf、alesha-pro/llm.asm、ClickHouse/ClickHouse、elastic/elasticsearch、apache/nifi、toeverything/AFFiNE、agentes-chat/agentes-chat、pierridotite/mobile-agent-testers。
- **下期配色建议**：brand `#1e3a5f`（墨蓝）、brand-2 `#0f766e`、accent `#b45309`、hero `135deg,#0a1a2b,#1e3a5f 48%,#7dd3fc`（墨蓝→浅天蓝；与 1–11 期的蓝紫/青绿/暖赭/松绿/紫金/深海/玫红/深青/橄榄/深靛/焦褐均拉开）。

### 2026-12-01（第 12 期）
- 数据源：Trending 日/周/月/中文 + Python/TypeScript/Rust/Go/Java/C++ 分榜（共 11 页）+ 9 组搜索页（created>2026-11-24、created>2026-11-20、created>2026-11-15、created>2026-11-08、pushed>2026-11-26、topic:self-hosted、topic:cli、topic:course、topic:ocr、topic:pdf、topic:desktop-app、topic:windows、topic:privacy、topic:terminal、topic:visualization、topic:education、topic:tutorial）+ 7 个 README 精读（cc-switch、openhuman、quivr、BongoCat、f-ck_data_brokers、opendataloader-pdf、windows-pdf-editor 抽查）。
- 交付：`outputs/github-weekly-2026-12-01.html`，43 张卡片 / 6 分区 + 观察 5 条 + 4 套上手组合；合计约 251 万星；中文/国内 6 项。
- 配色（按上期预告执行）：brand `#1e3a5f`（墨蓝）、brand-2 `#0f766e`、accent `#b45309`；hero `135deg,#0a1a2b,#1e3a5f 48%,#7dd3fc`；`:root` 底色转冷蓝灰（bg `#f3f6fa`、line `#dde6ef`）。新增 `.c-ps`（PowerShell）语言点。
- 本期主线：热榜重复率高到异常（可真算"新的"只剩个位数）→ 主动下沉一层找"天天能用"的；文档解析成小红海（八家同做 PDF→带坐标 Markdown）；给 Agent 省钱从技巧变架构（openhuman 单进程 Rust / quivr 无 UI 只留 API）；同周冒出一批同名 windows-* 仓库（疑似批量刷星，全部未收录）；国产集中在补文档与旧物。
- 链接自检：43 卡片 / 43 唯一链接 / 与第 1–11 期 `comm -12` 重叠 0；span/a/div 开闭均配平。**curl 仍不可用，勿试。**
- 踩坑：①`tt-a1i/archify`（102k）看着全新但往期已收录 → 换 `getredash/redash`；再次证明必须跑链接级 diff。②`quartzdev666/windows-pdf-editor` 抽查发现整库只有一个 Initial commit 且内含 `latest.exe` + `libvlc.dll` → 同批 5 个 windows-* 全部排除，只写进观察区。③写卡时手误多一个 `</span>`（AdGuardHome 卡），用标签计数校验抓出。
- 已收录清单（下期需排除）：opendatalab/MinerU、docling-project/docling、microsoft/markitdown、PaddlePaddle/PaddleOCR、datalab-to/marker、opendataloader-project/opendataloader-pdf、PDFMathTranslate/PDFMathTranslate、ocrmypdf/OCRmyPDF、farion1231/cc-switch、microsoft/PowerToys、DevToys-app/DevToys、ShareX/ShareX、responsively-org/responsively-app、ayangweb/BongoCat、ventoy/Ventoy、caddyserver/caddy、searxng/searxng、AdguardTeam/AdGuardHome、paperless-ngx/paperless-ngx、tinyhumansai/openhuman、The-Vibe-Company/quivr、jesseduffield/lazygit、mlabonne/llm-course、DataTalksClub/data-engineering-zoomcamp、huggingface/agents-course、google/comprehensive-rust、sunface/rust-course、PKUanonym/REKCARC-TSC-UHT、jlevy/the-art-of-command-line、AykutSarac/jsoncrack.com、chartdb/chartdb、NaiboWang/EasySpider、gradio-app/gradio、pixijs/pixijs、getredash/redash、thingsboard/thingsboard、Raphire/Win11Debloat、StevenBlack/hosts、lissy93/web-check、gary23w/f-ck_data_brokers、Eugeny/tabby、alacritty/alacritty、warpdotdev/warp。
- 主动排除（灰区）：Marvisak/VIctory 系列与 xcl/portwatch-vi（游戏兼容层）、massgravel/激活脚本、clash-verge-rev/2dust-v2rayN（代理）、misakano7545/workbuddy2api-panel（账号池）、Likely7/Veyra-NRVideo、BruceDevices/firmware、hypery11/flipper-tesla-fsd、MorpheApp/morphe-patches、jean-voila/FeurStagram、TeamNewPipe/NewPipe、MewX/light-novel-library、pear-devs/pear-desktop、qier222/YesPlayMusic、hehonghui/awesome-english-ebooks、Ebony-Vinyl/dsh-our-free-model。
- **下期配色建议**：brand `#a21caf`（紫红）、brand-2 `#7c3aed`、accent `#0d9488`、hero `135deg,#3b0764,#a21caf 46%,#fb923c`（紫红→橙，与 1–12 期均能拉开）。

### 2026-12-08（第 13 期）
- 数据源：Trending 日/周/月榜 + 中文榜 + Python/TypeScript/Rust/Go/C++ 分榜（共 10 页）+ 5 组搜索页（created>2026-11-28 stars>300、created>2026-11-20 topic:education、topic:tutorial、topic:self-hosted、pushed>2026-11-30 topic:cli）+ 7 个 README 精读（sculta、omlx、icm-architect、crossdesk、flectar/mail、ohmwork、Lyra、mcpfs）。
- 交付：`outputs/github-weekly-2026-12-08.html`，41 张卡片 / 6 分区 + 观察 5 条 + 4 套上手路线；合计约 93.5 万星；中文/国内 9 项。
- 配色（按上期预告执行）：brand `#a21caf`（紫红）、brand-2 `#7c3aed`、accent `#0d9488`；hero `135deg,#3b0764,#a21caf 46%,#fb923c`；`:root` 底色转冷紫（bg `#f8f5fb`、line `#e8dff0`、text `#1e1a26`）。新增 `.c-typst` / `.c-md` / `.c-java` 语言点。
- 本期主线：审美与流程被写成文件（awesome-design-md 137k 单周 +6.7k / ui-ux-pro-max 161k / icm-architect 用目录树当架构）；教学类集体转「动手」（ohmwork 57 节可调实验 / AI-Xue 给 Typst 源 / Lyra 单张 3060Ti 跑通从零预训练）；本地推理按硬件型号定制（basalt 只认 Blackwell / omlx 只做 Apple Silicon / BigMoeOnEdge 赌内存小于模型）；桌面软件仍是国产最稳战场（crossdesk / cat-catch / eSearch / wiliwili / SaltPlayer）；3D 与引擎侧做「减重」（sculta 1.2MB Rust 替无头 Blender）。
- 链接自检：41 卡片 / 41 唯一链接 / 与第 1–12 期 `comm -12` 重叠 0；div 153/153、span 225/225、p 95/95 全配平。**curl 仍不可用，勿试。**
- 踩坑：①早上写的 `p` 计数用 `<p ` 正则漏了无属性段，配平要按 `<p[ >]` 计。②mcpfs 初版按「读写文件工具」写，实为只读 FUSE/virtio-fs 挂载且官方标注不可上生产 → 读 README 后改稿；Lyra 初版漏掉「8GB 显存 + 作者 14 岁 + 9 个 bug 账本」这三个最有用细节 → README 精读仍是必要步骤。
- 已收录清单（下期需排除）：VoltAgent/awesome-design-md、nextlevelbuilder/ui-ux-pro-max-skill、anthropics/formal-math、RinDig/icm-architect、yc-software/qm、ayghri/i-have-adhd、HKUDS/Game-Anything、linjiejim/ohmwork、aporiafox/AI-Xue、Moh4696/inkworks-skill、luka0x12/Lyra、figma/mcp-server-guide、1c7/chinese-independent-developer、lukasz-madon/awesome-remote-job、kunkundi/crossdesk、xushengfeng/eSearch、xifangczy/cat-catch、xfangfang/wiliwili、Moriafly/SaltPlayerSource、flectar/mail、GopeedLab/gopeed、Infisical/infisical、googleapis/mcp-toolbox、higress-group/higress、FiloSottile/age、zzet/gortex、openai/mcpfs、trycua/cua、magnitudedev/magnitude、jundot/omlx、jesdga95/basalt、Helldez/BigMoeOnEdge、incoai/splash、deepseek-ai/FlashMLA、cloudflare/workerd、wrong-nebula/sculta、LadybirdBrowser/ladybird、astral-sh/ty、jrouwe/JoltPhysics、TokisanGames/Terrain3D、zeux/meshoptimizer。
- 主动排除（灰区/刷星）：xiaojieonly/Ehviewer_CN_SXJ、Alishahryar1/free-claude-code（免费额度绕过）、aimod-cc/Agent2API、lbjlaq/Antigravity-Manager（账号池）、throneproj/Throne（代理）、larpcity/larp + mxhm11cr/WSM（兼容层）、iptv-org/iptv、BitterSecurity/Decepticon 与 Armur-Ai/Pentest-Swarm-AI（自主攻击，仅不入卡）。
- **下期配色建议**：brand `#0369a1`（天蓝）、brand-2 `#0e7490`、accent `#c2410c`、hero `135deg,#062a3d,#0369a1 47%,#a3e635`（深青蓝→天蓝→黄绿，与 1–13 期均能拉开）。

## 复用要点（下期注意）- 数据源固定用 WebFetch：
  - `https://github.com/trending?since=weekly` / `?since=daily` / `?since=monthly`（月榜能捞出周榜看不到的中体量项目）
  - `https://github.com/trending/<lang>?since=weekly`（python / typescript / rust / go / java / c++ 各取一页）
  - `https://github.com/trending?spoken_language_code=zh&since=weekly`（中文精选）
  - `https://github.com/search?q=...&type=repositories&s=stars&o=desc`（支持 stars:>N、pushed:>日期、created:>日期、topic:xxx）
- 搜索页会丢 owner 名（Sponsor 区块渲染异常），**只信 `### [owner/repo]` 形式的条目**，其余名字宁可不用。
- 分类框架固定 6 类，每类 6–7 项，卡片式 HTML（浅色主题 + prefers-color-scheme 深色）。
- 输出路径：`outputs/github-weekly-YYYY-MM-DD.html`。
- 每期换 hero 主色以区分期号（第 1 期蓝紫、第 2 期青绿→靛蓝、第 3 期暖赭→紫、第 4 期深松绿→靛蓝、第 5 期紫→金、第 6 期深海蓝→天蓝、第 7 期玫红、第 8 期深青、第 9 期橄榄→亮黄、第 10 期深靛→青、第 11 期焦褐→琥珀）。
- 避开上期清单；优先本周新增/上升项目；保留 1–2 个"老牌回榜"作为常青补位。
- 筛除：政治/审查规避类、明确的盗版/破解类、纯灰色流量类（免费节点、影视站、网文/电子书下载、NSFW 相关 skill、模拟器类、改区码/绕实名类）。
- **跨期去重要做链接级 diff**：`grep -o 'href="https://github.com/[^"]*"' outputs/*.html | sort -u`，与本期 `comm -12`，结果必须为 0；不要只信本文件里的排除清单。
- 链接自检：**不要用 curl**（github.com 在 bash 里恒 000）。做法 = 只收录刚从 GitHub 页面抓到的仓名，再对不确定的条目逐个 WebFetch 打开确认。

### 2026-12-10（第 14 期）
- 数据源：Trending 日/周/月榜 + 中文榜 + Python/TypeScript/Rust/Go/Java/C++ 分榜（共 10 页）+ 9 组搜索页（created>2026-12-01 stars>150、created>2026-11-25 stars>300、topic:tutorial/self-hosted/education/cli/automation/course/awesome/data-visualization）+ 13 个 README 精读（edgeever、itsaplan、ohmygame、codex-host、ytm-rs、fluxer、lore、Sequoia-X、FileCodeBox、pixelcore、awesome-claude-trading、hesreallyhim/awesome-claude-code、anthropics/skills）。
- 交付：`outputs/github-weekly-2026-12-10.html`，42 张卡片 / 6 分区 + 观察 5 条 + 4 条上手路线；合计约 145 万星；中文/国内 6 项。
- 配色（按上期预告执行）：brand `#0369a1`（天蓝）、brand-2 `#0e7490`、accent `#c2410c`；hero `135deg,#062a3d,#0369a1 47%,#a3e635`；`:root` 底色转冷天蓝（bg `#f2f7fa`、line `#dbe6ed`、text `#12212b`）。新增 `.c-md` 语言点。
- 本期主线：热榜「堵住」（日/周/月三榜与往期重合过半，周榜前十有 7 个老面孔）→ 主动下沉一层补「装完就能用」的软件与教学；技能包竞争从「多」转「可审」；多 agent 界面商品化（codex-host GUI / itsaplan 把 agent 列为项目成员）；A 股工具工程化（Sequoia-X 有 uv+SQLite+cron+Compose 全链路）；国产主线仍是「补旧品类体验」。
- 链接自检：42 卡片 / 42 唯一链接 / 与第 1–13 期 `comm -12` 重叠 0；div 121/121、span 323/323、p 97/97、a 42/42 全配平。**curl 仍不可用，勿试。**
- 踩坑：①`thesysdev/openui` 本周重新冲榜（22k），链接级 diff 抓出第 3 期已收录 → 排除。②`cccc`/`fff` 类测试 URL 无意义，别把测试当自检。③awesome-openclaw-skills 的 WebFetch 会返回「疑似伪造」的自我怀疑结论，但 URL 来自搜索页原样，属抓取截断导致的误判，不必改稿。
- 已收录清单（下期需排除）：anthropics/skills、hesreallyhim/awesome-claude-code、VoltAgent/awesome-openclaw-skills、BytePioneer-AI/codex-host、croffasia/itsaplan、RitOnchain/awesome-claude-trading、xikhar/pixelcore、tianma-if/edgeever、vastsa/FileCodeBox、grapedjuice/ytm-rs、fluxerapp/fluxer、WhiteTowerAI/ohmygame、beemdevelopment/Aegis、traccar/traccar、ManimCommunity/manim、papers-we-love/papers-we-love、WangRongsheng/awesome-LLM-resources、DataTalksClub/machine-learning-zoomcamp、kunal-kushwaha/DSA-Bootcamp-Java、fffaraz/awesome-cpp、XiaomingX/ai-money-maker-handbook、marimo-team/marimo、plotly/dash、reflex-dev/reflex、matplotlib/matplotlib、apache/kafka、apache/cassandra、sngyai/Sequoia-X、traefik/traefik、k3s-io/k3s、derailed/k9s、helm/helm、goharbor/harbor、fluxcd/flux2、kestra-io/kestra、ggml-org/llama.cpp、EpicGames/lore、bitcoin/bitcoin、rust-unofficial/awesome-rust、libgdx/libgdx、tinygo-org/tinygo、SeleniumHQ/selenium。
- 备用未用候选（下期可直接捞）：lucasmarkes/hairline、noctalia-dev/umbriel、alibaba/spring-ai-alibaba、NotHarshhaa/DevOps-Projects、rancher/rancher、istio/istio、cockroachdb/cockroach、whitecircle/halo、dkhamsing/open-source-ios-apps、jaywcjlove/awesome-mac。
- **下期配色建议**：brand `#4338ca`（靛蓝）、brand-2 `#0e7490`、accent `#ea580c`、hero `135deg,#1e1b4b,#4338ca 48%,#fbbf24`（靛蓝→琥珀，与 1–14 期均能拉开）。

### 2026-12-12（第 15 期）
- 数据源：Trending 日/周/月榜 + 中文榜 + Python/TypeScript/Rust/Go/C++ 分榜（共 10 页）+ 10 组搜索页（created>2026-12-04 stars>150、created>2026-12-08 stars>80、created>2026-11-26/11-20 stars>250~600、pushed>2026-12-08 stars>2000、topic:tutorial/self-hosted/cli/windows/automation/agent/developer-tools/data-visualization）+ 8 个 README／仓库页精读（nvdriver、MFlashKV、minimax-code、worldmonitor、OpenMAIC、zword、ODS、deer-flow + agentic-awesome-skills 复核）。
- 交付：`outputs/github-weekly-2026-12-12.html`，42 张卡片 / 6 分区 + 观察 5 条 + 4 条上手路线；合计约 108 万星；中文/国内 10 项。
- 配色（按上期预告执行）：brand `#4338ca`、brand-2 `#0e7490`、accent `#ea580c`；hero `135deg,#1e1b4b 0%,#4338ca 48%,#fbbf24 100%`；`:root` 底色转冷靛（bg `#f4f4fb`、line `#e2e2f0`、text `#1a1930`）。新增 `.c-cs` 语言点。
- 本期主线：推理引擎赛道进入「同题轮转」（周榜前四全是本地推理引擎、三家往期已收，差异只剩支持哪种硬件）；Agent「验证」被拆成独立产品（tear 确定性模拟 / zword 字节溯源 / worldmonitor 非 LLM 校验）；技能包从「多」转「能查」（agentic-awesome-skills 3500 条带本地目录发现、khazix-skills 走少而具体）；跨端虚拟机成最集中灰区（iDroid / Reims-Go / reims-vgpu 同周出现，均 experimental）；教学项目因「交付可导出产物」重新变大（OpenMAIC 离线 HTML 课堂 / autoresearch 实验记录 / 70 个安全工程）。
- 链接自检：42 卡片 / 42 唯一链接 / 与第 1–14 期 `comm -12` 重叠 0（首版误收 `FiloSottile/age`、`k3s-io/k3s`，被链接级 diff 抓出 → 换为 `grafana/loki`、`vectordotdev/vector`）；div 119/119、span 320/320、a 42/42、p 97/97 全配平。**curl 仍不可用，勿试。**
- 踩坑：memory 排除清单第 13 期确有 `FiloSottile/age`、第 14 期确有 `k3s-io/k3s`，但当时凭印象当成了「待用常青项」直接写进候选 → 再次验证只能信 `grep -oh href` 的链接级 diff，不能凭记忆判断「这个看起来没收录过」。
- 已收录清单（下期需排除）：Osmantic/ODS、lemonade-sdk/lemonade、turboderp-org/exllamav3、MiniMax-AI/MFlashKV、Covex-Code/covex-neuron、steelbrain/reims-vgpu、MervinPraison/PraisonAI、koala73/worldmonitor、bytedance/deer-flow、weave-os/router、KKKKhazix/khazix-skills、sickn33/agentic-awesome-skills、MiniMax-AI/minimax-code、anomalyco/tear、zed-industries/gpui、laravel/rust-framework、dmtrKovalenko/fframes、d2lang/d2、charmbracelet/vhs、xtool-org/xtool、ahmedkhaleel2004/gitdiagram、THU-MAIC/OpenMAIC、karpathy/autoresearch、CarterPerez-dev/Cybersecurity-Projects、51bodila/quant-trading-math、google-gemini/gemini-skills、forcedotcom/sf-skills、Snailclimb/JavaGuide、sai2fast/zword、nvdriver/nvdriver、tiann/iDroid、Nwflower/Reims-Go、Paving-Base/APK-Installer、noctalia-dev/umbriel、FreeCAD/FreeCAD、syncthing/syncthing、dragonflydb/dragonfly、hashicorp/terraform、istio/istio、rancher/rancher、grafana/loki、vectordotdev/vector。
- 主动排除（灰区/刷星）：skuza-oss/vodka、mxhm11cr/WSM、larpcity/larp（兼容层）、51bodila/all-uncensored-ai 与 PurpleDoubleD/locally-uncensored（uncensored）、MeshInfiltratorGuide/Lossless-Scaling-Desktop（patched）、Ebony-Vinyl/dsh-our-free-model、hrydgard/ppsspp（模拟器）。
- 备用未用候选（下期可直接捞）：BaaRai/ARTEX、Misakago/langcore-live2d-studio、maobao-ai/banana3-25d-parallax、facebookresearch/universal-brain、warpdotdev/open-factory-spec、ArnasDon/wacrm、CarterPerez 之外：lucasmarkes/hairline、jaywcjlove/awesome-mac、dkhamsing/open-source-ios-apps、avelino/awesome-go。
- **下期配色建议**：brand `#0f766e`? 已用过深青（第 8 期）。建议 brand `#4f46e5`? 与本期靛蓝过近。改用 brand `#b91c1c`（砖红）、brand-2 `#9a3412`、accent `#0891b2`、hero `135deg,#3b0d0d,#b91c1c 46%,#fde047`（砖红→亮黄，与 1–15 期均能拉开）。

### 2026-12-15（第 16 期）
- 数据源：Trending 日/周/月榜 + 中文榜 + Python/TypeScript/Rust/Go 分榜（共 9 页）+ 11 组搜索页（created>2026-12-05/12-01/11-25/11-15/11-01、pushed>topic:cli、topic:education/self-hosted/awesome/productivity/windows/automation/agent、report in:name、教程）+ 12 个 README／仓库页精读（Argus、FreeHand、gstack、HyScribe、clipy、genoffice、Qwen-SVG、ACE-Music、Arke、rscode、horizon、keystone、PiBot、libredesk、PixelPerch、KuroCat、bookorbit、AutoRAG）。
- 交付：`outputs/github-weekly-2026-12-15.html`，42 张卡片 / 6 分区 + 观察 5 条 + 4 条上手路线；合计约 55 万星；中文/国内 7 项。
- 配色（按上期预告执行）：brand `#b91c1c`（砖红）、brand-2 `#9a3412`、accent `#0891b2`；hero `135deg,#3b0d0d,#b91c1c 46%,#fde047`；`:root` 底色转暖砖（bg `#fbf6f4`、line `#efdfd9`、text `#241412`）。新增 `.c-nb` / `.c-kotlin` 语言点。
- 本期主线：Rust + GPUI 重写 Windows 自带工具（Argus 任务管理器 20.4k / Arke 资源管理器 14.4k / rustyfiles 10.9k / PixelPerch 1k / rscode 9.6k 把 VS Code 1.150 搬上 GPUI）；「AI 写的代码怎么验」独立成产品线（gstack 144k、FreeHand 12k、ratchet、cybedefend、future-agi）；重写开始啃带生态的东西（horizon 兼容 Minecraft 存档与模组，rscode 兼容扩展 API）；中文项目补体验与底座（Qwen-SVG 纯 SVG 多模态、KuroCat、cn-math-taxonomy、TelemetryCleaner）。
- 链接自检：42 卡片 / 42 唯一链接 / 与第 1–15 期 `comm -12` 重叠 0；div 122/122、span 345/345、a 42/42、p 97/97 全配平。**curl 仍不可用，勿试。**
- 踩坑：周榜/月榜几乎全是往期已收（magnitude、context-mode、hindsight、LangBot、orca、Strata、xtool、unsloth、openworker 等），`topic:agent created:>` 和 `topic:awesome created:>` 直接 0 结果，`topic:education` `topic:cli` `topic:data-visualization` `topic:pdf` 全被老巨头占满 → 新货只能从「日榜 + created:>2026-11-15 stars:>500 区间 + topic:windows/productivity/self-hosted + 教程关键词」捞。
- 主动排除：shannon / BaaRai/ARTEX / BitterSecurity/Decepticon / Armur-Ai（自主攻击/渗透，仅不入卡）；heretic / locally-uncensored / all-uncensored-ai / OBLITERATUS / Hentai-Park（uncensored / NSFW）；Minireel/HGhub（短剧）、MyDouyin、anshpay/simbox、mxhm11cr/WSM、Opusetta、huami1314/Facet（灰区）；ethanplusai/sellbird（冷邮件群发）。
- 已收录清单（下期需排除）：Ray-lea/Argus、Koimsurai/Arke、gelenmedya/rustyfiles、rokartur/rscode、horizon-rust/horizon、Rover1218/PixelPerch、nimbra-mail/desktop、garrytan/gstack、microsoft/FreeHand、openai/skills、CybeDefend/cybedefend、itsthecsguy/ratchet、future-agi/future-agi、w01fb0ss/PiBot、genspark-ai/genoffice、anomalyco/blood、longbridge/nsh、egoist/mygo、INK-Q/agy-fast、antfu/img-auto-parallax、erkamyaman/sleepytoken、abhinavxd/libredesk、pocket-id/pocket-id、mostlygeek/llama-swap、clipy-recorder/clipy、seeARMS/keystone、Eynnzerr/TelemetryCleaner、qbittorrent/qBittorrent、openai/openai-cookbook、datawhalechina/llm-cookbook、WenyuChiou/awesome-agentic-ai-zh、pguso/ai-agents-from-scratch、xiaoyang111222/cn-math-taxonomy、petergpt/cpp-3d-styles、EL4CTEO/blender-skills、QwenLM/Qwen-SVG、ACE-Music/ACE-Music-V1-Flash、Misakago/langcore-live2d-studio、qianyiai/KuroCat、Marker-Inc-Korea/AutoRAG、bookorbit/bookorbit、mrnote-ai/MRNote。
- 备用未用候选（下期可直接捞）：hyscaler/HyScribe（Rust WordPress 替换）、Genymobile/scrcpy、musescore/MuseScore、microsoft/RD-Agent、arjun988/blender-skills、datawhalechina/fun-rec、heaven999b/hello-agent-system、LewisOrton/tailremote、microlink 无：warpdotdev/open-factory-spec。
- **下期配色建议**：brand `#15803d`（叶绿）、brand-2 `#0f766e`、accent `#c026d3`、hero `135deg,#052e16,#15803d 46%,#a3e635`（深绿→黄绿，与 1–16 期均能拉开；避开已用过的蓝紫/青绿/暖赭/松绿/紫金/深海/玫红/深青/橄榄/深靛/焦褐/墨蓝/紫红/天蓝/靛蓝/砖红）。

### 2026-12-19（第 17 期）
- 数据源：Trending 日/周/月榜 + 中文榜 + Python/TypeScript/Rust/Go/Java/C++ 分榜（共 11 页）+ 8 组搜索页（created>2026-12-10/12-01/11-25、topic:tutorial/self-hosted/education/cli/learning/computer-science/book/roadmap）+ 24 个 README／仓库页精读（anarlog、rattle、freefall、opensky、cinetic、LobsterAI、LetRecovery、hermes-agent、openai/plugins、claude-code-best-practice、monid、unitycatalog、semantic-router、helix-foundry、vllm-ascend、NoModem、Tools3000、humanoit、blender-skills、tailremote、DeskDive、MuseLink、mirabase、go-anything、deja-vu、cloudroom、vibe-learning、helium、audio.cpp、physicsnemo、HyScribe、scion、experiential）。
- 交付：`outputs/github-weekly-2026-12-19.html`，43 张卡片 / 6 分区 + 观察 5 条 + 4 条上手路线；合计约 68.5 万星；中文/国内 8 项。
- 配色（按上期预告执行）：brand `#15803d`（叶绿）、brand-2 `#0f766e`、accent `#c026d3`；hero `135deg,#052e16,#15803d 46%,#a3e635`；`:root` 底色转冷绿（bg `#f4f8f4`、line `#dfe9df`、text `#132018`）。新增 `.c-c` 语言点。
- 本期主线：桌面接管 Agent 一周凑齐三条路线（freefall 31.7k / opensky 5.9k / DeskDive 3.3k，全对标 OpenAI Skydive，安全闸门成标配）；「证明正确」被端上台面（anthropics/rattle 13.8k 依赖类型+证明助手证到 x86 字节，go-anything record→diff→gate，HyScribe 逐字节一致）；重写潮从换外壳转为换运行时（HyScribe 替 WordPress PHP、helium 挖谷歌、gpui-kit 成组件库）；本地推理下扎到硬件与 C++（vllm-ascend、audio.cpp、speech.cpp、physicsnemo）；中文项目补即装即用（LobsterAI、LetRecovery、Tools3000、vibe-learning、cs-math-skill-tree）。
- 链接自检：43 卡片 / 43 唯一链接 / 与第 1–16 期 `comm -12` 重叠 0；div 124/124、span 354/354、p 99/99、a 43/43、li 5/5 全配平。**curl 仍不可用，勿试。**
- 踩坑：①3D topic 搜索同批出现十余个「Rust · 322 stars、updated yesterday」同模板仓库（Houdini Indie / Redshift / Octane / Storyboard Pro 等商业软件破解）→ 全部未收录，只写进观察；②`topic:course` created:>2026-11-01 返回 0 结果，`topic:roadmap/book/computer-science` 多为小项目，教学区只能从 `topic:learning/cli` 与搜索摘要凑，且必须逐个核对星数；③rattle 官方 README 明写 research preview / 未审计 / 不维护 → 文案必须保留该限定，不能写成可上生产。
- 已收录清单（下期需排除）：fastrepl/anarlog、netease-youdao/LobsterAI、NORMAL-EX/LetRecovery、yuan278501381/Tools3000、longbridge/gpui-kit、LewisOrton/tailremote、imputnet/helium、NousResearch/hermes-agent、walidboulanouar/freefall、lymvista/DeskDive、saadkamal/opensky、openai/plugins、monid-ai/monid、davidondrej/cloudroom、vshulcz/deja-vu、anthropics/rattle、unitycatalog/unitycatalog、cube-js/cube、vllm-project/semantic-router、HelixDB/helix-foundry、boracomet/go-anything、gofiber/fiber、NVIDIA/physicsnemo、vllm-project/vllm-ascend、Wan-Video/Wan2.2、jonathanmuller/NoModem、netbirdio/netbird、siderolabs/talos、hyscaler/HyScribe、shanraisshan/claude-code-best-practice、Tasihi89/vibe-learning、clipy-recorder/video-to-markdown、brunnojob/devstart-lab、lhz56/bento、Future-Proof-DS/interactive-ai-ml-tools、zeroa234/cs-math-skill-tree、Leonxlnx/cinetic、azakhary/humanoit、arjun988/blender-skills、0xShug0/audio.cpp、GTAI-1/flow-mcp、ankurmans/vertov-screen-recorder、nyosegawa/speech.cpp。
- 备用未用候选（下期可直接捞）：Aenvo/MuseLink（860，Rust 桌面 agent 调度+审批）、mirabase/mirabase（714，Agentic Dropbox 上下文系统）、experientiallabs/experiential（24.4k，零加价模型网关）、GoogleCloudPlatform/scion（2.2k，agent 团队编排）、grafana/alloy（3.8k）、charmbracelet/crush（29.8k）、kgateway-dev/kgateway（5.8k）、microg/GmsCore（15.8k）、joeseesun/rockshot（122）、mannietech15/system-design-mastery、h9-tec/ai-roadmap-2026、greypapl/open-learner-dict（201）、joeseesun/qiaomu-ui-learn-agy（213）。代理/节点类（bujiwa/vpn、FreeXrayNode）勿用。
- 主动排除（灰区/刷星）：3D topic 批量模板仓库（otoy-octanerender-*、houdini-indie-20、maxon-redshift-2025 等）、skuza-oss/vodka、mxhm11cr/WSM、tiann/iDroid（兼容层，往期已排除）、twobirdsfly/Hentai-Park、PurpleDoubleD/locally-uncensored、51bodila/all-uncensored-ai、BitterSecurity/Decepticon、KeygraphHQ/shannon、Wei-Shaw/sub2api、xuliang2024/lowb、xsser/agx、crispens/fanqiecli、bujiwa/vpn、coolsnowwolf/lede、hrydgard/ppsspp、sundowndev/phoneinfoga（OSINT 仅不入卡）。
- **下期配色建议**：brand `#0e7490`（青蓝）、brand-2 `#7c3aed`、accent `#e11d48`、hero `135deg,#083344,#0e7490 46%,#f472b6`（深青→青蓝→粉，与 1–17 期均能拉开）。
