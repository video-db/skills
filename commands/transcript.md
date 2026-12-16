---
description: Get the transcript of a video or audio file. Usage - /videodb:transcript <YouTube link, URL or m- id> [timestamps | speakers | srt | vtt | "translate to Spanish"]
argument-hint: "<video or audio> [format or language]"
---

Transcribe the media by following the `transcribe-video` skill, using the VideoDB connector tools.

Input: $ARGUMENTS

- Default: the transcript as plain text with sentence timestamps.
- "speakers": label each speaker (video only).
- "srt" or "vtt": return the subtitle text in that format.
- "translate to <language>": the translated transcript.

Reuse an existing transcript before starting a new one, and reply with the text in chat unless the user asked for a file.
