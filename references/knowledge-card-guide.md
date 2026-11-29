# Knowledge Card Generation Guide

Template and best practices for generating structured knowledge cards from podcast transcripts.

## Table of Contents
1. [Card structure](#card-structure)
2. [Section-by-section guide](#sections)
3. [Quality checklist](#quality-checklist)
4. [Example output](#example)

---

<a id="card-structure"></a>
## Card structure

The knowledge card follows this structure:

```markdown
# [Episode Title]

## 基本信息
- 播客节目: [podcast name]
- 单集标题: [episode title]
- 嘉宾: [guest names]
- 时长: [duration]
- 价值等级: [A/B/C]
- 价值领域: [tag1, tag2, ...]

## 核心摘要
[2-3 sentence summary of the entire episode]

## 关键洞察
[5-10 bullet points, each with a timestamp reference]

## 技术概念解析
[Detailed explanation of key technical concepts mentioned]

## 行业趋势
[Industry trends discussed, with supporting evidence from the transcript]

## 组织与管理
[Organational and management insights, if applicable]

## 精彩原话
[3-5 direct quotes with speaker attribution and timestamp]

## 知识标签
[tag1] [tag2] [tag3] ...
```

---

<a id="sections"></a>
## Section-by-section guide

### 核心摘要
- 2-3 sentences capturing the essence of the episode
- Focus on the main argument, not just the topic
- Do not list every subtopic — synthesize

### 关键洞察
- 5-10 bullet points
- Each point should be a self-contained insight, not a transcript summary
- Include approximate timestamp: `[~15min]`, `[~45min]`, etc.
- Prioritize non-obvious insights over well-known facts
- Each insight should be actionable or thought-provoking

### 技术概念解析
- Explain technical concepts mentioned in the podcast
- Provide context: why is this concept relevant to the discussion?
- Use the transcript's own framing, not external definitions
- Group related concepts together
- Example: If the podcast discusses "reinforcement learning" and "reward signal" together, explain them as a group

### 行业趋势
- Identify trends mentioned or implied in the discussion
- Support each trend with specific quotes or arguments from the transcript
- Note any predictions or forecasts made by the guests
- Distinguish between facts (what is happening now) and opinions (what the guest thinks will happen)

### 精彩原话
- Select 3-5 memorable quotes
- Include speaker name and approximate timestamp
- Choose quotes that are insightful, controversial, or uniquely expressed
- Keep quotes under 3 sentences each
- Format: `> "[quote text]" — [Speaker Name] [~XXmin]`

### 知识标签
- 5-10 tags categorizing the episode content
- Tags should be reusable across episodes for consistent categorization
- Mix broad categories (e.g., "AI", "创业") with specific topics (e.g., "RLHF", "model scaling")

---

<a id="quality-checklist"></a>
## Quality checklist

Before finalizing the knowledge card, verify:

- [ ] Core summary is 2-3 sentences, not a bullet list
- [ ] Key insights are non-obvious and actionable
- [ ] Technical concepts are explained with context, not just defined
- [ ] Industry trends have supporting evidence from the transcript
- [ ] Quotes are verbatim from the transcript (check spelling)
- [ ] Knowledge tags are consistent with previously used tags
- [ ] Value rating is justified (A = deep technical content / exclusive info / reusable methodology)
- [ ] No sensitive personal information is included
- [ ] Card length is appropriate (typically 800-2000 words)

---

<a id="example"></a>
## Example output (abbreviated)

```markdown
# 对姚顺宇的4小时访谈：在Anthropic和Gemini炼模型

## 基本信息
- 播客节目: 张小瑾Jùn｜商业访谈录
- 嘉宾: 姚顺宇（前Anthropic/Gemini研究员）
- 时长: 3小时50分钟
- 价值等级: A（高价值）
- 价值领域: Technology HOT / AI能力

## 核心摘要
姚顺宇分享了在Anthropic和Gemini从事模型训练的一线经验，涵盖pre-training与post-training的区别、
reinforcement learning在模型能力提升中的关键作用，以及对AI行业竞争格局的判断。

## 关键洞察
- [~15min] Pre-training和post-training的分工：pre-training决定模型的天花板，post-training决定模型能多大程度接近这个天花板
- [~45min] Coding能力爆发的原因：不仅是模型变强，更是因为coding任务有明确的reward signal（测试通过/不通过）
- [~90min] 行业的"英雄主义已经过去"：单靠一个天才研究员无法推动模型进步，需要系统化的工程能力
...
```
