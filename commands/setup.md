---
description: "Explains how to connect VideoDB through browser sign-in or configure a developer’s Python project on request."
---

For VideoDB connector setup, direct the user to Settings → Connectors → VideoDB or `/mcp` in Claude Code. Complete authorization in the browser. If the user requests verification, call `list_collections()` once and report whether the connection worked without listing private metadata.

For SDK development, see the Setup section in `${CLAUDE_PLUGIN_ROOT}/python/SKILL.md`. Explain the prerequisites. Do not install software, inspect or save secrets, or request credentials in chat.

Input: $ARGUMENTS
