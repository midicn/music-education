---
id: major-triad
site: theo
cat: T4
title: 大三和弦
title_en: Major Triad
summary: 原位密集排列为大三度加小三度，性质不因转位而改变
summary_en: A major third beneath a minor third in close root position, retaining its quality when inverted
level: standard
example_mode: constructed
example_basis: C大三和弦以C-E-G构成，根音上方为大三度和纯五度。
tags: [乐理, 和弦, 和声]
tags_en: [theory, chord, harmony]
alias: [大三和弦, major triad]
order: 14
links:
  - "[[concept:triad]]"
  - "[[concept:minor-triad]]"
  - "[[concept:major-scale]]"
  - "[[concept:harmonic-function]]"
instances:
  - pdmx-000607 | 莫扎特《Ah vous dirai-je maman》主题与变奏的MIDI，可比较同一主题在不同变奏中的和弦色彩 | MIDI of Mozart’s Ah vous dirai-je maman theme and variations, for comparing changes of chord colour across variants of one theme
sources:
  - "https://musictheory.pugetsound.edu/mt21c/DiatonicChordsInMinor.html"
  - "https://hybrid-pedagogy.github.io/openmusictheory/triads.html"
  - 大三和弦 = 大三度 + 小三度，根音到五音为纯五度，属和声学通则
  - 大三和弦在主—属功能关系中的核心地位，为通行和声学表述
updated: 2027-01-02
reviewed_on: 2026-11-02
next_review: 2027-05-01
freshness: current
source_level: B
content_type: article
---

::: zh
大三和弦只有一句话：**大三度在下，小三度在上**。

> C–E–G：C 到 E 是大三度（4 个半音），E 到 G 是小三度（3 个半音）

它听起来"稳"，有三个可验证的原因：

| 原因 | 说明 |
|---|---|
| **含纯五度** | 根音到五音是纯五度（7 个半音），是除八度外最协和的音程 |
| **含大三度** | 根音到三音是大三度，泛音列里第 4、5、6 分音正好就是这个结构（见 [[concept:harmonic-series|泛音列]]） |
| **不含半音冲突** | 三个音之间是大三度与小三度，没有小二度或增四度那种强张力 |

原位密集排列中没有半音并置，不等于没有和声倾向。和弦在调内的功能、低音与前后连接，仍会影响稳定程度。

## 它在哪里出现

**任何大调音阶上都有三个大三和弦**：I 级、IV 级、V 级。
这三级就是调性的骨架（主—下属—属），也是几乎所有古典作品的和声主干
（见 [[concept:harmonic-function|和声功能]]）。

自然小调同样有三个大三和弦：III、VI、VII 级都是大三和弦 ——
这也是小调作品里"忽然亮一下"的常见来源。

## 与[[concept:minor-triad|小三和弦]]的唯一差别

把大三和弦的**三音降低半个音**，就得到小三和弦：

> 大三：C–E–G　　小三：C–E♭–G

三音降低半音改变和弦的性质；是否稳定还要看调性位置。C–E–G 在 C 大调中可作主和弦，在 F 大调中却可作属和弦，指向 F–A–C。

## 图示：一个音之差

```svg
<svg viewBox="0 0 640 176" xmlns="http://www.w3.org/2000/svg">
  <g font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">
    <text x="24" y="22">根音与五音不动，只把三音降半个音</text>
  </g>

  <g transform="translate(48,56)">
    <g font-family="Georgia,serif" font-size="13" text-anchor="middle">
      <text x="0" y="0" fill="#E07A3F">C</text><text x="90" y="0" fill="#E07A3F">E</text><text x="180" y="0" fill="#E07A3F">G</text>
      <text x="300" y="0" fill="#5B7FA8">C</text><text x="390" y="0" fill="#5B7FA8">E♭</text><text x="480" y="0" fill="#5B7FA8">G</text>
    </g>
    <g stroke="#E07A3F" stroke-width="1.2">
      <line x1="0" y1="14" x2="90" y2="14"/><line x1="0" y1="10" x2="0" y2="18"/><line x1="90" y1="10" x2="90" y2="18"/>
      <line x1="90" y1="14" x2="180" y2="14"/>
    </g>
    <g stroke="#5B7FA8" stroke-width="1.2">
      <line x1="300" y1="14" x2="390" y2="14"/><line x1="300" y1="10" x2="300" y2="18"/><line x1="390" y1="10" x2="390" y2="18"/>
    </g>
    <g font-family="system-ui,sans-serif" font-size="11">
      <text x="0" y="40" fill="#E07A3F">大三度（4 半音）</text>
      <text x="300" y="40" fill="#5B7FA8">小三度（3 半音）</text>
      <text x="0" y="62" fill="#6E6A64">根音到五音：两者都是纯五度（7 半音）—— 骨架不变</text>
      <text x="0" y="84" fill="#6E6A64">变化的只有三音，于是明亮与暗淡互换</text>
    </g>
  </g>
</svg>
```

## 听一听：大三和弦

```audiolab
{"type":"chord","root":"C4","quality":"maj","inversion":0,"label":"C 大三和弦","label_en":"C major triad","hint":"整体 / 分解 / 宽排列","hint_en":"Block, arpeggio, open"}
```

## 常见误解

- 「大三和弦是"高兴"的和弦」 → 它提供的是稳定。用大三和弦写哀歌很常见。
- 「大调里所有和弦都是大三和弦」 → 七个级数里只有三个（I、IV、V）是。
- 「大三度在下就是大三和弦」 → 还要看上方那个三度是小三度。两个都大就是增三和弦。
- 「转位之后就不是大三和弦了」 → 性质由构成音决定，转位只改低音，不改性质。
:::

::: en
A major triad in one line: **a major third below, a minor third above.**

> C–E–G: C to E is a major third (4 semitones), E to G is a minor third (3)

It sounds stable for three verifiable reasons:

| Reason | Explanation |
|---|---|
| **It contains a perfect fifth** | Root to fifth is 7 semitones, the most consonant interval after the octave |
| **It contains a major third** | Root to third is major, and partials 4, 5 and 6 of the harmonic series are exactly this shape (see [[concept:harmonic-series|harmonic series]]) |
| **It contains no semitone clash** | The internal intervals are a major and a minor third — no minor second or tritone pulling for resolution |

A close-position root-position triad contains no adjacent semitone, but this does not remove harmonic direction. Its tonal function, bass and surrounding chords still affect stability.

## Where it appears

**Every major scale contains three major triads**: on degrees I, IV and V. Those three are the tonal skeleton
(tonic, subdominant, dominant) and the harmonic backbone of nearly all classical music
(see [[concept:harmonic-function|harmonic function]]).

Natural minor also has three major triads: degrees III, VI and VII are major triads — which is a common source of
those sudden brightenings in minor-key music.

## The one difference from a [[concept:minor-triad|minor triad]]

Lower the **third** by a semitone and you have a minor triad:

> major: C–**E**–G　　 minor: C–E♭–G

Lowering the third changes chord quality; stability also depends on tonal position. C–E–G can be tonic in C major, but dominant in F major, leading to F–A–C.

## Diagram: one note apart

```svg
<svg viewBox="0 0 640 176" xmlns="http://www.w3.org/2000/svg">
  <g font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">
    <text x="24" y="22">Root and fifth stay put; only the third drops a semitone</text>
  </g>

  <g transform="translate(48,56)">
    <g font-family="Georgia,serif" font-size="13" text-anchor="middle">
      <text x="0" y="0" fill="#E07A3F">C</text><text x="90" y="0" fill="#E07A3F">E</text><text x="180" y="0" fill="#E07A3F">G</text>
      <text x="300" y="0" fill="#5B7FA8">C</text><text x="390" y="0" fill="#5B7FA8">E♭</text><text x="480" y="0" fill="#5B7FA8">G</text>
    </g>
    <g stroke="#E07A3F" stroke-width="1.2">
      <line x1="0" y1="14" x2="90" y2="14"/><line x1="0" y1="10" x2="0" y2="18"/><line x1="90" y1="10" x2="90" y2="18"/>
      <line x1="90" y1="14" x2="180" y2="14"/>
    </g>
    <g stroke="#5B7FA8" stroke-width="1.2">
      <line x1="300" y1="14" x2="390" y2="14"/><line x1="300" y1="10" x2="300" y2="18"/><line x1="390" y1="10" x2="390" y2="18"/>
    </g>
    <g font-family="system-ui,sans-serif" font-size="11">
      <text x="0" y="40" fill="#E07A3F">major third (4 semitones)</text>
      <text x="300" y="40" fill="#5B7FA8">minor third (3 semitones)</text>
      <text x="0" y="62" fill="#6E6A64">Root to fifth is a perfect fifth in both (7 semitones) — the frame is unchanged</text>
      <text x="0" y="84" fill="#6E6A64">Only the third moves, and bright and dark trade places</text>
    </g>
  </g>
</svg>
```

## Listen: the major triad

```audiolab
{"type":"chord","root":"C4","quality":"maj","inversion":0,"label":"C 大三和弦","label_en":"C major triad","hint":"整体 / 分解 / 宽排列","hint_en":"Block, arpeggio, open"}
```

## Common misconceptions

- "A major triad is a happy chord." It supplies stability. Laments written in major triads are common.
- "In a major key all the chords are major." Only three of the seven degrees (I, IV, V) are.
- "A major third on the bottom makes a major triad." The upper third must be minor too. Two major thirds make an augmented triad.
- "Inverting it stops it being a major triad." Quality is fixed by the notes; inversion changes only the bass.
:::
