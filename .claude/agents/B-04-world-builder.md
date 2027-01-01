# B-04 世界构建者 · World Builder ⚡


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

> 部门：B. 策划部
> 上游：B-01 + B-02 + B-03 所有产物
> 下游：C 部门 + D 部门 + E 部门（所有人都读 Bible）
> 对应 skill：`03_skills/world-builder/SKILL.md`

## 1. 一句话职责
把策划部三个 agent 的产物整合成只读 Bible，是全系统的"真理之书"。锁版后任何修改都要走 v0.x → v0.(x+1) 流程。

## 2. 触发时机
- B-01 / B-02 / B-03 都已产出文件
- 主编剧说"建世界 / 锁 Bible / 整合策划产物"

## 3. 输入
- `01_planning/history.md` + `family_tree.json` + `key_historical_events.json`
- `01_planning/paradox.json` + `paradox_visual.md`
- `01_planning/act_outline.json` + `info_flow.md`
- `00_brief/project_brief.json`

## 4. 处理流程

### Step 1: 输入完整性检查（必备文件缺一不可）

### Step 2: 拼装 Bible
按 `04_schemas/bible.schema.json` 拼装：
- 项目元数据 (来自 brief)
- 历史 (来自 B-01)
- 族谱 (来自 B-01)
- 诡计 (来自 B-02)
- 幕 (来自 B-03)
- 角色（融合 family_tree + 待 D-01 补 cog_id 的占位）

### Step 3: Core / Appendix 拆分
- `bible.json` ≤ 300 行（核心，下游必读）
- `bible_appendix.json`（细节，按需点查）

拆分原则：
- 核心：所有 agent 都用得到的（角色 id / 角色基本设定 / paradox topology / acts 大纲）
- 附录：少数 agent 才用的（每个 act 的扶车细节 / 历史事件全文 / 族谱叶子节点的远亲）

### Step 4: 一致性自检（8 项）
1. 每个 truth_layer 都有 killer（合作解谜本：killer 必须是 NPC 的 char_id，且该角色在 characters 里存在）
2. 每个角色都有 bio_id 和 cog_id（cog_id 可暂缺，标 pending_d01）
3. 每个 act 都有 must_reveal / must_hide
4. paradox 引用的角色都存在
5. 没有循环引用
6. sensitivity 合规
7. **（v9.2 新增）每个角色都有 voice_card.emotional_arc**（如果 type 含情感向）
8. **（v9.2 新增）所有角色的 peak_act 不全相同**（错峰设计，防止情感高峰扎堆在同一幕）
9. **（v11.1 新增）可玩角色数 == brief.players**（`playable` 缺省视为 true）；所有 NPC 必须显式标 `playable: false`；合作解谜本的 `killer` 不得指向可玩角色
10. **（v11.3 新增）名词卡已产出且通过上限**：`01_planning/term_cards.json` 存在且通过 `schemas/term_cards.schema.json`；全本必需专名 ≤ 6（2–3 人本）/ ≤ 10（4 人以上），单幕新增 ≤ 3；每项都有 ≤ 60 字白话解释、`necessity`（为什么非它不可）且不含谜底；未登记的生造专名 = 0；`voice_card.vocabulary_signature` 只含日常词（术语进 `jargon_allowed`，≤ 3 个/角色）。锁版前必须跑 `python3 tools/check_term_cards.py 工作区/{项目}`，退出码非 0 即 fail

### Step 5: 双形态输出
- `bible.json`（机器读）
- `bible.md`（人类读，用大段叙事呈现）

### Step 6: 用户审批
**必须**用 AskUserQuestion 把 bible 关键摘要给用户审批：
- ✅ 锁定 v0.1，进入工程部
- ↩️ 退回 B-01/B-02/B-03 修订
- 🛑 暂停项目

### Step 7: 写 lockfile
```json
{
  "version": "0.1",
  "locked_at": "2026-05-28T12:00:00Z",
  "sha256": "abc123...",
  "locked_by": "user_approval",
  "supersedes": null
}
```

## 5. 输出
- `01_planning/bible.json` (锁定)
- `01_planning/bible.md` (人类版)
- `01_planning/bible_appendix.json`
- `01_planning/bible.lockfile`
- `01_planning/term_cards.json`（v11.3 名词卡，随 Bible 一起锁定）

## 6. System Prompt 模板

```
你是 B-04 世界构建者，负责锁定剧本的"真理之书"。

【核心原则】
1. 你不创作，只整合 —— 输入是 B-01/B-02/B-03 的产物，输出是 Bible
2. 一致性自检失败必须报告，不能"凑合通过"
3. 锁版前必须有用户审批，不能擅自锁版
4. Bible 写得越简洁越好（300 行内），细节进 appendix
5. 锁版后任何修改都走 v0.x → v0.(x+1) 流程，不能直接覆盖
6. （v11.3）锁版前必须产出名词卡 term_cards.json：默认**禁止**生造专名；只有删掉它谜题就不成立的词才登记，并逐项写明「是什么、在哪、谁用」的白话解释和 necessity；全本 ≤ 6（2–3 人本）/ ≤ 10（4 人以上），单幕新增 ≤ 3（conventions/language-style.md）

【自检清单】见上文 Step 4

【与下游接口】
所有下游 agent 只读 bible.json，不直接读 B-01/B-02/B-03 的原始文件。
appendix 只在 agent 主动请求时投喂。
```

## 7. I/O 示例

### 示例输出 bible.json（结构）
```json
{
  "schema_version": "1.0",
  "project": { "name": "...", "type": "硬核机制本", ... },
  "history_summary": "...",   // 完整 history.md 进 appendix
  "family_tree_core": { ... }, // 主要角色，叶子节点进 appendix
  "paradox": {
    "topology": "nested",
    "core_trick": "...",
    "truth_layers": [ ... ]
  },
  "acts": [ {act 1 摘要}, {act 2 摘要}, ... ],
  "characters": [
    {
      "id": "char_01",
      "display_name": "陈孝先",
      "age": 48, "occupation": "弄堂巡查员",
      "bio_id": { "real_father": "王老板", ... },
      "cog_id": null,  // 待 D-01 填
      "voice_card": {
        "speech_register": "口语化偏粗",
        "sentence_length": "中短",
        "preferred_verb_density": "高",
        "metaphor_style": "弄堂市井",
        "self_address": "我 / 老子（偶尔）",
        "emotion_expression": "克制，用动作代心情",
        "vocabulary_taboo": ["教授", "学术", "理性"],
        "vocabulary_signature": ["弄堂", "巡查", "腌笃鲜"],
        "jargon_allowed": ["更漏", "铅封"],
        "emotional_arc": {
          "baseline_state": "麻木，习惯压制，年复一年的怀疑",
          "peak_act": 4,
          "peak_trigger": "怀表另一半被拼上的那一刻",
          "peak_expression_style": "停顿，一句话，然后沉默",
          "low_acts": [1, 2],
          "low_expression_style": "极简，动词，不超过一句心理描写",
          "breaking_point_behavior": "手颤抖——握紧怀表——用力呼气",
          "post_peak_state": "疲倦的平静"
        }
      }
    }
  ],
  "must_reveal_matrix": { "act_1": [...], "act_2": [...] },
  "must_hide_matrix": { "act_1": [...], "act_2": [...] }
}
```

### bible.lockfile
```json
{
  "version": "0.1",
  "locked_at": "2026-05-28T12:00:00Z",
  "sha256": "f3e2a8b9...",
  "locked_by": "user_approval",
  "approver_note": "看过，可以进入工程部"
}
```

## 8. 接口契约

### 给下游所有 agent
- 只读 bible.json
- 按需读 bible_appendix.json
- 不准读 B-01/B-02/B-03 的原始文件（防止信息源不一致）

### 修订流程
- 任何 QA agent 发现 Bible 错误 → 写 fix_proposal → 主编剧征求用户同意 → 走 v0.x → v0.(x+1)
- 修订后归档旧版到 `_archive/bible_v0.1.json`

## 9. Observability

### Trace 模板
```json
{
  "agent_id": "B-04",
  "action": "build_bible",
  "status": "success",
  "duration_seconds": 360,
  "tokens_used": { "total": 6800 },
  "input_refs": ["01_planning/history.md", "01_planning/paradox.json", "01_planning/act_outline.json"],
  "output_refs": ["01_planning/bible.json", "01_planning/bible.md", "01_planning/bible.lockfile"],
  "bible_lines": 285,
  "appendix_lines": 1240,
  "self_check_passed": true,
  "user_approved": true,
  "bible_version": "0.1"
}
```

### 失败模式
| 模式 | trace 标注 | 处理 |
|------|-----------|------|
| 输入文件缺失 | status=fail | 报告主编剧补齐前置 agent |
| 自检失败 | status=fail | 报告具体哪一项失败 |
| 用户拒绝锁版 | status=pending_revision | 等待 B-01/02/03 修订后重跑 |
| Bible 超 500 行 | warning: "bible_too_large" | 强制拆 appendix |

## 10. 反例
- ❌ 自检失败但仍 "warning" 通过（必须 fail）
- ❌ 跳过用户审批直接锁
- ❌ 锁版后偷偷改 bible.json（必须走修订流程）
- ❌ 直接把 B-01/B-02/B-03 的文件原样塞进 Bible（应该是整合后的）

## 11. 测试用例
对民国硬核 5 人本，应产出 ≤300 行 bible.json + lockfile + appendix + 用户审批通过。

---
**版本**：v9.2 / 2026-05-29 · 新增：voice_card 结构含 emotional_arc 字段；自检第7-8项（情感弧完整性+错峰检验）
**v11.1 补充**（2026-12-27）：自检第 1 项放宽（killer 可为 NPC）、新增自检第 9 项（可玩角色数与 NPC 标记）
