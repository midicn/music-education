---
id: "hubs/hub-rights-clearance"
site: "home"
cat: "HUB"
title: "商用授权与署名自查"
title_en: "Commercial Rights and Credit Self-Check"
summary: "把模型权重、训练与输出条款、采样、人声同意和平台分发逐项写进一张核对表。"
summary_en: "Put model weights, training and output terms, samples, voice consent and platform rules on one checklist instead of trusting hearsay about commercial use."
level: "page"
tags:
  - "任务枢纽"
  - "商用授权与署名自查"
  - "路径"
tags_en:
  - "hub"
  - "Commercial Rights and Credit Self-Check"
  - "path"
alias:
  - "商用授权与署名自查"
  - "Commercial Rights and Credit Self-Check"
order: 880
sources:
  - "midicn 站内任务路径与分站条目（2027-01-02 编排）"
  - "各链接页面的公开内容与许可说明（2027-01-02 核对）"
updated: 2027-01-02
reviewed_on: 2027-01-02
next_review: 2027-07-01
freshness: current
source_level: B
content_type: "path"
---

::: zh
“能商用吗”很少是一个是或否的答案。它通常取决于你用的模型版本、权重许可、是否商用套餐、训练数据条款、输出归属、有没有真人声克隆，以及最终发到哪个平台。把这些问题写在一张表上，比在论坛里问十次可靠。

```image
{"src": "assets/images/plan-hub-rights-clearance-zh.svg", "alt": "「商用授权与署名自查」的三个阶段", "caption": "任务路线图：商用授权与署名自查从准备到交付的三个阶段。", "credit": "midicn 原创示意图 · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## 先定交付物

- 一张授权核对表：项目名、用途（商业 / 非商业）、发布日期；
- 每个模型的：全名、版本、权重许可链接、输出条款链接、核对日期；
- 每个采样的：来源、授权方式、是否需署名、是否需付版税；
- 人声与肖像同意记录（如使用克隆或真人录制），以及最终署名 / 披露文本。

## 路线

### 1. 把模型层拆开看

先读 [AI 音乐商用许可总览](https://ai.midicn.com/pillars/ai-music-commercial-license/) 和 [第 13 课：授权地图](https://ai.midicn.com/lab-l13-licence-map/)，分清“代码许可”“权重许可”“服务条款”是三层不同的文件。用 [模型许可兼容矩阵](https://ai.midicn.com/model-license-compatibility/) 查多模型混用时的冲突，再按 [模型卡怎么读](https://ai.midicn.com/model-cards/) 找到具体版本号；[2026-12 本地模型横评](https://ai.midicn.com/local-music-model-bench-2026-12/) 里的许可列只代表核对当天，不替代原件。第二集 [MIT 与社区许可差在哪](https://ai.midicn.com/audio-guides/ep-02-commercial-license/) 适合通勤时先建立框架。

### 2. 素材层：采样、封面和软件

采样翻做参考 [嘻哈采样与授权](https://hist.midicn.com/hip-hop-sampling-clearance/) 与 home 的 [采样 Flip 场景](../../scene-sample-flip/)；使用别人母带时看 [母带使用权许可](https://prod.midicn.com/master-use-license/)，区分 master use 与词曲同步许可。字体、预设、封面图与模型权重一样都要单独登记，不要把“软件能打开”当作“能商用”。

### 3. 人声与真人权利

使用真人录音或声音克隆时，留下书面同意：用途、期限、地域、是否允许 AI 训练或二次合成。声音克隆工具和平台条款要单独截图存档；涉及未成年人或不熟悉授权的合作者，宁可不做，也不要事后补口头同意。

### 4. 平台分发与披露

不同平台对 AI 生成内容、参考曲风、封面与简介的标注要求不同。发布前查平台最新帮助页，把“含 AI 生成内容”的披露写进简介或元数据；商业发行时确认发行商是否接受该模型输出。需要生成新素材时，可以在 [Studio 工作台](https://studio.midicn.com/) 用自填 API 或本地模型运行，并导出本次使用的模型、参数与日期留档——工作台不替你承担版权判断，但能让台账有据可查。

## 可以直接用的验收清单

- 每个模型都能点到许可原文，且记录了版本和核对日期。
- 没有任何一项写“绝对可商用”“零风险”；只写“按当前许可条件下的可用范围”。
- 采样、真人声、字体、封面各自的授权链能连到人。
- 发布页有 AI 披露或署名，格式符合目标平台当日要求。
- 如果任一环节拿不准，先停用该素材，换成来源清晰的替代，并记录更换原因。

## 继续走

要把授权写进制作流程，连回 [做一首中文歌](../hub-chinese-song/) 与 [从 MIDI 到成品](../hub-midi-to-finish/)；想理解采样史，读 [嘻哈采样与授权](https://hist.midicn.com/hip-hop-sampling-clearance/)；遇到具体合同条款，请咨询执业律师或专业发行顾问。
:::

::: en
“Can I use it commercially?” is rarely yes or no. The answer depends on the model version, weight licence, paid tier, training-data terms, output ownership, whether a real voice was cloned, and where you publish. One written table is worth more than ten forum answers.

```image
{"src": "assets/images/plan-hub-rights-clearance-en.svg", "alt": "Three layers of a rights check", "caption": "Task map: model, material and release layers.", "credit": "midicn original diagram · CC BY 4.0", "width": 1200, "height": 500, "loading": "lazy"}
```

## Deliverables

- A rights sheet: project, intended use (commercial / non-commercial), release date;
- per model: full name, version, weight licence link, output terms link, date checked;
- per sample: source, licence type, attribution required, royalties due;
- voice and likeness consent records where cloning or real performers are involved, plus final credit or disclosure text.

## Route

### 1. Separate the layers of a model licence

Read the [AI music commercial licensing overview](https://ai.midicn.com/en/pillars/ai-music-commercial-license/) and [Lesson 13: the licence map](https://ai.midicn.com/en/lab-l13-licence-map/), which separate code licences, weight licences and service terms. Check mixed-model use against the [model licence compatibility matrix](https://ai.midicn.com/en/model-license-compatibility/), find the exact version using [how to read a model card](https://ai.midicn.com/en/model-cards/); the licence column in the [December 2026 local model comparison](https://ai.midicn.com/en/local-music-model-bench-2026-12/) reflects the check date, not the primary document. [Episode 2: MIT versus community licences](https://ai.midicn.com/en/audio-guides/ep-02-commercial-license/) is a useful primer.

### 2. Material layer: samples, covers and software

For sample flips see [hip-hop sampling and clearance](https://hist.midicn.com/en/hip-hop-sampling-clearance/) and the home-site [sample flip scene](../../scene-sample-flip/); for other people's masters read [master use licence](https://prod.midicn.com/en/master-use-license/), which is distinct from the composition sync licence. Fonts, presets and cover art need the same registration as model weights; "the software opens it" is not a licence.

### 3. Voices and people

For real recordings or voice cloning, keep written consent: purpose, term, territory, whether AI training or resynthesis is allowed. Screenshot the cloning tool's terms and store them with the consent; if a collaborator is a minor or does not understand the licence, stop rather than fixing consent later.

### 4. Platform distribution and disclosure

Platforms differ on AI-content labels, style references, covers and descriptions. Check the current help page before publishing and put an AI disclosure in the description or metadata; for commercial distribution confirm the distributor accepts outputs from that model. When generating new material in the [Studio workbench](https://studio.midicn.com/) with your own API or local model, export the model, parameters and date so the record exists. The workbench does not decide copyright for you.

## Acceptance checklist

- Every model links to the primary licence and records version plus check date.
- Nothing says "unconditionally commercial" or "zero risk"; only use within current licence conditions.
- Samples, voices, fonts and covers each trace back to a person or licence.
- The release page carries AI disclosure or credit matching that platform's rules on release day.
- If any item is unclear, remove that asset, substitute a clean source and log why.

## Go further

Embed this in production with [make a Chinese song](../hub-chinese-song/) and [from MIDI to finished track](../hub-midi-to-finish/); for sampling history read [hip-hop sampling and clearance](https://hist.midicn.com/en/hip-hop-sampling-clearance/); for contract terms consult a licensed lawyer or music distributor.
:::
