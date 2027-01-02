---
id: "hubs/hub-short-video-music"
site: "home"
cat: "HUB"
title: "给短视频配一段音乐"
title_en: "Score a Short Video: 15–60 Second Cue"
summary: "按画面事件拆时间点，做出一条能直接剪进 15–60 秒竖屏视频的配乐。"
summary_en: "Turn picture events into timings and deliver a 15–60 second vertical-video cue with a clean rights record."
level: "page"
tags:
  - "任务枢纽"
  - "给短视频配一段音乐"
  - "路径"
tags_en:
  - "hub"
  - "Score a Short Video: 15–60 Second Cue"
  - "path"
alias:
  - "给短视频配一段音乐"
  - "Score a Short Video: 15–60 Second Cue"
order: 880
sources:
  - "midicn 站内任务路径与分站条目（2027-01-02 编排）"
  - "各链接页面的公开内容与许可说明（2027-01-02 核对）"
updated: 2027-01-02
reviewed_on: 2027-01-02
next_review: 2027-07-01
freshness: current
source_level: B
content_type: "path"
---

::: zh
给短视频配乐不是找一首“听着合适”的歌铺满全片，而是先决定画面里哪一秒发生了什么事，再让音乐在那些秒数上给出反应。15 秒和 60 秒是两种写法：前者只有一个钩子和一个落点，后者可以有一次真正的转折。

```image
{"src": "assets/images/plan-hub-short-video-music-zh.svg", "alt": "「给短视频配一段音乐」的三个阶段", "caption": "任务路线图：给短视频配一段音乐从准备到交付的三个阶段。", "credit": "midicn 原创示意图 · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## 先定交付物

- 15 / 30 / 60 秒三个版本，或按发布平台只做其中一版；
- 一条 48 kHz 立体声 WAV 和一条带 2 秒余量的剪辑版；
- 一张时间点表：画面事件、音乐动作、对应秒数；
- 一段授权与署名说明，写清模型、素材来源与核对日期。

## 路线

### 1. 把画面写成音乐任务

先读 [把画面事件写成音乐任务](https://ai.midicn.com/cue-sheet-template/)，按“0–3 秒钩子、3–15 秒展开、15–27 秒转折、27–30 秒收束”拆一版 30 秒结构。竖屏口播要留出人声频段，别把 1–4 kHz 铺满；参考 [短视频音乐](https://ai.midicn.com/music-for-short-form/) 与 [影视与短视频配乐](https://ai.midicn.com/learn/film-video/)。

### 2. 决定用成品歌、器乐还是音效

口播和教程适合低频干净、没有抢话人声的器乐；旅行和产品展示可以用完整歌曲段落。需要拆解电影式写法时读 [影视配乐](https://ai.midicn.com/ai-for-film-scoring/) 和 [电影音乐简史](https://hist.midicn.com/film-music-history/)。在 [Studio 工作台](https://studio.midicn.com/) 里建一个主题，把时长、BPM、情绪曲线和禁用元素一起写进简报；也可在 home 站的 [短视频场景页](../../scene-short-video/) 看交付样例。

### 3. 生成与剪辑

用 [从主题卡到成片：七步管线](https://ai.midicn.com/pillars/ai-song-to-mv-pipeline/) 组织候选；如果音乐要跟字幕卡点，读 [第十集：MV 字幕为什么对不上歌词](https://ai.midicn.com/audio-guides/ep-10-mv-captions/)。剪辑时先锁画面再微调音乐尾巴，不要把整首歌硬裁到 15 秒。

### 4. 响度、峰值与发布

导出前对照 [各平台响度目标](https://prod.midicn.com/platform-loudness-targets/) 和 [响度标准与真峰值](https://prod.midicn.com/loudness-standards/)；交付规范参考 [交付清单](https://prod.midicn.com/delivery-checklist/) 和 [母带交付格式](https://prod.midicn.com/master-delivery-formats/)。若用第三方 API 或本地模型生成，按 [AI 音乐商用许可总览](https://ai.midicn.com/pillars/ai-music-commercial-license/) 把模型名、版本和许可链接记进发布说明。

## 可以直接用的验收清单

- 第一秒有声音或明确的留白设计，不是半秒空白后才开始。
- 全片只有 1–2 个真正的重音；每 2 秒响一次的那种多半是素材堆砌。
- 在手机外放听，人声对白清楚；如果口播被盖住，回到第 1 步删掉中频铺底。
- 成片导出后把音乐单独听一遍，没有突然断尾、爆音或素材自带的水印。
- 授权说明写清“按当前许可条件使用”，不写“绝对可商用”。

## 继续走

需要做完整歌曲，走 [做一首中文歌](../hub-chinese-song/)；想做游戏的循环配乐，走 [独立游戏与互动音频](../hub-game-audio/)；想核对采样与授权，读 [商用授权与署名自查](../hub-rights-clearance/)。
:::

::: en
Scoring a short video is not about finding a song that feels right and stretching it across the timeline. First decide what happens on which second, then make the music respond at those seconds. A 15-second cue needs one hook and one landing; a 60-second cue can afford a real turn.

```image
{"src": "assets/images/plan-hub-short-video-music-en.svg", "alt": "Three stages of a short-video cue", "caption": "Task map: timing, cue writing and rights-logged delivery.", "credit": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## Deliverables

- Three versions (15 / 30 / 60 s) or the one your platform needs;
- a 48 kHz stereo WAV plus an edit version with two seconds of handle;
- a timing sheet: picture event, musical action, exact seconds;
- a rights and credit note listing model, source material and check date.

## Route

### 1. Turn picture events into a music brief

Read [turning picture events into a music brief](https://ai.midicn.com/en/cue-sheet-template/) and sketch a 30-second shape: hook at 0–3 s, development at 3–15 s, turn at 15–27 s, close at 27–30 s. For talking-head video, keep speech frequencies clear and avoid filling 1–4 kHz; see [music for short-form video](https://ai.midicn.com/en/music-for-short-form/) and [film and short-video scoring](https://ai.midicn.com/en/learn/film-video/).

### 2. Pick a song, an instrumental or a sound design bed

Tutorials and voice-over usually want a clean low end and no competing vocal; travel or product pieces can use a full song section. For a more cinematic build, read [AI for film scoring](https://ai.midicn.com/en/ai-for-film-scoring/) and [a short history of film music](https://hist.midicn.com/en/film-music-history/). In the [Studio workbench](https://studio.midicn.com/), create a theme and write duration, BPM, emotional curve and excluded elements into the brief; the home site's [short-video scene](../../scene-short-video/) shows a sample delivery.

### 3. Generate, then cut

Organise candidates with [the seven-step song-to-MV pipeline](https://ai.midicn.com/en/pillars/ai-song-to-mv-pipeline/); if music has to hit caption beats, read [Episode 10: why MV captions drift from lyrics](https://ai.midicn.com/en/audio-guides/ep-10-mv-captions/). Lock picture first and trim the music tail, rather than chopping a full song down to fifteen seconds.

### 4. Loudness, true peak and release

Before export, check [platform loudness targets](https://prod.midicn.com/en/platform-loudness-targets/) and [loudness standards and true peak](https://prod.midicn.com/en/loudness-standards/); see [delivery checklist](https://prod.midicn.com/en/delivery-checklist/) and [master delivery formats](https://prod.midicn.com/en/master-delivery-formats/). For output from a third-party API or local model, record model name, version and licence link in the release note according to the [AI music commercial licensing overview](https://ai.midicn.com/en/pillars/ai-music-commercial-license/).

## Acceptance checklist

- Sound, or deliberate silence, starts within the first second — no half-second dead air.
- One or two real accents in the whole cut; an accent every two seconds usually means piled-up loops.
- On a phone speaker, speech stays clear; if voice-over is buried, go back to step 1 and remove midrange bedding.
- Listen to the music stem alone: no abrupt cut tail, no clipping, no baked-in watermark.
- The rights note states use under current licence conditions, never "unconditionally commercial".

## Go further

For a full song, take [make a Chinese song](../hub-chinese-song/); for game loops, go to [indie games and interactive audio](../hub-game-audio/); to check samples and rights, read [commercial rights and credit self-check](../hub-rights-clearance/).
:::
