---
id: "hubs/hub-chinese-song"
site: "home"
cat: "HUB"
title: "做一首中文歌：从词到成品"
title_en: "Make a Chinese Song: From Lyrics to Finished Track"
summary: "从一页简报、可唱的中文歌词到混音交付，按固定节点做出一首 90–150 秒的成。"
summary_en: "From a one-page brief and singable Chinese lyrics to a mixed deliverable: a 90–150 second finished song in fixed stages."
level: "page"
tags:
  - "任务枢纽"
  - "做一首中文歌：从词到成品"
  - "路径"
tags_en:
  - "hub"
  - "Make a Chinese Song: From Lyrics to Finished Track"
  - "path"
alias:
  - "做一首中文歌：从词到成品"
  - "Make a Chinese Song: From Lyrics to Finished Track"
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
写一首中文歌，难点很少在“让模型出声”，而在让每个字落在合适的拍上、让每一段有清楚的去向。这条路线从一页简报开始，最后交出一份能直接发出去的 90–150 秒成品。

```image
{"src": "assets/images/plan-hub-chinese-song-zh.svg", "alt": "「做一首中文歌：从词到成品」的三个阶段", "caption": "任务路线图：做一首中文歌：从词到成品从准备到交付的三个阶段。", "credit": "midicn 原创示意图 · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## 先定交付物

- 一份 90–150 秒的立体声 WAV（48 kHz / 24-bit），另存一份发行用响度版本；
- 中英对照歌词、逐句时间码和一句主歌钩子；
- 版本表：模型全名与版本、seed、提示词版本、候选编号、筛选理由。

## 路线

### 1. 把题材写成唱得出口的词

先读 [AI 歌词与提示词手册](https://ai.midicn.com/pillars/ai-lyrics-prompting-playbook/)，确定叙述人称、场景和副歌钩子；再用 [第三集：让 AI 把每一句都唱清楚](https://ai.midicn.com/audio-guides/ep-03-lyrics/) 检查每句字数和韵脚。中文多一道工序：出声朗读三遍，把每句重音与换气点标出来，必要时对照 [人声、歌词、发音与可编辑导出](https://ai.midicn.com/lab-l06-vocals-lyrics-editability/)。

### 2. 先锁段落，再跑候选

按 [从想法到母带的工作流](https://ai.midicn.com/workflow-from-idea-to-master/) 画出主歌、预副歌、副歌和桥段，把“哪一段变、变什么”写进 [提示词解剖](https://ai.midicn.com/prompt-anatomy/)。一次只改一个变量，保留 6–8 个候选，再按人声可懂度与段落清晰度留下 2 个，别用十几次随机抽卡代替判断。

### 3. 选模型与接入方式

先看 [本地 AI 音乐模型横评（2026-12）](https://ai.midicn.com/local-music-model-bench-2026-12/) 和 [本地工作站搭建](https://ai.midicn.com/pillars/local-ai-music-workstation/) 判断你的显卡与显存是否够用；想先用现成服务，就在 [Studio 在线工作台](https://studio.midicn.com/) 里填入自己的第三方 API，或者接到自己机器上的本地端点。工作台只负责编排和留痕，模型与密钥都留在你这边。

### 4. 人声、混音与交付

人声糊在伴奏里时，按 [AI 音乐混音与质量验收](https://ai.midicn.com/pillars/ai-music-mixing-qa/) 先查 200–800 Hz 的堆积和副歌响度，再按 [第 9 课：混音、母带、响度与交付](https://ai.midicn.com/lab-l09-mix-master-delivery/) 导出。发布前逐项核对 [AI 音乐商用许可总览](https://ai.midicn.com/pillars/ai-music-commercial-license/) 里的模型条件，不把“模型开源”当成“输出无条件可商用”。

## 可以直接用的验收清单

- 不看歌词听一遍，能听清副歌至少 70% 的字；听不清就回第 1 步改字数与韵脚。
- 手机上听不刺耳、耳机里不浑浊；副歌比主歌明显更响，但不靠削波取胜。
- 开头 1 秒内进入人声或主题，结尾有收束，不靠淡出掩盖结构问题。
- 抖出成品时同时交出歌词时间码和版本表，别人能复现同一版。

## 继续走

需要配画面，接 [从主题卡到成片：本地 AI 歌曲与 MV 的七步管线](https://ai.midicn.com/pillars/ai-song-to-mv-pipeline/)；想先练耳朵，回到 [30 天听辨路线](../hub-listen-30days/)；设备还没准备好，看 [家庭录音与设备入门](../hub-home-studio/)。
:::

::: en
The hard part of a Chinese song is rarely making a model sing. It is landing every syllable on a sensible beat and giving each section a clear destination. This route starts from a one-page brief and ends with a finished 90–150 second track you can actually release.

```image
{"src": "assets/images/plan-hub-chinese-song-en.svg", "alt": "Three stages of making a Chinese song", "caption": "Task map: from singable lyric to mixed delivery in three stages.", "credit": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## Deliverables

- A 90–150 second stereo WAV (48 kHz / 24-bit), plus a streaming-loudness version;
- bilingual lyrics, line-by-line timecodes and one memorable chorus hook;
- a version sheet: full model name and version, seed, prompt version, candidate ID and why it survived.

## Route

### 1. Write lyrics that can be sung

Start with the [AI lyrics and prompting playbook](https://ai.midicn.com/en/pillars/ai-lyrics-prompting-playbook/), then use [Episode 3: making every line intelligible](https://ai.midicn.com/en/audio-guides/ep-03-lyrics/) to check syllable counts and rhyme. For Mandarin, read the lyric aloud three times and mark stress and breathing points; see [vocals, lyrics, pronunciation and editable export](https://ai.midicn.com/en/lab-l06-vocals-lyrics-editability/).

### 2. Lock structure before generating

Map verse, pre-chorus, chorus and bridge with the [idea-to-master workflow](https://ai.midicn.com/en/workflow-from-idea-to-master/), and write down what changes in each section in [prompt anatomy](https://ai.midicn.com/en/prompt-anatomy/). Change one variable at a time, keep six to eight candidates, and retain two on vocal intelligibility and sectional clarity instead of treating reruns as a slot machine.

### 3. Choose a model and an access path

Check the [December 2026 local AI music model comparison](https://ai.midicn.com/en/local-music-model-bench-2026-12/) and [building a local workstation](https://ai.midicn.com/en/pillars/local-ai-music-workstation/) against your GPU memory. To start now, open the [Studio workbench](https://studio.midicn.com/) and supply your own third-party API key, or point it at a local endpoint on your machine. The workbench only orchestrates and keeps records; models and keys stay with you.

### 4. Vocals, mix and delivery

When the vocal sinks under the band, use [AI music mixing and QA](https://ai.midicn.com/en/pillars/ai-music-mixing-qa/) to check 200–800 Hz buildup and chorus loudness first, then export with [Lesson 9: mixing, mastering, loudness and delivery](https://ai.midicn.com/en/lab-l09-mix-master-delivery/). Before release, read the conditions in [AI music commercial licensing overview](https://ai.midicn.com/en/pillars/ai-music-commercial-license/); an open model does not mean unconditional commercial use of every output.

## Acceptance checklist

- Without reading the lyrics, at least 70 percent of the chorus is intelligible; if not, return to step 1.
- It neither bites on a phone speaker nor turns to mud on headphones; the chorus is clearly louder than the verse without clipping.
- Voice or theme arrives within the first second, and the ending closes instead of hiding behind a long fade.
- Deliver the lyric timecodes and version sheet with the audio so someone else can reproduce that take.

## Go further

To add visuals, continue with [the seven-step song-to-MV pipeline](https://ai.midicn.com/en/pillars/ai-song-to-mv-pipeline/); to train your ears first, take the [30-day listening route](../hub-listen-30days/); if the room is not ready, see [home recording and gear basics](../hub-home-studio/).
:::
