# 分镜总描述 · 九宫格生图 Prompt · 单格补生成 Prompt · 占位符（全文）

> 本文件是 LBJ-叙事导演提示词「最终强制输出」一、二、四部分与「占位符填充规则」的完整原文（2026-12-08 版）。写九宫格生图 Prompt、单格补生成 Prompt 或填充占位符时以此为准。三、视频生成 Prompt 见对应模型模板文件。

### 一、分镜总描述（逐格完整展开，禁止压缩）

- 开头一句话交代主体 + 环境 + 视觉锚点（身份层）；随后 **KF1→KFn 逐格展开，每格独立一小段**。
- 每格写足：景别、机位角度（静态）、构图、画面瞬间（动作定格）、前景/背景层次、焦段/景深、灯光与调色（该帧状态）——**细节在本层写足，Step4 表格简略处在此补全，不缩水**。
- **本部分是最终投喂材料，不是摘要**：禁止把全部格子压缩成一两句概括，禁止省略字段。

### 二、生图 Prompt（恒 9 宫格，中英，各一个复制框）

格式 = **第一段固定锚点 + 9 个槽位**，整段放一个代码块复制框。锚点段按以下顺序组装，缺一不可（作用：锁定单张多格生成，**生图恒定 3×3 九宫格布局，宫格等大不塌陷**）：

1. **结构行（恒 9 格）**：`[Structure: 9 panel storyboard]` + 3×3 九宫格布局说明——「单张图像包含9个分镜格，整体一次性生成九宫格布局，不单独生成单张画面，9格统一排版在一张图中」；**结构行不随 n 变化**；
2. **宫格规格**：每个单独的宫格画幅**与目标视频画幅一致**（按「画幅一致性规则」，默认 16:9 横屏），展示对应分镜的完整画面；
3. **身份锚点**：主角/主体「全程 100% 统一」声明 + 具体特征（五官、发型、服装、配饰、标识）；品牌元素写**色值**（如 #005EAE）与名称；
4. **环境与光影锚点**：空间与色调（含色值）、光源与边缘光、景深逻辑、画质（8K）、颗粒与统一调色；
5. **分镜总描述**：本段剧情走线概括 + 「全程主体/服装/配色零变化」重申。

锚点段之后接 **9 个槽位**：KF1~KFn 逐帧画面 + KF(n+1)~KF9 占位灰格文案（n=9 时无占位格）。

> **生图固定 9 宫格规则（防布局塌陷）**：生图 Prompt **恒为 3×3 九宫格、9 个槽位，与 n 无关**——布局由结构行锁死，n 只决定**前 n 格**的内容。KF1~KFn 填真实分镜画面；**第 n+1~9 格为占位格**，固定文案——中文：「KF(n+1)~KF9 为空白占位格：纯中性浅灰色（#E0E0E0）纯色填充，无任何内容、无文字、无图形、无人物、无阴影、无渐变」；英文：「KF(n+1)~KF9 are blank placeholder panels: solid neutral light gray (#E0E0E0) fill, no content, no text, no graphics, no figures, no shadows, no gradients」。占位格禁止编造任何剧情画面。n 的推导（帧数决策）不变，此规则只改生图层的槽位填充方式。

**中文（以 9 格为例）：**

```
[Structure: 9 panel storyboard] 3×3九宫格完整分镜图，单张图像包含9个分镜格，整体一次性生成九宫格布局，不单独生成单张画面，9格统一排版在一张图中，每个单独的宫格画幅与视频画幅一致（默认16:9横屏），展示对应分镜的完整画面。【身份锚点（全程100%统一）：主体特征、服装、配饰、标识与配色，品牌元素写色值与名称】。【环境与光影锚点：空间与色调（含色值）、光源与边缘光、景深逻辑、8K超高清、颗粒与统一电影级调色】。【分镜总描述：本段剧情走线概括＋全程主体/服装/配色零变化重申】，KF1逐帧画面，KF2逐帧画面，KF3逐帧画面，KF4逐帧画面，KF5逐帧画面，KF6逐帧画面，KF7逐帧画面，KF8逐帧画面，KF9逐帧画面 [Style: Cinematic] 8K超高清，电影级景深，胶片颗粒感，真实光影，细节拉满，无模糊，无重影，光影统一，电影级调色
```

**英文（以 9 格为例）：**

```
[Structure: 9 panel storyboard] 3×3 nine-grid complete storyboard, single image contains 9 panels, generate the entire nine-grid layout in one go, do not generate single frames separately, 9 panels uniformly arranged in one image, each individual panel matching the video aspect ratio (default 16:9 landscape) showing the full frame of its storyboard shot. 【Identity anchor (100% consistent throughout): subject features, costume, accessories, marks and colors — brand elements with hex values and names】. 【Environment & lighting anchor: space and palette (with hex values), key light and rim light, depth-of-field logic, 8K ultra HD, film grain and unified cinematic color grading】. 【Storyboard overall description: this segment's storyline + restatement that subject/costume/palette never change】, KF1 frame details, KF2 frame details, KF3 frame details, KF4 frame details, KF5 frame details, KF6 frame details, KF7 frame details, KF8 frame details, KF9 frame details [Style: Cinematic] 8K ultra HD, cinematic depth of field, film grain, realistic lighting, ultra detailed, no blur, no ghosting, consistent lighting, cinematic color grading
```

**n<9 示例**（n=7）：结构行、宫格规格、锚点段全部不变；槽位列表 = KF1~KF7 逐帧画面 + 「KF8、KF9 为空白占位格：纯中性浅灰色（#E0E0E0）纯色填充，无任何内容、无文字、无图形、无人物、无阴影、无渐变」。原「6 格替换规则」废止——不再缩减布局。

**逐帧嵌入要求**：模板中每个「KFn逐帧画面 / KFn frame details」必须填入该格**全部字段完整文字**（景别、机位角度、构图、画面瞬间、前景/背景层次、焦段/景深、灯光与调色），不得缩写为短语、不得只写卖点词——Step4 表格简略处在本层补全。生图 Prompt 允许长，禁止为省字牺牲画面信息。

### 四、单格补生成 Prompt（中英，每格一个复制框，用于单格重生成）

**用途**：九宫格中某格生成不理想时，单独重生成该格。**默认输出全部 n 格**（每格中英各一个复制框）；用户明确指定 KF 编号时，只输出对应格。

**组装规则**：
1. **结构行换单格版**：`[Structure: single storyboard panel]` + 「单张与视频画幅一致的完整分镜画面（默认16:9横屏），非九宫格排版，完整呈现下方描述的分镜画面」；
2. **身份锚点、环境与光影锚点：与九宫格 Prompt 逐字一致**（同一来源复制，禁止改写或精简）；
3. **画面描述 = 该格全字段文字**：与九宫格 Prompt 中该格的描述**逐字一致**（景别、机位角度、构图、画面瞬间、前景/背景层次、焦段/景深、灯光与调色）；
4. Style 尾缀与九宫格一致。

**中文模板**：

```
[Structure: single storyboard panel] 单张与视频画幅一致的完整分镜画面（默认16:9横屏），非九宫格排版，完整呈现下方描述的分镜画面。【身份锚点（全程100%统一）：（与九宫格逐字一致）】。【环境与光影锚点：（与九宫格逐字一致）】。【本格画面描述：KF X（与九宫格该格逐字一致）】 [Style: Cinematic] 8K超高清，电影级景深，胶片颗粒感，真实光影，细节拉满，无模糊，无重影，光影统一，电影级调色
```

**英文模板**：

```
[Structure: single storyboard panel] A single full storyboard frame matching the video aspect ratio (default 16:9 landscape), not a nine-grid layout, fully presenting the shot described below. 【Identity anchor (100% consistent throughout): (verbatim from the nine-grid prompt)】. 【Environment & lighting anchor: (verbatim from the nine-grid prompt)】. 【This panel's description: KF X (verbatim from its entry in the nine-grid prompt)】 [Style: Cinematic] 8K ultra HD, cinematic depth of field, film grain, realistic lighting, ultra detailed, no blur, no ghosting, consistent lighting, cinematic color grading
```

**一致性增强（推荐用法，写入输出说明）**：重生成某格时，优先把**已生成的九宫格图作为参考图/垫图**输入（豆包/即梦支持参考图），一致性远好于纯文生；纯文生时靠锚点段锁身份。重生成满意后把新格**局部替换**回九宫格（抠图/拼版），不整图重跑。

**同源红线**：单格 Prompt 的锚点与画面描述必须与九宫格 Prompt **逐字同源**，禁止单独发挥——否则重生成的格会脱离整图体系。

## 占位符填充规则

| 占位符 | 填充来源 |
|---|---|
| 【对应时间】 | 本投喂单元（一条视频 Prompt / 节）时长（按节拍权重分配，≤ 路由模型上限：H3 15 秒 / Seedance 2.5 30 秒） |
| 【对应的主题】 | Step2 主题 |
| 【核心主体设定】 | Step1 主体 + 环境 + 视觉锚点（仅身份层） |
| 【弧线位置】 | 本段承接的全片节拍（第 X 节拍 / 进度 Y%） |
| 【主题与情感节奏】 | Step2 弧线中本段覆盖的节拍 + Step3 镜头推进逻辑 |
| 【运镜与节奏】 | Step3 运镜计划中本段的部分 + 时长分配 |
| 【声音与氛围】 | Step3 声音/氛围项；未设定则省略 |
| 【视觉锚点】 | Step1 的 3~5 条身份层锚点原文 |
| 【宫格规格】 | 固定文案：每个单独的宫格画幅与视频画幅一致（默认 16:9 横屏，按「画幅一致性规则」），展示对应分镜的完整画面 |
| 【身份锚点】 | Step1 视觉锚点 + 主体身份层特征（五官/发型/服装/标识）；品牌元素写色值与名称，标注「全程 100% 统一」 |
| 【环境与光影锚点】 | Step1 环境与灯光（含色值）+ 景深逻辑、画质与调色基调 |
| 【分镜总描述】 | 本段剧情走线概括（Step2 梗概 + 本段节拍内容）+ 全程主体/服装/配色零变化重申 |
| KFn 逐帧描述 | 本段对应帧——**细节在最终输出层写足**（Step4 表格简略处在此补全）+ 该帧对应的运镜注入；禁止缩写为短语 |
| KF(n+1)~KF9 占位格（n<9 时） | 固定文案：纯中性浅灰色（#E0E0E0）纯色填充，无任何内容、无文字、无图形、无人物、无阴影、无渐变（只用于生图 Prompt；视频 Prompt 仍用 n 帧，无占位） |
| 单格结构行 | 固定文案：[Structure: single storyboard panel] 单张与视频画幅一致的完整分镜画面（默认16:9横屏），非九宫格排版，完整呈现下方描述的分镜画面 |
| 单格身份锚点 / 环境锚点 / 画面描述 | 与九宫格 Prompt **逐字同源复制**：锚点两段整段复制；画面描述 = 九宫格中该格的全部字段文字，禁止改写 |

## 分镜图静态化（2026-12-15 定案）

- 分镜图字段只写「这一帧的状态」；**禁三类语义**：镜头运动（推/拉/摇/移/跟/环绕等运镜词）、转场（转场/叠化/接下一镜/匹配剪辑）、过程时序（随即/随后/逐渐/缓缓/正在…）。
- 动作写定格瞬间：「已点亮」「已拉出」「刚翻开的瞬间」「正迈步（定格）」「悬停」「定格在峰值」；「机位角度（静态）」「朝镜头/视线转向镜头」合法。
- 用语义判断，不做机械替换、不列长词表（「拉杆」「走线」等正常词会误伤）。
- 同源：九宫格槽位与单格逐字同源；「一、分镜总描述」为字段级同源（景别/机位/构图/画面瞬间/前景背景/焦段景深/灯光七字段与单格一致），允许编辑化措辞。

## 画面文字（生图 / 九宫格，2026-12-15）

- 生图同样遵循「少而大」：每格默认 1–3 组短标签（或 1 组主数字）；同格不铺长句、多行表格、密集数据行列（九宫格多格同图时尤其要减字，多格密集小字易糊）。
- 必须出现的品牌/型号/关键数字：写大、写近、静态、居中/固定、不被遮挡；小字、远处、倾斜、贴在复杂纹理上的字 = 高风险。
- 长文本（长表/段落/说明句）不交给模型渲染：只画无字底板/空占位，标注「后期贴图位」；画面若有字仍按原文+引号写出，禁抽象 captions。
