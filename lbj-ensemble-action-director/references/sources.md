# 来源与边界（v0.1）

本 skill 的群像/动作补充是对公开资料和开源 skill 的规则改写，不复制其整套文件。引用日期与 commit 固定，便于后续复核。

## 官方 MiniMax H3

- MiniMax-H3 仓库：<https://github.com/MiniMax-AI/MiniMax-H3>（2026-12-28 查阅，HEAD `199b7d0e1fd95e7b3eafa8c15eca692534142427`）
  - H3-Base-Ref2VA 参考输入规格：图片 ≤9、视频 ≤3（每段 2–15 秒，合计 ≤15 秒）、音频 ≤3（每段 2–15 秒，合计 ≤15 秒）、混合参考文件 ≤12。
  - `H3-Context-IR` 同一输入契约；它是预处理，只返回增强 Prompt。
- 官方 prompt-writing skill：<https://github.com/MiniMax-AI/MiniMax-H3/tree/main/skills/h3-prompt-writing>
  - `ref-en.txt`：六节顺序、参考标签、`<Audio N>`、`summary`、`detailed_description`、"one reference asset may provide multiple subjects" 等。
  - `base-en.txt`：对白 `<d>`、`<scenetrans>`、`<cutoff>` 等基础语法。
- `H3-Context-IR API`：<https://platform.minimax.io/docs/api-reference/video-generation-v2-h3-context-ir>

## 开源参考

### `zenstory-ai/drama-skills`（MIT）

- 仓库：<https://github.com/zenstory-ai/drama-skills>；查阅 commit `590755059d9d0d32c05a06effdabe6a25adc5869`（2026-12-26）。
- 借用的思路：
  - `skills/short-drama-storyboard/references/fight-craft.md`：起手→拆招→结果、单招一拍例外、受击借位、多人围攻方位清楚、攻防焦点；
  - `skills/short-drama-storyboard/SKILL.md`：3 人以上/复杂换位的场景站位、同框反应分工、按镜中实际出场角色管理参考；
  - `skills/short-drama-assets/references/continuity-and-locks.md`：伤势/持物/环境破坏的连续状态（连戏）记录。
- **不借用**：整套 `剧集/` 项目流程、`SHOT/IMG/REF` 文档协议、所有 `craft_default`/`taste_option` 规则。它们与本 skill 的单段提示词资产不同。
- MIT 许可：保留原仓库的版权与许可声明；本 skill 只是改写思路，若将来直接引用原文/表格，需要同时保留来源。

### `irenerachel/fight-prompt-director`（MIT）

- 仓库：<https://github.com/irenerachel/fight-prompt-director>；查阅 commit `fee4387b4c53a4b282efa67e143ac9b54d964150`（2026-09-02）。
- 借用的思路：
  - 每名角色有独立动作档案；
  - 每轮交锋的发起→目标→接触/格挡→反应→位移→下一拍接口；
  - 位置、朝向、武器、弹道、伤势跨镜连续；
  - 每镜一个主要职责。
- **不借用**：默认三强度 × 标准/极速的多版本输出；其 H3 的时间组织方法；其具体时间数值。我们的 H3 必须沿用 `lbj-narrative-director` 的合法帧 `17n+5` 与实际秒数规则。

### `UnderleveledBuilder/awesome-short-drama-skills`（CC0）

- 仓库：<https://github.com/UnderleveledBuilder/awesome-short-drama-skills>；查阅 commit `bf327c27694c8723925494a6005036588775c3a2`（2026-12-28）。
- 仅用于发现相关 skill 与阅读选型信息；它是目录，不是规则来源。

## 没有采用的方案

- **突破 H3 的 9 图上限**：官方 H3 Base Ref2VA 与 H3-Context-IR 都执行同一输入上限；没有官方补丁。
- **直接把 >9 张图喂给本地节点/改造模型**：超出官方规格，未验证，不写入本 skill。
- **让一个 Subject 代表多人、或用一张极宽拼图**：会造成身份、声线、槽位和画面注意力混乱；不采用。
- **默认输出多个强度版本**：成本高且不是本 skill 的默认承诺。

## 试验状态

- v0.1 是试验版。多角色身份/声线在 H3 中仍有风险，相关开放 issue：
  - <https://github.com/MiniMax-AI/MiniMax-H3/issues/17>（多主体声线 / 身份串扰）
  - <https://github.com/MiniMax-AI/MiniMax-H3/issues/100>（多段音色参考下 A→B→A→B 回合声线丢失或互换）
  - <https://github.com/MiniMax-AI/MiniMax-H3/issues/95>（独立参考音频导致额外/重复普通话台词）
- 这些是公开的用户报告/issue，不是官方已解决的结论。试跑结果须记录在验收表里，不得用“单次通过”升级成稳定承诺。
