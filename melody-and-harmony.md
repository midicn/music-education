---
id: melody-and-harmony
site: theo
cat: T8
title: 旋律与和声的关系
title_en: The Relation Between Melody and Harmony
summary: 旋律是和声的横向展开，和声是旋律的纵向解释
summary_en: Melody unfolds harmony horizontally; harmony explains melody vertically
level: core
tags: [乐理, 旋律, 和声]
tags_en: [theory, melody, harmony]
alias: [旋律与和声, 旋律和声关系, melody and harmony]
order: 411
links:
  - "[[concept:melody]]"
  - "[[concept:harmonic-function]]"
  - "[[concept:chord]]"
  - "[[concept:non-chord-tone]]"
  - "[[concept:scale-harmony]]"
instances:
  - mutopia-000522 | 《欢乐颂》主题：旋律音几乎都落在和弦上，适合看横向线条与纵向和弦的对应 | Ode to Joy keeps nearly every melodic tone within the chord, showing the horizontal-vertical match
  - cyberhymnal-000695 | 赞美诗：和声节奏规整，适合看换和弦时旋律音如何同步改变 | This hymn has regular harmonic rhythm, useful for seeing melodic notes change as chords change
  - pdmx-000607 | 莫扎特《小星星》变奏：同一旋律配不同和声，适合比较和声如何改变同一线条的性格 | Mozart's variations set one melody over different harmony, useful for comparing how harmony colours a line
sources:
  - 《和声学教程》，人民音乐出版社，和弦音与和弦外音章节
  - 勋伯格《和声学》，人民音乐出版社，关于旋律与和声关系的论述
  - Hindemith, The Craft of Musical Composition, 关于旋律与和声结合的章节
  - "https://en.wikipedia.org/wiki/Special:Search?search=The%20Relation%20Between%20Melody%20and%20Harmony · 在线核验入口（Wikipedia 检索页，延伸查证用）"
updated: 2026-12-18
---

::: zh
旋律与和声不是两件叠在一起的东西，而是同一事件的两种看法：
横向看是旋律，纵向看是和弦。写旋律时如果完全不考虑和声，落音就会失去支点。

## 核心洞见：旋律音多数时刻是某个和弦的构成音

把旋律放在和声里看，每个音都有一个身份：它要么是当下和弦的构成音，要么是和弦外音。

| 身份 | 常见位置 | 听觉作用 |
|---|---|---|
| 和弦音 | 强拍、句尾落点 | 稳定、给出支点 |
| 经过音 | 两个和弦音之间 | 连接，不独立停留 |
| 辅助音 | 上下邻音 | 装饰，回到原音 |

强拍与落点通常是和弦音，弱拍才大量出现和弦外音（见 [[concept:non-chord-tone|和弦外音]]）。
这解释了为什么"换和弦时旋律音也跟着变"不是巧合。

## 为什么两种写作顺序都值得练

先写旋律再配和声，与先定和声再写旋律，训练的是不同能力：

| 顺序 | 训练什么 | 风险 |
|---|---|---|
| 先旋律后和声 | 线条独立性与歌唱性 | 和声可能被动跟随 |
| 先和声后旋律 | 落点与功能感 | 旋律可能像音阶练习 |

两者都练，才能避免"旋律不像旋律"或"和声只是伴奏"的偏差。

## 下一步：用同一旋律配两种和声

取一条简单的四小节旋律，先配 I–IV–V–I，再配 I–vi–IV–V。
比较同一条线条在两种和声下的性格差异。

| 阶段 | 任务 | 判断标准 |
|---|---|---|
| 一 | 标出旋律中每个和弦音 | 能区分构成音与外音 |
| 二 | 给固定旋律配两种和声 | 两种都支撑落音 |
| 三 | 给固定和声写两条旋律 | 线条仍然歌唱 |

[[concept:scale-harmony|音阶和声]] 提供了可用的和弦范围，但落点的选择仍是写作决定。

## 图示：同一事件的纵横两面

```svg
<svg viewBox="0 0 640 200" xmlns="http://www.w3.org/2000/svg">
  <g font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">
    <text x="24" y="22">横向是旋律，纵向是和弦 —— 同一音在两套关系里各有一个身份</text>
  </g>

  <g transform="translate(52,52)">
    <text x="0" y="0" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">旋律 →</text>
    <text x="72" y="0" font-family="Georgia,serif" font-size="13" fill="#E07A3F">C   D   E   G   E   D   C</text>

    <text x="0" y="34" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">和声 ↓</text>
    <text x="72" y="34" font-family="system-ui,sans-serif" font-size="11" fill="#5B7FA8">I       I       V       I</text>

    <text x="0" y="72" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">
      横向身份：级进 / 跳进 / 轮廓；纵向身份：和弦音 / 经过音 / 辅助音
    </text>
    <text x="0" y="104" font-family="system-ui,sans-serif" font-size="11" fill="#E8C547">
      强拍与句尾落点通常是和弦音 —— 这是旋律与和声对接的主要位置
    </text>
  </g>
</svg>
```

## 听一听：四个和弦下的同一条线

听 I → IV → V → I，再想象在这条和声上唱一条级进旋律。
注意每个和弦出现时，哪些音会成为稳定的落点。

```audiolab
{"type":"progression","key":"C4","degrees":["I","IV","V","I"],"label":"I → IV → V → I：旋律落点的四个支点","label_en":"I to IV to V to I: four points of melodic arrival","hint":"逐个和弦听，想象每个和弦上最稳定的那个音","hint_en":"Hear each chord and imagine the most stable note over it"}
```

## 常见误解

- 「旋律与和声可以完全分开写」 → 落音与强拍位置必须与和声对接，否则线条失去支点。
- 「和弦外音就是错音」 → 经过音、辅助音有明确功能，是旋律的常规材料。
- 「先写和声的旋律一定僵硬」 → 僵硬来自只写和弦分解，不来自顺序本身。
- 「换和弦时旋律必须换音」 → 旋律可以保持同一音而和声改变，这时同一音获得新的纵向身份。
:::

::: en
Melody and harmony are not two things layered on top of each other, but two views of the same event:
horizontally it is melody, vertically it is chord. A melody written with no thought for harmony loses its
points of support.

## Core insight: melodic notes are mostly chord tones

Seen against harmony, every melodic note has an identity: it is either a chord tone or a non-chord tone.

| Identity | Usual position | Auditory role |
|---|---|---|
| chord tone | strong beats, phrase endings | stable, gives support |
| passing tone | between two chord tones | connection, no independent rest |
| neighbour tone | an adjacent step away | ornament, returns to its source |

Strong beats and landing notes are usually chord tones; non-chord tones are abundant mainly on weak beats
(see [[concept:non-chord-tone|non-chord tones]]). That is why melodic notes change when the chord changes is no
coincidence.

## Why both writing orders are worth practising

Writing melody first and adding harmony, and fixing harmony first and writing melody, train different
abilities:

| Order | Trains | Risk |
|---|---|---|
| melody then harmony | line independence and singability | harmony becomes merely reactive |
| harmony then melody | landing points and functional sense | melody can sound like an exercise |

Practise both to avoid a melody that is not really a melody, or harmony that is merely accompaniment.

## Next step: set one melody to two harmonies

Take a simple four-bar melody and set it first to I–IV–V–I, then to I–vi–IV–V. Compare how the same line changes
character under the two harmonic plans.

| Stage | Task | Criterion |
|---|---|---|
| one | label each note as chord tone or not | distinguish tones from non-chord tones |
| two | set one melody to two harmonies | both support the landing notes |
| three | write two melodies over one harmony | both lines remain singable |

[[concept:scale-harmony|scale harmony]] supplies the available chords, but choosing landing points remains a
compositional decision.

## Diagram: two views of one event

```svg
<svg viewBox="0 0 640 200" xmlns="http://www.w3.org/2000/svg">
  <g font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">
    <text x="24" y="22">Horizontal is melody, vertical is chord — each note has an identity in both relations</text>
  </g>

  <g transform="translate(52,52)">
    <text x="0" y="0" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">Melody →</text>
    <text x="72" y="0" font-family="Georgia,serif" font-size="13" fill="#E07A3F">C   D   E   G   E   D   C</text>

    <text x="0" y="34" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">Harmony ↓</text>
    <text x="72" y="34" font-family="system-ui,sans-serif" font-size="11" fill="#5B7FA8">I       I       V       I</text>

    <text x="0" y="72" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">
      Horizontal identity: step, leap, contour; vertical identity: chord tone, passing or neighbour
    </text>
    <text x="0" y="104" font-family="system-ui,sans-serif" font-size="11" fill="#E8C547">
      Strong beats and phrase endings are usually chord tones — the main point of contact
    </text>
  </g>
</svg>
```

## Listen: one line under four chords

Hear I → IV → V → I, then imagine singing a stepwise melody over it. Notice which notes become stable points
of arrival as each chord sounds.

```audiolab
{"type":"progression","key":"C4","degrees":["I","IV","V","I"],"label":"I to IV to V to I: four points of melodic arrival","label_en":"I to IV to V to I: four points of melodic arrival","hint":"Hear each chord and imagine the most stable note over it","hint_en":"Hear each chord and imagine the most stable note over it"}
```

## Common misconceptions

- "Melody and harmony can be written independently." Landing notes and strong beats must connect to the harmony or the line loses support.
- "A non-chord tone is a wrong note." Passing and neighbour tones have clear functions and are ordinary melodic material.
- "Harmony-first melody is necessarily stiff." Stiffness comes from writing chord arpeggios, not from the order of work.
- "The melody must change notes whenever the chord changes." A melody can hold one note while the harmony changes, giving that note a new vertical identity.
:::
