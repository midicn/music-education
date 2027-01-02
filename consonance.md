---
id: consonance
site: theo
cat: T2
title: 协和与不协和
title_en: Consonance and Dissonance
summary: 音程与和弦的融合、粗糙和稳定感，既受声音结构影响，也受织体与风格影响
summary_en: The fusion, roughness and stability of intervals and chords depend on sound structure, texture and musical style
level: core
tags: [乐理, 音程, 和声]
tags_en: [theory, interval, harmony]
alias: [协和音程, 不协和音程, consonance]
order: 26
links:
  - "[[concept:interval]]"
  - "[[concept:perfect-interval]]"
  - "[[concept:harmonic-series]]"
  - "[[concept:cadence]]"
  - "[[concept:modulation]]"
  - "[[concept:augmented-diminished]]"
instances:
  - atepp-000195 | 德彪西《月光》：七和弦与九和弦被当作色彩持续铺陈，不协和不再急着解决 | Debussy's Clair de lune — sevenths and ninths used as continuous colour, dissonance no longer hurrying to resolve
  - cyberhymnal-000695 | 管风琴圣咏：传统写法里不协和音按规矩解决到协和音，是"张力—解决"最清楚的样子 | An organ hymn — in traditional writing dissonances resolve by rule, the clearest picture of tension and release
  - giantmidi-004040 | 李斯特改编的《骷髅之舞》：增四度密集出现，整曲靠不协和维持不安定的势头 | Liszt's transcription of Danse macabre — tritones crowd the texture and dissonance keeps the whole piece restless
sources:
  - "https://pubmed.ncbi.nlm.nih.gov/20493704/"
  - "https://viva.pressbooks.pub/openmusictheory/chapter/species-counterpoint/"
  - 协和分层次（完全协和 / 不完全协和 / 不协和）及与泛音重合度的对应关系，属音乐声学与和声学通则
  - 协和判断随时代与语境变化（如三度从不协和转为协和），为音乐史通行记载
updated: 2027-01-02
reviewed_on: 2026-11-02
next_review: 2027-05-01
freshness: current
source_level: B
content_type: article
---

::: zh
听觉上，音程分成协和与不协和两类。但真正有用的说法不是"两类"，而是**一条分层的楼梯**：

| 常见分类 | 音程 | 使用时要看什么 |
|---|---|---|
| 完全协和 | 纯一、纯八、纯五 | 传统对位中的稳定组合 |
| 不完全协和 | 大小三度、大小六度 | 可构成稳定和弦，仍有不同声部进行要求 |
| 不协和 | 二度、七度、增减音程 | 常产生张力，也能作为持续色彩 |
| 纯四度 | 地位取决于织体 | 对低音通常按不协和处理；两个上声部之间可协和 |

简单频率比与谐波结构有助于解释某些融合感，粗糙感还受相邻频率、音区和音色影响，经验与风格也参与判断。不能把协和度只算成“泛音重合数量”。例如 C4–F4 与低音 C3 加在上方的 G3–C4，虽都含纯四度，在传统织体中的地位并不相同。

## 不协和不是"难听"

不协和可以建立期待，但音乐的推进也来自节奏、旋律、织体和力度变化。连续使用协和音程仍然可以形成完整而有方向的音乐。

- **张力—解决**：不协和音出现 → 期待积累 → 解决到协和音 → 释放。这一套是 [[concept:cadence|终止式]] 与整座调性体系的运作方式。
- **推动转调**：把不协和音重新解释成新调里的音，调性就转移了，见 [[concept:modulation|转调]]。
- 当作色彩：到了近现代，作曲家开始把不协和当成稳定的颜色本身用，而不是必须解决的东西。

## 协和与不协和是历史性的判断

分界线不是固定的。三度在早期曾被归入不协和，后来成为最简单的和声材料；
今天流行音乐里，七和弦已经近似"协和"。同一组音程在不同语境里的地位不同，
所以这条楼梯要当作倾向来用，而不是当作法律条文。

## 图示：协和度的分层

```svg
<svg viewBox="0 0 640 232" xmlns="http://www.w3.org/2000/svg">
  <g font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">
    <text x="24" y="22">台阶越高 = 越需要用"解决"来收尾 · 台阶越低 = 越能自己站住</text>
  </g>

  <g transform="translate(40,52)">
    <g>
      <rect x="0" y="120" width="150" height="52" rx="3" fill="#5B7FA8" opacity=".85"/>
      <text x="14" y="142" font-family="system-ui,sans-serif" font-size="12" fill="#F2EEE6">完全协和</text>
      <text x="14" y="160" font-family="system-ui,sans-serif" font-size="11" fill="#0B0B0C">纯一/八/五 · 纯四度看织体</text>

      <rect x="164" y="86" width="150" height="86" rx="3" fill="#E8C547" opacity=".85"/>
      <text x="178" y="108" font-family="system-ui,sans-serif" font-size="12" fill="#1A1508">不完全协和</text>
      <text x="178" y="126" font-family="system-ui,sans-serif" font-size="11" fill="#3A2F10">大小三度 · 大小六度</text>
      <text x="178" y="144" font-family="system-ui,sans-serif" font-size="11" fill="#3A2F10">有色彩，可独立使用</text>

      <rect x="328" y="34" width="150" height="138" rx="3" fill="#E07A3F" opacity=".85"/>
      <text x="342" y="56" font-family="system-ui,sans-serif" font-size="12" fill="#1A0E06">不协和</text>
      <text x="342" y="74" font-family="system-ui,sans-serif" font-size="11" fill="#2A1408">大小二度 · 大小七度</text>
      <text x="342" y="92" font-family="system-ui,sans-serif" font-size="11" fill="#2A1408">增四减五</text>
      <text x="342" y="116" font-family="system-ui,sans-serif" font-size="11" fill="#2A1408">需要解决；</text>
      <text x="342" y="132" font-family="system-ui,sans-serif" font-size="11" fill="#2A1408">也可以当色彩用</text>
    </g>
    <g font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">
      <text x="0" y="196">← 简单比例可促进融合</text>
      <text x="486" y="20" text-anchor="end">是否解决还取决于低音与风格 →</text>
    </g>
  </g>
</svg>
```

## 听一听：协和与不协和的对照

先听纯净五度（完全协和），再听大七度（不协和），最后听增四度（最有名的刺）。
三者的差别不在音量，而在"是否期待下一件事发生"。

```audiolab
{"type":"interval","a":"C4","b":"G4","label":"纯五度：完全协和","label_en":"Perfect fifth — perfect consonance","hint":"先各自听，再听合起来","hint_en":"Hear each tone, then both together","hint2":"把 b 换成 B4 就是大七度（不协和）：同样两个音，却明显悬着。","hint2_en":"Set b to B4 for a major seventh: same two notes, but unmistakably suspended."}
```

## 常见误解

- 协和不等于好听，不协和也不等于难听：这是声音关系与风格用法的描述。
- 纯四度虽然属于纯音程，对低音却常按不协和处理；“纯”不保证在所有和弦中都稳定。
- 不协和未必马上解决，处理方式要看节拍位置、低音、声部进行与作品风格。
- 比较听感时尽量固定音色、力度与音区，避免把配器差异误当成音程本身的差异。
:::

::: en
To the ear, intervals fall into consonant and dissonant. The useful picture, though, is not two boxes but
**a ladder of degrees**:

| Common category | Intervals | Context to consider |
|---|---|---|
| Perfect consonance | perfect unison, octave and fifth | stable combinations in traditional counterpoint |
| Imperfect consonance | major/minor thirds and sixths | can form stable chords, with voice-leading requirements |
| Dissonance | seconds, sevenths, augmented and diminished intervals | can create tension or persist as colour |
| Perfect fourth | depends on texture | usually dissonant against the bass; can be consonant between upper parts |

Simple ratios and harmonic structure help explain some fusion; roughness also depends on nearby frequencies, register and timbre, and experience and style influence judgments. Consonance is not just a count of shared partials. C4–F4 and the upper G3–C4 above a C3 bass both contain a perfect fourth, but their roles in a traditional texture differ.

## Dissonance is not "ugly"

Dissonance can establish expectation, but rhythm, melody, texture and dynamics also create motion. Music made from successive consonant intervals can still be complete and directional.

- **Tension and release**: a dissonance appears, expectation builds, it resolves to a consonance, the tension
  discharges. This is how [[concept:cadence|cadences]] and the whole tonal system work.
- **Modulation**: reinterpret a dissonance as belonging to a new key and the key has shifted — see
  [[concept:modulation|modulation]].
- Colour: from the late nineteenth century onward composers began using dissonance as a stable colour in
  itself rather than something that must resolve.

## The line is historical

The boundary is not fixed. Thirds were once classed as dissonant and later became the simplest harmonic
material; in today's popular music a seventh chord is nearly consonant. The same intervals hold different
positions in different contexts, so treat this ladder as a tendency, not as a statute.

## Diagram: the ladder of consonance

```svg
<svg viewBox="0 0 640 232" xmlns="http://www.w3.org/2000/svg">
  <g font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">
    <text x="24" y="22">Higher step = more in need of resolution · lower step = stands on its own</text>
  </g>

  <g transform="translate(40,52)">
    <g>
      <rect x="0" y="120" width="150" height="52" rx="3" fill="#5B7FA8" opacity=".85"/>
      <text x="14" y="142" font-family="system-ui,sans-serif" font-size="12" fill="#F2EEE6">perfect consonance</text>
      <text x="14" y="160" font-family="system-ui,sans-serif" font-size="11" fill="#0B0B0C">unison/octave/fifth; fourth varies</text>

      <rect x="164" y="86" width="150" height="86" rx="3" fill="#E8C547" opacity=".85"/>
      <text x="178" y="108" font-family="system-ui,sans-serif" font-size="12" fill="#1A1508">imperfect consonance</text>
      <text x="178" y="126" font-family="system-ui,sans-serif" font-size="11" fill="#3A2F10">major/minor thirds and sixths</text>
      <text x="178" y="144" font-family="system-ui,sans-serif" font-size="11" fill="#3A2F10">coloured, usable on its own</text>

      <rect x="328" y="34" width="150" height="138" rx="3" fill="#E07A3F" opacity=".85"/>
      <text x="342" y="56" font-family="system-ui,sans-serif" font-size="12" fill="#1A0E06">dissonance</text>
      <text x="342" y="74" font-family="system-ui,sans-serif" font-size="11" fill="#2A1408">major/minor seconds and sevenths</text>
      <text x="342" y="92" font-family="system-ui,sans-serif" font-size="11" fill="#2A1408">tritone</text>
      <text x="342" y="116" font-family="system-ui,sans-serif" font-size="11" fill="#2A1408">wants resolution;</text>
      <text x="342" y="132" font-family="system-ui,sans-serif" font-size="11" fill="#2A1408">also usable as colour</text>
    </g>
    <g font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">
      <text x="0" y="196">← simple ratios can aid fusion</text>
      <text x="486" y="20" text-anchor="end">resolution also depends on bass and style →</text>
    </g>
  </g>
</svg>
```

## Listen: consonance against dissonance

Hear a hollow fifth (perfect consonance), then a major seventh (dissonance), then the tritone. The difference
is not loudness; it is whether you expect something to happen next.

```audiolab
{"type":"interval","a":"C4","b":"G4","label":"纯五度：完全协和","label_en":"Perfect fifth — perfect consonance","hint":"先各自听，再听合起来","hint_en":"Hear each tone, then both together","hint2":"把 b 换成 B4 就是大七度（不协和）：同样两个音，却明显悬着。","hint2_en":"Set b to B4 for a major seventh: same two notes, but unmistakably suspended."}
```

## Common misconceptions

- Consonance is not a synonym for beauty, nor dissonance for ugliness: these describe sound relationships and stylistic use.
- A perfect fourth is a perfect interval but is often treated as dissonant against the bass; “perfect” does not guarantee stability in every chord.
- Resolution depends on metre, bass, voice leading and style, rather than always occurring immediately.
- Keep timbre, dynamic and register comparable when listening, so orchestration differences are not mistaken for interval differences.
:::
