---
id: entities/entity-081
site: home
cat: ENTITY
title: 真峰值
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
updated: 2027-01-02
reviewed_on: 2026-12-31
next_review: 2027-06-29
freshness: current
source_level: B
content_type: view
---

::: zh
**真峰值** — 重建波形后的峰值，用 dBTP 表示，常留 1 dB 余量。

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
:::

::: en
**Entity: True Peak** — The peak of the reconstructed waveform, read in dBTP with a little ceiling margin.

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
:::
