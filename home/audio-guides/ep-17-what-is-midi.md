---
id: "audio-guides/ep-17-what-is-midi"
site: "home"
cat: "HUB"
title: "第十七集：MIDI 是什么，为什么它不是音频文件"
title_en: "Episode 17: What MIDI Is — And Why It Is Not an Audio File"
summary: "音符、力度、控制器与音色：MIDI 是什么，有何用处。"
summary_en: "Notes, velocity, controllers, tracks and instruments: why MIDI is editable and swappable, and why it still matters in the AI music era."
level: "page"
tags:
  - "音频导读"
  - "音乐制作基础"
  - "乐理"
tags_en:
  - "audio guide"
  - "Music Production Basics"
  - "music"
alias:
  - "第十七集：MIDI 是什么，为什么它不是音频文件"
  - "音乐制作基础"
order: 717
sources:
  - "midicn 音频导读原创文字稿（2027-01-01），文字依 CC BY 4.0 许可。"
  - "背景音乐：《House·午夜舞池》 · Stable Audio 3 Medium Base（Stability AI Community），midicn Studio batch-01 开放曲目。"
  - "https://huggingface.co/stabilityai/stable-audio-3-medium-base"
updated: "2027-01-01"
reviewed_on: "2027-01-01"
next_review: "2027-07-01"
freshness: "current"
source_level: "B"
---

::: zh
音符、力度、控制器、音轨与音色：讲清 MIDI 为什么可编辑、可换音色，以及它在 AI 音乐时代还有什么用。

```audio
{"src":"assets/audio/guides/ep-17.mp3","title":"第 17 集｜MIDI 是什么，为什么它不是音频文件","title_en":"Episode 17｜What MIDI Is — And Why It Is Not an Audio File","credit":"midicn 音频导读 · 离线语音合成 Microsoft Huihui Desktop · 背景音乐《House·午夜舞池》Stable Audio 3 Medium Base（Stability AI Community）","credit_en":"midicn Audio Guide · offline TTS Microsoft Huihui Desktop · background music “House·午夜舞池” by Stable Audio 3 Medium Base (Stability AI Community)","caption":"时长 3:46 · 普通话导读 · 文字稿与要点见下","caption_en":"3:46 · Mandarin narration · transcript outline and notes below"}
```

## 本集要点

- MIDI 是演奏指令，不是音频：记录音高、力度、时值、控制器与通道。
- MIDI 可编辑、可换音色、体积小，适合教学、分析与改编。
- MIDI 与 AI：结构化数据适合研究，AI 生成 MIDI 可再进 DAW 换音色与配器。
- MIDI 不包含音色，播放效果取决于音源；使用曲库先看许可与来源。

## 本集文字稿

欢迎收听 midicn 音频导读，今天聊 MIDI。很多人第一次看到 MIDI 文件，会以为它是一个音频文件，点开却发现没有声音，或者要选一个音色才能播放。这集就把 MIDI 是什么、为什么重要讲清楚。

MIDI 不是声音本身，而是一份演奏指令。它记录的是：什么时候按下哪个键、按了哪个音高、力度有多大、什么时候松开、踏板踩了没有、哪条轨道分配给哪个音色。你可以把它想成一张给乐手的乐谱，或者给机器人的操作清单。真正发声的，是你电脑里的合成器、采样器或者硬件音源。

因为 MIDI 记录的是指令，所以它有三个很大的优点。第一，可编辑。弹错一个音，直接改音符，不用重新录。第二，可换音色。同一段钢琴旋律，可以换成弦乐、吉他、八音盒，或者交给人工智能模型重新编曲。第三，体积小。几分钟的音乐可能只有几十千字节，非常适合做教学、分析和传播。

MIDI 里几个常见概念要知道。音轨是一条独立的演奏任务，比如鼓一条、贝斯一条、钢琴一条。通道可以理解为音色的分配地址，传统标准有十六个通道。力度不是音量旋钮，而是你按下琴键的轻重，会让音色更亮、更响或者更柔。控制器可以控制音量、声像、延音踏板、弯音轮等等。速度和拍号也在 MIDI 文件里，告诉 DAW 或音序器时间怎么走。

那 MIDI 和 AI 音乐有什么关系？关系很大。第一，MIDI 是干净的结构化数据，非常适合做数据集，用来研究旋律、和声、节奏和风格。midicn MIDI 曲库就提供可检索的作品和版本信息。第二，你可以让 AI 生成 MIDI，再导入编曲软件，自己换音色、改和声、做配器，这比直接生成一段无法分轨的音频更可控。第三，AI 生成的音频也可以用算法转成 MIDI，方便分析或者改编，不过转写会有误差，需要人工修正。

当然，MIDI 也有边界。它本身不包含音色，所以同一个 MIDI 在不同音源上听起来差别可能很大；它也不记录真实演奏里的所有细节，比如气息、弓法、指法，除非通过额外控制器模拟。

如果你想用 midicn 的 MIDI 曲库，记住先看数据许可和逐曲来源。古典作品本身可能已经进入公共领域，但某个 MIDI 编配版本、音序和数据集整理仍然有自己的使用条款。

下一集我们聊 SoundFont 和采样，看看 MIDI 是怎么变成声音的。感谢收听，我们下集见。

## 延伸阅读

- [midicn MIDI 曲库](https://lib.midicn.com/)
- [免费音乐资源清单](../../hubs/hub-free-music-resources/)
- [音频导读第一季合集](../) · [AI 音乐学习路线](../../hubs/hub-ai-music-roadmap/) · [免费音乐资源清单](../../hubs/hub-free-music-resources/)

## 制作与许可

本集由 midicn 编辑撰写文字稿，使用 Windows 本地离线语音合成（Microsoft Huihui Desktop，普通话）生成旁白，再与开放背景音乐低音量混合。**音频为合成语音，不是真人录音，也不是对任何真实歌手声音的模仿。** 背景音乐《House·午夜舞池》为 midicn Studio batch-01 开放曲目，模型为 Stable Audio 3 Medium Base（Stability AI Community License Agreement），仅作低音量垫乐；逐曲台账、许可快照与署名要求见 [AI 音乐工坊](https://studio.midicn.com/) 与 [AI 音乐商用许可总览](https://ai.midicn.com/pillars/ai-music-commercial-license/)。本页文字为 midicn 原创，除另有标注外依 CC BY 4.0 许可。

## 常见问题

### 这一集有英文音频吗？

本集音频为普通话，英文页面提供英文要点摘要与延伸阅读；如需英文语音版本，可在后续季度扩展。

### 背景音乐可以单独下载吗？

背景音乐来自 midicn Studio batch-01 开放曲目《House·午夜舞池》（Stable Audio 3 Medium Base，Stability AI Community），可在 [AI 音乐工坊](https://studio.midicn.com/) 的开放下载包中按该曲目的许可卡单独获取；用于其他作品时请遵守对应模型许可。

::: en
This episode is narrated in Mandarin. English readers can use the takeaways, episode outline and further reading below; the Chinese page contains the full transcript.

```audio
{"src":"assets/audio/guides/ep-17.mp3","title":"第 17 集｜MIDI 是什么，为什么它不是音频文件","title_en":"Episode 17｜What MIDI Is — And Why It Is Not an Audio File","credit":"midicn 音频导读 · 离线语音合成 Microsoft Huihui Desktop · 背景音乐《House·午夜舞池》Stable Audio 3 Medium Base（Stability AI Community）","credit_en":"midicn Audio Guide · offline TTS Microsoft Huihui Desktop · background music “House·午夜舞池” by Stable Audio 3 Medium Base (Stability AI Community)","caption":"时长 3:46 · 普通话导读 · 文字稿与要点见下","caption_en":"3:46 · Mandarin narration · transcript outline and notes below"}
```

## Key takeaways

- MIDI is performance instructions, not audio: notes, velocity, timing, controllers and channels.
- MIDI is editable, swappable and small — useful for teaching and arrangement.
- For AI, MIDI offers structured data and editable intermediate output.
- MIDI carries no sound; playback depends on the instrument source.

## Episode summary

Notes, velocity, controllers, tracks and instruments: why MIDI is editable and swappable, and why it still matters in the AI music era. The episode expands this theme in plain spoken Mandarin with examples and a short checklist, then points readers to the relevant pillar pages. It is designed as a 3–5 minute companion to the written guides in the AI Music and Music Education sites.

## Further reading

- [midicn MIDI 曲库](https://lib.midicn.com/)
- [免费音乐资源清单](../../hubs/hub-free-music-resources/)
- [Season one index](../) · [AI music roadmap](../../hubs/hub-ai-music-roadmap/) · [Free music resources](../../hubs/hub-free-music-resources/)

## Production and licensing

The script was written by the midicn editorial team and voiced with local offline Windows speech synthesis (Microsoft Huihui Desktop, Mandarin), mixed under a low-volume open Studio batch-01 background track “House·午夜舞池” by Stable Audio 3 Medium Base (Stability AI Community License Agreement). It is synthetic speech, not a human recording or an imitation of any real singer. Original text on this page is CC BY 4.0 unless noted; the background track follows its own model licence.

## FAQ

### Is there an English audio version?

This episode is narrated in Mandarin. The English page provides English takeaways and further reading; an English voice edition may be added in a later season.

### Can I download the background music separately?

The background track “House·午夜舞池” (Stable Audio 3 Medium Base, Stability AI Community) comes from the open Studio batch-01 bundle at [midicn Studio](https://studio.midicn.com/). Reuse is subject to that model's licence card.
