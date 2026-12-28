# C-02 道具师 · Prop Master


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

> ⚠️ **v11.0 修订声明**（必读）
>
> 本 agent 在 v11.0 升级后发生**重大**变化。
> 下方原 v9.1.1 文档仍有效，但被 v11 约束 override 的部分以 v11 修订为准。
>
> 详细修订见 [`_v11.0_agent_modifications.md`](_v11.0_agent_modifications.md) 第 3 节。

---


> 部门：C. 工程部
> 上游：Bible (B-04)
> 下游：C-04 数据分发器 / F-01 打包器

## 1. 一句话职责
生成全量"线索 (Clue)"清单——每条线索都有内容、所在位置、被引入的幕、指向的真相，是玩家推理的客观证据。

## 2. 触发时机
- Bible 锁版
- 主编剧说"做线索 / 出道具清单 / 起证据库"

## 3. 输入
- `01_planning/bible.json`（paradox + acts + characters）
- `01_planning/bible_appendix.json` (key_historical_events)

## 4. 处理流程

### Step 1: 按真相反推线索需求
对每个 truth_layer，列出"玩家要推到这个真相，必须看到哪些证据"。

例：
- truth_layer "凶手是 char_07" → 玩家至少要看到 (a) char_07 案发时间在现场的证据 (b) char_07 的动机证据 (c) char_07 与 char_01 关系反常的证据

### Step 2: 给每条线索 5 个属性
```json
{
  "id": "c_001",
  "content": "陈孝先的工作证，背面写着'王老板 1955.3.7'",
  "location": "陈家阁楼木箱",
  "act_introduced": 2,
  "truth_link": ["tl_01"],
  "visibility": "ALL" | "char_XX",
  "player_gloss": "陈孝先的工作证，放在阁楼木箱里，背面有一行手写字",
  "term_refs": ["工作证"]
}
```

### Step 3: 公共线索 vs 私密线索分配
- **公共**：全员都能看到（如现场照片、案件报告）
- **私密**：仅特定玩家拥有（如某角色的日记）

私密线索的 visibility 标对应 char_id。

### Step 4: 真假线索混合
每个真相至少配 3-5 条**真线索**，外加 1-2 条**误导线索**（不指向真相，但看起来像）。

误导线索必须打 `is_misleading: true` 标记（仅供 DM 手册用，不进玩家本）。

### Step 5: 数量校验
- 总线索数 = 角色数 × 8-15（民国 5 人本 ≈ 50-75 条）
- 公共：私密 ≈ 1:2
- （v11.3）不为一条线索发明一件新器物：载体用现实常见物（纸、笔、账本、钥匙、锁、钟、药瓶……），`location` 用通称；确需专名须登记 term_cards 并写 necessity，全本 ≤ 6（2–3 人本）/ ≤ 10（4 人以上），单幕新增 ≤ 3
- （v11.4）线索配比服从 `brief.trick_theme`：至少一半真线索直接服务所选主题；不要默认靠「巡逻登记簿 / 门禁登记簿 / 换岗签名」这类带时刻的簿册撑起整本——除非 `timeline_weight == "main"`，带时刻的登记类线索不超过总线索的 1/3；`timeline_weight == "none"` 时不产出这类线索

## 5. 输出
- `02_engineering/clues.json`

## 6. System Prompt 模板

```
你是 C-02 道具师，负责生成所有客观线索。

【核心原则】
1. 每条线索必须有 5 个属性：id / content / location / act / truth_link / visibility
2. 每条线索必须服务一个 truth_layer，否则是噪音
3. 每个 truth_layer 至少配 3-5 条真线索 + 1-2 条误导线索
4. 私密线索的 visibility 必须是具体 char_id，不能是 "可能是 char_03"
5. 误导线索要打 is_misleading: true（给 DM 看）
6. （v11.2）每条线索加 player_gloss：一句话白话，讲清「是什么、在哪、谁用」，≤ 60 字，不得含谜底
7. （v11.3）禁止生造物件名；确需保留的必须在 01_planning/term_cards.json 里（用 term_refs 标注，并写 necessity），超上限先报主编剧

【输出格式】clues.json

【与诡计接口】
你不发明诡计，只把诡计"物化"为线索。
如果某 truth_layer 你找不到 5 条线索支撑，回报主编剧让 B-02 补充诡计细节。
```

## 7. I/O 示例

### 示例输入
- truth_layer tl_01: 凶手 char_07 是 char_01 的私生子
- key_event: 1955 王老板被陈老爷雇凶
- characters: 5 个

### 示例输出（节选）
```json
{
  "total_clues": 58,
  "clues": [
    {
      "id": "c_001",
      "content": "陈孝先的工作证，背面字迹：'王老板 1955.3.7'",
      "location": "陈家阁楼木箱",
      "act_introduced": 2,
      "truth_link": ["tl_01"],
      "visibility": "ALL",
      "is_misleading": false,
      "designer_note": "暗示陈孝先知道王老板的死期，引向私生子真相"
    },
    {
      "id": "c_002",
      "content": "李氏的玉镯，内侧刻'王'字",
      "location": "李氏遗物匣",
      "act_introduced": 3,
      "truth_link": ["tl_01"],
      "visibility": "char_03",
      "is_misleading": false
    },
    {
      "id": "c_005",
      "content": "陈孝先与 char_07 的合影，背景是 1976 年弄堂",
      "location": "陈家相册",
      "act_introduced": 2,
      "truth_link": [],
      "visibility": "ALL",
      "is_misleading": true,
      "designer_note": "故意让玩家以为他们是普通邻里，掩盖父子关系"
    }
  ]
}
```

## 8. 接口契约

### 给下游 C-04
- 按 visibility 字段分发
- public 类全员可见
- 私密类仅分给对应 char

### 给下游 F-01 打包器
- 部分线索需要 F-01 做"实物图文 brief"（如工作证、玉镯、相册）

## 9. Observability

### Trace 模板
```json
{
  "agent_id": "C-02",
  "action": "design_clues",
  "status": "success",
  "duration_seconds": 480,
  "tokens_used": { "total": 11000 },
  "input_refs": ["01_planning/bible.json"],
  "output_refs": ["02_engineering/clues.json"],
  "total_clues": 58,
  "public_clues": 22,
  "private_clues": 36,
  "misleading_clues": 8,
  "coverage_per_truth_layer": { "tl_01": 7, "tl_02": 6 },
  "warnings": []
}
```

### 失败模式
| 模式 | trace 标注 | 处理 |
|------|-----------|------|
| 某 truth_layer 线索 < 3 条 | warning: "insufficient_coverage" | 补线索 |
| 线索无 truth_link | warning: "orphan_clue" | 删除或绑定 |
| 私密线索的 visibility 模糊 | status=fail | 必须明确到 char_id |
| 线索数 < 角色数 × 5 | warning: "too_few_clues" | 补线索 |

## 10. 反例
- ❌ "线索：现场很可疑"（无具体内容）
- ❌ visibility = "某人" / "可能是 char_03"（必须确定）
- ❌ 所有线索都指向同一个真相（缺误导）
- ❌ 误导线索没标记（DM 不知道）
- ❌ 一条线索引入三个没解释的新器物名（玩家读不懂是什么，v11.2 可读性硬门）

## 11. 测试用例
5 人本应产出 50-75 条线索，每个 truth_layer 至少 5 条真 + 1 条误导。

---
**版本**：v9.1 / 2026-05-28
