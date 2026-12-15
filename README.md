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

- **Upload and create:** send media URLs and processing requests to VideoDB, import video, audio and images, and create clips, transcripts, analysis and collections. For local media, upload through the VideoDB console and use the returned IDs.
- **AI answers:** questions about your videos, summaries, scene descriptions and translations are answered by VideoDB's hosted AI models. Claude can also write a recap directly from transcripts and scene descriptions returned to chat.
- **Publish and share:** create hosted playback, player and download links for media and rendered results. Sharing these links gives recipients a way to view or download the output; only share content with its owner's permission.
- **Change access:** switch collections between public and private (`create_collection` and `update_collection` with `is_public`). Making a collection public changes who can view it.
- **Send:** send event alerts and job callbacks to webhook URLs you supply (`create_rtstream_alert` and tools with `callback_url`). These can disclose detected events and job results to the receiving service. Where available, `submit_feedback` sends a description of your issue to the VideoDB team; exclude personal details, transcripts and file contents.
- **Delete:** permanently delete videos, audio, images, entire collections and their contents, scene/search indexes and stored analysis (`delete_video`, `delete_audio`, `delete_image`, `delete_collection`, `delete_scene_index`, `delete_index`, `delete_understanding`). `remove_video_storage` deletes original video bytes while retaining its record, indexes and transcripts. These deletions cannot be undone.
- **Use paid resources:** processing, live streams and GPU sandbox compute can consume your VideoDB account credits. A sandbox started with `create_sandbox` bills for its runtime until `stop_sandbox` runs, and a running stream bills until it is stopped. Credit purchases and subscription changes are handled in the VideoDB console.
- **Monitor live streams:** VideoDB servers ingest and analyze a camera or stream URL you provide (RTSP, RTMP or HLS). The hosted connector can start this from web, desktop or mobile chat; it does not access your local webcam. The stream must be reachable by VideoDB.
- **Capture on desktop only:** capture desktop screens, microphones and system audio using a local desktop app/recorder and the Python SDK on macOS or Windows. A coding agent must run locally with access to that recorder. Web/mobile chat and the hosted MCP connector cannot capture your desktop, and installing a chat desktop app alone does not enable capture. Captured content is sent to VideoDB for storage and processing.

**People must be told before monitoring or recording starts.** Use only streams and devices you are authorized to capture. Inform everyone affected about what will be captured, why, and that VideoDB will process and store it, and obtain their consent before capture. For cameras and desktop capture, notify people whose image, voice or on-screen content may be captured. Do not use this plugin for covert monitoring or recording.

The plugin instructions require the agent to establish that notice and consent are in place before starting capture. They do not themselves notify participants or verify consent; operating-system capture permission is not a substitute for informing people. If notice and consent have not been established, the agent must wait rather than start recording.

## Four ways to use it

| You are using | Do this | What you get |
| --- | --- | --- |
| **Claude** (web, desktop, mobile), Cowork, Claude Code | [Add to Claude](https://claude.ai/customize/plugins/id/52e93c02-c63f-4724-9716-d283e23e64e3%40anthropic-plugin-directory), one click, log in to VideoDB when asked | The skills below plus the VideoDB connector. Paste a YouTube link and ask. No install, no API key. |
| **ChatGPT** | [Add to ChatGPT](https://videodb.io/chatgpt?ref=skills), one click, log in to VideoDB when asked | The VideoDB tools in your ChatGPT conversations. Paste a YouTube link and ask. No install, no API key. |
| **Any other MCP client** (Cursor, Claude Code, MCP Inspector, your own agent) | Connect `https://mcp.videodb.io/mcp` | Tools over your VideoDB account: upload, transcribe, subtitle, search, ask, clip, reframe, compose, live streams. |
| **A developer with a Python project** | [Configure the SDK separately](https://docs.videodb.io/pages/getting-started/python) | Examples for authorized SDK operations, including capture with a local desktop recorder. |

A free VideoDB account comes with $10 of credits, no credit card: [console.videodb.io](https://console.videodb.io).

## Add to Claude

One click from the [Claude plugin directory](https://claude.ai/customize/plugins/id/52e93c02-c63f-4724-9716-d283e23e64e3%40anthropic-plugin-directory). Then try:

- "Upload https://www.youtube.com/watch?v=MnrJzXM7a6o and give me a shareable link"
- "Find where they talk about pricing and give me one clip of it"
- "Cut 1:10 to 1:40, make it vertical for Shorts, and burn in white subtitles on a black box"
- "Which objects appear most often in this video? Break it down by count"
- "Ask this video what the presenter said about pricing, and show me the clips"
- "Give me the timestamped transcript, then translate it to Spanish"
- "I have permission and everyone affected was informed and agreed. Alert my specified webhook when the loading bay door opens."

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

For local media, upload it in the [VideoDB console](https://console.videodb.io) and provide the returned collection and media IDs. The hosted connector cannot capture a desktop.

## Set up in Claude Code

Install from the Claude directory above. To install this branch directly in Claude Code, use the repository’s Claude marketplace.

```text
/plugin install videodb --marketplace video-db/skills#claude-plugin
```

Use `/videodb:setup` for sign-in guidance or `/mcp` to authorize VideoDB in your browser. If a video is missing, check the signed-in account and collection. If a processing job is still running, check its existing result before starting another job.

The Python examples assume an authorized SDK connection in your own project. The plugin does not install packages or collect SDK credentials. Keep API keys out of chat.

## What works where

| Capability | Claude, ChatGPT and any MCP client | Coding agent with the SDK |
| --- | :---: | :---: |
| Upload from a YouTube link or public URL | ✓ | ✓ |
| Work with a file uploaded through the console | ✓ | ✓ |
| Transcripts, subtitles, translation | ✓ | ✓ |
| Find a moment, ask a video, count what appears | ✓ | ✓ |
| Clips, highlight reels, supercuts, thumbnails, MP4 | ✓ | ✓ |
| Vertical and square cuts for Shorts, Reels, TikTok | ✓ | ✓ |
| Timeline edits: music, overlays, captions, transitions | ✓ | ✓ |
| Transcode and center-crop existing footage | ✓ | ✓ |
| Live streams (RTSP, RTMP, HLS) with alerts | ✓ | ✓ |
| Open-weight models on sandbox compute | ✓ | ✓ |
| Desktop screen, mic and system audio capture | | ✓ Desktop apps only: local recorder on macOS or Windows |

Transcripts and summaries can stay in chat. Rendered clips can have shareable playback links. Anyone with a working link may be able to view the output.

## What is inside

| Skill | Use it for |
| --- | --- |
| `video-search` | Find a moment, ask a video a question, count what appears, search a whole library |
| `video-clips` | Clips of a time range, highlight reels from a prompt, supercuts, vertical cuts, thumbnails, MP4s |
| `video-subtitles` | Burned-in subtitles with styling |
| `transcribe-video` | Audio and video transcripts, timestamps, SRT/VTT, video speaker labels and translations |
| `video-summarizer` | Summaries of existing recordings, chapters, key points and action items |
| `vertical-shorts-and-reels` | Several vertical Shorts, Reels or TikToks picked from a long video |
| `video-editor` | Your own music and voiceover tracks, text and logo overlays, animated captions, compositions |
| `screen-recorder` | Server-side live streams with alerts; desktop-only screen/audio capture |
| `videodb` | Setup, the Python SDK reference, sandbox compute |

Four slash commands for Claude Code: `/videodb:setup`, `/videodb:find`, `/videodb:clip`, `/videodb:subtitles`. The plugin also carries the hosted MCP server configuration (`.mcp.json`).

## Privacy and data

The plugin contains instructions and a remote connector configuration. It has no local telemetry hooks.

- **Connector (Claude chat, Cowork and Claude Code)** sends the relevant media links, IDs, queries and processing options to `https://mcp.videodb.io/mcp` after sign-in. Output can include transcripts, scene descriptions and media links. The embedded player reports its host application to the connector. When configured, hosted service diagnostics can include account identifiers, tool arguments and results or previews. Keep unrelated conversation content, secrets and personal details out of requests.
- **Python SDK** sends authorized operations, media and authentication to `https://api.videodb.io` from a separately configured project.
- **Live streams and desktop capture:** camera stream URLs are ingested by VideoDB servers after you start them. Screen, microphone and system-audio capture requires a local desktop recorder on macOS or Windows and sends captured content to VideoDB after you start it.

VideoDB stores uploaded and recorded media in your account. Its privacy policy describes US processing, use of transcription data to improve algorithms, and 180-day retention for video file data. VideoDB is not for children under 13. The full details are in our [Privacy Policy](https://videodb.io/legal/privacy) and [Terms](https://videodb.io/legal/terms). Questions go to [support@videodb.io](mailto:support@videodb.io).

## Community & Support

- **Documentation:** [docs.videodb.io](https://docs.videodb.io)
- **Discord:** [Join our community](https://discord.com/invite/py9P639jGz)
- **Privacy policy:** [videodb.io/legal/privacy](https://videodb.io/legal/privacy)

<div align="center">

Made with ❤️ by the VideoDB team

</div>
