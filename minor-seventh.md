---
id: minor-seventh
site: theo
cat: T4
title: 小七和弦
title_en: Minor Seventh
summary: 小三和弦加小七度，和声作用须结合调性位置与风格判断
summary_en: A minor triad plus a minor seventh, whose function depends on tonal position and style
level: standard
example_mode: constructed
example_basis: C小七和弦以C-E♭-G-B♭构成，根音到七音为小七度。
tags: [乐理, 和弦, 和声]
tags_en: [theory, chord, harmony]
alias: [小七和弦, minor seventh, min7, m7]
order: 30
links:
  - "[[concept:seventh-chord]]"
  - "[[concept:minor-triad]]"
  - "[[concept:dominant-seventh]]"
  - "[[concept:major-seventh]]"
  - "[[concept:half-diminished-seventh]]"
  - "[[concept:scale-harmony]]"
instances:
  - giantmidi-006222 | 琶音与终止式练习素材：在谱面找出小三和弦加小七度的四音叠置，并核对根音到七音的小七度 | Arpeggio and cadence study material — locate a minor triad plus minor seventh and check the minor seventh from root to seventh
  - giantmidi-003263 | 萨蒂《三首吉姆诺佩迪》：听平稳低音上方的和弦色彩，作为小七和弦柔和、少紧张的听辨对照 | Satie Trois Gymnopédies — hear the calm chord colours above a steady bass as a soft, low-tension contrast for minor-seventh listening
  - pdmx-000373 | 萨蒂《吉姆诺佩迪第一号》（另一录音版本）：反复聆听同一小七和弦色彩的柱式与分解形态，比较不同触键下的紧张度 | Satie Gymnopédie No. 1 (another recording) — revisit the same minor-seventh colour in blocked and broken forms and compare tension across touch
sources:
  - "https://hybrid-pedagogy.github.io/openmusictheory/triads.html"
  - 小七和弦 = 小三和弦 + 小七度，属和声学通则
  - 小七和弦在大调 ii / iii / vi 级与小调 i / iv / v 级上自然产生，为通行和声学表述
updated: 2027-01-02
reviewed_on: 2026-12-16
next_review: 2027-06-14
freshness: current
source_level: B
content_type: article
---

::: zh
小七和弦是**小三和弦 + 小七度**：

> C 小七 = C–E♭–G–B♭

它是四种常用七和弦里**最温和**的一个 —— 因为它把两个"偏暗"的成分（小三度、小七度）放在一起，
反而没有尖锐的冲突音。

## 它出现得最多

按 [[concept:scale-harmony|音阶的和声含义]] 叠三度：

| 音阶 | 自然产生小七和弦的级数 |
|---|---|
| **大调** | 第 2、3、6 级（ii7 / iii7 / vi7）—— 三个 |
| **自然小调** | 第 1、4、5 级（i7 / iv7 / v7）—— 三个 |

对比一下另外两条：

- [[concept:major-seventh|大七和弦]]：大调只有 **2** 个（第 1、4 级）
- [[concept:half-diminished-seventh|半减七]]：大调只有 **1** 个（第 7 级）

大调七个调内七和弦中有三个小七和弦，但数量不能直接推出作品中的使用频率。爵士常用的 ii7–V7–Imaj7 中，三个和弦都是七和弦：在 C 大调为 Dm7–G7–Cmaj7。

## 七音的角色

| 和弦 | 七音 | 处理方式 |
|---|---|---|
| 属七 | 小七度 | 七音通常级进下行；导音是和弦的三音 |
| **小七** | 小七度 | 传统声部写作常下行解决；作为色彩和弦时可更自由 |

以 C 大调的 G7–C 为例，G7 的七音 F 通常下行到 E，三音 B 才是上行到 C 的导音。传统声部写作中，小七和弦的七音也通常下行解决；爵士与流行音乐可把小七和弦当作色彩使用，处理更自由。

## 图示：三条七和弦的"稳—推"光谱

```svg
<svg viewBox="0 0 640 196" xmlns="http://www.w3.org/2000/svg">
  <g font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">
    <text x="24" y="22">从"可以停留"到"必须走"：三条常用七和弦的位置</text>
  </g>

  <g transform="translate(44,60)">
    <line x1="0" y1="0" x2="520" y2="0" stroke="#343439" stroke-width="1.2"/>
    <g stroke="#343439"><line x1="0" y1="-6" x2="0" y2="6"/><line x1="520" y1="-6" x2="520" y2="6"/></g>
    <g font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">
      <text x="0" y="24">可以停留</text><text x="520" y="24" text-anchor="end">必须解决</text>
    </g>
    <g fill="#5B7FA8"><circle cx="60" cy="0" r="6"/></g>
    <text x="60" y="-16" font-family="system-ui,sans-serif" font-size="11.5" fill="#5B7FA8" text-anchor="middle">小七</text>
    <text x="60" y="46" font-family="system-ui,sans-serif" font-size="10.5" fill="#6E6A64" text-anchor="middle">无三全音</text>
    <g fill="#E8C547"><circle cx="270" cy="0" r="6"/></g>
    <text x="270" y="-16" font-family="system-ui,sans-serif" font-size="11.5" fill="#E8C547" text-anchor="middle">大七</text>
    <text x="270" y="46" font-family="system-ui,sans-serif" font-size="10.5" fill="#6E6A64" text-anchor="middle">悬置（几乎到达）</text>
    <g fill="#E07A3F"><circle cx="460" cy="0" r="6"/></g>
    <text x="460" y="-16" font-family="system-ui,sans-serif" font-size="11.5" fill="#E07A3F" text-anchor="middle">属七</text>
    <text x="460" y="46" font-family="system-ui,sans-serif" font-size="10.5" fill="#6E6A64" text-anchor="middle">含三全音</text>
    <text x="0" y="82" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">
      竖轴不是"好坏"，而是"这个和弦是否要求你继续往下走"
    </text>
  </g>
</svg>
```

## 听一听：小七和弦

听它与属七的差别 —— 同样是小七度，少了三全音之后，推力明显减弱。

```audiolab
{"type":"chord","root":"C4","quality":"min7","inversion":0,"label":"小七和弦（C–E♭–G–B♭）","label_en":"Minor seventh (C–E♭–G–B♭)","hint":"整体 / 分解 / 宽排列","hint_en":"Block, arpeggio, open"}
```

## 常见误解

- 「小七和弦带"小"所以是不协和的」 → 它恰恰是最温和的一条，因为不含三全音。
- 「小七度都要解决」 → 传统声部写作通常要求七音下行解决；爵士、流行中的处理还要看和弦功能及风格。
- 「小七和弦是从小三和弦推导的」 → 更准确地说，它和另外几种七和弦一样，是在音阶上叠三度的自然产物。
- 「和弦越复杂越不稳定」 → 不稳定来自具体音程（尤其三全音），不来自音的数量。九和弦、十三和弦都可能很稳定。
:::

::: en
A minor seventh is **a minor triad plus a minor seventh**:

> C minor seventh = C–E♭–G–B♭

It is the **gentlest** of the four common seventh chords — because it pairs two already-dark elements (a minor
third and a minor seventh) and contains no sharp internal clash.

## It is the most common one

Stack thirds by [[concept:scale-harmony|scale degree]]:

| Scale | Degrees that produce a minor seventh naturally |
|---|---|
| **major** | degrees 2, 3 and 6 (ii7, iii7, vi7) — three of them |
| **natural minor** | degrees 1, 4 and 5 (i7, iv7, v7) — three of them |

Compare the neighbours:

- [[concept:major-seventh|major seventh]]: only **2** in a major scale (degrees 1 and 4)
- [[concept:half-diminished-seventh|half-diminished]]: only **1** (degree 7)

Three of the seven diatonic seventh chords in major have minor-seventh quality; that count alone does not establish their frequency in repertoire. In the jazz progression ii7–V7–Imaj7, all three are seventh chords: Dm7–G7–Cmaj7 in C major.

## What the seventh does

| Chord | Seventh | Treatment |
|---|---|---|
| dominant seventh | minor seventh | the seventh usually descends by step; the third is the leading tone |
| **minor seventh** | minor seventh | normally resolves downward in traditional part writing; freer as a colour chord |

In G7–C, the chordal seventh F normally descends to E; the third B is the leading tone that rises to C. In traditional part writing, the seventh of a minor seventh chord also normally resolves downward. Jazz and pop allow freer treatment when the chord is used as a colour.

## Diagram: the rest-to-push spectrum

```svg
<svg viewBox="0 0 640 196" xmlns="http://www.w3.org/2000/svg">
  <g font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">
    <text x="24" y="22">From "can rest" to "must move": where the common seventh chords sit</text>
  </g>

  <g transform="translate(44,60)">
    <line x1="0" y1="0" x2="520" y2="0" stroke="#343439" stroke-width="1.2"/>
    <g stroke="#343439"><line x1="0" y1="-6" x2="0" y2="6"/><line x1="520" y1="-6" x2="520" y2="6"/></g>
    <g font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">
      <text x="0" y="24">can rest</text><text x="520" y="24" text-anchor="end">must resolve</text>
    </g>
    <g fill="#5B7FA8"><circle cx="60" cy="0" r="6"/></g>
    <text x="60" y="-16" font-family="system-ui,sans-serif" font-size="11.5" fill="#5B7FA8" text-anchor="middle">minor 7th</text>
    <text x="60" y="46" font-family="system-ui,sans-serif" font-size="10.5" fill="#6E6A64" text-anchor="middle">no tritone</text>
    <g fill="#E8C547"><circle cx="270" cy="0" r="6"/></g>
    <text x="270" y="-16" font-family="system-ui,sans-serif" font-size="11.5" fill="#E8C547" text-anchor="middle">major 7th</text>
    <text x="270" y="46" font-family="system-ui,sans-serif" font-size="10.5" fill="#6E6A64" text-anchor="middle">suspended, nearly arrived</text>
    <g fill="#E07A3F"><circle cx="460" cy="0" r="6"/></g>
    <text x="460" y="-16" font-family="system-ui,sans-serif" font-size="11.5" fill="#E07A3F" text-anchor="middle">dominant 7th</text>
    <text x="460" y="46" font-family="system-ui,sans-serif" font-size="10.5" fill="#6E6A64" text-anchor="middle">contains a tritone</text>
    <text x="0" y="82" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">
      The axis is not good versus bad, but whether the chord asks you to keep going
    </text>
  </g>
</svg>
```

## Listen: the minor seventh

Hear how it differs from the dominant seventh — the same minor seventh, but without a tritone the push is
visibly weaker.

```audiolab
{"type":"chord","root":"C4","quality":"min7","inversion":0,"label":"小七和弦（C–E♭–G–B♭）","label_en":"Minor seventh (C–E♭–G–B♭)","hint":"整体 / 分解 / 宽排列","hint_en":"Block, arpeggio, open"}
```

## Common misconceptions

- "The word minor makes it dissonant." It is the gentlest of the four, precisely because it has no tritone.
- "Every minor seventh must resolve." Traditional part writing normally resolves chordal sevenths downward; jazz and pop treatment also depends on function and style.
- "A minor seventh is derived from a minor triad." More accurately, it — like the others — arises from stacking thirds on a scale.
- "More complex chords are more unstable." Instability comes from specific intervals (especially the tritone), not from the number of notes. Ninths and thirteenths can be perfectly stable.
:::
