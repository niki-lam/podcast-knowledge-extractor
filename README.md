# Podcast Knowledge Extractor / 播客知识转化器

把一个播客单集链接变成结构化知识资产：飞书妙记逐字稿 + 结构化知识卡 + 可选英文词汇模块 + 飞书书架记录。

## 功能

- **音频转录**：yt-dlp 下载音频 → ffmpeg 压缩 → 飞书云空间上传 → 飞书妙记转录（带时间戳）
- **知识卡**：结构化提炼核心观点、关键洞察、技术概念、行业趋势、金句，标注信息来源
- **英文词汇模块（可选）**：提取播客中出现的英文术语，附原文语境引用和语境化解释
- **书架归档**：写入飞书多维表格，支持去重检查、价值评级（A/B/C）、知识标签
- **个性化（可选）**：配置自己的背景文档后，价值判断按你的关注领域定制

## 安装

将本文件夹放到你的 Agent skills 目录，例如：

```bash
# Claude Code / Trae
~/.claude/skills/podcast-knowledge-extractor
```

## 使用前配置

1. 安装依赖工具：`yt-dlp`、`ffmpeg`、`lark-cli`（并完成飞书授权）
2. 复制 `config.json` 并填入你自己的飞书资源标识：
   - `feishu_base_token`：书架多维表格 token
   - `feishu_table_id`：书架数据表 ID
   - `feishu_parent_folder_token`：（可选）文档存放文件夹
   - `user_context_doc_ids`：（可选）你的个人背景文档，用于个性化价值判断

## 使用

直接向 Agent 发送播客链接即可（Apple Podcasts / Spotify / 小宇宙 / RSS）：

```
处理这期播客：https://podcasts.apple.com/...
```

可选参数：
- `enable_english_vocab: true` — 开启英文词汇模块
- `enable_public_sharing: true` — 生成的文档设为公开可读

## 平台兼容性

购买/安装后可在 WorkBuddy、豆包工作、Codex、Claude Code 等 Agent 平台使用（Skill 为本地明文文件，各平台自动识别）。

## 反馈与支持

- 问题与建议：请在 GitHub Issues 提交：https://github.com/niki-lam/podcast-knowledge-extractor/issues
- 使用反馈问卷：https://ccny5lcmuq96.feishu.cn/share/base/shrcnSodDxFw0IGhjgL8iKEyb0d

## 许可

本 Skill 内容为作者的工作流经验沉淀。买断后仅限个人使用，请勿二次分发。
