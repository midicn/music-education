---
id: "audio-guides/ep-02-commercial-license"
site: "home"
cat: "HUB"
title: "第二集：AI 音乐商用许可，MIT 与社区许可差在哪"
title_en: "Episode 2: AI Music Commercial Licences — MIT versus Community Licences"
summary: "四个本地模型商用条件：MIT、署名、营收门槛与服务条款。"
summary_en: "An audio guide to commercial conditions for four local models: unconditional use, revenue thresholds, visible attribution and service licensing."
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
  - "第二集：AI 音乐商用许可，MIT 与社区许可差在哪"
  - "AI 音乐实战"
order: 702
sources:
  - "midicn 音频导读原创文字稿（2027-01-01），文字依 CC BY 4.0 许可。"
  - "背景音乐：《雨夜书房·Lo-fi 学习》 · ACE-Step 1.5 XL Turbo（MIT），midicn Studio batch-01 开放曲目。"
  - "https://huggingface.co/ACE-Music/acestep-v15-xl-turbo"
updated: "2027-01-01"
reviewed_on: "2027-01-01"
next_review: "2027-07-01"
freshness: "current"
source_level: "B"
---

::: zh
用一条音频讲清四个本地模型的商用条件：哪些无条件，哪些有营收门槛，哪些要求界面署名或服务化授权。

```audio
{"src":"assets/audio/guides/ep-02.mp3","title":"第 2 集｜AI 音乐商用许可，MIT 与社区许可差在哪","title_en":"Episode 2｜AI Music Commercial Licences — MIT versus Community Licences","credit":"midicn 音频导读 · 离线语音合成 Microsoft Huihui Desktop · 背景音乐《雨夜书房·Lo-fi 学习》ACE-Step 1.5 XL Turbo（MIT）","credit_en":"midicn Audio Guide · offline TTS Microsoft Huihui Desktop · background music “雨夜书房·Lo-fi 学习” by ACE-Step 1.5 XL Turbo (MIT)","caption":"时长 4:17 · 普通话导读 · 文字稿与要点见下","caption_en":"4:17 · Mandarin narration · transcript outline and notes below"}
```

## 本集要点

- MIT（ACE-Step 1.5 XL Turbo）商用无营收门槛，分发权重时保留声明。
- MiniMax Music 3：界面显著展示名称，2,000 万美元营收线，托管服务需防滥用。
- ACE Music V1 Flash INT8：50 万美元通知线，对外音乐生成服务需另行授权。
- Stable Audio 3 Medium Base：100 万美元营收线，须注册并展示 Powered by Stability AI。

## 本集文字稿

欢迎收听 midicn 音频导读，今天继续 AI 音乐实战系列。上一集我们说，用途决定许可风险。这一集就把四个常用本地模型的商用许可讲清楚。先声明一句：这是一般性整理，不构成法律意见，正式交付前一定要打开模型卡里的许可原文核对。

先记住结论：这四个模型都允许商用，但没有一个是无条件、无限制、不需要署名的公共领域素材。它们大致分三条路线。

第一条是 MIT 许可，代表是 ACE-Step 1.5 XL Turbo。MIT 的好处是清楚：商用不设营收门槛，也没有额外的服务化限制。你分发模型权重或者衍生模型时，保留版权和许可声明就行。对独立创作者和小团队来说，它是最省心的起点。不过许可只说明作者允许你使用，不等于你的输出自动获得独占版权，也不代表不会和别人的生成结果相似。

第二条是带条件的社区许可，先看 MiniMax Music 3。它允许商用，但如果你的产品或界面向别人展示它生成的内容，要显著展示模型名称 MiniMax-Music3。你以及关联方的年收入超过两千万美元时，要事先取得书面授权；如果对外提供托管生成服务，还要有防止违规使用的技术和管理措施。自己做歌通常压力不大，真正要评估的是规模化对外服务。

第三条还是社区许可，但条件不一样的是 ACE Music V1 Flash INT8。它的营收线是五十万美元：首次超过要在三十天内通知，并按条款安排后续授权。更严格的是服务化条款：只要你的产品主要目的就是按提示词或歌词生成音乐，不管收入多少，都要另外取得书面授权。当然，把能力嵌进游戏、视频编辑器，或者纯人工按单交付成品，可能落在例外里。它还明确禁止模仿真实歌手的声音。别把“社区许可”四个字当成同一套规则。

最后是 Stable Audio 3 Medium Base。个人以及关联方年收入低于一百万美元可以免费商用，但要在 Stability 的社区许可页面注册；超过一百万美元就要申请企业授权。对外展示时，要写 Powered by Stability AI，并附上许可副本和 NOTICE 文本。

除了营收和产品形态，还有两件事要做好。第一是可见署名：不要只把署名藏在仓库的说明文件里，要放到用户能看到的发布页或产品界面。第二是 AI 披露：建议明确写上作品含 AI 生成内容，并经过人工筛选和后期处理。

最后给你一份发布前的简短清单：记录模型全名、版本、权重哈希、种子和提示词；保存许可快照；核对收入档位和产品形态；检查有没有模仿真人声音；不要用输出训练基础模型；补齐署名和 AI 披露。把这六件事做完，再点发布。

下一集我们聊歌词，为什么有些歌听起来旋律很好，但字幕一对就发现漏了好几句。感谢收听，我们下集见。

## 延伸阅读

- [AI 音乐商用许可总览](https://ai.midicn.com/pillars/ai-music-commercial-license/)
- [许可与使用边界](https://ai.midicn.com/studio/license-and-use/)
- [音频导读第一季合集](../) · [AI 音乐学习路线](../../hubs/hub-ai-music-roadmap/) · [免费音乐资源清单](../../hubs/hub-free-music-resources/)

## 制作与许可

本集由 midicn 编辑撰写文字稿，使用 Windows 本地离线语音合成（Microsoft Huihui Desktop，普通话）生成旁白，再与开放背景音乐低音量混合。**音频为合成语音，不是真人录音，也不是对任何真实歌手声音的模仿。** 背景音乐《雨夜书房·Lo-fi 学习》为 midicn Studio batch-01 开放曲目，模型为 ACE-Step 1.5 XL Turbo（MIT License），仅作低音量垫乐；逐曲台账、许可快照与署名要求见 [AI 音乐工坊](https://studio.midicn.com/) 与 [AI 音乐商用许可总览](https://ai.midicn.com/pillars/ai-music-commercial-license/)。本页文字为 midicn 原创，除另有标注外依 CC BY 4.0 许可。

## 常见问题

### 这一集有英文音频吗？

本集音频为普通话，英文页面提供英文要点摘要与延伸阅读；如需英文语音版本，可在后续季度扩展。

### 背景音乐可以单独下载吗？

背景音乐来自 midicn Studio batch-01 开放曲目《雨夜书房·Lo-fi 学习》（ACE-Step 1.5 XL Turbo，MIT），可在 [AI 音乐工坊](https://studio.midicn.com/) 的开放下载包中按该曲目的许可卡单独获取；用于其他作品时请遵守对应模型许可。

::: en
This episode is narrated in Mandarin. English readers can use the takeaways, episode outline and further reading below; the Chinese page contains the full transcript.

```audio
{"src":"assets/audio/guides/ep-02.mp3","title":"第 2 集｜AI 音乐商用许可，MIT 与社区许可差在哪","title_en":"Episode 2｜AI Music Commercial Licences — MIT versus Community Licences","credit":"midicn 音频导读 · 离线语音合成 Microsoft Huihui Desktop · 背景音乐《雨夜书房·Lo-fi 学习》ACE-Step 1.5 XL Turbo（MIT）","credit_en":"midicn Audio Guide · offline TTS Microsoft Huihui Desktop · background music “雨夜书房·Lo-fi 学习” by ACE-Step 1.5 XL Turbo (MIT)","caption":"时长 4:17 · 普通话导读 · 文字稿与要点见下","caption_en":"4:17 · Mandarin narration · transcript outline and notes below"}
```

## Key takeaways

- MIT (ACE-Step 1.5 XL Turbo) has no revenue threshold; keep notices when redistributing.
- MiniMax Music 3: display the name, USD 20M revenue line, safeguards for hosted services.
- ACE Music V1 Flash INT8: USD 500K notice line; separate licence for music-generation services.
- Stable Audio 3 Medium Base: USD 1M revenue line, registration and “Powered by Stability AI”.

## Episode summary

An audio guide to commercial conditions for four local models: unconditional use, revenue thresholds, visible attribution and service licensing. The episode expands this theme in plain spoken Mandarin with examples and a short checklist, then points readers to the relevant pillar pages. It is designed as a 3–5 minute companion to the written guides in the AI Music and Music Education sites.

## Further reading

- [AI 音乐商用许可总览](https://ai.midicn.com/pillars/ai-music-commercial-license/)
- [许可与使用边界](https://ai.midicn.com/studio/license-and-use/)
- [Season one index](../) · [AI music roadmap](../../hubs/hub-ai-music-roadmap/) · [Free music resources](../../hubs/hub-free-music-resources/)

## Production and licensing

The script was written by the midicn editorial team and voiced with local offline Windows speech synthesis (Microsoft Huihui Desktop, Mandarin), mixed under a low-volume open Studio batch-01 background track “雨夜书房·Lo-fi 学习” by ACE-Step 1.5 XL Turbo (MIT License). It is synthetic speech, not a human recording or an imitation of any real singer. Original text on this page is CC BY 4.0 unless noted; the background track follows its own model licence.

## FAQ

### Is there an English audio version?

This episode is narrated in Mandarin. The English page provides English takeaways and further reading; an English voice edition may be added in a later season.

### Can I download the background music separately?

The background track “雨夜书房·Lo-fi 学习” (ACE-Step 1.5 XL Turbo, MIT) comes from the open Studio batch-01 bundle at [midicn Studio](https://studio.midicn.com/). Reuse is subject to that model's licence card.
