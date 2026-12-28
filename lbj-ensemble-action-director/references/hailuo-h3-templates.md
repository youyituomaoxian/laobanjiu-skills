# Hailuo H3 · 中英模板 / 投喂清单 / 防崩 / 本地降级（第 2 部分，共 2 部分）

> 六节规则、资产映射与占位符见 `hailuo-h3-video-prompt.md`。英文版为权威投喂版、中文版供对照。写口播声音描述前，先按 `hailuo-h3-video-prompt.md`「H3 表演词强度规则」（正式推荐，H3 专用，2026-12-16）由 Step2/Step3 定情绪功能与强度；情绪服务剧情，不得一律写成高唤醒/开心。**情绪表现四则（2026-12-28）**：先潜台词后形容词；每句起—转—收的可听节拍；镜头有立场；节奏/光/声有起伏。

> 槽位说明（2026-12-18）：下文 `<Subject 1>` 的 `<Picture X>` 是角色定妆图的契约槽号。分镜占 `<Picture 1>~<Picture n>` 时，交付物指定定妆图放 `<Picture n+1>`（ComfyUI `ref_image_n`），用户按清单投喂；它只在 `<Subject 1>` 内引用，不是 Shot 锚点。没另传定妆图就不要写这个 Picture 引用。

> 本镜落点（2026-12-18，待实测）：每个 `[Shot N]` 的 `detailed_description` 必须在本镜画面/运镜/镜头事件之后、台词与转场之前写 `本镜落点：…`（英文 `Shot landing: …`）。写该镜最后停在哪个可观察姿态/道具/画面状态；不是连续过程，也不是“镜头结束”的空话。无动作镜头写“保持……”。

> 时长收口（2026-12-28；合法帧 17n+5 @24fps；硬时间边界待按合法帧复测）：H3/ComfyUI 实际提交的是 length 帧数，不是整数秒。先由 Step2/Step3 的剧情、情绪与表演设计得到 `T_design`（TTS/音节只作参考），再 `R=ceil(T_design×24)`→`F=不小于 R 的最小 17n+5`→`C=F/24`（C≤15）。`summary` 的 `时长【Y 秒】` / `duration 【Y seconds】` 写实际秒数 C（可小数，建议 3 位小数：260 帧=10.833 秒、311=12.958 秒、328=13.667 秒）；ComfyUI duration 输入也写 C（或直接填 length=F），若工作流把秒数换算成帧，输入 C 后须核对它的 length 恰为 F。内部帧长与 `[Shot N]` 切点可保留小数/毫秒。`C−T_design` 首选硬时间边界：通过 `[Shot N] At` 后移最后有台词镜头的切点，让前一镜吸收并在落点写明这段时间做什么；本版本不启用“插入前置短镜”（如要启用须先补齐 KF/n/9 宫格/Picture 槽位映射）。只有做不到硬边界时，才在同一镜内写“最后一句前停半拍再开口”（B）；B 是软备选。2026-12-25 的硬边界验收基于错误整数秒前提，现需按合法帧复测；最后一句仍结束在视频结尾，不要放到最后一句之后，不要为腾出尾拍删掉原有 `<cutoff>`，最终以成片实际连接的音轨做 ASR 复核。

> Prompt 卫生（2026-12-28）：`summary` 用正常叙事摘要写主体、镜头流程、参考资产角色；不写“Dialogue is the primary audio / deliver every line… / not shortened / not repeated”等制作指令或口号。`detailed_description` 只写可见/可听与表演，不写余量吸收、切点后移、硬时间边界等制作说明。完整独立台词在 `</d>` 前用句末标点（。？！ / . ? !），不能以 `；` 收尾；`<cutoff>`/`<scenetrans>` 例外。

## 中文模板（复制此结构填充；正文中文，保留官方字段名与语法标记）

```
For the target video, at 0.00 seconds into the target video, <Picture 1> (from [Shot 1]) is fully referenced.

subject_definitions:
<Subject 1> is the first principal character（角色名按本任务），由 <Picture X>（定妆图）定义，【身份层特征：五官/发型/服装/标识/配色，逐字锁死】，在目标视频中全程 100% 一致，说话人编号 (S1)。
以下为单角色示例：<Subject 2> is the 场景环境，由 <Picture 1>~<Picture N>（KFn 分镜图）与以下文字共同定义：【空间/材质/布局/光源/色调锚点】。群像任务按本 skill「群像与动作扩展」为每个角色建立 `<Subject N>`，场景可占任意未用编号。
<Picture 1> is [Shot 1] 的首帧，KF1 构图与画面瞬间基准。
<Picture 2> is [Shot 2] 的构图与画面瞬间基准。（逐镜列至本段最后一镜）
<Picture N+1> is 上段成片尾帧，本段首镜衔接基准。（首段免）
<Audio 1> is the voice-timbre and delivery reference for <Subject 1> (S1)，即参考音色音频：参考其音色与表演质感（delivery），不复制原信号；本镜的具体情绪、强度与节奏按该镜声音描述执行。

summary:
[reference generation + audio reference] 本段【主题】，弧线位置【第 X 节拍 / 全片进度 Y%】，时长【Y 秒（实际秒数 C=F/24，可小数）】。<Subject 1> 在各镜依次【动作概述】，<Audio 1> 作为 (S1) 音色基准；【跨段时：上段尾帧作为首镜衔接基准】。

retention_analysis:
<Subject 1> (appears in [Shot 1], [Shot 3]...): fully_preserved - 身份特征【逐字列出】全程保留，无突变。
<Subject 2> (appears in all shots): fully_preserved - 场景布局、材质、光源与色调保留。
<Picture 1> ([Shot 1] first frame): fully_preserved - 首帧构图与画面瞬间保留。
<Picture N> ([Shot N] composition anchor): fully_preserved - 该镜构图与姿态基准保留。
<Picture N+1> (previous segment last frame): fully_preserved - 上段尾帧的衔接状态保留。（首段免）
<Audio 1>: reference - 音色与 delivery 引导；本镜表演强度与节奏按声音描述执行，不复制原信号。

detailed_description:
【整体风格：3D 卡通/写实/皮克斯式材质 + 统一调色 + 画幅比例】
[Shot 1] 承接首帧 <Picture 1>：景别、机位、构图、画面瞬间（动作定格）、前景/背景层次、焦段/景深、灯光与调色；运镜【方向+速度+幅度】；镜头事件【如有】；本镜落点：【该镜最后停在哪一个可观察姿态/画面状态】；【场景内需精确卡点的声音事件，与可见动作绑定】；转场写在台词之前（如「本镜末甩镜过渡至下一镜」）。角色首次开口：<Subject 1>（声音描述：年轻男声，音高清亮，音色【身份层音色锚点】，语速【必填】；本镜 delivery 按 Step2/Step3：情绪功能 / 强度 + 按句长 1–4 拍声音动作）(S1) says: <d>[中文]台词原文。</d>（画外音：says in an off-screen voiceover: <d>[中文]…</d> while his lips remain completely closed.）。
[Shot 2] At 00:02.500, the camera cuts to 以 <Picture 2> 为构图基准的景别：……（同上字段，含本镜落点）；本镜无对白，<Subject 1> 保持安静、仅以目光与手势回应，本镜音轨只有【非语言声：写具体，正向陈述】。
[Shot N] At 00:MM.mmm, the camera cuts to ……（逐镜写完，切点严格递增）

overall_soundscape:
【1–4 句：贯穿全片的环境床 + 非语言物理动作声，具体质感；不重复 detailed 中的对白/歌唱/diegetic 音乐】

non_diegetic_music:
【配器、速度、节奏、动态变化；无配乐写 N/A】

【负面约束：无多余肢体，无畸形，无穿模，人物五官端正不扭曲，服装与外观全程一致，无文字乱码，无画面抖动，无重影无模糊，构图完整精准】
```

## 英文模板（权威投喂版，全英文正文；`<d>[中文]` 内台词保留原语言）

```
For the target video, at 0.00 seconds into the target video, <Picture 1> (from [Shot 1]) is fully referenced.

subject_definitions:
<Subject 1> is the IP engineer identity defined by <Picture X> (character model sheet), with 【identity traits: face, hair, costume, logo, palette, verbatim】, fully consistent throughout the target video, speaker ID (S1).
<Subject 2> is the environment defined by <Picture 1>~<Picture N> (KFn frame images) and the following text: 【space / material / layout / lighting / palette anchors】.
<Picture 1> is the first frame of [Shot 1], the composition and action anchor of KF1.
<Picture 2> is the composition and action anchor of [Shot 2]. (list through the last shot)
<Picture N+1> is the last frame of the previous segment, the continuity anchor for the opening shot. (omit for the first segment)
<Audio 1> is the voice-timbre and delivery reference for <Subject 1> (S1): its vocal color and performance texture are referenced, the original signal is not copied; this shot's specific emotion, intensity and rhythm follow its spoken delivery description.

summary:
[reference generation + audio reference] 【theme】, arc position 【beat X / Y% of the film】, duration 【Y seconds = actual C = F/24; may be fractional】. <Subject 1> 【action summary per shot】, with <Audio 1> as the voice-timbre reference for (S1). 【cross-segment: the previous segment's last frame anchors the opening shot.】

retention_analysis:
<Subject 1> (appears in [Shot 1], [Shot 3]...): fully_preserved - 【identity traits】are retained with no mutation.
<Subject 2> (appears in all shots): fully_preserved - layout, material, lighting and palette are retained.
<Picture 1> ([Shot 1] first frame): fully_preserved - the opening composition and action are retained.
<Picture N> ([Shot N] composition anchor): fully_preserved - the composition and pose anchor are retained.
<Picture N+1> (previous segment last frame): fully_preserved - the handoff state is retained. (omit for the first segment)
<Audio 1>: reference - timbre and delivery guide; this shot's performance intensity and rhythm follow its spoken delivery description; the original signal is not copied.

detailed_description:
【overall style: 3D cartoon / live-action / Pixar-like material, unified color grading, aspect ratio】
[Shot 1] Begins from <Picture 1>: shot size, camera angle, composition, frozen moment of action, foreground/background layers, focal length and depth of field, lighting and color; camera 【direction + speed + amplitude】; shot event 【if any】; Shot landing: 【the observable pose or frame state where this shot ends】; 【precisely timed diegetic sound events bound to visible actions】; place the transition before the dialogue line (e.g. "the shot ends with a whip pan into the next shot"). First speech: <Subject 1> (voice description: young male, clear high pitch, timbre 【identity-level voice anchor】, pace 【required】; this shot's delivery follows Step 2/Step 3: emotion function / intensity + 1–4 vocal beats by line length) (S1) says: <d>[中文]台词原文。</d> (Voiceover: says in an off-screen voiceover: <d>[中文]…</d> while his lips remain completely closed.)
[Shot 2] At 00:02.500, the camera cuts to a 【shot size】 anchored on <Picture 2>: ... (same fields, including Shot landing); no dialogue in this shot, <Subject 1> stays quiet and responds only with gaze and gestures; the audio track of this shot contains only 【non-verbal sounds, stated positively and specifically】.
[Shot N] At 00:MM.mmm, the camera cuts to ... (all shots, strictly increasing cut times)

overall_soundscape:
【1–4 sentences: the ambient bed and non-verbal physical sounds across the video, concrete textures; do not repeat dialogue / singing / diegetic music already in detailed_description】

non_diegetic_music:
【instrumentation, tempo, rhythm and dynamic changes; write N/A if none】

[Negative constraints: no extra limbs, no deformities, no clipping, undistorted facial features, consistent costume and appearance, no garbled text, no camera shake, no ghosting or blur, complete and precise composition]
```

## 投喂清单（每段必附，纯文字，本 skill 不生成媒体）

```
📎 本段投喂清单（除 Prompt 外，按本表投喂；只列本契约规定的槽位）
├─ Prompt Optimizer：关闭（精确控制）
├─ KF 画面单格图：<Picture 1>~<Picture N> ← KFn 单格图（从已生成九宫格裁出——勿逐格重新生成、勿传九宫格整图；投喂顺序＝编号顺序）
├─ 定妆图（如另行上传）：<Picture N+1> ← 角色定妆图.jpg（身份基准；只在对应 <Subject N> 定义内引用，不是分镜镜头）
├─ 参考音色音频：<Audio 1> ← 音色参考.mp3（音色基准，对应 (S1)）
├─ 尾帧图（仅本契约列入时；未列入删除）：<Picture M> ← 上段成片最后一帧导出图（契约槽号；首段免）
└─ 上段音轨（仅本契约列入时；未列入删除）：<Audio M> ← 上段成片音轨（契约槽号；首段免）
```

- 裁格优先：参考图从已生成的九宫格分镜图裁出对应格，不重新生成单格（省时省额度；单格补生成 Prompt 仅在裁格不可用时兜底）。
- **交付物先定槽位，用户按清单投喂**：定妆图、尾帧、上段音轨都是工作流相关的条件输入。写进契约的就列清单让用户照此上传；没列入的不得写进 Prompt 或清单。角色定妆图若另行上传，占下一张 `<Picture n+1>`（分镜占 `<Picture 1>~<Picture n>` 时）；“不单列 Picture 条目”只表示不列为 Shot 锚点，不表示“不编号”。
- “三件套缺一即飘”（人物变脸/风格漂移/音色变化）只在用户同时接入 KF+定妆+音色的工作流中成立；不是强制虚构输入的借口。
- **ComfyUI 工作流通道映射（2026-12-04 实测；2026-12-18 补槽位澄清）**：KF 画面单格图→`ref_image_0~8` 的前 n 槽；单独上传的角色定妆图→下一个槽（通常 `ref_image_n`，对应 `<Picture n+1>`）；参考音色音频→`ref_audio_0`（需同时接 audio_vae）。尾帧图/上段成片音轨只有契约列入时才占独立槽（通常 ref_image / ref_audio 的后续槽），不得冒用定妆图槽或写成契约外的标签。投喂清单各项与节点端口一一对应，接线数＝映射声明数。
- 提示词投喂时**英文版为权威版**；中文版供阅读与本地通道对照（若平台解析中文异常，改用英文版）。

## 防崩/负面约束清单（中英文模板均须包含）

- 人物五官端正不扭曲 / Undistorted facial features
- 服装与外观全程一致 / Consistent costume and appearance
- 无多余肢体、无畸形、无穿模 / No extra limbs, no deformities, no clipping
- 无文字乱码 / No garbled text（屏幕文字放英文双引号内，实测可显著提升渲染正确率）
- 无画面抖动 / No camera shake（设计需要的手持感除外）
- 无重影无模糊 / No ghosting or blur
- 构图完整精准 / Complete and precise composition

## 措辞库（P4 缩水版，只取句式，不整段套用）

- 切点句：`[Shot 2] At 00:02.500, the camera cuts to …`（切镜必须带来新信息）
- 本镜落点：`本镜落点：父亲的手仍挡在读数前，女儿的目光停在玻璃反光里；两人的视线错开。` / `Shot landing: her gaze stays on the glass reflection while his hand remains over the readout; neither meets the other's eyes.`
- 动作 + 声音：`as the tray slides out, a low metallic scrape drags across the rail`
- 焦点（写成定时事件，不写镜头属性）：`focus starts on her hands, then shifts to the doorway behind her at about the halfway point; her hands go soft`
- 可见后果：`the corridor behind her compresses into soft vertical bands`
- 对白行：`<Subject 1> (S1) is on-screen, facing the camera and speaking visibly, …，says: <d>…</d>`
- 转场：动作剪辑 / 匹配剪辑 / 甩镜 / 前景遮挡，写在前一帧；切点由帧时长机械编译，禁手工改。

## 本地降级附录（旧实测规则，官方主线不通时才启用）

> 以下为本地 ComfyUI int8 通道的历史实测写法，**不进六节主线**。仅在官方 `<d>` 语法/六节结构在本机实测失败时，按此降级并逐项标注原因。

- **画面旁白变体**：无人帧台词写 `画面旁白："台词原文"`（标记词后必须加冒号；无冒号则台词乱）。三轮实测演进：仅写「（画外音）」不识别 → 加「画面旁白」改善但不稳 → 加冒号后稳定。
- **音效三标记**：`音效：` / `环境音：` / `配乐：` + 叙述式内容（冒号机制与画面旁白同构推演）。若音效仍不明显，候选根因＝int8 量化受损 / 音效遵循弱。
- **`[0s-Xs]` 持续段时间码**：六节切点制在本机不通时，退回持续段连续覆盖 0s→段时长（禁间隙/重叠）。
- **`</d>` 后禁跟文字**：本地实测称闭标记后内容会被当台词延续念出；与官方 lips-closed 例句冲突时，按拍板以官方为准（闭标记后仅允许 lips-closed 短语），本地异常再回退此规则。

---
