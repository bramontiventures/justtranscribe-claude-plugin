---
description: Work with spoken recordings as text. Use when the user wants what was said in an interview, class, meeting, voice note, podcast or talk, or asks for a transcript, subtitles, a summary, quotes or a translation of a recording.
---

# Transcripts of spoken recordings

Use the justtranscribe tools. The first time, Claude asks the user to sign
in to JustTranscribe; a free account works.

## Recordings already in the user's library

Recordings the user added on the JustTranscribe website, meeting notes and
voice notes sent to the JustTranscribe WhatsApp bot are all in their
library.

1. Call list_transcripts to find the recording, newest first. Sort by
   completedAt for "what finished since I last looked".
2. Call get_transcript with its id. Ask for segments when the user needs
   timestamps to quote, and for the analysis when they want the stored
   summary.
3. Call export_transcript for subtitles (srt or vtt), prose (txt or md) or
   one row per segment (csv).

## A public recording

When the user shares the address of a public audio or video recording,
call transcribe_url with it. It waits for the result and usually returns
the transcript in the same call; if it is still processing, call
get_transcript with the returned id right away instead of ending your
turn, because that call waits too. Then continue as above.

## Rules

- The tools never record audio or join calls; they only work with
  recordings the user already has. If the user wants to transcribe a
  recording of other people and it is not clear those people knew they
  were being recorded, remind the user that the people in it must be told
  they are being recorded and transcribed, and do not help hide that.
- Keep the words exactly as returned. It is a machine transcript and the
  user may be quoting it, so never silently change the wording. Quote
  lines with their timestamps so the user can check them.
- Never summarize a recording you have not transcribed.
- Only public recordings can be transcribed from an address. Private
  files, pages that need a login and live streams cannot; suggest adding
  the recording on the JustTranscribe website instead, where it joins the
  library.
- Free plan: 2 new transcripts every 24 hours and the first 60 minutes of
  each recording. Pro (4.99 US dollars a month) has no daily limit and transcribes
  whole recordings up to 300 minutes. When a limit is reached the tool's
  message says so; pass it on instead of retrying.
- The language is detected automatically (Spanish, English, Portuguese and
  dozens more). Noisy or overlapping speech needs a read-through.
- delete_transcript is permanent. Only call it when the user asks.
