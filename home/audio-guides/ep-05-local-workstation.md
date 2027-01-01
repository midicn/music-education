---
id: "audio-guides/ep-05-local-workstation"
site: "home"
cat: "HUB"
title: "第五集：本地 AI 音乐工作站怎么搭，先做硬件自检"
title_en: "Episode 5: Building a Local AI Music Workstation — Start with a Hardware Check"
summary: "五步搭工作站：硬件自检、引擎、许可、接入工作台与备份。"
summary_en: "Five steps to a local workstation: hardware check, minimal ComfyUI workflow, models and licences, workbench connection, generation and backups."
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
  - "第五集：本地 AI 音乐工作站怎么搭，先做硬件自检"
  - "AI 音乐实战"
order: 705
sources:
  - "midicn 音频导读原创文字稿（2027-01-01），文字依 CC BY 4.0 许可。"
  - "背景音乐：《House·午夜舞池》 · ACE-Step 1.5 XL Turbo（MIT），midicn Studio batch-01 开放曲目。"
  - "https://huggingface.co/ACE-Music/acestep-v15-xl-turbo"
updated: "2027-01-01"
reviewed_on: "2027-01-01"
next_review: "2027-07-01"
freshness: "current"
source_level: "B"
---

::: zh
五步搭起本地工作站：硬件自检、ComfyUI 最小工作流、模型与许可、接入工作台、生成与备份。

```audio
{"src":"assets/audio/guides/ep-05.mp3","title":"第 5 集｜本地 AI 音乐工作站怎么搭，先做硬件自检","title_en":"Episode 5｜Building a Local AI Music Workstation — Start with a Hardware Check","credit":"midicn 音频导读 · 离线语音合成 Microsoft Huihui Desktop · 背景音乐《House·午夜舞池》ACE-Step 1.5 XL Turbo（MIT）","credit_en":"midicn Audio Guide · offline TTS Microsoft Huihui Desktop · background music “House·午夜舞池” by ACE-Step 1.5 XL Turbo (MIT)","caption":"时长 4:12 · 普通话导读 · 文字稿与要点见下","caption_en":"4:12 · Mandarin narration · transcript outline and notes below"}
```

## 本集要点

- 先做有代表性的硬件实测：峰值显存、耗时、磁盘与内存。
- 先在 ComfyUI 里跑通最小工作流，再接入 Studio。
- 下载模型时同时保存许可、权重哈希与版本。
- 只开本机端口，先单任务再并发，记录台账并保留只读归档。

## 本集文字稿

欢迎收听 midicn 音频导读，今天聊本地部署。很多人一想到本地 AI 音乐，就问要买什么显卡。其实第一步不是买硬件，而是做一次诚实的硬件自检。

先确认三件事：显存、内存和磁盘。你打算跑完整歌曲模型，还是轻量一点的器乐模型？找一台目标机器，跑一次有代表性的任务，记录峰值显存和耗时。别只看别人说能跑，你的模型版本、量化方式和输出时长都会影响占用。磁盘也要留够，模型权重、文本编码器、缓存和输出文件加起来不小，人声和视频还会产生更多中间文件。

第二步，装引擎，先跑一个最小工作流。midicn Studio 的本地运行器通过 ComfyUI 的接口来调用引擎，所以先在浏览器里确认 ComfyUI 能接收提示词、能输出一个音频文件、日志里能看到耗时和错误。工作目录要分开：模型目录、输出目录、临时目录不要混在一起。端口只开本机回环地址，不要为了远程访问随手把服务暴露到公网。先测单任务，再考虑并发，因为多个生成任务会抢显存。

第三步，准备模型并核对许可。以 Studio 第一批为例，有四款本地模型：ACE-Step 1.5 XL Turbo 是 MIT 许可，适合快速草稿；MiniMax Music 3 适合完整人声歌曲，但界面署名和营收、服务条款要看清楚；ACE Music V1 Flash INT8 适合风格对照，输出默认需要人工复核，服务化条款也更严格；Stable Audio 3 Medium Base 适合器乐与氛围，年收入较低时免费商用但需要注册并署名。下载时保存模型卡、许可原文、权重文件名、大小和哈希，别只留一个压缩包。

第四步，接入工作台或者本地运行器。检查接口地址和端口，先点一次测试连接，确认返回的是引擎的真实响应，不是网页错误。工作台里的模型名称要能对应到本机权重文件，同名不同版本要在记录里写清楚。生成结果要能回到任务列表；如果直接在引擎目录里生成，也要把路径登记到台账。长任务可能超时，保留任务编号、提示词和参数，失败时只重跑失败项。

第五步，生成、验收和备份。记录主题卡、模型全名、权重哈希、提示词、种子、采样率、响度、真峰值、质量检查结果和许可快照。备份至少两份：一份工作副本，一份只读归档。模型权重、台账、许可和输出包分开放。这样换机器或者交给别人接手，才能复现，而不是只留下一堆找不到出处的音频文件。

如果你暂时不想配本地环境，也可以先用第三方模型接口把流程走通，再迁移到本地。工具是为你服务的，不要为了本地而本地。下一集我们聊工作台的使用顺序。感谢收听，我们下集见。

## 延伸阅读

- [本地 AI 音乐工作站搭建](https://ai.midicn.com/pillars/local-ai-music-workstation/)
- [AI 音乐工坊 Studio](https://studio.midicn.com/)
- [音频导读第一季合集](../) · [AI 音乐学习路线](../../hubs/hub-ai-music-roadmap/) · [免费音乐资源清单](../../hubs/hub-free-music-resources/)

## 制作与许可

本集由 midicn 编辑撰写文字稿，使用 Windows 本地离线语音合成（Microsoft Huihui Desktop，普通话）生成旁白，再与开放背景音乐低音量混合。**音频为合成语音，不是真人录音，也不是对任何真实歌手声音的模仿。** 背景音乐《House·午夜舞池》为 midicn Studio batch-01 开放曲目，模型为 ACE-Step 1.5 XL Turbo（MIT License），仅作低音量垫乐；逐曲台账、许可快照与署名要求见 [AI 音乐工坊](https://studio.midicn.com/) 与 [AI 音乐商用许可总览](https://ai.midicn.com/pillars/ai-music-commercial-license/)。本页文字为 midicn 原创，除另有标注外依 CC BY 4.0 许可。

## 常见问题

### 这一集有英文音频吗？

本集音频为普通话，英文页面提供英文要点摘要与延伸阅读；如需英文语音版本，可在后续季度扩展。

### 背景音乐可以单独下载吗？

背景音乐来自 midicn Studio batch-01 开放曲目《House·午夜舞池》（ACE-Step 1.5 XL Turbo，MIT），可在 [AI 音乐工坊](https://studio.midicn.com/) 的开放下载包中按该曲目的许可卡单独获取；用于其他作品时请遵守对应模型许可。

::: en
This episode is narrated in Mandarin. English readers can use the takeaways, episode outline and further reading below; the Chinese page contains the full transcript.

```audio
{"src":"assets/audio/guides/ep-05.mp3","title":"第 5 集｜本地 AI 音乐工作站怎么搭，先做硬件自检","title_en":"Episode 5｜Building a Local AI Music Workstation — Start with a Hardware Check","credit":"midicn 音频导读 · 离线语音合成 Microsoft Huihui Desktop · 背景音乐《House·午夜舞池》ACE-Step 1.5 XL Turbo（MIT）","credit_en":"midicn Audio Guide · offline TTS Microsoft Huihui Desktop · background music “House·午夜舞池” by ACE-Step 1.5 XL Turbo (MIT)","caption":"时长 4:12 · 普通话导读 · 文字稿与要点见下","caption_en":"4:12 · Mandarin narration · transcript outline and notes below"}
```

## Key takeaways

- Run one representative hardware test: peak VRAM, time, disk and RAM.
- Prove a minimal ComfyUI workflow before connecting Studio.
- Save licence, weight hash and version with every model.
- Bind localhost, test one job first, keep ledgers and a read-only archive.

## Episode summary

Five steps to a local workstation: hardware check, minimal ComfyUI workflow, models and licences, workbench connection, generation and backups. The episode expands this theme in plain spoken Mandarin with examples and a short checklist, then points readers to the relevant pillar pages. It is designed as a 3–5 minute companion to the written guides in the AI Music and Music Education sites.

## Further reading

- [本地 AI 音乐工作站搭建](https://ai.midicn.com/pillars/local-ai-music-workstation/)
- [AI 音乐工坊 Studio](https://studio.midicn.com/)
- [Season one index](../) · [AI music roadmap](../../hubs/hub-ai-music-roadmap/) · [Free music resources](../../hubs/hub-free-music-resources/)

## Production and licensing

The script was written by the midicn editorial team and voiced with local offline Windows speech synthesis (Microsoft Huihui Desktop, Mandarin), mixed under a low-volume open Studio batch-01 background track “House·午夜舞池” by ACE-Step 1.5 XL Turbo (MIT License). It is synthetic speech, not a human recording or an imitation of any real singer. Original text on this page is CC BY 4.0 unless noted; the background track follows its own model licence.

## FAQ

### Is there an English audio version?

This episode is narrated in Mandarin. The English page provides English takeaways and further reading; an English voice edition may be added in a later season.

### Can I download the background music separately?

The background track “House·午夜舞池” (ACE-Step 1.5 XL Turbo, MIT) comes from the open Studio batch-01 bundle at [midicn Studio](https://studio.midicn.com/). Reuse is subject to that model's licence card.
