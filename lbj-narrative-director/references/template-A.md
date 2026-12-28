# 模板 A · 双版本双栏分节结构（用户点名即套用）

> 触发：用户说「用模板A / 套模板A / 按模板A来 / 模版A」时，**直接按本框架产出**，不再询问结构，也不再用别的排版。
> 本模板只管「文档结构与交互」；分镜、台词、生图/视频 Prompt 的内容规则仍按 SKILL.md 与对应模型模板执行。

## 一、适用场景

- 一集多段（段数 ≥ 2），需要**中文口播版**与**英文口播版**并行交付；
- 每个版本都要能按「段 → 版本 → 节」逐级折叠；
- 每个投喂单元都能单独复制（左中文对照 / 右英文投喂）。

## 二、层级（固定）

```
文件
├─ 口径说明（details.part，默认 open）
├─ 帧预算表（details.part，可选：有 Step2/Step3 表演时长预算时必给）
├─ 段 1（details.segf）
│  ├─ 同源对照条（div.feedbox，写中文帧 ↔ 英文帧、运镜/事件/音效继承）
│  ├─ 版本 A（details.part.ver）｜中文口播 + 中文画面
│  │  ├─ 节 1（details.part）→ 双栏 pair + 投喂清单
│  │  └─ 节 2（details.part，可选：容器化拆分时与版本 B 同构）→ 双栏 pair + 投喂清单
│  └─ 版本 B（details.part.ver）｜英文口播 + 英文画面
│     ├─ 节 1（details.part）→ 双栏 pair + 投喂清单
│     └─ 节 2（details.part）→ 双栏 pair + 投喂清单
├─ 段 2 …段 N（同构）
├─ 附 0（details.part）｜中文帧单格（每格 details.kf-single，中英各一）
├─ 附 1（details.part）｜英文帧单格（每格 details.kf-single）
└─ 附 2（details.part）｜术语读音母版（可选）
```

## 三、编号硬规则（违规即重排）

- **中文版与英文版是两个版本，节号各自从 1 起、互不接续**。
- 反例（禁止）：段内「节 1 中文 → 节 2 容器 1A → 节 3 容器 1B」——跨版本连续编号。
- 正例（必须）：`版本 A → 节 1` 或 `版本 A → 节 1、节 2`；`版本 B → 节 1、节 2`（版本 A/B 均允许 1..N 节，容器化时每容器一节；节标题可写「节 1 · 容器 1A」）。
- 节号只在所属版本块内有效；任何交叉引用都写「版本 X · 节 n」，不写裸「节 n」。

## 四、双栏模块（每个节一个）

```html
<div class="pair">
  <div class="cpwrap"><div class="cpbar cn"><span>中文提示词（左）</span><button class="cpb" onclick="cp(201)">📋 复制</button></div><pre class="cp" id="cp201">…</pre></div>
  <div class="cpwrap"><div class="cpbar"><span>English 投喂提示词（右 · 权威版）</span><button class="cpb" onclick="cp(301)">📋 复制</button></div><pre class="cp" id="cp301">…</pre></div>
</div>
```

- 左＝中文提示词（中文对照：正文中文，台词保留 `<d>[English]…</d>` 等目标语言标记，画面英文文字原样引用）。
- 右＝英文/目标语言提示词（权威投喂版，全英文正文）。
- 两框内容同分镜、同台词、同音效，仅叙述语言不同；**逐字同源**，不各写一套。
- 每框独立 id 与复制按钮；`cp()` 用 `document.getElementById("cp"+id)`。

## 五、复制框 id 号段约定

| 号段 | 用途 |
|---|---|
| 1–99 | 中文版视频 Prompt（按段/节顺序） |
| 101–199 | 英文版视频 Prompt |
| 201+ / 301+ | 中文版双栏左/右（每节一对） |
| 401+ | 单格补生成（每格中英各一，顺序编号） |

不同号段不得复用；id 与 `onclick="cp(N)"` 必须一一对应且唯一。

## 六、折叠默认态

- 首段 `open`；其余段收起。
- 版本 A、版本 B 均 `open`；节默认收起或首节展开；版本 A 变多节后同样按首节展开处理。
- 附 0/1 每格独立 `details.kf-single`，默认收起。
- 口径说明、帧预算默认展开。

## 七、内容规则（继承 SKILL）

- **中文版**＝已审批中文口播原文（逐字），中文画面字、中文运镜/镜头事件/音效分布原样；不改写不润色。
- **英文版**＝已审批英文台词逐字；画面可见文字按用户指令切英文；每帧时长按 Step2/Step3 剧情与情绪表演设计重排；段/容器断点落在句界；出镜口播 `<Subject 1> (S1) is on-screen…`；静默镜只写正向音轨；声音并入动作句（as/when/the instant），不写响度与衰减。
- 两版同分镜：格数、景别、机位、构图、画面瞬间、运镜、镜头事件、音效事件逐帧对应，不重做。
- 单格 Prompt 与本节双栏逐字同源（锚点 + 画面描述 + Style 尾缀）。
- **容器与时长（2026-12-15，2026-12-18 按模型与限额对象修正）**：每个投喂容器（节 / 每条视频 Prompt）≤ 路由模型上限——H3 15 秒，Seedance 2.5 30 秒；模板 A 外层「段」是文档/叙事分组，可包含多个节，段总时长 = 各节之和，不另套单节上限。按 Step2/Step3 的剧情节拍与表演预算排帧（每句注明情绪功能、停顿、呼吸、收势、动作与余味；TTS/音节只作参照）；按表演设计在容器上限内放不下，或有相邻同说话人并句风险时，按句界拆容器（1A/1B、2A/2B…），两版各自按本语言表演设计但容器代号对齐；容器内 `[Shot N]`/`<Picture N>` 从 1 起、时间码从 00:00 起；拆容器时本段 KF 编号保持 KF1..KFn 不变（不跨段、不因容器重编号）。
- **数据表驱动（推荐，2026-12-15）**：多段/双版本先建 KF 数据表（段/容器/KF/时长/台词/画面描述/画面字），标题、摘要、标签、Prompt 从同一表派生；大文件优先重新生成，就地编辑时整块替换 + 交付前跑 `references/delivery-checks.md` A–C。
- **输入槽位表（2026-12-18）**：交付物先定义槽位表，用户按表投喂（用户事先指定固定工作流则先服从）。分镜单格为 `<Picture 1>~<Picture n>`；如另传角色定妆图，它占下一张 `<Picture n+1>`，只在 `<Subject 1>` 定义里引用、不列为 Shot 锚点；`<Audio 1>` 为音色参考。契约没列入的尾帧、上段音轨、设备图不得写进 Prompt 或每节投喂清单（详见 SKILL「输入槽位契约」）。
- **H3/ComfyUI 合法帧数（2026-12-28；硬时间边界待按合法帧复测，B 软停顿为软备选）**：每个投喂节实际提交的是 length 帧数；合法帧长 `F=17n+5`（24fps），实际秒数 `C=F/24`（≤15 秒）。中英文两版各自按本语言 Step2/Step3 表演设计：`T_design`→`R=ceil(T_design×24)`→`F=不小于 R 的最小合法帧数`→`C=F/24`，数值可不同。Prompt `summary`、节标题、帧预算、ComfyUI 的 duration 输入都写 C（可为小数，建议 3 位小数），length=F；若工作流把秒数换算成帧，输入 C 后须核对 length 恰为 F。**不再要求整数 C**，也不把 UI 输入秒数直接当作实际秒数。`C−T_design` 首选硬时间边界：用 `[Shot N] At` 吸收（后移最后有台词镜头的切点让前一镜吸收，并在该镜落点写明这段时间做什么）；本版本不启用“插入前置短镜”。最后一句仍贴住视频结尾；只有做不到硬边界才写同一镜内“停半拍再开口”的 B 自然语言（软备选）。2026-12-25 的旧硬边界验收基于错误整数秒前提，已降为待复测。不设句后无主尾拍，不为做尾拍删掉原有 `<cutoff>`，最终按成片实际连接的音轨复核（细则见 SKILL「H3 / ComfyUI 合法帧数收口」）。

## 八、CSS 片段（可直接复制）

```css
.wrap{max-width:1360px;margin:0 auto;padding:26px 22px 60px}
details.segf{border:1px solid var(--line);border-radius:12px;margin-bottom:18px;background:#fdfefe}
details.segf>summary{cursor:pointer;padding:13px 18px;font-weight:800;color:#fff;background:linear-gradient(90deg,#0A2540,#005EAE);border-radius:12px;list-style:none}
details.part{border:1px solid var(--line);border-radius:10px;margin:10px 0;background:#fff}
details.part>summary{cursor:pointer;padding:10px 14px;font-weight:700;color:#005EAE;background:#f2f8ff;border-radius:10px;list-style:none}
details.segf>summary::-webkit-details-marker,details.part>summary::-webkit-details-marker{display:none}
.ver>summary{background:linear-gradient(90deg,#e6f0fa,#f8fcff);color:#0A2540;font-weight:800}
.pair{display:grid;grid-template-columns:1fr 1fr;gap:12px;align-items:start}
@media (max-width:1000px){.pair{grid-template-columns:1fr}}
.cpbar{display:flex;justify-content:space-between;align-items:center;background:#0A2540;color:#cfe4f7;border-radius:8px 8px 0 0;padding:6px 12px;font-size:12px}
.cpbar.cn{background:#0b3a5c}
pre.cp{background:#0d1f33;color:#d7e9fb;border-radius:0 0 8px 8px;padding:13px 15px;font:12.2px/1.7 "JetBrains Mono",Consolas,monospace;white-space:pre-wrap;max-height:520px;overflow:auto;margin:0}
.feedbox{background:#f4fbf6;border:1px solid #d5ecd9;border-left:3px solid #34a853;border-radius:8px;padding:10px 14px;margin:10px 0;font-size:12.6px}
```

## 九、自检清单（交付前逐条过）

- [ ] 段数 = 叙事段数；每段都有版本 A 与版本 B 两个独立块。
- [ ] 两个版本节号各自从 1 起，**无跨版本连续编号**。
- [ ] 每节都是左中右英双栏 + 投喂清单；两框同源。
- [ ] 复制框 id 唯一、按钮与 id 一一对应。
- [ ] 结构与转义、时长派生、分镜图静态化、台词与动作按 `references/delivery-checks.md` 逐项过（最关键：`<details>` 数量/深度归零、无截断标签、`<pre>` 内无未转义 `<`、id/按钮一一对应）。
- [ ] 中文版内容与已审批稿逐字一致；英文版台词逐字、帧长有 Step2/Step3 表演预算依据。
- [ ] 单格附录每格可单独重生成，锚点与双栏一致。

- [ ] 版本 A/B 各自允许 1..N 节；节号在版本块内从 1 连续。
- [ ] 段内各容器之和 = 段标题时长；单容器 ≤ 路由模型上限（H3 15 秒 / Seedance 2.5 30 秒）；单帧 ≤ 帧秒×6。
- [ ] 吐字提示逐字同源、同语言、无否定式（见 dialogue-and-visual-rules.md）。
- [ ] **情绪表现四则**逐项过：潜台词先于形容词；逐句起—转—收的可听节拍；镜头有立场；节奏/光/声有起伏；Step3 情绪强度与表演计划不是情绪词清单。

## 十、禁止

1. 禁止把中文版与英文版混进同一节序列（节号接龙）。
2. 禁止只给英文版、不给中文版（或反之）——模板 A 的默认交付是两个版本块。
3. 禁止用表格替代双栏（复制框必须左右并排、各自可复制）。
4. 禁止省略投喂清单或单格附录（用户明确只要其一的情形除外）。
5. 禁止在本模板内生成图片或视频。

> 模板 A 由 EP02 英文重制（2026-12-10）沉淀而来；结构与编号规则以本文件为准，内容规则以 SKILL.md 与模型模板为准。
