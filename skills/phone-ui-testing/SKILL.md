---
name: phone-ui-testing
description: Test or operate an app's UI on the user's paired RoamTerm phone by reading the UI tree and tapping, swiping, typing and pressing keys, verifying each step. Use for UI checks, repro steps, or walking through a flow on the real phone.
---
# UI testing on the paired phone

Uses the roamterm MCP tools. AI access is off by default and only the user can turn it on in the RoamTerm app. If a tool fails, call `setup_status` and relay its `next_step`. Never bypass refusals or the `shell` deny-list.

## Method (one action at a time)
1. `ui_tree` to see the current screen. Elements have centre `x`/`y` for `tap`, plus `text`, `desc`, `id`, `clickable`, `scrollable`, `focused`.
2. Do ONE action: `tap` (centre of the target node), `swipe` (scroll: `x1,y1` to `x2,y2`), `input_text` (printable ASCII, 1-500 chars, into a focused field), or `press_key` (back, home, enter, tab, ...). `open_url` and `launch_app` start things.
3. Verify with `ui_tree` (cheap) or `screenshot` (when layout or visuals matter). Compare against what you expected. If nothing changed, do not repeat blindly: re-read the tree, check for a dialog or keyboard, then try once more or ask.
4. Keep a short log of steps and results; report the first deviation with the screen state.

## Safety rules
- Never type passwords, PINs, one-time codes, card numbers or other secrets. When a flow needs one, ask the user to enter it on the phone themselves.
- Ask the user first, and wait for a yes, before anything irreversible or with side effects: purchases or subscriptions, sending messages, emails or posts, deleting data, payments or transfers, changing account or system settings, granting permissions.
- Do not open banking, password-manager or messaging content beyond what the task needs.
- Screenshots and UI trees can show private data. Summarize; do not repeat it.
- Do not try to turn AI access on, bypass the lock screen, or use power or lock keys. Stay under 30 calls per minute.
