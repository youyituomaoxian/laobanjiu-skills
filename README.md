# laobanjiu-skills

> AI Agent Skill 合集 — 自用工作流，打包成标准 Open Agent Skill 格式，方便复用和分享。

## Skills 总览

| Skill | 一句话总结 |
|-------|----------|
| **hot-analysis** | GitHub 热门项目深度分析引擎——抓取 Trending 或指定任意项目，按 5 块框架生成交互 HTML 长页 + 海报级卡片 PNG + 素材 |
| **hot-compare** | GitHub 项目横向对比——2-5 个项目按 5 模块方法论对比，输出长页 HTML + 海报卡片 PNG + 素材 |
| **ui-pipeline** | 三阶 UI 设计流水线——taste-skill v2 定审美（dial-free，公开页走 draw/inspector，B端走 craft laws）→ UI UX Pro Max 出设计系统 → shadcn/ui 落组件，支持 6 种灵活模式 |
| **wechat-publisher** | 公众号发布一条龙——写稿+配图+审稿+排版+推微信草稿箱，单 skill 全流程/单环节/恢复三模式自动路由 |
| **adversarial-review** | 对抗性代码审查——Red Team 攻击 + Blue Team 辩护 + 主 Agent 裁决 + 自动修复 + QA 验证，6 阶段闭环 |
| **LBJ-行业分析** | 端到端行业研究——输入行业名，出 10 章交互式 HTML 报告；口径分歧矩阵 + 回源核验 + 28 项结构门禁，所有数字可回溯 |
| **LBJ-监督与被监督** | 跨窗口/跨模型 AI 监督协议——执行侧产标准化「监督交接卡」（断言表+证据+自报弱点），监督侧对抗审计逐条验证，PASS/FAIL/SUSPECT 结构化报告 |
| **lbj-narrative-director** | 电影级叙事导演提示词资产——Step1~4 场景/弧线/调度/关键帧分析，生成中英九宫格分镜、Seedance 2.5 / Hailuo H3 视频提示词与单格补生成 Prompt；时长按剧情与表演预算，并以情绪表现四则落地表演；只出文字，不生成图/视频 |
| **lbj-ensemble-action-director** | 群像动作导演 v0.1（试验版，独立完整版）——自带叙事导演基础规则与 Seedance 2.5 / Hailuo H3 模板，并补充多角色 roster、参考预算（H3 ≤9 图 / ≤12 文件）、空间连续性、动作因果与多角色验收；不依赖其他 skill |
| **LBJ-角色设计** | IP 角色设计 → 角色设定分析 → 多视图生图提示词：A 单张设定集 / B 锚点主图 + 分视角单视图，四种风格，适配 GPT Image 2.5 / Seedream |

> ⚠️ 每次新增 Skill 时，同步更新此总览表。

---

## 📊 hot-analysis — GitHub 开源项目深度分析引擎

一条指令，**三种模式**：抓取热门趋势、指定项目深度分析、一键生成科普素材。全部输出**带交互的深色极简风 HTML 报告**。

> v2 更新：单项目分析新增 README 内容获取 + 分析深度选择 + 海报卡片 PNG 导出（1080×810 固定画布，Playwright 截图）

### 核心能力

| 模式 | 触发方式 | 产出 |
|------|---------|------|
| 🔥 **热门趋势分析** | 用户说「热门分析」 | 抓取 GitHub Trending Top 3 项目，去重检测后深度分析，输出交互 HTML 报告 |
| 🎯 **单项目指定分析** | 用户说「分析项目 owner/repo」或粘贴 GitHub URL | 指定任意项目获取元数据，AI 按 5 块框架深度分析，输出同款 HTML 报告 |
| 📦 **素材一键生成** | 在热门分析完成后自动询问，或说「生成素材」 | 为每个项目生成 GPT-image2 生图提示词（英文，9:16 竖版）+ 300 字口播文案（中文），打包到分类目录 |

### 交互式 HTML 报告特性

生成的报告不是静态文档，而是**带完整交互的独立 HTML 页面**：

- **5 个 Tab 切换** — 这是什么 / 快速上手 / 真实任务 / 同类对比 / 暗坑与进阶（CSS-only radio hack，零依赖）
- **明暗主题切换** — localStorage 持久化偏好
- **统计数字滚动动画** — IntersectionObserver 驱动的计数器
- **折叠全文** — details/summary 元素查看完整分析
- **浮动回到顶部** — 滚动超 600px 显示
- **响应式设计** — 768px / 420px 双断点适配移动端
- **无障碍支持** — prefers-reduced-motion

### 视觉设计系统

双重设计体系叠加，确保每一个输出的页面都具有一致性：

**🎨 Taste-Skill 审美体系：**
- HSL 变量化色彩（`--hue/--sat/--lum`），一次改色相全局变色
- Type Scale 1.25 Major Third 字体层级
- 4px 间距网格
- 卡片交错旋转 ±0.3deg 打破模板感
- 三级表面质感递进（surface/surface2/surface3）

**✨ UI UX PRO MAX 工程体系：**
- 玻璃拟态卡片（backdrop-filter + 边缘高光）
- 弹性 spring 动效（`cubic-bezier(0.34, 1.56, 0.64, 1)`）
- 多层阴影体系（shadow-xs/sm/glow）
- 三级圆角体系（--corner-sm: 8px / --corner-md: 14px / --corner-lg: 20px）

### 分析框架

每个项目按 **5 块结构**深度解析，严格参照 `reference/软件工具学习.md`：

1. **这是什么** — 一句话定义 + 消灭了什么麻烦 + 最适合的 3 个场景 + 绝对不适合做的事
2. **快速上手** — 最简安装命令 + 第一个成功操作验证 + 实用技巧
3. **真实任务** — 3 个典型任务（以前怎么做 vs 用这个工具怎么做）难度递进
4. **同类对比** — 相似工具选择建议 + 黄金搭档推荐
5. **暗坑与进阶信号** — 反人类设计 + 常见误区 + 进阶学习资源

### 快速开始

```bash
# 克隆
git clone https://github.com/youyituomaoxian/laobanjiu-skills.git
cd laobanjiu-skills/hot-analysis

# 模式一：热门分析（自动抓取 + 去重 + 深度分析 Top 3）
python scripts/github_trending_weekly.py

# 模式二：指定项目分析（获取元数据，AI 后续生成 HTML 报告）
python scripts/fetch_repo_info.py owner/repo
python scripts/fetch_repo_info.py https://github.com/owner/repo

# 模式三：素材生成（基于最新报告，AI 生成提示词 + 口播文案）
python scripts/generate_material.py
```

### 输出目录结构

```
hot-analysis/
├── output/
│   ├── github_hot_analysis_YYYYMMDD_HHMM.html    # 批量分析报告
│   ├── analyze_owner_repo_YYYYMMDD_HHMM.html     # 单项目分析报告
│   ├── analyze_owner_repo_cards_YYYYMMDD_HHMM.html # 海报卡片 HTML（1080×810）
│   ├── poster_NN.png                              # 卡片导出 PNG（2160×1620 @2x）
│   ├── latest.html                                # 最新报告（始终覆盖为最新）
│   ├── _repo_owner_repo.json                      # 单项目元数据缓存（AI 读取用）
│   ├── analysis_history.json                      # 重复检测历史（60 天自动过期）
│   └── 素材输出_YYYYMMDD_HHMM/                    # 素材包（可选生成）
│       ├── 00_本期概览.md
│       ├── _projects.json
│       ├── 【HTML报告】/
│       ├── 【项目提示词】/
│       └── 【口播文案】/
├── scripts/
│   ├── github_trending_weekly.py  # 热门抓取 + 去重 + HTML 生成
│   ├── fetch_repo_info.py         # 单项目元数据获取（OSS Insight API）
│   ├── generate_material.py       # 素材目录创建 + 数据提取
│   └── export_posters.py          # 海报卡片 PNG 导出（Playwright 截图）
├── reference/
│   └── 软件工具学习.md              # 5 块分析框架参考文档
├── SKILL.md                       # Open Agent Skill 定义
└── CLAUDE.md                      # AI 项目规则（Agent 自动读取）
```

### 数据来源

- **OSS Insight API**（`https://ossinsight.io/api/mcp`）— 免费，无需 Token
- GitHub API 和 raw content 在某些地区不可达，OSS Insight 是替代方案

### 注意事项

- **Windows**: 使用 `python` 命令而非 `python3`（WindowsApps 版 python3 会报 exit 49）
- **网络**: 需要能够访问 `ossinsight.io` API
- **去重**: 已分析过的项目再次出现时会自动跳过，除非 Star 增长 ≥30% 或 ≥500
- **素材**: 提示词和口播文案由 AI 根据分析数据创作，脚本只负责目录结构和数据提取

---

## 🔬 hot-compare — GitHub 项目横向对比 Skill

一条指令，对比 2-5 个 GitHub 项目，按 **5 模块优化版方法论** 一步到位输出对比报告 + 卡片 + 素材。

### 5 模块结构

| 模块 | 内容 | 让你获得什么 |
|------|------|------------|
| ① 单项深解 | 每项目 7 项分析（+上手路径）| 彻底了解每个项目 |
| ② 矩阵对比 | 10 行表格 + 决策指引 | 快速做出选型决定 |
| ③ 场景对抗 | 3 个真实场景下的操作对比 | 学会实际使用 |
| ④ 组合串联 | 原生组合 + 非兼容串联方案 | 学会多工具联动 |
| ⑤ 高手路径 | 入门→会用→精通路线 + CheatSheet | 知道下一步该学什么 |

### 触发方式
```
对比 owner1/repo1 vs owner2/repo2 vs owner3/repo3
compare A/B and C/D
横向对比：vuejs/core reactjs/react
```

### 输出
- 🌐 对比型 HTML 报告（5 模块锚点导航）
- 🃏 海报级卡片 PNG（1080×810 固定画布，6 张）
- 📦 科普素材（封面提示词 + 对比解说口播）

---

## 🎨 ui-pipeline — 三阶 UI 设计流水线

taste-skill v2（审美定调，公开页走 draw/inspector 全流程，B端/dashboard 走 craft laws 审美红线）→ UI UX Pro Max（设计系统）→ shadcn/ui（组件落地），支持 6 种灵活模式按需组合。

### 6 种工作模式

| 模式 | 触发条件 | 执行阶段 |
|------|---------|---------|
| A | 美化现有页面 | 仅 taste |
| B | 只要设计规范 | 仅 uupm |
| C | 设计→代码 | 仅 shadcn |
| D | 做设计系统 | taste + uupm |
| E | 做页面（产品类型已知） | uupm + shadcn |
| F | 从零设计完整页面 | 三阶全跑 |

### 触发方式
```
"帮我设计一个注塑机管理系统的设备信息主页"
"帮我设计一套科技类小程序设计规范，包含组件"
"帮我把这个页面做得更有质感"
```

### 核心流程

1. **taste-skill v2 审美定调** — 公开页用 `draw.mjs` 抽方向 + `inspect.mjs` 真浏览器门禁；B端/dashboard 走 v2 提炼的 craft laws 审美红线（v2 明确不适用 dashboard，旧 V/D/M 拨盘已废弃）
2. **UI UX Pro Max 设计系统** — 生成行业色板、字体配对、UI 风格、Anti-patterns 检测，输出设计 Token
3. **shadcn/ui 组件落地** — 将设计 Token 转化为 React/Tailwind 组件代码，支持 Web / 小程序 / 移动端

---

## 🚀 wechat-publisher — 公众号发布一条龙

一条指令，**三模式路由**：全流程一条龙 / 单环节独立执行 / 断点续传。自包含 format.py + publish.py 核心引擎 + 3 套排版主题，一次 clone 即可使用。

### 三模式路由

| 模式 | 触发词示例 | 执行逻辑 |
|------|-----------|---------|
| 🔄 **全流程** | 「发公众号」「一条龙」「帮我发一篇」 | 写稿→配图→审稿→排版→发布检查→推草稿箱 6 步串联 |
| 🎯 **单环节** | 「帮我排版」「审一下稿」「换个主题」「推送」 | 只执行指定步骤，检查前置条件后原地停止 |
| 🔁 **恢复模式** | 「接着上次」「继续发」 | 自动检测 article.yaml 缺失字段，从断点继续 |

### 6 阶段管线

| 阶段 | 产出 | 关键命令 |
|------|------|---------|
| ① 写稿 | article.md | 底部支持 khazix-writer 深度分析文风 |
| ② 配图 | cover.jpg + imgs/ | 封面 900×383，配图 JPG/PNG（不支持 WebP） |
| ③ 审稿 | 审稿清单 | 标题/摘要/正文/结构 4 维度检查 |
| ④ 排版 | article.html | `format.py --theme teal-pro` 转微信兼容 inline CSS |
| ⑤ 发布检查 | 环境验证 | `publish.py check` — 凭证 + IP 白名单 |
| ⑥ 推草稿箱 | media_id | `publish.py --account 1 full` 上传封面+配图+建草稿 |

### 排版主题

| 主题 | 风格 | 主色 |
|------|------|------|
| **teal-pro** | h2 底部装饰线 + 卡片式引用 + 霓虹代码块 | #0D9488 |
| taste-blue | 经典蓝增强，圆角卡片 + 阴影 | #1A6DB5 |
| 经典蓝 | 原版蓝底白字 h2 | #1A6DB5 |

### 快速开始

```bash
# 1. 克隆
git clone https://github.com/youyituomaoxian/laobanjiu-skills.git
cd laobanjiu-skills

# 2. 初始化项目
python wechat-publisher/scripts/setup.py my-wechat-project
cd my-wechat-project

# 3. 配置凭证
cp aws.env.example aws.env                       # 填入微信凭证
# 编辑 .aws-article/config.yaml                  # 替换 {{VALUE}} 占位符

# 4. 验证
python ../wechat-publisher/scripts/publish.py check
python ../wechat-publisher/scripts/format.py --list-themes

# 5. 开始发布——对 Agent 说「发一篇公众号文章」
```

### 微信特有约束

- 不支持 CSS 变量 / Flexbox / Grid / 伪元素 / 动画 / JS
- 仅支持 inline CSS（color / background / border / padding / margin / border-radius / box-shadow）
- 图片仅 JPG/PNG，单张超 1024KB 自动压缩
- 发布方式：draft（入草稿箱不自动发布），需 IP 白名单

### 协议

MIT License。编排格式（format.py / publish.py）基于 [aws-wechat-article-*](https://github.com/aiworkskills/wechat-article-skills)（MIT）修改。

---

## ⚔️ adversarial-review — 对抗性代码审查

一条指令，**六个阶段**：Red Team 攻击 → Blue Team 辩护 → 主 Agent 裁决 → 自动修复 → QA 验证。基于第一性原理的对抗博弈模型，用激励反转消除单一审查者的注意力盲点。

### 核心原理

| 角色 | 激励 | 行为 |
|------|------|------|
| 🔴 Red Team（攻击者） | 找到真实缺陷 | 视每行代码为"有罪"，从恶意输入/竞态/边界切入 |
| 🔵 Blue Team（辩护者） | 用证据成功辩护 | 视每行代码为"无辜"，从逻辑/覆盖/设计切入 |
| ⚪ Judge（主 Agent） | 交叉裁决 + 直接修复 | 读双份报告 → 独立验证 → 修确认缺陷 |

### 能力矩阵

| 阶段 | 执行者 | 产出 |
|------|--------|------|
| Phase 0: Preflight | 主 Agent | lint/build 预检结果 |
| Phase 1: Red Attack | 子 Agent (background) | 攻击报告，每条缺陷含触发路径 + CVSS 级严重度 |
| Phase 2: Blue Defense | 子 Agent (background) | 逐条回应：CONFIRMED / DISPUTED / NEEDS_CONTEXT |
| Phase 3: Adjudication | 主 Agent | 交叉裁决报告，不确定项标记人工审查 |
| Phase 4: Fix | 主 Agent | 直接 Edit 修复确认缺陷 |
| Phase 5: Verification | 子 Agent (background) | QA 验证 + GO/NO-GO 最终裁定 |

### 使用方式

```
对抗审查 src/App.jsx
/adversarial-review src/components/Hero.jsx
```

### 与 UltraCode (CLI Dynamic Workflow) 对比

| 维度 | UltraCode (CLI) | 本 Skill (GUI) |
|------|-----------------|-----------------|
| 编排 | 引擎自动调度 | 主 Agent 手动推进 |
| 收敛 | 可编程循环 | 固定 2 轮对抗 |
| 模型 | 可能支持多模型 | 单一模型（role-prompting 补偿） |
| 门槛 | CLI + 配置文件 | 安装即用 |
| 分发 | Workflow YAML | GitHub 即分发 |

> 详细对比见 `references/design.md`。

### 局限性

- **单一模型盲点**：子 Agent 共享同一底层模型，深层盲点可能集体遗漏（GUI 限制）
- **仅静态分析**：无运行时 fuzzing、无 exploit 验证
- **非 CI/CD**：交互式深度审查场景，非自动化流水线

---

## 📈 LBJ-行业分析 — 端到端行业研究引擎

一条指令，**一个行业名称**，产出一份所有数字都能回溯到来源的交互式 HTML 行业研究报告（10 章 + 附录 A–D）。不填参数、不选模板——skill 自行判断合理口径并显式声明，不反复打断你。

### 产出

| 文件 | 内容 |
|------|------|
| `{行业名}_analysis_{年份}.html` | 主报告，浏览器直接打开，含 6 类交互图表 |
| `{行业名}_dataset.csv` | 采集到的原始数据 |
| `{行业名}_sources.md` | 来源清单 + 回源核验记录 |

### 10 章结构

执行摘要 ｜ 行业界定与口径 ｜ 市场规模与增长 ｜ 产业链与利润池 ｜ 竞争格局 ｜ 供需与价格 ｜ 驱动因素（PESTEL + 政策时间线）｜ 情景预测（三情景 + 敏感性分析）｜ 风险与免责 ｜ 附录 A–D（来源清单 / 口径分歧矩阵 / 未找到来源清单 / 术语与缩写表）

### 报告视觉

默认 **弘讯暗色**（令牌取自弘讯 B 端设计系统 `tokens.json` 的 `dark` 节），配色遵循中国金融市场惯例**红涨绿跌**；单文件 HTML + Chart.js，零 React 依赖。附原生动效两件套（滚动显影 / 字符级显影），无 JS 或系统「减弱动效」时自动全部失效，打印导出 PDF 强制还原。细节见 `LBJ-行业分析/references/报告风格与组件规范.md`。

### 六条不可协商的数据纪律

| # | 纪律 | 具体含义 |
|---|------|---------|
| ① | **绝不编造数字** | 每个数字必须来自实际打开读到的来源；查不到就写「未找到公开来源」，不做估算填补 |
| ② | **回源核验** | 主 Agent 亲自回源一次，重点核上市公司财务 / 份额排名 / 企业归属；警惕双源引用同一错误原文造成**循环印证** |
| ③ | **先界定边界再谈数据** | 行业定义 / 分类代码 / 聚焦环节 / 地理范围 / 时间边界 / 核心指标 / 易混邻近行业，7 项钉死 |
| ④ | **强制口径分歧矩阵** | 「来源 × 数值 × 口径边界 × 可信度」，区分「看似矛盾」与「真正冲突」 |
| ⑤ | **货币与单位统一** | 主币种唯一、换算标汇率时点、**禁用换算值做同比**、禁写裸「亿」 |
| ⑥ | **可信度逐项标注** | ★★★（双独立源）/ ★★（单一权威源）/ ★（存疑）/【估算】（推算） |

### 设计原理

**行业研究真正难的不是找不到数据，而是找到的数据不可信。** 拆到最底层的硬约束只有三条：模型不知道任何行业的真实数字、同一指标在真实世界里本就有多个不兼容口径、单次采集必然出错。

三条约束反推出三个设计：**绝不编造**（对抗虚假记忆）、**强制口径分歧矩阵**（口径分歧是行业客观属性，该摊开而不是掩盖）、**主 Agent 回源核验 + 可执行门禁**（单次采集必然有错）。

关键决策是**把"界定边界"排在"找数据"之前**——否则你会被迫用「据不同机构统计，规模在 30–40 亿美元之间」这类话术缝合矛盾，而这句话正好掩盖了最有信息量的部分：为什么差 10 亿美元？差在哪三处边界上？

### 结构门禁（可执行）

```bash
node scripts/validate-report.mjs output/{行业名}/{行业名}_analysis_{年份}.html --strict
```

28 项检查，零依赖。四类：**完整性**（占位符 / 待填 / 非法字符）、**一致性**（canvas↔Chart 计数、导航↔section、锚点可达、标签配对）、**规范性**（10 章、附录 A–D、header 元信息、裸色、金额币种、动效降级、无障碍）、**时效性**（>90 天告警）。

第一次跑真报告就抓出 3 处人工遗漏的真缺陷。**门禁全绿 ≠ 内容正确**——它只管结构，数字真伪靠纪律。

### 数据源

不写死数据源，改为**流程化自动发现 + 行业自适应插槽**，换任何行业都能跑。政策类信息必须核到发布机构官网或权威法源（二手转载的日期错误率相当高）。

### 实跑样例

国内短剧出海行业：34 个来源、10 图表、116 表格行，`--strict` 28 PASS / 0 WARN / 0 FAIL。回源核验阶段修正了 2 处企业归属错误、2 处政策日期错误，并补上一处被遗漏的关键政策条款（直接改变了结论方向）。

---

## 🛡️ LBJ-监督与被监督 — 跨窗口/跨模型 AI 监督协议

一个 skill **双模式**：执行侧把本轮工作压缩成标准化「监督交接卡」，监督窗口消费交接卡做对抗审计。解决单一 AI 自说自话无法验证的问题——把模糊主张强制翻译成**可执行断言**，让任何模型都能独立查证。

### 双模式

| 模式 | 触发 | 产出 |
|------|------|------|
| 🟢 **emit（执行侧）** | 「生成监督卡」 | 监督交接卡：操作清单 + 断言表（断言+验证命令+预期）+ diff 证据 + 自报弱点 |
| 🔴 **audit（监督侧）** | 粘贴交接卡 + 「执行监督」 | 监督报告：逐条 PASS/FAIL/SUSPECT + 超范围审查 + 方案最强反例 + 未覆盖区域声明 |

### 核心纪律

| # | 纪律 | 具体含义 |
|---|------|---------|
| ① | **断言三要素** | 每条断言 = 断言内容 + 验证命令 + 预期结果，缺一不收；模糊措辞（「应该没问题」）禁止入表 |
| ② | **判断与事实分离** | 无法机器验证的推理标 `[判断]` 单独走反审通道，不混进断言表 |
| ③ | **监督者只读不改** | 监督窗口不编辑任何文件，结论交回执行侧由用户拍板 |
| ④ | **强制自报弱点** | 执行侧必须诚实写「本轮最可能错的 1-2 处」，不写的卡退回 |
| ⑤ | **闭环回应** | 执行侧对每条 FAIL/SUSPECT 必须修复、反证或接受并说明理由，监督留痕进项目记忆 |
| ⑥ | **对抗立场** | 监督任务是找错不是认可；给不出反例要明说，不硬造 |

### 五个检查点

CP0 方案反审（拍板前）｜ CP1 diff 审查（超范围/夹带/虚报）｜ CP2 门禁复跑（断言逐条验证）｜ CP3 批次复核（台账漏项/误判）｜ CP4 推送终审（范围核对）

### 设计原理

**AI 自查的根本缺陷是「既当运动员又当裁判」。** 拆到底层只有两条硬约束：无法机器验证的主张等于没说、监督者没有执行窗口的上下文必然有盲区。

两条约束反推出两个设计：**断言表**（把主张翻译成「命令+预期」，任何模型跑一遍就知道真假）和**交接卡自包含**（证据随卡传递，监督窗口零上下文也能审）。监督分层 L0 机器断言 > L1 用户自跑 > L2 新窗口同模型 > L3 异模型——**能机器化的监督永远优先于模型互查**。

### 使用方式

```
执行窗口：本轮做完后说「生成监督卡」→ 复制输出
监督窗口（新开，任意模型）：粘贴交接卡 + 说「执行监督」→ 得监督报告
执行窗口：贴回监督报告 → 对 FAIL/SUSPECT 逐条回应
```

---

## 🎬 lbj-narrative-director — 电影级剧情叙事提示词资产

把参考图或文字创意，变成可直接投喂的分镜与视频生成提示词。**只输出文字提示词，不调用图片/视频模型。** 详细安装、使用和文件索引见 [lbj-narrative-director/README.md](lbj-narrative-director/README.md)。

### 四类交付物

| 交付物 | 说明 |
|---|---|
| 分镜总描述 | 逐格展开，写足景别、机位、构图、画面瞬间、前后景、焦段与光影 |
| 九宫格生图 Prompt | 中英双语，恒 3×3；不足 9 格时用占位灰格补齐 |
| 视频生成 Prompt | 按 Seedance 2.5（每条 ≤30 秒）或 Hailuo H3（每条 ≤15 秒）路由，中英双语并附输入槽位清单 |
| 单格补生成 Prompt | 中英双语，身份、环境锚点与画面描述同九宫格逐字同源 |

### 核心约束

- Step1 场景拆解 → Step2 全片唯一情感弧线 → Step3 调度/摄影/声音计划 → Step4 关键帧设计，分析完成后再写 Prompt。
- 每段帧数按剧情在 1~9 格内自适应，不默认凑满九格；分镜格只写静态画面，运镜只进入视频 Prompt。
- 身份锚点跨帧跨段锁死；全片只有一条情感弧线，分段边界对齐节拍。
- 先定义输入槽位再按表投喂，不虚写上段尾帧、音轨或定妆图。
- 支持 Seedance 2.5、Hailuo H3、双出对比，以及「模板A」双版本双栏分节结构。
- H3 / ComfyUI 的精确定时单位是合法帧数 `17n+5`（24fps）；实际时长 `C=F/24`，Prompt、ComfyUI 输入、summary 与帧预算写同一个 C，不再硬设整数秒。
- 时长由 Step2/Step3 的剧情与情绪表演预算决定（`T_design` → H3 合法帧）；TTS 与音节密度只作参考，不设 4.2–5.5 硬门槛。
- 情绪表现四则：先潜台词后形容词；每句有起—转—收的可听表演节拍；镜头有立场；节奏、光、声有起伏。
- H3 Prompt 对照官方 prompt-writing：detailed_description 只写可见/可听与表演，不写制作/推理元话；summary 用正常叙事摘要，不写“不许重复/必须完整”等口号；完整独立台词在 `</d>` 前用句末标点，不能以 `；` 收尾。

### 使用示例

```
/lbj-narrative-director 我想做一支 30 秒的雨夜悬疑预告片：主角在城市天台上发现一封没有署名的信。目标模型 Seedance 2.5，请输出完整分镜和提示词。
```

**文件索引**：[`SKILL.md`](lbj-narrative-director/SKILL.md)（主技能）+ `references/`（九宫格生图、单格补生成、Seedance 2.5、Hailuo H3、模板 A、台词音效、导演决策、交付检查、版本记录）。公开分享包同时发布于 [Release](https://github.com/youyituomaoxian/laobanjiu-skills/releases/latest)。

---

## 👥 lbj-ensemble-action-director — 群像与动作导演（v0.1 试验版）

**独立完整版 v0.1（试验）**：自带 Step1~4 叙事分析、九宫格/单格生图 Prompt、Seedance 2.5 / Hailuo H3 模板、输入槽位与交付检查，**无需先加载其他 skill**。

为多角色同框、群像对话、打斗、追逐、围堵，并补强情绪表演：

- 角色 roster：`<Subject>` / `(Sx)` / `<Audio N>` / `<Picture N>` 逐角色映射；
- 参考预算：官方 H3 图片 ≤9、总参考文件 ≤12、视频 ≤3、音频 ≤3，附 Cast Sheet 与按容器选角策略；
- 空间连续性：轴线、站位、持物、伤势、环境破坏；
- 动作编排：发起→接触/格挡/落空→反应→位移→下一拍，一镜一主要职责；
- 情绪表现：Step2 潜台词（欲望→阻力→策略→破口）与 Step3 情绪强度、起—转—收的可听表演节拍、镜头立场、节奏/光/声起伏；
- 时长与 Prompt 卫生同源：剧情与表演预算定 `T_design`，TTS/音节只作参考；H3 合法帧 `17n+5` 与官方六节结构。
- 多角色专项验收与开放风险标记。

**状态**：v0.1 试验版；H3 多角色/多音色稳定性仍需实测，不承诺已有稳定成片。

**入口**：[`lbj-ensemble-action-director/SKILL.md`](lbj-ensemble-action-director/SKILL.md)

---

## 🎭 LBJ-角色设计 — IP 角色多视图生图提示词

先按角色设定方法做分析，再产出可直接粘贴的多视图生图提示词。**只写提示词，不调用生图模型。**

### 两条路径

| 路径 | 产出 |
|---|---|
| A · 单张设定集 | 一条提示词：三视图 + 全身立绘 + 服饰饰品拆分 + 表情集，一张纯白画布、三排布局 |
| B · 锚点主图 + 分视角 | B1 单人全身锚点主图；验收后把它当参考图，逐张生成正视图 / 正侧视图（90°） / 背视图 / 3-4 侧视图 |

### 规则

- 风格四选一：写实3D / 二次元 / Q版 / 卡通；另有 Q版3D、3D卡通、厚涂二次元子风格。出提示词前先确认风格与模型。
- 模型适配 GPT Image 2.5 / Seedream；两者没有独立负面词字段，排除项写进【限制】。
- 固定面部核心 + 1–2 个一级锚点；A / B1 完整写入，B2 用锚点主图做参考图，只换视角与站姿。
- 用户给了参考图：A / B1 先用它做参考；B1 验收后，B2 只把 B1 当参考图。
- 不套用手册里的平台合规限制；台词、语气、场景不进入白底设定集。
- 附角色设定分析模板、表情集、服饰拆分清单、锚点验收与交付检查。

**触发**：`/lbj-character-design`（DSH 技能名只允许小写英文/数字/连字符；目录名和显示标题是 `LBJ-角色设计`）。

**文件索引**：[`SKILL.md`](LBJ-角色设计/SKILL.md)、[`README.md`](LBJ-角色设计/README.md)；`references/` 内含分析模板、四风格包、提示词模板、模型适配、交付检查与原手册备份。

---

## 仓库结构规范

```
laobanjiu-skills/
├── README.md           ← 本文件，项目首页
├── .gitignore
├── hot-analysis/       ← GitHub 项目分析 Skill
│   ├── SKILL.md        → Agent Skill 定义
│   ├── CLAUDE.md       → AI 项目规则
│   ├── README.md       → 详细说明
│   ├── .gitignore      → 忽略 output/ 产物
│   ├── scripts/        → 4 个 Python 脚本（趋势抓取 / 元数据 / 素材 / 海报导出）
│   ├── reference/      → 分析框架参考
│   └── output/         → 报告与素材产物（.gitkeep 占位）
├── hot-compare/        ← GitHub 项目对比 Skill
│   ├── SKILL.md        → Agent Skill 定义
│   ├── CLAUDE.md       → AI 项目规则
│   ├── README.md       → 详细说明
│   ├── .gitignore      → 忽略 output/ 产物
│   ├── scripts/        → 3 个 Python 脚本（元数据 / 素材汇总 / 海报导出）
│   ├── reference/      → 对比方法论参考
│   └── output/         → 运行时产物（.gitkeep 占位）
├── ui-pipeline/        ← UI 三阶设计流水线
│   ├── SKILL.md        → Agent Skill 定义
│   ├── CLAUDE.md       → AI 项目规则
│   └── reference/      → taste-skill 参数手册
├── wechat-publisher/   ← 公众号发布一条龙
│   ├── SKILL.md        → Agent Skill 定义
│   ├── CLAUDE.md       → AI 项目规则
│   ├── README.md       → 详细说明
│   ├── skill.json      → 技能元数据
│   ├── scripts/        → Python 脚本（article_init / format / getdraft / publish / setup）
│   ├── presets/        → 排版主题 YAML（formatting/ 下 3 套）
│   ├── references/     → 微信限制 + 发布前清单
│   └── templates/      → 项目初始化模板
├── adversarial-review/ ← 对抗性代码审查
│   ├── SKILL.md        → Agent Skill 定义
│   ├── README.md       → 详细说明
│   ├── references/     → 攻击线索库 + 工作流详情 + 设计原理
│   └── assets/         → 报告模板
├── LBJ-行业分析/        ← 端到端行业研究
│   ├── SKILL.md        → Agent Skill 定义
│   ├── README.md       → 详细说明
│   ├── references/     → 方法论真源 + 报告风格与组件规范
│   ├── assets/         → 报告外壳骨架（6 图表槽位）
│   └── scripts/        → validate-report.mjs（28 项结构门禁）
├── LBJ-监督与被监督/    ← 跨窗口/跨模型 AI 监督协议
│   └── SKILL.md        → 双模式协议（emit 交接卡 / audit 对抗审计），单文件零依赖
├── lbj-narrative-director/ ← 电影级分镜与视频提示词资产
│   ├── SKILL.md        → Agent Skill 定义
│   ├── README.md       → 安装、使用与文件索引
│   ├── .gitignore      → 忽略本地回滚与备份
│   └── references/     → 11 份模板、规则与检查清单
├── LBJ-角色设计/        ← IP 角色多视图提示词
│   ├── SKILL.md        → Agent Skill 定义
│   ├── README.md       → 安装、用法与文件索引
│   └── references/     → 分析模板 + 风格包 + 提示词模板 + 模型适配 + 检查表
└── （更多 Skill 可扩展）
```

---

*由 CherryClaw 驱动 · 自用开源分享*
