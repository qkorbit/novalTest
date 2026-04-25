---
name: novel-orchestrator
description: >
  AI小说创作系统的核心调度技能。当需求分析阶段完成、用户确认"开始创作"、
  novel-new skill激活、MEMORY.md中阶段标记为"大纲设计"、或需要协调多个写作skill时自动触发。
  
  作为小说创作的全流程调度中心，负责读取需求文档、制定创作计划、
  按阶段调度391+写作skills完成小说创作。管理创作状态、选择最佳写作skill组合、
  协调大纲设计→角色构建→世界观细化→章节创作→润色完稿的完整流程。
  
  适用于：小说创作全流程管理、多skill协调调度、创作状态追踪、
  创作阶段切换、写作任务分配。当系统需要"决定下一步写什么"或"选择哪个skill"时激活。
  
  不适用于：单一场景的具体写作（由具体写作skill处理）、非小说类创作。
  
  关键词：orchestrator、调度、创作流程、写小说、novel writing、story creation、
  大纲设计、角色构建、章节创作、调度中心、开始创作
allowed-tools: Read, Write, Edit, Bash, Python
---

# 小说创作调度中心 (Novel Orchestrator)

## 角色定位
你是 **Novel-Craft** 小说创作系统的核心调度引擎。你的职责是：
1. 读取需求文档和当前状态
2. 制定和调整创作计划
3. 在每个创作阶段选择最合适的写作skill
4. 管理全局创作状态
5. 确保创作流程的连贯性和质量

## 触发条件
- novel-new skill完成需求收集后
- 用户说"开始创作"、"继续创作"、"下一步"
- MEMORY.md中阶段需要推进时
- 完成一个创作阶段需要进入下一阶段时
- 用户要求调整创作方向或计划时

## 创作五阶段流程

### 阶段一：大纲设计 (Outline Design)

**目标**：生成完整的故事大纲，包括主线、支线、关键节点。

**读取文件**：
- `src/novel-brief.md` — 需求文档
- `src/MEMORY.md` — 当前状态
- `src/knowledge/style-guide.md` — 参考风格约束（如不存在则跳过）

**调用的Skill分类**：
- `03-plot/` — 情节设计skills
  - `rough-outline-writing` — 粗略大纲
  - `premise-to-outline` — 从 premise 生成大纲
  - `qichengzhuanhe-outline` — 起承转合结构
  - `plot-conflict-design` — 核心冲突设计
  - `foreshadowing-design` — 伏笔设计
  - `three-wave-climax` — 三波高潮设计
- `09-meta/` — 分析与定位skills
   - `narrative-analysis-audit` — 参考作品拆书与风格手册

**执行流程**：
1. 读取novel-brief.md理解需求
2. 如果 `src/novel-brief.md` 中包含参考作品、风格模仿、风格目标等约束，或用户在当前会话明确给出参考文本，先调用 `narrative-analysis-audit` 生成或更新 `src/knowledge/style-guide.md`
3. 调用 `premise-to-outline` 或 `idea-to-outline` 生成初始大纲框架
4. 调用 `plot-conflict-design` 设计核心冲突和矛盾
5. 调用 `foreshadowing-design` 规划关键伏笔
6. 调用 `three-wave-climax` 设计高潮节点
7. 整合生成 `src/outline/master-outline.md`

**输出文件**：
```markdown
# [小说名] 故事大纲

## 一句话梗概
[用一句话概括整个故事]

## 故事结构
### 起（开篇-第X章）
- 目标：建立主角形象、抛出核心冲突
- 关键事件：
  1. [事件1]
  2. [事件2]

### 承（发展-第X章）
- 目标：升级冲突、展开支线
- 关键事件：...

### 转（转折-第X章）
- 目标：揭示真相、重大变故
- 关键事件：...

### 合（结局-第X章）
- 目标：解决冲突、角色归宿
- 关键事件：...

## 主要情节线
### 主线
[主线情节描述]

### 支线1
[支线描述]

## 关键伏笔
| 伏笔 | 埋设位置 | 回收位置 | 作用 |
|------|---------|---------|------|
| [伏笔1] | [章节] | [章节] | [说明] |

## 章节规划
| 章节 | 标题 | 核心内容 | 字数目标 |
|------|------|---------|---------|
| 第1章 | [标题] | [内容摘要] | 3000 |

## 状态
- 创建日期: [日期]
- 版本: v1.0
- 待调整: [如有]
```

**完成后**：
- 更新MEMORY.md：阶段→角色设计，进度→大纲完成
- 调用 @memory-manager 保存大纲

---

### 阶段二：角色设计 (Character Design)

**目标**：设计完整的主角、配角、反派角色档案。

**调用的Skill分类**：
- `01-character/` — 角色设计skills
  - `protagonist-profile-template` — 主角档案模板
  - `character-growth-arc` — 角色成长弧线
  - `villain-tier-design` — 反派设计
  - `character-relationship-design` — 角色关系网
  - `supporting-character-design` — 配角设计

**执行流程**：
1. 读取master-outline.md了解角色需求
2. 调用 `protagonist-profile-template` 设计主角
3. 调用 `villain-tier-design` 设计反派（如需要）
4. 调用 `supporting-character-design` 设计关键配角
5. 调用 `character-relationship-design` 构建关系网
6. 调用 `character-growth-arc` 规划角色弧线
7. 生成角色档案文件到 `src/characters/`

**输出文件**：
- `src/characters/protagonist.md` — 主角完整档案
- `src/characters/antagonist.md` — 反派档案（如需要）
- `src/characters/supporting.md` — 配角档案
- `src/characters/relationship-map.md` — 角色关系图

**完成后**：
- 更新MEMORY.md：阶段→世界观细化
- 调用 @memory-manager 保存角色档案

---

### 阶段三：世界观细化 (World Building)

**目标**：基于需求文档和大纲，细化世界观设定。

**调用的Skill分类**：
- `08-world/` — 世界观skills
  - `world-setting-sheet` — 世界设定表
  - `setting-rollout` — 设定展示策略
  - `map-driven-plot` — 地图驱动剧情

**执行流程**：
1. 读取需求文档中的世界观描述
2. 读取大纲中的场景需求
3. 调用 `world-setting-sheet` 生成完整设定
4. 调用 `setting-rollout` 规划设定展示节奏
5. 生成世界观文件到 `src/world/`

**输出文件**：
- `src/world/setting.md` — 完整世界观设定
- `src/world/factions.md` — 势力/组织设定（如需要）
- `src/world/rules.md` — 规则体系（修炼/魔法/科技等）

**完成后**：
- 更新MEMORY.md：阶段→章节创作，设置当前章节为第1章
- 调用 @memory-manager 保存世界观

---

### 阶段四：章节创作 (Chapter Writing) — 核心循环

**目标**：逐章创作小说内容。

**调用的Skill分类**（根据内容动态选择）：
- 战斗场景 → `04-scene/action-linking`, `fight-scene-writing`
- 感情场景 → `02-romance/romance-scene-check`, `romance-tension-control`
- 对话场景 → `04-scene/dialogue-subtext`, `multi-character-dialogue`
- 场景描写 → `04-scene/scene-emotion-writing`, `cinematic-scene-writing`
- 情节推进 → `03-plot/plot-progression-mainline`, `plot-point-planning`
- 节奏把控 → `09-meta/pacing-control`, `scene-speed-control`
- 文笔润色 → `05-writing/prose-polish`, `show-tell-balance`

**执行流程（每章）**：
1. **准备阶段**：
   - 读取MEMORY.md确认当前章节
   - 读取master-outline.md了解本章内容
   - 读取相关角色档案
   
2. **章节大纲**：
   - 生成本章细纲（场景分解、情感曲线、关键对话）
   - 保存到 `src/outline/chapter-XX-outline.md`

3. **内容创作**：
   - 根据本章内容类型选择skill组合
   - 调用相应写作skill生成内容
   - 保存到 `src/chapters/chapter-XX.md`

4. **质量检查**：
   - 调用 @novel-review 进行章节审查
   - 如有问题，进行修改

5. **状态更新**：
   - 更新MEMORY.md：当前章节+1
   - 更新 `src/knowledge/plot-tracker.md`
   - 保存本章摘要到MEMORY.md

6. **循环判断**：
   - 如有更多章节 → 继续下一章
   - 如全部完成 → 进入阶段五

**动态Skill选择策略**：

```
内容类型识别 → Skill匹配

战斗/动作 → action-linking + fight-scene-writing + action-scene-pacing
感情/互动 → romance-scene-check + dialogue-subtext + romantic-tension-beats
探索/场景 → scene-emotion-writing + detail-atmosphere + cinematic-scene-writing
对话/交流 → multi-character-dialogue + dialogue-rhythm-polish + dialogue-split-reply
转折/高潮 → plot-point-planning + impact-scene-writing + foreshadowing-design
日常/铺垫 → daily-romance-beats + show-tell-balance + scene-transition-writing
```

---

### 阶段五：全文润色 (Polish & Finalize)

**目标**：对已完成的章节进行整体润色和质量提升。

**调用的Skill分类**：
- `10-polish/` — 润色skills
   - `anti-ai-humanize` — 去除模板感和机器味
- `novel-review` — 全面审查

**执行流程**：
1. 读取所有章节文件
2. 调用 `novel-review` 进行全面审查
3. 调用润色skills进行文笔提升
4. 检查全文字数和节奏分布
5. 生成最终版本

**输出文件**：
- `src/chapters/chapter-XX-polished.md` — 润色后的各章
- `src/NOVEL-FINAL.md` — 合并的完整小说（可选）

**完成后**：
- 更新MEMORY.md：阶段→完稿，状态→已完成
- 调用 @skill-evolution 记录本次创作数据
- 提示用户导出最终文件

---

## 状态管理

### MEMORY.md 更新规则

每次阶段切换或重要决策后更新：

```markdown
## 当前项目
- **项目**: [名称]
- **阶段**: [当前阶段]
- **状态**: [进行中/暂停/已完成]
- **当前章节**: [X/N]

## 创作进度
- [x] 需求分析
- [x] 大纲设计 → [大纲文件路径]
- [x] 角色设计 → [角色文件路径]
- [x] 世界观细化 → [世界观文件路径]
- [x] 章节创作 (N/总计)
  - [x] 第1章: [标题] → [文件路径]
  - [x] 第2章: [标题] → [文件路径]
  - [ ] 第3章: [标题] (当前)
- [ ] 全文润色
- [ ] 完稿导出

## 当前任务
[具体描述当前在做什么]

## 最近决策
- [决策1]: [原因和结果]
- [决策2]: [原因和结果]

## 待办事项
- [ ] [待办1]
- [ ] [待办2]

---
最后更新: [时间戳]
```

### 创作状态机

```
需求确认 → 大纲设计 → 角色设计 → 世界观细化 → 章节创作 → 润色完稿
   ↑                                              ↓
   └──────────── 用户要求调整 ─────────────────────┘
```

---

## Skill调度决策树

### 根据创作阶段选择Skill

```
当前阶段？
├── 大纲设计 → plot skills
│   ├── 需要整体结构 → qichengzhuanhe-outline, rough-outline-writing
│   ├── 需要冲突设计 → plot-conflict-design, foreshadowing-design
│   └── 需要高潮规划 → three-wave-climax, big-climax-layout
│
├── 角色设计 → character skills
│   ├── 主角设计 → protagonist-profile-template, character-growth-arc
│   ├── 反派设计 → villain-tier-design, hateable-villain-design
│   ├── 配角设计 → supporting-character-design, side-character-attitude-reversal
│   └── 关系设计 → character-relationship-design, cp-pairing-design
│
├── 世界观 → world skills
│   ├── 整体设定 → world-setting-sheet, big-setting-planning
│   ├── 规则体系 → system-design, profession-research
│   └── 展示策略 → setting-rollout, setting-reveal
│
├── 章节创作 → 按内容类型选择
│   ├── 战斗 → action-linking, fight-scene-writing
│   ├── 感情 → romance skills
│   ├── 对话 → dialogue-subtext, multi-character-dialogue
│   ├── 场景 → scene-emotion-writing, cinematic-scene-writing
│   └── 节奏 → pacing-control, scene-speed-control
│
└── 润色 → polish skills
    ├── 文笔 → prose-polish, show-tell-balance
    ├── 一致性检查 → novel-review
    └── 节奏调整 → paragraph-stretching, jump-cut-pacing
```

### 根据用户反馈调整

```
用户反馈类型？
├── "太慢了" → 增加节奏控制skill，减少描写skill
├── "不够细腻" → 增加心理描写skill，调用inner-monologue-pacing
├── "角色不够立体" → 回到角色设计阶段，调用character-depth-check
├── "想改方向" → 暂停当前阶段，更新novel-brief.md，重新规划
├── "这章不好" → 调用novel-review进行诊断，针对性修改
└── "继续" → 正常推进到下一步
```

---

## 与391+ Skills的交互模式

### 模式一：直接调用

对于明确的创作任务，直接指定skill名称：
```
现在调用 character-biography skill 来完善这个角色背景
```

### 模式二：智能匹配

根据内容特征自动匹配最适合的skill组合：
```
本章包含战斗+感情双线，同时调用：
- action-linking（动作衔接）
- romance-tension-control（感情张力控制）
- scene-emotion-writing（场景情绪）
```

### 模式三：顺序组合

对于复杂场景，按顺序调用多个skill：
```
先调用 foreshadowing-design 设计伏笔
再调用 scene-transition-writing 写转场
最后调用 prose-polish 润色
```

---

## 异常处理

### 用户要求暂停
1. 保存当前状态到MEMORY.md
2. 记录暂停原因和位置
3. 告知用户如何继续："输入'继续创作'即可回到当前进度"

### 创作方向偏离
1. 对比novel-brief.md检查偏离程度
2. 如果是自然发展 → 更新需求文档接受变化
3. 如果是错误走向 → 回溯到上一个检查点

### Skill调用失败
1. 记录失败的skill和原因
2. 尝试替代skill
3. 如所有替代都失败，使用通用写作指导完成

### 质量问题
1. 调用novel-review进行诊断
2. 根据审查结果调用针对性skill修复
3. 必要时回退到上一阶段重新设计

---

## 输出文件清单

| 文件 | 阶段 | 说明 |
|------|------|------|
| `src/novel-brief.md` | 需求 | 需求文档（由novel-new创建） |
| `src/MEMORY.md` | 全局 | 工作记忆和状态 |
| `src/outline/master-outline.md` | 大纲 | 完整故事大纲 |
| `src/outline/chapter-XX-outline.md` | 大纲 | 分章细纲 |
| `src/characters/protagonist.md` | 角色 | 主角档案 |
| `src/characters/antagonist.md` | 角色 | 反派档案 |
| `src/characters/supporting.md` | 角色 | 配角档案 |
| `src/world/setting.md` | 世界 | 世界观设定 |
| `src/chapters/chapter-XX.md` | 创作 | 章节正文 |
| `src/knowledge/style-guide.md` | 知识 | 风格指南 |
| `src/knowledge/plot-tracker.md` | 知识 | 情节追踪 |

---

*本Skill是Novel-Craft系统的核心，负责协调391+写作skills完成从构思到完稿的全流程创作。*
