---
id: "hubs/hub-podcast-audio"
site: "home"
cat: "HUB"
title: "播客与有声内容的声音"
title_en: "Podcast and Spoken-Word Sound: Clean Voice, Safe Beds"
summary: "把双人对白修到可发布状态，并做一条不抢话的片头垫乐与统一响度。"
summary_en: "Edit two-voice dialogue to release quality, add an intro bed that never fights speech, and hit one consistent loudness."
level: "page"
tags:
  - "任务枢纽"
  - "播客与有声内容的声音"
  - "路径"
tags_en:
  - "hub"
  - "Podcast and Spoken-Word Sound: Clean Voice, Safe Beds"
  - "path"
alias:
  - "播客与有声内容的声音"
  - "Podcast and Spoken-Word Sound: Clean Voice, Safe Beds"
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
播客听起来累，多数时候不是麦克风差，而是两个人音量差太多、齿音刺耳、片头音乐盖住第一句话。把一个 3 分钟双人对白样片修顺，比买一支更贵的麦更先解决问题。

```image
{"src": "assets/images/plan-hub-podcast-audio-zh.svg", "alt": "「播客与有声内容的声音」的三个阶段", "caption": "任务路线图：播客与有声内容的声音从准备到交付的三个阶段。", "credit": "midicn 原创示意图 · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## 先定交付物

- 一段 3 分钟双人对白样片：底噪稳定、两人响度接近、没有口水声与长停顿；
- 一条 15 秒片头垫乐，人声进入时自动让位；
- 带章节标记的成片与一条 48 kHz / 24-bit 母版；
- 记录：麦克风型号、距离、采样率、降噪与压缩参数。

## 路线

### 1. 先把录音本身做对

读 [麦克风类型](https://prod.midicn.com/microphone-types/)，分清动圈与电容的收音距离；双人远程录制参考 [双人播客对白剪辑](https://prod.midicn.com/podcast-dialogue-editing/)。房间太硬时先读 [有声书的房间声处理](https://prod.midicn.com/audiobook-room-tone/)：用毯子、衣柜和离墙距离解决早期反射，比事后降噪干净。录音前各录 30 秒环境底噪，后期降噪和补环境声都用得上。

### 2. 剪对白，而不是剪热闹

用 [Audition（播客与对白后期）](https://prod.midicn.com/adobe-audition/) 的工作流，把口癖、长停顿和重叠抢话修掉；两人的平均响度差控制在 1–2 LU 内。每段对白加一点房间底噪底，避免降噪后的“真空感”。

### 3. 做片头与过场垫乐

按 [播客片头](https://prod.midicn.com/job-podcast-jingle/) 做 10–15 秒片头：一个清楚的声音标识、两句以内的节目名、留出最后 1 秒给主持人。垫乐可以自己在 DAW 里用合成器或采样做，也可以在 [Studio 工作台](https://studio.midicn.com/) 用自填的模型或 API 生成纯器乐；生成后按 [有声书的房间声处理](https://prod.midicn.com/audiobook-room-tone/) 的频段意识，把 1–4 kHz 压下去给语音让位。场景示例见 [播客片头场景](../../scene-podcast-intro/)。

### 4. 响度、章节与发布

按 [响度标准与真峰值](https://prod.midicn.com/loudness-standards/) 设定目标（双人播客常用 −16 LUFS 立体声、真峰值不超过 −1 dBTP；以平台要求为准），用 [交付清单](https://prod.midicn.com/delivery-checklist/) 检查文件命名与元数据。需要用模型做片头或章节音乐时，先读 [第 9 课：混音、母带、响度与交付](https://ai.midicn.com/en/lab-l09-mix-master-delivery/) 和 [AI 音乐商用许可总览](https://ai.midicn.com/pillars/ai-music-commercial-license/)。

## 可以直接用的验收清单

- 手机外放能听清两个人，在 1.2 倍速下仍然不刺耳。
- 片头音乐在主持人开口前 300 毫秒已经让位，不靠听众硬忍。
- 整集响度波动小，片头与正片切换不突然变响。
- 底噪在停顿处不“抽吸”，没有降噪造成的金属音。
- 每个音乐素材都有来源、模型名或许可记录。

## 继续走

想做有声书，读 [有声书制作](https://prod.midicn.com/job-audiobook/) 与 [有声书的房间声处理](https://prod.midicn.com/audiobook-room-tone/)；需要完整混音体系，走 [家庭录音与设备入门](../hub-home-studio/)；要核对片头音乐的授权，读 [商用授权与署名自查](../hub-rights-clearance/)。
:::

::: en
Podcasts tire listeners for reasons that are rarely the microphone: one voice much louder than the other, harsh sibilance, or an intro bed that covers the first sentence. Cleaning a three-minute two-voice sample solves more than buying a better mic.

```image
{"src": "assets/images/plan-hub-podcast-audio-en.svg", "alt": "Three stages of spoken-word sound", "caption": "Task map: dialogue edit, intro bed, loudness and delivery.", "credit": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## Deliverables

- A three-minute two-voice sample with steady noise floor, matched levels and no long dead air;
- a fifteen-second intro bed that ducks when speech enters;
- a chaptered master at 48 kHz / 24-bit;
- a log of microphone model, distance, sample rate, denoise and compression settings.

## Route

### 1. Get the recording right first

Read [microphone types](https://prod.midicn.com/en/microphone-types/) for the distance differences between dynamic and condenser mics; for remote co-hosts see [two-person podcast dialogue editing](https://prod.midicn.com/en/podcast-dialogue-editing/). In a hard room, read [room tone for audiobooks](https://prod.midicn.com/en/audiobook-room-tone/) first: blankets, a wardrobe and distance from bare walls beat heavy denoise later. Record thirty seconds of room tone before each session.

### 2. Edit dialogue, not excitement

Use the [Audition workflow for podcasts and dialogue](https://prod.midicn.com/en/adobe-audition/) to remove filler, long pauses and overlaps; keep the two speakers within 1–2 LU. Keep a little clean room tone under processed speech so it does not sound like a vacuum.

### 3. Build an intro and transitions

Follow [podcast jingles](https://prod.midicn.com/en/job-podcast-jingle/) for a ten-to-fifteen-second opener: one clear sonic logo, the show name in two lines, and one second left for the host. Make the bed in your DAW, or generate an instrumental in the [Studio workbench](https://studio.midicn.com/) with your own model or API key. Leave 1–4 kHz room for speech; see the [podcast intro scene](../../scene-podcast-intro/).

### 4. Loudness, chapters and release

Set targets with [loudness standards and true peak](https://prod.midicn.com/en/loudness-standards/) (two-voice podcasts commonly target −16 LUFS stereo and true peak no higher than −1 dBTP; follow your platform), and check naming and metadata in the [delivery checklist](https://prod.midicn.com/en/delivery-checklist/). For model-made beds read [Lesson 9: mixing, mastering, loudness and delivery](https://ai.midicn.com/en/lab-l09-mix-master-delivery/) and the [AI music commercial licensing overview](https://ai.midicn.com/en/pillars/ai-music-commercial-license/).

## Acceptance checklist

- Both voices stay clear on a phone speaker and do not turn harsh at 1.2× speed.
- The intro bed ducks 300 ms before the host speaks.
- Loudness stays even; the transition from intro to body does not jump.
- The noise floor does not pump in pauses and shows no metallic denoise artefacts.
- Every music asset has a source, model name or licence record.

## Go further

For audiobooks, read [audiobook production](https://prod.midicn.com/en/job-audiobook/) and [room tone for audiobooks](https://prod.midicn.com/en/audiobook-room-tone/); for the full mixing picture, take [home recording and gear basics](../hub-home-studio/); to check intro music rights, read [commercial rights and credit self-check](../hub-rights-clearance/).
:::
