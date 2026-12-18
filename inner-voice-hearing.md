---
id: inner-voice-hearing
site: theo
cat: T11
title: 内声部听辨：听见藏在中间的那条线
title_en: Hearing Inner Voices Hidden Between the Outer Lines
summary: 高低两声部最先被听见，内声部要靠主动分离
summary_en: Outer voices are heard first; inner voices need deliberate separation
level: core
tags: [乐理, 练耳, 声部]
tags_en: [theory, ear training, voices]
alias: [内声部听辨, 中间声部, 内声部, inner voice hearing]
order: 409
links:
  - "[[concept:voice-leading]]"
  - "[[concept:chord-hearing]]"
  - "[[concept:chord-voicing]]"
  - "[[concept:contrapuntal-devices]]"
  - "[[concept:parallel-fifths]]"
instances:
  - mutopia-000280 | 巴赫《创意曲》第一首：声部少而清楚，适合从两个声部起步练分离 | Bach's Invention No. 1 has few clear voices, a good start for separating lines
  - atepp-002452 | 巴赫《哥德堡变奏》第十二变奏：卡农式内声部进入清楚，适合跟住中间线条 | The Goldberg Variations' Canon No. 12 has clear inner entries, useful for tracking a middle line
  - pdmx-000166 | 巴赫《布兰登堡协奏曲》第四号：多声部交错，适合练在合奏中挑出一条内声部 | Bach's Brandenburg Concerto No. 4 has interwoven parts, useful for picking out an inner voice in texture
sources:
  - 《和声学教程》，人民音乐出版社，四部和声与声部进行章节
  - 贾斯汀《对位法》，人民音乐出版社，声部独立与中间声部部分
  - 勋伯格《和声学》，人民音乐出版社，关于声部进行与内声部的论述
  - "https://en.wikipedia.org/wiki/Special:Search?search=Hearing%20Inner%20Voices%20Hidden%20Between%20the%20Outer%20Lines · 在线核验入口（Wikipedia 检索页，延伸查证用）"
updated: 2026-12-18
---

::: zh
听一个和弦时，人最容易抓的是最高音和最低音：它们构成外轮廓。
中间那一两个音常常只被当成"厚度"。内声部听辨要练的，是把这条被淹没的线单独拉出来。

## 核心洞见：外声部靠轮廓，内声部靠分离

听觉天然偏向轮廓：最高音画出上边缘，最低音画出下边缘。
内声部夹在中间，没有边缘可依，只能靠主动的注意与声部分离。

| 声部 | 听觉地位 | 抓取方式 |
|---|---|---|
| 高声部 | 最突出 | 自然跟随轮廓 |
| 低声部 | 次突出 | 跟随根音与重量 |
| 内声部 | 最容易被淹没 | 从和弦中减去外声部，再单独唱 |

内声部不是"不重要的填充"：它的走向决定声部进行是否平滑，是否出现 [[concept:parallel-fifths|平行五八度]] 等问题。

## 为什么分声部唱最有效

和弦同时响起时，内声部与外声部混成一个整体。
最有效的办法是把整体拆开：先单独唱内声部，再弹外声部，最后合起来检查内声部是否还在。

这与 [[concept:contrapuntal-devices|对位手法]] 是同一条原理的延伸：
每增加一条线，就多一次"先分后合"的必要步骤。

## 下一步：从三音到四声部

起步用大三和弦的分解，把中间音挑出来单独听。
第二步在四部和弦中跟住一个内声部，看它是否级进、是否有跳进。
第三步在两段之间比较：外声部不变时，内声部的不同走法如何改变和弦的重量。

| 阶段 | 材料 | 任务 |
|---|---|---|
| 一 | 和弦分解 | 指出中间音是哪个 |
| 二 | 四部和弦连接 | 跟住一个内声部的走向 |
| 三 | 同一外声部、不同内声部 | 比较两者的重量差异 |

## 图示：被夹住的内声部

```svg
<svg viewBox="0 0 640 200" xmlns="http://www.w3.org/2000/svg">
  <g font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">
    <text x="24" y="22">外声部有轮廓可依，内声部只能靠主动分离</text>
  </g>

  <g transform="translate(52,52)">
    <text x="0" y="0" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">高声部</text>
    <text x="108" y="0" font-family="Georgia,serif" font-size="13" fill="#E07A3F">C5  D5  E5  D5</text>
    <text x="330" y="0" font-family="system-ui,sans-serif" font-size="10.5" fill="#E07A3F">上边缘 · 自然听到</text>

    <text x="0" y="40" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">内声部</text>
    <text x="108" y="40" font-family="Georgia,serif" font-size="13" fill="#E8C547">G4  A4  G4  F4</text>
    <text x="330" y="40" font-family="system-ui,sans-serif" font-size="10.5" fill="#E8C547">夹在中间 · 需主动拉出</text>

    <text x="0" y="80" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">低声部</text>
    <text x="108" y="80" font-family="Georgia,serif" font-size="13" fill="#5B7FA8">C4  F3  C4  Bb3</text>
    <text x="330" y="80" font-family="system-ui,sans-serif" font-size="10.5" fill="#5B7FA8">下边缘 · 给出重量</text>

    <text x="0" y="128" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">
      方法：先单独唱内声部 → 弹外声部 → 合起来核对内声部是否仍在
    </text>
  </g>
</svg>
```

## 听一听：点分解，听中间的音

先听大七和弦的整体，再点「分解」听内部两个音。
第二步是在脑中只保留中间那一条线，把外声部当作背景。

```audiolab
{"type":"chord","root":"C4","quality":"maj7","inversion":0,"label":"大七和弦：内声部藏在中间","label_en":"A major seventh: the inner voices sit in the middle","hint":"先听整体，再点分解听内部两个音","hint_en":"Hear the block first, then press Arpeggio for the two inner tones"}
```

## 常见误解

- 「内声部是填充，不用单独听」 → 内声部决定声部进行是否平滑，是和声质量的一部分。
- 「和弦听成一个整体就够了」 → 整体听觉会淹没内声部，必须做分声部练习才能拉出来。
- 「内声部只能是低音上方的那个音」 → 四部和声里有两个内声部，都要能分别跟住。
- 「平行五八度只跟外声部有关」 → 内声部之间、内声部与外声部之间都可能产生平行问题，见 [[concept:voice-leading|声部进行]]。
:::

::: en
When a chord sounds, the ear grabs the highest and lowest notes first: they draw the outer outline. The note or
notes in between are often heard only as thickness. Inner-voice hearing trains you to pull that buried line out
on its own.

## Core insight: outer voices rely on contour, inner voices on separation

Hearing favours contour: the top note draws the upper edge, the bottom note the lower edge. An inner voice is
sandwiched between them with no edge to follow, so it needs deliberate attention and separation.

| Voice | Auditory status | How to grasp it |
|---|---|---|
| upper | most prominent | follow the contour naturally |
| lower | next most prominent | follow roots and weight |
| inner | most easily buried | subtract the outer voices, then sing it alone |

Inner voices are not unimportant filler: their movement determines whether voice leading is smooth and whether
problems such as [[concept:parallel-fifths|parallel fifths and octaves]] arise.

## Why singing parts apart works best

In a block chord, inner and outer voices merge into one sound. The most effective method is to break it apart:
sing the inner voice alone, play the outer voices, then combine them and check whether the inner line is still
audible.

This extends the same principle as [[concept:contrapuntal-devices|contrapuntal devices]]: each added line makes one more
round of separate-then-combined necessary.

## Next step: from three notes to four parts

Begin with an arpeggiated major triad and pick out the middle note. Then follow one inner voice through a
four-part progression, noting whether it moves stepwise or leaps. Finally compare two versions with the same
outer voices: how does a different inner line change the weight of the chord?

| Stage | Material | Task |
|---|---|---|
| one | arpeggiated triad | identify the middle note |
| two | four-part progression | track one inner voice's movement |
| three | same outer voices, different inner lines | compare their weight |

## Diagram: the sandwiched inner voice

```svg
<svg viewBox="0 0 640 200" xmlns="http://www.w3.org/2000/svg">
  <g font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">
    <text x="24" y="22">Outer voices have an edge to follow; inner voices need deliberate separation</text>
  </g>

  <g transform="translate(52,52)">
    <text x="0" y="0" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">Upper</text>
    <text x="108" y="0" font-family="Georgia,serif" font-size="13" fill="#E07A3F">C5  D5  E5  D5</text>
    <text x="330" y="0" font-family="system-ui,sans-serif" font-size="10.5" fill="#E07A3F">upper edge · heard naturally</text>

    <text x="0" y="40" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">Inner</text>
    <text x="108" y="40" font-family="Georgia,serif" font-size="13" fill="#E8C547">G4  A4  G4  F4</text>
    <text x="330" y="40" font-family="system-ui,sans-serif" font-size="10.5" fill="#E8C547">sandwiched · pull it out</text>

    <text x="0" y="80" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">Lower</text>
    <text x="108" y="80" font-family="Georgia,serif" font-size="13" fill="#5B7FA8">C4  F3  C4  Bb3</text>
    <text x="330" y="80" font-family="system-ui,sans-serif" font-size="10.5" fill="#5B7FA8">lower edge · gives weight</text>

    <text x="0" y="128" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">
      Method: sing the inner voice alone → play the outer voices → recombine and check it is still there
    </text>
  </g>
</svg>
```

## Listen: press Arpeggio for the inner tones

Hear the major seventh chord as a block first, then press Arpeggio for the two inner tones. The next step is to
keep only that middle line in mind while treating the outer voices as background.

```audiolab
{"type":"chord","root":"C4","quality":"maj7","inversion":0,"label":"A major seventh: the inner voices sit in the middle","label_en":"A major seventh: the inner voices sit in the middle","hint":"Hear the block first, then press Arpeggio for the two inner tones","hint_en":"Hear the block first, then press Arpeggio for the two inner tones"}
```

## Common misconceptions

- "Inner voices are filler and need not be heard." They determine smooth voice leading and are part of harmonic quality.
- "Hearing the block as a whole is enough." Block hearing buries inner voices; part practice is required to pull them out.
- "There is only one inner voice, just above the bass." Four-part harmony has two inner voices, and both should be trackable.
- "Parallel fifths and octaves concern only the outer voices." They can occur between inner voices and between inner and outer voices — see [[concept:voice-leading|voice leading]].
:::
