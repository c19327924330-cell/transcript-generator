# Transcript Generator — Free Audio, Video & Media URL to Text

[![Live App](https://img.shields.io/badge/Live%20App-transcriptgenerator.app-c2410c?style=flat-square)](https://transcriptgenerator.app/)

**[TranscriptGenerator.app](https://transcriptgenerator.app/)** is a fast, browser-based transcription and subtitle workspace powered by **Whisper Large v3 Turbo** and **Cloudflare Workers**. Core transcription works immediately with **no mandatory sign-up** and **zero permanent file storage**.

## Key Capabilities

- **3 Input Modes**: Upload local audio/video (MP3, WAV, M4A, MP4, MOV, OGG, FLAC, WebM up to 25 MB), record directly from your browser microphone, or paste public URLs from **YouTube, TikTok, Instagram Reels, X (Twitter), Facebook, and direct podcast MP3 links**.
- **99+ Spoken Languages**: Auto-detection or manual language selection across English, Chinese, Japanese, Korean, Spanish, French, German, Portuguese, and 90+ more.
- **Full Post-Transcription Workspace**:
  - Paragraph **Reflow** (`Original`, `15s`, `30s`, `1m`, `5m`)
  - Inline click-to-edit text with synced audio playback
  - **Search & Replace All** (`Ctrl+F` / `Cmd+F`)
  - Built-in **AI Chat** and 6 one-click **AI Insights** (Summary, Highlights, Study Guide, Q&A, Blog Draft, Social Copy)
- **7 Export Formats**: Plain `TXT`, `Markdown (.md)`, `Word (.doc)`, Printable `PDF`, `CSV`, `SubRip (.srt)`, and `WebVTT (.vtt)`.

## Dedicated Task Tools

| Tool | Best For |
| --- | --- |
| [Transcript Generator (Main Workspace)](https://transcriptgenerator.app/) | All-in-one audio, video, mic, and link transcription |
| [YouTube Transcript Generator](https://transcriptgenerator.app/youtube-transcript-generator) | Public YouTube videos & Shorts to timestamped text and SRT |
| [TikTok Transcript Generator](https://transcriptgenerator.app/tiktok-transcript-generator) | Spoken scripts, hook breakdowns & CapCut SRT captions |
| [Instagram Transcript Generator](https://transcriptgenerator.app/instagram-transcript-generator) | Public Reels & video posts to editable text |
| [Podcast Transcript Generator](https://transcriptgenerator.app/podcast-transcript-generator) | Episode MP3/M4A files or direct links to Markdown show notes |
| [Free Subtitle Generator (SRT & VTT)](https://transcriptgenerator.app/srt-subtitle-generator) | Timed captions for YouTube Studio, Premiere Pro, CapCut & DaVinci Resolve |
| [MP3 to PDF Converter](https://transcriptgenerator.app/mp3-to-pdf) | Clean, watermark-free printable PDF transcripts |
| [Transcription Accuracy Test (WER)](https://transcriptgenerator.app/transcription-accuracy-test) | Local browser Word Error Rate & diff benchmark tool |

## Architecture & Privacy

- **Zero permanent storage**: Files stream over encrypted HTTPS through a stateless Cloudflare Worker solely for immediate transcription and are not permanently retained.
- **Transparent limits**: Local/direct files are capped at **25 MB** (~25–52 minutes of standard MP3 speech) to match upstream Whisper Large v3 Turbo single-request limits.
- **Documentation for AI Agents**: [`llms.txt`](https://transcriptgenerator.app/llms.txt)
