# 参考预算与多角色参考板

本文件是 `lbj-ensemble-action-director` v0.1 的参考预算补充规则；基础槽位契约见本 skill `SKILL.md` 的「输入槽位契约」与 `references/delivery-checks.md`。

## 一、官方硬上限

以 MiniMax-H3 官方 README 的 H3-Base-Ref2VA 输入规格为准：

| 项目 | 上限 |
|---|---:|
| 图片 | ≤ 9 张 |
| 视频 | ≤ 3 段；每段 2–15 秒；总时长 ≤15 秒 |
| 音频 | ≤ 3 段；每段 2–15 秒；总时长 ≤15 秒 |
| 混合输入总文件数 | ≤ 12 个文件 |

官方入口：[MiniMax-H3 README](https://github.com/MiniMax-AI/MiniMax-H3)。

`H3-Context-IR` 的输入接口同样要求 reference images ≤9、混合输入 ≤12 个文件；它只负责增强 Prompt，**不会增加图片槽位**。  
官方文档：[H3-Context-IR API](https://platform.minimax.io/docs/api-reference/video-generation-v2-h3-context-ir)。

不要尝试用以下方式“绕过”：

- 把第 10 张图塞进同一个 `ref_images` 列表；
- 修改本地节点或模型代码来多喂参考；
- 声称 Context-IR、2K Regenerate 或 2K/768p 切换能增加参考槽位；
- 在一张图里伪装成多个文件。

这些都不是官方的有效输入路径。

## 二、有效容量不是角色数

官方 `ref-en.txt` 说明：

> One subject may be defined by multiple reference assets, and one reference asset may provide multiple subjects.

所以 **9 张图不是 9 个角色**：一张 Cast Sheet 可以定义多个 `<Subject>`；反过来，一个 Subject 也可以用多张参考图描述不同角度。

官方来源：[ref-en.txt](https://github.com/MiniMax-AI/MiniMax-H3/blob/main/skills/h3-prompt-writing/references/ref-en.txt)。

## 三、v0.1 的保守预算表

设：

- `n` = 每张 KF 单独占一张图的 KF 数（本 skill 的默认做法）
- `c` = 独立角色参考图数
- `s` = 其他参考图数（独立场景图、道具特写等；KF 已承载的场景不重复算）
- `v` = 参考视频数
- `a` = 参考音频数

```text
图片 I = n + c + s ≤ 9
总参考 T = I + v + a ≤ 12
v ≤ 3，a ≤ 3
所有参考视频总时长 ≤ 15 秒，所有参考音频总时长 ≤ 15 秒
```

这是**本 skill 的保守规划口径**，不是模型底层定律。若把多张 KF 合并成一张故事板参考、一个角色用多张图、或者一张图同时承载多个 Subject，按**实际文件数**重算；硬上限仍是官方 9 图 / 12 文件。

### 常见配置

| 配置 | 图片 | 最多 KF 数（未计独立场景图） |
|---|---:|---:|
| 2 角色各自独立图 | 2+n | 7 |
| 3 角色各自独立图 | 3+n | 6 |
| 4 角色各自独立图 | 4+n | 5 |
| 4 角色合并为 1 张 Cast Sheet | 1+n | 8 |

注意混合文件上限：例如 4 张独立角色图 + 5 张 KF + 3 段音频 = 12 个文件，已无空间再放参考视频。

## 四、超出预算的处理顺序

1. 去掉不必要的独立场景图：KF 已含环境，用文字补环境锚即可；
2. 次要角色不设独立参考图：让 KF 画面和文字定义承担身份；
3. 把多个角色的设定图合成一张 **Cast Sheet**；
4. 减少 `n`（把必要瞬间合并/拆容器；不能删关键动作）；
5. 按本 skill 的拆容器规则分段，每段只挂该段出场的角色参考。

若 4 个以上角色都需要独立音色：H3 音频参考只有 3 段，主角色优先用 `<Audio N>`，其余用稳定的**文字声线描述**；不要假装 `<Audio>` 可以超过 3。

## 五、Cast Sheet（组合角色板）

### 适用

- 独立角色图数量超预算；
- 多个次要角色都有身份要求，但没有足够图片槽位；
- 4 人以上的群像（v0.1 标 `[实验]`）。

### 写法

一张图内按 2×2 / 2×3 网格排版，每个角色独立区域，统一画幅、光线和比例：

- 写清位置与 Subject 对应，例如：

```text
<Picture 2> is a composite character reference sheet:
upper-left = <Subject 1> (S1), lower-left = <Subject 2> (S2),
upper-right = <Subject 3> (S3), lower-right = <Subject 4> (S4).
```

- 同一角色的脸、服装、体型、标志物与全片一致；
- 角色之间不叠压、不共脸、不共用裁切边缘；
- 图内不要放抽象风格词、多套无关服装或过多小字；
- 图片须满足 H3 的宽高限制（长宽 256–5760、宽高比 0.4–2.5、单图 ≤30MB）。

### 必须验证

“Cast Sheet 省槽位”不等于“身份更清楚”。可能出现：

- 一人脸/服装串到另一人；
- 面部像素减少，角色辨识下降；
- 模型把板子当“多人同框场景”而非独立参考；
- 多个 Subject 的 Speaker/Audio 绑定错位。

所以 v0.1 必须做单变量 A/B：同一 brief、同一时长、同 seed 条件下，**独立角色图 vs 合并角色板**；失败就回退，不把 Cast Sheet 当默认。

## 六、参考视频与 Context-IR

- 参考视频最多 3 段、总时长 ≤15 秒，计入总文件数。适合**动作轨迹、运镜、动作预演**，不能假定它能替代多张身份参考图；它会引入时间结构/运动影响。
- `H3-Context-IR` 是理解/增强 Prompt 的预处理，不增加输入槽位；预算按它的输入文件同样计算。
- 本地节点即使接受更多张，也超出官方规格，不能写进正式支持承诺。

## 七、提交前预检

- [ ] 实际图片数 ≤9、参考视频数 ≤3、参考音频数 ≤3、总文件数 ≤12；
- [ ] 每个角色都有 Subject、Speaker、Picture、Audio/文字声线映射；
- [ ] 同一 `<Picture N>` 承载多个 Subject 时，位置说明已写；
- [ ] 所有 KF 的 `<Picture N>` 与槽位一一对应，没有重复槽位冲突；
- [ ] 若用 Cast Sheet，有“独立图 vs 组合图”的实测记录；
- [ ] 没有用非官方方式突破上限。
