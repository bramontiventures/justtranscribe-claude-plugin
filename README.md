# JustTranscribe plugin for Claude

Bring your spoken recordings into Claude as text: interviews, classes,
meetings, voice notes and talks, transcribed with timestamps and speaker
labels in 59 languages.

Claude can read, search, quote and export the transcripts in your
JustTranscribe library (recordings you added on the website, meeting notes,
voice notes sent to the WhatsApp bot), or transcribe a public audio or
video recording you share. Then it can summarize, translate or export
subtitles (SRT, VTT, TXT, Markdown, CSV).

The plugin connects to the hosted JustTranscribe server. Nothing runs on
your computer. The first time you use it, Claude asks you to sign in to
JustTranscribe; a free account works.

## Consent

The plugin never records audio or joins calls; it only works with
recordings you already have. Transcribe only recordings you have the right
to use. When a recording includes other people (an interview, a class, a
meeting), they must know they are being recorded and transcribed: tell
them before you record, as the law where you are may require.

## What's included

- The justtranscribe server, hosted by JustTranscribe, with these tools:
  transcribe_url, get_transcript, list_transcripts, export_transcript,
  delete_transcript and get_account.
- A transcribe skill that tells Claude how to use them: find a recording
  in your library, read or quote it, export it, or transcribe a public
  recording.

## Plans

Free: 2 new transcripts every 24 hours and the first 60 minutes of each
recording. Pro (4.99 US dollars a month): no daily limit, whole recordings up to
300 minutes.

## Contact

JustTranscribe, hello at justtranscribe dot ai

## License

MIT
