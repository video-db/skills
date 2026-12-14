---
name: viral-shorts-and-reels
description: Turn a long video or YouTube link into viral-style vertical Shorts, Reels or TikToks. Use when the user wants several short clips or highlights from a podcast, interview, talk, livestream recording or YouTube video, with the hook-first best moments picked for them, cropped to vertical 9:16 and optionally subtitled. One vertical cut of a time range the user already chose is video-clips. Works on YouTube links, public URLs and the user's VideoDB videos.
---

# Viral Shorts and Reels from a long video

## Before you start

- **VideoDB tools present** (names such as `reframe_video`, `generate_transcript`, `upload_media`): use them. Do not install anything and do not ask for an API key.
- **No VideoDB tools in Claude chat**: reply only "VideoDB isn't connected yet. Open Settings → Connectors, find VideoDB, click Connect and log in (free, no card). Then send this request again."
- **No VideoDB tools in Claude Code**: run `/videodb:setup`, then continue.

Talk about what the user gets, not how. Never say "index" or name a tool. One line of status at a time, then the shorts.

Long jobs return `status: processing` with an `output_url`. Poll it with the tool the reply names until `done`. Never start the same job twice.

## Steps

1. **Check the account.** Call `get_account_usage` once. Making a clip vertical is the most expensive step here, so follow its guidance before you start.
2. **Find the video.** Call `search_videos_by_title` first and reuse the `m-` id if the video is already there. For a YouTube link or public URL, call `upload_media(url)` and poll until `done`. For a file on the user's computer or attached to the chat, call `get_upload_link`, send its reply as written, and continue when the user pastes back the IDs.
3. **Read the whole video.** Call `generate_transcript(media_id)`, poll, then `get_transcript(media_id, timestamped=true, segmenter="sentence")`. Past 2000 segments, read in windows with `start` and `end`. If there is little or no speech, describe the scenes instead with `understand_video` and a `vlm` analyzer, and pick from those.
4. **Pick the moments.** Unless the user says otherwise, pick 3 shorts of 20 to 60 seconds each. A good short:
   - opens on a hook: a bold claim, a question, a surprising number or a strong reaction in the first sentence;
   - makes sense on its own, without the rest of the video;
   - ends on a finished thought, never mid-sentence;
   - does not overlap another pick.
   Snap every start and end to sentence boundaries from the transcript. Give each short a title of five words or fewer.
5. **Tell the user the plan in one short message:** for each short, its title, time range and opening line. Then start right away, unless the user asked to approve the picks first.
6. **Make each one vertical.** Call `reframe_video(video_id, start, end, target="vertical", mode="smart")` for each pick. Always pass `start` and `end`. Each call saves a new video. Poll until `done`; if the reply has only a `reframe_id`, keep polling and check `list_videos` for the new video for up to about five minutes. If one never appears, say that short is still rendering and give a landscape clip of the same range with `generate_clip` instead.
7. **Add subtitles** when the user asked for them or the short is mostly speech. On each new vertical video, call `generate_transcript`, poll, then `add_subtitles` with large bold white text and an outline, `alignment="middle_center"` so the text stays clear of the platform's buttons at the bottom. The video-subtitles skill lists every style option.
8. **Deliver.** Call `show_video` with every short if it is available. For each, give the title, the time range in the original video and its `player_url`. Offer MP4 files with `download_stream`.

## Do not

- Do not cut a short mid-sentence or start one before the hook.
- Do not pick a moment you have not read in the transcript or the scene descriptions.
- Do not reframe the whole video and then cut it; reframe each range on its own.
