# LBJ-叙事导演提示词

> 把文字创意或参考图，变成可直接投喂的分镜与视频提示词资产。

本技能收录于 [laobanjiu-skills 合集](https://github.com/youyituomaoxian/laobanjiu-skills)。

`lbj-narrative-director` 是一个面向分镜、九宫格故事板和 AI 视频提示词创作的中文 Agent Skill。它先完成场景拆解、全片情感弧线、调度与摄影方案、关键帧设计，再输出结构化的提示词，而不是只给一份泛泛的创意方案。

**它只产出文字提示词，不会生成图片或视频，也不包含任何模型 API Key。**

## 能做什么

- **完整的前置分析**：Step1 场景拆解 → Step2 全片唯一情感弧线 → Step3 电影制作手法 → Step4 关键帧逐帧设计。
- **九宫格生图 Prompt**：中英双语，恒为 3×3 九槽位；当段内实际只需要 `n` 个关键帧时，余下槽位用占位灰格补齐。
- **视频生成 Prompt**：支持 **Seedance 2.5**（每个投喂单元 ≤30 秒）和 **MiniMax Hailuo H3**（每个投喂单元 ≤15 秒）两条路由，中英双语，并附输入槽位表或投喂清单。
- **单格补生成 Prompt**：九宫格中某一格不理想时，用与整张九宫格逐字同源的身份锚点、环境锚点和画面描述单独重生成。
- **模板 A**：需要中英双版本、双栏分节 HTML 文档时，点名「模板A」即可套用。
- **可执行的交付纪律**：帧数由剧情推导，不硬凑九格；运镜只进入视频提示词；台词逐字锁定；输入槽位先定义再按表投喂。
- **情绪表现四则**：先写潜台词，不先堆形容词；每句写起—转—收的可听表演节拍；镜头有立场；节奏、光、声有起伏。时长由剧情/情绪表演预算决定，TTS 与音节密度只作参考。

## 安装

### 方式一：下载 Release 压缩包（推荐）

从 [Releases](https://github.com/youyituomaoxian/laobanjiu-skills/releases/latest) 下载最新压缩包（具体版本以 Release 页为准；仓库 `main` 的规则可能领先于发布包），解压到你的技能目录：

- **DeepSeek Harness（DSH）**：`~/.dsh/skills/`（Windows 即 `%USERPROFILE%\.dsh\skills\`）
- **WorkBuddy**：`~/.workbuddy/skills/`
- 其他支持 `SKILL.md` / Agent Skills 的客户端：使用该客户端配置的技能目录

压缩包已经带一级目录，解压后的目录必须是（不要再套一层）：

```text
~/.dsh/skills/lbj-narrative-director/
├── SKILL.md
├── README.md
└── references/
    ├── image-prompts.md
    ├── seedance-video-prompt.md
    ├── seedance-templates.md
    ├── hailuo-h3-video-prompt.md
    ├── hailuo-h3-templates.md
    ├── template-A.md
    ├── dialogue-and-visual-rules.md
    ├── directing-annex.md
    ├── craft-playbooks.md
    ├── delivery-checks.md
    └── changelog.md
```

安装或更新后，新开一个会话（必要时重启客户端），在技能列表里应出现 `lbj-narrative-director`。

### 方式二：从合集仓库复制

```bash
git clone --depth 1 https://github.com/youyituomaoxian/laobanjiu-skills.git laobanjiu-skills
```

然后把 `laobanjiu-skills/lbj-narrative-director/` 整个文件夹复制到上面对应的技能目录。

更新时重新下载 Release 压缩包并覆盖旧目录即可。若你改过本技能文件，请先备份自己的改动。

## 使用

在对话里直接点名技能，并说明创意、时长和你希望使用的视频模型。例如：

```text
/lbj-narrative-director 我想做一支 30 秒的雨夜悬疑预告片：主角在城市天台上发现一封没有署名的信。目标模型 Seedance 2.5，请输出完整分镜、九宫格生图 Prompt、视频 Prompt 和单格补生成 Prompt。
```

也可以只说创意，让技能先问一次目标模型：

- `Seedance 2.5`
- `MiniMax Hailuo H3`
- `双出对比`：同一套分析分别输出两个模型的完整提示词

要得到稳定结果，最好提供：

1. 文字创意或参考图（只描述参考图里可见的事实，不补写身份、地点和品牌）。
2. 目标视频模型、画幅和总时长。
3. 已审批的台词稿或必须保留的文案；如果还没有，可以在需求里说明由技能起草。
4. 必须锁定的角色、道具、品牌或环境特征。

## 文件说明

| 文件 | 内容 |
|---|---|
| [`SKILL.md`](SKILL.md) | 主技能：工作流、核心铁律、模型路由、输入槽位契约、输出格式 |
| [`references/image-prompts.md`](references/image-prompts.md) | 九宫格与单格补生成 Prompt 模板 |
| [`references/seedance-video-prompt.md`](references/seedance-video-prompt.md) | Seedance 2.5 规则与语法 |
| [`references/seedance-templates.md`](references/seedance-templates.md) | Seedance 2.5 中英模板 |
| [`references/hailuo-h3-video-prompt.md`](references/hailuo-h3-video-prompt.md) | Hailuo H3 六节结构、对白语法与口播排障 |
| [`references/hailuo-h3-templates.md`](references/hailuo-h3-templates.md) | Hailuo H3 中英模板与投喂清单 |
| [`references/template-A.md`](references/template-A.md) | 「模板 A」双版本双栏分节结构与 HTML 骨架 |
| [`references/dialogue-and-visual-rules.md`](references/dialogue-and-visual-rules.md) | 台词、音效、画面文字、画幅规则 |
| [`references/directing-annex.md`](references/directing-annex.md) | 决策层：调度、景别、轴线、焦段、转场与风格建议 |
| [`references/craft-playbooks.md`](references/craft-playbooks.md) | 按需取用的类型工艺卡、光色、剪辑、声音参考 |
| [`references/delivery-checks.md`](references/delivery-checks.md) | 交付前自检、时长派生链、输入槽位与口播检查 |
| [`references/changelog.md`](references/changelog.md) | 规则演进与实测记录，仅作追溯，日常使用不必读取 |

## 使用边界

- 这是一个**提示词资产生成器**，不替代生图或视频模型，也不保证第三方模型对任一提示词的表现。
- 规则中包含对特定模型版本的实测经验；模型更新后，请以官方最新文档和你的实测结果为准。
- 参考图、台词稿和品牌素材的使用授权需要由使用者自行确认。

## 版本

公开分享版本以 [Releases](https://github.com/youyituomaoxian/laobanjiu-skills/releases/latest) 页为准；仓库 `main` 的规则内容整理至 **2026-12-28**。详细规则演进见 [`references/changelog.md`](references/changelog.md)。
