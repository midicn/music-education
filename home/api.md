---
id: "api"
site: "home"
cat: "META"
title: "开放数据只读 API：术语表、知识索引、学习路径、MIDI 元数据与播客 RSS"
title_en: "Read-Only Open Data API: Glossary, Knowledge Index, Learning Paths, MIDI Metadata and Podcast RSS"
summary: "开放数据 API v1：知识索引、术语表、学习路径、MIDI 元数据与 RSS。"
summary_en: "The midicn read-only Open Data API v1: knowledge index, glossary, learning paths, MIDI metadata, audio guides and podcast RSS."
level: "page"
tags:
  - "开放数据"
  - "API"
  - "知识索引"
  - "播客RSS"
  - "AI音乐"
tags_en:
  - "open data"
  - "API"
  - "knowledge index"
  - "podcast RSS"
  - "AI music"
alias:
  - "midicn API"
  - "midicn 开放数据 API"
  - "只读 API"
  - "开放数据"
order: 698
sources:
  - "midicn 开放数据只读 API v1（2027-01-01），各端点由站内已发布内容与 Studio 许可台账在构建时汇总生成。"
updated: 2027-01-02
reviewed_on: "2027-01-01"
next_review: "2027-07-01"
freshness: "current"
source_level: "B"
content_type: article
---

::: zh
midicn 开放数据只读 API（v1，**Beta**）把所有知识站条目的标题、摘要、标签与链接，以及音乐术语表、学习路径、MIDI 作品元数据、20 集音频导读和本地 AI 音乐模型许可快照，整理成**无需密钥、无需登录的静态 JSON**。它适合做学习工具、术语悬浮提示、内容检索、模型许可核对和播客订阅，不提供写入、账户或付费接口。想先听一遍？从 [音频导读](../audio-guides/) 总目录开始；想系统学习，沿 [AI 音乐学习路线](https://ai.midicn.com/hubs/hub-ai-music-roadmap/) 阅读。

> **服务等级说明**：当前为 Beta 版只读接口，字段可能在不通知的情况下增加，但会保持向后兼容；如需稳定字段请以每个端点的 `schema` 版本号为准。所有数据在站点构建时生成，更新日期见各端点 `updated` 字段。

## 端点总览

所有端点都位于 `https://midicn.com/api/v1/`，目录页 `index.json` 列出当前可用端点与实时条数。下表是 v1 稳定端点：

| 端点 | 内容 | 主要字段 | 许可与来源 |
|---|---|---|---|
| `index.json` | API 目录与许可说明 | `endpoints`、`license`、`auth`、`version` | midicn 自有整理，CC BY 4.0 |
| `knowledge-index.json` | 各知识站全部条目的索引 | `id`、`site`、`kind`、`title`、`summary`、`tags`、`alias`、`updated`、`url` | 站内自有文字，CC BY 4.0 |
| `glossary.json` | 音乐词典词条 | `term`、`definition`、`aliases`、`tags`、`url` | 站内自有整理，CC BY 4.0 |
| `learning-paths.json` | 学习路径 | `title`、`summary`、`tags`、`order`、`url` | 站内自有整理，CC BY 4.0 |
| `midi-works.json` | MIDI 曲库作品—版本视图 | `composer`、`work_key`、`versions[]`、`work_count`、`version_count` | 元数据视图；逐文件数据以 lib.midicn.com 为准 |
| `audio-guides.json` | 20 集音频导读 | `number`、`slug`、`title`、`duration_s`、`audio_url`、`page_url`、背景音乐署名 | 文字稿原创 CC BY 4.0；背景音乐按各模型许可 |
| `model-licenses.json` | 本地 AI 音乐模型许可快照 | `name`、`license`、`short`、`commercial_use`、`revenue_threshold`、`conditions`、`source_url` | 索引性快照，不构成法律意见 |
| `podcast.xml` | 站内播客 RSS | 20 个 `<item>`，含时长、摘要与音频地址 | RSS 2.0 + iTunes 命名空间 |

## 快速开始

不需要 API Key，直接 GET 即可。下面的命令行示例获取术语表并保存到本地：

```
curl -L https://midicn.com/api/v1/glossary.json -o glossary.json
```

在网页脚本里可以用 `fetch` 读取：

```
const res = await fetch('https://midicn.com/api/v1/learning-paths.json');
const data = await res.json();
console.log(data.count, data.paths[0]);
```

该 API 托管在 GitHub Pages 静态站点上，文件本身可公开访问。浏览器跨域读取时是否带 CORS 响应头，取决于托管平台实际返回；如需从自己的服务端抓取，请使用后端请求，不要假设浏览器一定能跨域。播客客户端可以直接订阅 `https://midicn.com/podcast.xml`。

## 字段说明与典型用法

### knowledge-index.json

一次返回全部知识站条目的轻量索引，不包含正文。每条记录除中英文标题与摘要外，还带 `site`（所属子站）、`kind`（栏目分类）、`tags` 与 `alias`（搜索别名），适合做站内搜索、相关阅读推荐或学习仪表盘。正文请通过 `url` 或 `url_en` 回到对应页面。

### glossary.json 与 learning-paths.json

术语表来自音乐词典，每条包括中英文术语、单句释义、别名与链接，适合做文章里的术语悬浮提示；学习路径按 `order` 排序，给出路径标题、摘要、标签与页面链接，适合做新手导航或课程编排。两者都是纯只读数组，可以整份缓存。

### midi-works.json 与 audio-guides.json

`midi-works.json` 提供作品—版本元数据：作曲家、作品键和版本列表（版本 ID、演奏者、专辑、标题）。它不打包 MIDI 文件本身，逐文件、逐音符与音色数据仍通过 lib.midicn.com 的公开数据文件获取。`audio-guides.json` 给出 20 集音频导读的时长、音频直链、页面地址和背景音乐署名信息（页面地址与音频直链按 AI 音乐、乐理、音乐史、制作分站给出）；播客客户端请优先订阅 `podcast.xml`。

### model-licenses.json

许可快照从 midicn Studio 的模型台账派生，列出模型名称、许可简称、是否允许商用、营收门槛、服务条款、署名要求、条件摘要与官方来源。它是**便于检索的索引**，不构成法律意见；发布或商用前请以模型官方许可原文为准，并核对页面更新日期。

## 数据来源与更新

- **知识索引**：构建时扫描各知识站的 Markdown 条目 front matter，不手工维护副本。
- **术语、路径与音频**：分别来自音乐词典、home 站 `paths/` 目录与 `audio-guides/episodes.json`；音频目录在主站汇总，每集页面与音频文件归所属分站，地址按内容哈希定位。
- **MIDI 作品视图**：来自 lib.midicn.com 当前构建使用的作品数据文件。
- **模型许可**：来自 Studio 的 `licenses.json`，与网站许可页保持同一口径。

## 许可、引用与使用边界

- **自有元数据**：除另有标注外，本 API 的索引、术语释义与路径摘要依 **CC BY 4.0** 许可，可复制、改编与再分发，需注明来源。
- **第三方材料**：站内引用的第三方曲目、音色、录音与模型许可按各自来源许可执行；本 API 不改变这些许可，也不授予任何第三方材料的额外权利。
- **不授予训练权**：本 API 及返回数据不授予模型训练权。批量抓取用于训练、转售或以本服务名义提供竞争性 API，需另行取得书面许可。
- **推荐引用格式**：`midicn 开放数据只读 API（v1，2027-01-01），https://midicn.com/api/`。
- **错误处理**：静态 JSON 端点没有服务端错误码；如果请求返回 404，请先读取 `index.json` 确认端点名称是否变更。

## 常见问题

### 调用 API 需要申请 Key 或注册账号吗？

不需要。v1 是公开只读静态接口，没有鉴权、配额或账户体系；高频调用请自行缓存，并在客户端做好退避，不要给站点造成压力。

### 为什么模型许可快照不能代替官方许可？

许可是法律文本，可能随时更新；快照只摘录关键条件，方便做初步筛选。正式商用、对外提供服务或达到营收门槛前，应打开每条记录的 `source_url` 核对官方原文，并保留当时的版本或日期。

### API 数据多久更新一次？

每次站点构建时重新生成，各端点的 `updated` 字段给出该次构建日期。知识条目更新后，索引、术语表和音频列表会在下一次构建同步，不需要单独维护。
:::

::: en
The midicn read-only Open Data API (v1, **Beta**) packages titles, summaries, tags and links across the knowledge sites, plus the music glossary, learning paths, MIDI work metadata, twenty audio guides and local AI-music model licence snapshots as **keyless, login-free static JSON**. It suits learning tools, glossary hover cards, content search, licence checks and podcast subscription. It has no write, account or billing endpoints. Start with the [audio guide index](../audio-guides/), then follow the [AI music roadmap](https://ai.midicn.com/hubs/hub-ai-music-roadmap/).

> **Status**: this is a Beta read-only surface. Fields may be added without notice but remain backward compatible; pin integrations to each endpoint's `schema` version. Data is generated at build time and each response carries an `updated` date.

## Endpoint overview

All endpoints live under `https://midicn.com/api/v1/`; `index.json` lists the live endpoints and counts.

| Endpoint | Content | Key fields | Licence and source |
|---|---|---|---|
| `index.json` | API index and licence notes | `endpoints`, `license`, `auth`, `version` | midicn original, CC BY 4.0 |
| `knowledge-index.json` | Index of all knowledge entries | `id`, `site`, `kind`, `title`, `summary`, `tags`, `alias`, `updated`, `url` | Original site text, CC BY 4.0 |
| `glossary.json` | Music glossary terms | `term`, `definition`, `aliases`, `tags`, `url` | Original curation, CC BY 4.0 |
| `learning-paths.json` | Curated learning paths | `title`, `summary`, `tags`, `order`, `url` | Original curation, CC BY 4.0 |
| `midi-works.json` | MIDI work–version view | `composer`, `work_key`, `versions[]`, counts | Metadata view; per-file data at lib.midicn.com |
| `audio-guides.json` | Twenty audio-guide episodes | `number`, `slug`, `title`, `duration_s`, `audio_url`, `page_url`, music credits | Scripts CC BY 4.0; music per model licence |
| `model-licenses.json` | Local AI-music model licence snapshot | `name`, `license`, `short`, `commercial_use`, `revenue_threshold`, `conditions`, `source_url` | Index only, not legal advice |
| `podcast.xml` | Podcast RSS | Twenty `<item>` entries with duration, summary and audio | RSS 2.0 plus iTunes namespace |

## Quick start

No API key is required; simply GET an endpoint:

```
curl -L https://midicn.com/api/v1/glossary.json -o glossary.json
```

```
const res = await fetch('https://midicn.com/api/v1/learning-paths.json');
const data = await res.json();
console.log(data.count, data.paths[0]);
```

The API is hosted on a static GitHub Pages site, so the files are public. Browser cross-origin reads depend on the actual response headers; use a server-side request when you need guaranteed access. Podcast clients can subscribe directly to `https://midicn.com/podcast.xml`.

## Fields and typical use

`knowledge-index.json` is a lightweight catalogue across all knowledge sites, with bilingual titles and summaries, site, kind, tags and aliases; it excludes article bodies. Use `url` or `url_en` to open the page. `glossary.json` and `learning-paths.json` are small, cacheable arrays for glossary tooltips and beginner navigation. `midi-works.json` describes works and versions but does not bundle MIDI files. `audio-guides.json` provides durations, direct audio links and credits for twenty episodes. `model-licenses.json` is a searchable snapshot derived from the Studio ledger, with commercial-use flags, revenue thresholds, service clauses, attribution and source URLs; always verify the official licence before commercial use.

## Provenance and updates

The knowledge index is scanned from Markdown front matter at build time. Terms, paths and audio come from the glossary, home `paths/` and `audio-guides/episodes.json`, with audio URLs addressed by content hash. MIDI work data comes from the data file used by lib.midicn.com, and licence snapshots come from Studio's `licenses.json`.

## Licence, citation and boundaries

Original metadata, definitions and summaries are **CC BY 4.0** with attribution. Third-party recordings, instruments, tracks and model licences remain under their own terms. The API grants **no model-training rights**; bulk scraping for training, resale or a competing API requires written permission. Suggested citation: `midicn Open Data API (v1, 2027-01-01), https://midicn.com/api/`.

## FAQ

### Do I need a key or account?

No. v1 is public, read-only static JSON with no authentication or quota. Cache responses and use backoff for high-volume use.

### Can the licence snapshot replace the official licence?

No. It is a summary for triage. Before commercial release or reaching a revenue threshold, open each `source_url` and check the official text.

### How often is data refreshed?

Every site build. The `updated` field records the build date; indexes, glossary and audio lists stay in sync automatically.
:::
