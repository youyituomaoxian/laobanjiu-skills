# Seedance 2.5 · 中英模板与防崩清单（第 2 部分，共 2 部分）

> 规则、参数与占位符见 `seedance-video-prompt.md`。本文件是可直接填充的中英复制框。

## 中文模板（复制此结构填充）

```
【①素材绑定】
【参考映射声明：图像1=KF1画面/首帧（构图与画面瞬间基准），图像2=KF3画面（构图基准），图像3=角色定妆（仅提供身份）；各素材仅提供参考、不锁定画面内容，动作与运镜以文字为准】

【②一句话概述】
按 KF1→KF2→…→KFn 时间顺序（n ≤ 9，按本段剧情定），生成【对应时间】秒、【画幅比例，与分镜图一致，默认16:9】、电影级【对应的主题】主题连贯视频，【弧线位置】。【核心主体设定（全程100%统一，无任何突变）：主体、环境、视觉锚点】。【主题与情感节奏：本段节拍、镜头推进逻辑、画面质感】。

【③时间轴（整数秒连续区间，由帧时长机械编译、禁手工编辑；时间为指导节奏非帧级剪辑）】
0–Xs｜KF1：【主体动作；次级动作；运镜：单条路径】；【台词：角色（说，语气，语速）"逐字台词"】；【音效：并入本帧动作句（不另起标签句）】；【镜头事件：触发KF与叙事理由】；【前帧末转场（如有）】
X–Ys｜KF2：（同上格式，逐帧展开至 KFn）
…
结尾帧：镜头最终停在【结尾帧/停止点】，揭示【揭示内容】。

【④全局约束】
声音：配乐：【走向】；环境音：【底色】（帧内音效已在时间轴绑定可见动作，此处不重复）。
台词按语义断句逐句挂帧、逐字嵌入对应KF，口型与语音精准同步，语速自然。
无字幕；无背景音乐（配乐槽位明确要求时写「除指定配乐外无其他背景音乐」）。
防崩约束：人物五官端正不扭曲，肢体比例正常，无穿模无崩坏，无多余肢体，无畸形，无重影无模糊，画面元素不错乱，构图完整精准，无违和拼接。
```

## 英文模板（Copy this structure and fill in）

```
[1. Asset Binding]
[Reference mapping: Image 1 = KF1 frame / first frame (composition and moment baseline), Image 2 = KF3 frame (composition baseline), Image 3 = character model sheet (identity only); every asset provides reference only and does not lock the picture content; motion and camera follow the text]

[2. One-sentence Overview]
Follow the time sequence KF1 → KF2 → … → KFn (n ≤ 9, per this segment's story needs) to generate a coherent cinematic 【corresponding theme】 video in 【corresponding time】 seconds, aspect ratio 【aspect ratio — matching the storyboard panels, default 16:9 landscape】, 【arc position】. [Core subject settings — 100% consistent throughout, no mutations: subject, environment, visual anchor]. [Theme & emotional rhythm: beats covered, shot-progression logic, picture texture].

[3. Timeline (integer-second continuous ranges, mechanically compiled from frame durations, no manual editing; timing guides rhythm, not frame-level cutting)]
0–Xs | KF1: [subject action; secondary action; camera: a single movement path]; [dialogue: Character (speaking, tone, pace) "verbatim line"]; [sound effect: narrative-style event sound]; [camera beat: trigger KF and narrative reason]; [end-of-frame transition if any]
X–Ys | KF2: (same format, frame by frame through KFn)
…
Ending frame: the shot settles on [ending frame / stopping point], revealing [what is revealed].

[4. Global Constraints]
Sound: score: [trajectory]; ambience: [bed] (in-frame effects are bound to visible actions in the timeline and are not repeated here).
Dialogue is split by semantic pauses across KFs and embedded verbatim in each KF; lip-sync precisely matched, natural speaking pace.
No subtitles; no background music (when a score is explicitly specified, write "no background music other than the specified score").
Anti-glitch constraints: proper and undistorted facial features, normal body proportions, no model penetration or collapse, no extra limbs, no deformities, no ghosting or blurring, orderly picture elements, complete and precise composition, no incongruous splicing.
```

---

## 防崩约束清单（中英 Prompt 均须包含）

- 人物五官端正不扭曲 / Proper and undistorted facial features
- 肢体比例正常 / Normal body proportions
- 无穿模无崩坏 / No model penetration or collapse
- 无多余肢体、无畸形 / No extra limbs, no deformities
- 无重影无模糊 / No ghosting or blurring
- 画面元素不错乱 / Orderly picture elements
- 构图完整精准 / Complete and precise composition
- 无违和拼接 / No incongruous splicing
- 口型与台词精准同步 / Lip-sync precisely matched to dialogue
- 台词清晰、语速自然 / Clear speech at natural pace

---

## 措辞库（P4 缩水版，只取句式，不整段套用）

- 动作 + 声音绑定：`机盖合拢的一刻，一记清脆厚重的金属咔声在硬墙面上弹开`；英文 `the instant the lid closes, a crisp metallic clack bounces off the hard wall`
- 三层分离：`主体动作：…；次级动作：…（伴随运动）；运镜：单条路径（推 / 拉 / 跟 / 环绕，只选一）`
- 焦点转移：`焦点先落在…，到约一半时转到…，前者随之变虚`
- 可见后果：`背景被压成柔和的竖条` / `the background compresses into soft vertical bands`；`桌面边缘切过画面底部，背后看见天花板`
- 收尾停点：`镜头最终停在…，画面不再进入新元素`
- 转场写法：动作剪辑 / 匹配剪辑 / 甩镜 / 前景遮挡，只写在前一帧句尾
- 纪律：一镜一条运镜路径；不写「电影感 / 大师级 / 8K」等空词。
