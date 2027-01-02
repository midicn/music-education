---
id: entities/entity-065
site: home
cat: ENTITY
title: 余量
title_en: Entity: Headroom
summary: 聚合全站关于「余量」的规范条目与跨站阅读资源
summary_en: Cross-site index for Headroom
level: page
tags: [实体聚合, 跨站, 索引]
tags_en: [entity, cross-site, index]
alias: [余量, 实体聚合65]
order: 865
sources:
  - 聚合自全站已发布条目：gloss 站《余量》及关联页面（2026-12-31 核对）。
  - 规范条目与关联条目的标题、摘要和链接均可在对应站点原始页面复核。
updated: 2027-01-02
reviewed_on: 2026-12-31
next_review: 2027-06-29
freshness: current
source_level: B
content_type: view
---

::: zh
**余量** — 当前电平与削波上限之间的安全空间，给峰值留余地。

### 术语与定义

- [增益](https://gloss.midicn.com/gain/) — 对信号电平的整体放大或衰减，是信号链的基本量
- [增益结构](https://gloss.midicn.com/gain-staging/) — 在信号链每一级设定合适电平，既不削波也不埋进噪声
- [真峰值](https://gloss.midicn.com/true-peak/) — 重建波形后的峰值，用 dBTP 表示，常留 1 dB 余量

### 制作与实践

- [定点与浮点](https://prod.midicn.com/fixed-point-and-float/) — 区分整数文件、浮点运算和硬件边界，判断超出满刻度后能否恢复。
- [余量与削波](https://prod.midicn.com/headroom-and-clipping/) — 区分录音、浮点处理与最终输出的余量，找到削波真正发生的位置。
- [多轨录音](https://prod.midicn.com/multitrack-recording/) — 分轨录音把乐队拆成可独立调整的轨道，隔离与余量比轨数更重要

### AI 与工具

- [母带处理](https://ai.midicn.com/mastering-ai-generated/) — 自动母带能修电平和亮度，判断不了结构、呼吸与取舍
- [AI 分轨的增益结构](https://ai.midicn.com/gain-staging-ai/) — 区分峰值、试听增益和内部动态；保留分轨之间的参考电平关系。
- [母带 AI 工具](https://ai.midicn.com/mastering-ai-tools/) — 自动母带能快速给出可听的结果，但目标响度与动态取舍仍要人定。

### 曲库与音色

- [MIDI 曲库](https://lib.midicn.com/) — 按曲名、作曲家与乐器检索可试听的 MIDI，并在曲目页核对来源与许可。
- [SoundFont 音色库](https://sf.midicn.com/) — 检索可用于回放与练习的 SoundFont 音色，逐条查看格式、来源与许可。
:::

::: en
**Entity: Headroom** — The safety margin between your working level and the clipping ceiling.

### Terms and definitions

- [Gain](https://gloss.midicn.com/gain/) — Overall boost or cut of a signal's level, the basic quantity of any signal chain
- [Gain Staging](https://gloss.midicn.com/gain-staging/) — Setting the right level at every stage so nothing clips and nothing sinks into noise
- [True Peak](https://gloss.midicn.com/true-peak/) — The peak of the reconstructed waveform, read in dBTP with a little ceiling margin

### Production and practice

- [Fixed Point and Floating Point](https://prod.midicn.com/fixed-point-and-float/) — Distinguish integer files, float processing and hardware boundaries when judging recover…
- [Headroom and Clipping](https://prod.midicn.com/headroom-and-clipping/) — Distinguish recording, floating-point processing and final-output headroom to locate whe…
- [Multitrack Recording](https://prod.midicn.com/multitrack-recording/) — Multitrack recording gives every sound its own track. Isolation and headroom matter more…

### AI and tools

- [Mastering AI-Generated Material](https://ai.midicn.com/mastering-ai-generated/) — Automated mastering fixes level and brightness but cannot judge structure, breathing or…
- [Gain Staging AI Stems](https://ai.midicn.com/gain-staging-ai/) — Separate peaks, listening gain and internal dynamics, preserving relative stem levels.
- [AI Mastering Tools](https://ai.midicn.com/mastering-ai-tools/) — Automatic mastering returns a listenable result fast, but loudness targets and dynamics…

### Catalogue and timbre

- [MIDI library](https://lib.midicn.com/) — search playable MIDI by title, composer and instrument, and check source and licence on each track page.
- [SoundFont library](https://sf.midicn.com/) — find SoundFont timbres for playback and practice, with format, source and licence on each entry.
:::
