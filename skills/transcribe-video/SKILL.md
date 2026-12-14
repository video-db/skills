---
name: transcribe-video
description: Transcribe a YouTube video, video or audio file to text. Use when the user wants the transcript of a YouTube video, podcast, interview, lecture or call recording, as plain text, with timestamps, with each speaker labelled, as an SRT or VTT file, or translated into another language. Burning subtitles into the video is video-subtitles; a summary or key points is video-summarizer. Works on YouTube links, public URLs, audio files and media already in the user's VideoDB account.
---

# Transcribe a video or audio file

## Before you start

- **VideoDB tools present** (names such as `generate_transcript`, `get_transcript`, `upload_media`): use them. Do not install anything and do not ask for an API key.
- **No VideoDB tools in Claude chat**: reply only "VideoDB isn't connected yet. Open Settings → Connectors, find VideoDB, click Connect and log in (free, no card). Then send this request again."
- **No VideoDB tools in Claude Code**: run `/videodb:setup`, then continue.

Talk about what the user gets, not how. Say "transcribe", never "index". One line of status at a time, then the result.

Long jobs (upload, transcription, translation) return `status: processing` with an `output_url`. Poll it with the tool the reply names until `done`. Several `processing` replies in a row are normal. Never start the same job twice.

## Steps

1. **Find the media.** Call `search_videos_by_title` first and reuse the `m-` id if the video is already there. For a YouTube link or public URL, call `upload_media(url)`; add `media_type="audio"` for an audio file. For a file on the user's computer or attached to the chat, call `get_upload_link`, send its reply as written, and continue when the user pastes back the IDs.
2. **Transcribe.** Call `generate_transcript(media_id)`. Add `language_code` when you know the speech is not English. Media that already has a transcript answers `done` at once.
3. **Read it.** Call `get_transcript(media_id, timestamped=true, segmenter="sentence")`. Timestamped output stops at 2000 segments, so read a long recording in windows with `start` and `end` (for example 20 minutes at a time) and join them in order.
4. **Shape it the way the user asked.**
   - Plain text: join the sentences into paragraphs. Keep the speaker's words; fix nothing but obvious spacing.
   - Timestamps: one line per sentence, `[mm:ss] text` (`[h:mm:ss]` past an hour).
   - SRT or VTT: one cue per sentence, numbered from 1, times as `00:01:02,500 --> 00:01:05,100` (VTT uses a dot and starts with `WEBVTT`). Write it to a file when you can write files; otherwise give it in one code block.
   - Speakers: `generate_transcript` does not label speakers. Run `understand_video(video_id, analyzers=[{"type": "spoken_words", "config": {"speaker_labels": true}}])`, poll `get_understanding` until the analyzer is `done`, then read its words with `get_analyzer_output` and start a new line at each change of speaker ("Speaker 1", "Speaker 2"). Use names only when the speakers say them.
   - Another language: `translate_transcript(video_id, language="Spanish")`. It works on videos only and returns timestamped segments. For an audio file, translate the text yourself and say so.
5. **Deliver.** Give the transcript in the format asked. For a recording longer than about 30 minutes, put the full text in a file or a collapsed block, and lead with its length and one line on what it covers.

## Do not

- Do not summarise or rewrite when the user asked for a transcript. If they want a summary, follow video-summarizer.
- Do not fill gaps. If a stretch is inaudible or the transcript is empty, say so.
