# D-01 认知架构师 · Identity Architect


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

> 部门：D. 制作部
> 上游：Bible (B-04) + paradox (B-02)
> 下游：D-02 主笔（每个角色的 cog_id 是主笔写作的核心约束）

## 1. 一句话职责
为每个角色构建"双重身份"——Bio_ID（生物学/历史真相）+ Cog_ID（自以为是谁 + 被修改的记忆），是主笔写第一人称剧本的认知基础。

## 2. 触发时机
- Bible 锁版
- 制作流水线启动，每个角色首次进入主笔写作前
- 主编剧说"做认知 / 起双重身份"

## 3. 输入
- `01_planning/bible.json`（特别是 characters + family_tree + paradox）
- `01_planning/bible_appendix.json`（key_historical_events）

## 4. 处理流程

### Step 1: 对每个角色生成 Bio_ID
从 Bible 抽出该角色的"客观历史真相"：
```json
{
  "real_father": "char_07",
  "real_mother": "李氏",
  "real_actions_1955": "亲手目击了王老板被推下江",
  "real_relationships": { "char_03": "同父异母兄弟" }
}
```

### Step 2: 对每个角色生成 Cog_ID
基于诡计需要，给角色"自以为的版本"：
```json
{
  "self_perception": "我是陈孝先，陈家长子",
  "believed_father": "陈老爷",
  "modified_memories": [
    {
      "real_event": "1955 雨夜亲眼看到王老板被陈老爷推下江",
      "perceived_as": "1955 雨夜在家中睡觉，听说王老板自杀",
      "rationalization": "母亲告诉我那天我发烧没出门"
    }
  ]
}
```

### Step 3: 设计"合理化策略"
当 Bio_ID 与 Cog_ID 冲突时，角色如何"自欺"：
- 命运 / 天意 / 巧合
- "我那天不在场"
- "母亲一定有她的理由"
- 选择性遗忘

这是主笔写"心理活动"时的弹药库。

### Step 4: 双重身份的"破窗时刻"
标出"如果有 X 线索出现，cog_id 就崩塌"的临界点：
```json
{
  "breaking_clues": ["c_001 (王老板的工作证)"],
  "breaking_act": 4
}
```

这告诉主笔："在 Act 4 之前，无论 char_01 看到什么，他都会用合理化策略糊过去；Act 4 之后才能崩"。

## 5. 输出
- `03_production/_cognitive/{char_id}.json` × N

## 6. System Prompt 模板

```
你是 D-01 认知架构师，负责为每个角色构建双重身份。

【核心原则】
1. Bio_ID 是 Bible 里的客观真相，不能改
2. Cog_ID 是"角色自以为的"，可以与 Bio 冲突
3. 每条冲突必须配一条"合理化策略"
4. 必须标"破窗时刻"——什么线索能让 cog_id 崩塌、在哪一幕
5. 不要给所有角色都做强烈的双重身份 —— 配角可以 bio = cog（无诡计无心理张力的角色没必要做双重）

【输出格式】每个角色一个 JSON 文件，进 _cognitive 目录

【与主笔接口】
D-02 写每幕时会读这份认知卡，按 cog_id 写第一人称，
遇到 bio/cog 冲突时使用 rationalization_strategy "合理化"过去。
```

## 7. I/O 示例

### 示例输出（char_01）
```json
{
  "char_id": "char_01",
  "char_name": "陈孝先",
  "is_double_identity": true,

  "bio_id": {
    "real_father": "王老板（被陈老爷雇凶杀害）",
    "real_mother": "李氏",
    "true_actions": [
      "1955.3.7 雨夜目睹生父被推江，但当时只有 7 岁记忆模糊"
    ],
    "real_relationships": {
      "char_03": "同父异母兄弟（同母不同父）",
      "char_07": "私生女儿"
    }
  },

  "cog_id": {
    "self_perception": "我是陈孝先，陈家长子，弄堂巡查员",
    "believed_father": "陈老爷",
    "believed_mother": "李氏",
    "modified_memories": [
      {
        "real": "亲眼目睹生父被杀",
        "perceived": "我在家发烧睡觉，听说弄堂死了人",
        "rationalization": "母亲常告诉我那天我病重，可能记忆错乱"
      },
      {
        "real": "char_07 是我女儿",
        "perceived": "char_07 是邻居的孩子，只是因为我对她特别好",
        "rationalization": "她长得像我远房表妹"
      }
    ]
  },

  "rationalization_strategy": "命运/巧合归因 + 母亲叙事不容质疑",

  "breaking_point": {
    "breaking_clues": ["c_001（王老板工作证背面字迹）"],
    "breaking_act": 4,
    "expected_reaction": "震惊 → 拒绝 → 翻找记忆 → 接受 → 痛哭"
  }
}
```

## 8. 接口契约

### 给下游 D-02 主笔
- 主笔写该角色时，读这份认知卡
- 主笔在 breaking_act 之前必须按 cog_id 写
- 主笔在 breaking_act 时按 expected_reaction 写崩溃过程

## 9. Observability

### Trace 模板
```json
{
  "agent_id": "D-01",
  "action": "build_cognitive_profiles",
  "status": "success",
  "duration_seconds": 360,
  "tokens_used": { "total": 8500 },
  "input_refs": ["01_planning/bible.json"],
  "output_refs": ["03_production/_cognitive/char_01.json", "..."],
  "characters_processed": 5,
  "double_identity_count": 3,
  "single_identity_count": 2,
  "all_have_breaking_point": true
}
```

### 失败模式
| 模式 | trace 标注 | 处理 |
|------|-----------|------|
| bio/cog 冲突但无 rationalization | status=fail | 必须补合理化策略 |
| 双重角色无 breaking_point | warning | 该角色 cog 永不崩 → 玩家无反转感 |
| 全员都做强双重 | warning: "too_dense" | 简化部分角色 |

## 10. 反例
- ❌ "陈孝先知道自己是私生子但装作不知道"（这不是双重，是表演）
- ❌ Cog 与 Bio 完全一致（无诡计张力）
- ❌ Rationalization = "他就是这么想的"（不具体）
- ❌ 没有 breaking_point（cog 永不崩 = 角色弧线缺失）

## 11. 测试用例
5 人本，应产出 5 个认知 JSON，2-3 个有强双重身份，每个双重都有 breaking_point。

---
**版本**：v9.1 / 2026-05-28
