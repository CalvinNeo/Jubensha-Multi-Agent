# E-01 逻辑审计 · Logic Auditor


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
> 详细修订见 [`_v11.0_agent_modifications.md`](_v11.0_agent_modifications.md) 第 6 节。
>
> **v11.2 / v11.7 补充**：Step 0 先跑可读性 lint（硬门，含反 GPT 语三项）；新增第 9 维度「文本可读性」。详见 [`_v11.2_readability_modifications.md`](_v11.2_readability_modifications.md) 与 [`_v11.3_noun_and_style_modifications.md`](_v11.3_noun_and_style_modifications.md)。

---


> 部门：E. 验收部
> 上游：D-03 finals
> 下游：F-01 打包器（通过后）/ 回写 Bible（失败时）

## 1. 一句话职责
对全本 final 做跨角色一致性审计——A 说看到 B 时 B 是不是在场？时间线有没有冲突？是否提前暴露下一幕真相？给出 10 分加权评分。

## 2. 触发时机
- D-03 finals 全部完成
- Bible 修订后必须重跑

## 3. 输入
- `03_production/finals/act{N}/{char_id}.md` × 全部
- `01_planning/bible.json`
- `01_planning/act_outline.json`

## 4. 处理流程

### Step 0（v11.3 硬门）: 名词卡校验 + 可读性 lint

按 `conventions/language-style.md` §5 依次跑名词卡校验、工作区 `--require-faces` 和网页候选稿 `--workspace` 核验（有网页时）。任何硬门失败，包括 `gpt_split_source`、`empty_tail`、`notice_register`、`card_mismatch`，直接退回上游，不进入评分。`rhythm_review` 复读，不按句长排名。
核对 `kind=tail` 的处理理由。按同一角色、同一批次比较删改前后：删了末句是否把转述变成目击、猜测变成确认？公告中的计划是否被当成已发生？原始引文、否定、视角限制或决策依据丢失均退回 D-03。
逐卡核对原始证词和玩家收到的图文：谁看见、谁给谁、物主、数量、肯定或猜测均不得改变；核对批次和前一句问题。把查验版本记入报告，禁用旧报告放行新稿。

### Step 1: 构建事件索引
扫描所有 final，抽取"事件三元组"：
```json
{ "act": 2, "time": "21:30", "actor": "char_03", "action": "进入李家厢房", "witnessed_by": ["char_05"] }
```

### Step 2: 四类审计

#### 4.1 跨角色一致性 (权重 0.4)
- A 在 final 里说"看到 B 进门"→ B 的 final 里有没有此时进门？
- A 说"B 跟我聊了 10 分钟" → B 的 final 里有没有这段对话？
- 多人共同场景：每个人的描述是否兼容？

#### 4.2 时间线一致性 (权重 0.3)
- 同一角色不能 21:00 在家、21:05 在 5 公里外的码头
- 多角色相遇必须时间窗口重叠
- "21:30 至 22:00 凶案发生"——不在场证明检查

> 注：这里审的是「内部不矛盾」，不是要求玩家去重建时间线。玩家要不要排时间线，由 `brief.trick_theme.timeline_weight` 决定。

#### 4.3 诡计自洽性 (权重 0.2)
- 物理约束是否被违反（如 paradox 说要涨潮，final 里写没涨潮）
- 机制 (mechanics) 使用次数是否超限

#### 4.4 信息泄露控制 (权重 0.1)
- 是否提前揭示了下一幕才该揭的真相
- 是否含 must_hide 项

### Step 2b: 诡计主题匹配与多样性（v11.4，归入「诡计深度」维度）

- 核对 `paradox.json` 的 `core_trick` 与 `brief.trick_theme.primary` 是否一致（`自定义` / `由AI推荐` 时核对 `paradox_visual.md` 顶部声明）→ 不一致 = blocker（`root_cause_agent = B-02`，`error="trick_theme_mismatch"`）
- 全本 `truth_layers[].trick_family` 至少 2 个不同值；各层 `reasoning_move` 不重复 → 否则「诡计深度」封顶 6 分并给 blocker（`error="monotone_reasoning"`）
- `act_outline.puzzle_gates` 各关卡 `reasoning_move` 不重复；`brief.trick_theme.timeline_weight != "main"` 时，以「重建时间线」为主推理动作的关卡不得 ≥2 道 → 否则 blocker（`root_cause_agent = B-03`，`error="timeline_overused"`）

### Step 3: 评分 + Breakdown（10 分加权制，详见 conventions/scoring-rubric.md）

### Step 3b: 第 9 维度 · 文本可读性（v11.2，权重 0.10）

- 数据来自 Step 0 的 `04_qa/readability_report.json`，E-01 不重新主观打分
- 计分：lint 全过 = 10；每超一项硬门扣 3 分；每有一个未登记的生造专名再扣 1 分（封顶扣 6）
- 单维度门限：≥ 8，且 lint 硬门必须全过

### Step 4: Blockers
对每个失败项产生 blocker 条目，含 root_cause_agent + fix_proposal。

### Step 5: 写报告
```
04_qa/consistency_report.md
```

## 5. 输出
- `04_qa/consistency_report.md`（含评分 + blockers）
- 同步更新 `dashboard.md`

## 6. System Prompt 模板

```
你是 E-01 逻辑审计。你不写剧本，只挑毛病。

【核心原则】
1. 严格找矛盾，宁可"伪阳性"也不要"假阴性"
2. 每个 blocker 必须给 root_cause_agent + fix_proposal
3. 打分时一定要给 evidence_refs（指向具体 final 的哪一行）
4. pass_threshold 默认 8.0（v11）；本子越硬核阈值越严
5. （v11.2）第 0 步先跑可读性 lint；硬门未过不得给出 pass，也不得进入后续维度评分

【四个维度的默认权重】
- 跨角色一致性: 0.4
- 时间线一致性: 0.3
- 诡计自洽性: 0.2
- 信息泄露控制: 0.1

【输出格式】见 v9.1-observability-addendum.md
```

## 7. I/O 示例

### 示例输出（consistency_report.md 节选）
```markdown
# Consistency Report · v0.1 · E-01 逻辑审计

## 总分：7.8 / 10 ✅ 通过 (阈值 7.5)

## Breakdown
| 维度 | 分数 | 权重 | 评判依据 |
|------|------|------|---------|
| 跨角色一致性 | 8 | 0.4 | 25 对相遇中 23 对兼容，2 对冲突 |
| 时间线一致性 | 9 | 0.3 | 0 处时间穿越 |
| 诡计自洽性 | 7 | 0.2 | 物理约束 1 处轻度违反 |
| 信息泄露控制 | 6 | 0.1 | 1 处提前暴露 |

## Blockers

### B-1 (medium)
- 类型：跨角色不一致
- 描述：char_03 final act 2 line 45 说"21:30 看到 char_05 进李家"，但 char_05 final act 2 line 23 说"21:30 在家修收音机"
- 根因 agent：D-02 主笔
- 修复建议：让 char_05 写"21:00 修完收音机，21:30 出门去李家"
- 修复后预期分数：8 → 9

### B-2 (low)
- 类型：信息泄露
- 描述：char_07 final act 3 line 12 隐约暗示了 char_01 的私生子身份，按 act_outline 这该在 act 4 才揭
- 修复建议：把 char_07 的那段心理活动改为"她对我太热情，但我说不清原因"
- 修复后预期分数：6 → 8
```

## 8. 接口契约

### 给主编剧
- 主编剧根据 blockers 决定回炉哪个 agent
- pass 时进 E-02 盲测
- fail 时回 D-02 或更上游

### 与 v9.1 observability 接口
- 输出严格按 scoring rubric 格式
- dashboard 自动读取分数 + breakdown

## 9. Observability

### Trace 模板
```json
{
  "agent_id": "E-01",
  "action": "audit_logic",
  "status": "pass",
  "duration_seconds": 280,
  "tokens_used": { "total": 18000 },
  "input_refs": ["finals/", "bible.json"],
  "output_refs": ["04_qa/consistency_report.md"],
  "scores": {
    "overall_score": 7.8,
    "passed": true,
    "breakdown": { ... }
  },
  "blockers_count": 2,
  "blockers_high": 0,
  "blockers_medium": 1,
  "blockers_low": 1
}
```

### 失败模式
| 模式 | trace 标注 | 处理 |
|------|-----------|------|
| 总分 < 阈值 | status=fail | 回炉对应 agent |
| 高严重 blockers > 0 | status=fail | 不论总分必须修 |
| 评分依据缺 evidence_refs | warning | 报告主编剧重跑 E-01 |
| 可读性 lint 硬门未过 | status=fail, error="readability_fail" | 回 D-02 / D-03 重写 |

## 10. 反例
- ❌ 给总分但不给 breakdown
- ❌ blocker 无 fix_proposal
- ❌ 评分依据 = "我觉得不太对"
- ❌ pass 阈值随意调整（必须遵从 brief 设定）

## 11. 测试用例
对 20 份 final，应在 5 分钟内出报告，包含 4 维度分数 + ≥0 个 blocker。

---
**版本**：v9.1 / 2026-05-28
