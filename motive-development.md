---
id: motive-development
site: theo
cat: T8
title: 动机的展开手法
title_en: Techniques for Developing a Motive
summary: 展开不是另写新句，而是对同一材料做有限操作
summary_en: Development means a limited set of operations on one idea, not inventing new material
level: core
tags: [乐理, 旋律, 动机]
tags_en: [theory, melody, motive]
alias: [动机展开, 动机发展, motive development]
order: 413
links:
  - "[[concept:motive]]"
  - "[[concept:thematic-development]]"
  - "[[concept:sequence]]"
  - "[[concept:imitation]]"
  - "[[concept:theme-variations]]"
instances:
  - mutopia-000280 | 巴赫《创意曲》第一首：同一动机在两声部间反复进入，适合看重复与模仿 | Bach's Invention No. 1 repeats one motive across two voices, a clear case of repetition and imitation
  - mutopia-000287 | 巴赫《创意曲》第八首：动机变形更频繁，适合看倒影与模进 | Bach's Invention No. 8 varies its motive more often, useful for inversion and sequence
  - pdmx-000607 | 莫扎特《小星星》变奏：主题轮廓保留而细节变化，适合看变奏式展开 | Mozart's variations preserve the theme's outline while varying detail, a clear case of variation
sources:
  - 勋伯格《作曲基本原理》，人民音乐出版社，关于动机与展开的章节
  - 吴祖强《曲式与作品分析》，人民音乐出版社，主题发展与变奏部分
  - Hindemith, The Craft of Musical Composition, 关于动机转化的论述
  - "https://en.wikipedia.org/wiki/Special:Search?search=Techniques%20for%20Developing%20a%20Motive · 在线核验入口（Wikipedia 检索页，延伸查证用）"
updated: 2026-12-18
---

::: zh
动机是短小的材料单位；展开则是把它变成一整段音乐的方法。
关键不在于"再写一条新句子"，而在于对同一个材料做有限的、可辨认的操作。

## 核心洞见：展开是操作，不是发明

一个三到五音的动机，可以经受一组固定操作。每次只改一个参数，
听众仍能认出它的来源，这就是展开成立的条件。

| 操作 | 做法 | 保留什么 |
|---|---|---|
| 重复 | 原样再来一次 | 全部 |
| 模进 | 整体移到另一高度 | 内部音程关系 |
| 倒影 | 上行改成下行 | 音程宽度与方向相反 |
| 逆行 | 顺序倒过来 | 音高材料 |
| 扩展 | 拉长时值或加音 | 轮廓 |
| 压缩 | 缩短时值或减音 | 轮廓骨架 |

这些操作与 [[concept:thematic-development|主题展开]] 的大尺度讨论是同一原理的具体清单。

## 为什么必须保留一个可辨认的核心

如果轮廓、节奏、音程全部同时改变，听众就认不出这是同一个动机，
展开就退化成连续的新材料。有效展开的诀窍是：只改一个维度，其余保持稳定。

以 [[concept:sequence|模进]] 为例：音高整体平移，但内部音程关系与节奏完全不变，
所以听觉上既新鲜又熟悉。

## 下一步：拿一个动机做六种变换

取一个四音动机，例如上行三度加下行二度，然后依次做六种操作。
每做一种，先问："还听得出它是原来的动机吗？"

| 阶段 | 任务 | 判断标准 |
|---|---|---|
| 一 | 重复与模进 | 内部关系清楚可辨 |
| 二 | 倒影与逆行 | 核心轮廓仍能认出 |
| 三 | 扩展与压缩 | 骨架未丢失 |

## 图示：六种操作一览

```svg
<svg viewBox="0 0 640 206" xmlns="http://www.w3.org/2000/svg">
  <g font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">
    <text x="24" y="22">六种操作，每次只改一个参数 —— 还认得出来源，展开才成立</text>
  </g>

  <g transform="translate(52,50)">
    <text x="0" y="0" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">原型</text>
    <text x="96" y="0" font-family="Georgia,serif" font-size="12" fill="#E07A3F">C  E  D  C</text>

    <text x="0" y="32" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">模进</text>
    <text x="96" y="32" font-family="Georgia,serif" font-size="12" fill="#5B7FA8">D  F  E  D</text>
    <text x="300" y="32" font-family="system-ui,sans-serif" font-size="10.5" fill="#5B7FA8">内部音程不变</text>

    <text x="0" y="64" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">倒影</text>
    <text x="96" y="64" font-family="Georgia,serif" font-size="12" fill="#E8C547">C  A  B  C</text>
    <text x="300" y="64" font-family="system-ui,sans-serif" font-size="10.5" fill="#E8C547">宽度相同、方向相反</text>

    <text x="0" y="96" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">逆行</text>
    <text x="96" y="96" font-family="Georgia,serif" font-size="12" fill="#6E6A64">C  D  E  C</text>
    <text x="300" y="96" font-family="system-ui,sans-serif" font-size="10.5" fill="#6E6A64">音高材料相同、顺序相反</text>

    <text x="0" y="132" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">扩展与压缩：只改时值，保留轮廓骨架</text>
  </g>
</svg>
```

## 听一听：倒影还听得出吗

先听 C4 到 E4 的上行三度，再在脑中把方向倒过来，变成下行三度。
宽度相同、方向相反——这就是倒影最容易被辨认的地方。

```audiolab
{"type":"interval","a":"C4","b":"E4","label":"原型的上行三度：宽度是辨认的关键","label_en":"The original rising third: its width is the recognisable feature","hint":"听后把方向倒过来想象下行三度","hint_en":"After listening, imagine the same width turned downward","hint2":"把 b 换成 A3（低八度）就是下行三度 —— 宽度相同，方向相反。","hint2_en":"Set b to a lower A for a falling third — same width, opposite direction."}
```

## 常见误解

- 「展开就是不断写新旋律」 → 展开的材料来自同一动机，听众要能认出来源。
- 「改得越多越丰富」 → 同时改轮廓、节奏、音程会失去可辨认性；每次只改一项更有效。
- 「模进只是把旋律抄高一度」 → 模进保留内部音程关系与节奏，是有结构的展开手法，见 [[concept:sequence|模进]]。
- 「动机越大越好展开」 → 短小动机更容易辨认，三到五音已足够支撑多种操作。
:::

::: en
A motive is a short unit of material; development is the method of turning it into a longer passage. The point
is not to write another new sentence but to perform a limited, recognisable set of operations on the same
material.

## Core insight: development is operation, not invention

A three to five-note motive can undergo a fixed set of operations. Changing only one parameter each time lets
the listener still recognise the source — and that is what makes development work.

| Operation | What to do | What is preserved |
|---|---|---|
| repetition | state it again unchanged | everything |
| sequence | move it to another height | internal interval relations |
| inversion | turn rising into falling | interval widths, directions reversed |
| retrograde | reverse the order | the pitch material |
| expansion | lengthen values or add notes | the contour |
| contraction | shorten values or remove notes | the contour skeleton |

These are the concrete checklist behind the larger discussion in [[concept:thematic-development|thematic
development]].

## Why one recognisable core must survive

If contour, rhythm and intervals all change at once, the listener no longer hears the same motive and
development degrades into a string of new material. The trick is to change one dimension and keep the rest
stable.

Take [[concept:sequence|sequence]]: the pitches shift as a block while the internal intervals and rhythm stay
identical, so the result is both fresh and familiar.

## Next step: six transformations of one motive

Take a four-note motive, say an upward third followed by a downward second, and perform the six operations in
turn. After each, ask: can I still hear that it came from the original?

| Stage | Task | Criterion |
|---|---|---|
| one | repetition and sequence | internal relations clearly audible |
| two | inversion and retrograde | core contour still recognisable |
| three | expansion and contraction | skeleton preserved |

## Diagram: six operations at a glance

```svg
<svg viewBox="0 0 640 206" xmlns="http://www.w3.org/2000/svg">
  <g font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">
    <text x="24" y="22">Six operations, one parameter changed at a time — recognition is the test</text>
  </g>

  <g transform="translate(52,50)">
    <text x="0" y="0" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">Original</text>
    <text x="96" y="0" font-family="Georgia,serif" font-size="12" fill="#E07A3F">C  E  D  C</text>

    <text x="0" y="32" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">Sequence</text>
    <text x="96" y="32" font-family="Georgia,serif" font-size="12" fill="#5B7FA8">D  F  E  D</text>
    <text x="300" y="32" font-family="system-ui,sans-serif" font-size="10.5" fill="#5B7FA8">internal intervals unchanged</text>

    <text x="0" y="64" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">Inversion</text>
    <text x="96" y="64" font-family="Georgia,serif" font-size="12" fill="#E8C547">C  A  B  C</text>
    <text x="300" y="64" font-family="system-ui,sans-serif" font-size="10.5" fill="#E8C547">same width, reversed direction</text>

    <text x="0" y="96" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">Retrograde</text>
    <text x="96" y="96" font-family="Georgia,serif" font-size="12" fill="#6E6A64">C  D  E  C</text>
    <text x="300" y="96" font-family="system-ui,sans-serif" font-size="10.5" fill="#6E6A64">same material, reversed order</text>

    <text x="0" y="132" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">Expansion and contraction: change duration only, keep the contour skeleton</text>
  </g>
</svg>
```

## Listen: is the inversion still recognisable?

Hear C4 to E4 rising, then imagine the direction reversed into a falling third. The width is identical and only
the direction changed — that is what makes inversion easy to recognise.

```audiolab
{"type":"interval","a":"C4","b":"E4","label":"The original rising third: its width is the recognisable feature","label_en":"The original rising third: its width is the recognisable feature","hint":"After listening, imagine the same width turned downward","hint_en":"After listening, imagine the same width turned downward","hint2":"Set b to a lower A for a falling third — same width, opposite direction.","hint2_en":"Set b to a lower A for a falling third — same width, opposite direction."}
```

## Common misconceptions

- "Development means continuously writing new melodies." Development draws on one motive, and the listener should recognise its source.
- "The more changes, the richer." Changing contour, rhythm and intervals at once destroys recognition; one change at a time works better.
- "Sequence is just copying a phrase a step higher." Sequence preserves internal intervals and rhythm and is a structured device, see [[concept:sequence|sequence]].
- "A larger motive is easier to develop." Short motives are easier to recognise; three to five notes are enough for all six operations.
:::
