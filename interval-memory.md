---
id: interval-memory
site: theo
cat: T11
title: 音程听觉记忆：声音消失之后
title_en: Auditory Memory for Intervals After the Sound Stops
summary: 听得出不算记住，能在声音消失后比较才算
summary_en: Recognising an interval is not enough; you must hold and compare it after the sound stops
level: core
tags: [乐理, 练耳, 记忆]
tags_en: [theory, ear training, memory]
alias: [音程记忆, 音程听觉记忆, interval memory]
order: 406
links:
  - "[[concept:interval-ear-training]]"
  - "[[concept:interval-hearing]]"
  - "[[concept:ear-training]]"
  - "[[concept:memorization]]"
  - "[[concept:melody-ear-training]]"
instances:
  - mutopia-000522 | 《欢乐颂》主题：上行大三度与下行小三度反复出现，适合在记忆中比较同类音程 | Ode to Joy repeats rising major and falling minor thirds, useful for comparing them in memory
  - thesession-019704 | 《小星星》：音程只有几种且不断重复，适合练"延迟后还能认出同一个音程" | Twinkle uses few intervals repeatedly, useful for recognising the same interval after a delay
  - giantmidi-006222 | 音阶与终止练习：音程序列规整，可作为"保持一串音程再复述"的材料 | Scale and cadence exercises have orderly interval sequences, good for holding and reproducing a chain
sources:
  - 《视唱练耳教程》第一册，人民音乐出版社，音程听辨与音程记忆章节
  - 李重光《音乐理论基础》，人民音乐出版社，音程分类与识别部分
  - Seashore, C. E., The Psychology of Musical Talent, 关于音高与音程记忆的实验章节
  - "https://en.wikipedia.org/wiki/Special:Search?search=Auditory%20Memory%20for%20Intervals%20After%20the%20Sound%20Stops · 在线核验入口（Wikipedia 检索页，延伸查证用）"
updated: 2026-12-18
---

::: zh
音程听辨问的是"这两音之间有多宽"。音程听觉记忆问的是另一件事：
声音停了之后，你还能不能在脑中保持它，并在下一次出现时认出来。
这是听写、和弦连接与旋律模唱共同的底层能力。

## 核心洞见：识别与记忆是两件事

当两个音正在响时，宽度可以直接听到。声音一停，听觉印象很快衰减，
必须靠内部复述把它保持住，才能与后来出现的音程比较。

| 阶段 | 发生什么 | 常见失败 |
|---|---|---|
| 呈现 | 两音先后或同时响起 | 走神，没抓住起点 |
| 保持 | 声音消失后在脑中留存 | 一停就忘，无法复述 |
| 比较 | 下一个音程出现时作对照 | 只凭模糊印象猜 |

多数"听不出音程"的问题，其实卡在保持这一环，而不是识别这一环。

## 为什么内部复述有效

听觉记忆的保持时间很短，但可以通过主动复述延长。
对音程来说，最有效的复述不是想数字，而是默唱：在脑中把两个音再唱一遍，
或者用已知的旋律锚点把它固定下来（见 [[concept:interval-ear-training|音程的听辨方法]]）。

默唱之所以有效，是因为它把"听觉印象"转成"运动与听觉的联合痕迹"，两条通道共同保持同一信息。

## 下一步：把延迟时间拉长

训练按延迟时间分级。起步是零延迟——听完立即复述；
然后加入一拍、两拍的静默；最后加入插入音，让目标音程与后续材料相隔更久。

| 阶段 | 延迟 | 任务 |
|---|---|---|
| 一 | 零延迟 | 听完立即默唱并说出音程 |
| 二 | 一至两拍静默 | 静默后复述同一个音程 |
| 三 | 中间插入其他音程 | 在干扰后认出最初那个音程 |

《欢乐颂》与《小星星》都适合第三阶段：它们的音程种类少而重复多，干扰可控。

## 图示：呈现、保持、比较

```svg
<svg viewBox="0 0 640 196" xmlns="http://www.w3.org/2000/svg">
  <g font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">
    <text x="24" y="22">一个音程要被记住，必须走过三个阶段 —— 多数问题卡在"保持"</text>
  </g>

  <g transform="translate(52,54)">
    <rect x="0" y="0" width="150" height="40" rx="3" fill="#E07A3F"/>
    <text x="75" y="25" font-family="system-ui,sans-serif" font-size="11" fill="#1A0E06" text-anchor="middle">呈现 · 两音响起</text>
    <text x="164" y="25" font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">→</text>

    <rect x="190" y="0" width="150" height="40" rx="3" fill="#E8C547"/>
    <text x="265" y="25" font-family="system-ui,sans-serif" font-size="11" fill="#1A0E06" text-anchor="middle">保持 · 默唱复述</text>
    <text x="354" y="25" font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">→</text>

    <rect x="380" y="0" width="150" height="40" rx="3" fill="#5B7FA8"/>
    <text x="455" y="25" font-family="system-ui,sans-serif" font-size="11" fill="#F2EEE6" text-anchor="middle">比较 · 认出下一个</text>

    <text x="0" y="76" font-family="system-ui,sans-serif" font-size="11" fill="#E07A3F">此刻宽度直接可听</text>
    <text x="190" y="76" font-family="system-ui,sans-serif" font-size="11" fill="#E8C547">声音停了，用默唱把它留住</text>
    <text x="380" y="76" font-family="system-ui,sans-serif" font-size="11" fill="#5B7FA8">与后来出现的音程对照</text>

    <text x="0" y="114" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">
      训练顺序：零延迟复述 → 一至两拍静默 → 插入干扰后再认出
    </text>
  </g>
</svg>
```

## 听一听：停了之后还能想起它

先听 C4 到 E4 的大三度，然后在心里默唱这两个音，再听hint里提示的变化。
关键不是当时听出宽度，而是声音消失后还能把它保持住。

```audiolab
{"type":"interval","a":"C4","b":"E4","label":"大三度：先听，再在脑中默唱保持","label_en":"A major third: hear it, then hold it by singing internally","hint":"声音停后默唱两音，不要想数字","hint_en":"After it stops, sing the two tones internally rather than counting","hint2":"把延迟从零拍逐步拉长到两拍，是这一练习的核心进阶。","hint2_en":"Extending the delay from zero to two beats is the core progression of this exercise."}
```

## 常见误解

- 「听得出音程就等于记住了音程」 → 正在响时能识别，与声音停后能保持，是两种能力。
- 「记音程就是背半音数」 → 数字容易遗忘；默唱形成的听觉与运动痕迹更稳固。
- 「记忆差是天赋问题」 → 保持时间可以通过分级延迟训练延长，见 [[concept:memorization|记忆方法]]。
- 「练记忆要用复杂音程」 → 起步应用重复多、种类少的材料，先保证保持成功再加干扰。
:::

::: en
Interval hearing asks how wide two notes are. Auditory memory for intervals asks a different question: after
the sound stops, can you hold it in mind and recognise it when it returns? This is the shared foundation of
dictation, chord-progression hearing and melodic imitation.

## Core insight: recognition and memory are different skills

While two notes are sounding, their width is directly audible. Once they stop, the impression fades quickly
and must be kept alive through internal rehearsal before it can be compared with a later interval.

| Stage | What happens | Usual failure |
|---|---|---|
| presentation | two notes sound together or in sequence | attention drifts, the starting point is missed |
| retention | the sound is held in mind after it stops | forgotten at once, cannot be reproduced |
| comparison | a later interval is judged against it | guessing from a vague impression |

Most cases of "I cannot hear intervals" are failures of retention, not of recognition.

## Why internal rehearsal works

Auditory retention is brief but can be extended by active rehearsal. For intervals, the most effective
rehearsal is not thinking of a number but silent singing: sing the two notes again in the mind, or fix them
with a known melodic anchor (see [[concept:interval-ear-training|methods for hearing intervals]]).

Silent singing works because it converts an auditory impression into a combined motor and auditory trace,
with two channels holding the same information.

## Next step: lengthen the delay

Train in levels of delay. Start with zero delay — reproduce immediately. Then insert one or two beats of
silence. Finally insert other intervals, so the target is separated from later material by interference.

| Stage | Delay | Task |
|---|---|---|
| one | none | sing internally and name the interval at once |
| two | one or two beats of silence | reproduce the same interval after the silence |
| three | other intervals inserted | recognise the first interval after interference |

The Ode of Joy and Twinkle both suit stage three: their intervals are few and repeated, so interference stays
manageable.

## Diagram: presentation, retention, comparison

```svg
<svg viewBox="0 0 640 196" xmlns="http://www.w3.org/2000/svg">
  <g font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">
    <text x="24" y="22">An interval must pass three stages to be remembered — most failures occur at retention</text>
  </g>

  <g transform="translate(52,54)">
    <rect x="0" y="0" width="150" height="40" rx="3" fill="#E07A3F"/>
    <text x="75" y="25" font-family="system-ui,sans-serif" font-size="11" fill="#1A0E06" text-anchor="middle">Present · tones sound</text>
    <text x="164" y="25" font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">→</text>

    <rect x="190" y="0" width="150" height="40" rx="3" fill="#E8C547"/>
    <text x="265" y="25" font-family="system-ui,sans-serif" font-size="11" fill="#1A0E06" text-anchor="middle">Retain · sing internally</text>
    <text x="354" y="25" font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">→</text>

    <rect x="380" y="0" width="150" height="40" rx="3" fill="#5B7FA8"/>
    <text x="455" y="25" font-family="system-ui,sans-serif" font-size="11" fill="#F2EEE6" text-anchor="middle">Compare · recognise the next</text>

    <text x="0" y="76" font-family="system-ui,sans-serif" font-size="11" fill="#E07A3F">width is directly audible now</text>
    <text x="190" y="76" font-family="system-ui,sans-serif" font-size="11" fill="#E8C547">when it stops, keep it by silent singing</text>
    <text x="380" y="76" font-family="system-ui,sans-serif" font-size="11" fill="#5B7FA8">judge it against the later interval</text>

    <text x="0" y="114" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">
      Progression: reproduce at once → one or two beats of silence → recognise after interference
    </text>
  </g>
</svg>
```

## Listen: remember it after it stops

Hear C4 to E4, then sing those two tones internally before reading the hint. The point is not naming the width
while it sounds, but holding it after it stops.

```audiolab
{"type":"interval","a":"C4","b":"E4","label":"A major third: hear it, then hold it by singing internally","label_en":"A major third: hear it, then hold it by singing internally","hint":"After it stops, sing the two tones internally rather than counting","hint_en":"After it stops, sing the two tones internally rather than counting","hint2":"Extending the delay from zero to two beats is the core progression of this exercise.","hint2_en":"Extending the delay from zero to two beats is the core progression of this exercise."}
```

## Common misconceptions

- "Recognising an interval means you have remembered it." Hearing it while it sounds and holding it afterwards are different skills.
- "Remembering means counting semitones." Numbers are easy to lose; the auditory-motor trace from silent singing is sturdier.
- "Poor memory is a matter of talent." Retention can be extended through graded delay training, see [[concept:memorization|memory methods]].
- "Use complex intervals to train memory." Begin with material that repeats and uses few interval types, then add interference.
:::
