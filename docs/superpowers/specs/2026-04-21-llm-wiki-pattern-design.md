# LLM Wiki 模式升级设计文档

**日期**：2026-04-21（2026-04-22 补充 RSS 订阅层设计）
**状态**：待实现
**参考**：Karpathy「LLM Wiki」模式（https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f）
**目标**：将现有知识库从"按层写入"模式升级为完整的 LLM Wiki 闭环，覆盖摄入、查询、健康维护三大操作。

---

## 一、背景与动机

### 现有结构

```
china_shipping_industry/
├── 00_foundation/     稳定基础知识
├── 01_deep_dives/     专题深度研究
├── 02_data/           定期更新数据
├── 03_analysis/       个人判断层
├── README.md          人类导航
├── CHANGELOG.md       内容变更记录
└── .claude/commands/  note-deep / note-data / note-foundation
```

### 现有问题

| 问题 | 影响 |
|---|---|
| 无 Ingest 工作流 | 读到新资料时无法系统地消化进 wiki，每次需手动告知 LLM 更新哪些文件 |
| 无 Query 命令 | 没有"基于 wiki 提问"的入口，好的问答分析消失在对话历史 |
| 无 Lint 机制 | wiki 增长后无自动健康检查，矛盾/孤立页面/过时数据靠人工发现 |
| 无操作日志 | 无法追踪做了哪些操作（CHANGELOG 只记内容变更） |
| 无原始资料层 | 资料来源无固定存放位置，原始文档管理散乱 |

---

## 二、目标架构

### 完整三层结构（对齐 Karpathy 模式）

```
china_shipping_industry/
│
├── raw/                        ← 新增 · 原始资料层（不可修改）
│   ├── articles/               网页文章（Markdown 格式保存）
│   ├── reports/                PDF/Word（年报、行业报告）
│   └── notes/                  个人笔记、读书笔记
│
├── sources/                    ← 新增 · 来源管理层
│   ├── sources.md              从 02_data/ 移入，人类可读完整来源清单
│   └── feeds.opml              ← 新增，RSS 订阅清单（可导入 RSS 阅读器）
│
├── 00_foundation/              Wiki 层（不变）
├── 01_deep_dives/              Wiki 层（不变）
├── 02_data/                    Wiki 层（sources.md 移走后不变）
├── 03_analysis/                Wiki 层（不变）
│
├── README.md                   人类导航（不变）
├── index.md                    ← 新增 · LLM 导航目录（≠ README）
├── CHANGELOG.md                内容变更记录（不变）
├── log.md                      ← 新增 · 操作日志（追加专用）
│
└── .claude/commands/
    ├── note-ingest.md          ← 新增
    ├── note-check-feeds.md     ← 新增
    ├── note-lint.md            ← 新增
    ├── note-query.md           ← 新增
    ├── note-deep.md            小改：结束步骤追加 log.md；sources 路径更新
    ├── note-data.md            小改：结束步骤追加 log.md；sources 路径更新
    └── note-foundation.md     小改：结束步骤追加 log.md；sources 路径更新
```

### 两个特殊导航文件的区别

| 文件 | 面向 | 内容 | 更新时机 |
|---|---|---|---|
| `README.md` | 人类 | 问答式导航（"想查什么 → 去哪") | 手动维护 |
| `index.md` | LLM | 平铺目录，每行一条（链接 \| 摘要 \| 分类 \| 最后更新） | 每次 ingest/lint 后自动更新 |

### 两个日志文件的区别

| 文件 | 用途 | 格式 | 追加方 |
|---|---|---|---|
| `CHANGELOG.md` | 记录"更新了什么内容" | 按日期的叙述性条目 | 所有写入命令 |
| `log.md` | 记录"做了什么操作" | `## [YYYY-MM-DD] <操作> \| <描述>` | 所有命令 |

`log.md` 的前缀格式支持 Unix 工具快速解析：
```bash
grep "^## \[" log.md | tail -10    # 最近10条操作记录
grep "ingest" log.md               # 所有摄入记录
```

---

## 三、新增命令详细设计

### 3.1 `/note-ingest` — 资料摄入

**触发示例**：
```
/note-ingest https://example.com/article
/note-ingest raw/reports/cosco_2024_annual.pdf
/note-ingest（后跟粘贴内容）
```

**执行流程**：

```
Step 1：判断来源类型
  ├── URL         → mcp__webfetch 抓取全文
  ├── 文件路径    → Read 读取（PDF/Markdown/txt）
  └── 粘贴内容    → 直接使用

Step 2：判断资料重要程度
  ├── 普通文章（≤5000字 / 博客 / 新闻动态）
  │     → 自动模式：直接处理
  └── 重要资料（>5000字 / 年报 / 完整行业报告）
        → 确认模式：先汇报
          "读到了什么（3-5个要点）+ 准备更新哪些页面（列表）"
          等用户确认后再执行写入

Step 3：写入阶段（两种模式共用）
  1. 在 raw/ 对应子目录保存来源摘要（Markdown，不可修改）
     - articles/ → 以文章标题命名
     - reports/  → 以机构+年份命名
     - notes/    → 以日期命名
  2. 更新 wiki 相关页面（预计触及 5-15 个文件）
     - 更新已有数据、补充新知识、标注矛盾观点
  3. 更新 index.md（新增/修改的页面条目更新）
  4. 追加 CHANGELOG.md
  5. 追加 log.md：## [日期] ingest | 来源标题
  6. git add 所有修改文件（不 commit）
```

**重要约束**：
- `raw/` 目录下的文件只新增，不修改、不删除（与 Wiki 层完全独立）
- 不修改 `03_analysis/` 内的个人判断内容
- 来源可信度按 `sources/sources.md` 的分级标准过滤

---

### 3.2 `/note-check-feeds` — RSS 批量订阅检查

**触发示例**：
```
/note-check-feeds
/note-check-feeds --days 14   （检查过去14天，默认7天）
```

**执行流程**：

```
Step 1：读取 sources/feeds.opml，提取所有 feed URL

Step 2：逐个抓取 RSS/Atom feed（mcp__webfetch）
  - 获取最近 N 天的条目（默认 7 天）
  - 对比 log.md 中已有 ingest 记录，跳过已摄入的 URL

Step 3：LLM 评估相关度，分三级
  ├── 高相关：明确涉及中国船运/造船/运价/相关企业
  ├── 可能相关：周边领域（全球航运、能源、贸易政策等）
  └── 无关：静默过滤，不展示

Step 4：分级呈现 + 交互选择
  ## 📥 新条目 [日期] — 来自 X 个 feed，共 N 条（过滤无关 K 条）

  ### 高相关（M 条）—— 默认全选
  1. [标题](url) — 来源 · 日期 · 一句话摘要
  ...
  → 直接回车 = 全部摄入 | 输入 "x2 x4" = 排除这几条 | "n" = 全部跳过

  ### 可能相关（P 条）—— 默认跳过
  4. [标题](url) — 来源 · 日期 · 一句话摘要
  ...
  → 直接回车 = 全部跳过 | 输入序号（如 "4 7"）= 摄入这几条

Step 5：对每条选中的 URL 依次调用 note-ingest 流程

Step 6：追加 log.md
  ## [日期] check-feeds | 检查 X 个 feed，新增 N 条，摄入 M 条
```

**`sources/feeds.opml` 说明**：
- OPML 格式（XML），可直接导入 Reeder / Feedly / NetNewsWire 等 RSS 阅读器
- 只包含有 RSS feed 的来源，是 `sources/sources.md` 的子集
- 由用户手动维护；LLM 在新增来源时可提示是否补充 feed URL

---

### 3.3 `/note-query` — 基于 Wiki 提问 + 答案归档

**触发示例**：
```
/note-query 手持订单历史最高对2027年运价有什么影响？
/note-query 中国绿色船和韩国的技术差距在哪里？
/note-query VLCC运价在什么情况下会突破100美元/桶日？
```

**执行流程**：

```
Step 1：定位相关页面
  读取 index.md → 找到与问题相关的页面列表

Step 2：阅读相关内容
  按相关度依次 Read 对应 wiki 页面

Step 3：综合生成答案
  - 附来源引用（格式：[页面名]）
  - 明确标注哪些是 wiki 中有据可查的，哪些是推断
  - 如发现相关页面有明显数据空白，在答案末尾标注

Step 4：展示答案

Step 5：询问是否归档
  "这个分析值得归档到 wiki 吗？"
  ├── 是 → 询问归档位置（追加到现有页面 or 新建页面）
  │         执行写入，更新 index.md，追加 log.md
  └── 否 → 追加 log.md（只记录提问，不写入分析）

log.md 追加格式：
  ## [日期] query | 问题摘要 [+ archived 或 not-archived]
```

**设计说明**：
- 答案归档是可选的，不强制——只有用户认为"这个分析有长期价值"时才写入
- 归档后的内容通常存入 `03_analysis/` 或相关 `01_deep_dives/` 页面
- 这形成 Karpathy 所说的"探索复利"：好问题的答案沉淀进 wiki，下次可以直接引用

---

### 3.4 `/note-lint` — Wiki 健康检查

**触发示例**：
```
/note-lint
/note-lint --fix   （自动修复低风险项）
```

**执行流程**：

```
Step 1：读取 index.md，获取所有页面列表

Step 2：遍历页面，检查六类问题
  ① 内容矛盾    不同页面对同一事实有相互矛盾的表述
  ② 概念孤儿    被多次提及但没有独立页面的重要概念
  ③ 数据过时    带日期标注的数据（超过6个月未更新）
  ④ 孤立页面    在 index.md 中存在但无其他页面引用的页面
  ⑤ 缺失交叉引用 关联紧密的页面之间没有"另见"链接
  ⑥ 内容空白    存在明显未填写的占位符或"待研究"标记

Step 3：输出健康报告
  格式：
  ## 健康检查报告 [日期]

  ### 高优先级（影响内容可信度）
  - [矛盾] XXX 页面与 YYY 页面对 ZZZ 有不同表述

  ### 中优先级（影响 wiki 完整性）
  - [概念孤儿] "美国百船计划" 被提及6次但无独立页面

  ### 低优先级（改善可读性）
  - [缺失链接] ship_owners.md 和 jiangsu_shipowners.md 互无引用

Step 4：询问是否自动修复低优先级项
  ├── 是 → 自动补交叉引用、创建占位概念页面（带 TODO 标记）
  └── 否 → 仅输出报告

Step 5：追加 log.md
  ## [日期] lint | 发现 X 项问题（高:n 中:n 低:n）
```

---

## 四、现有命令的小改动

三个现有命令（`note-deep` / `note-data` / `note-foundation`）在"共享结束步骤"中增加一步，同时更新 `sources.md` 路径（`02_data/sources.md` → `sources/sources.md`）：

```
原结束步骤：
  1. 更新 README.md
  2. 追加 CHANGELOG.md
  3. git add

新增步骤：
  3. 追加 log.md：## [日期] <命令名> | <操作描述>
  4. 更新 index.md（如有新建或修改页面）
  5. git add
```

---

## 五、`index.md` 格式规范

```markdown
# Wiki 索引

> LLM 导航专用 | 每次 ingest/lint 后自动更新 | 最后更新：YYYY-MM-DD

## 基础层（00_foundation）

| 页面 | 摘要 | 最后更新 |
|---|---|---|
| [industry_overview.md](00_foundation/industry_overview.md) | 产业链全景、港口体系、监管机构、行业趋势 | 2026-04-21 |
| [glossary.md](00_foundation/glossary.md) | 术语词典（DWT/TCE/VLCC/CII 等约 40 条） | 2026-04-14 |
| [key_players.md](00_foundation/key_players.md) | 主要企业及竞争格局（中远/招商/扬子江等） | 2026-04-14 |

## 深度研究层（01_deep_dives）
...

## 数据层（02_data）
...

## 分析层（03_analysis）
...
```

---

## 六、`log.md` 格式规范

```markdown
# 操作日志

> 追加专用 | 不可手动编辑 | 支持 grep 解析

## [2026-04-21] ingest | Karpathy LLM Wiki 模式笔记
## [2026-04-21] query | 手持订单对2027年运价影响 [archived → 03_analysis/supply_outlook.md]
## [2026-04-21] lint | 发现 8 项问题（高:1 中:3 低:4）
## [2026-04-21] note-deep | 新增 vlcc_rate_dynamics.md
```

---

## 七、不在范围内

- 自动 git commit（用户手动操作）
- 修改 `03_analysis/my_notes.md` 的现有个人判断内容（`/note-query` 归档时只追加，不修改）
- 定时自动触发（只响应用户主动调用）
- 搜索引擎集成（qmd 等，wiki 规模到数百页后再考虑）
- `raw/` 目录下 PDF 的 OCR 处理（依赖外部工具，超出当前范围）
- `feeds.opml` 从 `sources.md` 自动生成（两者独立维护，OPML 由用户手动更新）

---

## 八、验收标准

1. `/note-ingest https://...` 能成功抓取网页，判断重要程度，更新 wiki 相关页面，并在 log.md 中留下记录
2. `/note-ingest raw/reports/xxx.pdf` 能读取本地 PDF 内容并走相同流程
3. `/note-check-feeds` 能读取 `sources/feeds.opml`，拉取各 feed 最新条目，按高相关/可能相关分级呈现，用户选择后触发 note-ingest 流程
4. `/note-check-feeds` 能正确跳过 log.md 中已记录的 URL（去重）
5. `/note-query VLCC运价驱动因素` 能读取 wiki 相关页面并生成带引用的答案，询问是否归档
6. `/note-lint` 能检测出现有 wiki 中的概念孤儿和孤立页面，输出分级报告
7. `index.md` 在每次 ingest 后被自动更新，保持与实际页面同步
8. `log.md` 的所有条目均以 `## [YYYY-MM-DD]` 开头，可用 grep 解析
9. 所有命令执行后只 `git add`，不自动 commit
10. `note-deep` / `note-data` / `note-foundation` 读取 `sources/sources.md`（而非旧路径 `02_data/sources.md`）正常工作

---

*设计文档 | 2026-04-21*
