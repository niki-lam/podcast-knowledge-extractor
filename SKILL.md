---
name: "podcast-knowledge-extractor"
description: "Extracts structured knowledge from podcast episodes — transcribes audio, generates a knowledge card, and optionally extracts English vocabulary with contextual explanations, then publishes everything to Feishu. Invoke when the user provides a podcast link (Apple Podcasts, Spotify, Xiaoyuzhou, etc.) and wants knowledge extraction, transcription, or vocabulary analysis."
---

# Podcast Knowledge Extractor

## Description

Converts a podcast episode link into a comprehensive knowledge artifact: a Feishu document containing a structured knowledge card, an optional English vocabulary module, a Feishu Minutes transcript, and a shelf record in Feishu Base.

## When to use

**Use this skill when:**
- The user provides a podcast link (Apple Podcasts, Spotify, Xiaoyuzhou, RSS feed, etc.) and wants to extract knowledge
- The user asks to "process this podcast" or "走一遍流程" with a podcast link
- The user wants a podcast transcribed and summarized into a knowledge card
- The user wants English vocabulary extracted from a podcast and explained with original-context quotes

**Do NOT use this skill when:**
- The user only wants a simple transcript without knowledge card or vocabulary analysis
- The user provides a non-podcast audio file (use `lark-minutes` directly instead)
- The user only wants to search or browse existing podcast records in Feishu Base

## Prerequisites

### External tools
- `yt-dlp` — audio download from podcast platforms
- `ffmpeg` — audio compression and format conversion
- `lark-cli` — Feishu CLI for Drive upload, Minutes transcription, document creation, and Base operations (requires the Lark plugin to be installed and authorized)

### Required Feishu resources
The following must be configured before first use. Store them in the skill's config or reference them from a settings file:

| Parameter | Description | Example |
|-----------|-------------|---------|
| `FEISHU_BASE_TOKEN` | Base token for the shelf/bookshelf where records are stored | `<your-base-token>` |
| `FEISHU_TABLE_ID` | Table ID within the Base for shelf records | `<your-table-id>` |
| `FEISHU_PARENT_FOLDER_TOKEN` | (Optional) Parent folder token for created documents | `<your-folder-token>` |
| `USER_CONTEXT_DOC_IDS` | (Optional) List of Feishu document IDs describing your preferences, background, and value-rating criteria. The knowledge card's value judgments will be personalized based on these docs. If omitted, value judgments use the default criteria in config. | `["<doc-id-1>","<doc-id-2>"]` |

### Runtime environment
- **Local**: Required for `yt-dlp` and `ffmpeg` execution
- **Cloud**: Works if the cloud environment has `yt-dlp` and `ffmpeg` pre-installed

## Input / Output

```yaml
Input:
  podcast_url: string          # Podcast episode URL (Apple Podcasts, Spotify, Xiaoyuzhou, etc.)
  enable_english_vocab: boolean # (Optional, default: false) Extract English vocabulary module
  enable_public_sharing: boolean # (Optional, default: false) Set document permission to anyone_readable

Output:
  document_url: string         # Feishu document URL containing knowledge card + vocabulary
  minutes_url: string          # Feishu Minutes transcript URL
  shelf_record_id: string      # Record ID in Feishu Base shelf
  status: string               # "success" | "partial" | "failed"
  errors?: string[]            # Error messages if status is not "success"
```

## Instructions

Execute the following workflow steps in order. For the full detailed workflow with exact commands, see `references/podcast-workflow.md`.

### Step 1: Load workflow conventions
Read `references/podcast-workflow.md` and `references/knowledge-card-guide.md` to load the complete SOP: naming conventions, knowledge card structure, shelf record field mappings, and value rating criteria. These conventions ship with the skill and require no external documents.

### Step 2: Deduplication check
Search the Feishu Base shelf for existing records matching the podcast URL or episode title. If a record already exists, ask the user whether to reprocess or skip.

### Step 3: Platform identification + metadata extraction
Identify the podcast platform from the URL (Apple Podcasts, Spotify, Xiaoyuzhou, RSS). Use `yt-dlp` to extract metadata: episode title, podcast name, duration, release date, and description.

### Step 4: Audio download + compression
Download the audio using `yt-dlp`. If the file exceeds 20MB, compress with `ffmpeg`:
```bash
ffmpeg -i input.m4a -ac 1 -ar 8000 -b:a 12k -y output.mp3
```

### Step 5: Upload + transcribe
Upload the audio to Feishu Drive, then call Feishu Minutes to transcribe. Wait for transcription to complete (may take 10-40 minutes depending on audio length). Extract the transcript text.

### Step 6: Error correction + Gate check
Review the transcript for obvious transcription errors (speaker misidentification, technical term misspellings). Perform a Gate check: verify the transcript is complete, has reasonable word count, and covers the full audio duration.

**Feedback loop**: If the transcript is incomplete or quality is poor, re-request Minutes detail with `--wait-ready` and retry.

### Step 7: External research + user context (optional)
Search for background information about the podcast guests, companies, and topics mentioned. If `USER_CONTEXT_DOC_IDS` is configured, read those Feishu documents to personalize value judgments and relevance scoring. If not configured, apply the default value rating criteria from the config.

### Step 8: Generate knowledge card
Create a structured knowledge card from the transcript. Follow the template in `references/knowledge-card-guide.md`. The card should include: core topic summary, key insights, technical concepts, industry trends, notable quotes, and categorization tags.

### Step 9: English vocabulary extraction (optional)
If `enable_english_vocab` is true, extract all English terms mentioned in the podcast. Follow the methodology in `references/english-vocab-extraction.md`. Each term must include the original Chinese-context quote and an explanation of what the English term means in that context.

### Step 10: Create Feishu document
Create a new Feishu document containing the knowledge card and (if enabled) the English vocabulary module. Use `lark-cli docs +create` with Markdown format.

### Step 11: Write shelf record
Create a record in the Feishu Base shelf with: episode title, podcast name, platform, URL, document link, minutes link, value rating, knowledge tags, and processing date.

### Step 12: Set permissions (optional)
If `enable_public_sharing` is true, set the document's `link_share_entity` to `anyone_readable` and `external_access` to `true`.

### Step 13: Return results
Return the document URL, minutes URL, shelf record ID, and a summary of the processing results to the user.

## Failure strategy

```yaml
On Failure:
  - yt-dlp download fails:
      - Retry once with --no-check-certificates flag
      - If still fails, check if the platform is supported and inform user
  - Audio file too large for Feishu upload (>6GB):
      - Compress with lower bitrate: ffmpeg -i input -ac 1 -ar 8000 -b:a 8k -y output.mp3
      - If still too large, split the audio and transcribe in parts
  - Feishu Minutes transcription timeout:
      - Check status every 5 minutes, up to 60 minutes total
      - If timeout, retry minutes +detail with --wait-ready
      - If still fails, inform user and provide the uploaded file for manual transcription
  - lark-cli authentication error:
      - Use RequestAuthorization to re-authorize the Feishu connector
      - Retry the failed operation
  - Feishu Base record creation fails:
      - Check table schema and field names match the Base configuration
      - If --filter flag is not supported, use --record-id approach or direct insert
```

## Configuration

Create a `config.json` in the skill directory (or use environment variables) to store workspace-specific settings:

```json
{
  "feishu_base_token": "<your-base-token>",
  "feishu_table_id": "<your-table-id>",
  "feishu_parent_folder_token": "<your-parent-folder-token>",
  "user_context_doc_ids": [],
  "default_enable_english_vocab": false,
  "default_enable_public_sharing": false,
  "value_rating_criteria": {
    "A": "高价值：深度技术内容、独家信息、可复用的方法论",
    "B": "中价值：有参考价值但信息密度一般",
    "C": "低价值：信息冗余或已在其他渠道广泛传播"
  }
}
```

## References

- [`references/podcast-workflow.md`](references/podcast-workflow.md) — Detailed 13-step workflow with exact commands and parameter examples
- [`references/knowledge-card-guide.md`](references/knowledge-card-guide.md) — Knowledge card generation template and best practices
- [`references/english-vocab-extraction.md`](references/english-vocab-extraction.md) — English vocabulary extraction methodology and format specification
