---
id: melody-repetition-contrast
site: theo
cat: T8
title: 旋律的重复与对比
title_en: Repetition and Contrast in Melody
summary: 可记忆性来自重复与变化的比例，不是二选一
summary_en: Memorability comes from a ratio of repetition to change, not from choosing one
level: core
tags: [乐理, 旋律, 曲式]
tags_en: [theory, melody, form]
alias: [旋律重复对比, 重复与对比, melody repetition and contrast]
order: 417
links:
  - "[[concept:melody]]"
  - "[[concept:phrase]]"
  - "[[concept:song-form]]"
  - "[[concept:theme-variations]]"
  - "[[concept:thematic-development]]"
instances:
  - thesession-019704 | 《小星星》：aaba 结构清楚，是用材最省而"重复加变化"最清楚的样本 | Twinkle has a clear aaba shape, the leanest sample of repetition with change
  - mutopia-000522 | 《欢乐颂》主题：短句成组重复后又转向，适合看重复如何建立记忆 | Ode to Joy repeats short groups before turning, useful for seeing how repetition builds memory
  - pdmx-000607 | 莫扎特《小星星》变奏：同一主题反复出现而细节变化，适合看对比的分量 | Mozart's variations keep the theme returning with changed detail, useful for judging how much contrast is enough
sources:
  - 勋伯格《作曲基本原理》，人民音乐出版社，关于重复与对比的章节
  - 吴祖强《曲式与作品分析》，人民音乐出版社，乐段结构与主题重复部分
  - 李重光《音乐理论基础》，人民音乐出版社，旋律与曲式基础部分
  - "https://en.wikipedia.org/wiki/Special:Search?search=Repetition%20and%20Contrast%20in%20Melody · 在线核验入口（Wikipedia 检索页，延伸查证用）"
updated: 2026-12-18
---

::: zh
旋律写得"记不住"或"听腻"，往往是同一个原因：重复与变化的比例没调好。
重复让人记住，对比让人保持兴趣，两者不是二选一。

## 核心洞见：可记忆性来自比例

完全没有重复的旋律像一串散句，听不出结构；重复过多则变成练习曲。
最有效的是有重复又有变化——《小星星》的 aaba 就是典型。

| 比例 | 效果 |
|---|---|
| 几乎不重复 | 难记，像散句 |
| 完全重复 | 单调，像练习 |
| 重复加变化 | 易记且不腻 |

这与 [[concept:melody|旋律的构成]] 中"可记忆性来自重复 + 变化"的判断一致，
也是 [[concept:song-form|歌曲形式]] 里许多结构的基础。

## 为什么对比需要"保留坐标"

对比如果把所有参数同时换掉，听众就失去参照，旋律变成不相关的新句。
有效的对比通常只换一个维度：轮廓变了但节奏保留，或音高变了但句法保留。

| 对比方式 | 保留什么 | 改变什么 |
|---|---|---|
| 轮廓对比 | 节奏与句法 | 上行改成下行 |
| 节奏对比 | 音高轮廓 | 疏改成密 |
| 音区对比 | 轮廓与节奏 | 整体移高或移低 |

保留的坐标让听众认出"这是同一首曲子的另一面"。

## 下一步：用四句话做三种比例

取一条四小节主题，做三种 arrangement：aaaa（全重复）、abcd（全对比）、aaba（重复加变化）。
比较哪一种最容易记住，哪一种最容易听腻。

| 阶段 | 任务 | 判断标准 |
|---|---|---|
| 一 | 写出三种四句结构 | 结构标记清楚 |
| 二 | 听后复述 | 能记住的句数最多者为佳 |
| 三 | 给 aaba 的 b 句只改一个维度 | 仍能认出与 a 的关系 |

## 图示：三种比例

```svg
<svg viewBox="0 0 640 200" xmlns="http://www.w3.org/2000/svg">
  <g font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">
    <text x="24" y="22">重复让人记住，对比让人保持兴趣 —— 关键是比例</text>
  </g>

  <g transform="translate(52,52)">
    <text x="0" y="0" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">全重复</text>
    <text x="120" y="0" font-family="system-ui,sans-serif" font-size="13" fill="#5B7FA8">a  a  a  a</text>
    <text x="300" y="0" font-family="system-ui,sans-serif" font-size="10.5" fill="#5B7FA8">单调，像练习</text>

    <text x="0" y="42" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">全对比</text>
    <text x="120" y="42" font-family="system-ui,sans-serif" font-size="13" fill="#E07A3F">a  b  c  d</text>
    <text x="300" y="42" font-family="system-ui,sans-serif" font-size="10.5" fill="#E07A3F">难记，像散句</text>

    <text x="0" y="84" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">重复加变化</text>
    <text x="120" y="84" font-family="system-ui,sans-serif" font-size="13" fill="#E8C547">a  a  b  a</text>
    <text x="300" y="84" font-family="system-ui,sans-serif" font-size="10.5" fill="#E8C547">易记且不腻</text>

    <text x="0" y="130" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">
      有效对比只改一个维度，保留一个坐标 —— 听众才认得出"同一首曲子的另一面"
    </text>
  </g>
</svg>
```

## 听一听：短句的重复

先听一条短句，再在脑中把它重复一次，然后想象第三句只把轮廓倒过来。
这就是 aaba 的最小模型：重复建立记忆，变化提供新鲜感。

```audiolab
{"type":"scale","notes":["C4","D4","E4","G4","E4","D4","C4"],"label":"a 句：先记住它，再想象重复与变化","label_en":"Phrase a: remember it, then imagine repetition and change","hint":"听完后在脑中重复两次，再想第三句怎么变","hint_en":"After listening, repeat it twice internally, then imagine how a third phrase changes","gap":0.42}
```

## 常见误解

- 「好旋律必须句句不同」 → 完全没有重复就难以形成记忆；《小星星》靠 aaba 流传。
- 「重复就是偷懒」 → 重复是建立结构记忆的手段，关键是重复与变化的比例。
- 「对比要换得越多越好」 → 同时换掉轮廓、节奏与音区会失去坐标；只改一个维度更有效，见 [[concept:thematic-development|主题展开]]。
- 「记住与否只取决于旋律长短」 → 短句有清楚的比例也能极易记，《欢乐颂》就是例子。
:::

::: en
A melody that is hard to remember and one that wears out its welcome usually fail for the same reason: the ratio
of repetition to change is off. Repetition makes a melody memorable; contrast keeps it interesting. They are not
an either-or choice.

## Core insight: memorability comes from a ratio

A melody with almost no repetition is like a string of scattered sentences; one that repeats too much becomes an
exercise. What works is repetition with change — the aaba shape of Twinkle is the model.

| Ratio | Effect |
|---|---|
| almost no repetition | hard to remember, scattered |
| complete repetition | monotonous, exercise-like |
| repetition with change | memorable without weariness |

This matches the judgement in [[concept:melody|the making of a melody]] and underlies many structures in
[[concept:song-form|song form]].

## Why contrast needs a surviving coordinate

If contrast changes every parameter at once, the listener loses the reference and the melody becomes an unrelated
new sentence. Effective contrast usually changes one dimension while keeping another.

| Contrast | Kept | Changed |
|---|---|---|
| contour | rhythm and phrase structure | rising turned into falling |
| rhythm | pitch contour | sparse turned into dense |
| register | contour and rhythm | the whole line moved up or down |

The surviving coordinate lets the listener recognise "another side of the same piece".

## Next step: three ratios from four phrases

Take a four-bar theme and make three arrangements: aaaa, abcd and aaba. Compare which is easiest to remember and
which becomes tiresome fastest.

| Stage | Task | Criterion |
|---|---|---|
| one | write the three four-phrase structures | structure labels clear |
| two | reproduce after listening | most phrases remembered is best |
| three | change only one dimension in aaba's b | relation to a still audible |

## Diagram: three ratios

```svg
<svg viewBox="0 0 640 200" xmlns="http://www.w3.org/2000/svg">
  <g font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">
    <text x="24" y="22">Repetition makes it memorable, contrast keeps it alive — the ratio is the point</text>
  </g>

  <g transform="translate(52,52)">
    <text x="0" y="0" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">All repeated</text>
    <text x="120" y="0" font-family="system-ui,sans-serif" font-size="13" fill="#5B7FA8">a  a  a  a</text>
    <text x="300" y="0" font-family="system-ui,sans-serif" font-size="10.5" fill="#5B7FA8">monotonous, exercise-like</text>

    <text x="0" y="42" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">All contrast</text>
    <text x="120" y="42" font-family="system-ui,sans-serif" font-size="13" fill="#E07A3F">a  b  c  d</text>
    <text x="300" y="42" font-family="system-ui,sans-serif" font-size="10.5" fill="#E07A3F">hard to remember, scattered</text>

    <text x="0" y="84" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">Repetition with change</text>
    <text x="120" y="84" font-family="system-ui,sans-serif" font-size="13" fill="#E8C547">a  a  b  a</text>
    <text x="300" y="84" font-family="system-ui,sans-serif" font-size="10.5" fill="#E8C547">memorable without weariness</text>

    <text x="0" y="130" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">
      Effective contrast changes one dimension and keeps a coordinate — another side of the same piece
    </text>
  </g>
</svg>
```

## Listen: repetition of a short phrase

Hear a short phrase, repeat it twice internally, then imagine a third phrase with only its contour turned
around. That is the smallest aaba model: repetition builds memory, change supplies freshness.

```audiolab
{"type":"scale","notes":["C4","D4","E4","G4","E4","D4","C4"],"label":"Phrase a: remember it, then imagine repetition and change","label_en":"Phrase a: remember it, then imagine repetition and change","hint":"After listening, repeat it twice internally, then imagine how a third phrase changes","hint_en":"After listening, repeat it twice internally, then imagine how a third phrase changes","gap":0.42}
```

## Common misconceptions

- "A good melody must have a different phrase each time." With no repetition it is hard to form memory; Twinkle travels on aaba.
- "Repetition is laziness." Repetition builds structural memory; what matters is its ratio to change.
- "Contrast should change as much as possible." Changing contour, rhythm and register at once removes the coordinate; one dimension is more effective — see [[concept:thematic-development|thematic development]].
- "Memorability depends only on length." A short phrase with a clear ratio can be extremely memorable, as the Ode of Joy shows.
:::
