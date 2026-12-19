---
name: screen-recorder
description: "Screen recording and live video with prior notice and consent from affected people. Connect cameras or live streams (RTSP, RTMP, HLS), monitor events and send webhook alerts, search or play back streams, or capture desktop screen and audio using a local desktop app/recorder on macOS or Windows only. Desktop capture is unavailable through web/mobile chat or the hosted connector. Capture sends content to VideoDB for storage and processing and can use account credits. A recording that already exists as a file is a normal video: use video-search to ask about it. To record a meeting or call, or to work with Call.md calls, use meeting-recorder."
---

# Live streams and desktop-only screen capture

Meeting-recorder bots are outside this plugin's supported workflows. Do not invoke meeting-bot tools or use SDK code to join and record meetings. When the user wants a meeting or call recorded, follow the `meeting-recorder` skill: recording happens in Call.md, VideoDB's desktop recorder, on the user's own computer.

## Before monitoring or recording

Apply this to both connector tools and SDK code, before `connect_rtstream` (which starts ingesting immediately) or any screen, microphone or system-audio capture.

1. Establish that the user is authorized to capture the stream or device and that affected people have been informed of what will be captured, its purpose, and VideoDB storage and processing, and have consented. If the conversation has not established this, ask and wait for the answer before starting capture. A stream URL or request to record does not establish participant consent.
2. For cameras and desktop/audio capture, require notice to people whose image, voice or on-screen content may be captured. Do not claim that a platform indicator or OS permission automatically notifies everyone or proves consent.
3. Do not assist covert recording or monitoring. If notice or consent is missing, explain what is needed and do not start capture. Stop capture if consent is withdrawn.
4. Explain that capture goes to VideoDB and running streams can consume credits until stopped. For alerts, establish the user's intended webhook destination and explain that detected-event data will be sent there before enabling it. Reuse authorization already established for this scope.

## Which path

1. **VideoDB connector tools present** (names such as `connect_rtstream`, `index_rtstream_scenes`, `create_rtstream_alert`): use them for server-side camera feeds and streams. This is the path in Claude chat on web, desktop and mobile, and in Cowork. Do not install anything and do not ask for an API key.
2. **No VideoDB tools, but you have a shell** (Claude Code, Cowork, any agent that can run Python): ask for the VideoDB API key in one friendly line (free at https://console.videodb.io, $10 of credits, no card). When the user gives it, in chat or any other way, save it yourself to the project's `.env` as `VIDEO_DB_API_KEY`, never print it, and continue with the Python SDK path at the end of this file. In Claude Code, `/mcp` then authorizing videodb also works.
3. **No VideoDB tools and no shell**: you are in Claude chat. Reply with only this, adapted to the request: "VideoDB isn't connected yet. Open Settings → Connectors, find VideoDB, click Connect and log in (free, no card). Then send this request again and I'll take it from there." Do not mention API keys, `.env`, shells, Claude Code or `/mcp` here; none of them apply in chat, and a key pasted into chat cannot be used because nothing runs code there.
4. **Desktop screen, microphone and system-audio capture is desktop-only.** It requires a local desktop app/recorder on macOS or Windows and an agent with a shell running on that computer, using the Python SDK. A remote shell, web/mobile chat or the hosted connector cannot capture the user's desktop. A desktop chat app alone is insufficient: verify local recorder access before starting.

Talking to the user: never write "index", "indexed" or "indexing" in a reply; say "searchable". One line of status at a time, then the result.

## With the connector tools

Camera monitoring runs on VideoDB servers: the connector submits the user-provided RTSP/RTMP/HLS URL, then VideoDB ingests, analyzes and sends configured alerts. It does not activate a local webcam and is not limited to desktop apps. The feed must be reachable by VideoDB.

**Connect a camera or stream.** `connect_rtstream(url="rtsp://...", name="Lobby cam")` registers an RTSP, RTMP or HLS feed and starts ingesting. Note the `rts-` id. `set_rtstream_status(rtstream_id, action="stop")` stops it; streams bill while they run, so stop when the user is done.

**Watch for an event and alert.**

1. `index_rtstream_scenes(rtstream_id, prompt="Describe who is in the frame and what they are doing", window_seconds=10)`; note the scene index id.
2. `create_event(event_prompt="a person enters the room after hours", label="after-hours-entry")`.
3. `create_rtstream_alert(rtstream_id, index_id, event_id, callback_url="https://...")`. Alerts POST to the user's URL each time the event is seen. No callback URL from the user: skip the alert and offer search instead.

Spoken words on a stream: `index_rtstream_audio(rtstream_id)`; read the live text with `get_rtstream_transcript`.

**Search and play back.** `search_rtstream(rtstream_id, query)` over the indexed records; `get_rtstream_scenes(rtstream_id, scene_index_id, start, end)` to read descriptions for a window. Timestamps are Unix seconds. `get_rtstream_stream(rtstream_id, start, end)` returns a playable `player_url` for a window. `export_rtstream_recording(rtstream_id, name)` turns the latest recording into a regular video, after which the `video-search`, `video-clips` and `video-subtitles` skills apply.

Long jobs return `status: processing`. The reply carries an `output_url` and names the tool to poll (`poll_with`, or `retry_with` on older servers). Call that tool with the `output_url` until it is `done`; several `processing` replies in a row are normal (a 10-minute YouTube upload takes about five), and a `done` reply with an empty result means poll once more. Never re-run the write; that starts a second job.

## With the Python SDK (Claude Code)

Set up first with `/videodb:setup` if `import videodb` fails. Streams: https://docs.videodb.io/pages/ingest/live-streams/rtsp-ingest. Desktop capture: https://docs.videodb.io/pages/ingest/capture-sdks/overview and https://docs.videodb.io/pages/ingest/capture-sdks/realtime-context. The capture extra installs with `pip install "videodb[capture]>=0.5.0"`.

```python
from dotenv import load_dotenv; load_dotenv(".env")
import videodb
conn = videodb.connect(); coll = conn.get_collection()
rtstream = coll.connect_rtstream(url="rtsp://camera.local/stream", name="Lobby cam")
```
