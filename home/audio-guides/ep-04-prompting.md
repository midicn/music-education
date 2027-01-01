---
id: "audio-guides/ep-04-prompting"
site: "home"
cat: "HUB"
title: "第四集：把“好听”写成可执行提示词"
title_en: "Episode 4: Turning “Sounds Good” into Executable Prompts"
summary: "七个问题、七层结构、负面约束与 seed：可套用的提示词写法。"
summary_en: "Seven questions, a seven-layer template, negative constraints and seeds: a reusable AI music prompting method."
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
  - "第四集：把“好听”写成可执行提示词"
  - "AI 音乐实战"
order: 704
sources:
  - "midicn 音频导读原创文字稿（2027-01-01），文字依 CC BY 4.0 许可。"
  - "背景音乐：《国风仙侠·御剑凌霄》 · ACE-Step 1.5 XL Turbo（MIT），midicn Studio batch-01 开放曲目。"
  - "https://huggingface.co/ACE-Music/acestep-v15-xl-turbo"
updated: "2027-01-01"
reviewed_on: "2027-01-01"
next_review: "2027-07-01"
freshness: "current"
source_level: "B"
---

::: zh
七个问题、七层结构、负面约束与 seed：一套可以直接套用的 AI 音乐提示词写法。

```audio
{"src":"assets/audio/guides/ep-04.mp3","title":"第 4 集｜把“好听”写成可执行提示词","title_en":"Episode 4｜Turning “Sounds Good” into Executable Prompts","credit":"midicn 音频导读 · 离线语音合成 Microsoft Huihui Desktop · 背景音乐《国风仙侠·御剑凌霄》ACE-Step 1.5 XL Turbo（MIT）","credit_en":"midicn Audio Guide · offline TTS Microsoft Huihui Desktop · background music “国风仙侠·御剑凌霄” by ACE-Step 1.5 XL Turbo (MIT)","caption":"时长 3:48 · 普通话导读 · 文字稿与要点见下","caption_en":"3:48 · Mandarin narration · transcript outline and notes below"}
```

## 本集要点

- 提示词要回答七个问题：任务、风格、演奏者、速度律动、结构、情绪弧线、禁止项。
- 七层模板可直接套用；提示词不能自相矛盾。
- 负面提示词只写本主题最可能翻车的点。
- 同题比较时锁定主题卡、歌词、参数与 seed，只改一个维度。

## 本集文字稿

欢迎收听 midicn 音频导读，今天聊提示词。很多人写提示词喜欢堆形容词：高级、震撼、大气、史诗、唯美，一次写十几个。结果模型给你的东西五花八门，你也说不清为什么不好，因为你自己没有给出可以检查的标准。

一条能用的提示词，至少要回答七个问题。第一，做什么？是一首人声歌曲、一段器乐、循环背景，还是片头。第二，什么风格？流派、年代感、参考气质，要用音乐词，不要只写感觉。第三，谁在演奏？主奏乐器、编制大小、人声类型和语言。第四，什么速度和律动？大概多少 BPM，节奏是稳还是切分。第五，什么结构？前奏、主歌、预副歌、副歌、桥段、尾奏各是什么顺序。第六，什么情绪弧线？从哪里开始，在哪里推到高点，最后落在哪里。第七，不要什么？削波、突然结束、漏唱、模仿真实歌手、出现无关语言。

把这七个答案写进提示词，就形成七层结构：任务、主题、风格、人声或主奏乐器、结构、节奏与调性、禁止项。比如你可以写：生成一首一百五十秒的普通话女声歌曲；主题是夏夜告白，情绪从克制到明亮；风格是甜系流行，配器用钢琴、合成器和轻鼓；人声咬字清晰、中频突出；结构是前奏、主歌、预副歌、副歌、桥段、副歌、尾奏；速度九十六 BPM，G 大调；不要削波、不要截断、不要含糊吞字。

这里有两个容易忽略的点。第一，同一首歌里的提示词不能自相矛盾。歌词写失恋，风格写欢快庆典，模型只能二选一或者糊在一起。先定情绪，再定风格。第二，负面提示词不要写长清单，只写这个主题最容易翻车的点。比如人声歌曲最怕漏唱和吞字，器乐最怕突然截断和循环接不上。

最后说说种子。种子不保证每次结果一模一样，但它是同题比较的前提。比较模型时，锁定同一张主题卡、同一份歌词、同一组速度、调性、时长和种子，只换模型，你才知道差异来自哪里。记录也要写全：模型全名、权重哈希、种子、提示词、歌词版本、输出哈希和质量检查结果。

把这套写法用熟，你会发现生成次数可能没变，但返工少了，因为每一次生成之前你就知道自己在要什么。下一集我们聊本地工作站怎么搭。感谢收听，我们下集见。

## 延伸阅读

- [AI 歌词与提示词手册](https://ai.midicn.com/pillars/ai-lyrics-prompting-playbook/)
- [从主题卡到成片的七步管线](https://ai.midicn.com/pillars/ai-song-to-mv-pipeline/)
- [音频导读第一季合集](../) · [AI 音乐学习路线](../../hubs/hub-ai-music-roadmap/) · [免费音乐资源清单](../../hubs/hub-free-music-resources/)

## 制作与许可

本集由 midicn 编辑撰写文字稿，使用 Windows 本地离线语音合成（Microsoft Huihui Desktop，普通话）生成旁白，再与开放背景音乐低音量混合。**音频为合成语音，不是真人录音，也不是对任何真实歌手声音的模仿。** 背景音乐《国风仙侠·御剑凌霄》为 midicn Studio batch-01 开放曲目，模型为 ACE-Step 1.5 XL Turbo（MIT License），仅作低音量垫乐；逐曲台账、许可快照与署名要求见 [AI 音乐工坊](https://studio.midicn.com/) 与 [AI 音乐商用许可总览](https://ai.midicn.com/pillars/ai-music-commercial-license/)。本页文字为 midicn 原创，除另有标注外依 CC BY 4.0 许可。

## 常见问题

### 这一集有英文音频吗？

本集音频为普通话，英文页面提供英文要点摘要与延伸阅读；如需英文语音版本，可在后续季度扩展。

### 背景音乐可以单独下载吗？

背景音乐来自 midicn Studio batch-01 开放曲目《国风仙侠·御剑凌霄》（ACE-Step 1.5 XL Turbo，MIT），可在 [AI 音乐工坊](https://studio.midicn.com/) 的开放下载包中按该曲目的许可卡单独获取；用于其他作品时请遵守对应模型许可。

::: en
This episode is narrated in Mandarin. English readers can use the takeaways, episode outline and further reading below; the Chinese page contains the full transcript.

```audio
{"src":"assets/audio/guides/ep-04.mp3","title":"第 4 集｜把“好听”写成可执行提示词","title_en":"Episode 4｜Turning “Sounds Good” into Executable Prompts","credit":"midicn 音频导读 · 离线语音合成 Microsoft Huihui Desktop · 背景音乐《国风仙侠·御剑凌霄》ACE-Step 1.5 XL Turbo（MIT）","credit_en":"midicn Audio Guide · offline TTS Microsoft Huihui Desktop · background music “国风仙侠·御剑凌霄” by ACE-Step 1.5 XL Turbo (MIT)","caption":"时长 3:48 · 普通话导读 · 文字稿与要点见下","caption_en":"3:48 · Mandarin narration · transcript outline and notes below"}
```

## Key takeaways

- Answer seven questions: task, genre, performers, tempo/groove, form, emotional arc, prohibitions.
- Use the seven-layer template and avoid contradictory instructions.
- Keep negative prompts focused on likely failures.
- Lock the brief, lyrics, parameters and seed; change one dimension at a time.

## Episode summary

Seven questions, a seven-layer template, negative constraints and seeds: a reusable AI music prompting method. The episode expands this theme in plain spoken Mandarin with examples and a short checklist, then points readers to the relevant pillar pages. It is designed as a 3–5 minute companion to the written guides in the AI Music and Music Education sites.

## Further reading

- [AI 歌词与提示词手册](https://ai.midicn.com/pillars/ai-lyrics-prompting-playbook/)
- [从主题卡到成片的七步管线](https://ai.midicn.com/pillars/ai-song-to-mv-pipeline/)
- [Season one index](../) · [AI music roadmap](../../hubs/hub-ai-music-roadmap/) · [Free music resources](../../hubs/hub-free-music-resources/)

## Production and licensing

The script was written by the midicn editorial team and voiced with local offline Windows speech synthesis (Microsoft Huihui Desktop, Mandarin), mixed under a low-volume open Studio batch-01 background track “国风仙侠·御剑凌霄” by ACE-Step 1.5 XL Turbo (MIT License). It is synthetic speech, not a human recording or an imitation of any real singer. Original text on this page is CC BY 4.0 unless noted; the background track follows its own model licence.

## FAQ

### Is there an English audio version?

This episode is narrated in Mandarin. The English page provides English takeaways and further reading; an English voice edition may be added in a later season.

### Can I download the background music separately?

The background track “国风仙侠·御剑凌霄” (ACE-Step 1.5 XL Turbo, MIT) comes from the open Studio batch-01 bundle at [midicn Studio](https://studio.midicn.com/). Reuse is subject to that model's licence card.
