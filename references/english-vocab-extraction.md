# English Vocabulary Extraction Methodology

Comprehensive guide for extracting and explaining English terms mentioned in Chinese-language podcasts.

## Table of Contents
1. [Extraction principles](#principles)
2. [What to extract](#what-to-extract)
3. [Format specification](#format)
4. [Categorization](#categorization)
5. [Quality checklist](#quality-checklist)
6. [Example output](#example)

---

<a id="principles"></a>
## Extraction principles

**Exhaustive extraction**: Aim for completeness. A typical 1-3 hour Chinese podcast that discusses technology, business, or academic topics will contain 50-100+ English terms. Extract ALL of them, not just the "important" ones.

**Context over definition**: For each term, the explanation must reference the specific context in which it was used. Do not provide generic dictionary definitions. The user wants to understand "what did the speaker mean when they said this word HERE."

**Original-language quotes**: When quoting the original context, use the exact words from the transcript (including any Chinese text surrounding the English term). This is critical for the user to locate the term in the full transcript.

---

<a id="what-to-extract"></a>
## What to extract

### Must extract
- Technical terms said in English (e.g., "benchmark", "reward signal", "RL", "SFT")
- Management/industry terms that could have been Chinese but were said in English (e.g., "make bet", "top down", "scope", "impact", "OKR")
- Product or company names (e.g., "Cursor", "Midjourney", "ChatGPT")
- Hardware/infrastructure terms (e.g., "GPU", "TPU", "NVlink", "pod")
- Academic/research methodology terms (e.g., "postdoc", "ablation", "trivial", "blue sky")
- Person names and organization names (e.g., "Andrej Karpathy", "DeepMind")
- Common English expressions used in conversation (e.g., "fun to talk", "reliable", "not even wrong")

### Do NOT extract
- Common English words that are part of standard Chinese internet slang and have fully integrated Chinese equivalents (e.g., "app" when used as "App", "VIP")
- Brand names that are universally known and have no Chinese equivalent (e.g., "Google", "YouTube") — unless the speaker specifically discusses the name's meaning
- Numerical values or units (e.g., "100K", "50ms")

### Edge cases
- If a term is used multiple times, extract it once but note the different contexts if the meaning shifts
- If a term is embedded in a longer English phrase, extract the phrase (e.g., "make a bet on" not just "bet")
- If the speaker code-switches (mixes Chinese and English mid-sentence), quote the full mixed sentence as context

---

<a id="format"></a>
## Format specification

Each vocabulary entry must follow this format:

```markdown
### [English Term]

原文提到"[exact quote from transcript including surrounding Chinese context]"，"[English Term]" 在这里面是 [explanation] 的意思。

- **中文释义**: [brief Chinese explanation]
- **语境**: [why the speaker used English here instead of Chinese]
```

### Format rules
1. The quote must be **verbatim** from the transcript — do not paraphrase
2. The quote should include enough surrounding Chinese text for the user to understand the context
3. The explanation should be specific to THIS usage, not a dictionary definition
4. If the term has multiple meanings, explain only the meaning relevant to this context
5. Keep quotes under 50 characters when possible; use `...` for truncation if the original is too long

### Explanation style
- Write the explanation as if explaining to a Chinese-speaking professional who may not be familiar with the English term
- Focus on: what does this term mean in this specific context? why did the speaker choose English over Chinese?
- For technical terms: explain the concept, not just translate
- For management terms: explain the nuance that the English term carries vs. the Chinese equivalent
- For names: brief identification (role, company, notable work)

---

<a id="categorization"></a>
## Categorization

Group extracted terms into these categories (create subcategories if needed):

| Category | Description | Example terms |
|----------|-------------|---------------|
| 行业与组织管理 | Industry, management, organizational concepts | make bet, top down, bottom up, OKR, scope, impact, stakeholder |
| AI技术与模型训练 | AI/ML technical terms | benchmark, reasoning, reward signal, RL, SFT, scaling law, distillation, pre-training, post-training, alignment, hallucination |
| 产品与公司 | Product names, company names | Chatbot, Cursor, Midjourney, ChatGPT, GitHub Copilot |
| 硬件与基础设施 | Hardware, infrastructure, deployment | TPU, GPU, NVlink, pod, torus, bandwidth, latency |
| 学术与研究方法 | Academic terms, research methodology | postdoc, ablation, trivial, blue sky, empirical, baseline |
| 人名与机构名 | People and organizations | Andrej Karpathy, Noam Shazeer, Sergey Brin, DeepMind, OpenAI |
| 其他高频表达 | Common expressions, adjectives, phrases | fun to talk, reliable, not even wrong, make sense, by design |

---

<a id="quality-checklist"></a>
## Quality checklist

Before finalizing the vocabulary module, verify:

- [ ] All English terms have been extracted (re-read transcript to check for missed terms)
- [ ] Each entry follows the exact format: "原文提到'...', '[term]' 在这里面是 [...] 的意思"
- [ ] Quotes are verbatim from the transcript
- [ ] Explanations are context-specific, not generic dictionary definitions
- [ ] Terms are properly categorized
- [ ] No duplicate entries (same term in same context)
- [ ] Total count is reasonable (50-100+ for a typical tech/business podcast)
- [ ] The module is appended to the knowledge card in the Feishu document

---

<a id="example"></a>
## Example output (abbreviated)

```markdown
# 英文词汇全量解析

## 行业与组织管理类

### make bet

原文提到"我们在这个方向上 make a bet"，"make bet" 在这里面是下注、押注的意思，指在某个技术方向或商业决策上投入大量资源，带有赌一把的意味。在商业语境中，"make a bet" 比中文"押注"更强调一种战略性的选择，暗示团队对这个方向有信心但也承担风险。

- **中文释义**: 押注、下注
- **语境**: 讨论公司在技术路线上的战略选择

### top down / bottom up

原文提到"一种是 top down 的方式，另一种是 bottom up"，"top down" 和 "bottom up" 在这里面分别指自上而下和自下而上的组织管理或决策方式。top down 指由领导层制定方向后层层传达执行，bottom up 指由一线团队发现问题并向上推动。

- **中文释义**: 自上而下 / 自下而上
- **语境**: 讨论组织管理和决策模式

## AI技术与模型训练类

### benchmark

原文提到"我们在 benchmark 上的表现提升了"，"benchmark" 在这里面是基准测试的意思，指用于衡量模型能力的标准化测试集。AI 行业用 benchmark 来比较不同模型在同一任务上的表现差异。

- **中文释义**: 基准测试、标准评测
- **语境**: 讨论模型性能评估

### reward signal

原文提到"coding 任务有一个很清晰的 reward signal"，"reward signal" 在这里面是奖励信号的意思，指强化学习中用来告诉模型"做对了"或"做错了"的反馈信号。在 coding 任务中，测试通过或不通过就是一个天然的 reward signal。

- **中文释义**: 奖励信号
- **语境**: 解释为什么 coding 能力提升快
```
