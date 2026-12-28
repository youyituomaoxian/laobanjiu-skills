# LBJ-角色设计 v0.1

DSH skill：IP 角色设计 → 角色设定分析 → 多视图生图提示词。

## 安装

- 源目录：`H:\dsh\全局\LBJ-角色设计`
- DSH 用户技能目录：`C:\Users\mask\.dsh\skills\LBJ-角色设计`
- 技能 ID / 命令：`lbj-character-design`（`/lbj-character-design`）
- 修改源目录后同步到安装目录即可。

> **关于名称**：DSH 的 skill name 只接受 `a-z`、`0-9`、`-`（小写 kebab-case），`LBJ-角色设计` 会被校验拒绝。所以显示名/文件夹名/标题用 `LBJ-角色设计`，真正注册的 skill ID 用 `lbj-character-design`，description 开头也带 `LBJ-角色设计｜`。这样可以搜索「角色设计」找到它。

## 已按用户决定定稿（2026-12-28）

1. **两条路径都做**
   - A：直接生成一张角色设定集（三视图 + 全身立绘 + 服饰饰品拆分 + 表情集）。
   - B：先生成锚点主图，再以主图为参考图生成正 / 正侧 / 背 / 3-4 等分视角单视图。
2. **四种风格**：写实3D / 二次元 / Q版 / 卡通。每次生成提示词前先问用哪种。
3. **目标模型**：GPT Image 2.5、Seedream。用户原话写的是 Seedance——查证后 Seedance 是视频模型，生图对应 Seedream；skill 里写成「遇到 Seedance 先确认」。
4. **不套用手册里的合规条款**：允许反派、暗黑角色。手册的「全正向」不再执行。

## 用法

在 DSH 对话里说「多视图角色设计」「角色三视图」「IP 角色设定集提示词」，或用技能选择器选 `lbj-character-design`（也可输入 `/lbj-character-design`，搜「角色设计」也能找到）。

技能会先问（只问缺的）：

1. 这次用哪种风格：写实3D / 二次元 / Q版 / 卡通
2. 用哪个模型：GPT Image 2.5 / Seedream

然后输出：

1. 《角色设定分析》——角色定位、性格→视觉、固定面部核心、一级锚点、服装配色、6 个表情、拆分清单、补全项
2. 路径 A：单张设定集提示词
3. 路径 B：B1 锚点主图提示词 + 4 个分视角单视图提示词
4. 怎么用 / 自检

## 结构

| 路径 | 内容 |
|---|---|
| `SKILL.md` | 入口：口径、铁律、流程、输出格式 |
| `references/character-analysis.md` | 分析模板；手册四模块 → 视觉的转译 |
| `references/style-packs.md` | 四个风格包：风格句、渲染句、比例、避免项 |
| `references/prompt-templates.md` | A、B1、B2 模板；锚点验收；推荐参数 |
| `references/model-adapters.md` | GPT Image 2.5 与 Seedream 差异 |
| `references/delivery-checks.md` | 交付前检查表 |
| `references/source-handbook.md` | 原始手册备份 |
| `references/source-template.md` | 原始多视图模板备份 |

## 边界（v0.1）

- 只写中文提示词；只写图像提示词，不写视频提示词，不生图。
- skill 无法保证模型成图一定一致；B 路径依赖平台的参考图能力。
- 未写版本化的多角色批量生成；一次一个角色。
- 原始模板里的「超写实3D + 古风仙侠」只作为写实3D风格的一个实例，不写死成通用模板。
