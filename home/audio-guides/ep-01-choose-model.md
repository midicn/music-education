---
id: "audio-guides/ep-01-choose-model"
site: "home"
cat: "HUB"
title: "第一集：选本地 AI 音乐模型，先问三个问题"
title_en: "Episode 1: Three Questions Before Choosing a Local AI Music Model"
summary: "先定交付物、硬件与用途，再选第一款本地 AI 音乐模型。"
summary_en: "Before downloading weights, settle the deliverable, what your machine can run, and where the finished track will be used."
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
  - "第一集：选本地 AI 音乐模型，先问三个问题"
  - "AI 音乐实战"
order: 701
sources:
  - "midicn 音频导读原创文字稿（2027-01-01），文字依 CC BY 4.0 许可。"
  - "背景音乐：《Lo-fi Hip-Hop·深夜书桌》 · ACE-Step 1.5 XL Turbo（MIT），midicn Studio batch-01 开放曲目。"
  - "https://huggingface.co/ACE-Music/acestep-v15-xl-turbo"
updated: "2027-01-01"
reviewed_on: "2027-01-01"
next_review: "2027-07-01"
freshness: "current"
source_level: "B"
---

::: zh
别急着下载权重：先确认你要做的交付物、电脑能承受的生成规模，以及成品准备用在哪里。

```audio
{"src":"assets/audio/guides/ep-01.mp3","title":"第 1 集｜选本地 AI 音乐模型，先问三个问题","title_en":"Episode 1｜Three Questions Before Choosing a Local AI Music Model","credit":"midicn 音频导读 · 离线语音合成 Microsoft Huihui Desktop · 背景音乐《Lo-fi Hip-Hop·深夜书桌》ACE-Step 1.5 XL Turbo（MIT）","credit_en":"midicn Audio Guide · offline TTS Microsoft Huihui Desktop · background music “Lo-fi Hip-Hop·深夜书桌” by ACE-Step 1.5 XL Turbo (MIT)","caption":"时长 3:29 · 普通话导读 · 文字稿与要点见下","caption_en":"3:29 · Mandarin narration · transcript outline and notes below"}
```

## 本集要点

- 先定交付物（人声歌曲、器乐配乐、循环背景），再选模型。
- 先做一次有代表性的硬件实测，不靠配置表猜速度。
- 用途决定许可风险：自发作品、客户交付、对外生成服务是三种情况。
- 没有全局冠军，只有任务冠军。

## 本集文字稿

欢迎收听 midicn 音频导读，我是今天的主讲。这是 AI 音乐实战系列的第一集。今天先不聊软件怎么装，也不聊哪个模型排名第一，只聊一个更前面的问题：你该怎么选第一款本地 AI 音乐模型。

很多人的第一步是打开教程，照着清单下载好几个模型，然后发现电脑跑不动，或者跑出来一大堆不知道怎么用的音频。更稳的顺序是先问自己三个问题。

第一个问题，你要交付的到底是什么？是一首有人声、有歌词、要发到平台上的歌，还是一段纯配乐，用来做视频背景、游戏循环或者播客片头？任务不同，模型的分工完全不同。带人声的完整歌曲，要看歌词有没有唱全、段落有没有推进；纯器乐和氛围，更多看音色稳不稳、时长和循环点对不对。把交付物想清楚，你才不会拿一个器乐模型硬凑主唱。

第二个问题，你的电脑能承受多大的生成规模？本地模型很吃显存，完整歌曲的等待时间也比短视频配乐长。先别问最高配置，先跑一次有代表性的任务，记下峰值显存和耗时。如果机器暂时扛不住，可以先用在线第三方模型接口把流程走通，等确认工作流真的有用，再决定要不要升级硬件。

第三个问题，做出来的东西准备用在哪里？是自己发作品、替客户按单交付，还是做一个让陌生人在线自助生成的网站？这三种用途，对应的模型许可条款差别很大。有的模型允许免费商用，但要求界面显著署名；有的年收入超过一定门槛要通知或申请授权；还有的只要你对外提供音乐生成服务，就要求另外取得书面许可。这些问题在下载模型之前搞清楚，比做完几十首歌再返工便宜得多。

把三个问题串起来，选择就没那么难了。要快速铺方向、试错成本低，可以先用 ACE-Step 1.5 XL Turbo；要完整人声歌曲，MiniMax Music 3 通常值得作为主力候选；要器乐、氛围和场景铺底，Stable Audio 3 Medium Base 更对口；想要风格对照，可以加入 ACE Music V1 Flash INT8，但要记得它的输出默认需要人工复核。

记住一句话：没有脱离任务的全局冠军，只有适合你这个任务的候选。下一集我们聊商用许可，看看这几个模型到底各自有什么条件和门槛。感谢收听，我们下集见。

## 延伸阅读

- [本地 AI 音乐模型怎么选](https://ai.midicn.com/pillars/local-ai-music-models-2026/)
- [本地 AI 音乐工作站搭建](https://ai.midicn.com/pillars/local-ai-music-workstation/)
- [音频导读第一季合集](../) · [AI 音乐学习路线](../../hubs/hub-ai-music-roadmap/) · [免费音乐资源清单](../../hubs/hub-free-music-resources/)

## 制作与许可

本集由 midicn 编辑撰写文字稿，使用 Windows 本地离线语音合成（Microsoft Huihui Desktop，普通话）生成旁白，再与开放背景音乐低音量混合。**音频为合成语音，不是真人录音，也不是对任何真实歌手声音的模仿。** 背景音乐《Lo-fi Hip-Hop·深夜书桌》为 midicn Studio batch-01 开放曲目，模型为 ACE-Step 1.5 XL Turbo（MIT License），仅作低音量垫乐；逐曲台账、许可快照与署名要求见 [AI 音乐工坊](https://studio.midicn.com/) 与 [AI 音乐商用许可总览](https://ai.midicn.com/pillars/ai-music-commercial-license/)。本页文字为 midicn 原创，除另有标注外依 CC BY 4.0 许可。

## 常见问题

### 这一集有英文音频吗？

本集音频为普通话，英文页面提供英文要点摘要与延伸阅读；如需英文语音版本，可在后续季度扩展。

### 背景音乐可以单独下载吗？

背景音乐来自 midicn Studio batch-01 开放曲目《Lo-fi Hip-Hop·深夜书桌》（ACE-Step 1.5 XL Turbo，MIT），可在 [AI 音乐工坊](https://studio.midicn.com/) 的开放下载包中按该曲目的许可卡单独获取；用于其他作品时请遵守对应模型许可。

::: en
This episode is narrated in Mandarin. English readers can use the takeaways, episode outline and further reading below; the Chinese page contains the full transcript.

```audio
{"src":"assets/audio/guides/ep-01.mp3","title":"第 1 集｜选本地 AI 音乐模型，先问三个问题","title_en":"Episode 1｜Three Questions Before Choosing a Local AI Music Model","credit":"midicn 音频导读 · 离线语音合成 Microsoft Huihui Desktop · 背景音乐《Lo-fi Hip-Hop·深夜书桌》ACE-Step 1.5 XL Turbo（MIT）","credit_en":"midicn Audio Guide · offline TTS Microsoft Huihui Desktop · background music “Lo-fi Hip-Hop·深夜书桌” by ACE-Step 1.5 XL Turbo (MIT)","caption":"时长 3:29 · 普通话导读 · 文字稿与要点见下","caption_en":"3:29 · Mandarin narration · transcript outline and notes below"}
```

## Key takeaways

- Fix the deliverable first: vocal song, instrumental bed or loop.
- Run one representative hardware test before trusting spec sheets.
- Use decides licensing risk: own release, client work or hosted generation service.
- There is no task-free winner.

## Episode summary

Before downloading weights, settle the deliverable, what your machine can run, and where the finished track will be used. The episode expands this theme in plain spoken Mandarin with examples and a short checklist, then points readers to the relevant pillar pages. It is designed as a 3–5 minute companion to the written guides in the AI Music and Music Education sites.

## Further reading

- [本地 AI 音乐模型怎么选](https://ai.midicn.com/pillars/local-ai-music-models-2026/)
- [本地 AI 音乐工作站搭建](https://ai.midicn.com/pillars/local-ai-music-workstation/)
- [Season one index](../) · [AI music roadmap](../../hubs/hub-ai-music-roadmap/) · [Free music resources](../../hubs/hub-free-music-resources/)

## Production and licensing

The script was written by the midicn editorial team and voiced with local offline Windows speech synthesis (Microsoft Huihui Desktop, Mandarin), mixed under a low-volume open Studio batch-01 background track “Lo-fi Hip-Hop·深夜书桌” by ACE-Step 1.5 XL Turbo (MIT License). It is synthetic speech, not a human recording or an imitation of any real singer. Original text on this page is CC BY 4.0 unless noted; the background track follows its own model licence.

## FAQ

### Is there an English audio version?

This episode is narrated in Mandarin. The English page provides English takeaways and further reading; an English voice edition may be added in a later season.

### Can I download the background music separately?

The background track “Lo-fi Hip-Hop·深夜书桌” (ACE-Step 1.5 XL Turbo, MIT) comes from the open Studio batch-01 bundle at [midicn Studio](https://studio.midicn.com/). Reuse is subject to that model's licence card.
