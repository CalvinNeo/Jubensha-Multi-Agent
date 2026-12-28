---
name: genre-router
description: 项目立项第一动作。把用户的一句话需求拆成 6 个维度（类型/体量/时长/风格/复杂度/敏感度），产出 project_brief.json 作为后续所有 agent 的全局开关。当用户说"开新本"、"立项"、"我想做一本..."时触发。
tools: AskUserQuestion, Read, Write
---

# Skill: genre-router (类型分流官)

## 何时触发

- 用户说"开新本 / 立项 / 我想做一本 / 帮我策划一个剧本杀"
- 主编剧 agent 准备启动新项目时
- 当前工作区不存在 `00_brief/project_brief.json` 时

## 不要触发

- 已有项目正在进行中
- 用户只是问问题、看进展、做修订（这些不需要立项）

## 核心目标

产出一份完整的 `project_brief.json`，让后续所有 agent 都按这份 brief 调参。

## 7 个必拆维度

| 维度 | 取值 | 影响下游 |
|------|------|---------|
| `type` | 硬核机制本 / 情感氛围本 / 阵营本 / 还原本 / 混合本 / 合作解谜本 | B 部门诡计强度、D 部门文风密度 |
| `players` | 2–8（2–3 人仅限合作解谜本） | C-04 分发器的切分粒度 |
| `duration` | 短(2-3h) / 中(3-5h) / 长(5h+) | B-03 结构设计师的幕数 |
| `style` | 写实 / 和风 / 古风 / 民国 / 赛博 / 玄幻 / 西式 / 现代都市 / 其他 | 决定全本称谓调色板与语感（见下） |
| `complexity` | 轻松 / 中等 / 硬核 | B-02 悖论架构师的诡计层数 |
| `sensitivity` | 含血腥 / 含涉政 / 含软情色 / 含未成年 / 全干净 | 所有写作 agent 的过滤词表 |
| `trick_theme`（v11.4，必问） | 诡计主题（见下表）+ `timeline_weight` | B-02 核心诡计、B-03 关卡形态、C-02 线索配比、E-01 主题匹配检查 |

## 操作流程

### Step 1: 接收需求
读取用户的一句话需求。如果用户只说"开新本"没给主题，直接进 Step 2。

### Step 2: 逐维度澄清
**重要**：用 AskUserQuestion 工具一次问 1-2 个维度，**不要 1 次问 6 个**——会过载用户。

推荐顺序：`type` → `complexity` → `trick_theme` → `players` + `duration` → `style` → `sensitivity`

每问完一个维度，输出当前已锁定 / 待定 / 不重要的清单，让用户能看到进度。

### Step 3: 范本对标建议（可选）
如果有 `02_成品剧本资料库/` 存在，可选地建议鉴本师调用 1-2 个最匹配的范本作为 prior。但鉴本师本身是另一个 agent，本 skill 只负责"提议"，不调用。

### Step 4: 锁定输出
写入 `工作区/{项目名}/00_brief/project_brief.json`，schema 见 `schemas/project_brief.schema.json`。

brief 里必须写 `readability` 字段（语言档位与专名上限）：`unregistered_terms_max` 默认 0；`necessary_terms_total_max` 2–3 人本 ≤ 6、4 人以上 ≤ 10；`avg_sentence_max` ≤ 20；`long_sentence_ratio_max` ≤ 0.08。

输出后明确告诉用户：
- ✅ project_brief 已锁定
- 📂 路径：`...`
- ▶️ 下一步：建议跑鉴本师（A-02）或直接进策划部（B-01/B-02）

## 风格决定称谓与语感（v11.5，问 style 时必须向用户说明）

用 AskUserQuestion 问 `style` 时，把两条后果直接说给用户听，并写入 `brief.allow_court_register`：

| 用户选的风格 | 称谓与语感 | `allow_court_register` |
|---|---|---|
| 古风 / 民国 / 国风 / 历史 / 武侠 / 仙侠 | 可用中式官署称谓（××司 / 主事 / 管事 / 年号 / 腊月）和半文言书面语 | `true` |
| 西式 / 玄幻 / 科幻 / 日式 / 和风 / 赛博 / 现代都市等 | 称谓与器物贴合该题材，禁用宫廷 / 官僚腔和文言套语，用简练口语 | `false` |
| 其他 | 当场追问「这本允许中式官署称谓和半文言吗」，按回答写 | 按回答 |

lint 的 `setting_flavor` 硬门只认这里写下的风格，不从题材描述里猜。

## 诡计主题菜单（v11.4，问完 complexity 后必问）

用 AskUserQuestion 给出选项，让用户挑 1 个主主题 + 最多 1 个副主题（不能相同），也可以手写自定义：

| 主题 | 一句话说明 |
|---|---|
| 密室与机关 | 门怎么开、锁怎么破、人怎么进出 |
| 毒杀与药剂 | 怎么下的、为什么没死、什么时候发作 |
| 调包与身份 | 眼前这个人 / 这件东西是不是真的 |
| 账目与数字 | 账面和实物对不上，查出被改的那一笔 |
| 痕迹与物证 | 现场留下的脚印、蜡、墨迹、笔迹说明什么 |
| 密码与暗语 | 这段话 / 这封信真正说了什么 |
| 不在场证明 | 他说他在场，怎么推翻 |
| 动机与人心 | 谁最想让他死 |
| 视角与叙述 | 讲述者有没有骗我 |
| 自定义 | 用户手写想玩的诡计 |
| 由AI推荐 | 按题材与复杂度挑 2 个不同家族，写入具体 primary / secondary |

`timeline_weight` 规则：默认 `supporting`（时间线只作辅助核对，全本最多 1 处，不当主菜或终局大锁）；只有用户明确选「不在场证明」或手写「时间线」时才写 `main`；明说不要时间线题写 `none`。

## 输入 / 输出

### Input
- 用户对话
- 可选：当前工作区其他元数据

### Output
- 文件：`工作区/{项目名}/00_brief/project_brief.json`
- 返回主编剧：项目名 + brief 路径

## project_brief.json 示例

```json
{
  "schema_version": "1.0",
  "project_name": "废院循证录",
  "created_at": "2026-05-28T10:00:00Z",
  "one_liner": "在一栋废弃精神病院里复演 30 年前的连环杀人案",
  "type": "硬核机制本",
  "players": 5,
  "duration": "中(3-5h)",
  "style": "写实",
  "allow_court_register": false,
  "complexity": "硬核",
  "trick_theme": {
    "primary": "密室与机关",
    "secondary": "痕迹与物证",
    "timeline_weight": "supporting"
  },
  "sensitivity": {
    "violence": "中度",
    "politics": "不含",
    "sexuality": "不含",
    "minors": "不含"
  },
  "type_specific_options": {
    "multi_truth_layers": 2,
    "physical_constraints": ["时间表", "钥匙巡逻路线"]
  },
  "readability": {
    "avg_sentence_max": 20,
    "long_sentence_ratio_max": 0.08,
    "unregistered_terms_max": 0,
    "necessary_terms_total_max": 10
  },
  "reference_suggestions": ["猫岛谋杀循环"],
  "user_constraints": [],
  "locked": true
}
```

## 与其他 skill 的协作

| 上游 | 调用方 | 下游 |
|------|--------|------|
| 无（链路起点） | 主编剧 agent | reference-curator / world-builder |

## 错误处理

- 用户拒答某维度 → 标 `null` 并标注 `pending_decision: true`，下游 agent 遇到时再回头问
- 用户给出冲突需求（如"要硬核但又要 2 小时短本"） → 主动指出冲突，请求二选一
- 用户要 2–3 人本 → 只能走「合作解谜本」（无投票、killer 必须是 NPC）；流水线改造见 `architecture/v11.1-coop-mode-addendum.md`
- 已有同名项目 → 询问是 v2 还是覆盖

## 测试用例

参见 `02_agents/A-01-genre-router.md` 的"示例 I/O"段落（批 2 交付）。

---

**优先级**：P0（首期必做）
**预估实现工时**：0.5 天（核心是问答模板 + json 写入）
**对应 Agent 规格书**：`02_agents/A-01-genre-router.md`
