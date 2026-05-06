# LLM Wiki 模式升级实现计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 将知识库从"按层写入"升级为完整 LLM Wiki 闭环，新增摄入（ingest）、RSS 订阅检查（check-feeds）、查询（query）、健康检查（lint）四个命令，并迁移 sources 目录。

**Architecture:** 所有新功能以 Claude Code 自定义命令（`.claude/commands/*.md`）实现，不涉及可执行代码。新增 `sources/`（来源管理）、`raw/`（原始资料）、`index.md`（LLM 导航）、`log.md`（操作日志）四个基础设施层，与现有 wiki 层完全分离。

**Tech Stack:** Claude Code 自定义命令（Markdown）、OPML（RSS 订阅格式）、git

---

## 文件变更清单

| 操作 | 路径 |
|---|---|
| **迁移** | `02_data/sources.md` → `sources/sources.md` |
| **新增** | `sources/feeds.opml` |
| **新增** | `log.md` |
| **新增** | `index.md` |
| **新增** | `raw/articles/.gitkeep` |
| **新增** | `raw/reports/.gitkeep` |
| **新增** | `raw/notes/.gitkeep` |
| **修改** | `.claude/commands/note-foundation.md` |
| **修改** | `.claude/commands/note-deep.md` |
| **修改** | `.claude/commands/note-data.md` |
| **新增** | `.claude/commands/note-ingest.md` |
| **新增** | `.claude/commands/note-check-feeds.md` |
| **新增** | `.claude/commands/note-query.md` |
| **新增** | `.claude/commands/note-lint.md` |

---

## Task 1: 迁移 sources/ 目录

**Files:**
- Migrate: `02_data/sources.md` → `sources/sources.md`
- Create: `sources/feeds.opml`

- [ ] **Step 1: 用 git mv 迁移 sources.md**

```bash
mkdir sources
git mv 02_data/sources.md sources/sources.md
```

预期输出：无报错，`git status` 显示 `renamed: 02_data/sources.md -> sources/sources.md`

- [ ] **Step 2: 确认迁移成功**

```bash
ls sources/
```

预期输出：`sources.md`

- [ ] **Step 3: 创建 sources/feeds.opml**

写入以下内容到 `sources/feeds.opml`：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<opml version="2.0">
  <head>
    <title>中国船运行业知识库订阅源</title>
    <dateCreated>2026-05-06</dateCreated>
  </head>
  <body>
    <outline text="国际航运媒体" title="国际航运媒体">
      <outline type="rss"
        text="TradeWinds"
        title="TradeWinds"
        xmlUrl="https://www.tradewindsnews.com/rss"
        htmlUrl="https://www.tradewindsnews.com"/>
      <outline type="rss"
        text="Splash247"
        title="Splash247"
        xmlUrl="https://splash247.com/feed/"
        htmlUrl="https://splash247.com"/>
      <outline type="rss"
        text="Lloyd's List"
        title="Lloyd's List"
        xmlUrl="https://www.lloydslist.com/feed"
        htmlUrl="https://www.lloydslist.com"/>
    </outline>
    <outline text="行业分析机构" title="行业分析机构">
      <outline type="rss"
        text="BIMCO Market Analysis"
        title="BIMCO Market Analysis"
        xmlUrl="https://www.bimco.org/rss/news"
        htmlUrl="https://www.bimco.org/news/market-analysis"/>
    </outline>
    <outline text="中文媒体" title="中文媒体">
      <!-- 中文 RSS 源待补充：航运界、中华航运网等，请在 RSS 阅读器中验证后添加 -->
    </outline>
  </body>
</opml>
```

- [ ] **Step 4: 提交**

```bash
git add sources/
git commit -m "refactor: 迁移 sources.md 至 sources/ 目录，新增 feeds.opml 订阅清单"
```

---

## Task 2: 创建基础设施文件（raw/、log.md）

**Files:**
- Create: `raw/articles/.gitkeep`
- Create: `raw/reports/.gitkeep`
- Create: `raw/notes/.gitkeep`
- Create: `log.md`

- [ ] **Step 1: 创建 raw/ 目录结构**

```bash
mkdir -p raw/articles raw/reports raw/notes
touch raw/articles/.gitkeep raw/reports/.gitkeep raw/notes/.gitkeep
```

- [ ] **Step 2: 创建 log.md**

写入以下内容到 `log.md`：

```markdown
# 操作日志

> 追加专用 | 不可手动编辑 | 支持 grep 解析
>
> 格式：`## [YYYY-MM-DD] <操作> | <描述>`
>
> 操作类型：ingest / check-feeds / query / lint / note-deep / note-data / note-foundation

```

- [ ] **Step 3: 提交**

```bash
git add raw/ log.md
git commit -m "feat: 新增 raw/ 原始资料目录和 log.md 操作日志"
```

---

## Task 3: 创建 index.md（LLM 导航索引）

**Files:**
- Create: `index.md`

- [ ] **Step 1: 依次读取所有 wiki 页面，提取摘要**

按顺序读取以下文件，为每个文件提取一句话摘要（≤30字）：

```
00_foundation/industry_overview.md
00_foundation/glossary.md
00_foundation/key_players.md
01_deep_dives/shipbuilding.md
01_deep_dives/ship_finance.md
01_deep_dives/green_shipping.md
01_deep_dives/jiangsu_shipyards.md
01_deep_dives/jiangsu_shipowners.md
01_deep_dives/ship_owners.md
01_deep_dives/vlcc_rate_dynamics.md
02_data/market_indices.md
02_data/fleet_stats.md
03_analysis/my_notes.md
03_analysis/reading_log.md
03_analysis/stock.md
```

- [ ] **Step 2: 写入 index.md**

根据读取结果，用以下格式写入 `index.md`（用实际摘要替换方括号内容，用文件实际最后修改日期替换日期）：

```markdown
# Wiki 索引

> LLM 导航专用 | 每次 ingest/lint 后自动更新 | 最后更新：2026-05-06

## 基础层（00_foundation）

| 页面 | 摘要 | 最后更新 |
|---|---|---|
| [industry_overview.md](00_foundation/industry_overview.md) | [从文件读取的一句话摘要] | [YYYY-MM-DD] |
| [glossary.md](00_foundation/glossary.md) | [从文件读取的一句话摘要] | [YYYY-MM-DD] |
| [key_players.md](00_foundation/key_players.md) | [从文件读取的一句话摘要] | [YYYY-MM-DD] |

## 深度研究层（01_deep_dives）

| 页面 | 摘要 | 最后更新 |
|---|---|---|
| [shipbuilding.md](01_deep_dives/shipbuilding.md) | [从文件读取的一句话摘要] | [YYYY-MM-DD] |
| [ship_finance.md](01_deep_dives/ship_finance.md) | [从文件读取的一句话摘要] | [YYYY-MM-DD] |
| [green_shipping.md](01_deep_dives/green_shipping.md) | [从文件读取的一句话摘要] | [YYYY-MM-DD] |
| [jiangsu_shipyards.md](01_deep_dives/jiangsu_shipyards.md) | [从文件读取的一句话摘要] | [YYYY-MM-DD] |
| [jiangsu_shipowners.md](01_deep_dives/jiangsu_shipowners.md) | [从文件读取的一句话摘要] | [YYYY-MM-DD] |
| [ship_owners.md](01_deep_dives/ship_owners.md) | [从文件读取的一句话摘要] | [YYYY-MM-DD] |
| [vlcc_rate_dynamics.md](01_deep_dives/vlcc_rate_dynamics.md) | [从文件读取的一句话摘要] | [YYYY-MM-DD] |

## 数据层（02_data）

| 页面 | 摘要 | 最后更新 |
|---|---|---|
| [market_indices.md](02_data/market_indices.md) | [从文件读取的一句话摘要] | [YYYY-MM-DD] |
| [fleet_stats.md](02_data/fleet_stats.md) | [从文件读取的一句话摘要] | [YYYY-MM-DD] |

## 分析层（03_analysis）

| 页面 | 摘要 | 最后更新 |
|---|---|---|
| [my_notes.md](03_analysis/my_notes.md) | [从文件读取的一句话摘要] | [YYYY-MM-DD] |
| [reading_log.md](03_analysis/reading_log.md) | [从文件读取的一句话摘要] | [YYYY-MM-DD] |
| [stock.md](03_analysis/stock.md) | [从文件读取的一句话摘要] | [YYYY-MM-DD] |
```

- [ ] **Step 3: 提交**

```bash
git add index.md
git commit -m "feat: 新增 index.md LLM 导航索引，覆盖现有 15 个 wiki 页面"
```

---

## Task 4: 更新三个现有命令

**Files:**
- Modify: `.claude/commands/note-foundation.md`
- Modify: `.claude/commands/note-deep.md`
- Modify: `.claude/commands/note-data.md`

### note-foundation.md

- [ ] **Step 1: 修改 sources 路径**

将第 19 行的：
```
同时读取 `02_data/sources.md` 获取可信度分级标准：
```
替换为：
```
同时读取 `sources/sources.md` 获取可信度分级标准：
```

将第 39 行的：
```
按 sources.md 的可信度标准过滤，优先使用第一、二级来源。
```
替换为：
```
按 `sources/sources.md` 的可信度标准过滤，优先使用第一、二级来源。
```

- [ ] **Step 2: 在"第七步：暂存变更"之前插入两个新步骤**

在现有"## 第六步：更新 CHANGELOG.md"之后、"## 第七步：暂存变更"之前，插入：

```markdown
## 第六点五步：追加 log.md

在 `log.md` 末尾追加一行：

```
## [今日日期，格式 YYYY-MM-DD] note-foundation | 更新 [目标文件名]：[操作描述]
```

## 第六点七步：更新 index.md（仅当修改了已有页面时）

读取 `index.md`，找到本次修改的页面对应行，将"最后更新"列改为今日日期。
```

- [ ] **Step 3: 修改第七步 git add 命令**

将：
```bash
git add 00_foundation/ CHANGELOG.md
```
替换为：
```bash
git add 00_foundation/ CHANGELOG.md log.md index.md
```

### note-deep.md

- [ ] **Step 4: 修改 sources 路径**

将第 22 行的：
```
读取 `02_data/sources.md`，了解官方信息源的地址和可信度分级：
```
替换为：
```
读取 `sources/sources.md`，了解官方信息源的地址和可信度分级：
```

- [ ] **Step 5: 在"第八步：更新 CHANGELOG.md"之后、"第九步：暂存变更"之前插入两个新步骤**

插入：

```markdown
## 第八点五步：追加 log.md

在 `log.md` 末尾追加一行：

```
## [今日日期，格式 YYYY-MM-DD] note-deep | 新增/更新 [文件名]
```

## 第八点七步：更新 index.md

**新文件**：在 `index.md` 的"深度研究层（01_deep_dives）"表格末尾添加一行：
```
| [文件名.md](01_deep_dives/文件名.md) | [一句话摘要] | [今日日期] |
```

**已有文件**：将 `index.md` 中该页面对应行的"最后更新"列改为今日日期。
```

- [ ] **Step 6: 修改第九步 git add 命令**

将：
```bash
git add 01_deep_dives/ README.md CHANGELOG.md
```
替换为：
```bash
git add 01_deep_dives/ README.md CHANGELOG.md log.md index.md
```

### note-data.md

- [ ] **Step 7: 修改 sources 路径**

将第 16 行的：
```
读取 `02_data/sources.md`，获取官方来源的具体 URL 和访问状态。
```
替换为：
```
读取 `sources/sources.md`，获取官方来源的具体 URL 和访问状态。
```

- [ ] **Step 8: 在"第七步：更新 CHANGELOG.md"之后、"第八步：暂存变更"之前插入两个新步骤**

插入：

```markdown
## 第七点五步：追加 log.md

在 `log.md` 末尾追加一行：

```
## [今日日期，格式 YYYY-MM-DD] note-data | 更新 [指数名称/数据类型]，数据截至 [数据日期]
```

## 第七点七步：更新 index.md

将 `index.md` 中本次更新的数据页面对应行的"最后更新"列改为今日日期。
```

- [ ] **Step 9: 修改第八步 git add 命令**

将：
```bash
git add 02_data/ README.md CHANGELOG.md
```
替换为：
```bash
git add 02_data/ README.md CHANGELOG.md log.md index.md
```

- [ ] **Step 10: 提交所有命令修改**

```bash
git add .claude/commands/note-foundation.md .claude/commands/note-deep.md .claude/commands/note-data.md
git commit -m "feat: 更新现有命令，迁移 sources 路径，新增 log.md 和 index.md 维护步骤"
```

---

## Task 5: 创建 note-ingest 命令

**Files:**
- Create: `.claude/commands/note-ingest.md`

- [ ] **Step 1: 写入命令文件**

写入以下内容到 `.claude/commands/note-ingest.md`：

```markdown
你正在将一条新资料摄入到中国船运行业知识库。

用户请求：$ARGUMENTS

请按以下步骤执行：

## 第一步：判断来源类型

从 $ARGUMENTS 中识别来源：
- URL（以 http:// 或 https:// 开头）→ 用 mcp__webfetch__web_fetch 抓取全文
- 文件路径（如 raw/reports/xxx.pdf）→ 用 Read 工具读取
- 无参数或粘贴内容 → 直接使用用户在对话中提供的内容

## 第二步：判断资料重要程度

读取内容后评估：

**自动模式**（直接处理）：普通文章（≤5000字）、博客、新闻动态

**确认模式**（先汇报再执行）：重要资料（>5000字 / 年报 / 完整行业报告）

确认模式格式：
```
读到了：
1. [要点1]
2. [要点2]
3. [要点3]

准备更新：
- [页面1]：[说明]
- [页面2]：[说明]

是否继续？
```
等用户确认后再执行写入。

## 第三步：保存到 raw/ 目录

在 raw/ 对应子目录保存来源摘要（只增不改不删）：
- 网页文章 → `raw/articles/[文章标题英文小写下划线].md`
- PDF/报告 → `raw/reports/[机构_年份].md`
- 个人笔记 → `raw/notes/[YYYY-MM-DD].md`

文件格式：
```
# [标题]

> 来源：[URL 或文件路径] | 摄入日期：[YYYY-MM-DD]

[核心内容摘要，500-1000字，保留关键数据点]
```

## 第四步：读取可信度标准

读取 `sources/sources.md`，了解可信度分级，过滤低可信度信息。

## 第五步：更新 Wiki 相关页面

读取 `index.md`，找到与资料相关的页面（预计 1-5 个），依次更新：
- 补充新数据点（行内标注来源和日期）
- 添加新知识（与已有内容不重复）
- 标注矛盾观点（不删除现有内容，加注"另见"）

**绝对不修改 `03_analysis/` 目录下的任何文件。**

## 第六步：更新 index.md

如新增了 wiki 页面，在 `index.md` 对应分类的表格末尾添加一行：
```
| [文件名.md](路径/文件名.md) | [一句话摘要] | [今日日期] |
```

如修改了已有页面，将对应行的"最后更新"列改为今日日期。

## 第七步：更新 CHANGELOG.md

在文件顶部第一条 `## YYYY-MM-DD` 日期记录之前插入：

```
## [今日日期] | 资料摄入

**来源**：[来源标题和 URL/路径]
**更新内容**：[简述更新了哪些 wiki 页面及内容]

---
```

## 第八步：追加 log.md

在 `log.md` 末尾追加一行：
```
## [YYYY-MM-DD] ingest | [来源标题（≤30字）]
```

## 第九步：暂存变更

```bash
git add raw/ 00_foundation/ 01_deep_dives/ 02_data/ index.md CHANGELOG.md log.md
```

不要 commit，等待用户审查。

## 完成后汇报

1. 保存到 raw/ 的文件路径
2. 更新了哪些 wiki 页面及具体内容
3. 已暂存变更，请用户审查后 commit
```

- [ ] **Step 2: 提交**

```bash
git add .claude/commands/note-ingest.md
git commit -m "feat: 新增 note-ingest 命令，支持 URL/文件/粘贴三种来源摄入"
```

---

## Task 6: 创建 note-check-feeds 命令

**Files:**
- Create: `.claude/commands/note-check-feeds.md`

- [ ] **Step 1: 写入命令文件**

写入以下内容到 `.claude/commands/note-check-feeds.md`：

```markdown
你正在检查中国船运行业知识库的 RSS 订阅源，获取近期新内容。

用户请求：$ARGUMENTS（可选参数：--days N，默认 7 天）

请按以下步骤执行：

## 第一步：读取 OPML 订阅列表

读取 `sources/feeds.opml`，提取所有 `<outline>` 元素中的 `xmlUrl` 属性值，得到 feed URL 列表。忽略注释行和无 xmlUrl 的分组节点。

## 第二步：读取已摄入记录

读取 `log.md`，提取所有 `## [日期] ingest |` 行中的来源标题，用于后续去重。

## 第三步：抓取各 Feed 内容

对每个 feed URL，用 mcp__webfetch__web_fetch 抓取内容，解析最近 N 天的条目：
- 从 `<item>` 或 `<entry>` 元素中提取：标题（title）、链接（link）、发布日期（pubDate 或 published）、摘要（description，取前200字）
- 如 feed 返回错误或超时，记录"[来源名] 抓取失败"，跳过继续处理下一个

跳过在 log.md 中已有 ingest 记录（URL 完全匹配）的条目。

## 第四步：评估相关度，分三级

对每个未摄入条目，结合标题和摘要判断：

**高相关**：明确涉及中国船运/造船/运价/相关企业（中远海运、招商轮船、扬子江船业、COSCO、VLCC、SCFI、BDI、手持订单、造船完工量等）

**可能相关**：周边领域（全球航运趋势、能源价格、国际贸易政策、绿色航运/脱碳、航运融资等）

**无关**：与航运领域无关，静默过滤，不展示

## 第五步：分级呈现并请用户选择

输出格式（序号全局连续）：

```
## 📥 新条目 [今日日期] — 来自 X 个 feed，共 N 条（已过滤无关 K 条）

### 高相关（M 条）—— 默认全选
1. [标题](url) — 来源名 · YYYY-MM-DD
   > 摘要一句话（≤50字）
2. [标题](url) — 来源名 · YYYY-MM-DD
   > 摘要一句话

→ 直接回车 = 全部摄入 | 输入 "x1 x3" = 排除这几条 | "n" = 全部跳过

### 可能相关（P 条）—— 默认跳过
3. [标题](url) — 来源名 · YYYY-MM-DD
   > 摘要一句话
4. ...

→ 直接回车 = 全部跳过 | 输入序号（如 "3 5"）= 摄入这几条
```

等待用户回复两次（高相关一次，可能相关一次）。

## 第六步：处理用户选择

根据用户回复，收集需要摄入的 URL 列表：
- 高相关：默认全选；如用户输入 "x2 x4"，从列表中移除序号 2 和 4；如用户输入 "n"，全部跳过
- 可能相关：默认跳过；如用户输入 "3 5"，将序号 3 和 5 加入摄入列表

对每条选中的 URL，依次执行 note-ingest 的完整流程（第一步到第九步），将 URL 作为来源参数。

## 第七步：追加 log.md

在 `log.md` 末尾追加一行：
```
## [YYYY-MM-DD] check-feeds | 检查 X 个 feed，发现 N 条新内容，摄入 M 条
```

## 完成后汇报

1. 各 feed 的检查结果（成功/失败、发现几条新内容）
2. 用户选择摄入了哪几篇，已更新哪些 wiki 页面
3. 如有变更，已暂存，请用户审查后 commit
```

- [ ] **Step 2: 提交**

```bash
git add .claude/commands/note-check-feeds.md
git commit -m "feat: 新增 note-check-feeds 命令，支持 RSS 批量订阅检查与分级摄入"
```

---

## Task 7: 创建 note-query 命令

**Files:**
- Create: `.claude/commands/note-query.md`

- [ ] **Step 1: 写入命令文件**

写入以下内容到 `.claude/commands/note-query.md`：

```markdown
你正在基于中国船运行业知识库回答一个问题。

用户问题：$ARGUMENTS

请按以下步骤执行：

## 第一步：定位相关页面

读取 `index.md`，找到与问题最相关的 wiki 页面（预计 2-6 个）。

## 第二步：阅读相关页面

按相关度依次用 Read 读取对应页面。

## 第三步：生成答案

基于读取的 wiki 内容生成答案：
- 每个数据点或观点附来源引用，格式：`[页面名]`
- 明确区分"wiki 中有据可查"和"基于推断"
- 如发现相关页面有明显数据空白，在答案末尾标注：**数据空白**：[说明缺失什么]

## 第四步：展示答案

输出完整答案。

## 第五步：询问是否归档

"这个分析值得归档到 wiki 吗？"

**是** → 询问："追加到现有页面（请告知页面名），还是新建页面（请告知主题）？"
  - 执行写入
  - 更新 `index.md` 对应行的"最后更新"列（或新增行）
  - 追加 `log.md`（加 `[archived → 文件路径]`）
  - 执行 `git add <修改的文件> index.md log.md`

**否** → 直接追加 `log.md`

## 第六步：追加 log.md

在 `log.md` 末尾追加一行：
```
## [YYYY-MM-DD] query | [问题摘要（≤15字）] [archived → 路径 或 not-archived]
```
```

- [ ] **Step 2: 提交**

```bash
git add .claude/commands/note-query.md
git commit -m "feat: 新增 note-query 命令，支持基于 wiki 提问和答案归档"
```

---

## Task 8: 创建 note-lint 命令

**Files:**
- Create: `.claude/commands/note-lint.md`

- [ ] **Step 1: 写入命令文件**

写入以下内容到 `.claude/commands/note-lint.md`：

```markdown
你正在对中国船运行业知识库执行健康检查。

用户请求：$ARGUMENTS（可选参数：--fix，自动修复低优先级项）

请按以下步骤执行：

## 第一步：获取所有 wiki 页面列表

读取 `index.md`，提取所有页面的路径。

## 第二步：读取所有 wiki 页面

依次 Read 读取 index.md 中列出的每个页面。

## 第三步：检查六类问题

检查时建立以下记录：

**① 内容矛盾**：不同页面对同一具体事实（数字、日期、比例）有不同表述

**② 概念孤儿**：被 ≥3 个页面提及、但无独立 wiki 页面的重要概念（公司名、技术术语、政策名等）

**③ 数据过时**：带日期标注的数据，标注日期距今超过 6 个月

**④ 孤立页面**：在 index.md 中存在，但在其他任何页面都没有被链接或提及的页面

**⑤ 缺失交叉引用**：在不同页面中被同时大量讨论的主题，互相没有"另见"链接

**⑥ 内容空白**：页面中存在"待研究"、"TODO"、"待补充"、空表格、空章节等占位内容

## 第四步：输出健康报告

```
## 健康检查报告 [YYYY-MM-DD]

### 高优先级（影响内容可信度）
- [矛盾] page_a.md 与 page_b.md 对 [具体事实] 有不同表述：A 说 X，B 说 Y

### 中优先级（影响 wiki 完整性）
- [概念孤儿] "[概念名]" 在 N 个页面中被提及，建议新建独立页面
- [数据过时] page_x.md 的 [数据名] 标注截止 YYYY-MM-DD，已超过 6 个月

### 低优先级（改善可读性）
- [缺失链接] page_p.md 和 page_q.md 内容关联紧密但互无引用
- [内容空白] page_r.md 第 N 章节存在 "待研究" 占位符
```

如无任何问题，输出：`✅ 未发现问题（检查了 N 个页面）`

## 第五步：询问是否自动修复低优先级项

（如 $ARGUMENTS 包含 --fix 则直接执行，跳过询问）

低优先级自动修复：
- **缺失链接**：在关联页面末尾添加"另见"部分（如已有"另见"则追加到其中）
- **内容空白（概念孤儿）**：在对应层创建占位页面，格式：
  ```
  # [概念名]

  > 待研究 | 首次提及：[来源页面] | 创建日期：[YYYY-MM-DD]

  <!-- 此页面由 note-lint 自动创建，需人工填充 -->
  ```
  并在 `index.md` 对应分类末尾添加一行。

**不自动修复高/中优先级问题**，这些需要人工判断。

## 第六步：追加 log.md

在 `log.md` 末尾追加一行：
```
## [YYYY-MM-DD] lint | 发现 X 项问题（高:n 中:n 低:n）
```

## 完成后汇报

1. 发现的问题汇总（各优先级数量）
2. 如执行了自动修复，列出修改了哪些文件
3. 如有变更，已执行 `git add`，请用户审查后 commit
```

- [ ] **Step 2: 提交**

```bash
git add .claude/commands/note-lint.md
git commit -m "feat: 新增 note-lint 命令，支持 wiki 六类健康检查和低优先级自动修复"
```

---

## 自检结果

**Spec coverage 对照：**

| 设计文档需求 | 覆盖任务 |
|---|---|
| sources/ 目录迁移 | Task 1 |
| feeds.opml | Task 1 |
| raw/ 目录结构 | Task 2 |
| log.md | Task 2 |
| index.md | Task 3 |
| 三个现有命令更新 sources 路径 | Task 4 |
| 三个现有命令追加 log.md 步骤 | Task 4 |
| 三个现有命令更新 index.md 步骤 | Task 4 |
| /note-ingest 命令 | Task 5 |
| /note-check-feeds 命令 | Task 6 |
| /note-query 命令 | Task 7 |
| /note-lint 命令 | Task 8 |
| 验收标准 1-2（ingest URL/文件） | Task 5 |
| 验收标准 3-4（check-feeds + 去重） | Task 6 |
| 验收标准 5（query 带引用） | Task 7 |
| 验收标准 6（lint 检测问题） | Task 8 |
| 验收标准 7-9（index/log/no-commit） | Task 3-8 均含 |
| 验收标准 10（sources 路径迁移） | Task 4 |

**无遗漏。**

---

*实现计划 | 2026-05-06*
