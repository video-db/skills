---
description: Summarize or analyze a video. Usage - /videodb:summarize <YouTube link, URL or m- id> [key points | chapters | action items | "scene by scene" | "editing breakdown"]
argument-hint: "<video or audio> [what kind of summary]"
---

Summarize the recording by following the `video-summarizer` skill, using the VideoDB connector tools.

Input: $ARGUMENTS

- Default: a short summary that leads with the outcome, then the key points with their start times.
- "chapters" or "action items": that format, with timestamps.
- "scene by scene", "on-screen text" or "editing breakdown": use the visual analysis as well as the speech, and organize the answer under what was asked.

Reuse an existing transcript or analysis before starting new processing. Say which part of the recording the summary covers if it is not all of it.
