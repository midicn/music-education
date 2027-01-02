---
id: search
site: home
cat: SEARCH
title: 站内检索
title_en: Search
summary: 在全部知识站里按标题、摘要与别名查找条目。
summary_en: Search every knowledge site by title, summary and alias.
level: page
tags: [检索, 搜索]
tags_en: [search]
alias: [搜索, 检索, search]
order: 2
sources:
  - 索引由构建脚本从各站 front-matter 生成，不收录曲目库数据
  - 站内条目与公开链接复核（2026-12-31）：本页关联的已发布条目与站内导航，可作为范围与互证依据，可在对应站点核对。
updated: 2027-01-02
reviewed_on: 2026-12-18
next_review: 2027-06-16
freshness: current
source_level: B
content_type: article
---

::: zh
输入一个词或一句话，检索 7 个知识站的标题、摘要与别名；可按内容类型和分站筛选。结果直接跳到条目页，不收录派生视图页。

<form class="v3-quiz" data-search data-index="../search-index.json">
  <label class="v3-opt" for="q"><input id="q" type="search" name="q" data-zh-label="搜索站内内容" data-en-label="Search this site" aria-label="搜索站内内容" placeholder="例如：属七和弦、巴洛克、压缩器、Suno" autocomplete="off" style="flex:1;border:0;background:transparent;color:inherit;font:inherit;padding:.4rem"></label>
  <p class="kb-search-filters">
    <label>类型 <select data-search-type aria-label="按内容类型筛选"><option value="">全部类型</option><option value="article">长文</option><option value="entry">词条</option><option value="howto">教程</option><option value="path">路线</option><option value="lab">实验</option><option value="lesson">课程</option><option value="reference">参考</option><option value="guide">导览</option></select></label>
    <label>分站 <select data-search-site aria-label="按分站筛选"><option value="">全部分站</option><option value="home">首页</option><option value="gloss">词典</option><option value="hist">音乐史</option><option value="theo">乐理</option><option value="inst">乐器</option><option value="prod">音频制作</option><option value="ai">AI 做音乐</option></select></label>
  </p>
  <p><button class="v6-btn primary" type="submit">检索</button></p>
</form>

<ul class="kb-list" data-search-results aria-live="polite"></ul>

## 问答式检索（本地 RAG · Beta）

用一句完整的问题检索 7 个知识站的正文，系统抽取最相关的原文句子并列出依据条目。索引与检索都在浏览器本地完成，**不调用在线大模型或云 API**；回答只是原文摘录，不是生成式结论，请以引用链接为准。

<form class="v3-quiz" id="rag-form">
  <label class="v3-opt" for="rag-q"><input id="rag-q" type="search" name="rag_q" aria-label="输入问题" placeholder="例如：为什么八度听起来像同一个音？" autocomplete="off" style="flex:1;border:0;background:transparent;color:inherit;font:inherit;padding:.4rem"></label>
  <p><button class="v6-btn primary" id="rag-btn" type="submit">回答</button></p>
</form>

<div id="rag-out" aria-live="polite"></div>

## 检索不到时

- 换更短的关键词，或换成英文别名（如 `counterpoint`）。
- 词典站按术语组织，概念类问题优先在那里找。
- 工具与模型档案在「音频与音乐制作」和「AI 做音乐」两站。

站内对照：[学习路径](../paths/index/)、[拆歌实验室](../labs/index/)、[AI 音乐工坊](https://ai.midicn.com/studio/)。
:::

::: en
Type a word or a short phrase to search titles, summaries and aliases across the seven knowledge sites; filter by content type and site. Results link straight to the entry page and exclude derived view pages.

<form class="v3-quiz" data-search data-index="../search-index.json">
  <label class="v3-opt" for="q-en"><input id="q-en" type="search" name="q" placeholder="e.g. dominant seventh, baroque, compressor, Suno" autocomplete="off" style="flex:1;border:0;background:transparent;color:inherit;font:inherit;padding:.4rem"></label>
  <p class="kb-search-filters">
    <label>Type <select data-search-type aria-label="Filter by content type"><option value="">All types</option><option value="article">Long-form</option><option value="entry">Entry</option><option value="howto">Tutorial</option><option value="path">Route</option><option value="lab">Lab</option><option value="lesson">Lesson</option><option value="reference">Reference</option><option value="guide">Guide</option></select></label>
    <label>Site <select data-search-site aria-label="Filter by site"><option value="">All sites</option><option value="home">Home</option><option value="gloss">Glossary</option><option value="hist">History</option><option value="theo">Theory</option><option value="inst">Instruments</option><option value="prod">Production</option><option value="ai">AI Music</option></select></label>
  </p>
  <p><button class="v6-btn primary" type="submit">Search</button></p>
</form>

<ul class="kb-list" data-search-results aria-live="polite"></ul>

## Question search (local RAG · Beta)

The question box above also runs a local extractive search over the full text of the seven knowledge sites and quotes the best-matching passage with source links. The index and search run entirely in the browser; no online LLM or cloud API is called, and the quoted passage is not a generated conclusion.

## When nothing matches

- Use a shorter word, or try the other language's term.
- Concept questions are usually answered best on the glossary site.
- Tool and model profiles live on the production and AI sites.
:::
