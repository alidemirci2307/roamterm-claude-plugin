---
description: Check the RoamTerm setup and walk through the next missing step, one step at a time.
---
Get the user's RoamTerm phone connection ready.

1. Call the `setup_status` tool of the roamterm server. If the roamterm server is missing, the `roamterm` binary is not installed or not on PATH: tell the user to install the RoamTerm desktop agent from https://roamterm.com/en/docs/install-agent/ (macOS, Windows, Linux), open a new terminal, and reconnect the MCP server (`/mcp` in Claude Code; in Grok Build start a new session, then check `/mcps`). If the server is there but has no `setup_status` tool, the agent is older than 0.18: tell the user to update it (`roamterm update`), then reconnect the MCP server the same way. Stop there.
2. Show the result as a short checklist: agent running, phone paired, ADB tunnel on, adb found, AI access on.
3. Tell the user ONLY the `next_step` sentence, expanded with the exact action:
   - Agent not running: `roamterm run` (or open the RoamTerm app).
   - No phone: `roamterm pair`, then scan the QR code in the RoamTerm app (https://roamterm.com/en/docs/pairing/).
   - adb missing: install Android platform-tools and put `adb` on PATH, or set `ROAMTERM_ADB_BIN=/path/to/adb`.
   - ADB tunnel off: turn on the ADB tunnel in the RoamTerm app on the phone.
   - AI access off: the user must switch on "Allow AI access" in the RoamTerm app on the phone. Only the user can do this; never try to work around it.
4. Wait for the user to confirm, call `setup_status` again, and repeat until `ready` is true.
5. When ready, call `list_devices` and `device_status` and report the phone name, Android version and model. Remind the user that MCP is a RoamTerm Pro feature and that the phone's "Cut" button ends AI access at any time.

Do not do several steps at once and do not guess; follow `next_step`.
