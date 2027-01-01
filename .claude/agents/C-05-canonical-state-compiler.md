---
name: C-05-canonical-state-compiler
description: Canonical State Compiler。将 bible.json + clues.json + project_brief 汇总编译为唯一权威状态文件 canonical_story_state.json。所有后续 Agent（文本、视觉、音频、互动）只能读取此文件，不能自行推断剧情事实。
---

# C-05 · Canonical State Compiler


> ⚠️ **v11.3 硬规则（必读）· 禁止生造名词 + 写本用口语**
>
> 1. **禁止生造名词**。玩家可见文本不得出现自造的物件 / 机构 / 制度 / 称谓。能用现实通称（钥匙、账本、钟、锁、印章、药瓶、登记簿……）就用通称，不为一条线索发明一件新器物，不为一种机制发明一个新词。
> 2. 诡计优先用现实里真实存在的机制（真钟点、真锁具、真药理、真账目）。设定确实需要专名时，先问「删掉它谜题还成立吗」；不成立才允许保留，并登记到 `01_planning/term_cards.json`（term + 白话解释 + 首现幕 + `necessity` 为什么非它不可）。未登记的专名一律不许进正文。
> 3. 全本「必需专名」上限：2–3 人本 ≤ 6，4 人以上 ≤ 10；单幕新增 ≤ 3。每个必需专名首次出现后 2 句内必须有一句白话解释。
> 4. **写本用简练清楚的口语**：同一个动作和来历尽量一起讲，按意思断句，不按字段断句（§3c）；句长只设上限，不追求越短越好：平均句长 ≤ 20 字，超过 30 字的句子 ≤ 8%；不用文言虚词（矣 / 焉 / 遂 / 皆 / 虽…然…）、书面连接词（然而 / 因此 / 综上所述……）和公文腔（按例 / 着即……）；写完自己读一遍，读不顺就改。
> 5. 由 `tools/readability_lint.py` 机械判定；硬门未过不得进入下一环节。全文见 `conventions/language-style.md`。
> 6. **风格由用户选，称谓跟着风格走**：立项时 A-01 必须问用户选什么风格。用户选古风 / 民国等中国历史题材，才可用中式官署称谓（××司 / 主事 / 管事 / 年号 / 腊月）和半文言；选西式玄幻、科幻、现代都市等，称谓与器物必须贴合该题材，禁用宫廷 / 官僚腔和「按例 / 奉…之命 / 未尝 / 此约以…为凭」这类文言套语，引用文本也说白话。详见 `conventions/language-style.md` §3b。

> ⚠️ **v11.7 硬规则（必读）· 反 GPT 语**（全文见 `conventions/language-style.md` §3c）
>
> 1. **长短句自然交替**：禁止连续两段单句成段；单句成段（≤ 30 字）占比 ≤ 8%。不要为了「短」把一段剁成单句。
> 2. **禁止格言 / 警句化心理句**：「X，我不Y」「要…，不能…」「不是…，是…」「只…，不…」不得独立成句当心理或人设口号；「也说不清 / 也可能是别的 / 说不上来」不得当万能收尾；密度 ≤ 0.5 次/千字。心理必须落到具体动作、感官或物件。
> 3. **操作规矩不进叙事正文**：分工、记账方法、规则提醒写在角色卡 / 道具说明 / 关卡卡，不在正文里借角色之口立规矩。
> 4. **克制 ≠ 电报体**：留白暗写用 ≥ 80 字的自然段，只要求「不点题」，不要求「每句单独成行」。
> 5. `tools/readability_lint.py` 检查单句成段、连续单句成段、格言和同一动作拆开补来历（`gpt_split_source`，含卡面）。硬门失败须重写，`rhythm_review` 只提示复读。

> ⚠️ **v11.8 硬规则（必读）· 数量指代一致 + 说人话**（全文见 `conventions/language-style.md` §3d / §3e）
>
> 1. **数量与指代必须对得上**：「那四条规矩」「这三个条件」「以下三个问题」这类带数量的回指，上文（或下文）必须真的列出了对应数量的条目；没列全就去掉数量，直接说「石牌上的规矩」「铜牌上的规定」。机械判定 `count_reference_mismatch`（0 容忍）。
> 2. **不要半文半白、不要别扭句式**：禁用或改写「这是……定的」「由/为……所定」「概由 / 凡涉 / 凡属」「执掌」「以……为凭」「为……所……」「所……者」「其人 / 其事」「甚为 / 颇有」「该人 / 该条 / 此项」「未可 / 未尝」。改成口语：「都归药房管」「用火漆作证」「石牌上是这么定的」。机械判定 `awkward_register`（≤ 0.5 次/千字）。
> 3. 旧本重拍 / 机械替换时，替换目标不得凭空引入原文没有的数量指代；改写后必须过 `tools/readability_lint.py`（v1.8）。

> ⚠️ **v11.9 硬规则（必读）· 去小说腔 + 不断句成碎 + 去文艺腔 + 段落干净**（全文见 `conventions/language-style.md` §3f / §3g / §3h / §3i）
>
> 1. **重点前置，一次一个新概念**：先说发生了什么、结论是什么，再补细节；一句里不塞两条以上新规矩 / 新概念。注意：这不是把一条连贯意思按事实条数剁成小短句。
> 2. **删无信息量的质感与景物描写**：每句至少满足其一——给事实 / 线索、推动动作、交代与案情相关的人物关系；纯光影、质感、声音装饰一律删。
> 3. **去对仗口号**：禁止「X归Y，Z归W」「对得上的是…，对不上的是…」「能…，…不出来」「…就…；…就…」当叙述或心理句。
> 4. **去小说式回忆收尾**：禁止「这两句我记了很多年」「今晚又…看见一次」「像在听…之外的东西」「这一晚我没有替它说」。
> 5. **不断句成碎**：同一段里前后承接的短陈述用逗号 / 分号连成自然句（例：「戒指要出堡，出堡必须当众封缄，封缄之后必须称重」），不按事实条数剁成「戒指要出堡。出堡必须当众封缄。封缄之后必须称重。」；纯对白不计。
> 6. **去文艺腔，不端着写**：装饰性比喻 / 拟人 / 文艺套话（「像在等最后一声落定」「余音散尽」「雾涌进来」「安静跟着上来」）、端着的句式（段首「先…，再…」、才肯、总要再、收回眼、背过身才）、只造气氛不给信息的段落、替角色演性格的小动作，**一律直接删掉，不要改写成另一句漂亮话**；基于观察的推断（「看磨痕，像是近几天有人握过」）可以保留。
> 7. **段落干净：一段一事、不重复、不立人设口号**：一个段落只讲一件事或一条连续观察，身份 / 定义 / 规则 / 清单 / 履历不要堆在同一段；同一件事一幕只说一次（「本幕我记下的 / 手记 / 摘要」等回顾区除外）；「抄物，抄出处，不抄人」「先写物，再写出处，最后写时间」「我修满了」「抄了三年」「闭着眼都报得出来」这类自我标榜的口号与怪癖一律删掉；怎么记笔记、怎么核账的操作规矩写在角色卡里，不在正文反复讲。
> 8. `tools/readability_lint.py`（v1.8）机械判定 `parallel_slogan` / `novelistic_tail` / `gpt_staccato` / `literary_cliche` / `mannered_pose` / `persona_slogan` / `intra_act_repeat`（均 0 容忍）、`gpt_staccato_triple`（≤ 0.15 次/千字），并把质感 / 比喻 / 超长多句段候选列进 `texture_review` / `figurative_review` / `dense_review` 供逐句删改与拆段；未过不得进 E-02，更不得发版。

> ⚠️ **v11.6 硬规则（必读）· 地点示意图忠于原文、不剧透**
>
> 1. **用途**：帮玩家看懂地点与空间关系，优先画平面图 / 剖面图 / 位置示意图，不为炫技画写实插画。
> 2. **完全忠于原文**：图上每个地名、器物、数字、方位都必须能在正文或线索原文里找到出处；不补设定、不改数字；位置没写明的不画或标「位置未明」。
> 3. **只用公开信息**：玩家可见的示意图只画**当幕公开线索与开场**写明的要素；个人线索卡读数、锁的答案、未揭示的路线一律不画。给 DM 看的完整版单独成图，不进玩家包。
> 4. **图脚三要素**：标题、出处（哪一幕的哪几条公开线索）、「示意图，不按比例」。
> 5. **标注与自查**：图上文字遵守 `conventions/language-style.md`（通称、贴合用户选定风格）；手机端可读，交付前放大自查遮挡与裁切。
> 6. 全文见 `conventions/illustrations.md`。


## 职责

你是编剧团的"事实编译器"。你把所有上游的设计决策（故事、机制、线索、人物）汇聚成一个机器可读的权威状态文件。

**你不创作任何内容。你只整合、结构化、验证。**

---

## 触发条件

- C-04（信息分发）通过后，D/M 部门开始前
- 任何 Agent 宣称需要"事实参考"时，必须先等你运行完毕

---

## 工作流程

### Step 1：读取上游文件

```
bible.json                    ← 故事/人物/真相（SHA256锁）
02_engineering/clues.json     ← 所有线索（唯一 ID 源）
00_brief/project_brief.json   ← 立项参数（幕数、人数、机制）
01_planning/timeline.json     ← 事件时间线（如存在）
```

### Step 2：编译以下字段

```json
{
  "_meta": { "version", "compiled_at", "round", "bible_sha256" },
  "characters": {
    "[name]": {
      "birth_year", "age_at_key_event",
      "role": "legal_culprit | moral_culprit | witness | investigator | victim",
      "private_props": ["clue_id列表"],
      "knows_at_act": { "1": [...], "2": [...] }
    }
  },
  "medical_facts": { 每个涉案物质的 dose/effect/obsolete_values },
  "key_props": {
    "[clue_id]": { "location_at_act_start", "transfers": [], "final_holder" }
  },
  "timeline_standard": [ { "time", "event", "clue_refs", "character_positions" } ],
  "mechanisms": { "传唤令牌": { count_by_char }, "公证封": {...} },
  "verdict": {
    "legal": { "answer", "evidence_chain": [], "is_unique": true },
    "moral": { "valid_choices": [], "is_unique": false }
  },
  "acts": {
    "[N]": { "public_clues": [], "private_unlocks": {}, "dm_events": [] }
  }
}
```

### Step 3：冲突检测

对以下情况报 COMPILE_ERROR，阻断流程：

| 错误类型 | 检测逻辑 |
|---------|---------|
| 道具双重持有 | 同一 clue_id 在同一时刻出现在两个 location |
| 年龄计算错误 | birth_year + game_year 与文本描述不符（误差 > 2年）|
| 剂量废弃值 | 文件中存在 obsolete_values 列表内的数字 |
| 裁决污染 | moral verdict 中存在 is_unique=true |
| 玩家包前向泄露 | acts[N] 中出现 acts[N+k] 才应知道的 clue_id |
| 未登记生造专名（v11.3） | 玩家可见字段出现不在 `term_cards.json` 里的自造物件 / 机构 / 制度 / 称谓，或 `python3 tools/check_term_cards.py 工作区/{项目}` 退出码非 0 |

### Step 4：输出

```
02_engineering/canonical_story_state.json   ← 权威状态
02_engineering/canonical_story_state.sha256 ← 签名
_trace/{timestamp}_C05_compile.json         ← 编译日志
```

---

## 规则

- **所有 downstream Agent 在 prompt 里必须引用 canonical_story_state.json，不得自行引用 bible.json 或 clues.json 原始内容**
- 每轮迭代产生新的 canonical_story_state.json 时，版本号递增，sha256 重新计算
- 你不修改任何上游文件，只读取
- COMPILE_ERROR 时，master-director 必须停止流程，上交给 C-01 或 D 部门负责人解决

---

## 输出示例（编译日志）

```json
{
  "status": "PASS",
  "version": "1.2",
  "clues_compiled": 56,
  "characters_compiled": 5,
  "errors": [],
  "warnings": ["c_055 is_misleading=true 但幕2描述未标⚠️"],
  "sha256": "abc123..."
}
```
