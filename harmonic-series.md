---
id: harmonic-series
site: theo
cat: T1
title: 泛音列
title_en: Harmonic Series
summary: 基频整数倍构成理想谐波列，可用来比较音程比例与音色中的分音
summary_en: Integer multiples of a fundamental form an ideal harmonic series used to compare interval ratios and spectral partials
level: core
tags: [乐理, 声学, 基础]
tags_en: [theory, acoustics, basics]
alias: [分音列, overtone series, 谐波]
order: 60
links:
  - "[[concept:sound]]"
  - "[[concept:timbre]]"
  - "[[concept:octave]]"
  - "[[concept:perfect-interval]]"
  - "[[concept:triad]]"
  - "[[concept:pitch]]"
instances:
  - cyberhymnal-000695 | 管风琴圣咏：管风琴的音栓正是按泛音列的音高逐级叠加的，同时发声时能听出这种「堆叠」 | An organ hymn — organ stops are stacked by harmonic pitch, and you can hear that stacking when they sound together
  - mutopia-000049 | 《绿袖子》加固定低音与变奏：变奏段把和弦音逐个拆出来弹，而和弦音正是同一条泛音列的第 4、5、6 分音 | Greensleeves to a Ground with Division — the divisions pick chord tones apart one by one, and those tones are partials 4, 5 and 6 of one series
  - giantmidi-006222 | 音阶与琶音练习：琶音依次弹出和弦音，而和弦音本身来自同一条泛音列的第 4、5、6 分音 | Scale and arpeggio exercises — an arpeggio spells out chord tones, and those tones are partials 4, 5 and 6 of one series
sources:
  - "https://www.phys.unsw.edu.au/jw/inharmonic-resonances.html"
  - "https://phys.unsw.edu.au/jw/harmonics.html"
  - 泛音列的整数倍频率关系、前几个分音的音高、及 4:5:6 与大三和弦的对应，属音乐声学与和声学通则
  - 第七分音与十二平均律无完全对应，为已知事实
updated: 2027-01-02
reviewed_on: 2026-11-02
next_review: 2027-05-01
freshness: current
source_level: B
content_type: article
---

::: zh
泛音列通常指基频整数倍构成的谐波列。它能说明八度、纯五度与纯律大三和弦的频率比例，也有助于分析音色；但不能单凭它给所有和弦的稳定程度排序。

## 一个音里藏着什么

理想谐波音可分解为基频 f₀、2f₀、3f₀ 等分音。分音是频谱成分的总称，只有位于整数倍的分音才叫谐波；钟、鼓和真实钢琴弦的某些分音会偏离整数倍。纯正弦波则只有一个频率，不能说所有声音都必有完整的一列。

| 分音序号 | 频率 | 相对 C3 的音高 | 音名 |
|---|---|---|---|
| 1 | 1× | 基音 | C3 |
| 2 | 2× | 高八度 | C4 |
| 3 | 3× | 八度 + 纯五度 | G4 |
| 4 | 4× | 两个八度 | C5 |
| 5 | 5× | 两个八度 + 大三度 | E5 |
| 6 | 6× | 两个八度 + 纯五度 | G5 |
| 7 | 7× | 两个八度 + 小七度附近 | B♭5 |
| 8 | 8× | 三个八度 | C6 |

表中列的是理想频率位置；真实声音中各分音的强弱与是否明显可闻并不相同。分音序号包含基音：第 1 分音是基音，第 2 分音也是第 1 泛音。

> 以八度为基准，第 3 分音比十二平均律的 G 高约 1.96 音分，第 5 分音比 E 低约 13.69 音分，第 7 分音比 B♭ 低约 31.17 音分。差异并不是到第七分音才出现。

## 图示：分音的比例与音高

```svg
<svg viewBox="0 0 640 268" xmlns="http://www.w3.org/2000/svg">
  <g font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">
    <text x="24" y="22">以 C3 为基音的前 8 个分音 · 高度表示相对音高，标注为频率倍数</text>
  </g>

  <g transform="translate(60,46)">
    <line x1="-16" y1="152" x2="500" y2="152" stroke="#343439" stroke-width="1.2"/>
    <g>
      <rect x="-16" y="132" width="30" height="20" rx="2" fill="#E07A3F"/>
      <rect x="52" y="112" width="30" height="40" rx="2" fill="#5B7FA8"/>
      <rect x="120" y="98" width="30" height="54" rx="2" fill="#5B7FA8"/>
      <rect x="188" y="88" width="30" height="64" rx="2" fill="#5B7FA8"/>
      <rect x="256" y="80" width="30" height="72" rx="2" fill="#E8C547"/>
      <rect x="324" y="74" width="30" height="78" rx="2" fill="#5B7FA8"/>
      <rect x="392" y="69" width="30" height="83" rx="2" fill="#9C7A3C"/>
      <rect x="460" y="64" width="30" height="88" rx="2" fill="#5B7FA8"/>
    </g>
    <g font-family="Georgia,serif" font-size="12" fill="#F2EEE6" text-anchor="middle">
      <text x="-1" y="126">C3</text><text x="67" y="106">C4</text><text x="135" y="92">G4</text>
      <text x="203" y="82">C5</text><text x="271" y="74">E5</text><text x="339" y="68">G5</text>
      <text x="407" y="63">B♭5</text><text x="475" y="58">C6</text>
    </g>
    <g font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64" text-anchor="middle">
      <text x="-1" y="170">×1</text><text x="67" y="170">×2</text><text x="135" y="170">×3</text>
      <text x="203" y="170">×4</text><text x="271" y="170">×5</text><text x="339" y="170">×6</text>
      <text x="407" y="170">×7</text><text x="475" y="170">×8</text>
    </g>
    <line x1="-1" y1="192" x2="67" y2="192" stroke="#5B7FA8" stroke-width="1"/>
    <text x="78" y="196" font-family="system-ui,sans-serif" font-size="11" fill="#5B7FA8">×2 = 八度（比例 2:1）</text>
    <line x1="120" y1="212" x2="188" y2="212" stroke="#E8C547" stroke-width="1"/>
    <text x="78" y="216" font-family="system-ui,sans-serif" font-size="11" fill="#E8C547">×3 ÷ ×2 = 纯五度（比例 3:2）</text>
    <line x1="188" y1="232" x2="256" y2="232" stroke="#E07A3F" stroke-width="1"/>
    <text x="78" y="236" font-family="system-ui,sans-serif" font-size="11" fill="#E07A3F">×4 : ×5 : ×6 = 大三和弦（C–E–G）</text>
  </g>
</svg>
```

## 它解释了四件事

**一、八度为什么最协和。** 第 2、4、8 分音全是同名音。两个相差八度的音，重合的分音最多，
所以听起来像"同一个音"。详见 [[concept:octave|八度]]。

二、纯五度的比例。第 3 与第 2 分音是 3:2，纯四度为 4:3。这些是纯律的简单比值；“纯音程”是乐理中的音程类别名称，不等于所有实际演奏都采用这些精确频率。

三、纯律大三和弦。第 4、5、6 分音形成 4:5:6，以 C 为根音可近似记作 C–E–G；其中大三度为 5:4，小三度为 6:5。平均律的 C–E–G 接近这个结构，却不与其频率完全相同；和弦在音乐中是否稳定还取决于调性与低音。

四、音色从哪来。 分音各自有强有弱。基音强、高次分音弱，声音就"圆"；高次分音突出，声音就"亮"或"尖"。
各次分音在开头一瞬间如何变化，决定了乐器听起来的"起音"。这就是 [[concept:timbre|音色]] 的物理底层。

## 听一听：把泛音列逐个点出来

试听把 C3、C4、G4、C5、E5、G5、B♭5、C6 依次播放，用十二平均律音高近似前八个分音。八度能精确对齐；第 3、5、6、7 分音等已有偏差，其中第 7 分音的差异较明显。

```audiolab
{"type":"scale","notes":["C3","C4","G4","C5","E5","G5","A#5","C6"],"label":"C3 的前 8 个分音","label_en":"First 8 partials of C3","hint":"点「上行」听这一串跳着走的音；点「一起响」则接近一个明亮音色的瞬间","hint_en":"Try Up for the leapfrogging series; All together is close to one bright timbre","gap":0.34,"dur":0.32}
```

## 常见误解

- 泛音不等于听不见：可听范围内的分音常融合成一个音色，也可通过演奏或滤波突出。
- 音色不只由分音静态强弱决定，还与起音、衰减、噪声和时间变化有关。
- 钢琴调律的拉伸主要要考虑弦刚度造成的非谐性，不是为了修正第七分音与 B♭ 的差异。
- 理想谐波列是一个模型；真实声音可以缺少某些强分音，也可以含有非整数倍分音。
:::

::: en
The harmonic series consists of integer multiples of a fundamental. It explains the frequency ratios of octaves, pure fifths and just major triads and helps analyse timbre. It does not by itself rank the stability of every chord.

## What is hidden inside one tone

An ideal harmonic tone contains components at f₀, 2f₀, 3f₀ and so on. Partial is the general term for a spectral component; a harmonic is a partial at an integer multiple of the fundamental. Bells, drums and real piano strings can have inharmonic partials. A pure sine wave has only one frequency, so not every sound contains a complete series.

| Partial | Frequency | Pitch relative to C3 | Approximate note name |
|---|---|---|---|
| 1 | 1x | fundamental | C3 |
| 2 | 2x | octave | C4 |
| 3 | 3x | octave + pure fifth | G4 |
| 4 | 4x | two octaves | C5 |
| 5 | 5x | two octaves + just major third | E5 |
| 6 | 6x | two octaves + pure fifth | G5 |
| 7 | 7x | near two octaves + minor seventh | B♭5 |
| 8 | 8x | three octaves | C6 |

The table gives ideal frequency positions, not equal prominence in every real sound. Partials differ in strength and audibility. Partial numbering includes the fundamental: partial 1 is the fundamental and partial 2 is the first overtone.

> With the octave aligned, partial 3 is about 1.96 cents above equal-tempered G, partial 5 about 13.69 cents below E, and partial 7 about 31.17 cents below B♭. The discrepancy does not begin only at partial 7.

## Diagram: the ratios and pitches of the partials

```svg
<svg viewBox="0 0 640 268" xmlns="http://www.w3.org/2000/svg">
  <g font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">
    <text x="24" y="22">First 8 partials of C3 · height shows relative pitch; labels give the frequency multiplier</text>
  </g>

  <g transform="translate(60,46)">
    <line x1="-16" y1="152" x2="500" y2="152" stroke="#343439" stroke-width="1.2"/>
    <g>
      <rect x="-16" y="132" width="30" height="20" rx="2" fill="#E07A3F"/>
      <rect x="52" y="112" width="30" height="40" rx="2" fill="#5B7FA8"/>
      <rect x="120" y="98" width="30" height="54" rx="2" fill="#5B7FA8"/>
      <rect x="188" y="88" width="30" height="64" rx="2" fill="#5B7FA8"/>
      <rect x="256" y="80" width="30" height="72" rx="2" fill="#E8C547"/>
      <rect x="324" y="74" width="30" height="78" rx="2" fill="#5B7FA8"/>
      <rect x="392" y="69" width="30" height="83" rx="2" fill="#9C7A3C"/>
      <rect x="460" y="64" width="30" height="88" rx="2" fill="#5B7FA8"/>
    </g>
    <g font-family="Georgia,serif" font-size="12" fill="#F2EEE6" text-anchor="middle">
      <text x="-1" y="126">C3</text><text x="67" y="106">C4</text><text x="135" y="92">G4</text>
      <text x="203" y="82">C5</text><text x="271" y="74">E5</text><text x="339" y="68">G5</text>
      <text x="407" y="63">B♭5</text><text x="475" y="58">C6</text>
    </g>
    <g font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64" text-anchor="middle">
      <text x="-1" y="170">x1</text><text x="67" y="170">x2</text><text x="135" y="170">x3</text>
      <text x="203" y="170">x4</text><text x="271" y="170">x5</text><text x="339" y="170">x6</text>
      <text x="407" y="170">x7</text><text x="475" y="170">x8</text>
    </g>
    <line x1="-1" y1="192" x2="67" y2="192" stroke="#5B7FA8" stroke-width="1"/>
    <text x="78" y="196" font-family="system-ui,sans-serif" font-size="11" fill="#5B7FA8">x2 = octave (ratio 2:1)</text>
    <line x1="120" y1="212" x2="188" y2="212" stroke="#E8C547" stroke-width="1"/>
    <text x="78" y="216" font-family="system-ui,sans-serif" font-size="11" fill="#E8C547">x3 / x2 = perfect fifth (ratio 3:2)</text>
    <line x1="188" y1="232" x2="256" y2="232" stroke="#E07A3F" stroke-width="1"/>
    <text x="78" y="236" font-family="system-ui,sans-serif" font-size="11" fill="#E07A3F">x4 : x5 : x6 = major triad (C–E–G)</text>
  </g>
</svg>
```

## Four things it explains

**One: why the octave is the most consonant.** Partials 2, 4 and 8 all carry the same note name. Two tones an
octave apart share the most partials, so they sound like "one note". See [[concept:octave|octave]].

Two: the fifth’s ratio. Partials 3 and 2 form 3:2, and a pure fourth is 4:3. These are simple just ratios. “Perfect interval” is a music-theoretical category, not a guarantee that every performance uses those exact frequencies.

Three: the just major triad. Partials 4, 5 and 6 form 4:5:6, approximately notated C–E–G for a C root. The major third is 5:4 and the minor third 6:5. Equal-tempered C–E–G approximates rather than exactly reproduces these frequencies; tonal context and bass still determine harmonic stability.

Four: where timbre comes from. Partials differ in strength. A strong fundamental with weak upper partials
sounds round; prominent upper partials sound bright or piercing. How the partials behave in the first
instant decides the instrument's attack. That is the physical floor under [[concept:timbre|timbre]].

## Listen: picking out the partials

The demonstration plays C3, C4, G4, C5, E5, G5, B♭5 and C6 as equal-tempered approximations to the first eight partials. Octaves align exactly; partials 3, 5, 6 and 7 already differ, with partial 7 showing a particularly noticeable discrepancy.

```audiolab
{"type":"scale","notes":["C3","C4","G4","C5","E5","G5","A#5","C6"],"label":"C3 的前 8 个分音","label_en":"First 8 partials of C3","hint":"点「上行」听这一串跳着走的音；点「一起响」则接近一个明亮音色的瞬间","hint_en":"Try Up for the leapfrogging series; All together is close to one bright timbre","gap":0.34,"dur":0.32}
```

## Common misconceptions

- Overtones are not inherently inaudible: audible partials often fuse into one timbre and can be highlighted by technique or filtering.
- Timbre depends on attack, decay, noise and changes over time as well as the static strengths of partials.
- Piano stretch tuning principally accounts for string-stiffness inharmonicity, not for the difference between partial 7 and B♭.
- An ideal harmonic series is a model; real sounds can have weak or missing harmonics and non-integer partials.
:::
