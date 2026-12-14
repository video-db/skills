---
name: video-summarizer
description: Summarize a video or YouTube link. Use when the user wants a summary, TL;DR, key points, chapters with timestamps, meeting notes or action items from a video, podcast, lecture, webinar, interview or call recording, or a short description of what happens in footage with no speech. A question about one moment is video-search; the full transcript is transcribe-video. Works on YouTube links, public URLs, audio files and media already in the user's VideoDB account.
---

# Summarize a video

## Before you start

- **VideoDB tools present** (names such as `generate_transcript`, `understand_video`, `upload_media`): use them. Do not install anything and do not ask for an API key.
- **No VideoDB tools in Claude chat**: reply only "VideoDB isn't connected yet. Open Settings → Connectors, find VideoDB, click Connect and log in (free, no card). Then send this request again."
- **No VideoDB tools in Claude Code**: run `/videodb:setup`, then continue.

Talk about what the user gets, not how. Never say "index" or name a tool or analyzer. One line of status at a time, then the summary.

Long jobs return `status: processing` with an `output_url`. Poll it with the tool the reply names until `done`. Never start the same job twice.

## Steps

1. **Find the media.** Call `search_videos_by_title` first and reuse the `m-` id if the video is already there. For a YouTube link or public URL, call `upload_media(url)` (add `media_type="audio"` for an audio file). For a file on the user's computer or attached to the chat, call `get_upload_link`, send its reply as written, and continue when the user pastes back the IDs.
2. **Decide what the summary needs to see.**
   - **Speech carries it** (talk, podcast, lecture, meeting, interview, most YouTube videos): the transcript is enough. Go to step 3.
   - **The picture carries it** (sports, footage, a product demo or tutorial with little narration, anything the user asks "what happens" about): also look at the video. Call `get_account_usage` once first, since this costs more than a transcript. Then call `understand_video(video_id, analyzers=[{"type": "spoken_words"}, {"type": "vlm", "inputs": ["transcript"], "config": {"prompt": "Describe what happens in this scene. Spoken words: {{inputs.transcript}}"}}], transform={"resolution": "480p"})`. Call `show_understanding` right away if it is available, poll `get_understanding` every 15 to 30 seconds, and tell the user what it has found so far, with timestamps.
3. **Read everything you will summarise.** For speech, call `generate_transcript(media_id)`, poll, then `get_transcript(media_id, timestamped=true, segmenter="sentence")`. Past 2000 segments, read in windows with `start` and `end`. For scenes, page through `get_analyzer_output` to the last page. Do not summarise from the first page alone.
4. **Write the summary.**
   - Open with two or three sentences: what it is, and the main point or outcome.
   - Then 3 to 7 key points, each with the `[mm:ss]` where it is said or shown.
   - For anything over about 10 minutes, add chapters: a short title and start time for each topic change.
   - For a meeting or call: decisions, then action items with owners as named in the recording.
   - Match the length the user asked for. "TL;DR" means the opening sentences only.
5. **Offer one next step** that fits: a clip of a key moment (video-clips), vertical shorts of the best moments (viral-shorts-and-reels), or the full transcript (transcribe-video).

## Do not

- Do not state anything the transcript or the scene descriptions do not support. If part of the video was not read, say which part.
- Do not invent timestamps. Take them from the segments or scenes you read.
- Do not guess names, numbers or quotes. Quote the transcript exactly when you quote.
