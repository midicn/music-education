---
id: entities/entity-081
site: home
cat: ENTITY
title: 实体聚合：真峰值
title_en: Entity: True Peak
summary: 聚合全站关于「真峰值」的规范条目与跨站阅读资源
summary_en: Cross-site index for True Peak
level: page
tags: [实体聚合, 跨站, 索引]
tags_en: [entity, cross-site, index]
alias: [真峰值, 实体聚合81]
order: 881
sources:
  - 聚合自全站已发布条目：gloss 站《真峰值》及关联页面（2026-12-31 核对）。
  - 规范条目与关联条目的标题、摘要和链接均可在对应站点原始页面复核。
updated: 2026-12-31
reviewed_on: 2026-12-31
next_review: 2027-06-29
freshness: current
source_level: B
---

::: zh
## 实体定位

本页聚合全站关于「真峰值」的已发布条目。规范定义为：重建波形后的峰值，用 dBTP 表示，常留 1 dB 余量。它不是新增条目，而是把散落在术语、历史、乐器、理论、制作与 AI 各站的解释收在同一条阅读线上，方便从定义跳到背景，再回到声音与实践。

## 规范条目与基本信息

规范条目位于 gloss 站，标题为「真峰值」，英文名 True Peak。如果只看一句话，先记住：重建波形后的峰值，用 dBTP 表示，常留 1 dB 余量。下面的关联条目分别补充它的历史语境、概念边界、音色条件与实践方法；遇到不一致时，以规范条目列出的来源和限定为准。

## 跨站阅读地图

### 术语与定义

- [限制器](https://gloss.midicn.com/limiter/) — 限制峰值的动态处理器；真峰值、采样峰值与输出失真须分别检查
- [真峰值限制器](https://gloss.midicn.com/true-peak-limiter/) — 连采样点之间的峰值也一起限制，防止转换后削波
- [响度战争](https://gloss.midicn.com/loudness-war/) — 为显得更响而压缩动态的竞争，归一化后收益有限

### 制作与实践

- [交付采样率](https://prod.midicn.com/sample-rate-delivery/) — 采样率跟接收方走，转换只做一次，不要放在限制器之后。
- [AI 母带的边界](https://prod.midicn.com/ai-mastering-limits/) — 自动母带能对齐响度与音色，补不了混音和结构上的问题。
- [交付位深](https://prod.midicn.com/bit-depth-delivery/) — 位深由接收方决定，抖动只在最后一次降位时加。

### AI 与工具

- [交付前检查](https://ai.midicn.com/delivery-qc/) — 以接收方确认的规格检查实际文件，记录分轨、响度和完整性限制。
- [响度目标](https://ai.midicn.com/loudness-targets-ai/) — 先对齐响度再比较，平台标准与真峰值决定你能留多少动态
- [01《山风跑过的地方》管线全记录](https://ai.midicn.com/pipeline/01-shanfeng-mv/) — 111 秒纯风景 MV 的本地管线：横评选型、8 阶段耗时、逐帧合成与许可边界

### 曲库与音色

- [MIDI 曲库](https://lib.midicn.com/) — 按曲名、作曲家与乐器检索可试听的 MIDI，并在曲目页核对来源与许可。
- [SoundFont 音色库](https://sf.midicn.com/) — 检索可用于回放与练习的 SoundFont 音色，逐条查看格式、来源与许可。

## 建议阅读顺序

先从规范条目确认定义，再按“历史背景 → 术语边界 → 乐器或音色 → 理论分析 → 制作/AI 实践”的顺序选读。每读一条，写下一句它与「真峰值」的关系，并标出自己仍不确定的词；不要把相关条目当成同义词，也不要把不同传统或不同时期的用法直接合并。

## 学习路径入口

把本页放回系统课程时，可继续阅读首页的[《零基础音乐入门》](../../paths/path-01/)与[《乐理与视唱练耳》](../../paths/path-03/)，前者帮助建立顺序，后者把概念落到练习或作品上。路径页给出阶段目标与自测，本页则负责把同一实体在各站的解释串起来；两者配合使用，比单独背定义更容易形成可复核的理解。

## 核对与使用边界

本页只做已发布条目的聚合与互见，不添加新的史实、年代或作品判断。引用前请打开规范条目与对应站点的原始条目，核对来源、适用范围与许可信息；若发现同名异义、译名差异或年份冲突，应回到原始来源核查并在笔记中保留出处。
:::

::: en
## Entity overview

This page aggregates published entries about “True Peak”. Working definition: The peak of the reconstructed waveform, read in dBTP with a little ceiling margin. It adds no new facts; it gathers definitions, history, instruments, theory, production and AI notes into one reading route.

## Canonical entry

The canonical entry lives on the gloss site under the title “True Peak”. Start with its definition, then use the cross-site map below to check context, terminology, timbre and practice.

## Cross-site reading map

### Terms and definitions

- [Limiter](https://gloss.midicn.com/limiter/) — A dynamics processor for controlling peaks; check sample peaks, true peaks and distortio…
- [True-Peak Limiter](https://gloss.midicn.com/true-peak-limiter/) — Limiting inter-sample peaks too, so conversion does not clip
- [Loudness War](https://gloss.midicn.com/loudness-war/) — A competition for loudness through compression, largely neutralized by normalization

### Production and practice

- [Delivery Sample Rate](https://prod.midicn.com/sample-rate-delivery/) — Delivery rate follows the receiver; convert once, and never after the limiter.
- [The Limits of AI Mastering](https://prod.midicn.com/ai-mastering-limits/) — Automatic mastering can match loudness and tone; it cannot repair a mix or a structure.
- [Delivery Bit Depth](https://prod.midicn.com/bit-depth-delivery/) — Delivery depth follows the receiver, and dither belongs only on the final reduction.

### AI and tools

- [Delivery QC](https://ai.midicn.com/delivery-qc/) — Check actual files against the agreed specification and document stem, loudness and inte…
- [Loudness Targets](https://ai.midicn.com/loudness-targets-ai/) — Match levels before comparing, and let delivery targets and true peak decide how much dy…
- [01 · Where the Mountain Wind Runs: Full Pipeline Record](https://ai.midicn.com/pipeline/01-shanfeng-mv/) — How a 111-second landscape MV was built locally: model selection, eight stages, timings,…

### Catalogue and timbre

- [MIDI library](https://lib.midicn.com/) — search playable MIDI by title, composer and instrument, and check source and licence on each track page.
- [SoundFont library](https://sf.midicn.com/) — find SoundFont timbres for playback and practice, with format, source and licence on each entry.

## Suggested order

Read the canonical entry first, then follow history, terminology, instrument/timbre, theory and production/AI. After each entry, write one sentence explaining its relation to this entity and mark any term that remains unclear.

## Learning-path entry points

To place this page inside a structured course, continue with the home-site learning paths on [music foundations and musicianship](../../paths/path-03/) and [from listening to songwriting](../../paths/path-02/). The path pages set stages, practice tasks and self-checks; this page links the same entity across sites so that definitions can be checked against context and practice.

## Verification and limits

This page aggregates existing entries only and adds no new historical claims. Before quoting, open the canonical entry and the original site entry to check sources, scope and licence; where names, translations or dates differ, return to the cited source.
:::
