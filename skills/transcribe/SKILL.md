---
description: Work with spoken recordings as text. Use when the user wants what was said in an interview, class, meeting, voice note, podcast or talk; asks for a transcript, subtitles, a summary, quotes or a translation of a recording; or pastes a public audio or video link to transcribe.
---

# Transcripts of spoken recordings

Use the `justtranscribe` MCP tools. They connect to the hosted server at
https://justtranscribe.ai/api/mcp. The first time, Claude Code opens a
browser window to sign in to JustTranscribe (a free account works); no API
key is needed. If the tools are missing, ask the user to run `/mcp` and
authenticate the `justtranscribe` server.

## Recordings already in the user's library

Files the user uploaded at justtranscribe.ai, meeting notes and voice notes
sent to the WhatsApp bot all land in their JustTranscribe library.

1. `list_transcripts` to find the recording (newest first; use
   `sort="completedAt"` for "what finished since I last looked").
2. `get_transcript` with the id. Add `include_segments` when the user needs
   timestamps to quote, and `include_analysis` for the stored summary.
3. `export_transcript` for files: `srt`/`vtt` subtitles, `txt`/`md` prose,
   `csv` one row per segment.

## A public link

When the user pastes a public audio or video link (for example a shared
Google Drive file or a public video page):

1. Call `transcribe_url` with the link. It waits for the result and returns
   the transcript in the same call for short recordings; if it comes back
   still processing, call `get_transcript` with the returned id
   **immediately** rather than ending your turn — that call waits too.
2. Continue as above.

## Rules

- Keep the words exactly as returned: it is a machine transcript and the
  user may be quoting it. Never silently "fix" wording; quote lines with
  their timestamps so the user can check them against the audio.
- Never summarize a recording you have not transcribed.
- Public links only. Private files, pages behind a login and live streams
  cannot be fetched — suggest uploading the file at justtranscribe.ai,
  where it is added to the library. File upload is not available over MCP.
- Free plan: 2 new transcripts every 24 hours and the first 60 minutes of
  each file. Pro (US$4.99 a month) has no daily limit and transcribes whole
  files up to 300 minutes. When a limit is reached, the tool's message says
  so and links to the plan page; pass that on instead of retrying.
- The language is detected automatically (Spanish, English, Portuguese and
  dozens more). Noisy or overlapping speech needs a read-through.
- `delete_transcript` is permanent. Only call it when the user asks.
