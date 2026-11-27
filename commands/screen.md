---
description: Take a screenshot of the phone and summarize what is on screen now.
---
Show what is on the user's paired phone right now.

1. Call `screenshot` (default size) and `ui_tree` (`max_nodes` 150). If either fails because AI access, the ADB tunnel or the agent is off, call `setup_status` and tell the user its `next_step`.
2. Summarize in a few lines: foreground app (`package` from the tree), the screen's purpose, the main visible texts, buttons and fields, and anything that looks like an error, dialog or loading state.
3. Do not tap or type anything. Offer next steps only as a question.

The screen may show private data (messages, codes, passwords). Do not repeat sensitive text; mention that it is visible instead.
