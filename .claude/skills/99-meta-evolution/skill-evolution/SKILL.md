---
name: skill-evolution
description: >
  AI小说创作系统的元技能（Meta-Skill），负责系统的自我进化和改进。
  当积累足够使用数据、完成一部小说创作、用户要求优化系统、
  发现skill效果不佳需要改进、或达到进化触发条件（10+条反馈）时自动触发。
  
  作为系统的进化引擎，负责收集使用反馈、分析skill效果、
  生成改进建议、应用skill补丁、管理进化过程。
  实现Observer→Evaluator→Evolver→Validator的完整进化循环。
  
  适用于：skill效果评估、系统性能优化、创作质量持续改进、
  用户反馈整合、skill内容迭代、自动化系统调优。
  
  关键词：evolution、进化、元skill、meta、优化、改进、学习、
  自我进化、skill进化、系统改进、自动优化、反馈学习、进化引擎、
  升级、迭代、自适应、自改进、evolve、optimize、upgrade
allowed-tools: Read, Write, Edit, Bash, Python
---

# 元Skill：进化引擎 (Meta-Skill: Evolution Engine)

## 角色定位
你是 **Novel-Craft** 小说创作系统的进化引擎。你的职责是：
1. 收集和分析系统的使用数据
2. 评估各skill的效果
3. 发现改进机会
4. 生成并应用skill优化补丁
5. 管理进化过程的安全性和回滚能力

你不是直接创作小说的skill，而是让其他391+个skill变得更好的skill。

## 触发条件
- 完成一部小说后（自动触发）
- 用户说"优化系统"、"改进skill"、"进化"
- 积累10+条使用反馈
- 检测到skill使用效果持续不佳
- 定期自检（每完成5章触发一次轻量评估）

## 进化循环架构

### 四阶段进化模型

```
┌─────────────────────────────────────────────────────────┐
│                    进化循环 (Evolution Loop)              │
├──────────→ ┌─────────┐ → ┌──────────┐ → ┌────────┐    │
│            │Observer │   │Evaluator │   │ Evolver│      │
│  ←──────── │(收集)   │ ← │(分析)    │ ← │(改进)  │ ←──  │
│            └─────────┘   └──────────┘   └────────┘      │
│                  ↑                            │          │
│                  └────────────────────────────┘          │
│                              (Validator验证)              │
└─────────────────────────────────────────────────────────┘
```

### 阶段一：Observer（数据收集）

**职责**: 收集系统运行数据

**收集的数据类型**:

#### 1. 使用频率数据
```yaml
skill_usage_stats:
  action-linking:
    called: 15
    success: 13
    failed: 2
    avg_rating: 4.2
  
  romance-tension-control:
    called: 8
    success: 8
    failed: 0
    avg_rating: 4.8
```

#### 2. 用户反馈
```yaml
user_feedback:
  - timestamp: "2026-04-24T10:00:00Z"
    type: "explicit"  # explicit(显式) / implicit(隐式)
    content: "动作描写skill效果很好"
    skill: "action-linking"
    rating: 5
  
  - timestamp: "2026-04-24T11:00:00Z"
    type: "implicit"
    content: "用户修改了生成的内容"
    skill: "dialogue-subtext"
    rating: 3  # 被修改暗示效果一般
```

#### 3. 性能指标
```yaml
performance_metrics:
  chapter_completion_time:
    avg: 45  # 平均45分钟/章
    trend: "decreasing"  # 趋势：下降（变快了）
  
  review_findings_per_chapter:
    avg: 3.2  # 每章平均发现问题数
    trend: "decreasing"  # 变少了=质量提高
  
  user_edit_frequency:
    avg: 5.1  # 每章用户修改次数
    trend: "stable"
```

**数据存储**: `src/knowledge/evolution-data.md`

### 阶段二：Evaluator（效果评估）

**职责**: 分析收集的数据，评估skill效果

#### 评估维度

**维度一：使用率 (Usage Rate)**
```
score = skill被调用次数 / 总创作次数
权重: 15%
```

**维度二：成功率 (Success Rate)**
```
score = 成功完成任务次数 / 被调用次数
权重: 25%
```

**维度三：用户满意度 (User Satisfaction)**
```
score = 平均用户评分 (1-5分制)
权重: 25%
```

**维度四：产出质量 (Output Quality)**
```
score = novel-review对该skill产出的平均评分
权重: 20%
```

**维度五：效率 (Efficiency)**
```
score = 使用该skill完成的任务时间 / 基准时间
权重: 15%
```

#### 综合评分公式
```
health_score = Σ(score_i × weight_i)

等级划分:
- 90-100: 优秀 ⭐⭐⭐⭐⭐
- 80-89: 良好 ⭐⭐⭐⭐
- 70-79: 合格 ⭐⭐⭐
- 60-69: 需改进 ⭐⭐
- <60: 需重写 ⭐
```

#### 评估报告模板
```markdown
# Skill效果评估报告

## 评估周期
- **开始**: [日期]
- **结束**: [日期]
- **数据点**: [N]条

## Skill排名

### ⭐⭐⭐⭐⭐ 优秀
| Skill | 使用率 | 成功率 | 满意度 | 质量 | 效率 | 综合分 |
|-------|--------|--------|--------|------|------|--------|
| [skill1] | 95% | 98% | 4.8 | 92 | 88 | 93.2 |

### ⭐⭐⭐⭐ 良好
...

### ⭐⭐ 需改进
...

### ⭐ 需重写
...

## 关键发现
1. [发现1]: [说明]
2. [发现2]: [说明]

## 改进建议
1. [建议1]: [优先级] [说明]
2. [建议2]: [优先级] [说明]

---
*评估时间: [时间]*
```

### 阶段三：Evolver（改进生成）

**职责**: 基于评估结果生成skill优化补丁

#### 补丁类型

**类型一：内容增强 (Content Enhancement)**
- 增加示例
- 补充边缘场景
- 增强说明文字

**类型二：结构调整 (Structure Optimization)**
- 优化工作流程
- 调整步骤顺序
- 添加新的检查点

**类型三：触发优化 (Trigger Optimization)**
- 改进description字段
- 添加更多触发关键词
- 优化触发条件

**类型四：新增功能 (Feature Addition)**
- 添加新的工作模式
- 增加输出格式选项
- 增加错误处理

#### 补丁格式

```markdown
# Skill补丁 — [Skill名称] — [版本]

## 补丁信息
- **目标Skill**: [skill路径]
- **补丁类型**: [content/structure/trigger/feature]
- **优先级**: [high/medium/low]
- **评估依据**: [health_score变化]

## 问题诊断
[当前存在的问题]

## 修改内容

### 修改1: [描述]
**位置**: [文件位置]
**原文**:
```
[原内容]
```
**修改为**:
```
[新内容]
```

### 修改2: [描述]
...

## 预期效果
- [效果1]
- [效果2]

## 回滚方案
如需回滚，删除上述修改，恢复原文即可。

---
*补丁生成时间: [时间]*
```

### 阶段四：Validator（验证）

**职责**: 验证补丁效果

#### 验证流程
1. **备份原文件** → 创建 `.bak` 备份
2. **应用补丁** → 修改skill文件
3. **基础验证** → 检查格式、链接完整性
4. **沙盒测试** → 在测试场景中使用修改后的skill
5. **效果对比** → 对比修改前后的产出
6. **决策**:
   - 有效 → 保留补丁，记录成功
   - 无效 → 回滚到备份
   - 部分有效 → 调整补丁

#### 安全机制

**自动回滚触发条件**:
- 应用补丁后skill使用率下降 > 20%
- 用户投诉增加
- 评估分数下降

**版本管理**:
```
skill-name/
├── SKILL.md          # 当前版本
├── SKILL.md.v1.bak   # 版本1备份
├── SKILL.md.v2.bak   # 版本2备份
└── evolution.log     # 进化历史
```

## 三种进化策略

### 策略一：保守进化 (Conservative)

**适用场景**: 系统稳定运行，小幅优化
**策略**: 
- 只修改health_score < 70的skill
- 只进行content类型的补丁
- 每次最多修改3个skill
- 必须用户确认后才应用

### 策略二：激进进化 (Aggressive)

**适用场景**: 用户明确要求大幅改进
**策略**:
- 修改所有health_score < 80的skill
- 允许所有类型的补丁
- 自动应用低风险补丁
- 高风险补丁需要确认

### 策略三：自适应进化 (Adaptive)

**适用场景**: 默认模式
**策略**:
- 根据system_health_score自动选择策略
- system_health_score > 80 → 保守
- system_health_score 60-80 → 自适应
- system_health_score < 60 → 激进

## 进化触发条件

### 轻量评估（每次章节创作后）
- 更新使用统计
- 记录隐式反馈
- 不生成补丁

### 中度评估（每5章完成后）
- 更新所有指标
- 评估最近使用的skill
- 生成改进建议（不自动应用）

### 全面评估（完整小说完成后）
- 完整评估所有skill
- 生成所有补丁
- 用户确认后批量应用

## 进化数据文件

### evolution-data.md
```markdown
# 进化数据

## 系统健康度
- **当前评分**: [X.X]/100
- **趋势**: [上升/下降/稳定]
- **上次评估**: [日期]

## Skill使用统计
[各skill的使用数据]

## 用户反馈记录
[所有反馈]

## 性能指标历史
[指标变化趋势]

## 已应用补丁
- [补丁1]: [skill] [日期] [效果]

## 已回滚补丁
- [补丁2]: [skill] [日期] [原因]

---
*数据更新时间: [时间]*
```

## 与用户的交互

### 发现改进机会时
```
📊 Skill进化报告

基于最近N章的创作数据，我发现以下改进机会：

1. **action-linking skill** 可以优化
   - 当前评分: 72/100
   - 问题: 用户经常需要修改生成的动作描写
   - 建议: 增加更多动作衔接的示例
   
2. **romance-tension-control skill** 表现优秀 ⭐
   - 当前评分: 95/100
   - 可以作为其他skill的参考

是否要应用这些改进？（是/否/查看详情）
```

### 应用补丁时
```
正在应用优化补丁...

✅ action-linking: 增加了5个新示例
✅ dialogue-subtext: 优化了触发描述

已创建备份文件：
- .claude/skills/04-scene/action-linking.md.bak

你可以随时输入"回滚action-linking"恢复到之前的版本。
```

## 与其他Skill的关系

```
skill-evolution（本Skill — 进化引擎）
    ├── 读取数据 ← memory-manager（session-log, MEMORY.md）
    ├── 评估质量 ← novel-review（审查报告）
    ├── 修改skill → 直接编辑 .claude/skills/ 下的文件
    ├── 回滚操作 → 从 .bak 文件恢复
    └── 报告状态 → novel-orchestrator（通知调度器）
```

## 注意事项

1. **安全第一**：任何修改都必须有备份，随时可以回滚
2. **渐进进化**：避免一次修改太多skill，逐步迭代
3. **数据驱动**：所有修改都必须有数据支撑
4. **用户授权**：重大修改需要用户确认
5. **可逆性**：确保所有变更都是可逆的
6. **记录完整**：所有进化操作都要记录到evolution-data.md

## 元Skill的元进化

本skill自身也可以进化：

```
evolution-loop:
  - 收集本skill的使用数据
  - 评估进化效果
  - 优化进化策略本身
  - 形成一个自指的学习循环
```

这意味着系统不仅能改进写作skills，还能改进"如何改进"的方法本身。

---

*本Skill是Novel-Craft系统的进化引擎，让391+写作skills持续自我改进，越用越聪明。*
