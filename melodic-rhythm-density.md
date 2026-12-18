---
id: melodic-rhythm-density
site: theo
cat: T8
title: 旋律的节奏密度
title_en: Rhythmic Density in Melody
summary: 同样几个音，疏密一变，旋律性格就变
summary_en: The same pitches take on a new character when their density changes
level: core
tags: [乐理, 旋律, 节奏]
tags_en: [theory, melody, rhythm]
alias: [节奏密度, 旋律节奏密度, melodic rhythm density]
order: 414
links:
  - "[[concept:melody]]"
  - "[[concept:rhythm]]"
  - "[[concept:rhythmic-pattern]]"
  - "[[concept:phrase]]"
  - "[[concept:tempo]]"
instances:
  - thesession-019704 | 《小星星》：两种时值交替，密度均匀，适合当疏密变化的基准 | Twinkle alternates two values at an even density, a useful baseline
  - giantmidi-004040 | 李斯特《骷髅舞》：密集音型与留白交替，适合听密度如何制造推进 | Liszt's Danse Macabre alternates dense figures with gaps, useful for hearing density as drive
  - atepp-000083 | 斯克里亚宾《第一奏鸣曲》：节奏密度与张力同步变化，适合听密与松的对比 | Scriabin's First Sonata shifts density with tension, useful for hearing tight against loose
sources:
  - 勋伯格《作曲基本原理》，人民音乐出版社，关于节奏与旋律性格的章节
  - 李重光《音乐理论基础》，人民音乐出版社，节奏与音符时值部分
  - Hindemith, The Craft of Musical Composition, 关于节奏密度与乐句结构的论述
  - "https://en.wikipedia.org/wiki/Special:Search?search=Rhythmic%20Density%20in%20Melody · 在线核验入口（Wikipedia 检索页，延伸查证用）"
updated: 2026-12-18
---

::: zh
同一组音高，把它平均铺开或挤在一起，会得到两条完全不同的旋律。
节奏密度就是单位时间内音的数量——它是旋律性格最直接的来源之一。

## 核心洞见：密度是独立的维度

在 [[concept:melody|旋律]] 的四个维度里，节奏可以单独改变而音高不动。
这意味着密度不是音高的附属品，而是一项独立的写作决定。

| 密度 | 单位时间内的音数 | 听感 |
|---|---|---|
| 疏 | 少 | 稳定、宽阔、适合停顿 |
| 中 | 适中 | 平衡、易唱 |
| 密 | 多 | 推进、紧张、适合高潮 |

一条旋律若从头到尾密度不变，听感会趋于平板；疏密交替才有呼吸。

## 为什么密度曲线与呼吸一致

密集音型需要连续的气息或动作支撑，通常出现在乐句的中段；
稀疏的音则出现在句首的起势与句尾的收束（见 [[concept:phrase|乐句]]）。

因此密度安排本质上是能量安排：把最密的段落留给张力最高的地方，
而不是平均分配到每个小节。这与 [[concept:tempo|速度]] 的选择共同决定听感。

## 下一步：同一音序做三种密度

取一条八音旋律，保持音高顺序与总时长不变，做三种版本：
全部均分、前密后疏、前疏后密。比较三者的性格差异。

| 版本 | 密度安排 | 预期效果 |
|---|---|---|
| 均分 | 全句一致 | 平稳、像练习 |
| 前密后疏 | 先紧后松 | 推向落点后释放 |
| 前疏后密 | 先松后紧 | 逐渐推进、句尾紧张 |

## 图示：三种密度曲线

```svg
<svg viewBox="0 0 640 202" xmlns="http://www.w3.org/2000/svg">
  <g font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">
    <text x="24" y="22">音高不变，只改疏密 —— 性格随之改变</text>
  </g>

  <g transform="translate(52,52)">
    <text x="0" y="0" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">均分</text>
    <text x="96" y="0" font-family="system-ui,sans-serif" font-size="12" fill="#5B7FA8">q  q  q  q  q  q  q  q</text>
    <text x="430" y="0" font-family="system-ui,sans-serif" font-size="10.5" fill="#5B7FA8">平稳、像练习</text>

    <text x="0" y="40" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">前密后疏</text>
    <text x="96" y="40" font-family="system-ui,sans-serif" font-size="12" fill="#E07A3F">e e e e q  q  h</text>
    <text x="430" y="40" font-family="system-ui,sans-serif" font-size="10.5" fill="#E07A3F">推向落点后释放</text>

    <text x="0" y="80" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">前疏后密</text>
    <text x="96" y="80" font-family="system-ui,sans-serif" font-size="12" fill="#E8C547">h  q  q  e e e e</text>
    <text x="430" y="80" font-family="system-ui,sans-serif" font-size="10.5" fill="#E8C547">逐渐推进、句尾紧</text>

    <text x="0" y="126" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">
      密度是能量安排：把最密的段落留给张力最高处，而不是平均分到每小节
    </text>
  </g>
</svg>
```

## 听一听：先听均分，再想密化

先听四个均分四分音符的稳态，再想象把同样的时间分成更密的音。
参照还在，只是细分变了——这就是密度变化。

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q","bpm":92,"label":"均分四拍：密度稳定的基准","label_en":"Four even beats: a steady-density baseline","hint":"先听均分，再想象同一拍内加入更多音","hint_en":"Hear the even beats, then imagine more notes inside them"}
```

## 常见误解

- 「密度由速度决定」 → 速度是背景，密度是单位时间内的音数；放慢速度不会自动改变密度关系。
- 「音越密越精彩」 → 密带来推进，也消耗气息；没有疏作对照，密就失去效果。
- 「密度必须每小节一致」 → 一致的密度趋于平板；疏密交替才有呼吸与结构。
- 「改密度等于改旋律的音高」 → 音高可以完全不变，性格仍然改变，见 [[concept:rhythmic-pattern|节奏型]]。
:::

::: en
Set the same pitches evenly across a phrase or crowd them together and you get two entirely different melodies.
Rhythmic density — the number of notes per unit of time — is one of the most direct sources of melodic
character.

## Core insight: density is an independent dimension

Among the four dimensions of [[concept:melody|melody]], rhythm can change while pitch stays fixed. Density is
therefore an independent writing decision, not an accessory of pitch.

| Density | Notes per unit of time | Feel |
|---|---|---|
| sparse | few | stable, broad, suited to resting |
| medium | moderate | balanced, singable |
| dense | many | driving, tense, suited to climax |

A melody with unchanging density throughout tends to lie flat; alternating sparse and dense passages gives it
breath.

## Why the density curve follows breathing

Dense figures need continuous breath or motion and usually fall in the middle of a phrase; sparse notes mark
its opening gesture and its close (see [[concept:phrase|phrase]]).

Density planning is thus energy planning: save the densest passage for the point of highest tension rather
than spreading it evenly across bars. Together with [[concept:tempo|tempo]], it decides the feel.

## Next step: three densities of one pitch sequence

Take an eight-note melody and keep its pitch order and total duration fixed. Make three versions: all even,
dense then sparse, and sparse then dense. Compare their characters.

| Version | Density plan | Expected effect |
|---|---|---|
| even | uniform throughout | steady, exercise-like |
| dense to sparse | tight then loose | drive to the landing, then release |
| sparse to dense | loose then tight | gradual push, tension at the end |

## Diagram: three density curves

```svg
<svg viewBox="0 0 640 202" xmlns="http://www.w3.org/2000/svg">
  <g font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">
    <text x="24" y="22">Same pitches, only density changed — the character changes with it</text>
  </g>

  <g transform="translate(52,52)">
    <text x="0" y="0" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">Even</text>
    <text x="96" y="0" font-family="system-ui,sans-serif" font-size="12" fill="#5B7FA8">q  q  q  q  q  q  q  q</text>
    <text x="430" y="0" font-family="system-ui,sans-serif" font-size="10.5" fill="#5B7FA8">steady, exercise-like</text>

    <text x="0" y="40" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">Dense to sparse</text>
    <text x="96" y="40" font-family="system-ui,sans-serif" font-size="12" fill="#E07A3F">e e e e q  q  h</text>
    <text x="430" y="40" font-family="system-ui,sans-serif" font-size="10.5" fill="#E07A3F">drive then release</text>

    <text x="0" y="80" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">Sparse to dense</text>
    <text x="96" y="80" font-family="system-ui,sans-serif" font-size="12" fill="#E8C547">h  q  q  e e e e</text>
    <text x="430" y="80" font-family="system-ui,sans-serif" font-size="10.5" fill="#E8C547">gradual push, tight ending</text>

    <text x="0" y="126" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">
      Density is energy planning: save the densest passage for peak tension, not every bar equally
    </text>
  </g>
</svg>
```

## Listen: hear evenness, then imagine densification

Hear four even quarter beats as a baseline, then imagine filling the same span with more notes. The reference
stays while only the subdivision changes — that is density at work.

```audiolab
{"type":"rhythm","sig":"4/4","pattern":"q q q q","bpm":92,"label":"Four even beats: a steady-density baseline","label_en":"Four even beats: a steady-density baseline","hint":"Hear the even beats, then imagine more notes inside them","hint_en":"Hear the even beats, then imagine more notes inside them"}
```

## Common misconceptions

- "Density is decided by tempo." Tempo is the background; density is notes per unit of time, and slowing down does not by itself change the density relation.
- "Denser means better." Density drives but also spends breath; without sparse passages as contrast it loses its effect.
- "Density must be uniform from bar to bar." Uniform density tends to lie flat; alternation creates breath and structure.
- "Changing density means changing pitches." The pitches can stay exactly the same while the character changes — see [[concept:rhythmic-pattern|rhythmic pattern]].
:::
