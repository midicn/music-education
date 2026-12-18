---
id: harmonic-function-hearing
site: theo
cat: T11
title: 和声功能听辨：听它要往哪走
title_en: Hearing Harmonic Function and Where It Wants to Go
summary: 和弦的意义不在性质，而在它在调里的位置与去向
summary_en: A chord's meaning lies in its position in the key, not only in its quality
level: core
tags: [乐理, 练耳, 和声]
tags_en: [theory, ear training, harmony]
alias: [功能听辨, 和声功能听辨, harmonic function hearing]
order: 403
links:
  - "[[concept:harmonic-function]]"
  - "[[concept:chord-hearing]]"
  - "[[concept:cadence]]"
  - "[[concept:tonal-center]]"
  - "[[concept:voice-leading]]"
instances:
  - giantmidi-006222 | 音阶与终止练习：终止式最规整，是听 T 与 D 落地感的标准材料 | Scale and cadence exercises are the most regular way to hear T and D landings
  - cyberhymnal-000695 | 赞美诗《Sound Ye the Trumpet Call》：和声节奏清楚，适合听功能的来回收束 | This hymn has clear harmonic rhythm, useful for hearing functional arrival
  - mutopia-000522 | 《欢乐颂》主题：主属关系一目了然，适合从 I 与 V 的对比起步 | Ode to Joy makes the tonic-dominant relation obvious, a good start with I against V
sources:
  - 《和声学教程》，人民音乐出版社，功能组与主属关系章节
  - 勋伯格《和声学》，人民音乐出版社，关于调性与功能感的论述
  - Rameau, Traité d'harmonie, 关于和弦功能与低音的章节
  - "https://en.wikipedia.org/wiki/Special:Search?search=Hearing%20Harmonic%20Function%20and%20Where%20It%20Wants%20to%20Go · 在线核验入口（Wikipedia 检索页，延伸查证用）"
updated: 2026-12-18
---

::: zh
听到一个大三和弦，说出"这是大三和弦"只完成了一半。另一半是：它在调里是什么角色，
接下来要去哪里。后一半才是功能听辨。

## 核心洞见：同一个和弦，位置不同则任务不同

功能和声把调里的和弦归成三组：主功能、属功能、下属功能。
同样的和弦性质，在不同功能组里带着不同的倾向。

| 功能组 | 常见的级 | 听觉任务 |
|---|---|---|
| 主功能 | I、vi | 稳定、可以停 |
| 下属功能 | IV、ii | 离开主，准备走向属 |
| 属功能 | V、vii | 带张力，要求回到主 |

判断功能时，性质（大、小）只提供线索，不能单独下结论。
大三和弦在 I 级是家，在 V 级是要走的路——这一点与 [[concept:harmonic-function|和声功能]] 的论述一致。

## 为什么终止式是最好的实验室

终止式把功能关系压缩到最短的时间跨度里，是练功能听辨最有效的材料。
先听三种基本落点：

| 终止 | 进行 | 听觉结果 |
|---|---|---|
| 正格终止 | V → I | 明确落地 |
| 变格终止 | IV → I | 柔和落地 |
| 阻碍终止 | V → vi | 看似要落，却被推迟 |

听的时候先只判断"稳还是不稳"，再判断"是哪一组功能"。
这个顺序很重要：稳定性是更可靠的第一线索，因为导音与七音的倾向直接造成紧张感。

## 下一步：从两和弦走到完整乐句

起步只听两个和弦：V → I 与 I → V，比较它们方向感的差异。
第二步加入 IV，听"下属 → 属 → 主"这条最长的功能路线。
第三步在真实作品里标出每一次终止，并预测下一拍会落到哪一组。

| 阶段 | 任务 | 判断标准 |
|---|---|---|
| 一 | 听 V → I 与 I → V 的区别 | 能说出哪一个"还没完" |
| 二 | 听 IV → V → I | 能按顺序说出三组功能 |
| 三 | 在乐句里预测落点 | 在终止出现前说出会落到哪一级 |

## 图示：三组功能的循环

```svg
<svg viewBox="0 0 640 196" xmlns="http://www.w3.org/2000/svg">
  <g font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">
    <text x="24" y="22">三组功能不是三个和弦，而是三个角色 —— 同一性质可扮演不同角色</text>
  </g>

  <g transform="translate(52,54)">
    <rect x="0" y="0" width="150" height="40" rx="3" fill="#5B7FA8"/>
    <text x="75" y="25" font-family="system-ui,sans-serif" font-size="11" fill="#F2EEE6" text-anchor="middle">主 T · I / vi</text>
    <text x="164" y="25" font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">→</text>

    <rect x="190" y="0" width="150" height="40" rx="3" fill="#E8C547"/>
    <text x="265" y="25" font-family="system-ui,sans-serif" font-size="11" fill="#1A0E06" text-anchor="middle">下属 S · IV / ii</text>
    <text x="354" y="25" font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">→</text>

    <rect x="380" y="0" width="150" height="40" rx="3" fill="#E07A3F"/>
    <text x="455" y="25" font-family="system-ui,sans-serif" font-size="11" fill="#1A0E06" text-anchor="middle">属 D · V / vii</text>

    <text x="0" y="76" font-family="system-ui,sans-serif" font-size="11" fill="#5B7FA8">可停、稳定</text>
    <text x="190" y="76" font-family="system-ui,sans-serif" font-size="11" fill="#E8C547">离开主，准备走向属</text>
    <text x="380" y="76" font-family="system-ui,sans-serif" font-size="11" fill="#E07A3F">带张力，要求回到主</text>

    <text x="0" y="114" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">
      正格终止 V → I 明确落地；阻碍终止 V → vi 把落地推迟；判断顺序是先稳不稳，再是哪一组
    </text>
  </g>
</svg>
```

## 听一听：最清楚的一次落地

正格终止 V → I 是功能感最明确的例子。逐个和弦听，再整体听一遍，
注意第二个和弦出现时"问题被解决"的感觉——那就是功能，而不是和弦性质本身。

```audiolab
{"type":"progression","key":"C4","degrees":["V","I"],"label":"正格终止 V → I：明确落地","label_en":"Authentic cadence V to I: a clear landing","hint":"逐个和弦依次听，最后整体再听一遍","hint_en":"Hear each chord in turn, then the whole thing"}
```

## 常见误解

- 「听功能就是报和弦是大还是小」 → 性质只是线索；同一个大三和弦在 I 与 V 上功能完全不同。
- 「转位改变了功能」 → 转位改变低音与重量，不改变功能组，见 [[concept:chord-inversion|和弦转位]]。
- 「不稳定就是写错了」 → 属功能本来就不稳定，它的任务正是要求解决。
- 「功能只存在于古典大小和声」 → 只要存在中心音与倾向，功能关系就成立，只是组织方式不同。
:::

::: en
Naming a major triad after one hearing completes only half the task. The other half is its role in the key and
where it is going. That other half is what functional hearing trains.

## Core insight: the same chord has different jobs in different positions

Functional harmony groups the chords of a key into three families: tonic, dominant and subdominant.
The same chord quality carries different tendencies in different groups.

| Function group | Common degrees | Listening task |
|---|---|---|
| tonic | I, vi | stable, can stop |
| subdominant | IV, ii | leaves the tonic, preparing the dominant |
| dominant | V, vii | tense, demanding a return to the tonic |

When judging function, quality (major or minor) offers a clue but cannot settle the matter on its own.
A major triad on I is home; on V it is a road that must travel — the same point made under
[[concept:harmonic-function|harmonic function]].

## Why cadences are the best laboratory

A cadence compresses functional relations into the shortest possible span, making it the most efficient
material for this drill. Start with three landings:

| Cadence | Progression | Result |
|---|---|---|
| authentic | V → I | a definite landing |
| plagal | IV → I | a soft landing |
| deceptive | V → vi | landing deferred |

Hear first only whether it is stable or unstable, then which function group it belongs to.
This order matters: stability is the more reliable first clue, because the tendencies of the leading tone
and seventh chord create tension directly.

## Next step: from two chords to a full phrase

Start with two chords: V → I against I → V, comparing their sense of direction. Then add IV and hear the
longest functional route, subdominant → dominant → tonic. Then mark every cadence in a real piece and predict
which group comes next.

| Stage | Task | Criterion |
|---|---|---|
| one | hear V → I against I → V | say which one feels unfinished |
| two | hear IV → V → I | name the three groups in order |
| three | predict landings in a phrase | name the coming degree before it arrives |

## Diagram: the cycle of three functions

```svg
<svg viewBox="0 0 640 196" xmlns="http://www.w3.org/2000/svg">
  <g font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">
    <text x="24" y="22">Three functions are three roles, not three chords — one quality can play different roles</text>
  </g>

  <g transform="translate(52,54)">
    <rect x="0" y="0" width="150" height="40" rx="3" fill="#5B7FA8"/>
    <text x="75" y="25" font-family="system-ui,sans-serif" font-size="11" fill="#F2EEE6" text-anchor="middle">Tonic T · I / vi</text>
    <text x="164" y="25" font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">→</text>

    <rect x="190" y="0" width="150" height="40" rx="3" fill="#E8C547"/>
    <text x="265" y="25" font-family="system-ui,sans-serif" font-size="11" fill="#1A0E06" text-anchor="middle">Subdominant S · IV / ii</text>
    <text x="354" y="25" font-family="system-ui,sans-serif" font-size="12" fill="#A9A49B">→</text>

    <rect x="380" y="0" width="150" height="40" rx="3" fill="#E07A3F"/>
    <text x="455" y="25" font-family="system-ui,sans-serif" font-size="11" fill="#1A0E06" text-anchor="middle">Dominant D · V / vii</text>

    <text x="0" y="76" font-family="system-ui,sans-serif" font-size="11" fill="#5B7FA8">can stop, stable</text>
    <text x="190" y="76" font-family="system-ui,sans-serif" font-size="11" fill="#E8C547">leaves the tonic, prepares the dominant</text>
    <text x="380" y="76" font-family="system-ui,sans-serif" font-size="11" fill="#E07A3F">tense, demands the tonic</text>

    <text x="0" y="114" font-family="system-ui,sans-serif" font-size="11" fill="#6E6A64">
      Authentic V to I lands clearly; deceptive V to vi defers it; hear stability first, then the function group
    </text>
  </g>
</svg>
```

## Listen: the clearest landing there is

The authentic cadence V → I has the strongest functional sense. Hear each chord in turn, then the whole thing,
and notice the feeling that a question is answered when the second chord arrives. That is function, not chord
quality by itself.

```audiolab
{"type":"progression","key":"C4","degrees":["V","I"],"label":"Authentic cadence V to I: a clear landing","label_en":"Authentic cadence V to I: a clear landing","hint":"Hear each chord in turn, then the whole thing","hint_en":"Hear each chord in turn, then the whole thing"}
```

## Common misconceptions

- "Hearing function means naming major or minor." Quality is only a clue; the same major triad functions wholly differently on I and V.
- "Inversion changes function." Inversion changes the bass and the weight, not the function group, see [[concept:chord-inversion|chord inversion]].
- "Instability means a mistake was made." Dominant function is unstable by design; its job is to demand resolution.
- "Function exists only in classical tonal harmony." Wherever a centre and tendencies exist, functional relations apply, organised differently.
:::
