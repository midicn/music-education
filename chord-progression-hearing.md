---
id: chord-progression-hearing
site: theo
cat: T11
title: 和弦连接听辨：跟踪变化的过程
title_en: Hearing Chord Progressions and Tracking the Changes
summary: 连接听辨问的是何时换、换几次、根音往哪走
summary_en: Progression hearing asks when the chord changes, how often, and where the root moves
level: core
tags: [乐理, 练耳, 和声]
tags_en: [theory, ear training, harmony]
alias: [和弦连接听辨, 和弦连接, 进行听辨, chord progression hearing]
order: 408
links:
  - "[[concept:chord-hearing]]"
  - "[[concept:harmonic-function]]"
  - "[[concept:harmonic-rhythm]]"
  - "[[concept:voice-leading]]"
  - "[[concept:ear-training]]"
instances:
  - cyberhymnal-000695 | 赞美诗：和声节奏均匀，适合练"数出换了几次和弦" | This hymn has even harmonic rhythm, useful for counting chord changes
  - giantmidi-006222 | 音阶与终止练习：收束处和弦连接最清楚，适合练听结束前的几次变化 | Scale and cadence exercises make the final chord changes especially clear
  - pdmx-000607 | 莫扎特《小星星》变奏：同一低音框架下和弦反复，适合跟踪重复中的变化 | Mozart's variations repeat a harmonic frame, useful for tracking changes within repetition
sources:
  - 《和声学教程》，人民音乐出版社，和弦连接与声部进行章节
  - 《视唱练耳教程》第二册，人民音乐出版社，和弦连接听辨章节
  - 勋伯格《和声学》，人民音乐出版社，关于和弦连接与根音进行的论述
  - "https://en.wikipedia.org/wiki/Special:Search?search=Hearing%20Chord%20Progressions%20and%20Tracking%20the%20Changes · 在线核验入口（Wikipedia 检索页，延伸查证用）"
updated: 2026-12-18
---

::: zh
和弦功能听辨问"这个和弦要去哪"，和弦连接听辨问的是另一组问题：
它什么时候换、一共换了几次、换完之后根音往哪走。前者解释方向，后者跟踪过程。

## 核心洞见：连接听辨的对象是变化本身

一个和弦持续期间，音乐并没有"发生新事"；变化发生在和弦更替的那一刻。
因此连接听辨的第一层不是认和弦，而是听出"这里换了"。

| 层次 | 听什么 | 典型错误 |
|---|---|---|
| 和声节奏 | 多久换一次和弦 | 把同一和弦的分解当成一个新和弦 |
| 更换次数 | 一段时间内换了几次 | 漏掉中间的短暂和弦 |
| 根音运动 | 换到哪个根音上 | 只听高低，不听根音关系 |

三层可以分别练，练到能同时跟踪才算掌握。

## 为什么根音运动可独立听

和弦性质（大、小）与根音位置是两条可分离的线索。
一个和弦从原位变成转位，性质没变，但低音变了——这时听感上的"重量"变化来自低音，
而不是和弦本身（见 [[concept:chord-inversion|和弦转位]]）。

所以练连接时要有意识地把低音单独跟住：它往往就是根音运动的轨迹。

## 下一步：从数变化到预测变化

起步只听两三个和弦的长连接，判断"换没换"。
第二步数出固定时间内换了几次，建立和声节奏感（见 [[concept:harmonic-rhythm|和声节奏]]）。
第三步听根音走向：是五度关系、二度关系还是三度关系。
最后在熟悉的段落里预测下一次更换的时间点。

| 阶段 | 任务 | 判断标准 |
|---|---|---|
| 一 | 判断两和弦之间是否更换 | 不把分解和弦误判为更换 |
| 二 | 数出一段内的更换次数 | 次数与落点都准确 |
| 三 | 说出根音运动方向 | 能辨认五度、二度、三度关系 |

## 图示：时间轴上的更换点

```svg
<svg viewBox="0 0 640 200" xmlns="http://www.w3.org/2000/svg">
  <g font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">
    <text x="24" y="22">和弦持续时没有新事发生 —— 变化只发生在更替的那一刻</text>
  </g>

  <g transform="translate(52,54)">
    <line x1="0" y1="0" x2="520" y2="0" stroke="#6E6A64" stroke-width="2"/>
    <text x="0" y="-14" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">时间 →</text>

    <circle cx="0" cy="0" r="5" fill="#5B7FA8"/>
    <circle cx="180" cy="0" r="5" fill="#E07A3F"/>
    <circle cx="340" cy="0" r="5" fill="#E8C547"/>
    <circle cx="500" cy="0" r="5" fill="#5B7FA8"/>

    <text x="0" y="26" font-family="system-ui,sans-serif" font-size="11" fill="#5B7FA8">I  根音 C</text>
    <text x="180" y="26" font-family="system-ui,sans-serif" font-size="11" fill="#E07A3F">IV  根音 F（四度上行）</text>
    <text x="340" y="26" font-family="system-ui,sans-serif" font-size="11" fill="#E8C547">V  根音 G（二度上行）</text>
    <text x="500" y="26" font-family="system-ui,sans-serif" font-size="11" fill="#5B7FA8">I  根音 C（五度下行）</text>

    <text x="0" y="72" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">
      第一层听更换点（圆点），第二层数更换次数，第三层听相邻根音的关系
    </text>
    <text x="0" y="100" font-family="system-ui,sans-serif" font-size="11" fill="#E8C547">
      低音是最可靠的抓手：它常直接给出根音的轨迹
    </text>
  </g>
</svg>
```

## 听一听：四个和弦的更换点

逐个和弦听这条 I → IV → V → I，注意每次更换发生的时刻。
先只数换了几次，再听根音怎么走。

```audiolab
{"type":"progression","key":"C4","degrees":["I","IV","V","I"],"label":"I → IV → V → I：听每次更换的落点","label_en":"I to IV to V to I: hear each point of change","hint":"先数换了几次，再听根音走向","hint_en":"Count the changes first, then follow the roots"}
```

## 常见误解

- 「连接听辨就是认出每个和弦的名字」 → 更换的时刻与次数是独立信息，不认名字也能先练。
- 「分解和弦的每一个音都是一次更换」 → 同一和弦的分解不改变和弦，别把音的变化误当和弦的变化。
- 「功能和根音运动是一回事」 → 功能讲的是去向，根音运动讲的是走到哪；可以分别听。
- 「换得越频繁越难」 → 频繁更换反而容易数清；难点在更换不规则的段落。
:::

::: en
Functional hearing asks where a chord wants to go. Progression hearing asks a different set of questions:
when does the chord change, how many times does it change, and where does the root go next? The first explains
direction; the second tracks the process.

## Core insight: the object of hearing is the change itself

While a chord lasts, nothing new happens; the event is the moment of replacement. So the first layer of
progression hearing is not naming chords but hearing that a change has occurred.

| Layer | What to hear | Typical error |
|---|---|---|
| harmonic rhythm | how often the chord changes | mistaking an arpeggio for a new chord |
| number of changes | how many changes in a span | missing a brief intervening chord |
| root motion | which root it moves to | hearing only pitch height, not root relation |

The three layers can be practised separately and are mastered when you can track them at once.

## Why root motion can be heard on its own

Chord quality and root position are separable cues. When a chord moves from root position to an inversion, its
quality is unchanged but the bass changes — the felt shift in weight comes from the bass, not the chord
(see [[concept:chord-inversion|chord inversion]]).

So when tracking a progression, deliberately follow the bass line: it usually traces the root motion directly.

## Next step: from counting changes to predicting them

Begin with two or three long chords and judge whether a change occurred. Then count the changes in a fixed span
to build a sense of harmonic rhythm (see [[concept:harmonic-rhythm|harmonic rhythm]]). Then hear root motion:
fifth, second or third. Finally predict the timing of the next change in a familiar passage.

| Stage | Task | Criterion |
|---|---|---|
| one | say whether two chords differ | do not misread an arpeggio as a change |
| two | count changes in a span | number and landing points accurate |
| three | name the root motion | recognise fifth, second and third relations |

## Diagram: change points on a timeline

```svg
<svg viewBox="0 0 640 200" xmlns="http://www.w3.org/2000/svg">
  <g font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">
    <text x="24" y="22">Nothing new happens while a chord lasts — change occurs only at replacement</text>
  </g>

  <g transform="translate(52,54)">
    <line x1="0" y1="0" x2="520" y2="0" stroke="#6E6A64" stroke-width="2"/>
    <text x="0" y="-14" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">Time →</text>

    <circle cx="0" cy="0" r="5" fill="#5B7FA8"/>
    <circle cx="180" cy="0" r="5" fill="#E07A3F"/>
    <circle cx="340" cy="0" r="5" fill="#E8C547"/>
    <circle cx="500" cy="0" r="5" fill="#5B7FA8"/>

    <text x="0" y="26" font-family="system-ui,sans-serif" font-size="11" fill="#5B7FA8">I  root C</text>
    <text x="180" y="26" font-family="system-ui,sans-serif" font-size="11" fill="#E07A3F">IV  root F (up a fourth)</text>
    <text x="340" y="26" font-family="system-ui,sans-serif" font-size="11" fill="#E8C547">V  root G (up a second)</text>
    <text x="500" y="26" font-family="system-ui,sans-serif" font-size="11" fill="#5B7FA8">I  root C (down a fifth)</text>

    <text x="0" y="72" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">
      Layer one hears the points, layer two counts them, layer three hears the relation between roots
    </text>
    <text x="0" y="100" font-family="system-ui,sans-serif" font-size="11" fill="#E8C547">
      The bass is the most reliable grip: it often traces the root directly
    </text>
  </g>
</svg>
```

## Listen: the change points in four chords

Hear I → IV → V → I one chord at a time and notice the moment each change takes place. First just count the
changes, then follow the roots.

```audiolab
{"type":"progression","key":"C4","degrees":["I","IV","V","I"],"label":"I to IV to V to I: hear each point of change","label_en":"I to IV to V to I: hear each point of change","hint":"Count the changes first, then follow the roots","hint_en":"Count the changes first, then follow the roots"}
```

## Common misconceptions

- "Progression hearing means naming every chord." The timing and number of changes are independent information and can be trained before naming.
- "Every note of an arpeggio is a new chord." Arpeggiating one chord does not change it; do not mistake note changes for chord changes.
- "Function and root motion are the same thing." Function concerns where the chord is going; root motion concerns where it arrived; each can be heard separately.
- "Frequent changes are harder." Frequent changes are often easier to count; the difficulty lies in irregular timing.
:::
