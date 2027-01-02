---
id: "midi-expressiveness"
site: "theo"
cat: "T10"
title: "MIDI 的表情控制"
title_en: "MIDI Expressive Control"
summary: "MIDI 不只有音高与力度，还包含弯音、调制、触后、控制器与时间偏移。"
summary_en: "MIDI is more than pitch and velocity; pitch bend, modulation, aftertouch, controllers and timing offsets decide whether a performance sounds alive."
level: "brief"
tags:
  - "MIDI 的表情控制"
  - "midi"
  - "theo"
tags_en:
  - "MIDI Expressive Control"
  - "midi"
  - "theo"
alias:
  - "MIDI 的表情控制"
  - "MIDI Expressive Control"
order: 826
links:
  - "[[glossary:cadence]]"
  - "[[glossary:modulation]]"
  - "[[glossary:counterpoint]]"
sources:
  - "Harvard Dictionary of Music, 4th ed.（相关条目，2027-01-02 核对）"
  - "The New Grove Dictionary of Music and Musicians, 2nd ed.（相关条目，2027-01-02 核对）"
updated: 2027-01-02
reviewed_on: 2027-01-02
next_review: 2027-07-01
freshness: current
source_level: B
content_type: "entry"
---

::: zh
MIDI 不只有音高与力度，还包含弯音、调制、触后、控制器与时间偏移，这些数据决定演奏是否像“活人”。

```image
{"src": "assets/images/new-midi-expressiveness-zh.svg", "alt": "「MIDI 的表情控制」三个关键点的结构示意：CC11 表情与 CC1 调制轮常分别控制整体起伏与音色等。", "alt_en": "Structure diagram for MIDI Expressive Control: three checkable points on this page.", "caption": "本页结构图：把「MIDI 的表情控制」拆成三个可核对要点。", "caption_en": "Page diagram: MIDI Expressive Control in three checkable points.", "credit": "midicn 原创示意图 · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## 核心机制

CC11 表情与 CC1 调制轮常分别控制整体起伏与音色亮度；弯音范围需在音源与输入设备上对齐，否则会大幅跑调；微小的时值与力度随机化能减少“钢琴卷帘窗”的机械感。

## 一个可做的练习

录一段 8 小节旋律，复制一轨后只加力度与时间微偏，A/B 比较“人味”。练习「MIDI 的表情控制」时先慢速确认每一步，再回到真实乐曲中验证。

## 别混淆的边界

把「MIDI 的表情控制」用在具体段落之前，先确认调性、拍号与织体，否则容易把不同层面的现象混在一起。

相关条目：[演奏法记号](../articulation/) 与 [音色](../timbre/)。全站主题入口见 [主题枢纽](https://midicn.com/hubs/)。
:::

::: en
MIDI is more than pitch and velocity; pitch bend, modulation, aftertouch, controllers and timing offsets decide whether a performance sounds alive.

```image
{"src": "assets/images/new-midi-expressiveness-en.svg", "alt": "Structure diagram for MIDI Expressive Control: three checkable points on this page.", "alt_en": "Structure diagram for MIDI Expressive Control: three checkable points on this page.", "caption": "Page diagram: MIDI Expressive Control in three checkable points.", "caption_en": "Page diagram: MIDI Expressive Control in three checkable points.", "credit": "midicn original diagram · CC BY 4.0", "credit_en": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## How It Works

CC11 expression and CC1 modulation usually control overall swell and timbre brightness. Pitch-bend range must match between controller and instrument or notes will bend wildly. Small timing and velocity variation reduces the mechanical piano-roll feel.

## Try It

Record eight bars, duplicate the MIDI and add only velocity and timing variation; A/B the human feel. Work slowly through MIDI Expressive Control before testing it on a real piece.

## Where the Boundary Lies

Before applying MIDI Expressive Control, confirm key, metre and texture so that separate layers are not confused.

Related entries: [Articulation Marks](../articulation/) and [Timbre](../timbre/). Browse all topics at the [topic hub directory](https://midicn.com/hubs/).
:::
