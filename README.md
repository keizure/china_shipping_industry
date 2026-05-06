# 中国船运行业知识库

> 个人船务知识库 | 持续更新 | 最后重组：2026年5月6日

---

## 你想找什么？

**想了解行业全局和监管体系？**
→ [00_foundation/industry_overview.md](00_foundation/industry_overview.md)

**想查一个术语（DWT、TCE、VLCC、CII……）？**
→ [00_foundation/glossary.md](00_foundation/glossary.md)

**想了解主要企业（中远、招商、扬子江……）？**
→ [00_foundation/key_players.md](00_foundation/key_players.md)

**想了解造船业竞争格局、技术突破？**
→ [01_deep_dives/shipbuilding.md](01_deep_dives/shipbuilding.md)

**想了解船的经济学（船价、TCE、OPEX、买船还是租船）？**
→ [01_deep_dives/ship_finance.md](01_deep_dives/ship_finance.md)

**想了解绿色航运转型（IMO目标、燃料路线图、中国绿色船地位）？**
→ [01_deep_dives/green_shipping.md](01_deep_dives/green_shipping.md)

**想了解江苏造船业？**
→ [01_deep_dives/jiangsu_shipyards.md](01_deep_dives/jiangsu_shipyards.md)

**想了解中国船东群体（COSCO、招商轮船、市场格局、盈利模式、301调查……）？**
→ [01_deep_dives/ship_owners.md](01_deep_dives/ship_owners.md)

**想了解江苏船东（内河单船主、江苏远洋、省属国企、绿色转型……）？**
→ [01_deep_dives/jiangsu_shipowners.md](01_deep_dives/jiangsu_shipowners.md)

**想理解 VLCC 运价为什么会暴涨暴跌（地缘政治冲击、霍尔木兹封锁、供给机制）？**
→ [01_deep_dives/vlcc_rate_dynamics.md](01_deep_dives/vlcc_rate_dynamics.md)

**想看最新运价指数（SCFI、CCFI、BDI……）？**
→ [02_data/market_indices.md](02_data/market_indices.md)

**想看船队规模、造船产能等统计数据？**
→ [02_data/fleet_stats.md](02_data/fleet_stats.md)

**想知道数据从哪来、怎么查原始来源？**
→ [sources/sources.md](sources/sources.md)

**想看个人分析判断和待研究问题？**
→ [03_analysis/my_notes.md](03_analysis/my_notes.md)

**想看阅读记录？**
→ [03_analysis/reading_log.md](03_analysis/reading_log.md)

---

## 知识库结构

```
china_shipping_industry/
│
├── README.md                       ← 你现在在这里
├── CHANGELOG.md                    ← 知识更新记录
├── index.md                        ← LLM 导航索引（自动维护，勿手动编辑）
├── log.md                          ← 操作日志（自动追加，勿手动编辑）
│
├── sources/                        ← 来源管理
│   ├── sources.md                  数据来源、访问路径、可信度说明
│   └── feeds.opml                  RSS 订阅清单（可导入 Reeder/Feedly 等）
│
├── raw/                            ← 原始资料（只增不改不删）
│   ├── articles/                   网页文章摘要
│   ├── reports/                    年报、行业报告
│   └── notes/                      个人笔记
│
├── 00_foundation/                  ← 稳定的基础认知（不常变）
│   ├── industry_overview.md        产业链全景、监管体系、行业趋势
│   ├── glossary.md                 术语词典（DWT/TCE/VLCC/CII等）
│   └── key_players.md              主要企业及竞争格局
│
├── 01_deep_dives/                  ← 专题深挖（按需扩展）
│   ├── shipbuilding.md             造船业竞争地位、企业格局、技术突破
│   ├── ship_finance.md             船价、TCE、OPEX、买租策略、融资租赁
│   ├── green_shipping.md           IMO减排目标、燃料路线图、中国绿色船
│   ├── jiangsu_shipyards.md        江苏造船：全国第一大省，民营主导
│   ├── ship_owners.md              中国船东群体：格局、主要企业、盈利模式、挑战与展望
│   ├── jiangsu_shipowners.md       江苏船东：内河单船主、省级国企、绿色转型
│   └── vlcc_rate_dynamics.md       VLCC运价波动机制：地缘政治冲击、供给传导、霍尔木兹事件复盘
│
├── 02_data/                        ← 数据层（定期更新）
│   ├── market_indices.md           运价指数快照（SCFI/CCFI/CTFI等）
│   └── fleet_stats.md              船队规模、造船产能统计
│
└── 03_analysis/                    ← 个人判断层（护城河）
    ├── my_notes.md                 个人洞察、待研究问题、连接与假设
    ├── reading_log.md              阅读记录：读了什么、学到了什么
    └── stock.md                    相关股票分析
```

## 命令使用指南

所有命令在 Claude Code 中以 `/note-xxx` 调用。

### `/note-ingest` — 摄入新资料

读一篇文章或报告后，把它消化进知识库。

```
/note-ingest https://example.com/article     ← 网页 URL
/note-ingest raw/reports/cosco_2024.pdf      ← 本地文件
/note-ingest                                 ← 然后粘贴内容
```

会自动：保存原文摘要到 `raw/`，更新相关 wiki 页面，记录 log。

---

### `/note-check-feeds` — 检查 RSS 订阅

从 `sources/feeds.opml` 的订阅源批量拉取近期文章，按相关度分级，让你决定哪些要摄入。

```
/note-check-feeds              ← 检查最近 7 天
/note-check-feeds --days 14    ← 检查最近 14 天
```

高相关文章默认全选（回车确认），可能相关文章默认跳过（输入序号选入）。

想添加新订阅源？编辑 `sources/feeds.opml`，也可直接导入到 Reeder/Feedly 等 RSS 阅读器。

---

### `/note-query` — 基于知识库提问

用知识库里的内容回答问题，答案附来源引用，可选择是否归档。

```
/note-query VLCC运价在什么情况下会突破100美元/桶日？
/note-query 中国绿色船和韩国的技术差距在哪里？
/note-query 手持订单历史最高对2027年运价有什么影响？
```

---

### `/note-lint` — 知识库健康检查

检查六类问题：内容矛盾、概念孤儿、数据过时、孤立页面、缺失交叉引用、内容空白。

```
/note-lint              ← 只检查，输出报告
/note-lint --fix        ← 检查 + 自动修复低优先级问题
```

---

### `/note-deep` — 深度研究

对某个主题做专题研究，创建或更新 `01_deep_dives/` 下的文件。

```
/note-deep 深度研究船舶融资租赁市场
/note-deep 更新绿色航运转型进展
```

---

### `/note-data` — 更新数据

更新运价指数、船队统计等数据层内容。

```
/note-data 更新SCFI最新数据
/note-data 更新CANSI最新造船统计
```

---

### `/note-foundation` — 更新基础知识

更新术语词典、企业信息、行业概览等稳定层内容。

```
/note-foundation 新增术语：EEXI
/note-foundation 更新招商轮船的最新数据
```

---

| 指标 | 数字 | 时间 |
|------|------|------|
| 中国商船队总吨位 | **2.829亿GT，全球第一** | 2024年底 |
| 超越希腊 | **2023年8月** | — |
| 造船完工量全球份额 | **55.7%（2024年）/ 56.1%（2025年）** | — |
| 新接订单全球份额 | **74.1%（2024年）/ 69.0%（2025年）** | — |
| 绿色船订单全球份额 | **71.7%（2024年）/ 69.2%（2025年）** | — |
| 全球第一船型数量 | **14种（2024年）/ 16种（2025年）** | 共18种 |
| SCFI当前点位 | **1,890点** | 2026年4月（峰值5,100） |
| 8万DWT散货船综合日成本 | **$25,000-44,000/天** | 在航时 |

---

## 维护说明

- **日常摄入**：读到好文章用 `/note-ingest <url>` 消化进来
- **批量追更**：定期用 `/note-check-feeds` 拉取订阅源新内容
- **运价指数**：时效性强，建议每月 `/note-data 更新SCFI最新数据`
- **造船统计**：CANSI 每月发布，年度数据在 2 月发布，用 `/note-data` 更新
- **健康检查**：wiki 积累后定期跑 `/note-lint` 发现矛盾和空白
- **个人分析**：随时记录到 `03_analysis/my_notes.md`

---

*知识库初始版本：2026年4月14日 | LLM Wiki 模式升级：2026年5月6日*
