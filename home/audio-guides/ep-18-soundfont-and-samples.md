---
id: "audio-guides/ep-18-soundfont-and-samples"
site: "home"
cat: "HUB"
title: "第十八集：SoundFont 与采样，音色是从哪来的"
title_en: "Episode 18: SoundFonts and Samples — Where Instrument Tones Come From"
summary: "采样、音色库、SoundFont 与试听：MIDI 如何变成声音。"
summary_en: "Samples, instrument banks, SoundFonts and previews: how MIDI becomes sound and what to check when using free instruments."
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
  - "第十八集：SoundFont 与采样，音色是从哪来的"
  - "音乐制作基础"
order: 718
sources:
  - "midicn 音频导读原创文字稿（2027-01-01），文字依 CC BY 4.0 许可。"
  - "背景音乐：《像素冒险·启程》 · Stable Audio 3 Medium Base（Stability AI Community），midicn Studio batch-01 开放曲目。"
  - "https://huggingface.co/stabilityai/stable-audio-3-medium-base"
updated: "2027-01-01"
reviewed_on: "2027-01-01"
next_review: "2027-07-01"
freshness: "current"
source_level: "B"
---

::: zh
采样、音色库、SoundFont 与试听：讲清 MIDI 如何变成声音，以及使用免费音色时要注意的许可问题。

```audio
{"src":"assets/audio/guides/ep-18.mp3","title":"第 18 集｜SoundFont 与采样，音色是从哪来的","title_en":"Episode 18｜SoundFonts and Samples — Where Instrument Tones Come From","credit":"midicn 音频导读 · 离线语音合成 Microsoft Huihui Desktop · 背景音乐《像素冒险·启程》Stable Audio 3 Medium Base（Stability AI Community）","credit_en":"midicn Audio Guide · offline TTS Microsoft Huihui Desktop · background music “像素冒险·启程” by Stable Audio 3 Medium Base (Stability AI Community)","caption":"时长 4:01 · 普通话导读 · 文字稿与要点见下","caption_en":"4:01 · Mandarin narration · transcript outline and notes below"}
```

## 本集要点

- 采样是录音片段；虚拟乐器通过多音高、多力度采样回放 MIDI。
- SoundFont 是打包采样与参数的音色库格式，成本低、换音色快。
- 音色库有各自许可，第三方采样不等于公共领域。
- MIDI 精细控制旋律，AI 生成适合快速铺氛围，两者可以组合。

## 本集文字稿

欢迎收听 midicn 音频导读，今天聊 SoundFont 和采样。上一集我们说 MIDI 只是一份演奏指令，自己不发声。那声音从哪里来？答案就是音源：合成器或者采样。

先说什么叫采样。你录下一架钢琴的中央 C，保存成音频，这就是一个采样。真正好用的虚拟乐器不会只录一个音，而是录多个音高、多个力度，再把它们放进一个音色库里，让电脑根据 MIDI 指令挑选对应的录音回放。你按住不同的键，听到的其实是不同音高、不同力度的录音片段，加上移调、包络和效果处理。

SoundFont 是什么？你可以把它理解成一种经典的音色库格式，把多个采样和对应的音色参数打包成一个文件。它原本广泛用于声卡和游戏音乐，现在依然很适合预算有限的编曲练习、教学演示和复古风格配乐。一个 SoundFont 文件里可能有钢琴、弦乐、鼓组、吉他等很多音色，用支持它的播放器或者宿主就能调用。

为什么 MIDI 加 SoundFont 这么方便？因为体积小、成本低、换音色快。同一段旋律，你可以用钢琴音色听一遍，再换成弦乐、长笛或者合成器，马上感受配器的差别。midicn 的 SoundFont 站点整理了音色库，还提供了一百条试听片段，你可以先听再选，不用盲目下载整包。

不过采样和音色库也有几个要注意的地方。第一，动态和真实感有上限。采样是录下来的瞬间，连续变化要靠力度层、循环和调制来模拟，用不好会显得机械。第二，音色库本身有许可。有的允许免费商用，有的要求署名，有的禁止再分发或者用于某些商业产品。下载前一定要看许可和来源说明。第三，第三方采样可能来自真实乐器、真实演奏者，甚至商业唱片，不能因为文件放在免费网站就当作公共领域。

那 AI 音乐和采样是什么关系？很多 AI 音乐模型本身就用了大量采样和音频数据训练，但生成出来的声音和原始采样不是一回事；同时，很多制作人也会用 AI 分离人声、鼓或者生成采样，再放进传统编曲流程。midicn Studio 的管线里，器乐主题和 MIDI、SoundFont 工具可以互相补充：需要精细控制旋律时，用 MIDI 编辑；需要快速铺氛围时，用 AI 生成。

如果你想开始，建议先从一套通用音色库试起，挑一首你熟悉的简单旋律，用不同音色各渲染一遍，写下听感差别。然后去 midicn SoundFont 站听那一百条试听，找出你最喜欢的三个音色，再下载完整包。

下一集我们聊混响、延迟和声像，为什么有的音乐听起来很宽、很有空间。感谢收听，我们下集见。

## 延伸阅读

- [SoundFont 音色库](https://sf.midicn.com/)
- [免费音乐资源清单](../../hubs/hub-free-music-resources/)
- [音频导读第一季合集](../) · [AI 音乐学习路线](../../hubs/hub-ai-music-roadmap/) · [免费音乐资源清单](../../hubs/hub-free-music-resources/)

## 制作与许可

本集由 midicn 编辑撰写文字稿，使用 Windows 本地离线语音合成（Microsoft Huihui Desktop，普通话）生成旁白，再与开放背景音乐低音量混合。**音频为合成语音，不是真人录音，也不是对任何真实歌手声音的模仿。** 背景音乐《像素冒险·启程》为 midicn Studio batch-01 开放曲目，模型为 Stable Audio 3 Medium Base（Stability AI Community License Agreement），仅作低音量垫乐；逐曲台账、许可快照与署名要求见 [AI 音乐工坊](https://studio.midicn.com/) 与 [AI 音乐商用许可总览](https://ai.midicn.com/pillars/ai-music-commercial-license/)。本页文字为 midicn 原创，除另有标注外依 CC BY 4.0 许可。

## 常见问题

### 这一集有英文音频吗？

本集音频为普通话，英文页面提供英文要点摘要与延伸阅读；如需英文语音版本，可在后续季度扩展。

### 背景音乐可以单独下载吗？

背景音乐来自 midicn Studio batch-01 开放曲目《像素冒险·启程》（Stable Audio 3 Medium Base，Stability AI Community），可在 [AI 音乐工坊](https://studio.midicn.com/) 的开放下载包中按该曲目的许可卡单独获取；用于其他作品时请遵守对应模型许可。

::: en
This episode is narrated in Mandarin. English readers can use the takeaways, episode outline and further reading below; the Chinese page contains the full transcript.

```audio
{"src":"assets/audio/guides/ep-18.mp3","title":"第 18 集｜SoundFont 与采样，音色是从哪来的","title_en":"Episode 18｜SoundFonts and Samples — Where Instrument Tones Come From","credit":"midicn 音频导读 · 离线语音合成 Microsoft Huihui Desktop · 背景音乐《像素冒险·启程》Stable Audio 3 Medium Base（Stability AI Community）","credit_en":"midicn Audio Guide · offline TTS Microsoft Huihui Desktop · background music “像素冒险·启程” by Stable Audio 3 Medium Base (Stability AI Community)","caption":"时长 4:01 · 普通话导读 · 文字稿与要点见下","caption_en":"4:01 · Mandarin narration · transcript outline and notes below"}
```

## Key takeaways

- Samples are recorded fragments; virtual instruments map MIDI to multi-pitch, multi-velocity samples.
- SoundFont is a packed instrument-bank format, cheap and quick to swap.
- Instrument banks carry their own licences; free download is not public domain.
- MIDI gives fine control; AI generation gives fast atmosphere; combine them.

## Episode summary

Samples, instrument banks, SoundFonts and previews: how MIDI becomes sound and what to check when using free instruments. The episode expands this theme in plain spoken Mandarin with examples and a short checklist, then points readers to the relevant pillar pages. It is designed as a 3–5 minute companion to the written guides in the AI Music and Music Education sites.

## Further reading

- [SoundFont 音色库](https://sf.midicn.com/)
- [免费音乐资源清单](../../hubs/hub-free-music-resources/)
- [Season one index](../) · [AI music roadmap](../../hubs/hub-ai-music-roadmap/) · [Free music resources](../../hubs/hub-free-music-resources/)

## Production and licensing

The script was written by the midicn editorial team and voiced with local offline Windows speech synthesis (Microsoft Huihui Desktop, Mandarin), mixed under a low-volume open Studio batch-01 background track “像素冒险·启程” by Stable Audio 3 Medium Base (Stability AI Community License Agreement). It is synthetic speech, not a human recording or an imitation of any real singer. Original text on this page is CC BY 4.0 unless noted; the background track follows its own model licence.

## FAQ

### Is there an English audio version?

This episode is narrated in Mandarin. The English page provides English takeaways and further reading; an English voice edition may be added in a later season.

### Can I download the background music separately?

The background track “像素冒险·启程” (Stable Audio 3 Medium Base, Stability AI Community) comes from the open Studio batch-01 bundle at [midicn Studio](https://studio.midicn.com/). Reuse is subject to that model's licence card.
