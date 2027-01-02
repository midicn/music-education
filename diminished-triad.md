---
id: diminished-triad
site: theo
cat: T4
title: 减三和弦
title_en: Diminished Triad
summary: 两个小三度叠置，根音与五音相隔减五度
summary_en: Two stacked minor thirds, with a diminished fifth between root and fifth
level: standard
example_mode: constructed
example_basis: C减三和弦以C-E♭-G♭构成，相邻叠置两个小三度。
tags: [乐理, 和弦, 和声]
tags_en: [theory, chord, harmony]
alias: [减三和弦, diminished triad]
order: 18
links:
  - "[[concept:triad]]"
  - "[[concept:major-triad]]"
  - "[[concept:minor-triad]]"
  - "[[concept:harmonic-minor]]"
  - "[[concept:scale-harmony]]"
  - "[[concept:half-diminished-seventh]]"
instances:
  - giantmidi-006222 | 琶音与终止式练习素材：在谱面定位减三和弦的两个叠置小三度，再对照 MIDI 结果音高 | Arpeggio and cadence study material — locate the two stacked minor thirds in the score and compare with the sounding pitches
  - aria-002678 | 巴赫 d 小调托卡塔与赋格：听减三和弦在短促经过句中的紧张感，再回看谱面确认音程 | Bach Toccata and Fugue in D minor — hear the tension of a diminished triad in rapid passing figures, then confirm the intervals in the score
  - aria-114537 | 巴赫 c 小调帕萨卡利亚：在变奏的低音与内声部里寻找减三和弦式的紧张音响，对照主和弦的稳定收束 | Bach Passacaglia in C minor — locate diminished-triad tension in the variations' bass and inner voices, then compare it with the stable tonic close
sources:
  - "https://musictheory.pugetsound.edu/mt21c/DiatonicChordsInMinor.html"
  - "https://hybrid-pedagogy.github.io/openmusictheory/triads.html"
  - 减三和弦 = 小三度 + 小三度，根音到五音为减五度，属和声学通则
  - 大调音阶上仅第 7 级为减三和弦、小调第 2 级与第 7 级常为减三和弦，为通行和声学表述
updated: 2027-01-02
reviewed_on: 2026-12-16
next_review: 2027-06-14
freshness: current
source_level: B
content_type: article
---

::: zh
减三和弦的结构是**两个小三度叠起来**。

> C–E♭–G♭：C 到 E♭ 是小三度，E♭ 到 G♭ 也是小三度。

它和 [[concept:major-triad|大三和弦]]、[[concept:minor-triad|小三和弦]] 的差别集中在**五音**。
前两者的根音到五音都是**纯五度**，减三和弦是**减五度**。
两者只差半个音，而这半个音把"稳定"抽走了。

| 要素 | 大三 / 小三和弦 | 减三和弦 |
|---|---|---|
| 根音到五音 | 纯五度（7 半音） | **减五度**（6 半音） |
| 内部是否含增四度关系 | 否 | **根音到五音本身就是三全音** |
| 听感 | 可以站住 | 功能和声中常需继续进行 |

## 它几乎总在"解决"的路上

减三和弦是功能性和弦。它本身很少作为目标，主要作用是把音乐推向下一个和弦。

| 出现位置 | 解决方向 |
|---|---|
| **大调第 7 级**（vii°） | 根音是导音 → 强烈指向 I 级 |
| **自然小调第 2 级**（ii°） | 常作属和弦前的准备 |
| **和声小调升高后的第 7 级**（vii°） | 根音为导音，常指向 i |

大调的第 7 级减三和弦常承担导和弦功能，但不表示其他和弦没有张力，也不表示每个终止都必须经过减三和弦。例如 C 大调的 G–B–D 接 C–E–G，就是不使用减三和弦的 V–I。

## 图示：五音低了半个音

```svg
<svg viewBox="0 0 640 186" xmlns="http://www.w3.org/2000/svg">
  <g font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">
    <text x="24" y="22">三音已经低了，五音再低半个音 —— 稳定感就没了</text>
  </g>

  <g transform="translate(48,56)">
    <g font-family="Georgia,serif" font-size="13" text-anchor="middle">
      <text x="0" y="0" fill="#6E6A64">C</text><text x="80" y="0" fill="#6E6A64">E♭</text><text x="170" y="0" fill="#6E6A64">G</text>
      <text x="300" y="0" fill="#C0504A">C</text><text x="380" y="0" fill="#C0504A">E♭</text><text x="470" y="0" fill="#C0504A">G♭</text>
    </g>
    <g stroke="#6E6A64" stroke-width="1.2">
      <line x1="0" y1="14" x2="170" y2="14"/><line x1="0" y1="10" x2="0" y2="18"/><line x1="170" y1="10" x2="170" y2="18"/>
    </g>
    <g stroke="#C0504A" stroke-width="1.2">
      <line x1="300" y1="14" x2="470" y2="14"/><line x1="300" y1="10" x2="300" y2="18"/><line x1="470" y1="10" x2="470" y2="18"/>
    </g>
    <g font-family="system-ui,sans-serif" font-size="11">
      <text x="0" y="40" fill="#6E6A64">小三和弦：根音到五音 = 纯五度</text>
      <text x="300" y="40" fill="#C0504A">减三和弦：根音到五音 = 减五度</text>
      <text x="0" y="66" fill="#6E6A64">骨架还在，可以站住</text>
      <text x="300" y="66" fill="#C0504A">骨架被削去一半，必须解决</text>
      <text x="0" y="90" fill="#5B7FA8">另：减三和弦的根音到五音是增四度 / 减五度关系 —— 三全音本身就是最强的推动力</text>
    </g>
  </g>
</svg>
```

## 听一听：减三和弦

先听整体，不稳、有推力；再点「分解」，听五音被压低的位置。

```audiolab
{"type":"chord","root":"C4","quality":"dim","inversion":0,"label":"减三和弦（C–E♭–G♭）","label_en":"Diminished triad (C–E♭–G♭)","hint":"整体 / 分解 / 宽排列","hint_en":"Block, arpeggio, open"}
```

## 常见误解

- 「减三和弦是"坏"的和弦」 → 它是功能性和弦。它常用于导向主和弦，但正格终止也可直接使用属三和弦。
- 「大调音阶上有好几个减三和弦」 → 只有一个（第 7 级）。自然小调只有第 2 级；和声小调还会在升高后的第 7 级产生减三和弦。
- 「减三和弦与减七和弦是一回事」 → 减三和弦三个音，减七和弦四个音。后者见 [[concept:diminished-seventh|减七和弦]]。
- 「加了七音就变成减七和弦」 → 加小七度是半减七和弦（见 [[concept:half-diminished-seventh|半减七和弦]]）。要加减七度才是减七和弦。

## 相关条目与对照

[[concept:triad|三和弦]]；[[concept:interval|音程]]；[[concept:augmented-diminished|增音程与减音程]]。
:::

::: en
A diminished triad is **two minor thirds stacked**:

> C–E♭–G♭: C to E♭ is a minor third, and E♭ to G♭ is a minor third again

Its difference from the major and minor triads lies in the **fifth**: in both of those, root to fifth is a
**perfect fifth**, while here it is a **diminished fifth** — one semitone narrower.

That one semitone takes away the stability:

| Element | Major / minor triad | Diminished triad |
|---|---|---|
| Root to fifth | perfect fifth (7 semitones) | **diminished fifth** (6) |
| Internal tritone | no | **root to fifth is itself a tritone** |
| Impression | can stand | often continues in functional harmony |

## It is almost always on its way somewhere

The diminished triad is a functional chord: it is rarely the destination, and mostly propels the music into
the next chord.

| Position | Where it resolves |
|---|---|
| **degree 7 in major** (vii°) | the root is the leading tone → strongly points to I |
| **degree 2 in natural minor** (ii°) | commonly prepares the dominant |
| **raised degree 7 in harmonic minor** (vii°) | leading-tone root commonly points to i |

The major scale has one diminished triad, on degree 7, often used as a leading-tone chord. This does not make all other chords tension-free or make a diminished triad obligatory at a cadence: G–B–D to C–E–G supplies V–I in C major without one.

## Diagram: the fifth drops one semitone

```svg
<svg viewBox="0 0 640 186" xmlns="http://www.w3.org/2000/svg">
  <g font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">
    <text x="24" y="22">The third is already low; drop the fifth as well and stability disappears</text>
  </g>

  <g transform="translate(48,56)">
    <g font-family="Georgia,serif" font-size="13" text-anchor="middle">
      <text x="0" y="0" fill="#6E6A64">C</text><text x="80" y="0" fill="#6E6A64">E♭</text><text x="170" y="0" fill="#6E6A64">G</text>
      <text x="300" y="0" fill="#C0504A">C</text><text x="380" y="0" fill="#C0504A">E♭</text><text x="470" y="0" fill="#C0504A">G♭</text>
    </g>
    <g stroke="#6E6A64" stroke-width="1.2">
      <line x1="0" y1="14" x2="170" y2="14"/><line x1="0" y1="10" x2="0" y2="18"/><line x1="170" y1="10" x2="170" y2="18"/>
    </g>
    <g stroke="#C0504A" stroke-width="1.2">
      <line x1="300" y1="14" x2="470" y2="14"/><line x1="300" y1="10" x2="300" y2="18"/><line x1="470" y1="10" x2="470" y2="18"/>
    </g>
    <g font-family="system-ui,sans-serif" font-size="11">
      <text x="0" y="40" fill="#6E6A64">minor triad: root to fifth is a perfect fifth</text>
      <text x="300" y="40" fill="#C0504A">diminished triad: root to fifth is a diminished fifth</text>
      <text x="0" y="66" fill="#6E6A64">the frame holds; the chord can stand</text>
      <text x="300" y="66" fill="#C0504A">half the frame is gone; it must resolve</text>
      <text x="0" y="90" fill="#5B7FA8">Also: root to fifth is a tritone — and that interval is the strongest driving force there is</text>
    </g>
  </g>
</svg>
```

## Listen: the diminished triad

Hear the block first (unstable, pushing), then press Arpeggio to hear where the fifth is squeezed down.

```audiolab
{"type":"chord","root":"C4","quality":"dim","inversion":0,"label":"减三和弦（C–E♭–G♭）","label_en":"Diminished triad (C–E♭–G♭)","hint":"整体 / 分解 / 宽排列","hint_en":"Block, arpeggio, open"}
```

## Common misconceptions

- "A diminished triad is a bad chord." It is a functional chord. It often leads to tonic, but authentic cadences can also use a dominant triad without it.
- "A major scale contains several diminished triads." Exactly one, on degree 7. Natural minor has one, on degree 2; harmonic minor also has one on its raised degree 7.
- "A diminished triad and a diminished seventh are the same." Three notes versus four — see [[concept:diminished-seventh|diminished seventh]].
- "Add a seventh and it becomes diminished." Adding a minor seventh gives a half-diminished seventh (see [[concept:half-diminished-seventh|half-diminished seventh]]); only a diminished seventh completes the diminished seventh chord.

## Related entries and comparisons

[[concept:triad|三和弦]]；[[concept:interval|音程]]；[[concept:augmented-diminished|增音程与减音程]]。
:::
