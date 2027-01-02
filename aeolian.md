---
id: aeolian
site: theo
cat: T3
title: 爱奥尼亚调式
title_en: Aeolian Mode
summary: 自然小调的调式名称，与大调及其他调式按主音和音级区别
summary_en: The modal name for natural minor, distinguished by tonic and scale-degree pattern
level: standard
example_mode: constructed
example_basis: C自然小调音名为C-D-E♭-F-G-A♭-B♭，与C多里亚在第六级不同。
tags: [乐理, 调式, 教会调式]
tags_en: [theory, mode, church modes]
alias: [Aeolian, 爱奥尼亚, 爱奥利亚]
order: 28
links:
  - "[[concept:minor-scale]]"
  - "[[concept:dorian]]"
  - "[[concept:mixolydian]]"
  - "[[concept:scale]]"
instances:
  - giantmidi-001413 | 标题即“爱奥尼亚圆舞曲”：用作自然小调听辨起点，再与同主音大调对照第 3、6、7 级 | Titled "Aeolian Waltz" — a listening starting point for natural minor; compare degrees 3, 6 and 7 with the parallel major
  - giantmidi-006222 | 音阶与琶音练习集：读谱对照自然小调音阶，核对第 6、7 级的两个降音 | Scales and arpeggio study set — inspect the natural-minor scale notation and check the lowered degrees 6 and 7
  - aria-002975 | 肖邦 a 小调圆舞曲：听旋律在自然小调音列上展开，再留意伴奏里是否出现升高第 7 级的导音 | Chopin Waltz in A minor — follow the melody on the natural-minor collection, then notice whether the accompaniment raises degree 7 as a leading tone
sources:
  - "https://viva.pressbooks.pub/openmusictheory/chapter/diatonic-modes/"
  - 爱奥尼亚调式 = 自然小调（大调音阶自第 6 级起的排列），属乐理通则
  - 中世纪理论将调式归为八种（含正格与变格），后简化为六种，为通行乐史记载
updated: 2027-01-02
reviewed_on: 2026-12-16
next_review: 2027-06-14
freshness: current
source_level: B
content_type: article
---

::: zh
爱奥尼亚是六个调式里**最不需要记的一个**：它**就是自然小调**，一个音都不用改。

> 自然小调（C）：C D E♭ F G A♭ B♭
> 爱奥尼亚（C）：C D E♭ F G A♭ B♭  ← 完全相同

所以这一条的价值不在"新结构"，而在**两个名字的对照**：

| 语境 | 说法 | 含义 |
|---|---|---|
| 讲**调性** | a 小调 | 有一个主音、有和声功能、有属—主关系 |
| 讲**调式** | a 爱奥尼亚 | 只是"从 A 开始的一条白键序列"，不强调功能 |

同一个结构，两种说法各有各的用法：说到"转调到属调"时用调性语言，
说到"这条旋律停在第六级上"时用调式语言。

## 与其他调式比较

| 调式 | 相对自然小调 |
|---|---|
| [[concept:dorian|多里亚]] | 升第 6 级 |
| **爱奥尼亚** | **不改** |
| [[concept:phrygian|弗里吉亚]] | 降第 2 级 |
| [[concept:locrian|洛克里亚]] | 降第 2、5 级 |

也就是说：**把爱奥尼亚的第 6 级升起来就是多里亚，把第 2 级降下去就是弗里吉亚。**
调式之间的差别往往只有一处，这正是它们能构成一个"家族"的原因。

## 图示：它就是自然小调

```svg
<svg viewBox="0 0 640 172" xmlns="http://www.w3.org/2000/svg">
  <g font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">
    <text x="24" y="22">两条音阶的每一个音都重合，爱奥尼亚没有任何改动</text>
  </g>

  <g transform="translate(40,54)">
    <g font-family="Georgia,serif" font-size="12" fill="#F2EEE6" text-anchor="middle">
      <text x="0" y="0">C</text><text x="64" y="0">D</text><text x="128" y="0">E♭</text>
      <text x="192" y="0">F</text><text x="256" y="0">G</text><text x="320" y="0">A♭</text>
      <text x="384" y="0">B♭</text><text x="448" y="0">C</text>
    </g>
    <text x="458" y="4" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">自然小调 = 爱奥尼亚</text>
    <g stroke="#5B7FA8" stroke-width="1.4">
      <line x1="0" y1="20" x2="448" y2="20"/>
      <line x1="0" y1="16" x2="0" y2="24"/><line x1="448" y1="16" x2="448" y2="24"/>
    </g>
    <text x="0" y="46" font-family="system-ui,sans-serif" font-size="11" fill="#5B7FA8">
      全半全全半全全 —— 与自然小调的音程结构一字不差
    </text>
    <text x="0" y="72" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">
      另记法：C 爱奥尼亚与 E♭ 大调同音 —— 从大调第 6 级起弹到下一个第 6 级
    </text>
    <text x="0" y="98" font-family="system-ui,sans-serif" font-size="11" fill="#E07A3F">
      家族关系：升第 6 级 → 多里亚；降第 2 级 → 弗里吉亚；再降第 5 级 → 洛克里亚
    </text>
  </g>
</svg>
```

## 听一听：爱奥尼亚

结构与自然小调完全相同，听的时候请留意它与多里亚、弗里吉亚的一处之差：
把第 6 级升起来、或把第 2 级降下去，色彩就换了。

```audiolab
{"type":"scale","notes":["C4","D4","Eb4","F4","G4","Ab4","Bb4","C5"],"label":"C 爱奥尼亚调式（= 自然小调）","label_en":"C Aeolian mode (= natural minor)","hint":"点「上行」；与多里亚只差第 6 级","hint_en":"Try Up — only the sixth separates it from Dorian","gap":0.38}
```

## 常见误解

- 「同主音调式都只用白键」 → 白键调式以不同的音为主音。同以 C 为主音时，自然小调用 E♭、A♭、B♭，多里亚用 E♭、B♭；两者的第 6 级不同。
- 「名称换成 Aeolian 就没有主音」 → 名称不取消主音；应从旋律落点、低音与和声判断中心。

## 相关条目与对照

[[concept:minor-scale|自然小调]]；[[concept:dorian|多里亚调式]]；[[concept:phrygian|弗里吉亚调式]]。
:::

::: en
Aeolian is the mode that needs no memorising: it **is** the natural minor, with not one note changed.

> natural minor (C): C D E♭ F G A♭ B♭
> Aeolian (C): C D E♭ F G A♭ B♭  ← identical

So the value of this entry lies not in a new structure but in **two names for one thing**:

| Context | Wording | Meaning |
|---|---|---|
| **Tonal** language | A minor | one tonic, harmonic function, dominant-to-tonic relations |
| **Modal** language | A Aeolian | simply "the white-key series starting on A", without emphasis on function |

One structure, two ways of speaking, each useful in its place: reach for tonal language when talking about
modulating to the dominant, and modal language when pointing out that a melody keeps resting on the sixth degree.

## Comparison with other modes

| Mode | Relative to natural minor |
|---|---|
| [[concept:dorian|Dorian]] | raise the 6th |
| **Aeolian** | **no change** |
| [[concept:phrygian|Phrygian]] | lower the 2nd |
| [[concept:locrian|Locrian]] | lower the 2nd and 5th |

In other words: **raise Aeolian's sixth and you have Dorian; lower its second and you have Phrygian.** Modes
often differ by a single note, which is exactly why they form a family rather than six strangers.

## Diagram: it is the natural minor

```svg
<svg viewBox="0 0 640 172" xmlns="http://www.w3.org/2000/svg">
  <g font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">
    <text x="24" y="22">Every note coincides; Aeolian changes nothing</text>
  </g>

  <g transform="translate(40,54)">
    <g font-family="Georgia,serif" font-size="12" fill="#F2EEE6" text-anchor="middle">
      <text x="0" y="0">C</text><text x="64" y="0">D</text><text x="128" y="0">E♭</text>
      <text x="192" y="0">F</text><text x="256" y="0">G</text><text x="320" y="0">A♭</text>
      <text x="384" y="0">B♭</text><text x="448" y="0">C</text>
    </g>
    <text x="458" y="4" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">natural minor = Aeolian</text>
    <g stroke="#5B7FA8" stroke-width="1.4">
      <line x1="0" y1="20" x2="448" y2="20"/>
      <line x1="0" y1="16" x2="0" y2="24"/><line x1="448" y1="16" x2="448" y2="24"/>
    </g>
    <text x="0" y="46" font-family="system-ui,sans-serif" font-size="11" fill="#5B7FA8">
      W H W W H W W — the interval pattern matches natural minor exactly
    </text>
    <text x="0" y="72" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">
      Another way to see it: C Aeolian holds the notes of E♭ major, played from its 6th degree
    </text>
    <text x="0" y="98" font-family="system-ui,sans-serif" font-size="11" fill="#E07A3F">
      Family relations: raise the 6th for Dorian; lower the 2nd for Phrygian; lower the 5th as well for Locrian
    </text>
  </g>
</svg>
```

## Listen: Aeolian

The structure is identical to natural minor. As you listen, watch for the single-note difference from Dorian
and Phrygian: raise the sixth, or lower the second, and the colour changes.

```audiolab
{"type":"scale","notes":["C4","D4","Eb4","F4","G4","Ab4","Bb4","C5"],"label":"C 爱奥尼亚调式（= 自然小调）","label_en":"C Aeolian mode (= natural minor)","hint":"点「上行」；与多里亚只差第 6 级","hint_en":"Try Up — only the sixth separates it from Dorian","gap":0.38}
```

## Common misconceptions

- "All modes on C use white keys." The white-key modes have different tonics. Parallel modes share C as tonic and therefore need different altered notes: C Aeolian uses E♭, A♭ and B♭; C Dorian uses E♭ and B♭.

## Related entries and comparisons

[[concept:minor-scale|自然小调]]；[[concept:dorian|多里亚调式]]；[[concept:phrygian|弗里吉亚调式]]。
:::
