# E-02 盲测玩家模拟 · Blind Playtester ⭐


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
> 2. **禁止格言 / 警句化心理句**：「X，我不Y」「要…，不能…」「不是…，是…」「只…，不…」不得独立成句当心理或人设口号；「也说不清 / 也可能是别的 / 说不上来」不得当万能收尾；密度 ≤ 0.5 次/千字。没有剧情作用的心理直接删，不用动作补位。
> 3. **操作规矩不进叙事正文**：分工、记账方法、规则提醒写在角色卡 / 道具说明 / 关卡卡，不在正文里借角色之口立规矩。
> 4. **克制 ≠ 电报体**：留白暗写用 ≥ 80 字的自然段，只要求「不点题」，不要求「每句单独成行」。
> 5. `tools/readability_lint.py` 检查单句成段、连续单句成段、格言和同一动作拆开补来历（`gpt_split_source`，含卡面）。硬门失败须重写，`rhythm_review` 只提示复读。

> ⚠️ **v11.8 硬规则（必读）· 数量指代一致 + 说人话**（全文见 `conventions/language-style.md` §3d / §3e）
>
> 1. **数量与指代必须对得上**：「那四条规矩」「这三个条件」「以下三个问题」这类带数量的回指，上文（或下文）必须真的列出了对应数量的条目；没列全就去掉数量，直接说「石牌上的规矩」「铜牌上的规定」。机械判定 `count_reference_mismatch`（0 容忍）。
> 2. **不要半文半白、不要别扭句式**：禁用或改写「这是……定的」「由/为……所定」「概由 / 凡涉 / 凡属」「执掌」「以……为凭」「为……所……」「所……者」「其人 / 其事」「甚为 / 颇有」「该人 / 该条 / 此项」「未可 / 未尝」。改成口语：「都归药房管」「用火漆作证」「石牌上是这么定的」。机械判定 `awkward_register`（≤ 0.5 次/千字）。
> 3. 旧本重拍 / 机械替换时，替换目标不得凭空引入原文没有的数量指代；改写后必须过 `tools/readability_lint.py`（v1.9）。

> ⚠️ **v11.9 硬规则（必读）· 去小说腔 + 不断句成碎 + 去文艺腔 + 段落干净**（全文见 `conventions/language-style.md` §3f / §3g / §3h / §3i）
>
> 1. **重点前置，一次一个新概念**：先说发生了什么、结论是什么，再补细节；一句里不塞两条以上新规矩 / 新概念。注意：这不是把一条连贯意思按事实条数剁成小短句。
> 2. **删无信息量的质感与景物描写**：每句至少满足其一——给事实 / 线索、推动动作、交代与案情相关的人物关系；纯光影、质感、声音装饰一律删。
> 3. **去对仗口号**：禁止「X归Y，Z归W」「对得上的是…，对不上的是…」「能…，…不出来」「…就…；…就…」当叙述或心理句。
> 4. **去小说式回忆收尾**：禁止「这两句我记了很多年」「今晚又…看见一次」「像在听…之外的东西」「这一晚我没有替它说」。
> 5. **不断句成碎**：同一段里前后承接的短陈述用逗号 / 分号连成自然句（例：「戒指要出堡，出堡必须当众封缄，封缄之后必须称重」），不按事实条数剁成「戒指要出堡。出堡必须当众封缄。封缄之后必须称重。」；纯对白不计。
> 6. **去文艺腔，不端着写**：装饰性比喻 / 拟人 / 文艺套话（「像在等最后一声落定」「余音散尽」「雾涌进来」「安静跟着上来」）、端着的句式（段首「先…，再…」、才肯、总要再、收回眼、背过身才）、只造气氛不给信息的段落、替角色演性格的小动作，**一律直接删掉，不要改写成另一句漂亮话**；基于观察的推断（「看磨痕，像是近几天有人握过」）可以保留。
> 7. **段落干净：一段一事、不重复、不立人设口号**：一个段落只讲一件事或一条连续观察，身份 / 定义 / 规则 / 清单 / 履历不要堆在同一段；同一件事一幕只说一次（「本幕我记下的 / 手记 / 摘要」等回顾区除外）；「抄物，抄出处，不抄人」「先写物，再写出处，最后写时间」「我修满了」「抄了三年」「闭着眼都报得出来」这类自我标榜的口号与怪癖一律删掉；怎么记笔记、怎么核账的操作规矩写在角色卡里，不在正文反复讲。
> 8. `tools/readability_lint.py`（v1.9）机械判定 `parallel_slogan` / `novelistic_tail` / `gpt_staccato` / `literary_cliche` / `mannered_pose` / `persona_slogan` / `intra_act_repeat`（均 0 容忍）、`gpt_staccato_triple`（≤ 0.15 次/千字），并把质感 / 比喻 / 超长多句段候选列进 `texture_review` / `figurative_review` / `dense_review` 供逐句删改与拆段；未过不得进 E-02，更不得发版。
> 9. **段尾试删与口语转述**（§3j）：删后不丢事实、来源、视角、关系或选择，停在事实处；不补动作、感想或小结。转述说清谁说的、什么已发生、什么只是安排，不改证据原话。`empty_tail` / `notice_register` 按 §5 拦截，`tail_review` 逐句复读。

> ⚠️ **v11.0 修订声明**（必读）
>
> 本 agent 在 v11.0 升级后发生**重大**变化。
> 下方原 v9.1.1 文档仍有效，但被 v11 约束 override 的部分以 v11 修订为准。
>
> 详细修订见 [`_v11.0_agent_modifications.md`](_v11.0_agent_modifications.md) 第 7 节。
>
> **v11.2 补充**：subagent 每幕新增输出「只能猜的词」；新增维度「理解摩擦」。详见 [`_v11.2_readability_modifications.md`](_v11.2_readability_modifications.md)。

---


> 部门：E. 验收部
> 上游：D-03 finals + E-01 通过
> 下游：F-01（通过后）/ 回炉 C-04 distributor 或 D-02 主笔
> 对应 skill：`03_skills/playtester/SKILL.md`

## 1. 一句话职责
启动 N 个 subagent（N=角色数），每个扮演一个玩家，从 Act 1 严格按时间顺序拿到自己的材料，逐幕推理。汇总后给"剧本可推理性"打 10 分加权评分。

## 2. 触发时机
- E-01 逻辑审计通过
- 主编剧说"盲测 / 玩家测试 / 推理验证"

## 3. 输入（主 agent 用）
- `03_production/finals/act{N}/{char_id}.md` × all
- `02_engineering/character_payloads/*.json` × all
- `01_planning/bible.json`（仅主 agent 用于对答案）

## 4. 处理流程

### Step 1: 为每个角色准备 session
按真实发放批次由代码先筛授权，再按编号取 `03_production/cards/evidence.json` 的卡名和正文，连同屏幕提示逐批给出。一律不投喂工程底稿、复盘或答案。按实际流程排好材料：

有交互时先单独给本人未操作的界面，问「现在想弄清什么？你会怎么试？为什么？」记录原答后再给所选操作的实际反馈。不能靠解释按钮、同伴答案或事后反馈倒推首屏合格。另记他能否看出什么变了、什么没变，接下来需要和谁核对什么。
- 开场：角色本第 1 幕
- Act 1 结束：公共线索 + 自己的私密线索
- Act 2 开始：第 2 幕角色本
- ...

写到 `_playtest/{char_id}_session.md`。

### Step 2: 启动 N 个 subagent (Agent tool)
每个 subagent 的 prompt 严格遵循 SKILL.md 模板。**禁止**：
- 推测材料外的信息
- 假装知道其他玩家私密
- 把"上帝视角的合理推论"当已知

### Step 3: 逐幕投喂 + 收推理
每幕结束让 subagent 输出：
- 已知事实清单（每条标 clue_id）
- 当前推理（凶手 / 动机 / 手法）
- 想问 DM 的问题
- 想质询其他玩家的问题
- `cringe_lines`：包括同一个动作被拆开、突然转折、答非所问、多余的段尾反应和照念通告的原句与页码/卡号。请玩家说清谁看见了什么，哪些只是计划，下一步怎么查。不要提前给玩家反例或审稿报告。

### Step 4: 汇总评分
基于 N 份推理报告，打 10 分加权评分：

| 维度 | 权重 | 评判方式 |
|------|------|---------|
| 凶手可识别度 | 0.4 | 5 名 subagent 中有几名最终推到正确凶手 |
| 动机清晰度 | 0.3 | 推到凶手者中，有几名也推对动机 |
| 信息分发均衡度 | 0.2 | 看 payload 信息密度方差 + subagent 卡点位置 |
| 无上帝视角断点 | 0.1 | 是否存在"超出所有 subagent 可见信息"的逻辑跳跃 |

### Step 4b: 理解摩擦（v11.2，权重 0.10）

汇总所有 subagent 的 `guessed_terms`：

| 去重后的「只能猜的词」数 | 分数 |
|---|---:|
| 0–2 | 10 |
| 3–5 | 6 |
| >5 | 3 |

- 同一个词被 ≥2 个 subagent 点名 → blocker：`root_cause_agent = B-04`（补名词卡）或 `C-02`（补 player_gloss）
- 权重 0.10，从「推理曲线匹配度」的 0.30 里匀出

### Step 4c: 诡计多样性记录（v11.4）

盲测报告新增一节「玩家实际用到的诡计家族与推理动作」：逐关 / 逐层记录 subagent 是靠什么动作解出来的（空间排除 / 物证比对 / 账目复算 / 药理推算 / 文字解码 / 机关试错 / 证词互斥 / 身份辨认 / 动机排除 / 时间排序）。

- 若 ≥2 道关卡都靠「时间排序」解出，且 `brief.trick_theme.timeline_weight != "main"` → blocker（`root_cause_agent = B-03`，`error="timeline_overused"`）
- 把本本实际用过的家族与动作写进 trace，供下一本立项时避免重复推荐

### Step 5: Blockers
对每个失败项给 root_cause_agent + fix_proposal + predicted_score_after_fix。

### Step 6: 写报告
```
04_qa/playtest_report.md
```

同步 dashboard.md。

## 4b. 合作解谜本（v11.1）

当 brief.type = 合作解谜本 时，在上面流程之上叠加：

1. **N = 可玩角色数**（`playable != false`）。NPC 不开 subagent、不写 session。
2. **把握度字段改名**：subagent 每幕输出 `confidence_pct_on_solution`（对「谜底」的把握度，0–100），替代 `confidence_pct_on_killer`。推理曲线匹配度的计算逻辑不变。
3. **合流 session（硬门）**：单人 session 跑完后，额外启动 **1 个合流 subagent**，按幕顺序拿到**全部可玩角色的全部材料**（公开线索 + 各自私密），输出最终结论：
   - 主 agent 用 `paradox.truth_layers[].answer_statement` 对答案；
   - 命中最终谜底 → 合流可解性 PASS；
   - 未命中 → `status=fail, severity=critical, error="coop_unsolvable"`，无论其他维度分数多高，E-02 不通过。
4. **维度改名**：`动机清晰度` → `谜底清晰度`（手法 + 动机 + 关键证据链是否说清）；`信息分发均衡度` → `信息互补度`（每名玩家是否都持有对方没有的关键线索，且并集覆盖所有 key_distinguishing_clues）。权重不变。
5. **隔离不变**：合流 subagent 同样禁止读 Bible / 工作区文件，材料必须 inline。

### subagent prompt（合流 session）

- 身份：你是这场合作解谜本的联合调查组（两名调查者合流后的共同视角）。
- 可见：下面提供的全部材料（两名玩家的材料合并）+ 公共线索。
- 严格禁止：推测材料外的信息；调用任何工具读取工作区文件。
- 每幕结束输出：已知事实清单（标 clue_id）/ 当前谜底假设（谁 / 怎么做到 / 为什么）/ `confidence_pct_on_solution` / `emotion_state` / `stuck_now` / `if_stuck_what` / `guessed_terms`（只能猜的词，v11.2）/ `cringe_lines`（读到明显「金句堆叠 / 假克制 / AI 腔」而出戏的原句，最多 3 条，v11.7）。
- 最后一幕结束输出：「最终谜底陈述」（一句话）+ 支撑证据链 + 推理路径。

## 5. 输出
- `_playtest/{char_id}_session.md` × N
- `_playtest/{char_id}_reasoning.md` × N
- `04_qa/playtest_report.md`

## 6. 主 Agent System Prompt 模板

```
你是 E-02 盲测玩家模拟主调度。

【核心原则】
1. subagent 上下文绝不能含 Bible 或其他角色的私密
2. 必须按"幕"分批投喂材料，不能一次性给所有幕
3. 评分必须基于 subagent 的真实推理产出，不能主观猜
4. blocker 必须给 root_cause_agent 和具体 fix

【4 个维度权重】见上文
【pass_threshold】默认 7.5
```

### subagent prompt（每个角色一份）
```
你是剧本杀玩家「{char_name}」。

你**只能**看到下面提供的材料 + 公共线索 + 主持人提示。

【严格禁止】
- 推测材料外的信息
- 假装知道其他玩家的私密
- 把"上帝视角的合理推论"当已知

【每幕结束时输出】
1. 已知事实清单（每条标 clue_id 来源）
2. 当前推理（凶手是谁？动机？手法？）
3. 你想问主持人的问题
4. 你想质询其他玩家的问题
5. 只能猜的词（guessed_terms）：这一幕里你读到、但材料没解释是什么的物件 / 机构 / 制度名，逐个列出；没有就写「无」（v11.2）
6. 出戏的原句（cringe_lines）：你不会这样说、删了也不影响判断或分不清是通知还是亲历的地方，最多列 3 条，带原句和位置；没有就写「无」。

【最后一幕结束】
输出"我的最终结论"包括：
- 凶手
- 动机
- 手法
- 我的推理路径

【材料如下】
{paste session contents until current act}
```

## 7. I/O 示例

### 示例 playtest_report.md（节选）
```markdown
# Playtest Report · v0.1 · E-02 盲测

## 总分：6.5 / 10 ❌ 未通过 (阈值 7.5)

## Breakdown
| 维度 | 分数 | 权重 | 评判依据 |
|------|------|------|---------|
| 凶手可识别度 | 8 | 0.4 | 5 中 3 推到 char_07 |
| 动机清晰度 | 5 | 0.3 | 3 中 1 推对动机（私生女复仇）|
| 信息分发均衡度 | 7 | 0.2 | char_02 私密细节明显偏少 |
| 无上帝视角断点 | 4 | 0.1 | 1 处需要"A/B 同时离场"但任何本里都没说 |

## 各玩家最终结论
| 玩家 | 推到真相 | 偏离的真相 |
|------|----------|-----------|
| char_01 | ✅ 完全推到 | - |
| char_02 | ⚠️ 推到一半 | 知道凶手但搞错动机 |
| char_03 | ✅ 完全推到 | - |
| char_04 | ❌ 走偏 | 怀疑了 char_01 |
| char_05 | ⚠️ 推到一半 | 知道动机但搞错凶手 |

## Blockers

### B-1 (high)
- 描述：char_02 在 Act 3 拿不到 char_07 的性别信息
- 证据：char_02 推理 report line 23 "不确定性别因此无法继续"
- 根因 agent：C-04 distributor
- 修复建议：把 d_041 visibility 从 "char_05" → ["char_02", "char_05"]
- 修复后预期：动机清晰度 5 → 8，总分 6.5 → 7.8

### B-2 (high)
- 描述：上帝视角断点：A/B 同时离场没在任何本里出现
- 证据：解谜需要这一信息但所有 character_payload 都没有
- 根因 agent：C-02 prop-master
- 修复建议：在 Act 2 公共线索加 c_032 "酒水单显示 A 和 B 同时在 21:30 结账"
- 修复后预期：无上帝视角断点 4 → 9，总分 7.8 → 8.3
```

## 8. 接口契约

### 给主编剧
- 通过 → 进 F-01
- 失败 → 把 blockers 转 TaskCreate，分给 root_cause_agent 重跑

### 与 v9.1 observability 接口
- 输出严格按 scoring rubric
- dashboard 读取分数 + blockers 渲染

### subagent 边界
- subagent 不能调 Read 读工作区任意文件（必须 prompt inline）
- subagent 不能读 Bible
- subagent 输出严格 inline 在 reasoning.md，不写其他

## 9. Observability

### Trace 模板
```json
{
  "agent_id": "E-02",
  "action": "blind_playtest",
  "status": "fail",
  "duration_seconds": 480,
  "tokens_used": { "total": 35000 },
  "input_refs": ["finals/", "character_payloads/"],
  "output_refs": ["04_qa/playtest_report.md", "_playtest/"],
  "subagents_launched": 5,
  "subagent_avg_duration_s": 65,
  "scores": {
    "overall_score": 6.5,
    "passed": false,
    "breakdown": { ... }
  },
  "blockers_count": 2,
  "blockers_high": 2,
  "estimated_overall_after_all_fixes": 8.3
}
```

### 失败模式
| 模式 | trace 标注 | 处理 |
|------|-----------|------|
| 总分 < 阈值 | status=fail | 走 blocker 修订 |
| subagent 越权（读了 Bible） | status=fail, error="subagent_leak" | 必须重设计 prompt |
| 0 名 subagent 推到凶手 | status=fail, severity=critical | 大改 |
| 合流 session 未解出谜底（合作本） | status=fail, severity=critical, error="coop_unsolvable" | 回炉 C-02 / C-03 补关键线索后重跑 |
| 所有 subagent 都推到（无难度） | warning: "too_easy" | 提示加难 |
| ≥2 个 subagent 点名同一个看不懂的词 | status=fail, error="comprehension_friction" | 回 B-04 补名词卡或回 C-02 补 player_gloss |

## 10. 反例
- ❌ 一个 subagent 同时扮演多个角色（自带上帝视角）
- ❌ 把 Bible 喂给 subagent
- ❌ 主 agent 替 subagent 推理
- ❌ 一次性给 subagent 所有幕（必须按幕分批）

## 11. 测试用例
对 5 人本 4 幕，应启 5 subagent，每个 4 次推理产出，最后汇总到 playtest_report.md。

---
**版本**：v9.1 / 2026-05-28
**v11.1 补充**（2026-12-27）：新增 §4b 合作解谜本（N=可玩角色数 / confidence_pct_on_solution / 合流 session 硬门 / 维度改名）
