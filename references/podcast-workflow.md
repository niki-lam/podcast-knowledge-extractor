# Podcast Processing Workflow

Detailed 13-step workflow with exact commands. Read this file before executing the podcast processing pipeline.

## Table of Contents
1. [Step 1: Load workflow conventions](#step-1)
2. [Step 2: Deduplication check](#step-2)
3. [Step 3: Platform identification + metadata extraction](#step-3)
4. [Step 4: Audio download + compression](#step-4)
5. [Step 5: Upload + transcribe](#step-5)
6. [Step 6: Error correction + Gate check](#step-6)
7. [Step 7: External research + user context](#step-7)
8. [Step 8: Generate knowledge card](#step-8)
9. [Step 9: English vocabulary extraction (optional)](#step-9)
10. [Step 10: Create Feishu document](#step-10)
11. [Step 11: Write shelf record](#step-11)
12. [Step 12: Preserve existing permissions](#step-12)
13. [Step 13: Return results](#step-13)

---

<a id="step-1"></a>
## Step 1: Load workflow conventions

All conventions ship with the skill — no external manual document is required.

Read the reference files bundled with this skill:
- [`knowledge-card-guide.md`](knowledge-card-guide.md) — knowledge card structure, required sections, and quality checklist
- [`english-vocab-extraction.md`](english-vocab-extraction.md) — vocabulary extraction methodology (used in Step 9)

Key conventions to apply throughout the pipeline:
- Naming: audio files and documents use the episode title + podcast name
- Value rating: A/B/C criteria from the user's local configuration (customizable)
- Knowledge tags: derive from the episode content; keep consistent across episodes
- Shelf record fields must match your Base table schema (configured in the user's local configuration)

---

<a id="step-2"></a>
## Step 2: Deduplication check

Search the Feishu Base shelf for existing records matching the podcast URL.

```bash
# Extract the unique identifier from the URL (e.g., episode ID)
# Search the Base for matching records
lark-cli base +record-search \
  --base-token "<FEISHU_BASE_TOKEN>" \
  --table-id "<FEISHU_TABLE_ID>" \
  --filter 'AND(CurrentValue.[唯一标识] = "<episode-id>")' \
  --as user
```

If a matching record is found:
- Inform the user that this episode has already been processed
- Ask whether to skip or create a separate entry without deleting or overwriting the original
- If skip, return the existing document URL

If no match, proceed to Step 3.

---

<a id="step-3"></a>
## Step 3: Platform identification + metadata extraction

Identify the platform from the URL pattern:

| URL pattern | Platform | Handler |
|-------------|----------|---------|
| `podcasts.apple.com` | Apple Podcasts | `yt-dlp` |
| `open.spotify.com/episode` | Spotify | `yt-dlp` |
| `xiaoyuzhoufm.com` | Xiaoyuzhou | `yt-dlp` |
| `*.rss` or feed URL | RSS feed | `yt-dlp` |

Extract metadata:
```bash
yt-dlp --dump-json "<podcast_url>" 2>/dev/null | python3 -c "
import sys, json
d = json.load(sys.stdin)
print('Title:', d.get('title'))
print('Podcast:', d.get('playlist') or d.get('uploader'))
print('Duration:', d.get('duration'), 'seconds')
print('Upload date:', d.get('upload_date'))
print('Description:', (d.get('description') or '')[:500])
"
```

Record the metadata for use in the shelf record and document title.

---

<a id="step-4"></a>
## Step 4: Audio download + compression

Download the audio:
```bash
yt-dlp -x --audio-format m4a -o "<work_dir>/raw.m4a" "<podcast_url>"
```

Check file size. If > 20MB, compress:
```bash
# Light compression (for files 20MB-100MB)
ffmpeg -i raw.m4a -ac 1 -ar 16000 -b:a 32k -y compressed.mp3

# Heavy compression (for files > 100MB, or if light is still > 20MB)
ffmpeg -i raw.m4a -ac 1 -ar 8000 -b:a 12k -y small.mp3
```

Target: file size under 20MB for reliable Feishu Drive upload. If audio is very long (> 3 hours), the heavy compression is usually necessary.

---

<a id="step-5"></a>
## Step 5: Upload + transcribe

### 5a: Upload to Feishu Drive
```bash
lark-cli drive +upload --file "<compressed_audio_path>" --as user
```
Extract `file_token` from the response.

### 5b: Generate Feishu Minutes
```bash
lark-cli minutes +upload --file-token "<file_token>" --as user
```
Extract `minute_token` from the response.

### 5c: Wait for transcription and extract transcript
```bash
# This is a long-running operation. Wait for completion.
lark-cli minutes +detail \
  --minute-tokens "<minute_token>" \
  --wait-ready \
  --transcript --output-dir "<fresh_local_output_dir>" \
  --as user
```

The transcript will be saved to a local file. Read it to get the full text with speaker identification and timestamps.

**Timeout handling**: Keep the original Minute token. Poll readiness or retrieve the transcript in a fresh directory; never create a duplicate Minute for a retry. Allow up to two retrieval retries within the 60-minute total wait. Stop on quota error `2091008`.

---

<a id="step-6"></a>
## Step 6: Error correction + Gate check

### 6a: Error correction
Review the transcript for:
- Speaker misidentification (e.g., "说话人1" → correct name if identifiable)
- Technical term misspellings (e.g., "GPT4" → "GPT-4", "reinforcement learning" → verify spelling)
- Obvious transcription artifacts (repeated phrases, cut-off sentences)

### 6b: Gate check
Verify:
- [ ] Transcript is complete (not truncated)
- [ ] Word count is reasonable for the audio duration (~100-150 words/minute for Chinese)
- [ ] Speaker identification is present
- [ ] No large gaps or missing sections

**Hard gate**: Stop before creating any knowledge card, Feishu document, or shelf record if the actual timestamped transcript is missing, not ready, empty, or materially incomplete. Never substitute show notes, episode descriptions, or web summaries for the transcript. Read the downloaded file and confirm its timestamps and content cover the actual audio before proceeding. Check the beginning and end of short tests. If the gate fails after the bounded retries, report the remaining blocker and any already-created Minute without writing a card or shelf record.

---

<a id="step-7"></a>
## Step 7: External research + user context

### 7a: External research
Search the web for background information about:
- Podcast guests (name, role, company, previous work)
- Companies mentioned (recent news, funding, products)
- Technical topics discussed (current state, key papers, recent developments)

### 7b: User context (optional)
If `USER_CONTEXT_DOC_IDS` is configured in the user's local configuration, read those Feishu documents to understand:
- The user's knowledge level and interests
- Preferred knowledge card style and depth
- Value judgment criteria personalized to the user

If not configured, skip personalization and use the default value rating criteria from the user's local configuration.

---

<a id="step-8"></a>
## Step 8: Generate knowledge card

Create a structured knowledge card from the transcript. Follow the template in [`knowledge-card-guide.md`](knowledge-card-guide.md).

The knowledge card must include:
1. **Core summary** (2-3 sentences)
2. **Key insights** (bullet points with timestamps)
3. **Technical concepts** (explained with context)
4. **Industry trends** (with supporting evidence from the transcript)
5. **Notable quotes** (direct quotes with speaker attribution)
6. **Categorization** (value rating + knowledge tags)

---

<a id="step-9"></a>
## Step 9: English vocabulary extraction (optional)

If `enable_english_vocab` is true, follow the methodology in [`english-vocab-extraction.md`](english-vocab-extraction.md).

Key requirements:
- Extract ALL English terms mentioned (not just technical jargon)
- Include terms that could have been said in Chinese but were said in English
- Format: "原文提到 '[Chinese context quote]', '[English term]' 在这里的意思是 [explanation]"
- Categorize terms (industry/management, AI/tech, product/company, hardware, academic, names, other)
- Aim for completeness — 50-100+ terms for a typical 1-3 hour podcast

---

<a id="step-10"></a>
## Step 10: Create Feishu document

Combine the knowledge card and English vocabulary module into a single Markdown document.

```bash
# Write content to a file first, then create the document
lark-cli docs +create \
  --doc-format markdown \
  --title "<episode_title> - 知识卡" \
  --content "@./knowledge_card.md" \
  --parent-token "<FEISHU_PARENT_FOLDER_TOKEN>" \
  --as user
```

Extract `document_id` and `url` from the response.

### Markdown escaping
When writing Markdown content for Feishu, escape special characters:
- `*` → `\*` (unless intentional bold/italic)
- `_` → `\_` (unless intentional)
- `[` → `\[` (unless intentional link)
- `\` → `\\` (literal backslash)
- `<` → `\<` (to prevent XML tag interpretation)

Use `@./file.md` for content input to avoid shell escaping issues.

---

<a id="step-11"></a>
## Step 11: Write shelf record

Create a record in the Feishu Base shelf:

```bash
lark-cli base +record-create \
  --base-token "<FEISHU_BASE_TOKEN>" \
  --table-id "<FEISHU_TABLE_ID>" \
  --fields '{
    "单集标题": "<episode_title>",
    "播客节目": "<podcast_name>",
    "平台": "<platform>",
    "链接": "<podcast_url>",
    "唯一标识": "<unique_id>",
    "文档链接": "<document_url>",
    "妙记链接": "<minutes_url>",
    "价值等级": "A",
    "价值领域": ["Technology", "AI"],
    "知识标签": ["tag1", "tag2"],
    "处理日期": <unix_timestamp>,
    "时长": <duration_seconds>
  }' \
  --as user
```

**Note**: Field names must match the Base table schema exactly. Check the table fields before creating the record.

If the instructions do not match your installed version, use the installed CLI's help. Do not overwrite or delete an existing record.

---

<a id="step-12"></a>
## Step 12: Preserve existing permissions

Do not broaden link access, enable external sharing, or change any permissions. Verify the document destination and report any uncertainty about inherited access.

---

<a id="step-13"></a>
## Step 13: Return results

Return the following to the user:
1. **Feishu document URL** — containing the knowledge card and vocabulary module
2. **Feishu Minutes URL** — the transcript with speaker identification
3. **Shelf record** — confirmation that the record has been written to the Base
4. **Summary** — a brief summary of what was processed (episode title, duration, key topics, number of vocabulary terms extracted)

Format the response as a concise summary with links, not a verbose report.
