---
id: melodic-dictation
site: theo
cat: T11
title: 旋律听写：从轮廓到音高
title_en: Melodic Dictation from Contour to Pitch
summary: 先记轮廓与节奏，再落音高，听写才不是猜
summary_en: Capture contour and rhythm first, then pitches — dictation is not guesswork
level: core
tags: [乐理, 练耳, 听写]
tags_en: [theory, ear training, dictation]
alias: [旋律听写, 听写, melodic dictation]
order: 401
links:
  - "[[concept:ear-training]]"
  - "[[concept:sight-singing]]"
  - "[[concept:interval-hearing]]"
  - "[[concept:rhythm-hearing]]"
  - "[[concept:scale-hearing]]"
instances:
  - mutopia-000522 | 《欢乐颂》主题：级进为主、重复清楚，适合从"记轮廓"开始练旋律听写 | Ode to Joy is mostly stepwise with clear repetition, a good start for dictating contour
  - thesession-019704 | 《小星星》：五音两值，干扰最少，适合练"先定节奏骨架再填音高" | Twinkle uses five notes and two values, ideal for fixing the rhythmic skeleton before pitches
  - giantmidi-006222 | 音阶与终止练习：结尾落点明确，适合练"最后一级是否回到主音"的判断 | Scale and cadence exercises have clear landings, useful for judging whether the last degree returns to the tonic
sources:
  - 《视唱练耳教程》第一册，人民音乐出版社，旋律听写与单声部听记章节
  - 李重光《音乐理论基础》，人民音乐出版社，音程与旋律部分
  - 上海音乐学院视唱练耳教研室《视唱练耳分级教程》，中级册听写部分
  - "https://en.wikipedia.org/wiki/Special:Search?search=Melodic%20Dictation%20from%20Contour%20to%20Pitch · 在线核验入口（Wikipedia 检索页，延伸查证用）"
updated: 2026-12-18
---

::: zh
旋律听写常被当成"听一遍就写出音名"的测验。实际上它是一项可以拆解的技能：
工作记忆一次只能稳住有限的信息，所以必须分层记录，把不同维度分给不同的遍数。

## 核心洞见：听写是分层记录，不是一次性猜测

一条短旋律至少包含四个可分离的维度：轮廓、节奏、级数、音高。
把它们压在同一遍里听，结果往往是顾此失彼。

| 层级 | 这一遍只追什么 | 记下来的形式 |
|---|---|---|
| 轮廓 | 上行、下行、还是平走 | 用箭头或折线画出来 |
| 节奏 | 长短组合与拍数 | 用「哒」念出来，敲出来 |
| 级数 | 每个音相对主音是第几级 | 写 1 2 3 5 这样的数字 |
| 音高 | 具体音名与谱面位置 | 最后一步才落到五线谱 |

轮廓与节奏先落地，是因为它们属于低频信息，最不容易被后面的音"冲掉"。

## 为什么顺序不能反

先写音高再补节奏，是最常见的失败路径。原因有两层：

其一，孤立的音高在听觉里停留时间很短，而轮廓与节奏可以整体留住。
其二，音高的判断依赖参照系——只有先知道主音和调（见 [[concept:scale-hearing|调性听辨]]），
"这个音是三级还是四级"才有意义。

所以正确的顺序是：轮廓 → 节奏 → 级数 → 音高。
每一遍都带着上一遍的成果去听，而不是从零开始。

## 下一步：把练习拆到足够小

起步材料要满足三个条件：两小节以内、音域不超过一个八度、以级进为主。
《欢乐颂》主题与《小星星》都符合这三个条件，是验证方法的标准材料。

| 阶段 | 材料 | 目标 |
|---|---|---|
| 第一阶段 | 两小节、五音以内 | 只画轮廓，不写音名 |
| 第二阶段 | 四小节、加入一个跳进 | 轮廓加节奏同时记 |
| 第三阶段 | 八小节、含转调或离调 | 写出完整级数，再落谱 |

每个阶段都要做到"听三遍能完整写出"才进入下一阶段。
三遍的分工是：第一遍轮廓，第二遍节奏，第三遍级数与音名。

## 图示：四层听写流程

```svg
<svg viewBox="0 0 640 216" xmlns="http://www.w3.org/2000/svg">
  <g font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">
    <text x="24" y="22">四遍听写，每遍只追一个维度 —— 前一遍的成果是后一遍的地基</text>
  </g>

  <g transform="translate(52,54)">
    <rect x="0" y="-16" width="118" height="32" rx="3" fill="#5B7FA8"/>
    <text x="59" y="5" font-family="system-ui,sans-serif" font-size="11" fill="#F2EEE6" text-anchor="middle">第一遍 · 轮廓</text>
    <text x="132" y="5" font-family="system-ui,sans-serif" font-size="10.5" fill="#5B7FA8">↑ ↑ ↓ ↓ — 画折线</text>

    <rect x="0" y="34" width="118" height="32" rx="3" fill="#E8C547"/>
    <text x="59" y="55" font-family="system-ui,sans-serif" font-size="11" fill="#1A0E06" text-anchor="middle">第二遍 · 节奏</text>
    <text x="132" y="55" font-family="system-ui,sans-serif" font-size="10.5" fill="#E8C547">哒 哒 哒啊 — 敲出来</text>

    <rect x="0" y="84" width="118" height="32" rx="3" fill="#E07A3F"/>
    <text x="59" y="105" font-family="system-ui,sans-serif" font-size="11" fill="#1A0E06" text-anchor="middle">第三遍 · 级数</text>
    <text x="132" y="105" font-family="system-ui,sans-serif" font-size="10.5" fill="#E07A3F">1 2 3 1 — 定主音</text>

    <rect x="0" y="134" width="118" height="32" rx="3" fill="#6E6A64"/>
    <text x="59" y="155" font-family="system-ui,sans-serif" font-size="11" fill="#F2EEE6" text-anchor="middle">第四遍 · 音高</text>
    <text x="132" y="155" font-family="system-ui,sans-serif" font-size="10.5" fill="#6E6A64">C D E C — 最后落谱</text>

    <text x="0" y="192" font-family="system-ui,sans-serif" font-size="11" fill="#E8C547">
      关键：轮廓与节奏是低频信息，最抗遗忘；音高必须等主音与调建立之后再写
    </text>
  </g>
</svg>
```

## 听一听：先抓轮廓，别急着写音名

用下面这条五级上行再折返的短句练第一遍听写。先只听"往上走了几步、再往下走了几步"，
不要急于说出音名。轮廓记住之后，再进入节奏与级数。

```audiolab
{"type":"scale","notes":["C4","D4","E4","G4","E4","D4","C4"],"label":"先记轮廓：上行四音后折返","label_en":"First capture the contour: four notes up, then back down","hint":"第一遍只用手比划高低，不写音名","hint_en":"On the first pass, trace the shape with your hand and do not name notes","gap":0.42}
```

## 常见误解

- 「听写就是听出绝对音名」 → 主音与调建立之后，相对级数才是可靠抓手；绝对音名不是听写的目标。
- 「一遍听不出就说明听错了」 → 分层听写本来就需要多遍，每遍只追一个维度。
- 「先把音符写下来，节奏回头补」 → 顺序反了：节奏是骨架，音高是挂在骨架上的。
- 「听写材料越复杂进步越快」 → 复杂材料会同时干扰四个维度；两小节五音的材料才能把方法练扎实。
:::

::: en
Melodic dictation is often treated as a test of writing down note names after one hearing. It is actually a skill
you can break apart: working memory can hold only so much at once, so you must record in layers and give each
dimension its own pass.

## Core insight: dictation is layered recording, not one-shot guessing

A short melody carries at least four separable dimensions: contour, rhythm, scale degrees and pitch.
Trying to hear them all in one pass usually costs you accuracy somewhere.

| Layer | What to chase in this pass | What to write down |
|---|---|---|
| contour | rising, falling or level | arrows or a line sketch |
| rhythm | durations and beats | clap or speak it |
| degrees | each note's degree relative to the tonic | numbers such as 1 2 3 5 |
| pitch | actual note names and staff positions | only at the very end |

Contour and rhythm settle first because they are low-frequency information, the least likely to be washed out
by later notes.

## Why the order cannot be reversed

Writing pitches first and filling in rhythm later is the most common route to failure, for two reasons.

First, isolated pitches do not stay in hearing for long, while contour and rhythm can be held as a whole.
Second, pitch judgement depends on a frame of reference — only after you know the tonic and the key
(see [[concept:scale-hearing|hearing key]]) does "is this degree three or four" mean anything.

So the right order is contour → rhythm → degrees → pitch. Each pass carries the previous pass's results
forward instead of starting over.

## Next step: shrink the exercise enough

Starting material should meet three conditions: within two bars, no wider than an octave, and mostly stepwise.
The Ode of Joy theme and Twinkle both qualify and are standard material for testing the method.

| Stage | Material | Goal |
|---|---|---|
| one | two bars, five notes or fewer | sketch the contour only, no note names |
| two | four bars with one leap added | record contour and rhythm together |
| three | eight bars with modulation | write full degrees, then place on the staff |

Stay at each stage until you can write a complete answer in three hearings. Divide those three passes like this:
contour, rhythm, then degrees and note names.

## Diagram: the four-layer dictation flow

```svg
<svg viewBox="0 0 640 216" xmlns="http://www.w3.org/2000/svg">
  <g font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">
    <text x="24" y="22">Four passes, one dimension each — each result becomes the ground for the next</text>
  </g>

  <g transform="translate(52,54)">
    <rect x="0" y="-16" width="118" height="32" rx="3" fill="#5B7FA8"/>
    <text x="59" y="5" font-family="system-ui,sans-serif" font-size="11" fill="#F2EEE6" text-anchor="middle">Pass 1 · contour</text>
    <text x="132" y="5" font-family="system-ui,sans-serif" font-size="10.5" fill="#5B7FA8">up up down down — sketch it</text>

    <rect x="0" y="34" width="118" height="32" rx="3" fill="#E8C547"/>
    <text x="59" y="55" font-family="system-ui,sans-serif" font-size="11" fill="#1A0E06" text-anchor="middle">Pass 2 · rhythm</text>
    <text x="132" y="55" font-family="system-ui,sans-serif" font-size="10.5" fill="#E8C547">ta ta ta-a — clap it</text>

    <rect x="0" y="84" width="118" height="32" rx="3" fill="#E07A3F"/>
    <text x="59" y="105" font-family="system-ui,sans-serif" font-size="11" fill="#1A0E06" text-anchor="middle">Pass 3 · degrees</text>
    <text x="132" y="105" font-family="system-ui,sans-serif" font-size="10.5" fill="#E07A3F">1 2 3 1 — fix the tonic</text>

    <rect x="0" y="134" width="118" height="32" rx="3" fill="#6E6A64"/>
    <text x="59" y="155" font-family="system-ui,sans-serif" font-size="11" fill="#F2EEE6" text-anchor="middle">Pass 4 · pitch</text>
    <text x="132" y="155" font-family="system-ui,sans-serif" font-size="10.5" fill="#6E6A64">C D E C — write the staff</text>

    <text x="0" y="192" font-family="system-ui,sans-serif" font-size="11" fill="#E8C547">
      Key point: contour and rhythm are low-frequency and resist forgetting; pitch must wait for the tonic and key
    </text>
  </g>
</svg>
```

## Listen: capture the contour before naming notes

Use this short phrase that rises through four steps and folds back. On the first pass, hear only how many steps
go up and how many come down. Do not rush to name notes. Once the contour is fixed, move on to rhythm and degrees.

```audiolab
{"type":"scale","notes":["C4","D4","E4","G4","E4","D4","C4"],"label":"Capture the contour first: four notes up, then back down","label_en":"Capture the contour first: four notes up, then back down","hint":"Trace the shape with your hand and do not name notes","hint_en":"Trace the shape with your hand and do not name notes","gap":0.42}
```

## Common misconceptions

- "Dictation means naming absolute pitches." Once the tonic and key are fixed, relative degrees are the reliable grip; absolute names are not the goal.
- "If I cannot get it in one hearing, I heard it wrong." Layered dictation is meant to take several passes, each chasing one dimension.
- "Write the notes first and add rhythm later." That reverses the order: rhythm is the skeleton and pitches hang on it.
- "Harder material makes faster progress." Complex material interferes with all four dimensions at once; two bars of five notes are what make the method solid.
:::
