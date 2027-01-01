---
name: ghostwriter-pipeline
description: 制作部的核心流水线。按 Act × Character 双层 Loop 调度 D-01 认知架构师 → D-02 主笔 → D-03 角色润色师，输出每个角色每一幕的最终文本。当用户/主编剧说"开始写本 / 进入制作 / 生成剧本文本"时触发。
tools: Read, Write, Edit, Bash
---

# Skill: ghostwriter-pipeline (制作部流水线)

## 设计哲学

整个团队的 token 消耗 80% 都在这条流水线。优化点：

1. **双层 Loop 切片**：每次 LLM 调用只看「当前幕 × 当前角色」的最小必要切片，不喂整个 Bible
2. **粗稿 / 终稿分离**：主笔产粗稿不追求文学性，角色润色师再做差异化文风（避免反复改）
3. **强制权限隔离**：每个角色调用时只读自己的 payload，绝不暴露其他角色的私密细节

## 何时触发

- distributor 已成功跑完，`02_engineering/character_payloads/` 下文件齐全
- Bible 已锁版
- 主编剧说"开始写本 / 写第 N 幕 / 重写 char_X"

## 核心目标

对每一对 (Act, Character) 产出一份最终文本：

```
03_production/finals/act{N}/{char_id}.md
```

## 双层 Loop 结构

```python
playable = [c for c in bible["characters"] if c.get("playable", True)]  # v11.1：NPC 不写角色本

for act in bible["acts"]:            # 外层：每一幕
    for char in playable:            # 内层：每个可玩角色
        run_pipeline(act, char)
```

每对 (act, char) 跑一遍完整 pipeline，互相隔离。

## 单次 pipeline 详解（D-01 → D-02 → D-03）

### D-01 认知架构师（仅首次跑某 char 时执行）

- **输入**：Bible 的 char.bio_id + char.cog_id + paradox.truth_layers
- **输出**：`03_production/_cognitive/{char_id}.json` —— 该角色的"双重身份卡"

  ```json
  {
    "char_id": "char_03",
    "bio_id": { "real_father": "char_07", "real_actions_1999": [...] },
    "cog_id": { "self_belief": "我是孤儿", "modified_memories": [...] },
    "rationalization_strategy": "遇到不一致时，归因为命运/天意"
  }
  ```

后续每一幕都复用这份认知卡，不重生成。

### D-02 主笔

- **输入**：
  - `current_act` (来自 act_outline)
  - `char_cognitive_profile` (上一步 D-01)
  - `character_payloads/{char_id}.json`
  - `mechanics` （仅该角色 affected 的部分）
- **必须做**：
  - 严格第一人称
  - 按 cog_id 限定视角，不给每段配心理解释
  - 按 C-04 本幕当前批次植入首现细节，已知细节只在后果改变时再写。授权不等于每幕复述。
  - 转述用口语，分清平日安排、公告计划和已发生的事。证词、数字、刻字原文和观察范围不动。
  - 按 §3k 检查首读和能单独打开的页。先点明对象，涉及位置就说明各自连着哪里，再说「这几道门」。不能靠别人手里的卡、后文或插图补前提。需要保密就先不写数量。
  - 改名后，标题、笔记、表格和拓片说明也用审定名词。非逐字证据保留来源、顺序、读数，去掉引号转述；锁定原文有冲突则退审，不擅改。
  - 满足 act 的 must_reveal（必须揭示的信息）
  - 不出现 act 的 must_hide（不准提的信息）
  - 把眼前的问题和回答连起来念。同一次动作、工具和来历尽量一次讲清，别把工程层的每个字段写成一句。转折须能说清前后哪里不合。
- **输出**：`03_production/drafts/act{N}/{char_id}.md` （粗稿）

### D-03 角色润色师

- **输入**：
  - 上一步 D-02 的 draft
  - `char.voice_card` （年龄/职业/句长/口头禅/比喻偏好）
- **不做**：不改剧情、不改细节、不改逻辑
- **试删**：逐段遮住末句，删掉无关的感想、自评和小动作。只留改变事实、来源、视角、关系或选择的内容。不要换一句反应或另起一段补回来；缺字查漏项，仍不足就报缺口，不放宽篇幅门槛。
- **对读**：先听像不像这个人回答同伴，再看句长。所有角色都要处理同一件事被拆碎的情况。平均 ≤20 字、>30 字占比 ≤8% 是上限，合句后均值上升不算退步。保留追问、换人和有意停顿；不靠多打句号、补套话凑指标。示例见 `conventions/language-style.md` §3c。
- **输出**：`03_production/finals/act{N}/{char_id}.md` （终稿）

## 操作流程（流水线总调度）

### Step 1: 输入完整性检查

```python
assert exists("01_planning/bible.json")
assert exists("01_planning/bible.lockfile")  # 必须锁版
for char in bible["characters"]:
    if not char.get("playable", True):   # v11.1：NPC 没有 payload、不写本
        continue
    assert exists(f"02_engineering/character_payloads/{char['id']}.json")
```

### Step 2: 双层 Loop

```python
for act_idx, act in enumerate(bible["acts"], 1):
    for char in bible["characters"]:
        if not char.get("playable", True):   # v11.1：NPC 跳过
            continue
        # 增量跳过：已存在的 final 不重跑（除非用户要求重写）
        final_path = f"03_production/finals/act{act_idx}/{char['id']}.md"
        if exists(final_path) and not force_rewrite and readability_lint_ok(final_path, act=act_idx):
            continue

        # D-01（首次）
        cog_path = f"03_production/_cognitive/{char['id']}.json"
        if not exists(cog_path):
            run_identity_architect(char, bible, output=cog_path)

        # D-02
        draft_path = f"03_production/drafts/act{act_idx}/{char['id']}.md"
        run_lead_writer(act, char, cog_path, payload_path=..., output=draft_path)

        # D-03
        run_voice_differentiator(draft_path, char.voice_card, output=final_path)

        # 单篇不过就地重写，不留到收尾
        # 实际命令：python3 tools/readability_lint.py --text <final> --act <n> --players <p> --term-cards 01_planning/term_cards.json
        if not readability_lint_ok(final_path, act=act_idx):
            run_lead_writer(act, char, cog_path, payload_path=..., output=draft_path)  # 带 lint 报告重写
            run_voice_differentiator(draft_path, char.voice_card, output=final_path)
            assert readability_lint_ok(final_path, act=act_idx)
```

### Step 2b: D-03 逐卡对读（独立于正文跳过逻辑）

1. 按发放批次处理。由代码读取 C-04 已分发的当前卡；公共卡只处理一次。每次只给本卡、说话人语感和前一句已知问题，不把整本卡库或另一个人的所见塞进提示词。
2. 先回答前一句，再给新的观察。同一发言只补物件来历时，重述为一句，不得改物主、来源、数量、确定程度、关键引文或前后顺序。检查代答和下一幕开头，删掉无用的重复。不同视角、不同发放时点绝不合并。
3. 代码按原编号将所有审定卡面汇总到 `03_production/cards/evidence.json`，每项只有 `name` 和 `text`。归属、幕次、批次继续取工程层。E-01 对照原卡，必要时把图样一起核对。角色卡、引导、口播与复盘也要按同一原则对读。
4. 按 §3j 试删每张卡的末句，检查角色页、独立尾声、口播、代答、题面、图注和复盘，不能靠引号或列表绕过。
5. 工程原文或提示变动时重跑受影响的卡，不因角色正文已存在就漏检。文案只改呈现层，事实错误走 `conventions/data-contracts.md` 的修订流程。
6. 有操作卡时，只给本角色当批可见的说明和限制，不给 DM 判定条件。把审定的 `text` / `limit` 按机制编号汇总到 `03_production/cards/mechanics.json`，对照工程数据核实次数和时限。纸卡、口播和离线页从同一份审定稿取文字。

### Step 3: 进度报告

每跑完一个 (act, char) 在终端输出进度：`[3/30] act 1 / char_03 done`

### Step 4: 收尾汇总

写入 `03_production/production_report.md`：
- 各角色字数统计
- 字数偏差告警（如果有角色字数远高/低于均值）
- D-03 文风差异化指标（句长方差、用词重合度等）
- 逐卡覆盖情况、`rhythm_review` 的复读结论及保留、删除或重写理由；`kind=tail` 写清删后会损失什么
- 可读性报告（`04_qa/readability_report.json`）：平均句长、>30 字长句占比、未登记生造专名数、登记专名数、硬门是否全过（v11.3）

### Step 5: 整本可读性硬门（v11.3 / v11.7，不过不得进 E-01）

```bash
python3 tools/check_term_cards.py 工作区/{项目}
python3 tools/readability_lint.py --workspace 工作区/{项目} --require-faces --out 工作区/{项目}/04_qa/readability_report.json
```

所有命令退出码必须为 0。`retired_term` / `empty_tail` / `notice_register` / `gpt_split_source` 等硬门按幕、角色页或卡号退回 D-03；只回传该次获准看到的片段。`tail_review` 需复读，未命中也要通读段尾。网页候选版要再跑 `python3 tools/lint_book_json.py <候选书稿> --workspace 工作区/{项目}`，避免打包又抄回工程原文。失败不得进盲测或发版。

## Token 预算策略

| 组件 | 单次 token | 频次 | 总计 |
|------|-----------|------|------|
| D-01 认知架构师 | ~3k | 1×N人 | ~15k |
| D-02 主笔 | ~5-8k | N人 × M幕 | ~150k (5人×4幕) |
| D-03 角色润色师 | ~3-5k | N人 × M幕 | ~80k |
| **小本总计** | | | **~250k** |
| **标准本总计** | | | **~500k** |

注意：每次 LLM 调用必须只投喂"当前幕 + 当前角色"的切片，不能投整个 Bible。

## 输入 / 输出

### Input
- 全部 `02_engineering/character_payloads/*.json`
- `01_planning/bible.json` (锁版)
- `01_planning/bible_appendix.json` (按需读)

### Output
- `03_production/_cognitive/{char_id}.json` × N
- `03_production/drafts/act{N}/{char_id}.md` × (N×M)
- `03_production/finals/act{N}/{char_id}.md` × (N×M)
- `03_production/cards/evidence.json` × 1
- `03_production/cards/mechanics.json`（有玩家操作卡时）
- `03_production/production_report.md`

## 与其他 skill 的协作

| 上游 | 调用方 | 下游 |
|------|--------|------|
| distributor | 主编剧 agent | logic-auditor / playtester |

## 重跑触发条件

- 用户对某 (act, char) 不满意 → 删除该 final 后重跑流水线（增量跳过其他已完成的）
- E-01 审计指出某文本与 Bible 矛盾 → 标 force_rewrite 后重跑该文本
- Bible 修订（v0.x → v0.(x+1)） → 必须全部重跑（认知卡也要重生成）

## 反例（绝不能做）

- ❌ 一次性把整本剧本生成（必崩）
- ❌ 跨角色读取 payload（D-02 写 char_03 时不能看 char_07 的私密）
- ❌ 让 D-03 改逻辑或剧情（它只改文风）
- ❌ 跳过 D-01 直接让 D-02 写（认知会漂）

## 测试用例

参见 `02_agents/D-02-lead-writer.md` 和 `D-03-voice-differentiator.md`（批 2 交付）。

---

**优先级**：P0（占工期 40%）
**预估实现工时**：3-5 天（pipeline 框架 + 三个 prompt 模板 + 切片逻辑）
**对应 Agent 规格书**：`02_agents/D-01..D-03`
