---
id: "audio-guides/ep-06-studio-workbench"
site: "home"
cat: "HUB"
title: "第六集：在线工作台、本地运行器与第三方 API 怎么选"
title_en: "Episode 6: Online Workbench, Local Runner or Third-Party API?"
summary: "在线工作台、本地运行器与第三方 API 三条路径怎么选。"
summary_en: "Which generation route fits which scenario, and how to run tasks in Studio while keeping records and protecting keys."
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
  - "第六集：在线工作台、本地运行器与第三方 API 怎么选"
  - "AI 音乐实战"
order: 706
sources:
  - "midicn 音频导读原创文字稿（2027-01-01），文字依 CC BY 4.0 许可。"
  - "背景音乐：《像素冒险·启程》 · ACE-Step 1.5 XL Turbo（MIT），midicn Studio batch-01 开放曲目。"
  - "https://huggingface.co/ACE-Music/acestep-v15-xl-turbo"
updated: "2027-01-01"
reviewed_on: "2027-01-01"
next_review: "2027-07-01"
freshness: "current"
source_level: "B"
---

::: zh
三条生成路径各适合什么场景，怎样在 Studio 工作台里按步骤完成任务、保留记录并保护密钥。

```audio
{"src":"assets/audio/guides/ep-06.mp3","title":"第 6 集｜在线工作台、本地运行器与第三方 API 怎么选","title_en":"Episode 6｜Online Workbench, Local Runner or Third-Party API?","credit":"midicn 音频导读 · 离线语音合成 Microsoft Huihui Desktop · 背景音乐《像素冒险·启程》ACE-Step 1.5 XL Turbo（MIT）","credit_en":"midicn Audio Guide · offline TTS Microsoft Huihui Desktop · background music “像素冒险·启程” by ACE-Step 1.5 XL Turbo (MIT)","caption":"时长 3:41 · 普通话导读 · 文字稿与要点见下","caption_en":"3:41 · Mandarin narration · transcript outline and notes below"}
```

## 本集要点

- 在线工作台适合理解流程与试听，本地运行器适合批量与数据留存，第三方 API 适合轻量验证。
- 接本地 Runner 时先测连接、核对模型映射并保留任务编号。
- 第三方密钥只保存在自己的浏览器或本地配置里。
- 工作台是测试版，重要结果要导出并本地备份。

## 本集文字稿

欢迎收听 midicn 音频导读，今天聊工作台。打开 midicn Studio，很多人第一个疑问是：我到底该用在线工作台、本地运行器，还是自己填第三方模型接口？先说结论，这三条路不是互相排斥，而是适合不同阶段。

先看在线工作台。它适合刚起步、想先看看流程的人。你不需要先装环境，在工作台里选主题、看示范管线、试听已有素材，再决定要不要生成自己的版本。它也是学习 work flow 的地方：先看清楚一个主题从主题卡、歌词、模型到质量检查是什么顺序，再自己动手。

第二条是本地运行器。它适合两类人：需要批量生产、或者对数据和成本有要求的创作者。工作台把任务发给本地引擎，提示词、音频和中间文件留在你的机器上。代价是你要先准备显卡环境、模型权重和接口配置。连接时注意几个细节：地址和端口要对，先测一次连接；模型名称要能映射到本机权重文件，同名不同版本要写哈希；结果要能回到任务列表，失败了只重跑失败项。

第三条是第三方模型接口。它适合还没有合适显卡、或者想快速验证选题的人。你在工作台里填入自己的密钥，就可以试听和小批量生成。但请记住三点：第一，密钥只存在你自己的浏览器或本地配置里，不要发给别人，也不要把带密钥的截图发到公开群；第二，第三方模型版本可能随时更新，今天的结果明天不一定能完全复现；第三，服务商的条款和本地权重许可不是同一份文件，商用之前要分别核对。

不管走哪条路，都建议把工作台当成一个记录器，而不是抽奖按钮。每做完一个主题，至少保存：主题卡、歌词或提示词、使用的模型、种子、生成耗时、质量检查结果、许可快照和最终文件。Studio 的本地台账和导出功能就是为这个准备的。浏览器清理或者换电脑之前，先导出你的任务和草稿。

还有一点：工作台目前是测试版，功能还在持续改进，可能出现变动或中断。正式生产时，重要结果要有本地备份，不要只留在浏览器里。

最后用一句话总结三条路：先用在线工作台理解流程，再用第三方接口验证选题，等确认要长期做，转到本地运行器承接批量生产和数据留存。下一集我们聊同题对比，为什么锁住参数比多跑几个模型更重要。感谢收听，我们下集见。

## 延伸阅读

- [AI 音乐工坊 Studio](https://studio.midicn.com/)
- [本地 AI 音乐工作站搭建](https://ai.midicn.com/pillars/local-ai-music-workstation/)
- [音频导读第一季合集](../) · [AI 音乐学习路线](../../hubs/hub-ai-music-roadmap/) · [免费音乐资源清单](../../hubs/hub-free-music-resources/)

## 制作与许可

本集由 midicn 编辑撰写文字稿，使用 Windows 本地离线语音合成（Microsoft Huihui Desktop，普通话）生成旁白，再与开放背景音乐低音量混合。**音频为合成语音，不是真人录音，也不是对任何真实歌手声音的模仿。** 背景音乐《像素冒险·启程》为 midicn Studio batch-01 开放曲目，模型为 ACE-Step 1.5 XL Turbo（MIT License），仅作低音量垫乐；逐曲台账、许可快照与署名要求见 [AI 音乐工坊](https://studio.midicn.com/) 与 [AI 音乐商用许可总览](https://ai.midicn.com/pillars/ai-music-commercial-license/)。本页文字为 midicn 原创，除另有标注外依 CC BY 4.0 许可。

## 常见问题

### 这一集有英文音频吗？

本集音频为普通话，英文页面提供英文要点摘要与延伸阅读；如需英文语音版本，可在后续季度扩展。

### 背景音乐可以单独下载吗？

背景音乐来自 midicn Studio batch-01 开放曲目《像素冒险·启程》（ACE-Step 1.5 XL Turbo，MIT），可在 [AI 音乐工坊](https://studio.midicn.com/) 的开放下载包中按该曲目的许可卡单独获取；用于其他作品时请遵守对应模型许可。

::: en
This episode is narrated in Mandarin. English readers can use the takeaways, episode outline and further reading below; the Chinese page contains the full transcript.

```audio
{"src":"assets/audio/guides/ep-06.mp3","title":"第 6 集｜在线工作台、本地运行器与第三方 API 怎么选","title_en":"Episode 6｜Online Workbench, Local Runner or Third-Party API?","credit":"midicn 音频导读 · 离线语音合成 Microsoft Huihui Desktop · 背景音乐《像素冒险·启程》ACE-Step 1.5 XL Turbo（MIT）","credit_en":"midicn Audio Guide · offline TTS Microsoft Huihui Desktop · background music “像素冒险·启程” by ACE-Step 1.5 XL Turbo (MIT)","caption":"时长 3:41 · 普通话导读 · 文字稿与要点见下","caption_en":"3:41 · Mandarin narration · transcript outline and notes below"}
```

## Key takeaways

- Online workbench for learning, local Runner for batches and data retention, third-party API for light validation.
- Test connection and model mapping before sending jobs.
- Keep API keys in your own browser or local config only.
- The workbench is Beta; export and back up important work.

## Episode summary

Which generation route fits which scenario, and how to run tasks in Studio while keeping records and protecting keys. The episode expands this theme in plain spoken Mandarin with examples and a short checklist, then points readers to the relevant pillar pages. It is designed as a 3–5 minute companion to the written guides in the AI Music and Music Education sites.

## Further reading

- [AI 音乐工坊 Studio](https://studio.midicn.com/)
- [本地 AI 音乐工作站搭建](https://ai.midicn.com/pillars/local-ai-music-workstation/)
- [Season one index](../) · [AI music roadmap](../../hubs/hub-ai-music-roadmap/) · [Free music resources](../../hubs/hub-free-music-resources/)

## Production and licensing

The script was written by the midicn editorial team and voiced with local offline Windows speech synthesis (Microsoft Huihui Desktop, Mandarin), mixed under a low-volume open Studio batch-01 background track “像素冒险·启程” by ACE-Step 1.5 XL Turbo (MIT License). It is synthetic speech, not a human recording or an imitation of any real singer. Original text on this page is CC BY 4.0 unless noted; the background track follows its own model licence.

## FAQ

### Is there an English audio version?

This episode is narrated in Mandarin. The English page provides English takeaways and further reading; an English voice edition may be added in a later season.

### Can I download the background music separately?

The background track “像素冒险·启程” (ACE-Step 1.5 XL Turbo, MIT) comes from the open Studio batch-01 bundle at [midicn Studio](https://studio.midicn.com/). Reuse is subject to that model's licence card.
