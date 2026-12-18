---
id: melodic-mode-colour
site: theo
cat: T8
title: 调式与旋律色彩
title_en: Mode and Melodic Colour
summary: 换调式不改骨架，也能换掉整条旋律的情绪
summary_en: Change the mode without changing the skeleton, and the mood follows
level: core
tags: [乐理, 旋律, 调式]
tags_en: [theory, melody, mode]
alias: [调式旋律色彩, 旋律调式, melodic mode colour]
order: 416
links:
  - "[[concept:melody]]"
  - "[[concept:scale]]"
  - "[[concept:minor-scale]]"
  - "[[concept:dorian]]"
  - "[[concept:mixolydian]]"
instances:
  - mutopia-000049 | 《绿袖子》：常带多里亚味道，适合听调式色彩如何塑造旋律 | Greensleeves is often heard as Dorian-tinged, useful for hearing mode shape a melody
  - atepp-000195 | 德彪西《月光》：色彩先于功能，适合看调式材料如何决定旋律气质 | Debussy's Clair de lune puts colour before function, useful for seeing mode set a melody's character
  - thesession-015836 | 《茉莉花》：五声性线条，可与大小调版本对照色彩差异 | Jasmine Flower has a pentatonic line, useful for contrasting colour with major and minor versions
sources:
  - 李重光《音乐理论基础》，人民音乐出版社，调式与调性章节
  - 勋伯格《作曲基本原理》，人民音乐出版社，关于调式与旋律色彩的论述
  - Hindemith, The Craft of Musical Composition, 关于音阶材料与旋律气质的章节
  - "https://en.wikipedia.org/wiki/Special:Search?search=Mode%20and%20Melodic%20Colour · 在线核验入口（Wikipedia 检索页，延伸查证用）"
updated: 2026-12-18
---

::: zh
调式常被当成"音阶的名字"，但它对写作更实际的意义是：提供一组色彩选项。
同一条骨架，换一个调式，情绪就会改变。

## 核心洞见：特色音决定色彩

调式之间的差别集中在少数几个音上。这些音称为特色音，
它们与主音的关系决定了整个调式的色彩倾向。

| 调式 | 特色音 | 色彩倾向 |
|---|---|---|
| 大调 | 第七级紧贴主音 | 明亮、有导向性 |
| 混合利底亚 | 降第七级 | 松弛、不急于解决 |
| 多里亚 | 降三级与降七级 | 暗而不沉 |
| 自然小调 | 降三级、六级、七级 | 沉重、内敛 |

写作时，把这些特色音放在长音、强拍或落点上，色彩会被放大（与 [[concept:dorian|多里亚]] 和 [[concept:mixolydian|混合利底亚]] 的构造依据一致）。

## 为什么"同骨架换调式"是有效练习

保持轮廓与节奏不变，只换调式，等于把色彩这一个变量单独抽出来观察。
这比同时改许多参数更容易看清调式到底做了什么。

| 比较 | 改动 | 听到的变化 |
|---|---|---|
| 大调 → 混合利底亚 | 第七级降半音 | 导向性消失、变得松弛 |
| 大调 → 利底亚 | 第四级升半音 | 出现悬浮感 |
| 自然小调 → 多里亚 | 第六级升半音 | 从沉重变得开阔 |

## 下一步：给一条骨架写四个版本

取一条五音骨架，保持节奏与轮廓不变，分别用大调、混合利底亚、多里亚、自然小调来写。
写完后比较：哪一个版本最"想往前走"，哪一个最"愿意停下"。

| 阶段 | 任务 | 判断标准 |
|---|---|---|
| 一 | 写出四个版本 | 骨架与节奏完全一致 |
| 二 | 标出每版的特色音 | 能指出它落在哪里 |
| 三 | 把特色音移到落点 | 色彩被明显放大 |

## 图示：同一骨架的四种色彩

```svg
<svg viewBox="0 0 640 206" xmlns="http://www.w3.org/2000/svg">
  <g font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">
    <text x="24" y="22">骨架不变，只换调式 —— 色彩成为可以被单独观察的变量</text>
  </g>

  <g transform="translate(52,50)">
    <text x="0" y="0" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">大调</text>
    <text x="96" y="0" font-family="Georgia,serif" font-size="12" fill="#E07A3F">C  D  E  G  B  C</text>
    <text x="330" y="0" font-family="system-ui,sans-serif" font-size="10.5" fill="#E07A3F">第七级紧贴主音，导向强</text>

    <text x="0" y="36" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">混合利底亚</text>
    <text x="96" y="36" font-family="Georgia,serif" font-size="12" fill="#5B7FA8">C  D  E  G  B♭ C</text>
    <text x="330" y="36" font-family="system-ui,sans-serif" font-size="10.5" fill="#5B7FA8">降七级，松弛不急</text>

    <text x="0" y="72" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">多里亚</text>
    <text x="96" y="72" font-family="Georgia,serif" font-size="12" fill="#E8C547">C  D  E♭ G  B♭ C</text>
    <text x="330" y="72" font-family="system-ui,sans-serif" font-size="10.5" fill="#E8C547">暗而不沉</text>

    <text x="0" y="108" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">自然小调</text>
    <text x="96" y="108" font-family="Georgia,serif" font-size="12" fill="#6E6A64">C  D  E♭ G  A♭ B♭ C</text>
    <text x="330" y="108" font-family="system-ui,sans-serif" font-size="10.5" fill="#6E6A64">沉重内敛</text>

    <text x="0" y="146" font-family="system-ui,sans-serif" font-size="11" fill="#E8C547">
      特色音放在长音、强拍或落点上，色彩会被放大
    </text>
  </g>
</svg>
```

## 听一听：降第七级带来的松弛

先听 C 混合利底亚音阶，注意降七级如何取消"必须回主音"的拉力。
写作时若把这个降七级放在句尾落点，松弛感会被进一步放大。

```audiolab
{"type":"scale","notes":["C4","D4","E4","F4","G4","A4","Bb4","C5"],"label":"混合利底亚：降七级使导向性消失","label_en":"Mixolydian: the lowered seventh removes the pull home","hint":"与 C 大调对照听，注意第七级","hint_en":"Compare with C major and notice degree seven","gap":0.38}
```

## 常见误解

- 「调式只是音阶的名字」 → 调式是写作时的色彩选项，直接决定旋律气质。
- 「换调式必须重写旋律」 → 保持骨架与节奏，只改特色音，就能单独观察色彩变化。
- 「特色音放在哪里都一样」 → 放在长音、强拍或落点会明显放大色彩，见 [[concept:melody|旋律的构成]]。
- 「调式色彩无法比较」 → 同主音成对比较就能听出差别，方法是可操作的。
:::

::: en
Mode is often treated as merely the name of a scale, but its practical meaning for writing is that it offers a
set of colour choices. Keep the same skeleton, change the mode, and the mood changes.

## Core insight: the characteristic tone carries the colour

Modes differ at only a few notes. These are the characteristic tones, and their relation to the tonic decides
the overall colour.

| Mode | Characteristic tone | Colour tendency |
|---|---|---|
| major | degree 7 hugging the tonic | bright, directed |
| Mixolydian | lowered degree 7 | relaxed, in no hurry to resolve |
| Dorian | lowered degrees 3 and 7 | dark but not heavy |
| natural minor | lowered degrees 3, 6 and 7 | heavy, inward |

In writing, placing characteristic tones on long notes, strong beats or landing notes amplifies the colour —
the same objective basis used in [[concept:dorian|Dorian]] and [[concept:mixolydian|Mixolydian]].

## Why same-skeleton, different-mode is an effective exercise

Holding contour and rhythm fixed while changing only the mode isolates colour as a single variable. That is
easier to observe than changing many parameters at once.

| Comparison | Change | What you hear |
|---|---|---|
| major to Mixolydian | degree 7 lowered | direction disappears, it relaxes |
| major to Lydian | degree 4 raised | a sense of suspension appears |
| natural minor to Dorian | degree 6 raised | from heavy to open |

## Next step: four versions of one skeleton

Take a five-note skeleton, keep rhythm and contour fixed, and write it in major, Mixolydian, Dorian and natural
minor. Then compare: which version most wants to move forward, and which is most willing to stay still?

| Stage | Task | Criterion |
|---|---|---|
| one | write four versions | skeleton and rhythm identical |
| two | label each version's characteristic tone | say where it falls |
| three | move the characteristic tone to the landing | colour becomes clearly amplified |

## Diagram: four colours on one skeleton

```svg
<svg viewBox="0 0 640 206" xmlns="http://www.w3.org/2000/svg">
  <g font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">
    <text x="24" y="22">Skeleton unchanged, only the mode changed — colour becomes a variable you can inspect</text>
  </g>

  <g transform="translate(52,50)">
    <text x="0" y="0" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">Major</text>
    <text x="96" y="0" font-family="Georgia,serif" font-size="12" fill="#E07A3F">C  D  E  G  B  C</text>
    <text x="330" y="0" font-family="system-ui,sans-serif" font-size="10.5" fill="#E07A3F">degree 7 hugs the tonic, directed</text>

    <text x="0" y="36" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">Mixolydian</text>
    <text x="96" y="36" font-family="Georgia,serif" font-size="12" fill="#5B7FA8">C  D  E  G  B♭ C</text>
    <text x="330" y="36" font-family="system-ui,sans-serif" font-size="10.5" fill="#5B7FA8">lowered seventh, relaxed</text>

    <text x="0" y="72" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">Dorian</text>
    <text x="96" y="72" font-family="Georgia,serif" font-size="12" fill="#E8C547">C  D  E♭ G  B♭ C</text>
    <text x="330" y="72" font-family="system-ui,sans-serif" font-size="10.5" fill="#E8C547">dark but not heavy</text>

    <text x="0" y="108" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">Natural minor</text>
    <text x="96" y="108" font-family="Georgia,serif" font-size="12" fill="#6E6A64">C  D  E♭ G  A♭ B♭ C</text>
    <text x="330" y="108" font-family="system-ui,sans-serif" font-size="10.5" fill="#6E6A64">heavy, inward</text>

    <text x="0" y="146" font-family="system-ui,sans-serif" font-size="11" fill="#E8C547">
      Characteristic tones on long notes, strong beats or landings amplify the colour
    </text>
  </g>
</svg>
```

## Listen: the relaxation a lowered seventh brings

Hear the C Mixolydian scale and notice how the lowered seventh cancels the pull back to the tonic. In writing,
placing that lowered seventh on a landing note amplifies the relaxation further.

```audiolab
{"type":"scale","notes":["C4","D4","E4","F4","G4","A4","Bb4","C5"],"label":"Mixolydian: the lowered seventh removes the pull home","label_en":"Mixolydian: the lowered seventh removes the pull home","hint":"Compare with C major and notice degree seven","hint_en":"Compare with C major and notice degree seven","gap":0.38}
```

## Common misconceptions

- "A mode is just a scale's name." A mode is a set of colour choices for writing and directly sets a melody's character.
- "Changing mode means rewriting the melody." Hold the skeleton and rhythm fixed and change only the characteristic tones to isolate colour.
- "A characteristic tone sounds the same anywhere." On long notes, strong beats or landings it is markedly amplified — see [[concept:melody|the making of a melody]].
- "Modal colours cannot be compared." Same-tonic paired comparison makes the difference audible in a workable way.
:::
