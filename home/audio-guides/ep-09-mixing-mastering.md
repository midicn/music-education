---
id: "audio-guides/ep-09-mixing-mastering"
site: "home"
cat: "HUB"
title: "第九集：混音与母带，别把“响”当成“好”"
title_en: "Episode 9: Mixing and Mastering — Loud Is Not the Same as Good"
summary: "响度、真峰值、低频、中频遮蔽与限幅器：混音验收。"
summary_en: "Loudness, true peak, low-end build-up, midrange masking, dynamics and limiting — a mix check you can do on ordinary devices."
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
  - "第九集：混音与母带，别把“响”当成“好”"
  - "AI 音乐实战"
order: 709
sources:
  - "midicn 音频导读原创文字稿（2027-01-01），文字依 CC BY 4.0 许可。"
  - "背景音乐：《Synthwave·霓虹公路》 · MiniMax Music 3（MiniMax-Music3 Community），midicn Studio batch-01 开放曲目。"
  - "https://huggingface.co/MiniMaxAI/MiniMax-Music3"
updated: "2027-01-01"
reviewed_on: "2027-01-01"
next_review: "2027-07-01"
freshness: "current"
source_level: "B"
---

::: zh
响度、真峰值、低频堆积、中频遮蔽、动态与限幅器：用普通设备也能做的混音验收。

```audio
{"src":"assets/audio/guides/ep-09.mp3","title":"第 9 集｜混音与母带，别把“响”当成“好”","title_en":"Episode 9｜Mixing and Mastering — Loud Is Not the Same as Good","credit":"midicn 音频导读 · 离线语音合成 Microsoft Huihui Desktop · 背景音乐《Synthwave·霓虹公路》MiniMax Music 3（MiniMax-Music3 Community）","credit_en":"midicn Audio Guide · offline TTS Microsoft Huihui Desktop · background music “Synthwave·霓虹公路” by MiniMax Music 3 (MiniMax-Music3 Community)","caption":"时长 3:37 · 普通话导读 · 文字稿与要点见下","caption_en":"3:37 · Mandarin narration · transcript outline and notes below"}
```

## 本集要点

- 流媒体常见响度目标约 -14 LUFS，真峰值要留余量。
- 先做低切、中频让位和高频克制，不要靠无限推大人声。
- 限幅器是收尾，不是掩盖糊音的工具。
- 至少用手机外放与耳机两种设备听完整首，并核对人声可懂度。

## 本集文字稿

欢迎收听 midicn 音频导读，今天聊混音和母带。AI 生成音频最常见的毛病，不是不够响，而是低频糊成一团、人声被伴奏盖住、齿音刺耳，或者为了响把整首歌压得没有起伏。混音的目标不是把 AI 结果修成另一首歌，而是让它达到能发布、能交付的底线。

先讲响度和真峰值。整体响度是整首歌的平均音量，流媒体常见目标在负十四 LUFS 附近，但平台会做归一化，这不是唯一标准。真正不能碰的红线是削波和真峰值过载：真峰值考虑了采样之间的峰值，通常要留出至少一分贝的余量，给编码和平台转码留空间。动态范围也很重要，副歌比主歌响一点是正常的，但如果整首歌像被压扁的饼，听起来就会累。

再讲频段平衡。AI 混音常见两个极端：低频轰头，或者高频堆叠发亮。人声歌曲里，人声的清晰度主要靠中频的存在感，但低频和贝斯会遮住它。可以按三个动作检查：给不需要低频的乐器做低切，减少二十赫兹以下的堆积；伴奏中频稍微让位，先减伴奏，再考虑加人声；高频刺耳时先找到具体段落，小幅处理，不要整段狂削。

动态和瞬态也要看。检查副歌是不是真的增加了乐器或声部，而不是只把音量推大。鼓点和拨弦的起音如果被压掉太多，节奏会变钝。限幅器是最后收尾用的，不是遮羞布：前面糊成一团，后面加多少限幅都救不回来。

空间感方面，AI 音频容易把所有东西糊在正中间，或者混响加得太湿让人声后退。记住三个原则：主唱或主奏在最前，伴奏在后；伴奏元素适当左右展开，但低频和主唱尽量居中；同一首歌的主要乐器要像在同一个空间里。

人声可懂度是验收的第一优先级：字清楚，比情绪对和音色美都更靠前。用手机外放听主歌和副歌各一段，不看歌词，看能不能听清关键词；再对照歌词门禁结果，有没有漏唱或错唱；如果单独听人声轨都含糊，那就回退到生成环节，换模型或重新生成，混音救不了没唱清的歌词。

最后用几台普通设备验收：手机外放、普通耳机、车载或者蓝牙音箱，至少听两种，再配合响度表确认没有削波。不需要昂贵监听设备，也能把大部分明显问题挡在发布之前。下一集我们聊 MV，字幕为什么总是对不上歌词。感谢收听，我们下集见。

## 延伸阅读

- [AI 混音与质量验收](https://ai.midicn.com/pillars/ai-music-mixing-qa/)
- [AI 音乐商用许可总览](https://ai.midicn.com/pillars/ai-music-commercial-license/)
- [音频导读第一季合集](../) · [AI 音乐学习路线](../../hubs/hub-ai-music-roadmap/) · [免费音乐资源清单](../../hubs/hub-free-music-resources/)

## 制作与许可

本集由 midicn 编辑撰写文字稿，使用 Windows 本地离线语音合成（Microsoft Huihui Desktop，普通话）生成旁白，再与开放背景音乐低音量混合。**音频为合成语音，不是真人录音，也不是对任何真实歌手声音的模仿。** 背景音乐《Synthwave·霓虹公路》为 midicn Studio batch-01 开放曲目，模型为 MiniMax Music 3（MiniMax-Music3 Community License），仅作低音量垫乐；逐曲台账、许可快照与署名要求见 [AI 音乐工坊](https://studio.midicn.com/) 与 [AI 音乐商用许可总览](https://ai.midicn.com/pillars/ai-music-commercial-license/)。本页文字为 midicn 原创，除另有标注外依 CC BY 4.0 许可。

## 常见问题

### 这一集有英文音频吗？

本集音频为普通话，英文页面提供英文要点摘要与延伸阅读；如需英文语音版本，可在后续季度扩展。

### 背景音乐可以单独下载吗？

背景音乐来自 midicn Studio batch-01 开放曲目《Synthwave·霓虹公路》（MiniMax Music 3，MiniMax-Music3 Community），可在 [AI 音乐工坊](https://studio.midicn.com/) 的开放下载包中按该曲目的许可卡单独获取；用于其他作品时请遵守对应模型许可。

::: en
This episode is narrated in Mandarin. English readers can use the takeaways, episode outline and further reading below; the Chinese page contains the full transcript.

```audio
{"src":"assets/audio/guides/ep-09.mp3","title":"第 9 集｜混音与母带，别把“响”当成“好”","title_en":"Episode 9｜Mixing and Mastering — Loud Is Not the Same as Good","credit":"midicn 音频导读 · 离线语音合成 Microsoft Huihui Desktop · 背景音乐《Synthwave·霓虹公路》MiniMax Music 3（MiniMax-Music3 Community）","credit_en":"midicn Audio Guide · offline TTS Microsoft Huihui Desktop · background music “Synthwave·霓虹公路” by MiniMax Music 3 (MiniMax-Music3 Community)","caption":"时长 3:37 · 普通话导读 · 文字稿与要点见下","caption_en":"3:37 · Mandarin narration · transcript outline and notes below"}
```

## Key takeaways

- Around -14 LUFS is a common streaming target; leave true-peak headroom.
- High-pass, carve midrange space and control harsh highs instead of pushing vocals endlessly.
- A limiter is a final touch, not a rescue for a muddy mix.
- Check on at least a phone speaker and headphones; prioritise vocal intelligibility.

## Episode summary

Loudness, true peak, low-end build-up, midrange masking, dynamics and limiting — a mix check you can do on ordinary devices. The episode expands this theme in plain spoken Mandarin with examples and a short checklist, then points readers to the relevant pillar pages. It is designed as a 3–5 minute companion to the written guides in the AI Music and Music Education sites.

## Further reading

- [AI 混音与质量验收](https://ai.midicn.com/pillars/ai-music-mixing-qa/)
- [AI 音乐商用许可总览](https://ai.midicn.com/pillars/ai-music-commercial-license/)
- [Season one index](../) · [AI music roadmap](../../hubs/hub-ai-music-roadmap/) · [Free music resources](../../hubs/hub-free-music-resources/)

## Production and licensing

The script was written by the midicn editorial team and voiced with local offline Windows speech synthesis (Microsoft Huihui Desktop, Mandarin), mixed under a low-volume open Studio batch-01 background track “Synthwave·霓虹公路” by MiniMax Music 3 (MiniMax-Music3 Community License). It is synthetic speech, not a human recording or an imitation of any real singer. Original text on this page is CC BY 4.0 unless noted; the background track follows its own model licence.

## FAQ

### Is there an English audio version?

This episode is narrated in Mandarin. The English page provides English takeaways and further reading; an English voice edition may be added in a later season.

### Can I download the background music separately?

The background track “Synthwave·霓虹公路” (MiniMax Music 3, MiniMax-Music3 Community) comes from the open Studio batch-01 bundle at [midicn Studio](https://studio.midicn.com/). Reuse is subject to that model's licence card.
