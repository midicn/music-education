---
id: whole-tone
site: theo
cat: T3
title: 全音音阶
title_en: Whole Tone Scale
summary: 相邻音均相隔全音，每八度六个音，有两个不同的音级集合
summary_en: Six whole-tone steps per octave, forming two distinct pitch-class collections
level: standard
example_mode: constructed
example_basis: C-D-E-F♯-G♯-A♯六音将八度分为六个全音，重复C验证闭合。
tags: [乐理, 音阶, 人工音阶]
tags_en: [theory, scale, artificial]
alias: [全音阶, whole tone scale]
order: 44
links:
  - "[[concept:scale]]"
  - "[[concept:octatonic]]"
  - "[[concept:consonance]]"
  - "[[concept:perfect-interval]]"
instances:
  - maestro-000306 | 德彪西《Voiles》钢琴演奏转写，可与本页六音构造对照，并留意作品中音级材料的变化 | A piano-performance transcription of Debussy’s Voiles, to compare with the six-note construction and changes of pitch material in the piece
sources:
  - "https://hybrid-pedagogy.github.io/openmusictheory/triads.html"
  - 全音音阶由六个全音构成、八度被等分为六份，属乐理通则
  - 全音音阶在印象派（尤其德彪西）中的使用，为音乐史通行记载
updated: 2027-01-02
reviewed_on: 2026-11-02
next_review: 2027-05-01
freshness: current
source_level: B
content_type: article
---

::: zh
全音音阶的结构一句话说清：**一个八度里只放六个音，相邻两个音全是全音**。

> C 全音音阶：C D E F♯ G♯ A♯ C

它有两个立刻能听出来的后果：

1. **没有半音** → 没有导音，也没有任何"要靠向哪里"的方向感。
   相邻音之间的距离相同，听觉上一片模糊、悬浮。
2. **只有两个调** → 从 C 起和从 C♯ 起各得到一条，再往上就重复了。
   12 个半音 ÷ 2 = 6 个音，所以全音音阶**只有两条**（互为半音移位）。

## 为什么它"没有主音"

全音音阶没有半音关系，也没有大、小调中常见的导音—主音结构，因此音阶本身较少指向某一个中心。但持续低音、重音、时值和反复仍可突出某个音；不能据此断言整段音乐没有主音。

这也解释了它为什么是印象派的常用工具：要的正是"没有方向"的那种漂浮感。

## 图示：等距的六份

```svg
<svg viewBox="0 0 640 168" xmlns="http://www.w3.org/2000/svg">
  <g font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">
    <text x="24" y="22">八度被六等分：每两步之间都是全音，找不到半音的引力点</text>
  </g>

  <g transform="translate(40,56)">
    <g font-family="Georgia,serif" font-size="12" fill="#F2EEE6" text-anchor="middle">
      <text x="0" y="0">C</text><text x="80" y="0">D</text><text x="160" y="0">E</text>
      <text x="240" y="0">F♯</text><text x="320" y="0">G♯</text><text x="400" y="0">A♯</text>
      <text x="480" y="0">C</text>
    </g>
    <g stroke="#E07A3F" stroke-width="1.2">
      <line x1="0" y1="16" x2="480" y2="16"/>
    </g>
    <g font-family="system-ui,sans-serif" font-size="10.5" fill="#E07A3F" text-anchor="middle">
      <text x="40" y="30">全音</text><text x="120" y="30">全音</text><text x="200" y="30">全音</text>
      <text x="280" y="30">全音</text><text x="360" y="30">全音</text><text x="440" y="30">全音</text>
    </g>
    <text x="0" y="58" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">
      对照：大调音阶在同一跨度里放了七个音，且有两处半音 —— 那就是调性的来源
    </text>
    <text x="0" y="80" font-family="system-ui,sans-serif" font-size="11" fill="#5B7FA8">
      只有两条：从 C 起一条，从 C♯ 起一条。其余起点都是这两条的重复
    </text>
  </g>
</svg>
```

## 听一听：等距六音

先听均匀上行的六个音，再用 C 作持续低音重复音阶，比较音阶结构与低音怎样共同影响中心感。

```audiolab
{"type":"scale","notes":["C4","D4","E4","F#4","G#4","A#4","C5"],"label":"C 全音音阶","label_en":"C whole-tone scale","hint":"点「上行」听每一步都同样宽","hint_en":"Try Up — every step is exactly the same width","gap":0.40}
```

## 常见误解

- 「全音音阶有十二个调」 → 只有两条（互为半音移位），因为六个音把八度等分了。
- 「它可以当普通音阶用」 → 它缺少调性所需的不等距结构，因此难以承载属—主关系，通常作色彩用。
- 「它是德彪西发明的」 → 更早已有理论记载与零星使用；德彪西使其成为标志性语汇。
- 「没有半音就意味着协和」 → 恰恰相反。全音音阶里的增四度关系随处可见，张力反而持续存在。

## 相关条目

进一步对照：[[concept:scale]]、[[concept:octatonic]]、[[concept:consonance]]、[[concept:perfect-interval]]。
:::

::: en
The whole-tone scale in one line: **six notes to the octave, every step a whole tone.**

> C whole tone: C D E F♯ G♯ A♯ C

Two immediate consequences:

1. **No semitones** → no leading tone, and no sense of "leaning" in any direction. Every adjacent step has the same
   width, so the ear hears something blurred and suspended.
2. **Only two keys** → one starting on C, one starting on C♯; beyond that it repeats. Twelve semitones divided
   into steps of two gives six notes, so there are **only two** whole-tone scales, transpositions a semitone apart.

## Why it has no tonic

Without semitone steps or the usual major/minor leading-tone pattern, the scale alone does not strongly privilege one centre. A pedal, accent, duration or repetition can nevertheless emphasize a note; the pitch collection does not prove that a passage has no tonic.

That is exactly why Impressionism reached for it: the point is the drifting, directionless quality.

## Diagram: six equal parts

```svg
<svg viewBox="0 0 640 168" xmlns="http://www.w3.org/2000/svg">
  <g font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">
    <text x="24" y="22">The octave divided into six: every step is a whole tone, with no semitone to pull toward</text>
  </g>

  <g transform="translate(40,56)">
    <g font-family="Georgia,serif" font-size="12" fill="#F2EEE6" text-anchor="middle">
      <text x="0" y="0">C</text><text x="80" y="0">D</text><text x="160" y="0">E</text>
      <text x="240" y="0">F♯</text><text x="320" y="0">G♯</text><text x="400" y="0">A♯</text>
      <text x="480" y="0">C</text>
    </g>
    <g stroke="#E07A3F" stroke-width="1.2">
      <line x1="0" y1="16" x2="480" y2="16"/>
    </g>
    <g font-family="system-ui,sans-serif" font-size="10.5" fill="#E07A3F" text-anchor="middle">
      <text x="40" y="30">W</text><text x="120" y="30">W</text><text x="200" y="30">W</text>
      <text x="280" y="30">W</text><text x="360" y="30">W</text><text x="440" y="30">W</text>
    </g>
    <text x="0" y="58" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">
      Compare: a major scale fits seven notes into the same span, with two semitones — that is where tonality comes from
    </text>
    <text x="0" y="80" font-family="system-ui,sans-serif" font-size="11" fill="#5B7FA8">
      Only two exist: one from C, one from C♯. Any other start merely repeats them
    </text>
  </g>
</svg>
```

## Listen: six equal steps

First hear the six equal ascending steps; then repeat them over a sustained C and compare how the collection and bass together affect the sense of centre.

```audiolab
{"type":"scale","notes":["C4","D4","E4","F#4","G#4","A#4","C5"],"label":"C 全音音阶","label_en":"C whole-tone scale","hint":"点「上行」听每一步都同样宽","hint_en":"Try Up — every step is exactly the same width","gap":0.40}
```

## Common misconceptions

- "There are twelve whole-tone scales." Only two (a semitone apart), because six notes divide the octave equally.
- "It can serve as an ordinary scale." It lacks the unequal structure tonality needs, so dominant-to-tonic relations are hard to build; it is usually a colouring device.
- "Debussy invented it." Earlier theory and scattered use exist; Debussy made it a signature vocabulary.
- "No semitones means no tension." The opposite: tritone relationships are everywhere in it, so tension is constant.

## Related entries

See also: [[concept:scale]], [[concept:octatonic]], [[concept:consonance]], [[concept:perfect-interval]].
:::
