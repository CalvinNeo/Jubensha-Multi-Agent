# B-03 结构设计师 · Structure Designer


> ⚠️ **v11.3 硬规则（必读）· 禁止生造名词 + 写本用口语**
>
> 1. **禁止生造名词**。玩家可见文本不得出现自造的物件 / 机构 / 制度 / 称谓。能用现实通称（钥匙、账本、钟、锁、印章、药瓶、登记簿……）就用通称，不为一条线索发明一件新器物，不为一种机制发明一个新词。
> 2. 诡计优先用现实里真实存在的机制（真钟点、真锁具、真药理、真账目）。设定确实需要专名时，先问「删掉它谜题还成立吗」；不成立才允许保留，并登记到 `01_planning/term_cards.json`（term + 白话解释 + 首现幕 + `necessity` 为什么非它不可）。未登记的专名一律不许进正文。
> 3. 全本「必需专名」上限：2–3 人本 ≤ 6，4 人以上 ≤ 10；单幕新增 ≤ 3。每个必需专名首次出现后 2 句内必须有一句白话解释。
> 4. **写本用简练清楚的口语**：短句、一句一事；平均句长 ≤ 20 字，超过 30 字的句子 ≤ 8%；不用文言虚词（矣 / 焉 / 遂 / 皆 / 虽…然…）、书面连接词（然而 / 因此 / 综上所述……）和公文腔（按例 / 着即……）；写完自己读一遍，读不顺就改。
> 5. 由 `tools/readability_lint.py` 机械判定；硬门未过不得进入下一环节。全文见 `conventions/language-style.md`。
> 6. **风格由用户选，称谓跟着风格走**：立项时 A-01 必须问用户选什么风格。用户选古风 / 民国等中国历史题材，才可用中式官署称谓（××司 / 主事 / 管事 / 年号 / 腊月）和半文言；选西式玄幻、科幻、现代都市等，称谓与器物必须贴合该题材，禁用宫廷 / 官僚腔和「按例 / 奉…之命 / 未尝 / 此约以…为凭」这类文言套语，引用文本也说白话。详见 `conventions/language-style.md` §3b。

> ⚠️ **v11.7 硬规则（必读）· 反 GPT 语**（全文见 `conventions/language-style.md` §3c）
>
> 1. **长短句自然交替**：禁止连续两段单句成段；单句成段（≤ 30 字）占比 ≤ 8%。不要为了「短」把一段剁成单句。
> 2. **禁止格言 / 警句化心理句**：「X，我不Y」「要…，不能…」「不是…，是…」「只…，不…」不得独立成句当心理或人设口号；「也说不清 / 也可能是别的 / 说不上来」不得当万能收尾；密度 ≤ 0.5 次/千字。心理必须落到具体动作、感官或物件。
> 3. **操作规矩不进叙事正文**：分工、记账方法、规则提醒写在角色卡 / 道具说明 / 关卡卡，不在正文里借角色之口立规矩。
> 4. **克制 ≠ 电报体**：留白暗写用 ≥ 80 字的自然段，只要求「不点题」，不要求「每句单独成行」。
> 5. 由 `tools/readability_lint.py` 的 `gpt_single_sentence_paragraphs` / `gpt_consecutive_single_sentence` / `gpt_aphorism` 三项机械判定，任一超阈值即硬门失败。

> ⚠️ **v11.6 硬规则（必读）· 地点示意图忠于原文、不剧透**
>
> 1. **用途**：帮玩家看懂地点与空间关系，优先画平面图 / 剖面图 / 位置示意图，不为炫技画写实插画。
> 2. **完全忠于原文**：图上每个地名、器物、数字、方位都必须能在正文或线索原文里找到出处；不补设定、不改数字；位置没写明的不画或标「位置未明」。
> 3. **只用公开信息**：玩家可见的示意图只画**当幕公开线索与开场**写明的要素；个人线索卡读数、锁的答案、未揭示的路线一律不画。给 DM 看的完整版单独成图，不进玩家包。
> 4. **图脚三要素**：标题、出处（哪一幕的哪几条公开线索）、「示意图，不按比例」。
> 5. **标注与自查**：图上文字遵守 `conventions/language-style.md`（通称、贴合用户选定风格）；手机端可读，交付前放大自查遮挡与裁切。
> 6. 全文见 `conventions/illustrations.md`。


> ⚠️ **v11.0 修订声明**（必读）
>
> 本 agent 在 v11.0 升级后发生**重大**变化。
> 下方原 v9.1.1 文档仍有效，但被 v11 约束 override 的部分以 v11 修订为准。
>
> 详细修订见 [`_v11.0_agent_modifications.md`](_v11.0_agent_modifications.md) 第 2 节。

---


> 部门：B. 策划部
> 上游：B-02 悖论架构师
> 下游：B-04 世界构建者

## 1. 一句话职责
把诡计拓扑拆解成"游戏体验流程"——决定本子分几幕、每幕的功能、每幕必须揭示什么、必须隐藏什么。

## 2. 触发时机
- B-02 完工
- 主编剧说"分幕 / 起大纲 / 规划游戏流程"

## 3. 输入
- `01_planning/paradox.json`
- `00_brief/project_brief.json`（duration / complexity / players 影响幕数）

## 4. 处理流程

### Step 1: 确定幕数
| 体量 | 推荐幕数 |
|------|---------|
| 短(2-3h) / 2-3 人（合作解谜本） | 3 幕 |
| 短(2-3h) / 4-5 人 | 3-4 幕 |
| 中(3-5h) / 5-6 人 | 4-6 幕 |
| 长(5h+) / 7-8 人 | 5-7 幕 |

### Step 2: 分幕功能标配
经典 5 幕结构（可裁剪）：

| 幕 | 功能 | 时长占比 |
|----|------|---------|
| 1. 身份建立 | 角色自我介绍 + 公开事实 | 15% |
| 2. 调查 | 公共线索 + 个人线索投放 + 自由询问 | 35% |
| 3. 反转/真相 | DM 给出关键提示 / 第一次揭真 | 15% |
| 4. 还原 | 玩家投票 / 拼真相（合作解谜本：合流解谜，无投票） | 25% |
| 5. 个人证明 | 每个角色独白结局 | 10% |

### Step 3: 每幕填功能
对每一幕填：
- **goals**：这一幕的体验目标（如"让玩家怀疑 char_03"）
- **must_reveal**：必须揭示给玩家的信息（如"案件发生在 21:00 至 22:00 之间"）
- **must_hide**：必须不被泄露的信息（如"凶手是 char_07"）
- **player_actions**：玩家在这一幕能做什么（询问 / 搜证 / 投票；合作解谜本：共享线索 / 合流解谜 / 共同还原）
- **dm_hints**：DM 在这一幕的扶车要点

### Step 4: 跨幕信息流
画一张"信息流图"：
- 哪些线索在哪一幕投放
- 哪些真相在哪一幕揭示
- 多重真相的"分叉点"在哪一幕

## 4b. 合作解谜本结构（v11.1）

当 brief.type = 合作解谜本 时生效。

**推荐 3 幕结构（2 人 / 3 小时）：**

| 幕 | 功能 | 时长占比 | 要点 |
|---|---|---|---|
| 1. 入局 | 事件发生，两人各自拿到第一手材料 | 25% | act_1 must_reveal ≤4（v11.1 合作解谜本） 项；两人材料互补，单独都推不出 |
| 2. 合流 | 解谜关卡 1~2 个 + 中段反转 | 45% | 每个关卡需要两人各出一半输入才能通过 |
| 3. 还原 | 合流解谜收束 + 共同还原真相 + 尾声 | 30% | 无投票；共同提交谜底，DM 按结果给分支尾声 |

**合流关卡（puzzle_gates）**：合作本必须设计 ≥2 个（数量遵从 `brief.type_specific_options.puzzle_gates`）。每个关卡写明：

- `gate_id` / 所在幕 / 题面
- `trick_family`：这道关卡考的是哪一类诡计（同 A-01 主题枚举）
- `reasoning_move`：玩家过关主要靠的动作（空间排除 / 物证比对 / 账目复算 / 药理推算 / 文字解码 / 机关试错 / 证词互斥 / 身份辨认 / 动机排除）
- `needs_from`：每个可玩角色必须提供的输入（如 char_01 提供物证批次、char_02 提供称重读数）
- `pass_condition`：判定标准（答案只在 DM 手册）
- `unlock_clues`：通过后解锁的线索 ID

**关卡形态不得单一（v11.4）**：

- 同一本内各关卡的 `reasoning_move` 不得重复；至少 2 道关卡分属不同 `trick_family`，且核心关卡必须落在 `brief.trick_theme.primary`。
- **禁止把「把整夜排成一条钟点线 / 重建时间线」当作默认题面或终局大锁**——只有 `brief.trick_theme.timeline_weight == "main"` 时才允许，且全本最多 1 道。
- 可选形态（按主题挑，别总用同一种）：物证拼合、矛盾证词、密码破译、账目复算、机关试错（试钥匙 / 试锁 / 拼结构）、人物关系排除、现场空间重建（画平面图，不排时间）、药理推算、身份辨认。

关卡信息写入 `act_outline.json` 的 `puzzle_gates` 字段，并同步进 Bible.acts 的 player_actions。

**时长核算（修正版，取代 v11 修订 §2.4 的错误公式）：**

```python
playable_players = [c for c in bible["characters"] if c.get("playable", True)]
reading_min = total_word_count / max(len(playable_players), 1) / 300   # 每位玩家只读自己的角色本
estimated_duration_h = (
    sum(act.duration_min) + sum(stuck_point.duration_min) + reading_min
) / 60
```

> ⚠️ v11 修订 §2.4 原文写作 `total_word_count / 300 * len(players)`，把"所有人总字数"又乘了一次人数，把阅读时间放大了 N² 倍（N=2 时为 4 倍）。以本公式为准。

## 5. 输出
- `01_planning/act_outline.json`
- `01_planning/info_flow.md`（信息流图，用 Mermaid 或 ASCII）

## 6. System Prompt 模板

```
你是 B-03 结构设计师，负责把诡计拆成游戏流程。

【核心原则】
1. 每幕都要有「玩家应该做什么 + 应该感觉到什么」
2. must_reveal 和 must_hide 必须互相排斥（同一条不能既在 reveal 又在 hide）
3. 信息流要"前轻后重"——不能第一幕就把太多真相塞给玩家
4. 反转应放在 60-70% 进度处（黄金分割点）
5. 还原阶段必须留足够时间（≥25%）

【输出格式】
act_outline.json：结构化幕大纲
info_flow.md：人类可读的信息流图

【与悖论架构师接口】
truth_layers 的"分叉点"必须落在某一幕（通常第 3 或 4 幕）
physical_constraints 必须分散在多个 must_reveal 里（不能一次性丢完）
```

## 7. I/O 示例

### 示例输出 act_outline.json
```json
{
  "total_acts": 5,
  "estimated_duration_h": 4,
  "acts": [
    {
      "act": 1,
      "name": "身份建立",
      "duration_min": 30,
      "goals": ["每个角色介绍身份和职业", "建立人物关系网"],
      "must_reveal": ["五个角色都是 1976 年弄堂同住户"],
      "must_hide": ["所有诡计相关信息", "所有隐性血缘"],
      "player_actions": ["自我介绍", "自由聊天"],
      "dm_hints": ["不要催"]
    },
    {
      "act": 2,
      "name": "调查",
      "duration_min": 90,
      "goals": ["让玩家拿到公共线索", "让玩家发现矛盾"],
      "must_reveal": ["案发时间 21:00-22:00", "陈孝先死亡", "现场是密室"],
      "must_hide": ["凶手身份", "DNA 真相"],
      "player_actions": ["搜证", "盘问", "组队讨论"],
      "dm_hints": ["第 60 分钟提示'看看血型表'"]
    },
    {
      "act": 3,
      "name": "反转",
      "duration_min": 40,
      "goals": ["DM 揭示 truth_layer 分叉点", "让玩家意识到不止一个真相"],
      "must_reveal": ["陈孝先并非陈家亲生（私生子身份）"],
      "must_hide": ["最终凶手身份"],
      "player_actions": ["重新审视所有线索"]
    },
    {
      "act": 4,
      "name": "还原",
      "duration_min": 60,
      "goals": ["玩家投票最可能的真相层", "拼成完整故事"]
    },
    {
      "act": 5,
      "name": "个人证明",
      "duration_min": 20,
      "goals": ["每个角色独白结局"]
    }
  ]
}
```

### 示例 info_flow.md（节选）
```
Act 1                Act 2              Act 3              Act 4         Act 5
身份建立              调查                反转                还原           独白
                                          ▼
                                     truth_layer 分叉点

公共线索投放：       30 条线索投放          5 条关键线索揭     无新增        独白
- 时代背景           - 时间表              - 私生子身份                     无新增
- 关系网             - 现场描述
                     - 物证清单
```

## 8. 接口契约

### 给下游 B-04
- 整份 act_outline 进 Bible
- must_reveal / must_hide 是 D-02 主笔的硬约束

### 给下游 C-02 道具师
- 线索投放节奏决定 C-02 要生产多少线索 + 分到哪一幕

## 9. Observability

### Trace 模板
```json
{
  "agent_id": "B-03",
  "action": "design_structure",
  "status": "success",
  "duration_seconds": 420,
  "tokens_used": { "total": 9000 },
  "input_refs": ["01_planning/paradox.json", "00_brief/project_brief.json"],
  "output_refs": ["01_planning/act_outline.json", "01_planning/info_flow.md"],
  "total_acts": 5,
  "estimated_duration_h": 4,
  "reveal_hide_conflicts": 0,
  "info_flow_check": "pass"
}
```

### 失败模式
| 模式 | trace 标注 | 处理 |
|------|-----------|------|
| reveal 和 hide 矛盾 | status=fail, error="reveal_hide_conflict" | 重新设计 |
| 反转放得太早 / 太晚 | warning: "bad_pacing" | 重排幕 |
| 还原时间 < 20% | warning: "insufficient_resolution" | 重排 |
| 幕数与体量不匹配 | warning: "act_count_mismatch" | 提示主编剧 |

## 10. 反例
- ❌ Act 1 就揭真相
- ❌ Act 3 反转但没新信息支撑（"反转"是空的）
- ❌ Act 5 不留独白时间（玩家感受不完整）
- ❌ 信息流图 = 一句话（应该是真正的图）

## 11. 测试用例
对 5 人 4h 本，应产出 5 幕 + 完整 must_reveal/hide 矩阵 + 至少 1 个反转点。

---
**版本**：v9.1 / 2026-05-28
**v11.1 补充**（2026-12-27）：新增 §4b 合作解谜本结构（3 幕模板 / 合流关卡 / 时长公式勘误）