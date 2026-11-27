---
description: Transcribe a public video or audio link into timestamped text, then summarize, translate, quote or export subtitles. Use when the user pastes a YouTube, TikTok, Instagram, Facebook, Pinterest or Google Drive link and wants what was said, or asks for a transcript, subtitles or a summary of a recording.
---

# Transcribe a video or audio link

Use the `justtranscribe` MCP tools. They connect to the hosted server at
https://justtranscribe.ai/api/mcp. The first time, Claude Code opens a
browser window to sign in to JustTranscribe (a free account works); no API
key is needed. If the tools are missing, ask the user to run `/mcp` and
authenticate the `justtranscribe` server.

## How to do it

1. Call `transcribe_url` with the link. It waits for the result and returns
   the transcript in the same call for short videos; if it comes back still
   processing, call `get_transcript` with the returned id **immediately**
   rather than ending your turn — that call waits too.
2. Present the transcript. Keep the words exactly as returned: it is a
   machine transcript and the user may be quoting it. Never silently
   "fix" wording.
3. Offer the obvious next steps only when they help: a summary, key
   moments, a translation, or subtitles via `export_transcript`
   (`srt`/`vtt` for subtitles, `txt`/`md` for prose, `csv` per segment).

## Facts to be honest about

- Public links only. Private videos, videos behind a login and live streams
  cannot be fetched — say so and suggest uploading the file at
  justtranscribe.ai instead. File upload is not available over MCP.
- Free plan: 2 new transcripts every 24 hours and the first 60 minutes of
  each file. Pro (US$4.99 a month) has no daily limit and transcribes whole
  files up to 300 minutes. When a limit is reached, the tool's message says
  so and links to the plan page; pass that on instead of retrying.
- The language is detected automatically (Spanish, English, Portuguese and
  dozens more). Transcripts of clear audio are close to final; noisy or
  overlapping speech needs a read-through — treat it as a working draft.
- `delete_transcript` is permanent. Only call it when the user asks.
- A video with no audio track cannot be transcribed; the tool says so.

## Useful patterns

- "What did they say about X?" → transcribe, then quote the line with its
  timestamp so the user can verify it against the audio.
- "Subtitle this" → transcribe, then `export_transcript` with `srt`.
- "Summarize this video" → transcribe, then summarize from the text; never
  summarize a video you have not transcribed.
