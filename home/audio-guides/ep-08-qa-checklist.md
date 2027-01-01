---
id: "audio-guides/ep-08-qa-checklist"
site: "home"
cat: "HUB"
title: "第八集：质量验收，一首 AI 歌到底要查什么"
title_en: "Episode 8: Quality Assurance — What to Check on an AI-Generated Song"
summary: "削波、截断、静音、响度与歌词门禁：发布前 QA 清单。"
summary_en: "Clipping, truncation, silence, loudness, stereo image and the lyric gate: a pre-release QA checklist."
level: "page"
tags:
  - "音频导读"
  - "AI 音乐实战"
  - "AI音乐"
tags_en:
  - "audio guide"
  - "AI Music in Practice"
  - "music"
alias:
  - "第八集：质量验收，一首 AI 歌到底要查什么"
  - "AI 音乐实战"
order: 708
sources:
  - "midicn 音频导读原创文字稿（2027-01-01），文字依 CC BY 4.0 许可。"
  - "背景音乐：《雨夜书房·Lo-fi 学习》 · MiniMax Music 3（MiniMax-Music3 Community），midicn Studio batch-01 开放曲目。"
  - "https://huggingface.co/MiniMaxAI/MiniMax-Music3"
updated: "2027-01-01"
reviewed_on: "2027-01-01"
next_review: "2027-07-01"
freshness: "current"
source_level: "B"
---

::: zh
削波、截断、静音、响度、声场与歌词门禁：一份发布前必须走完的 QA 清单。

```audio
{"src":"assets/audio/guides/ep-08.mp3","title":"第 8 集｜质量验收，一首 AI 歌到底要查什么","title_en":"Episode 8｜Quality Assurance — What to Check on an AI-Generated Song","credit":"midicn 音频导读 · 离线语音合成 Microsoft Huihui Desktop · 背景音乐《雨夜书房·Lo-fi 学习》MiniMax Music 3（MiniMax-Music3 Community）","credit_en":"midicn Audio Guide · offline TTS Microsoft Huihui Desktop · background music “雨夜书房·Lo-fi 学习” by MiniMax Music 3 (MiniMax-Music3 Community)","caption":"时长 3:41 · 普通话导读 · 文字稿与要点见下","caption_en":"3:41 · Mandarin narration · transcript outline and notes below"}
```

## 本集要点

- 真峰值留出编码余量，常见交付口径不高于 -1 dBTP。
- 检查开头爆音、结尾截断与循环接缝。
- 检测静音、异常响度变化与声道问题，整首听完。
- 人声主题必过逐行歌词门禁；统一采样率、声道和命名。

## 本集文字稿

欢迎收听 midicn 音频导读，今天聊质量验收。很多人对 AI 音乐的评价只有一句话：听起来还行。但“还行”不能交给客户，也不能支撑一个素材库。发布前，至少要把下面几类问题逐一查一遍。

第一类，峰值和削波。声音超过零分贝的满刻度，听起来会发硬、发炸，转成压缩格式后还可能出现失真。用响度表看真峰值，留出编码余量。常见交付口径是真峰值不高于负一分贝，但不同平台会有自己的要求，发布前按目标平台核对。不要只看波形，有些削波在波形上很小，戴耳机才听得出来。

第二类，开头和结尾。开头有没有突然爆音，结尾是不是自然收束，循环主题的接缝有没有缝隙或者能量断层。很多生成音频在结尾会被切断，或者尾奏还没结束就被砍掉，放进视频或歌单里会非常出戏。

第三类，静音和异常片段。整段没声音、突然变小声、突然变响、左右声道一边空掉，这些都不一定能被旋律好听掩盖。跑一遍自动检测，再人工听一遍完整曲目，别只抽听副歌。

第四类，响度与动态。整首歌是不是忽大忽小，主歌和副歌有没有合理的抬升，还是被压成一条直线。响度不是越大越好，平台会做归一化，压得太扁只会丢掉起伏和空间感。

第五类，人声与歌词。这是人声主题最关键的门禁。用本地语音识别把唱出的内容转成文字，再和歌词原文逐行比对，检查漏唱、错唱、整段跳过、语言漂移。即使转写有小误差，也能帮你快速发现“第二段没唱”这种问题。旋律好听会让人自动忽略歌词，字幕和口型不会。

第六类，规格与文件。采样率、声道、格式、时长是否符合交付要求；文件命名是否带主题、模型、版本和日期；导出后能不能正常播放。母带阶段最好统一到四十八千赫兹或者项目约定的规格，避免不同模型采样率混在一起。

最后给你一份发布前清单：全曲无削波、真峰值有余量；开头结尾干净；没有异常静音；响度与动态正常；人声过逐行歌词门禁；采样率声道格式正确；文件命名与记录齐全；后台还有模型、种子、提示词和许可快照。全部打勾，再点发布。

下一集我们聊混音和母带，怎么让声音更清楚、更稳，而不是只靠把音量拉大。感谢收听，我们下集见。

## 延伸阅读

- [AI 混音与质量验收](https://ai.midicn.com/pillars/ai-music-mixing-qa/)
- [从主题卡到成片的七步管线](https://ai.midicn.com/pillars/ai-song-to-mv-pipeline/)
- [音频导读第一季合集](../) · [AI 音乐学习路线](../../hubs/hub-ai-music-roadmap/) · [免费音乐资源清单](../../hubs/hub-free-music-resources/)

## 制作与许可

本集由 midicn 编辑撰写文字稿，使用 Windows 本地离线语音合成（Microsoft Huihui Desktop，普通话）生成旁白，再与开放背景音乐低音量混合。**音频为合成语音，不是真人录音，也不是对任何真实歌手声音的模仿。** 背景音乐《雨夜书房·Lo-fi 学习》为 midicn Studio batch-01 开放曲目，模型为 MiniMax Music 3（MiniMax-Music3 Community License），仅作低音量垫乐；逐曲台账、许可快照与署名要求见 [AI 音乐工坊](https://studio.midicn.com/) 与 [AI 音乐商用许可总览](https://ai.midicn.com/pillars/ai-music-commercial-license/)。本页文字为 midicn 原创，除另有标注外依 CC BY 4.0 许可。

## 常见问题

### 这一集有英文音频吗？

本集音频为普通话，英文页面提供英文要点摘要与延伸阅读；如需英文语音版本，可在后续季度扩展。

### 背景音乐可以单独下载吗？

背景音乐来自 midicn Studio batch-01 开放曲目《雨夜书房·Lo-fi 学习》（MiniMax Music 3，MiniMax-Music3 Community），可在 [AI 音乐工坊](https://studio.midicn.com/) 的开放下载包中按该曲目的许可卡单独获取；用于其他作品时请遵守对应模型许可。

::: en
This episode is narrated in Mandarin. English readers can use the takeaways, episode outline and further reading below; the Chinese page contains the full transcript.

```audio
{"src":"assets/audio/guides/ep-08.mp3","title":"第 8 集｜质量验收，一首 AI 歌到底要查什么","title_en":"Episode 8｜Quality Assurance — What to Check on an AI-Generated Song","credit":"midicn 音频导读 · 离线语音合成 Microsoft Huihui Desktop · 背景音乐《雨夜书房·Lo-fi 学习》MiniMax Music 3（MiniMax-Music3 Community）","credit_en":"midicn Audio Guide · offline TTS Microsoft Huihui Desktop · background music “雨夜书房·Lo-fi 学习” by MiniMax Music 3 (MiniMax-Music3 Community)","caption":"时长 3:41 · 普通话导读 · 文字稿与要点见下","caption_en":"3:41 · Mandarin narration · transcript outline and notes below"}
```

## Key takeaways

- Leave true-peak headroom; a common delivery target is no higher than -1 dBTP.
- Check start pops, cut-offs and loop seams.
- Detect silence, loudness jumps and channel problems; listen to the whole track.
- Vocal tracks must pass the lyric gate; normalise sample rate, channels and naming.

## Episode summary

Clipping, truncation, silence, loudness, stereo image and the lyric gate: a pre-release QA checklist. The episode expands this theme in plain spoken Mandarin with examples and a short checklist, then points readers to the relevant pillar pages. It is designed as a 3–5 minute companion to the written guides in the AI Music and Music Education sites.

## Further reading

- [AI 混音与质量验收](https://ai.midicn.com/pillars/ai-music-mixing-qa/)
- [从主题卡到成片的七步管线](https://ai.midicn.com/pillars/ai-song-to-mv-pipeline/)
- [Season one index](../) · [AI music roadmap](../../hubs/hub-ai-music-roadmap/) · [Free music resources](../../hubs/hub-free-music-resources/)

## Production and licensing

The script was written by the midicn editorial team and voiced with local offline Windows speech synthesis (Microsoft Huihui Desktop, Mandarin), mixed under a low-volume open Studio batch-01 background track “雨夜书房·Lo-fi 学习” by MiniMax Music 3 (MiniMax-Music3 Community License). It is synthetic speech, not a human recording or an imitation of any real singer. Original text on this page is CC BY 4.0 unless noted; the background track follows its own model licence.

## FAQ

### Is there an English audio version?

This episode is narrated in Mandarin. The English page provides English takeaways and further reading; an English voice edition may be added in a later season.

### Can I download the background music separately?

The background track “雨夜书房·Lo-fi 学习” (MiniMax Music 3, MiniMax-Music3 Community) comes from the open Studio batch-01 bundle at [midicn Studio](https://studio.midicn.com/). Reuse is subject to that model's licence card.
