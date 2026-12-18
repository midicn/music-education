---
id: melodic-phrasing
site: theo
cat: T8
title: 旋律的呼吸与分句
title_en: Breath and Phrasing in Melody Writing
summary: 分句由呼吸点与落音共同决定，不是随便断开
summary_en: Phrasing is decided by breath together with landing notes, not arbitrary breaks
level: core
tags: [乐理, 旋律, 乐句]
tags_en: [theory, melody, phrase]
alias: [旋律分句, 旋律呼吸, melodic phrasing]
order: 415
links:
  - "[[concept:phrase]]"
  - "[[concept:breath-phrasing]]"
  - "[[concept:melody]]"
  - "[[concept:cadence]]"
  - "[[concept:climax]]"
instances:
  - mutopia-000049 | 《绿袖子》：句尾以长音收束，换气点清楚，适合看旋律如何分句 | Greensleeves closes phrases on long notes with clear breaths, useful for studying melodic phrasing
  - mutopia-001727 | 《奇异恩典》：长线条中的分句位置明显，适合听"在哪里停才自然" | Amazing Grace has clear breaks within long lines, useful for hearing where a pause feels natural
  - thesession-019704 | 《小星星》：四小节一句的结构规整，适合做分句标记的起步练习 | Twinkle has a regular four-bar phrase, a clean start for marking phrasing
sources:
  - 吴祖强《曲式与作品分析》，人民音乐出版社，乐句与乐段章节
  - 勋伯格《作曲基本原理》，人民音乐出版社，关于乐句构造的论述
  - Hindemith, The Craft of Musical Composition, 关于旋律分句与呼吸的章节
  - "https://en.wikipedia.org/wiki/Special:Search?search=Breath%20and%20Phrasing%20in%20Melody%20Writing · 在线核验入口（Wikipedia 检索页，延伸查证用）"
updated: 2026-12-18
---

::: zh
给一条没有标记的旋律分句，看似只是画几道气口，实际是在决定它"说什么"。
同一串音，换气点不同，听众听到的句子结构就不同。

## 核心洞见：分句是呼吸与落点的共同结果

一个自然的句读位置要同时满足两个条件：生理上需要换气，结构上到达一个落点。
只满足其中一个，分句就会显得别扭。

| 条件 | 作用 | 缺失时的感觉 |
|---|---|---|
| 呼吸点 | 气息或弓法的自然停顿 | 唱不下去、没有喘息 |
| 落点 | 音高与和声的暂时稳定 | 停得莫名其妙、句子没说完 |

落点的稳定性由 [[concept:cadence|终止式]] 与旋律音共同决定；
呼吸则是物理限制，见 [[concept:breath-phrasing|呼吸与分句]]。

## 为什么顶点位置影响分句

一条乐句常呈拱形：起势、推进到高点、然后回落收束。
高点通常不在句首也不在句尾，而在中段偏后的位置（见 [[concept:climax|高潮]]）。
如果换气点切在高点之前，推进就被打断；切在高点之后，句子才有完整感。

## 下一步：给同一旋律做两种分句

取八小节无标记的旋律，分别按"两小节一换"和"四小节一换"划分，
比较两种分法如何改变乐句的意义。然后检查每个气口是否落在落点上。

| 阶段 | 任务 | 判断标准 |
|---|---|---|
| 一 | 标出所有可行的换气点 | 不违背气息与弓法 |
| 二 | 比较两种分句 | 能说出哪一种更自然 |
| 三 | 调整落音使气口成立 | 气口与落点一致 |

## 图示：拱形曲线上的气口

```svg
<svg viewBox="0 0 640 202" xmlns="http://www.w3.org/2000/svg">
  <g font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">
    <text x="24" y="22">好的气口 = 需要换气的位置 + 有落点的位置</text>
  </g>

  <g transform="translate(52,52)">
    <path d="M0 60 Q130 -10 260 28 T500 60" fill="none" stroke="#E07A3F" stroke-width="2"/>
    <text x="0" y="82" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">起势</text>
    <text x="215" y="14" font-family="system-ui,sans-serif" font-size="11" fill="#E07A3F">高点 · 不要在此换气</text>
    <text x="442" y="82" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">收束</text>

    <circle cx="260" cy="28" r="5" fill="#E8C547"/>
    <text x="270" y="52" font-family="system-ui,sans-serif" font-size="10.5" fill="#E8C547">气口：高点之后、落点之上</text>

    <text x="0" y="122" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">
      只换气息不落点 → 停得莫名其妙；只落点不换气 → 唱不下去
    </text>
  </g>
</svg>
```

## 听一听：拱形短句中的高点

先听这条上行后折返的短句，注意高点在中段出现。
尝试在高点之后、句子回落时想象一个气口，而不是在高点之前断开。

```audiolab
{"type":"scale","notes":["C4","D4","E4","G4","E4","D4","C4"],"label":"拱形短句：高点在中段，气口在其后","label_en":"An arch: the peak sits in the middle, the breath follows it","hint":"听完后在高点之后画一个气口","hint_en":"After listening, mark a breath just after the peak","gap":0.42}
```

## 常见误解

- 「分句就是哪里唱不上气就在哪里停」 → 只有在同时到达落点时，气口才自然。
- 「乐句必须严格四小节」 → 四小节常见但不是规则；关键是呼吸与落点一致，见 [[concept:phrase|乐句与乐段]]。
- 「高点应该放在句尾」 → 高点放在中后段，才能完成积累与释放；见 [[concept:climax|高潮]]。
- 「分句是写完之后的事」 → 分句影响旋律的轮廓与落音安排，应在构思时就考虑。
:::

::: en
Marking the phrasing of an unmarked melody looks like a matter of drawing breath marks, but it actually decides
what the melody says. The same sequence of notes, breathed at different points, gives the listener a different
sentence.

## Core insight: phrasing is breath plus landing

A natural point of articulation must satisfy two conditions at once: breathing needs a pause, and the music
has reached a landing. Satisfying only one makes the phrase feel awkward.

| Condition | Function | What is missing when absent |
|---|---|---|
| breath point | a natural pause for breath or bow | cannot sing on, no room to breathe |
| landing | temporary pitch and harmonic stability | an arbitrary stop, the sentence unfinished |

The landing's stability is decided by [[concept:cadence|cadence]] and the melodic note together; breath is a
physical constraint, see [[concept:breath-phrasing|breath and phrasing]].

## Why the peak's position affects phrasing

A phrase often takes an arch shape: a start, a drive to a high point, then a fall into the close. The peak
usually sits in the middle or a little later rather than at the very start or end (see [[concept:climax|climax]]).
A breath before the peak interrupts the drive; one after it lets the phrase feel complete.

## Next step: two phrasings of one melody

Take eight unmarked bars and divide them first into two-bar units, then into four-bar units. Compare how the
two readings change the meaning of the phrase. Then check whether each breath falls on a landing.

| Stage | Task | Criterion |
|---|---|---|
| one | mark every feasible breath point | no violation of breath or bowing |
| two | compare two phrasings | say which feels more natural |
| three | adjust landing notes to support the breath | breath and landing coincide |

## Diagram: breath points on an arch

```svg
<svg viewBox="0 0 640 202" xmlns="http://www.w3.org/2000/svg">
  <g font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">
    <text x="24" y="22">A good breath point = where you need to breathe + where there is a landing</text>
  </g>

  <g transform="translate(52,52)">
    <path d="M0 60 Q130 -10 260 28 T500 60" fill="none" stroke="#E07A3F" stroke-width="2"/>
    <text x="0" y="82" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">Start</text>
    <text x="215" y="14" font-family="system-ui,sans-serif" font-size="11" fill="#E07A3F">Peak · do not breathe here</text>
    <text x="442" y="82" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">Close</text>

    <circle cx="260" cy="28" r="5" fill="#E8C547"/>
    <text x="270" y="52" font-family="system-ui,sans-serif" font-size="10.5" fill="#E8C547">Breath · after the peak, on a landing</text>

    <text x="0" y="122" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">
      Breath without landing = arbitrary stop; landing without breath = cannot sing on
    </text>
  </g>
</svg>
```

## Listen: the peak in an arch

Hear this phrase that rises and folds back, noting that the peak occurs in the middle. Try imagining a breath
after the peak as the line falls, rather than breaking before the peak.

```audiolab
{"type":"scale","notes":["C4","D4","E4","G4","E4","D4","C4"],"label":"An arch: the peak sits in the middle, the breath follows it","label_en":"An arch: the peak sits in the middle, the breath follows it","hint":"After listening, mark a breath just after the peak","hint_en":"After listening, mark a breath just after the peak","gap":0.42}
```

## Common misconceptions

- "Phrase wherever you run out of breath." A breath feels natural only when it also lands somewhere.
- "Phrases must be exactly four bars." Four bars are common but not a rule; what matters is breath aligned with landing, see [[concept:phrase|phrase and period]].
- "The peak belongs at the end." A peak later rather than last allows accumulation and release; see [[concept:climax|climax]].
- "Phrasing is decided after writing." Phrasing affects contour and landing choices, so it should be considered while conceiving the line.
:::
