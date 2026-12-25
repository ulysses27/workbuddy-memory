# MEMORY.md · 项目长期记忆（automation-2026-10-15-18-39-47）

## 风格库（用户认可并命名的版式预设）

| 名称 | 定位 | 规格全文 | 可视化样张 | 确立时间 |
|---|---|---|---|---|
| **风格1** | 「星海卡片」报告版式：渐变幕布 hero + 4 格指标负边距上浮 + 6 分区卡片网格 + ◆ 观察卡 + 居中 footer；浅色纸面、自动跟随暗色、零 JS 零外链 | `.workbuddy/memory/styles/风格1.md` | `outputs/风格1-样式样张.html` | 2026-10-17 |

### 风格1 速记（详细规格见上表文件）
- 来源样本：`outputs/github-weekly-2026-10-15.html`（第 1 期，蓝紫）、`outputs/github-weekly-2026-10-17.html`（第 2 期，青绿→靛蓝）。
- 核心 token：bg `#f5f7fb` / panel `#fff` / line `#e3e8f0` / text `#1a2233` / dim `#5b6779` / star `#f0a020`；卡片圆角 14、容器 1120px、卡片最小宽 340px。
- 换期号只改三件：hero 三段渐变、`--brand`、`--accent`；其余骨架不动。
- 卡片四层：`card-top`（owner/repo + ★胶囊，前两张自动金色）→ `desc` → 虚线 `why`（「为何值得看：」）→ `meta`（语言圆点 + 2~3 tag）。
- 文案要求：why 必给主观结论，sec-note 一句带画面，观察区 5 条主线。

## 约定
- 报告类产物默认优先套用 **风格1**，除非用户另行指定。
- 新增风格时沿用同一套三件套：规格 md（`.workbuddy/memory/styles/<名>.md`）+ 样张 html（`outputs/<名>-样式样张.html`）+ 本表登记。
