---
id: "hubs/hub-home-studio"
site: "home"
cat: "HUB"
title: "家庭录音与设备入门"
title_en: "Home Recording and Gear Basics: One Clean Take First"
summary: "不先买最贵的设备：先用手头东西录出一条干净的人声或吉他，再决定声卡。"
summary_en: "Do not buy the most expensive gear first. Get one clean vocal or guitar take with what you have, then decide which interface, microphone and room treatment"
level: "page"
tags:
  - "任务枢纽"
  - "家庭录音与设备入门"
  - "路径"
tags_en:
  - "hub"
  - "Home Recording and Gear Basics: One Clean Take First"
  - "path"
alias:
  - "家庭录音与设备入门"
  - "Home Recording and Gear Basics: One Clean Take First"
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
家庭录音最常见的浪费，是还没弄清房间和现状就买了一堆设备。先用手头设备录一条 60 秒干声，听出底噪、反射和频段问题，再按缺口补一件设备。大多数情况下，一件像样的声学处理比换一支更贵的麦克风更有效。

```image
{"src": "assets/images/plan-hub-home-studio-zh.svg", "alt": "「家庭录音与设备入门」的三个阶段", "caption": "任务路线图：家庭录音与设备入门从准备到交付的三个阶段。", "credit": "midicn 原创示意图 · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## 先定交付物

- 一条 60 秒干声（人声或原声乐器），48 kHz / 24-bit，关闭所有效果；
- 一张房间笔记：录音位置、麦克风距离、离墙距离、听到的问题；
- 一份采购清单：按“现在必须买 / 以后再说 / 不需要”三列，不超过三件必需品。

## 路线

### 1. 先量房间，不先刷卡

读 [按房间选声卡与监听](https://prod.midicn.com/hardware-by-room/) 与 [监听音箱摆放](https://prod.midicn.com/monitor-placement/)，用卷尺量清房间长宽高、沙发与墙的位置。再读 [监听室声学处理](https://prod.midicn.com/monitor-room-treatment/)：第一反射点在哪儿、低频驻波怎么用音箱位置和简单低频陷阱缓解。预算有限的顺序是先处理早期反射，再考虑更贵的监听。

### 2. 麦克风、声卡与延迟

从 [麦克风类型](https://prod.midicn.com/microphone-types/) 判断你是需要动圈（近讲、耐噪）还是电容（细节多、挑房间）；对照 [延迟预算](https://prod.midicn.com/latency-budget/) 确认声卡缓冲是否影响演奏。监听选择先读 [监听耳机与音箱](https://prod.midicn.com/headphones-vs-monitors/)：耳机能听细节但偏“贴耳”，音箱有房间但接近真实听感，两者最好各有一种做交叉检查。

### 3. 预算、录音与多轨

用 [录音预算估算](https://prod.midicn.com/studio-budget-estimate/) 把预算拆成麦克风、声卡、监听、声学处理与软件五块，先保证前三件兼容。录吉他与钢琴时参考 [多轨录音](https://prod.midicn.com/multitrack-recording/) 和 [鼓组拾音](https://prod.midicn.com/drum-miking/) 的基础原则：少用麦克风、先做好单点，比一次摆十支再处理相位容易。场景练习见 [乐队排练](../../scene-band-rehearsal/) 与 [家庭录音](../../scene-client-delivery/) 对应的 home 场景页。

### 4. 打通电脑与本地 AI 工作台

电脑配置要跑本地音乐模型时，先读 [本地模型硬件预算](https://ai.midicn.com/local-model-hardware-budget/) 和 [本地 AI 音乐工作站怎么搭](https://ai.midicn.com/pillars/local-ai-music-workstation/)，确认显存、内存与磁盘余量；如果显卡不够，读 [第 1 课：环境搭建](https://ai.midicn.com/lab-l01-first-local-model/) 与 [第 2 课：量化取舍](https://ai.midicn.com/lab-l02-models-weights-quantisation/)。之后可在 [Studio 工作台](https://studio.midicn.com/) 填入本地端点或自己的第三方 API 做伴奏与草稿，把省下的时间留给录音和混音。

## 可以直接用的验收清单

- 60 秒干声在手机和耳机上都没有明显房间回音，停顿处没有电流声。
- 录音峰值在 −18 到 −12 dBFS 之间，没有削波；噪声底足够低，不需要事后重降噪。
- 声卡缓冲在演奏时无明显延迟，录到的人声与伴奏没有错位。
- 采购清单只有三件以内“必须买”，每件都写清解决当前哪个具体问题。
- 所有 AI 生成的伴奏与参考音都有来源与授权记录。

## 继续走

录完想混成成品，走 [从 MIDI 到成品](../hub-midi-to-finish/)；想做播客，读 [播客与有声内容的声音](../hub-podcast-audio/)；要买软件或核对授权，先看 [商用授权与署名自查](../hub-rights-clearance/)。
:::

::: en
The most common home-studio waste is buying gear before understanding the room. Record a sixty-second dry take with what you already have, listen for noise floor, reflections and frequency problems, then fill the biggest gap. In most rooms, one decent piece of acoustic treatment helps more than a fancier microphone.

```image
{"src": "assets/images/plan-hub-home-studio-en.svg", "alt": "Three stages of a home recording setup", "caption": "Task map: room, signal chain, first dry take.", "credit": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## Deliverables

- A sixty-second dry take (voice or acoustic instrument), 48 kHz / 24-bit, all effects off;
- a room note: recording position, mic distance, distance from walls, problems heard;
- a shopping list with three columns — buy now, later, not needed — with no more than three must-buy items.

## Route

### 1. Measure the room before swiping a card

Read [choosing an audio interface and monitors by room](https://prod.midicn.com/en/hardware-by-room/) and [monitor placement](https://prod.midicn.com/en/monitor-placement/); measure room length, width, height and where the sofa and walls sit. Then read [treating a monitoring room](https://prod.midicn.com/en/monitor-room-treatment/): first reflection points, and bass room modes improved with speaker position and basic low-frequency traps. On a tight budget treat early reflections first, before upgrading monitors.

### 2. Microphones, interfaces and latency

Use [microphone types](https://prod.midicn.com/en/microphone-types/) to decide between dynamic (close, noise-tolerant) and condenser (detail, room-sensitive); check [latency budget](https://prod.midicn.com/en/latency-budget/) for buffer settings while performing. For monitoring read [headphones versus monitors](https://prod.midicn.com/en/headphones-vs-monitors/): headphones expose detail but sit close, speakers carry the room and sound more natural; use both for cross-checking.

### 3. Budget, tracking and multitrack

Split the budget into microphone, interface, monitoring, treatment and software with [studio budget estimation](https://prod.midicn.com/en/studio-budget-estimate/), and keep the first three compatible. For guitar or piano, read [multitrack recording](https://prod.midicn.com/en/multitrack-recording/) and [drum miking](https://prod.midicn.com/en/drum-miking/): fewer mics placed well beat ten mics with phase trouble. Practice with the home-site [band rehearsal](../../scene-band-rehearsal/) and [client delivery](../../scene-client-delivery/) scenes.

### 4. Connect the computer and local AI workbench

Before running local music models, check [hardware budget for local models](https://ai.midicn.com/en/local-model-hardware-budget/) and [building a local AI music workstation](https://ai.midicn.com/en/pillars/local-ai-music-workstation/), especially VRAM, RAM and disk headroom. If the GPU is not enough, read [Lesson 1: setting up](https://ai.midicn.com/en/lab-l01-first-local-model/) and [Lesson 2: quantisation trade-offs](https://ai.midicn.com/en/lab-l02-models-weights-quantisation/). Then point the [Studio workbench](https://studio.midicn.com/) at a local endpoint or your own third-party API for backing tracks and drafts, saving time for recording and mixing.

## Acceptance checklist

- The dry take has no obvious room flutter on phone or headphones and no hum in pauses.
- Peaks sit between −18 and −12 dBFS with no clipping, and the noise floor needs no rescue denoise later.
- Interface buffer gives no noticeable playing latency; recorded voice stays aligned with backing.
- The shopping list has no more than three must-buy items, each tied to a concrete problem it solves.
- Any AI-generated backing or reference has a source and licence record.

## Go further

To turn takes into finished music, take [from MIDI to finished track](../hub-midi-to-finish/); for spoken word read [podcast and spoken-word sound](../hub-podcast-audio/); to choose software or clear rights, read [commercial rights and credit self-check](../hub-rights-clearance/).
:::
