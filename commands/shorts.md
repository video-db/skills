---
description: Pick the best moments of a long video for vertical Shorts, Reels or TikToks. Usage - /videodb:shorts <YouTube link, URL or m- id> [how many, how long, what kind of moments]
argument-hint: "<video> [count, length or theme]"
---

Choose the moments by following the `vertical-shorts-and-reels` skill, using the VideoDB connector tools.

Input: $ARGUMENTS

1. Reply first with a shortlist: for each moment a short title, the original timestamps and one line on why it works on its own. Up to three moments of 20 to 60 seconds unless the user gave a count or length.
2. Render only the moments the user approves. Say how many clips will be made and that rendering uses credits before starting.
3. Add captions only if the user asked for them.

Reply with each finished clip's title, source range and `player_url`. Do not post anywhere.
