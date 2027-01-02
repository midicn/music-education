---
id: contrasts/contrast-085
site: gloss
cat: GUIDE
title: 辨析：缓冲区 与 系统延迟
title_en: Distinction: Buffer Size and Latency
summary: 对照「缓冲区」与「系统延迟」的定义边界与使用场景
summary_en: Compare Buffer Size and Latency
level: page
tags: [专题, 策展, 对照]
tags_en: [study-guide, curated, comparison]
order: 985
sources:
  - 站内术语互证：缓冲区、系统延迟（2026-12-31 核对）。
  - 规范条目及其所列来源均可在 gloss 站原始页面复核。
updated: 2027-01-02
reviewed_on: 2026-12-31
next_review: 2027-06-29
freshness: current
content_type: view
source_level: C
---

::: zh
| 词条 | 释义 |
|---|---|
| [缓冲区](../../buffer-size/) | 一次处理的采样块大小，决定延迟与 CPU 负担 |
| [系统延迟](../../latency/) | 信号穿过系统所花的时间，影响演奏监听 |

判断用「缓冲区」还是「系统延迟」：句子描述“一次处理的采样块大小，决定延迟与 CPU 负担”时用前者，描述“信号穿过系统所花的时间，影响演奏监听”时用后者。同一段音乐可以先后出现两者，但每次使用都要指向各自修饰的对象。完整定义与来源见词条页。
:::

::: en
| Term | Definition |
|---|---|
| [Buffer Size](../../buffer-size/) | The block of samples processed at once, trading latency against CPU load |
| [Latency](../../latency/) | The time a signal takes to pass through the system, which affects monitoring |

Choose “Buffer Size” when the sentence describes “The block of samples processed at once, trading latency against CPU load”; choose “Latency” when it describes “The time a signal takes to pass through the system, which affects monitoring”. Both can appear in one passage, but each word must point to the object it actually qualifies. Full definitions and sources are on the entry pages.
:::
