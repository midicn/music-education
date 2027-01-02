---
id: harmonic-minor
site: theo
cat: T3
title: 和声小调
title_en: Harmonic Minor Scale
summary: 自然小调升高第七级，第六至第七级之间形成增二度
summary_en: Natural minor with a raised seventh, creating an augmented second between degrees six and seven
level: standard
example_mode: constructed
example_basis: C-D-E♭-F-G-A♭-B-C中，第六至第七级为A♭-B增二度。
tags: [乐理, 音阶, 小调]
tags_en: [theory, scale, minor]
alias: [和声小调, harmonic minor]
order: 36
links:
  - "[[concept:minor-scale]]"
  - "[[concept:melodic-minor]]"
  - "[[concept:augmented-diminished]]"
  - "[[concept:cadence]]"
  - "[[concept:triad]]"
instances:
  - giantmidi-006222 | 音阶与终止式练习集：对照和声小调音阶中升高的第 7 级，并听它在属和弦里的导音倾向 | Scale and cadence study set — inspect the raised seventh in the harmonic-minor scale and hear its leading-tone pull in the dominant chord
  - aria-002678 | 巴赫 d 小调托卡塔与赋格：听小调段落里升 7 级构成的属功能与主和弦收束 | Bach Toccata and Fugue in D minor — hear the raised seventh shaping dominant function and cadences in minor
  - aria-005352 | 巴赫 e 小调前奏曲与赋格：在主题进入处追踪升高第 7 级（D♯）向主音 E 的收紧与解决 | Bach Prelude and Fugue in E minor — trace the raised seventh (D♯) tightening and resolving to the tonic E as the subject enters
sources:
  - "https://musictheory.pugetsound.edu/mt21c/DiatonicChordsInMinor.html"
  - 和声小调 = 自然小调升第 7 级；升 7 级用于属功能，属乐理通则
  - 由此产生的第 6–7 级增二度是小调写作的常见技术问题，为通行和声学表述
updated: 2027-01-02
reviewed_on: 2026-12-16
next_review: 2027-06-14
freshness: current
source_level: B
content_type: article
---

::: zh
和声小调在自然小调的基础上升高第 7 级，使第 5 级三和弦从小三变成大三，并产生导音。它常用于需要较明确属—主收束的小调片段；自然小调本身也能组织完整的音乐。

> 自然小调（C）：C D E♭ F G A♭ **B♭**
> 和声小调（C）：C D E♭ F G A♭ **B**  ← 只动这一个音

升起的第 7 级就是导音：它与主音只隔半音，属和弦随之变成大三和弦，
"属→主"的推进力立刻回来了。这是小调作品里最常见的一处变化音 ——
你在一首 a 小调曲子里听到 G♯，来源就在这里。

## 代价：一个增二度

改动带来一个副作用：第 6 级与第 7 级之间原来是全音，现在变成了增二度（A♭–B，三个半音）。
这个音程在听觉上接近小三度，很难唱准，在旋律里也显得"异域"。
于是产生了 [[concept:melodic-minor|旋律小调]] 这一层再修补 —— 上行时把第 6 级也升上去。

## 结构

| 级数 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| 相对自然小调 | 同 | 同 | 同 | 同 | 同 | 同 | **升** |
| 相对大调 | 同 | 同 | **降** | 同 | 同 | **降** | 同 |

## 图示：升一处，回来一处，又丢掉一处

```svg
<svg viewBox="0 0 640 200" xmlns="http://www.w3.org/2000/svg">
  <g font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">
    <text x="24" y="22">第 7 级升上去（找回导音），第 6–7 级之间却多出一个增二度</text>
  </g>

  <g transform="translate(40,52)">
    <g font-family="Georgia,serif" font-size="12" fill="#F2EEE6" text-anchor="middle">
      <text x="0" y="0">C</text><text x="64" y="0">D</text><text x="128" y="0">E♭</text>
      <text x="192" y="0">F</text><text x="256" y="0">G</text><text x="320" y="0">A♭</text>
      <text x="384" y="0">B♭</text><text x="448" y="0">C</text>
    </g>
    <text x="458" y="4" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">自然小调</text>
    <g font-family="Georgia,serif" font-size="12" fill="#E07A3F" text-anchor="middle">
      <text x="0" y="56">C</text><text x="64" y="56">D</text><text x="128" y="56">E♭</text>
      <text x="192" y="56">F</text><text x="256" y="56">G</text><text x="320" y="56">A♭</text>
      <text x="384" y="56">B</text><text x="448" y="56">C</text>
    </g>
    <text x="458" y="60" font-family="system-ui,sans-serif" font-size="11" fill="#E07A3F">和声小调</text>
    <g stroke="#E07A3F" stroke-width="1.4">
      <line x1="384" y1="42" x2="384" y2="6"/>
      <line x1="378" y1="42" x2="390" y2="42"/>
    </g>
    <g stroke="#C0504A" stroke-width="1.4">
      <line x1="320" y1="76" x2="384" y2="76"/>
      <line x1="320" y1="72" x2="320" y2="80"/><line x1="384" y1="72" x2="384" y2="80"/>
    </g>
    <text x="392" y="80" font-family="system-ui,sans-serif" font-size="11" fill="#C0504A">增二度（A♭–B，三个半音）</text>
    <text x="0" y="108" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">
      和声上的收益：属和弦从小三和弦变成大三和弦，导音回来了 → 属—主关系成立
    </text>
    <text x="0" y="130" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">
      旋律上的代价：第 6–7 级难唱，故有了旋律小调的上行补法
    </text>
  </g>
</svg>
```

## 听一听：增二度

先听整条和声小调，重点在第 6 到第 7 音 —— 那一步比别的步子宽，正是"异域感"的来源。

```audiolab
{"type":"scale","notes":["C4","D4","Eb4","F4","G4","Ab4","B4","C5"],"label":"C 和声小调","label_en":"C harmonic minor","hint":"点「上行」听第 6–7 音之间那一步","hint_en":"Try Up and listen to the step between the 6th and 7th","gap":0.38}
```

## 常见误解

- 「和声小调是一条独立的音阶」 → 它是自然小调为和声需要做的一次调整，常用于属和弦与终止式，不一定贯穿全曲。
- 「临时的升号是写错了」 → 小调作品里升第 7 级是最常规的变化音，来自和声小调。
- 「增二度听起来像小三度，是不是一回事」 → 听感接近，记谱与功能完全不同：增二度是两个音级名，小三度是三个。
- 「三种小调必须选一种用」 → 实际作品里常混用：旋律走自然小调，属和弦用和声小调，上行经过句用旋律小调。
:::

::: en
Harmonic minor raises degree 7 of natural minor, turning its degree-5 triad from minor to major and supplying a leading tone. It is common in minor-key passages requiring a clear dominant–tonic cadence; natural minor can also support complete musical structures.

> natural minor (C): C D E♭ F G A♭ **B♭**
> harmonic minor (C): C D E♭ F G A♭ **B**  ← one note moves

The raised seventh is the leading tone: a semitone below the tonic, which turns the dominant chord into a
major triad and restores the push toward home. It is the most common accidental in minor-key writing — hear
a G♯ in a piece in A minor and this is where it comes from.

## The price: an augmented second

The change has a side effect: the sixth-to-seventh step, formerly a whole tone, becomes an
augmented second (A♭–B, three semitones). That interval sounds close to a minor third, is hard to sing in
tune, and gives a melody an exotic tinge. Hence the further repair of
[[concept:melodic-minor|melodic minor]] — raising the sixth as well when ascending.

## Structure

| Degree | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| vs. natural minor | = | = | = | = | = | = | **raised** |
| vs. major | = | = | **lowered** | = | = | **lowered** | = |

## Diagram: one note restored, one interval broken

```svg
<svg viewBox="0 0 640 200" xmlns="http://www.w3.org/2000/svg">
  <g font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">
    <text x="24" y="22">The seventh rises (the leading tone returns), but an augmented second appears between 6 and 7</text>
  </g>

  <g transform="translate(40,52)">
    <g font-family="Georgia,serif" font-size="12" fill="#F2EEE6" text-anchor="middle">
      <text x="0" y="0">C</text><text x="64" y="0">D</text><text x="128" y="0">E♭</text>
      <text x="192" y="0">F</text><text x="256" y="0">G</text><text x="320" y="0">A♭</text>
      <text x="384" y="0">B♭</text><text x="448" y="0">C</text>
    </g>
    <text x="458" y="4" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">natural minor</text>
    <g font-family="Georgia,serif" font-size="12" fill="#E07A3F" text-anchor="middle">
      <text x="0" y="56">C</text><text x="64" y="56">D</text><text x="128" y="56">E♭</text>
      <text x="192" y="56">F</text><text x="256" y="56">G</text><text x="320" y="56">A♭</text>
      <text x="384" y="56">B</text><text x="448" y="56">C</text>
    </g>
    <text x="458" y="60" font-family="system-ui,sans-serif" font-size="11" fill="#E07A3F">harmonic minor</text>
    <g stroke="#E07A3F" stroke-width="1.4">
      <line x1="384" y1="42" x2="384" y2="6"/>
      <line x1="378" y1="42" x2="390" y2="42"/>
    </g>
    <g stroke="#C0504A" stroke-width="1.4">
      <line x1="320" y1="76" x2="384" y2="76"/>
      <line x1="320" y1="72" x2="320" y2="80"/><line x1="384" y1="72" x2="384" y2="80"/>
    </g>
    <text x="392" y="80" font-family="system-ui,sans-serif" font-size="11" fill="#C0504A">augmented second (A♭–B, three semitones)</text>
    <text x="0" y="108" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">
      Harmonic gain: the dominant becomes major and the leading tone returns, so dominant-to-tonic works
    </text>
    <text x="0" y="130" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">
      Melodic cost: steps 6 to 7 are awkward to sing — hence melodic minor's ascending fix
    </text>
  </g>
</svg>
```

## Listen: the augmented second

Hear the whole scale, and pay attention to the step from the sixth to the seventh. It is wider than the others,
and that step is where the exotic tinge lives.

```audiolab
{"type":"scale","notes":["C4","D4","Eb4","F4","G4","Ab4","B4","C5"],"label":"C 和声小调","label_en":"C harmonic minor","hint":"点「上行」听第 6–7 音之间那一步","hint_en":"Try Up and listen to the step between the 6th and 7th","gap":0.38}
```

## Common misconceptions

- "Harmonic minor is a separate scale." It is one adjustment of natural minor for harmonic needs, used at dominant chords and cadences rather than necessarily throughout a piece.
- "A written sharp must be an error." A raised seventh is the most routine accidental in minor-key music, and harmonic minor is where it comes from.
- "An augmented second sounds like a minor third, so it is the same thing." Similar sound, entirely different spelling and function: three semitones spanning two letter names, not three.
- "You must choose one of the three minors." Real pieces mix them — natural minor in the melody, harmonic minor at the dominant, melodic minor in ascending runs.
:::
