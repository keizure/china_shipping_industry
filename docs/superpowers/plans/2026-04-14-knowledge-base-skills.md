# 知识库自动更新 Skill 实现计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 在项目内创建三个 Claude Code 自定义命令（`/note-deep`、`/note-data`、`/note-foundation`），让用户可以通过自然语言指令自动化更新中国航运行业知识库。

**Architecture:** 三个独立的 markdown 文件放置于 `.claude/commands/`，每个文件是一个 Claude Code slash command 的完整执行指令。命令采用"AI 框架 + 网络搜索"混合策略，执行完成后自动更新 README.md 和 CHANGELOG.md，但不自动 commit。

**Tech Stack:** Claude Code slash commands（`.claude/commands/*.md`），`$ARGUMENTS` 变量接收用户输入，命令内可使用所有 Claude Code 工具（Glob、Grep、Read、Write、Edit、Bash、WebSearch）。

---

### Task 1: 创建命令目录

**Files:**
- Create: `.claude/commands/`（目录）

- [ ] **Step 1: 创建目录**

```bash
mkdir -p .claude/commands
```

Expected: 目录创建成功，无输出

- [ ] **Step 2: 验证目录存在**

```bash
ls -la .claude/
```

Expected: 输出包含 `commands` 目录

- [ ] **Step 3: Commit**

```bash
git add .claude/
git commit -m "chore: 创建 Claude Code 自定义命令目录"
```

---

### Task 2: 创建 `note-deep` 命令

**Files:**
- Create: `.claude/commands/note-deep.md`

- [ ] **Step 1: 创建文件**

创建 `.claude/commands/note-deep.md`，内容如下：

```markdown
你正在更新位于当前目录的中国船运行业知识库。

用户请求：$ARGUMENTS

请按以下步骤执行，不要跳过任何步骤：

## 第一步：解析研究主题

从用户请求中提取核心研究主题（例如："深度研究船东" → 主题：船东/Ship Owners）。

确定输出文件名：使用英文小写下划线格式（例如：ship_owners.md）。纯中文主题取最贴近的英文词，无明显对应时使用拼音。

## 第二步：检查已有内容

使用 Glob 列出 `01_deep_dives/` 目录下的所有文件。
- 如果存在相关文件：读取该文件，记录已有章节和数据，识别空白/过时部分。
- 如果不存在相关文件：准备创建新文件。

## 第三步：读取信息源清单

读取 `02_data/sources.md`，了解官方信息源的地址和可信度分级：
- 第一级：中国官方机构（CANSI、上海航交所、交通运输部）
- 第二级：国际权威机构（IMO、UNCTAD、Baltic Exchange）
- 第三级：专业行业媒体（克拉克森、Alphaliner、Lloyd's List）

## 第四步：构建研究框架

用你对中国航运行业的知识，为该主题构建分析框架。框架应涵盖：

1. 市场格局（规模、国企 vs 民营比例）
2. 主要企业/参与者
3. 运营经济学（收入来源、成本结构、盈利逻辑）
4. 行业挑战与压力
5. 趋势与展望

如果已有现有文件，框架只需覆盖缺失或需要更新的部分。

## 第五步：网络搜索补充数据

针对框架中的数据点做定向搜索。搜索建议：
- "[主题] 中国 2024 2025 市场规模"
- "[主题] 行业数据 最新"
- 主要企业名称 + 最新动态

按可信度过滤搜索结果，优先使用第一、二级来源的数据。每条数据标注来源。

## 第六步：写入文件

**新文件**：创建 `01_deep_dives/[文件名].md`

文件头部格式：
```
# [主题名称]研究

> 数据截止：[当前日期] | 来源：[主要来源列表]
```

**已有文件**：只更新空白章节和过时数据，保留现有分析内容不变。

不得修改 `03_analysis/` 目录下的任何文件。

## 第七步：更新 README.md

读取 `README.md`。

**新文件**：在"你想找什么？"区域添加一个问题导向的导航条目，格式：
```
**想了解[主题]（[关键词]……）？**
→ [01_deep_dives/文件名.md](01_deep_dives/文件名.md)
```

同时在"知识库结构"代码块中的 `01_deep_dives/` 区域添加一行文件说明（格式参照已有条目）。

**已有文件**：无需修改 README.md。

## 第八步：更新 CHANGELOG.md

读取 `CHANGELOG.md`，在第一个 `---` 分隔线之后插入新记录：

```
## [今日日期] | 深度研究新增

**来源**：[主要数据来源]
**更新内容**：新增 [主题] 专题研究（`01_deep_dives/[文件名].md`），涵盖[简述主要章节]
**认知变化**（如有）：[如有重要新发现则填写，否则省略此行]

---
```

## 第九步：暂存变更

执行：

```bash
git add 01_deep_dives/ README.md CHANGELOG.md
```

**不要 commit**，等待用户审查后手动提交。

## 完成后汇报

告诉用户：
1. 创建/更新了哪个文件，包含哪些主要章节
2. 搜索了哪些来源，哪些来源成功访问
3. 已暂存哪些文件，提示用户审查后执行 `git commit`
```

- [ ] **Step 2: 验证文件内容完整**

```bash
wc -l .claude/commands/note-deep.md
```

Expected: 输出行数 > 60

- [ ] **Step 3: Commit**

```bash
git add .claude/commands/note-deep.md
git commit -m "feat: 添加 /note-deep 命令（专题深度研究）"
```

---

### Task 3: 创建 `note-data` 命令

**Files:**
- Create: `.claude/commands/note-data.md`

- [ ] **Step 1: 创建文件**

创建 `.claude/commands/note-data.md`，内容如下：

```markdown
你正在更新位于当前目录的中国船运行业知识库的数据层。

用户请求：$ARGUMENTS

请按以下步骤执行：

## 第一步：确定更新目标

根据用户请求判断需要更新的文件：
- 包含"指数"、"运价"、"SCFI"、"CCFI"、"BDI" → 更新 `02_data/market_indices.md`
- 包含"船队"、"产能"、"完工"、"订单"、"统计" → 更新 `02_data/fleet_stats.md`
- 无明确指定，或包含"全部"、"所有" → 两个文件都更新

## 第二步：读取信息源清单

读取 `02_data/sources.md`，获取官方来源的具体 URL 和访问状态。

## 第三步：读取现有数据文件

读取目标文件，记录：
- 当前数据的截止日期
- 现有数据点的具体数值
- 历史参照值（峰值、谷值、正常区间）

## 第四步：访问官方来源获取最新数据

对于 market_indices.md：
通过 WebSearch 搜索最新数值，推荐搜索词：
- "SCFI 最新 [当前月份年份]"
- "上海出口集装箱运价指数 最新"
- "BDI Baltic Dry Index 最新"

对于 fleet_stats.md：
通过 WebSearch 搜索 CANSI 最新月报，推荐搜索词：
- "中国船舶工业行业协会 [当前年份] 月度统计"
- "CANSI 造船完工量 [当前年份]"

## 第五步：更新数据文件

替换过时数据，格式要求：
- 保留上一期数值作为对比基准（括注"上期"或"前值"）
- 标注与历史峰值/谷值的关系
- 更新文件头部的"数据截止日期"字段
- 每条数据标注来源

## 第六步：更新 README.md

读取 `README.md`，更新"关键数字速查"表格中的相关数值（SCFI、船队规模、市场份额等），并更新时间列。

## 第七步：更新 CHANGELOG.md

在 `CHANGELOG.md` 第一个 `---` 分隔线之后插入：

```
## [今日日期] | 数据更新

**来源**：[数据来源名称和 URL]
**更新内容**：更新 [指数名称/数据类型]，数据截至 [数据日期]
**认知变化**（如有）：[若指数变化显著可备注市场信号]

---
```

## 第八步：暂存变更

```bash
git add 02_data/ README.md CHANGELOG.md
```

不要 commit，等待用户审查。

## 完成后汇报

1. 更新了哪些数据，新旧数值对比
2. 数据来自哪些来源（注明是否为官方源）
3. 已暂存变更，请用户审查后 commit
```

- [ ] **Step 2: 验证文件内容完整**

```bash
wc -l .claude/commands/note-data.md
```

Expected: 输出行数 > 50

- [ ] **Step 3: Commit**

```bash
git add .claude/commands/note-data.md
git commit -m "feat: 添加 /note-data 命令（市场数据更新）"
```

---

### Task 4: 创建 `note-foundation` 命令

**Files:**
- Create: `.claude/commands/note-foundation.md`

- [ ] **Step 1: 创建文件**

创建 `.claude/commands/note-foundation.md`，内容如下：

```markdown
你正在更新位于当前目录的中国船运行业知识库的基础知识层。

用户请求：$ARGUMENTS

请按以下步骤执行：

## 第一步：确定更新目标文件

根据用户请求判断：
- 包含"术语"、"词汇"、"定义"、"名词" → `00_foundation/glossary.md`
- 包含公司名、企业、"关键玩家"、"主要企业" → `00_foundation/key_players.md`
- 包含"行业"、"概览"、"产业链"、"监管" → `00_foundation/industry_overview.md`
- 无法判断时：询问用户"请问你想更新术语词典、企业信息，还是行业概览？"

## 第二步：读取目标文件

完整读取目标文件，理解现有结构、分类方式和写作风格。

同时读取 `02_data/sources.md` 获取可信度分级标准。

## 第三步：确定插入位置

**glossary.md**：新术语按现有分类体系归类，在同类中按首字母/拼音顺序插入。

**key_players.md**：按企业类别（船东/造船厂/修船等）找到对应区域。如果是更新现有条目，定位到该条目。

**industry_overview.md**：找到最相关的章节，在适当位置补充内容。

## 第四步：研究新内容

通过 WebSearch 验证要添加的内容：
- 术语：确认定义准确，是否有行业通用计算公式
- 公司信息：搜索公司最新规模数据、近期重要动态
- 行业内容：搜索官方报告或权威媒体信息

按 sources.md 的可信度标准过滤信息，优先使用官方机构来源。

## 第五步：精准插入内容

按照目标文件现有的格式规范写入：
- 不改动已有内容的结构和顺序
- 新内容的排版、措辞风格与周边内容保持一致
- 数据点标注来源

**绝对不修改 `03_analysis/` 目录下的任何文件。**

## 第六步：更新 CHANGELOG.md

在 `CHANGELOG.md` 第一个 `---` 分隔线之后插入：

```
## [今日日期] | 基础知识更新

**来源**：[来源名称]
**更新内容**：在 `[目标文件]` 中[新增/更新] [具体内容描述]
**认知变化**（如有）：

---
```

## 第七步：暂存变更

```bash
git add 00_foundation/ CHANGELOG.md
```

不要 commit，等待用户审查。

## 完成后汇报

1. 在哪个文件的哪个位置新增/更新了什么内容
2. 核实数据的来源
3. 已暂存变更，请用户审查后 commit
```

- [ ] **Step 2: 验证文件内容完整**

```bash
wc -l .claude/commands/note-foundation.md
```

Expected: 输出行数 > 50

- [ ] **Step 3: Commit**

```bash
git add .claude/commands/note-foundation.md
git commit -m "feat: 添加 /note-foundation 命令（基础知识维护）"
```

---

### Task 5: 冒烟测试 — 验证命令可被识别

**Files:**
- Read: `.claude/commands/note-deep.md`
- Read: `.claude/commands/note-data.md`
- Read: `.claude/commands/note-foundation.md`

- [ ] **Step 1: 确认三个文件全部存在**

```bash
ls -la .claude/commands/
```

Expected: 输出包含 `note-deep.md`、`note-data.md`、`note-foundation.md` 三个文件

- [ ] **Step 2: 确认文件非空**

```bash
wc -l .claude/commands/*.md
```

Expected: 每个文件均超过 50 行

- [ ] **Step 3: 确认 $ARGUMENTS 占位符存在于所有文件**

```bash
grep -l '\$ARGUMENTS' .claude/commands/*.md
```

Expected: 输出三个文件路径

- [ ] **Step 4: 手动测试 note-deep**

在 Claude Code 中执行：
```
/note-deep 深度研究中国船东群体
```

验收标准：
- 在 `01_deep_dives/` 生成 `ship_owners.md` 或类似文件
- 文件包含至少 5 个章节
- README.md 新增了船东相关导航条目
- CHANGELOG.md 新增了一条更新记录
- `git status` 显示文件已暂存但未 commit

- [ ] **Step 5: 最终 Commit**

```bash
git add .
git commit -m "chore: 完成知识库自动更新 skill 实现"
```
