# Capture Reference

Code-level details for VideoDB capture sessions. For workflow guide, see [capture.md](capture.md).

---

## Contents

- WebSocket Events (channels, lifecycle events, event structures)
- Event Persistence (event listener code, JSONL format, reading events)
- WebSocket Connection
- CaptureSession
- CaptureClient (methods, client events, recording without a live session, controls)
- Channels (mics, displays, system audio)
- RTStreams and AI Pipelines
- Session Lifecycle

## WebSocket Events

Real-time events from capture sessions and AI pipelines. No webhooks or polling required.

Use the event listener in [Event Persistence](#event-persistence) to connect and dump events to `/tmp/videodb_events.jsonl`.

### Event Channels

| Channel | Source | Content |
|---------|--------|---------|
| `capture_session` | Session lifecycle | Status changes |
| `transcript` | `start_transcript()` | Speech-to-text |
| `visual_index` / `scene_index` | `index_visuals()` | Visual analysis |
| `audio_index` | `index_audio()` | Audio analysis |
| `alert` | `create_alert()` | Alert notifications |

### Session Lifecycle Events

| Event | Status | Key Data |
|-------|--------|----------|
| `capture_session.created` | `created` | — |
| `capture_session.starting` | `starting` | — |
| `capture_session.active` | `active` | `rtstreams[]` |
| `capture_session.stopping` | `stopping` | — |
| `capture_session.stopped` | `stopped` | — |
| `capture_session.exported` | `exported` | `exported_video_id`, `stream_url`, `player_url` |
| `capture_session.failed` | `failed` | `error` |

### Event Structures

**Transcript event:**
```json
{
  "channel": "transcript",
  "rtstream_id": "rts-xxx",
  "rtstream_name": "mic:default",
  "data": {
    "text": "Let's schedule the meeting for Thursday",
    "is_final": true,
    "start": 1710000001234,
    "end": 1710000002345
  }
}
```

**Visual index event:**
```json
{
  "channel": "visual_index",
  "rtstream_id": "rts-xxx",
  "rtstream_name": "display:1",
  "data": {
    "text": "User is viewing a Slack conversation with 3 unread messages",
    "start": 1710000012340,
    "end": 1710000018900
  }
}
```

**Audio index event:**
```json
{
  "channel": "audio_index",
  "rtstream_id": "rts-xxx",
  "rtstream_name": "mic:default",
  "data": {
    "text": "Discussion about scheduling a team meeting",
    "start": 1710000021500,
    "end": 1710000029200
  }
}
```

**Session active event:**
```json
{
  "event": "capture_session.active",
  "capture_session_id": "cap-xxx",
  "status": "active",
  "data": {
    "rtstreams": [
      { "rtstream_id": "rts-1", "name": "mic:default", "media_types": ["audio"] },
      { "rtstream_id": "rts-2", "name": "system_audio:default", "media_types": ["audio"] },
      { "rtstream_id": "rts-3", "name": "display:1", "media_types": ["video"] }
    ]
  }
}
```

**Session exported event:**
```json
{
  "event": "capture_session.exported",
  "capture_session_id": "cap-xxx",
  "status": "exported",
  "data": {
    "exported_video_id": "v_xyz789",
    "stream_url": "https://stream.videodb.io/...",
    "player_url": "https://console.videodb.io/player?url=..."
  }
}
```

> For latest details, see https://docs.videodb.io/pages/ingest/capture-sdks/realtime-context.md

---

## Event Persistence

Save this listener as `videodb_ws_listener.py` in the user's project. It dumps every WebSocket event to a JSONL file for later analysis.

```python
# videodb_ws_listener.py: run from the project root so load_dotenv() finds .env
import asyncio, json, os, signal, sys
from datetime import datetime, timezone
from pathlib import Path

from dotenv import load_dotenv

load_dotenv()
import videodb

args = sys.argv[1:]
clear = "--clear" in args
out = Path(next((a for a in args if not a.startswith("-")), os.environ.get("VIDEODB_EVENTS_DIR", "/tmp")))
out.mkdir(parents=True, exist_ok=True)
events, ws_id_file, pid_file = out / "videodb_events.jsonl", out / "videodb_ws_id", out / "videodb_ws_pid"


async def listen():
    first, backoff, failures = True, 1, 0
    while failures < 10:
        try:
            ws = await videodb.connect().connect_websocket().connect()
            if first:
                if clear:
                    events.unlink(missing_ok=True)
                print(f"WS_ID={ws.connection_id}", flush=True)
            first, backoff, failures = False, 1, 0
            ws_id_file.write_text(ws.connection_id)
            async for msg in ws.receive():
                now = datetime.now(timezone.utc)
                msg["ts"], msg["unix_ts"] = now.isoformat(), now.timestamp()
                with open(events, "a") as f:
                    f.write(json.dumps(msg) + "\n")
        except Exception as e:
            failures += 1
            print(f"Connection error: {e}; retrying in {backoff}s", flush=True)
            await asyncio.sleep(backoff)
            backoff = min(backoff * 2, 60)


async def main():
    stop = asyncio.Event()
    for sig in (signal.SIGINT, signal.SIGTERM):
        asyncio.get_running_loop().add_signal_handler(sig, stop.set)
    task = asyncio.create_task(listen())
    await asyncio.wait([task, asyncio.create_task(stop.wait())], return_when=asyncio.FIRST_COMPLETED)
    task.cancel()


pid_file.write_text(str(os.getpid()))
try:
    asyncio.run(main())
finally:
    pid_file.unlink(missing_ok=True)
```

### Start Listener and Get WebSocket ID

Run it from the project root, so `.env` and its `VIDEO_DB_API_KEY` are found:

```bash
# Start with --clear to clear old events (recommended for new sessions)
python videodb_ws_listener.py --clear &

# Append to existing events (for reconnects)
python videodb_ws_listener.py &

# Custom output directory, as an argument or via environment variable
python videodb_ws_listener.py --clear /path/to/output &
VIDEODB_EVENTS_DIR=/path/to/output python videodb_ws_listener.py --clear &
```

The listener prints `WS_ID=<connection_id>` on the first line, then listens until stopped.

**Get the ws_id:**
```bash
cat /tmp/videodb_ws_id
```

**Stop the listener:**
```bash
kill $(cat /tmp/videodb_ws_pid)
```

**Functions that accept `ws_connection_id`:**

| Function | Purpose |
|----------|---------|
| `conn.create_capture_session()` | Session lifecycle events |
| RTStream methods | See [rtstream-reference.md](rtstream-reference.md) |

**Output files** (in output directory, default `/tmp`):
- `videodb_ws_id` - WebSocket connection ID
- `videodb_events.jsonl` - All events
- `videodb_ws_pid` - Process ID for easy termination

**Behaviour:**
- `--clear` clears the events file on start (use for new sessions)
- Reconnects with exponential backoff when the connection drops, up to 10 failures in a row
- Shuts down cleanly on SIGINT/SIGTERM and removes the PID file

### JSONL Format

Each line is a JSON object with added timestamps:

```json
{"ts": "2026-03-02T10:15:30.123Z", "unix_ts": 1709374530.12, "channel": "visual_index", "data": {"text": "..."}}
{"ts": "2026-03-02T10:15:31.456Z", "unix_ts": 1709374531.45, "event": "capture_session.active", "capture_session_id": "cap-xxx"}
```

### Reading Events

```python
import json
events = [json.loads(l) for l in open("/tmp/videodb_events.jsonl")]

# Filter by channel
transcripts = [e for e in events if e.get("channel") == "transcript"]

# Filter by time (last 10 minutes)
import time
cutoff = time.time() - 600
recent = [e for e in events if e["unix_ts"] > cutoff]

# Filter visual events containing keyword
visual = [e for e in events 
          if e.get("channel") == "visual_index" 
          and "code" in e.get("data", {}).get("text", "").lower()]
```

---

## WebSocket Connection

Connect to receive real-time AI results from transcription and indexing pipelines.

```python
ws_wrapper = conn.connect_websocket()
ws = await ws_wrapper.connect()
ws_id = ws.connection_id
```

| Property / Method | Type | Description |
|-------------------|------|-------------|
| `ws.connection_id` | `str` | Unique connection ID (pass to AI pipeline methods) |
| `ws.receive()` | `AsyncIterator[dict]` | Async iterator yielding real-time messages |

---

## CaptureSession

### Connection Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `conn.create_capture_session(end_user_id, collection_id, ws_connection_id, metadata)` | `CaptureSession` | Create a new capture session |
| `conn.get_capture_session(capture_session_id)` | `CaptureSession` | Retrieve an existing capture session |
| `conn.generate_client_token(expires_in=86400, user_id=None)` | `str` | Generate a client-side authentication token. Pass the session's `end_user_id` as `user_id` |

### Create a Capture Session

```python
ws_id = open("/tmp/videodb_ws_id").read().strip()

session = conn.create_capture_session(
    end_user_id="user-123",  # required
    collection_id="default",
    ws_connection_id=ws_id,
    metadata={"app": "my-app"},
)
print(f"Session ID: {session.id}")
```

> **Note:** `end_user_id` is required and identifies the user initiating the capture. For testing or demo purposes, any unique string identifier works (e.g., `"demo-user"`, `"test-123"`).

### CaptureSession Properties

| Property | Type | Description |
|----------|------|-------------|
| `session.id` | `str` | Unique capture session ID |

### CaptureSession Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `session.get_rtstream(type)` | `list[RTStream]` | Get RTStreams by type: `"mic"`, `"screen"`, or `"system_audio"` |

### Generate a Client Token

```python
token = conn.generate_client_token(user_id="user-123")  # same user as the session's end_user_id
```

If every channel is stored and the token names a different user, or none, the start fails with 403.

### Generate a Recorder Token

For recording without a live session (`videodb>=0.5.5`). The token lets one user record into one collection.

```python
auth = conn.generate_recorder_token(collection_id="default", user_id="user_abc")
# auth["token"], auth["collectionId"] (the resolved collection)
```

---

## CaptureClient

The client runs on the user's machine and handles permissions, channel discovery, and streaming.

```python
from videodb.capture import CaptureClient

client = CaptureClient(client_token=token, client_name="my-app", get_recorder_token=get_recorder_token)
```

`client_name` (`videodb>=0.5.5`) names your app. Keep it the same across releases: after a restart, the client only finds recordings made under that name.

### CaptureClient Methods

| Method | Returns | Description |
|--------|---------|-------------|
| `await client.request_permission(type)` | `bool` | Request device permission (`"microphone"`, `"screen_capture"`). `False` when the user refused (`videodb>=0.5.5`). Microphone-only recording needs no screen permission |
| `await client.list_channels()` | `Channels` | Discover available audio/video channels |
| `await client.start_session(capture_session_id, channels, resolution=None)` | `dict` | Start a live session with one display or window plus audio, or audio only. The result has `delivery`, see [Choose what to keep](#choose-what-to-keep) |
| `await client.stop_session()` | `None` | Stop the live session |
| `await client.shutdown(wait_for_processing=None, timeout=900)` | `None` | Stop capture. If there is a video, wait for it to finish processing. A failed delivery gives a warning. Pass `True` to get an error instead, or `False` to exit sooner |
| `client.events()` | async iterator | Client events. Each is a dict with `"event"` and `"payload"` |

Added in `videodb>=0.5.5`:

| Method | Returns | Description |
|--------|---------|-------------|
| `await client.start_recording(owner=, collection_id=, upload_token=, channels=, resolution=None)` | `dict` | Record without a live session. Returns `recordingId` |
| `await client.stop_recording()` | `dict` | Stop that recording. `status` is `"ready"`, or `"cancelled"` when nothing was recorded. The video is not ready yet |
| `await client.wait_for_processing(recording_id=None, session_id=None, timeout=900)` | `dict` | Wait for the video. `result["videoId"]` is the VideoDB video |
| `await client.list_recordings(owner)` | `list` | Recordings not yet delivered, for example after a restart. Resumes their delivery |
| `await client.relay_recording(recording_id, upload_token, owner=None)` | `dict` | Send a fresh token for one recording |
| `await client.pause_tracks(tracks)` / `resume_tracks(tracks)` | `None` | Pause or resume by track (`"screen"`, `"mic"`, `"system_audio"`) or channel ID |
| `await client.get_windows()` | `dict` | Application windows available to record, under `"windows"` |
| `await client.switch_window(channel_id)` | `dict` | Record a different window in the same recording |
| `await client.set_window_enabled(enabled)` | `dict` | `False` shows gray in the video until turned back on |
| `await client.get_notices()` | `dict` | Active recording notices, under `"notices"` |
| `await client.get_capabilities()` | `dict` | What this recorder supports, such as `resolutions` and `instantStart` |
| `await client.get_permission_status(kind)` | `str` | Permission state without showing the system dialog |
| `await client.get_audio_activity()` | `dict` | Seconds of quiet per recorded source, under `"mic"` and `"systemAudio"` |
| `await client.get_mic_holders()` | `dict` | Apps using the microphone and camera. The first call returns `available: False`, so call again after about 2 seconds |

`CaptureClient(client_name="my-app", get_recorder_token=fn)` takes an async function that returns a newly issued token whenever the recorder asks for one. A live session with every channel stored always needs one after the stop, or its video is not delivered. For live sessions the request has `sessionId`: return `conn.generate_client_token(user_id=...)` from your backend, with the session's `end_user_id`. Otherwise it has `owner` and `collectionId`: return `conn.generate_recorder_token(...)["token"]`. Unfinished recordings from earlier runs ask too, so return `None` for a recording that isn't this user's.

A refused command raises `CaptureCommandError` with a `code`: `LOCAL_CHANNELS_UNSUPPORTED` (several displays, or a camera), `BUSY`, `INSUFFICIENT_STORAGE`, `INSUFFICIENT_BATTERY`, `INVALID_RESOLUTION`, `NETWORK_ERROR`, `NATIVE_START_FAILED`, `CAPTURE_INTERRUPTED` (stopped while starting), `RECORDING_BUSY` or `TOKEN_REFRESH_FAILED`.

### Request Permissions

```python
await client.request_permission("microphone")
await client.request_permission("screen_capture")
```

### Start a Session

```python
selected_channels = [c for c in [mic, display, system_audio] if c]
for channel in selected_channels:
    channel.store = True  # Set this if you want the recording later
if display:
    display.is_primary = True
await client.start_session(
    capture_session_id=session.id,
    channels=selected_channels,
    resolution="720p",  # or "1080p"; needs videodb>=0.5.5
)
```

### Stop a Session

```python
await client.stop_session()
await client.shutdown()
```

### Client Events

```python
async for ev in client.events():
    name, payload = ev["event"], ev["payload"]
```

| Event | Meaning |
|-------|---------|
| `recording-live` | The live streams are ready (`videodb>=0.5.5`). Start does not mean live |
| `recording-notice` | A condition to show the user. `payload["code"]` is `LOW_STORAGE`, `STORAGE_STOPPED`, `LOW_BATTERY`, `BATTERY_STOPPED`, `SYSTEM_OVERLOADED`, `MIC_SILENT`, `AUDIO_IDLE`, `LIVE_UNAVAILABLE` or a newer value; `payload["active"]` is `False` when it clears |
| `meeting-detected` / `meeting-ended` | A camera is in use or another app has used a microphone for 10 seconds, or both stopped for 15 seconds. Microphone detection needs macOS 14+ or Windows |
| `processing-progress` | `percent` and `etaSeconds` while the video is prepared |
| `processing-complete` | The video is ready: `payload["result"]["videoId"]` |
| `processing-failed` | `retrying: True` means delivery keeps trying |

### Record Without a Live Session

No RTStreams and no live AI. The result is a VideoDB video you index afterwards. Needs `videodb>=0.5.5`.

```python
from videodb.capture import CaptureClient, AudioChannel

client = CaptureClient(client_name="my-app")
channels = await client.list_channels()

started = await client.start_recording(
    owner="user_abc",
    collection_id=auth["collectionId"],
    upload_token=auth["token"],
    channels=[channels.displays.default, AudioChannel("mic:default", "Microphone")],
)

# Later
stopped = await client.stop_recording()
if stopped["status"] == "ready":
    done = await client.wait_for_processing(recording_id=started["recordingId"])
    video_id = done["result"]["videoId"]
await client.shutdown()
```

- Choose one display or one window, with optional audio, or audio only.
- Audio sources are `mic:default` and `system_audio:default`.
- An audio-only recording still becomes a video, with a black picture.

### Pause, Windows and Audio Only

```python
await client.pause_tracks(["mic"])            # or by channel ID: ["display:1", "mic:default"]
await client.resume_tracks(["mic"])

windows = (await client.get_windows())["windows"]   # each has channelId, title, appName
await client.switch_window(windows[0]["channelId"])
await client.set_window_enabled(False)        # gray until set back to True
```

---

## Channels

Returned by `client.list_channels()`. Groups available devices by type.

```python
channels = await client.list_channels()
for ch in channels.all():
    print(f"  {ch.id} ({ch.type}): {ch.name}")

mic = channels.mics.default
display = channels.displays.default
system_audio = channels.system_audio.default
```

### Channel Groups

| Property | Type | Description |
|----------|------|-------------|
| `channels.mics` | `ChannelGroup` | Available microphones |
| `channels.displays` | `ChannelGroup` | Available screen displays |
| `channels.system_audio` | `ChannelGroup` | Available system audio sources |

### ChannelGroup Methods & Properties

| Member | Type | Description |
|--------|------|-------------|
| `group.default` | `Channel` | Default channel in the group (or `None`) |
| `group.all()` | `list[Channel]` | All channels in the group |

### Channel Properties

| Property | Type | Description |
|----------|------|-------------|
| `ch.id` | `str` | Unique channel ID |
| `ch.type` | `str` | Channel type (`"mic"`, `"display"`, `"system_audio"`) |
| `ch.name` | `str` | Human-readable channel name |
| `ch.store` | `bool` | Whether to persist the recording (set to `True` to save) |

### Choose what to keep

Set `store = True` if you want the recording later. It is off by default. From `videodb>=0.5.5`:

| Channels stored | `delivery` | Result |
|-----------------|------------|--------|
| All | `recorder` | One video after the stop. Recording starts at once, and `recording-live` says when the live streams are ready |
| Some | `server` | VideoDB keeps only the stored channels |
| None | `none` | Live streams only. Nothing is kept |

With `server` and `none`, `start_session()` returns once the live streams are ready, which can take a few minutes. There is no `recording-live` and no recording notice.

If the screen is captured but not stored, there is no exported video, even when audio is stored.

---

## RTStreams and AI Pipelines

After session is active, retrieve RTStream objects with `session.get_rtstream()`.

For RTStream methods (indexing, transcription, alerts, batch config), see [rtstream-reference.md](rtstream-reference.md).

---

## Session Lifecycle

```
  create_capture_session()
          │
          v
  ┌───────────────┐
  │    created     │
  └───────┬───────┘
          │  client.start_session()
          v
  ┌───────────────┐     WebSocket: capture_session.active
  │    active      │ ──> Start AI pipelines
  └───────┬───────┘
          │  client.stop_session()
          v
  ┌───────────────┐     WebSocket: capture_session.stopping
  │   stopping     │ ──> Finalize streams
  └───────┬───────┘
          │
          v
  ┌───────────────┐     WebSocket: capture_session.stopped
  │   stopped      │ ──> All streams finalized
  └───────┬───────┘
          │  (if store=True)
          v
  ┌───────────────┐     WebSocket: capture_session.exported
  │   exported     │ ──> Access video_id, stream_url, player_url
  └───────────────┘
```
