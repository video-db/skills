<!-- videodb-agents-badges:start -->
[![Add to Claude](https://img.shields.io/badge/Add%20to%20Claude-VideoDB-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://claude.ai/customize/plugins/id/52e93c02-c63f-4724-9716-d283e23e64e3%40anthropic-plugin-directory)
[![Add to ChatGPT](https://img.shields.io/badge/Add%20to%20ChatGPT-VideoDB-10A37F?style=for-the-badge)](https://videodb.io/chatgpt?ref=skills)
<!-- videodb-agents-badges:end -->
[![Discord](https://img.shields.io/badge/dynamic/json?style=for-the-badge&url=https://discord.com/api/invites/py9P639jGz?with_counts=true&query=$.approximate_member_count&logo=discord&logoColor=blue&color=green&label=discord)](https://discord.com/invite/py9P639jGz)
[![Website](https://img.shields.io/website?url=https%3A%2F%2Fvideodb.io%2F&style=for-the-badge&label=videodb.io)](https://videodb.io)
[![GitHub stars](https://img.shields.io/github/stars/video-db/skills.svg?style=for-the-badge)](https://github.com/video-db/skills/stargazers)

<div align="center">

<img width="1200" height="372" alt="banner" src="https://github.com/user-attachments/assets/fdbf3879-dcd6-443c-93e0-9a7e1bfdfa90" />

**Edit, clip, subtitle and search video from any AI agent.**

VideoDB does the video work on its servers. The agent asks for it in plain language.

**[📚 Docs](https://docs.videodb.io)** &emsp; **[ Watch Demos ](https://www.youtube.com/playlist?list=PLhxAMFLSSK01IONxpqtEqj0UUQyFswiaR)** &emsp; **[Discord](https://discord.com/invite/py9P639jGz)**

</div>

## Server capabilities and recording notice

The plugin connects to the hosted VideoDB MCP server at `https://mcp.videodb.io/mcp`. Its tools can change your VideoDB account and send data outside it:

- **Upload and create:** send media URLs and processing requests to VideoDB, import video, audio and images, and create clips, transcripts, analysis and collections. The Python SDK can also upload local files.
- **AI answers:** questions about your videos, summaries, scene descriptions and translations are answered by VideoDB's hosted AI models.
- **Publish and share:** create hosted playback, player and download links for media and rendered results. Sharing these links gives recipients a way to view or download the output; only share content with its owner's permission.
- **Change access:** switch collections between public and private (`create_collection` and `update_collection` with `is_public`). Making a collection public changes who can view it.
- **Send:** send event alerts and job callbacks to webhook URLs you supply (`create_rtstream_alert` and tools with `callback_url`). These can disclose detected events and job results to the receiving service. Where available, `submit_feedback` sends a description of your issue to the VideoDB team; exclude personal details, transcripts and file contents.
- **Delete:** permanently delete videos, audio, images, entire collections and their contents, scene/search indexes and stored analysis (`delete_video`, `delete_audio`, `delete_image`, `delete_collection`, `delete_scene_index`, `delete_index`, `delete_understanding`). `remove_video_storage` deletes original video bytes while retaining its record, indexes and transcripts. These deletions cannot be undone.
- **Use paid resources:** processing, live streams and GPU sandbox compute can consume your VideoDB account credits. A sandbox started with `create_sandbox` bills for its runtime until `stop_sandbox` runs, and a running stream bills until it is stopped. Credit purchases and subscription changes are handled in the VideoDB console.
- **Monitor live streams:** VideoDB servers ingest and analyze a camera or stream URL you provide (RTSP, RTMP or HLS). The hosted connector can start this from web, desktop or mobile chat; it does not access your local webcam. The stream must be reachable by VideoDB.
- **Capture on desktop only:** capture desktop screens, microphones and system audio using a local desktop app/recorder and the Python SDK on macOS or Windows. A coding agent must run locally with access to that recorder. Web/mobile chat and the hosted MCP connector cannot capture your desktop, and installing a chat desktop app alone does not enable capture. Captured content is sent to VideoDB for storage and processing.
- **Meetings recorded with Call.md:** [Call.md](https://videodb.io/apps/call-md) is VideoDB's desktop meeting recorder, a separate app you install and control yourself. It sends the call's microphone audio, computer audio and the screen it records (the main display by default on Mac and Windows, which you can turn off) to your VideoDB account. The plugin points you to it when you ask to record a meeting. Through the connector it lists those calls, reads their transcripts and existing analysis, and reads a call's page. It edits a call's page only when you ask (`update_artifact`). It cannot start, stop or join a recording.

**People must be told before monitoring or recording starts.** Use only streams and devices you are authorized to capture. Inform everyone affected about what will be captured, why, and that VideoDB will process and store it, and obtain their consent before capture. For cameras and desktop capture, notify people whose image, voice or on-screen content may be captured. Do not use this plugin for covert monitoring or recording.

The plugin instructions require the agent to establish that notice and consent are in place before starting capture. They do not themselves notify participants or verify consent; operating-system capture permission is not a substitute for informing people. If notice and consent have not been established, the agent must wait rather than start recording.

## Four ways to use it

| You are using | Do this | What you get |
| --- | --- | --- |
| **Claude** (web, desktop, mobile), Cowork, Claude Code | [Add to Claude](https://claude.ai/customize/plugins/id/52e93c02-c63f-4724-9716-d283e23e64e3%40anthropic-plugin-directory), one click, log in to VideoDB when asked | The skills below plus the VideoDB connector. Paste a YouTube link and ask. No install, no API key. |
| **ChatGPT** | [Add to ChatGPT](https://videodb.io/chatgpt?ref=skills), one click, log in to VideoDB when asked | The VideoDB tools in your ChatGPT conversations. Paste a YouTube link and ask. No install, no API key. |
| **Any other MCP client** (Cursor, Claude Code, MCP Inspector, your own agent) | Connect `https://mcp.videodb.io/mcp` | Tools over your VideoDB account: upload, transcribe, subtitle, search, ask, clip, reframe, compose, live streams. |
| **A coding agent with a shell** (Claude Code, Cursor, Codex, Copilot, others) | `npx skills add video-db/skills` | The skills teach the agent the VideoDB Python SDK, so it can write and run code: everything the connector does, plus local files and desktop capture. |

A free VideoDB account comes with $10 of credits, no credit card: [console.videodb.io](https://console.videodb.io).

## Add to Claude

One click from the [Claude plugin directory](https://claude.ai/customize/plugins/id/52e93c02-c63f-4724-9716-d283e23e64e3%40anthropic-plugin-directory). Then try:

- "Upload https://www.youtube.com/watch?v=MnrJzXM7a6o and give me a shareable link"
- "Find where they talk about pricing and give me one clip of it"
- "Cut 1:10 to 1:40, make it vertical for Shorts, and burn in white subtitles on a black box"
- "Which objects appear most often in this video? Break it down by count"
- "Ask this video what the presenter said about pricing, and show me the clips"
- "Give me the timestamped transcript, then translate it to Spanish"
- "Here is the RTSP link for my camera. Alert this webhook whenever a person enters the room"
- "How do I record my meetings? Then list the action items from my last call"

In Claude chat and Cowork the skills use the VideoDB connector, which the plugin sets up. In Claude Code they can also use the Python SDK.

## Add to ChatGPT

One click from the [VideoDB plugin page in ChatGPT](https://videodb.io/chatgpt?ref=skills). Log in to VideoDB when ChatGPT asks, then try the same prompts as above.

## Connect the MCP server in any client

Endpoint: `https://mcp.videodb.io/mcp` (Streamable HTTP). Your client asks you to log in to your VideoDB account once.

- **Claude** (custom connector): Settings → Connectors → Add custom connector, paste the URL, click Connect.
- **Claude Code**: `claude mcp add --transport http videodb https://mcp.videodb.io/mcp`, then `/mcp` to authorize.
- **Cursor** (Settings → MCP → Add new global MCP server):

  ```json
  { "mcpServers": { "videodb": { "url": "https://mcp.videodb.io/mcp" } } }
  ```

- **Other clients**: any client that speaks Streamable HTTP and OAuth works the same way. Full guide and the tool reference: [docs.videodb.io/pages/mcp](https://docs.videodb.io/pages/mcp/index).

The MCP server takes public URLs and YouTube links, not local files, and it cannot capture a desktop. For those, use the SDK through a coding agent.

## Install the skills in a coding agent

```bash
npx skills add video-db/skills
```

Works with Claude Code, Cursor, Codex, Copilot and other agents that read `SKILL.md` files. Or, in Claude Code, install the plugin, which bundles the MCP server as well:

```bash
/plugin marketplace add video-db/skills
/plugin install videodb@videodb-skills
```

Then say "setup videodb" (in Claude Code: `/videodb:setup`). The agent installs the SDK (Python 3.9+, `videodb>=0.5.0`), asks for your [API key](https://console.videodb.io) and saves it to the project's `.env` for you. If you would rather set it yourself:

```bash
export VIDEO_DB_API_KEY=<your-key>     # or VIDEO_DB_API_KEY=<your-key> in .env
```

`npx skills add` installs the skills only. To give the agent the MCP tools as well, connect the server as above.

## What works where

| Capability | Claude, ChatGPT and any MCP client | Coding agent with the SDK |
| --- | :---: | :---: |
| Upload from a YouTube link or public URL | ✓ | ✓ |
| Upload a local file | | ✓ |
| Transcripts, subtitles, translation | ✓ | ✓ |
| Find a moment, ask a video, count what appears | ✓ | ✓ |
| Clips, highlight reels, supercuts, thumbnails, MP4 | ✓ | ✓ |
| Vertical and square cuts for Shorts, Reels, TikTok | ✓ | ✓ |
| Timeline edits: music, overlays, captions, transitions | ✓ | ✓ |
| Transcode, and smart reframe that keeps the subject in frame | ✓ | ✓ |
| Live streams (RTSP, RTMP, HLS) with alerts | ✓ | ✓ |
| Meetings recorded with [Call.md](https://videodb.io/apps/call-md): list calls, follow the live transcript, notes and action items | ✓ | ✓ |
| Open-weight models on sandbox compute | ✓ | ✓ |
| Desktop screen, mic and system audio capture | | ✓ Desktop apps only: local recorder on macOS or Windows |

Every result comes back as a playable stream link (built-in CDN) or a download.

## What is inside

| Skill | Use it for |
| --- | --- |
| `transcribe-video` | Transcripts as plain text, with timestamps or speaker labels, SRT or VTT text, translated transcripts |
| `video-summarizer` | Summaries, key points, chapters and action items; scene-by-scene description and analysis of a whole video |
| `video-search` | Find a moment, ask a video a question, count what appears, search a whole library |
| `video-clips` | Clips of a time range, highlight reels from a prompt, supercuts, vertical cuts, thumbnails, MP4s |
| `vertical-shorts-and-reels` | The best moments of a long video picked and cut as vertical Shorts, Reels or TikToks |
| `video-subtitles` | Burned-in subtitles with styling, translated subtitles |
| `video-editor` | Trim and join clips and photos, your own music and voiceover tracks, titles, text and logo overlays, filters, animated captions |
| `screen-recorder` | Server-side live streams with alerts; desktop-only screen/audio capture |
| `meeting-recorder` | Record meetings with Call.md, VideoDB's desktop recorder; list recorded calls, follow the live transcript, get decisions and action items |
| `videodb` | Setup, the Python SDK reference, sandbox compute |

Seven slash commands for Claude Code: `/videodb:setup`, `/videodb:transcript`, `/videodb:summarize`, `/videodb:shorts`, `/videodb:clip`, `/videodb:find`, `/videodb:subtitles`. The plugin also carries the hosted MCP server configuration (`.mcp.json`).

### If you are an agent reading this

Use the VideoDB connector tools when they are present. Load the skill that matches the job (the table above). With a shell and no connector, ask the user for their API key once, save it to `.env`, and use the Python SDK as the `videodb` skill describes. Long jobs return `status: processing`; poll with the tool the reply names until `done`, and never re-run the write.

## Privacy and data

The plugin itself collects nothing. It has no hooks and sends no telemetry. The video work happens on VideoDB's servers, so these things leave your machine:

- **Connector (claude.ai, Cowork, Claude Code):** your requests, and the video links you share, go to `https://mcp.videodb.io/mcp` after you sign in to VideoDB.
- **Python SDK (coding agents):** the SDK sends your requests, the files and links you upload, and your API key to `https://api.videodb.io`. The key is saved only in your project's `.env` file.
- **Live streams and desktop capture:** camera stream URLs are ingested by VideoDB servers after you start them. Screen, microphone and system-audio capture requires a local desktop recorder on macOS or Windows and sends captured content to VideoDB after you start it. Call.md, VideoDB's meeting recorder, is one such app: you install it yourself and start and stop each recording in the app.

Everything you upload or record is stored in your VideoDB account and processed to give you results. It isn't sold. Data travels over TLS and is stored in the United States. Video file data is kept for 180 days. VideoDB is not for children under 13. The full details are in our [Privacy Policy](https://videodb.io/legal/privacy) and [Terms](https://videodb.io/legal/terms). Questions go to [support@videodb.io](mailto:support@videodb.io).

## Community & Support

- **Documentation:** [docs.videodb.io](https://docs.videodb.io)
- **Discord:** [Join our community](https://discord.com/invite/py9P639jGz)
- **Privacy policy:** [videodb.io/legal/privacy](https://videodb.io/legal/privacy)

<div align="center">

Made with ❤️ by the VideoDB team

</div>
