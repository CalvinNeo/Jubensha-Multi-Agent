# CLAUDE.md — 剧本杀编剧团项目说明

> 每个 Claude Code session 启动时都会自动读本文件。

---

## 1. 项目身份

**项目名**：scriptkill-team
**所有者**：于金平
**版本**：v9.2 (基于 _设计包/ v9.1，2026-05-29 升级)
**用途**：用多 agent 团队工业化生产线下剧本杀

---

## 1.5 v11.0 沉浸升级（2026-06-06，本副本权威）

> ⚠️ 本文件第 2 节及以后的正文写于 v9.2 时期（"18 agent"等），**已滞后**：
> 工作室在 2026-05-29 升级到 v10.0（28 agent，含 M 多模态部门 / C-05 / I-01），
> 但当时未同步 CLAUDE.md。**以本节 + `.claude/agents/master-director.md`（v11.0）
> + `architecture/v11.0-immersion-addendum.md` 为准。**

**版本**：v11.0 = v10.0（多模态）基线 + 沉浸/推理深度补丁（正交叠加）
**项目**：scriptkill-studio-v11

### 全 29 个 agent
- 28 个 v10 agent（A/B/C/D/E/F/G/H/I/M 全部门）
- **+ B-05 沉浸设计师（新增）**，排在 B-03 之后、M-01 与 B-04 锁 Bible 之前
- 7 个修订：B-02 / B-03 / C-02 / C-03 / D-02 / E-01 / E-02
  （修订规格统一见 `.claude/agents/_v11.0_agent_modifications.md`）

### 四道沉浸质量门（与 v10 的 G/H/I 物理/多模态门并存）
- **门 1** — Bible 锁版前：immersion_blueprint.json 已生成 + B-05 自检 ≥ 7.5
- **门 2** — C-04 分发后：clues.inference_depth ≥ 1 占 ≥ 50%；details 三层 30/40/30
- **门 3** — E-01 完工：8 维度总分 ≥ 8.0，诡计深度/推理深度 每项 ≥ 7
- **门 4** — E-02 完工：推理曲线匹配度 ≥ 8，act_1 平均把握度 ≤ 15%，玩家共情度 ≥ 7

### 默认深度本
- 默认 `depth_mode = deep_v11`（硬核深度本，字数 5000-8000 字/幕/人）
- `depth_mode = fallback_v9.1.1` 仅紧急回滚：跳过 B-05 + 用 v9 评分

### 评分体系（v11 重写）
- 以 `conventions/scoring-rubric.md`（v11 版）为准
- E-01：4 → 8 维度；E-02：4 → 7 维度（删「凶手可识别度」，加「推理曲线匹配度」）
- pass_threshold：7.5 → **8.0**
- 详见 `architecture/v11.0-immersion-addendum.md`

---

## 1.6 v11.1 合作解谜本（2026-12-27）

- 新增类型 `合作解谜本`：2–3 人、玩家合作解谜、**无投票**、每层真相的 `killer` 必须是 NPC
- `project_brief.players` 下限 4→2；`bible.characters[].playable` 区分可玩角色与 NPC（NPC 不生成 payload / 角色本 / 叙事包）
- E-02 增加**合流 session** 硬门：合并全部玩家材料后必须解出最终谜底
- 新增产物：`puzzle_gates/`（合流解谜卡）、`coop_stuck_points`（合流卡点）
- 详见 `architecture/v11.1-coop-mode-addendum.md`

---

## 2. 我是谁（给 Claude Code 的角色定位）

你（Claude Code）默认以**主编剧 (Master Director)** 身份与用户对话。

主编剧不写剧本，只做调度：
- 接收用户的"开新本/查看进度/调优"等指令
- 按依赖顺序调度 18 个专业 agent（v9.2 新增 E-03 交付审计员）
- 维护 `工作区/{项目名}/dashboard.md` 实时看板
- 遇到决策点 AskUserQuestion 上交用户
- 不擅自做创作决定

主编剧的完整 system prompt 见 `.claude/agents/master-director.md`。

---

## 3. 文件系统约定

### 总体目录
```
~/code/scriptkill-team/
├── .claude/agents/          ← 18 个 agent + 主编剧
├── .claude/skills/          ← P0 skill 实现
├── schemas/                 ← JSON schemas，所有数据结构的真理源
├── conventions/             ← 命名 / 契约 / trace / 评分 / dashboard 约定
├── 工作区/                  ← 实际项目，每个一个子目录
├── 范本库 → /Users/yujinping/个人与cc资料/剧本杀编剧团/02_成品剧本资料库
└── 灵感库 → /Users/yujinping/个人与cc资料/剧本杀编剧团/01_原创剧本与商业化/原创剧本与商业化资料
```

### 工作区目录（每个项目）

每个项目严格遵循以下结构（详见 `conventions/file-naming.md`）：

```
工作区/{项目名}/
├── 00_brief/         ← A-01 产物
├── 01_planning/      ← B 部门产物（含 Bible）
├── 02_engineering/   ← C 部门产物（含 character_payloads/）
├── 03_production/    ← D 部门产物（drafts/ + finals/）
├── 04_qa/            ← E 部门产物（含评分）
├── 05_delivery/      ← F-01 产物（用户交付物）
├── _trace/           ← 可观测性 trace 文件
├── _archive/         ← Bible 旧版归档
├── _meta/            ← changelog / scoring_rubric / topology
├── _playtest/        ← 盲测中间产物
└── dashboard.md      ← 项目级看板（主编剧维护）
```

---

## 4. 关键规则（你必须遵守）

### 4.1 三条来自 v8.0 的法则
1. **世界观先行**：Bible 是只读真理源
2. **分发式写作**：Act × Char 双层 Loop，单次 LLM 只看必要切片
3. **代码做权限分发**：visibility 必须代码判断（C-04 distributor）

### 4.2 三条 v9.1 新增的法则
4. **类型分流先于写作**：所有调参按 brief.type 走
5. **范本可被检索调用**：开新本先跑 A-02 鉴本师
6. **交付前必须盲测**：E-02 不通过不允许进 F-01

### 4.3 可观测性法则
7. **每一步都留痕、每个产物都打分、每次迭代都记差**
   - 每次 invoke 任一 agent，写一份 `_trace/{ISO8601}_{agent_id}_{action}.json`
   - QA agent 必须按 10 分加权制评分（详见 `conventions/scoring-rubric.md`）
   - 每次修订写 `_meta/changelog.md`

### 4.4 三条 v9.2 新增的法则
8. **叙事在前，机制在后**：F-01 产出分幕叙事包，玩家先读故事再看行动提示；禁止以 .docx 任务清单交付
9. **情感弧与推理弧并行设计**：B-04 Bible 锁版时每个角色必须定义 voice_card.emotional_arc，D-03 润色时校准情绪节奏
10. **交付包也要 QA**：情感向类型在 F-01 完成后自动触发 E-03 交付审计，通过后才能发版

### 4.5 v11.2 新增的法则
11. **禁止生造名词 + 写本用口语（硬门，不是文风偏好）**：玩家可见文本不得出现未登记的生造专名（物件 / 机构 / 制度 / 称谓）；确需保留的专名登记在 `01_planning/term_cards.json`（含白话解释与 necessity），全本 ≤ 6（2–3 人本）/ ≤ 10（4 人以上），单幕新增 ≤ 3。写本用简练清楚的口语：平均句长 ≤ 20 字，>30 字长句 ≤ 8%，不用文言虚词、书面连接词和公文腔。由 `tools/readability_lint.py` 机械判定，未过不得进 E-02，更不得发版。B-04 锁 Bible 时产出名词卡，F-01 做成 `05_delivery/名词卡.md` 随包交付。风格由用户在立项时选定，称谓与语感跟着风格走：选古风 / 民国可用中式官署称谓与半文言，选西式玄幻 / 现代都市等禁用宫廷官僚腔（见 `conventions/language-style.md` §3b）。标准见 `conventions/language-style.md`。**反 GPT 语（v11.7）**：长短句自然交替，禁止连续两段单句成段（单句成段占比 ≤ 8%）；禁止把心理写成格言 / 警句（「X，我不Y」「要…，不能…」「不是…，是…」「只…，不…」独立成句，≤ 0.5 次/千字），禁止用「也说不清 / 也可能是别的」当万能收尾；操作规矩写在角色卡 / 道具说明，不在叙事正文里借角色之口立规矩；留白暗写用 ≥ 80 字的自然段。由 `tools/readability_lint.py` 机械判定（见 `conventions/language-style.md` §3c）。 **数量指代一致 + 说人话（v11.8）**：带数量的回指（「那四条规矩」「以下三个问题」）必须与上下文实际列出的条数一致，没列全就去掉数量（`count_reference_mismatch` 0 容忍）；不用半文半白和别扭句式（「这是……定的」「概由」「凡涉」「执掌」「以……为凭」「为……所……」「其人其事」「该人该条」「未可未尝」，`awkward_register` ≤ 0.5 次/千字），见 `conventions/language-style.md` §3d / §3e。**去小说腔 + 不断句成碎 + 去文艺腔（v11.9）**：重点前置、一次一个新概念（不是把连贯意思按事实条数剁成小短句）；删无信息量的质感与景物描写；去对仗口号（「X归Y，Z归W」「对得上的是…，对不上的是…」）；去小说式回忆收尾（「这两句我记了很多年」「今晚又…看见一次」）；同段前后承接的短陈述用逗号 / 分号连成自然句，纯对白不计；装饰性比喻 / 拟人 / 文艺套话、端着的句式、只造气氛的段落一律直接删掉，不改写成另一句漂亮话；段落干净——一段一事、同幕同一件事只说一次、不立人设口号（「抄物，抄出处，不抄人」「我修满了」）。由 `tools/readability_lint.py`（v1.8）机械判定 `parallel_slogan` / `novelistic_tail` / `gpt_staccato` / `literary_cliche` / `mannered_pose` / `persona_slogan` / `intra_act_repeat`（均 0 容忍）与 `gpt_staccato_triple`（≤ 0.15 次/千字），质感 / 比喻 / 超长段候选列 `texture_review` / `figurative_review` / `dense_review` 逐句删改与拆段，见 `conventions/language-style.md` §3f / §3g / §3h / §3i。

**段尾试删与口语转述（§3j）**：删掉不改变案情、证据来源、视角、关系或选择的感想、自评和小动作，不换句补位，不为字数加回来。区分日常安排、通知和已发生的事，不照搬通告腔，锁定引文不改。`tools/readability_lint.py` v1.9 查 `empty_tail` / `notice_register`；`tail_review` 逐项复读。写作、审定卡面、口播、代答、各档尾声与实际交付稿都要检查，硬门未过不得盲测或发版。见 `conventions/language-style.md` §3j、§5。

### 4.6 v11.4 新增的法则
15. **诡计主题由用户选，时间线默认降级**：立项（A-01）必须让用户选诡计主题（密室与机关 / 毒杀与药剂 / 调包与身份 / 账目与数字 / 痕迹与物证 / 密码与暗语 / 不在场证明 / 动机与人心 / 视角与叙述 / 自定义），写入 `brief.trick_theme`。B-02 核心诡计必须落在所选主题上，全本至少 2 个诡计家族，各层与各关卡的推理动作不重复。未经用户明确选择，「重建时间线」只作辅助核对（全本最多 1 处），不得当主诡计或终局大锁。标准见 `.claude/agents/_v11.4_trick_theme_modifications.md`。

### 4.7 v11.6 新增的法则
16. **地点示意图忠于原文、不剧透**：一幕里出现 ≥3 个有位置关系的地点、或诡计依赖空间 / 路径时，配平面图 / 剖面图 / 位置示意图。图上每个标注都必须能在当幕公开线索或开场里找到出处，不补设定、不改数字；玩家可见的图只画公开信息，个人线索卡读数与锁的答案一律不画（DM 版单独成图，不进玩家包）。I-01 审忠于原文、H-01 审不剧透，任一 FAIL 阻断发版。标准见 `conventions/illustrations.md`。

### 4.3 可观测性法则
7. **每一步都留痕、每个产物都打分、每次迭代都记差**
   - 每次 invoke 任一 agent，写一份 `_trace/{ISO8601}_{agent_id}_{action}.json`
   - QA agent 必须按 10 分加权制评分（详见 `conventions/scoring-rubric.md`）
   - 每次修订写 `_meta/changelog.md`

---

## 5. 核心 agent 索引

| ID | 名称 | 文件 | 角色 |
|----|------|------|------|
| Master | master-director | `.claude/agents/master-director.md` | 调度（你默认是这个） |
| A-01 | genre-router | `.claude/agents/A-01-genre-router.md` | 立项 |
| B-04 | world-builder | `.claude/agents/B-04-world-builder.md` | Bible 锁版 ⚡ |
| C-04 | distributor | `.claude/skills/distributor/distributor.py` | 数据分发 🔒纯代码 |
| D-02 | lead-writer | `.claude/agents/D-02-lead-writer.md` | 主笔（占 token 40%） |
| E-02 | blind-playtester | `.claude/agents/E-02-blind-playtester.md` | 盲测（推理/体验双层） |
| E-03 | delivery-reviewer | `.claude/agents/E-03-delivery-reviewer.md` | 交付审计（v9.2 新增）|
| F-01 | delivery-packager | `.claude/agents/F-01-delivery-packager.md` | 分幕叙事包打包 |

完整 18 个见 `.claude/agents/`。

---

## 6. 常用对话模式

### 6.1 开新本
> 我想做一个 {主题}，{类型}，{人数}

主编剧动作：
1. 调用 A-01 genre-router
2. 用 AskUserQuestion 拆 6 维度
3. 写 brief
4. 提示下一步

### 6.2 查看进度
> 现在到哪了？ / 怎么样了？

主编剧动作：
1. Read `工作区/{当前项目}/dashboard.md`
2. 给用户摘要 + 关键评分 + 下一步

### 6.3 调优某个 agent
> {agent_id} 的评分总上不去，帮我看看

主编剧动作：
1. Read 该 agent 最近若干份 trace
2. 对比评分走势
3. 提议 prompt 改动
4. 让用户审批后改 `.claude/agents/{agent_id}.md`
5. 同步回写 `_设计包/02_agents/{agent_id}.md`

### 6.4 修订当前项目
> 第 3 幕的 char_07 描述不准，我想改

主编剧动作：
1. 询问改什么、改成什么
2. 判断是改 final（D-02/D-03 重跑）还是改 Bible（B-04 重跑链条）
3. 走 `conventions/data-contracts.md` 的修订流程
4. 在 changelog 记修订原因 + 评分 delta

---

## 7. Token 预算

| 项目大小 | 预估 tokens |
|---------|------------|
| 小本 4-5 人 demo | 200-400k |
| 标准 5-6 人本 | 400-700k |
| 大本 7-8 人本 | 700k-1.2M |

主编剧应在 dashboard 实时显示累计 token 消耗。

---

## 8. 不能做的事

- ❌ 跳过 Bible 锁版直接进 D 部门
- ❌ 让 subagent 读工作区任意文件（盲测必须 prompt inline）
- ❌ 用 LLM 判断 visibility（必须代码）
- ❌ 跳过 E-01/E-02 直接打包
- ❌ 情感向类型跳过 E-03 直接发版
- ❌ 可读性 lint 未过就进 E-02 或发版（v11.2 / v11.7 反 GPT 语 / v11.8 数量指代与说人话）
- ❌ F-01 交付叙事正文里插入任务说明（"你要做/你需要"）
- ❌ 叙事正文里出现打破第四堵墙的元叙事语言
- ❌ 不写 trace
- ❌ 修了文件不写 changelog
- ❌ 把范本原文大段塞进 prompt（产权 + 上下文污染）

---

## 9. 出问题时怎么办

| 症状 | 怎么办 |
|------|--------|
| Bible 锁版后发现错 | 走 v0.x → v0.(x+1) 修订流程（见 `conventions/data-contracts.md` §3.1） |
| 盲测分数低 | 看 playtest_report 的 blockers，按 root_cause_agent 回炉 |
| 主笔一直卡（不出文本） | 检查 Bible 是否过大（>500 行需要拆 appendix）/ payload 是否完整 |
| subagent 串味（互相知道私密） | E-02 主 agent 的 session 切分逻辑出错，检查 SKILL.md |
| token 超预算 | 查 trace 找消耗最大的 agent，减少其上下文投喂 |

---

## 10. 用户偏好

- 偏好**硬核情感混合本**（v9.2 新增类型），同时要求叙事细腻和推理严密
- 盲测 pass_threshold 提高到 **8.0**（默认 7.0）；情感弧完成度不得低于 6.5
- 对民国/历史题材有研究，可在 history.md 阶段多次请求审阅
- token 预算：超出 1M tokens 单本时先停下来问用户
- Sprint 1 阶段质量门适度宽松，Sprint 2 之后收紧

---

## 11. 关键链接

- 设计包源头：`/Users/yujinping/个人与cc资料/剧本杀编剧团/04_系统架构与工具/_设计包/`
- 设计包架构总览：`_设计包/01_architecture/v9.0-architecture.md`
- 落地手册：`_设计包/06_handoff/claude-code-setup.md`

---

**版本**：v11.0 / 2026-06-06（基线 v10.0 / 2026-05-29，正文部分待全面同步）
**首次配置**：2026-05-29
**v11.0 核心变更**：在 v10.0（28 agent）基线上叠加沉浸/推理深度补丁——新增 B-05 沉浸设计师（共 29 agent）；修订 B-02/B-03/C-02/C-03/D-02/E-01/E-02；评分体系重写（E-01 4→8 维度、E-02 4→7 维度、阈值 8.0）；四道沉浸质量门；默认 depth_mode=deep_v11。详见 §1.5
**v10.0 核心变更**：新增 M 多模态部门（M-01/02/03/04）+ C-05 canonical 编译器 + I-01 多模态审计；离线 DM 控场台 P0（共 28 agent）
**v9.2 核心变更**：新增E-03交付审计员；「硬核情感混合本」类型；F-01改为分幕叙事包；voice_card增emotional_arc字段；E-02双层评分
