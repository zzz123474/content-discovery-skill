---
name: content-discovery
description: >-
  Discover and recommend similar high-quality content based on a user-provided sample.
  Analyzes content characteristics, expands keywords, searches across multiple channels
  (general search engines, domain-specific platforms), and generates structured discovery reports
  with source citations. Supports all content types (articles, AI tools, open-source projects,
  papers, social media). Output as Markdown, PPTX, or PDF.
  Use for: finding similar content, content discovery, recommending related resources,
  finding more content like this, content research, 同款推荐, 内容发现, 找更多类似内容,
  similar content, content recommendation, find more, like this, more of this
---

# Content Discovery Skill

## Purpose

Systematically discover high-quality content similar to a user-provided sample. Given a URL, text excerpt, or description, analyze the content's characteristics, expand search keywords, search across matched channels, and produce a structured discovery report with verified source citations.

## When to Use This Skill

- User provides a URL/text and asks for "similar content", "more like this", "同款", "更多相关"
- User wants to discover related articles, tools, projects, papers, or social media content
- User wants a structured report of recommended content with source links
- User says "find more", "like this", "recommend similar", "内容发现", "找更多"

## Workflow Overview

Execute the following 5 phases sequentially. Present intermediate results at Phase 2 and Phase 4 for user confirmation before proceeding.

```
Phase 1: Analyze → Phase 2: Expand Keywords → Phase 3: Multi-Channel Search → Phase 4: Two-Pass Scan → Phase 5: Report
```

**Quick Mode**: If user provides a topic directly (no sample URL/text), skip Phase 1 and start from Phase 2.

---

## Phase 1: Content Analysis

**Input**: URL, text excerpt, or description provided by user.

**Steps**:

1. **Determine content type and extraction strategy** based on the URL domain:

   | URL Pattern | Platform | Extraction Method |
   |-------------|----------|-------------------|
   | `*.douyin.com/video/*` | 抖音视频 | **Strategy A**: See "Video/Social Content Extraction" below |
   | `*.bilibili.com/video/*` | B站视频 | `web_fetch` (B站页面支持SSR，可直接提取标题、简介、UP主) |
   | `*.youtube.com/watch*` | YouTube | `web_fetch` then parse title/description |
   | `*.xiaohongshu.com/*` | 小红书 | `web_fetch` (部分页面可提取标题和正文) |
   | `*.zhihu.com/*` | 知乎 | `web_fetch` directly |
   | `*.weixin.qq.com/*` | 微信公众号 | `web_fetch` (部分可提取，否则 ask user to paste) |
   | Other URLs | 通用网页 | `web_fetch` directly |
   | User pastes text directly | 纯文本 | Skip extraction, parse directly |

2. **If `web_fetch` fails to extract meaningful content** (e.g., JS-rendered pages like Douyin, some Xiaohongshu pages), apply **Strategy A: Video/Social Content Extraction**:

### Strategy A: Video/Social Content Extraction (Fallback)

When `web_fetch` returns only navigation/framework HTML without actual content:

**Step A1: Ask user for content**
Politely ask the user to provide the video/article content:
> "无法直接读取这个页面的内容（平台限制）。请帮我提供以下信息之一：
> 1. **视频文案/描述文字**（抖音分享按钮 → 复制链接 → 文案区文字）
> 2. **视频的核心观点/主题**（一两句话概括）
> 3. **视频标题**
>
> 有了这些信息我就能精准帮你找同款。"

**Step A2: If user provides text**, proceed to build the content profile directly.

**Step A3: Try supplementary extraction** (optional, in parallel with asking user):
- Use `web_search` with the video ID or URL to find cached/reposted content that contains the video description:
  ```
  web_search: "{video_id}" OR "{partial URL}" site:douyin.com
  web_search: "{博主名}" "{关键词从URL中提取}" 抖音
  ```
- Check if the video has been reposted to platforms that support `web_fetch` (e.g., B站, 微博, 今日头条)

**Step A4: Extract from share text**
If user shares a Douyin link via copy, the clipboard often contains both the URL and the video description text. Parse the description text from the share text if available.

3. After successfully extracting content (via `web_fetch` or user input), build a **6-dimension content profile**:

| Dimension | Description | Example |
|-----------|-------------|---------|
| Topic | Core subject matter | "AI Agent framework comparison" |
| Domain | Industry/field | "AI/ML", "Web Dev", "Productivity" |
| Content Form | Article / Tool / Project / Paper / Social / Video | "Technical blog post" |
| Keywords | 3-5 core terms extracted | "AI agent", "LLM", "framework", "evaluation" |
| Audience | Target reader level | "Intermediate developers" |
| Quality Signals | Author credibility, platform authority, data citations, depth | "Published on official blog, 5000+ words, code examples" |

3. Present the profile to user for confirmation. Ask: "Is this analysis accurate? Any aspects to adjust?"

---

## Phase 2: Keyword Expansion

Based on the content profile, generate **4 groups of search queries** (3-5 queries per group, 12-20 total):

### Group 1: Exact Synonyms
Direct equivalent terms in Chinese and English.
- Example: "AI Agent" → "AI 智能体", "AI代理", "autonomous agent", "AI agent framework"

### Group 2: Related Expansion
Broader/narrower/adjacent terms.
- Example: "AI Agent" → "LLM应用开发", "AI workflow", "function calling", "RAG pipeline"

### Group 3: English Counterparts
English search queries for international sources.
- Example: "best AI agent frameworks 2025", "AI agent comparison review"

### Group 4: Platform-Specific
Queries tailored to specific platforms (using `site:` operator).
- Example: "AI agent site:github.com", "AI框架对比 site:zhihu.com", "AI agent tools site:producthunt.com"

**Present all 4 groups to user. Ask**: "Are these keywords good? Add, remove, or adjust any?"

---

## Phase 3: Multi-Channel Search

Distribute keywords across matched channels based on content type. Use `web_search` with appropriate queries.

### Channel Selection Matrix

| Content Type | General Search | Domain-Specific Platforms (`site:` operator) | AI-Assisted Discovery |
|--------------|---------------|----------------------------------------------|----------------------|
| Technical Article | Default `web_search` | `site:juejin.cn`, `site:zhuanlan.zhihu.com`, `site:medium.com`, `site:dev.to` | Generate related topic queries |
| AI Tool / Product | Default `web_search` | `site:producthunt.com`, `site:github.com/awesome-*` | "alternatives to [tool]", "[category] tools 2025" |
| Open-Source Project | Default `web_search` | `site:github.com` with topic/trending keywords | "similar to [project]", "[language] [category] library" |
| Academic Paper | Default `web_search` | `site:arxiv.org`, `site:semanticscholar.org` | Summarize related research directions |
| Social Media | Default `web_search` | `site:x.com`, `site:xiaohongshu.com`, `site:weibo.com` | Trending topic analysis |
| Video / Course | Default `web_search` | `site:youtube.com`, `site:bilibili.com`, `site:douyin.com` | "[topic] tutorial 2025" |
| Douyin Video | Default `web_search` | Search by博主名 + 关键词 (抖音内容无法用 `site:douyin.com` 精准搜索) | Combine博主名 with topic keywords; search reposts on other platforms |

### Search Execution Strategy

1. **Parallel search**: Execute searches for different keyword groups in parallel when possible.
2. **Use advanced operators**: Combine keywords with `site:`, quotes for exact match, and year filters for recency.
3. **Target result count**: Aim for 20-30 raw results total across all channels.

### Search Operator Reference

```
# Site-specific search
"AI agent framework" site:github.com
"AI框架对比" site:zhihu.com

# Exact phrase match
"best AI agent frameworks 2025"

# Combine operators
AI agent tutorial site:youtube.com 2025
"RAG pipeline" site:medium.com filetype:html
```

---

## Phase 4: Two-Pass Scan

### Pass 1: Lightweight Scan

From all raw search results, extract and present:

| # | Title | Source | URL | Relevance Note |
|---|-------|--------|-----|----------------|
| 1 | ... | GitHub/Medium/... | https://... | Directly matches topic |
| 2 | ... | ... | ... | Adjacent topic |

- Present **20-30 results** in a numbered table.
- Sort by estimated relevance (most relevant first).
- Remove obvious duplicates (same title/domain).

**Ask user**: "Which items interest you? Pick by number (e.g., 1,3,5,8), or say 'top 10' for auto-selection."

### Pass 2: Deep Verification

For user-selected items (typically 5-10):

1. Use `web_fetch` to extract actual page content.
2. Verify:
   - **Accessibility**: Does the URL load correctly?
   - **Quality**: Is the content substantive (not thin/spam)?
   - **Freshness**: Is the content reasonably recent?
   - **Relevance**: Does it truly match the user's interest?
3. Extract a **2-3 sentence summary** for each verified item.
4. Mark any failed verification (broken link, low quality, paywalled).

### Result Table (After Verification)

| # | Title | Source | Quality | Summary | URL |
|---|-------|--------|---------|---------|-----|
| 1 | ... | Medium | ★★★★★ | Brief description of content... | https://... |

---

## Phase 5: Report Generation

### Output Format: Markdown Report

Generate a structured Markdown report with the following template:

```markdown
# Content Discovery Report: [Topic]

> Generated: [Date] | Source Sample: [Original URL or description]
> Keywords: [Key terms used for search]

---

## Summary

[Brief 2-3 sentence overview of what was discovered: how many results found, key themes, top recommendations.]

---

## Discoveries

### [Category 1 - e.g., "Technical Deep-Dives"]

1. **[Title]** ([Source](https://url))
   [2-3 sentence summary with key insights] — [Source Name](https://url)

2. **[Title]** ([Source](https://url))
   [Summary] — [Source Name](https://url)

### [Category 2 - e.g., "Tools & Frameworks"]

1. **[Title]** ([Source](https://url))
   [Summary] — [Source Name](https://url)

---

## Quick Reference

| # | Title | Source | Category | URL |
|---|-------|--------|----------|-----|
| 1 | ... | ... | ... | https://... |

---

## Failed Verification

| Title | URL | Reason |
|-------|-----|--------|
| ... | https://... | 404 / Paywalled / Low quality |

---

## Sources

- [Source 1](https://url)
- [Source 2](https://url)

---

*Discovery session captured at [timestamp]*
```

### Output Options

After generating the Markdown report, ask user:

"Report is ready. How would you like to save it?"
- **Save as Markdown** — Write to local file (e.g., `discovery-[topic]-[date].md`)
- **Export as PPTX** — Invoke the `pptx` skill to convert the report
- **Export as PDF** — Invoke the `pdf` skill to convert the report
- **All of the above** — Save Markdown + generate PPTX/PDF

### Incremental Tracking

If user has run content discovery before, check for existing `DISCOVERY_LOG.md` in the workspace. Append new discoveries to avoid recommending previously seen content. If no log exists, create one with the first discovery session.

---

## Quality Standards

### What to Include
- Content with substantive depth (not listicles or SEO farms)
- Content from credible sources (official blogs, reputable platforms, verified authors)
- Content with unique insights, data, or practical value
- Recently published content (prioritize last 6-12 months, unless classic/evergreen)

### What to Exclude
- Duplicate or near-duplicate content
- Broken links or paywalled content (mark in "Failed Verification" section)
- Thin content (< 500 words with no substantive value)
- Content farms or obviously AI-generated without editorial oversight
- Previously discovered content (check DISCOVERY_LOG.md if exists)

---

## Interaction Protocol

### Starting a Discovery Session

When user triggers the skill, determine the mode:

| User Input | Mode | Starting Phase |
|------------|------|----------------|
| Provides a **regular URL** (article, GitHub, etc.) | Full Mode | Phase 1 (web_fetch) |
| Provides a **video URL** (Douyin, YouTube, Bilibili) | Full Mode | Phase 1 (try web_fetch, fallback to Strategy A) |
| Provides a **video URL + pastes content text** | Full Mode | Phase 1 (skip extraction, parse directly) |
| Says "find more about [topic]" | Quick Mode | Phase 2 |
| Says "similar to this [paste content]" | Full Mode | Phase 1 |

### During Discovery

- At Phase 2: Always present keywords and wait for user confirmation
- At Phase 4 Pass 1: Always present the scan table and wait for user selection
- At Phase 5: Ask user's preferred output format

### Handling User Adjustments

- If user wants to **narrow the scope**: Reduce keyword groups, focus on specific platforms
- If user wants to **broaden the scope**: Add more expansion keywords, include more channels
- If user wants to **change direction**: Restart from Phase 2 with updated keywords
- If user says "not enough results": Try alternative keywords, different platforms, broader queries
