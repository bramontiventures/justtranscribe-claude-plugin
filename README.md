# JustTranscribe plugin for Claude Code

Bring your spoken recordings into Claude Code as text: interviews, classes,
meetings, voice notes and talks, transcribed with timestamps and speaker labels
in 59 languages. Read, search, quote and export the transcripts in your
JustTranscribe library (files you uploaded, meeting notes, WhatsApp voice notes),
or transcribe a public audio or video link. Then summarize, translate or export
subtitles (SRT, VTT, TXT, Markdown, CSV).

This plugin connects Claude Code to the hosted JustTranscribe MCP server
(`https://justtranscribe.ai/api/mcp`). Nothing runs on your computer. The first
time you use it, Claude Code opens a browser window to sign in to JustTranscribe
with OAuth; a free account works and there is no API key to paste.

## Install

Install the plugin from the Claude Code plugin directory, then run `/mcp`,
choose `justtranscribe` and sign in. To add only the server by hand:

```
claude mcp add --transport http justtranscribe https://justtranscribe.ai/api/mcp
```

## What's included

- The `justtranscribe` MCP server (remote, OAuth): `transcribe_url`,
  `get_transcript`, `list_transcripts`, `export_transcript`,
  `delete_transcript`, `get_account`.
- A `transcribe` skill that tells Claude how to use them: find a recording in
  your library, read or quote it, export it, or transcribe a public link.

## Plans

Free: 2 new transcripts every 24 hours and the first 60 minutes of each file.
Pro (US$4.99 a month): no daily limit, whole files up to 300 minutes.
See https://justtranscribe.ai/pricing.

## Links

- Product: https://justtranscribe.ai
- MCP setup for other clients: https://justtranscribe.ai/mcp
- Local (stdio) server and npm package: https://github.com/bramontiventures/justtranscribe-mcp
- Contact: hello@justtranscribe.ai

## License

MIT
