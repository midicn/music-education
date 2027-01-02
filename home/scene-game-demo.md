---
id: scene-game-demo
site: home
cat: SCENE
title: 游戏 Demo 音频
title_en: Audio for a Game Demo
summary: 游戏要的是可循环、可触发、可打断的素材，不是一首成品
summary_en: A game needs assets that loop, trigger and interrupt, not a finished track
level: page
tags: [游戏音频, 循环, 引擎, 交付]
tags_en: [game audio, loops, engine, delivery]
alias: [游戏配乐, demo 音频, game demo audio]
order: 3
sources:
  - 本页为场景导航，链接目标为已发布条目（2026-11-30 核对）
  - 站内条目与公开链接复核（2026-12-31）：本页关联的已发布条目与站内导航，可作为范围与互证依据，可在对应站点核对。
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
demo 阶段最常见的返工，是音乐进引擎时循环点不对、名字对不上。

## 这活要交什么

一套能被引擎直接用掉的资产：探索、战斗、菜单各一到两段，外加几个音效。**每一段都要能无缝循环、能被事件打断、能在两秒内淡出。** 不是一首三分钟的作品。

## 三步走

1. 先列资产表：每段用在哪、多长、循环点在第几小节、和哪段能互相切换。
2. 做分层循环：鼓、和声、旋律分开导出，同长度、同起点，程序才能按战斗强度加减层。
3. 按引擎约定整理命名、采样率与响度余量，让程序不用回来问你。

## 用到的页面

- [游戏音频导论](https://prod.midicn.com/game-audio-introduction/) —— 先分清"素材系统"和"一首曲子"的区别。
- [交互与自适应音乐](https://prod.midicn.com/interactive-adaptive-music/) —— 分层、分支与参数化，决定你导几轨。
- [AI 与游戏音频](https://ai.midicn.com/ai-for-game-audio/) —— 生成工具能出 loop，但循环点仍要人核。
- [交付给引擎](https://ai.midicn.com/delivering-to-engine/) —— 采样率、循环点、响度、命名，四项错一项就返工。
- [音源分离](https://prod.midicn.com/source-separation/) —— 只有成品没有分层时，这是补救而不是方案。
- [游戏交互音乐路径](https://ai.midicn.com/learn/game-audio/) —— 从状态机到运行时故障验收的六步，带可运行的结课原型。
- [游戏循环接缝审计](https://ai.midicn.com/game-loop-seam-audit/) 与[运行时预算](https://ai.midicn.com/game-audio-runtime-budget/) —— 前者逐项查爆音与尾音，后者定长时运行的通过线。

## 验收标准

- 每段循环连续播放三遍无爆音、无断点、无电平跳变。
- 所有资产 48 kHz、同起点、命名符合引擎约定，切换点在 100 ms 内完成。
- 音乐总线留 6 dB 余量给音效，整体响度按 demo 混音而非发行母带处理。

## 衔接系统课程

要把「游戏 Demo 音频」这件事真正做成，建议顺着下面的课程把“游戏要的是可循环、可触发、可打断的素材，不是一首成品”背后的基础补齐；每课都有讲解、图示、练习与验收。

- [第 29 课 · DAW 入门](../course/course-l29-daw/)
- [第 30 课 · 混音概念](../course/course-l30-mixing/)
- [第 32 课 · 毕业项目](../course/course-l32-capstone/)
:::

::: en
The most underrated rework in a demo build happens when the programmer wires your music into the engine and finds broken loop points and mismatched names.

## What this job delivers

A set of assets the engine can consume directly: one or two pieces each for exploration, combat and menus, plus a few sound effects. **Every piece must loop seamlessly, respond to events and fade out within two seconds.** Not a three-minute track.

## Three steps

1. Write the asset sheet first: where each piece plays, how long, which bar the loop starts at, and what it can crossfade to.
2. Build layered loops: export drums, harmony and melody separately at the same length and start point so the engine can add and remove layers with combat intensity.
3. Follow the engine's naming, sample rate and headroom conventions so no one has to come back and ask.

## Pages you will use

- [Game audio introduction](https://prod.midicn.com/game-audio-introduction/) — start with the difference between an asset system and a track.
- [Interactive and adaptive music](https://prod.midicn.com/interactive-adaptive-music/) — layers, branches and parameters decide how many files you export.
- [AI for game audio](https://ai.midicn.com/ai-for-game-audio/) — generators produce loops, but a human still checks the loop point.
- [Delivering to the engine](https://ai.midicn.com/delivering-to-engine/) — sample rate, loop points, loudness and naming; one wrong means a redo.
- [Source separation](https://prod.midicn.com/source-separation/) — if you only have a finished mix, this is a rescue, not a plan.
- [Game audio path](https://ai.midicn.com/learn/game-audio/) — six steps from state machine to runtime failure acceptance, ending in a runnable prototype.
- [Loop seam audit](https://ai.midicn.com/game-loop-seam-audit/) and [runtime budget](https://ai.midicn.com/game-audio-runtime-budget/) — one checks clicks and tails item by item, the other sets passing lines for long runs.

## Acceptance criteria

- Each loop plays three times continuously with no click, gap or level jump.
- All assets are 48 kHz, share a start point, follow the naming convention, and switch within 100 ms.
- Music bus leaves 6 dB of headroom for effects, and loudness follows the demo mix rather than a release master.

## Where this connects in the course

To build the foundations behind “Audio for a Game Demo”, work through the matching lessons below in order; each includes explanations, diagrams, practice and acceptance checks — focus: A game needs assets that loop, trigger and interrupt, not a finished track

- [Lesson 29 · DAW Introduction](../course/course-l29-daw/)
- [Lesson 30 · Mixing Concepts](../course/course-l30-mixing/)
- [Lesson 32 · Capstone Project](../course/course-l32-capstone/)
:::
