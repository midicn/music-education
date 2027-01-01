---
id: "audio-guides/ep-03-lyrics"
site: "home"
cat: "HUB"
title: "第三集：让 AI 把每一句都唱清楚，歌词要这样写"
title_en: "Episode 3: Getting Every Line Sung — How to Write Lyrics for AI"
summary: "从每行字数、换气位到逐行歌词门禁，讲清 AI 歌词怎么写。"
summary_en: "Line length, breathing room, rhyme, section shape and a line-by-line lyric gate explain why a good melody does not prove every line was sung."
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
  - "第三集：让 AI 把每一句都唱清楚，歌词要这样写"
  - "AI 音乐实战"
order: 703
sources:
  - "midicn 音频导读原创文字稿（2027-01-01），文字依 CC BY 4.0 许可。"
  - "背景音乐：《Synthwave·霓虹公路》 · ACE-Step 1.5 XL Turbo（MIT），midicn Studio batch-01 开放曲目。"
  - "https://huggingface.co/ACE-Music/acestep-v15-xl-turbo"
updated: "2027-01-01"
reviewed_on: "2027-01-01"
next_review: "2027-07-01"
freshness: "current"
source_level: "B"
---

::: zh
从每行字数、换气位、押韵、段落结构到逐行歌词门禁，解释为什么“旋律好听”不等于“歌词唱全了”。

```audio
{"src":"assets/audio/guides/ep-03.mp3","title":"第 3 集｜让 AI 把每一句都唱清楚，歌词要这样写","title_en":"Episode 3｜Getting Every Line Sung — How to Write Lyrics for AI","credit":"midicn 音频导读 · 离线语音合成 Microsoft Huihui Desktop · 背景音乐《Synthwave·霓虹公路》ACE-Step 1.5 XL Turbo（MIT）","credit_en":"midicn Audio Guide · offline TTS Microsoft Huihui Desktop · background music “Synthwave·霓虹公路” by ACE-Step 1.5 XL Turbo (MIT)","caption":"时长 3:15 · 普通话导读 · 文字稿与要点见下","caption_en":"3:15 · Mandarin narration · transcript outline and notes below"}
```

## 本集要点

- 中文歌词每行约 7–14 字更稳，长句拆开并留换气位。
- 押韵服务语义与可唱性，结构按主歌—预副歌—副歌—桥段推进。
- 不写真实歌手名字或要求模仿真人声线。
- 人声主题必须过逐行歌词门禁，旋律好不代表歌词唱全。

## 本集文字稿

欢迎收听 midicn 音频导读，今天聊歌词。很多人生成完歌曲，第一反应是旋律不错，等到给视频配字幕才发现：第二段主歌少了一句，副歌唱错了一个词，甚至有一段歌词整段被跳过去了。为什么？问题常常不在模型，而在歌词没有为“唱”而写。

第一件事，每行别塞太满。中文歌词一行七到十四个字通常比较稳；一行塞进二十多个字，模型要在很短的时间里挤出太多音节，最容易出现含糊、吞字，甚至直接漏唱。长句不是不能写，而是要拆成两句，或者在中间留一个短句当作换气。

第二件事，句尾要留换气位。唱歌不是朗诵，连续长句中间需要空间。副歌之前、桥段之后，留半拍或一拍的空隙，旋律才有地方呼吸，咬字也会更清楚。你可以把写好的歌词大声读一遍，读起来喘不过气的地方，唱出来大概率更糟。

第三件事，押韵要自然，不要为了押韵硬塞生僻词。同一段韵脚尽量统一，段落之间可以换韵；优先服务意思和可唱性。为了让句尾押韵把一句话写拧了，听众只会觉得别扭。

第四件事，结构要清楚。主歌负责叙事，预副歌负责蓄力，副歌要有记忆点，桥段换一个视角。每段的行数不要差得太离谱，模型更容易识别段落，也更容易把情绪推到正确的位置。歌名和一句情绪提示也很重要，它帮助模型收束整首歌的基调。

第五件事，不要写真实歌手的名字，也不要要求模仿某个真人的声音。这既容易触发模型拒绝，也会在发布时带来平台和权利风险。

写完之后，还有一道硬门禁：逐行核对。midicn Studio 会用本地语音识别，把唱出来的内容转成文字，再和歌词原文逐行比对，看有没有漏唱、错唱或者整段跳过。记住，旋律好听不代表歌词完整；一首歌只要有一段没唱清，字幕和口型就会暴露它。

如果你想让提示词和歌词都更稳，可以读我们站内的《AI 歌词与提示词手册》。下一集我们聊提示词，怎么把“好听、震撼、高级”这种愿望，写成模型能执行的约束。感谢收听，我们下集见。

## 延伸阅读

- [AI 歌词与提示词手册](https://ai.midicn.com/pillars/ai-lyrics-prompting-playbook/)
- [从主题卡到成片的七步管线](https://ai.midicn.com/pillars/ai-song-to-mv-pipeline/)
- [音频导读第一季合集](../) · [AI 音乐学习路线](../../hubs/hub-ai-music-roadmap/) · [免费音乐资源清单](../../hubs/hub-free-music-resources/)

## 制作与许可

本集由 midicn 编辑撰写文字稿，使用 Windows 本地离线语音合成（Microsoft Huihui Desktop，普通话）生成旁白，再与开放背景音乐低音量混合。**音频为合成语音，不是真人录音，也不是对任何真实歌手声音的模仿。** 背景音乐《Synthwave·霓虹公路》为 midicn Studio batch-01 开放曲目，模型为 ACE-Step 1.5 XL Turbo（MIT License），仅作低音量垫乐；逐曲台账、许可快照与署名要求见 [AI 音乐工坊](https://studio.midicn.com/) 与 [AI 音乐商用许可总览](https://ai.midicn.com/pillars/ai-music-commercial-license/)。本页文字为 midicn 原创，除另有标注外依 CC BY 4.0 许可。

## 常见问题

### 这一集有英文音频吗？

本集音频为普通话，英文页面提供英文要点摘要与延伸阅读；如需英文语音版本，可在后续季度扩展。

### 背景音乐可以单独下载吗？

背景音乐来自 midicn Studio batch-01 开放曲目《Synthwave·霓虹公路》（ACE-Step 1.5 XL Turbo，MIT），可在 [AI 音乐工坊](https://studio.midicn.com/) 的开放下载包中按该曲目的许可卡单独获取；用于其他作品时请遵守对应模型许可。

::: en
This episode is narrated in Mandarin. English readers can use the takeaways, episode outline and further reading below; the Chinese page contains the full transcript.

```audio
{"src":"assets/audio/guides/ep-03.mp3","title":"第 3 集｜让 AI 把每一句都唱清楚，歌词要这样写","title_en":"Episode 3｜Getting Every Line Sung — How to Write Lyrics for AI","credit":"midicn 音频导读 · 离线语音合成 Microsoft Huihui Desktop · 背景音乐《Synthwave·霓虹公路》ACE-Step 1.5 XL Turbo（MIT）","credit_en":"midicn Audio Guide · offline TTS Microsoft Huihui Desktop · background music “Synthwave·霓虹公路” by ACE-Step 1.5 XL Turbo (MIT)","caption":"时长 3:15 · 普通话导读 · 文字稿与要点见下","caption_en":"3:15 · Mandarin narration · transcript outline and notes below"}
```

## Key takeaways

- Aim for roughly 7–14 Chinese characters per line; split long lines and leave breath room.
- Rhyme serves meaning and singability; keep section shapes consistent.
- Never name real singers or request voice imitation.
- Vocal tracks need a line-by-line lyric gate.

## Episode summary

Line length, breathing room, rhyme, section shape and a line-by-line lyric gate explain why a good melody does not prove every line was sung. The episode expands this theme in plain spoken Mandarin with examples and a short checklist, then points readers to the relevant pillar pages. It is designed as a 3–5 minute companion to the written guides in the AI Music and Music Education sites.

## Further reading

- [AI 歌词与提示词手册](https://ai.midicn.com/pillars/ai-lyrics-prompting-playbook/)
- [从主题卡到成片的七步管线](https://ai.midicn.com/pillars/ai-song-to-mv-pipeline/)
- [Season one index](../) · [AI music roadmap](../../hubs/hub-ai-music-roadmap/) · [Free music resources](../../hubs/hub-free-music-resources/)

## Production and licensing

The script was written by the midicn editorial team and voiced with local offline Windows speech synthesis (Microsoft Huihui Desktop, Mandarin), mixed under a low-volume open Studio batch-01 background track “Synthwave·霓虹公路” by ACE-Step 1.5 XL Turbo (MIT License). It is synthetic speech, not a human recording or an imitation of any real singer. Original text on this page is CC BY 4.0 unless noted; the background track follows its own model licence.

## FAQ

### Is there an English audio version?

This episode is narrated in Mandarin. The English page provides English takeaways and further reading; an English voice edition may be added in a later season.

### Can I download the background music separately?

The background track “Synthwave·霓虹公路” (ACE-Step 1.5 XL Turbo, MIT) comes from the open Studio batch-01 bundle at [midicn Studio](https://studio.midicn.com/). Reuse is subject to that model's licence card.
