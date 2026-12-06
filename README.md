# RoamTerm plugin for Claude Code and Grok Build

Lets Claude Code or Grok Build look at and control **your own Android phone**, paired with RoamTerm, over RoamTerm's end-to-end encrypted ADB tunnel: screenshots, logcat search, crash reports, UI tree, taps and typing, app launch, APK installs. Website: https://roamterm.com, docs: https://roamterm.com/en/docs/mcp/

**Pro required.** The MCP feature is part of RoamTerm Pro, a paid subscription in the RoamTerm app.

**Needs the RoamTerm agent 0.18 or newer** on your computer (free download: https://roamterm.com/en/docs/install-agent/). This plugin ships no binary of its own; it starts the `roamterm` command the agent installs.

## What this plugin runs, sends and fetches
- The plugin contains no code. It declares one MCP server (`.mcp.json`) that starts the **locally installed `roamterm` binary** as `roamterm mcp` (stdio).
- That binary talks to the **RoamTerm agent running on your computer** over a local socket. If the agent is not running, `roamterm mcp` still starts, prints a hint on stderr, and the `setup_status` tool says what is missing.
- The agent talks to **your own paired phone**, end to end encrypted, through RoamTerm's relay (relay.roamterm.com). The relay cannot read the content.
- The plugin itself downloads nothing and contacts no server; `relay.roamterm.com` is listed under network hosts because the agent (not the plugin) uses it.
- What a tool returns (screenshots, screen text, log lines, command output) goes into your Claude Code or Grok Build conversation like any other tool result, so it is sent to the model by that coding agent.
- Every phone tool call is written to an audit log on your computer: `~/.roamterm/logs/ai-audit.jsonl` (tool, phone, shortened arguments such as shell commands, package names and URLs, result; screenshots, logs, UI trees, command output and typed text are never written to it). The phone shows each call live. `setup_status` only reads local setup state (agent, paired phone names and switches, adb path), never reaches the phone and is not logged.

## Safety
AI access is **off by default** and can only be switched on in the RoamTerm app on the phone ("Allow AI access"). One tap on the phone cuts it. Shell commands pass a deny-list; calls are rate limited. Screenshots, UI trees and logs may contain private data: enable access only while you watch.

## Requirements
1. RoamTerm agent installed on the computer and started (`roamterm run`), phone paired (`roamterm pair`), so that `roamterm` is on PATH.
2. `adb` (Android platform-tools) on PATH, or `ROAMTERM_ADB_BIN`.
3. On the phone: ADB tunnel on, then **Allow AI access**.

Run `/roamterm:setup` and the plugin checks all of this with the `setup_status` tool.

## Install in Claude Code
```
/plugin marketplace add alidemirci2307/roamterm-claude-plugin
/plugin install roamterm@roamterm
```
or from a terminal:
```
claude plugin marketplace add alidemirci2307/roamterm-claude-plugin
claude plugin install roamterm@roamterm
```

## Install in Grok Build
One command from a terminal:
```
grok plugin install alidemirci2307/roamterm-claude-plugin --trust
```
or through the marketplace (also browsable with `/marketplace` inside Grok Build):
```
grok plugin marketplace add alidemirci2307/roamterm-claude-plugin
grok plugin install roamterm --trust
```
`--trust` is required: Grok Build keeps a plugin's MCP server blocked until you trust it. Start a new session (or press `r` in the Plugins tab of `/plugins`) to load it; `/mcps` should list `roamterm`. If the plugin is installed but not loaded, enable it with `grok plugin enable roamterm`.

## Commands and skills
Grok Build shows the commands without the `roamterm:` prefix (`/setup`, `/crash`, `/screen`) unless another command has the same name.
- `/roamterm:setup` walks through setup one step at a time.
- `/roamterm:crash [package]` finds the newest crash or ANR and the likely cause.
- `/roamterm:screen` screenshot plus summary of the current screen.
- Skills: `android-debug-loop` (build, install, launch, watch, fix), `phone-ui-testing` (verified taps and typing), `ask-phone` (questions on the phone).

## Tools (from `roamterm mcp`)
`setup_status` setup check, works with everything off · `list_devices` paired phones · `device_status` ADB state, Android version, battery · `adb_connect` / `adb_disconnect` ADB tunnel · `screenshot` PNG of the screen · `logcat_tail` recent log lines · `logcat_search` regex search of the log · `crash_report` newest crashes and ANRs with stack traces · `ui_tree` compact UI tree with tap coordinates · `tap` · `swipe` · `input_text` type into the focused field · `press_key` · `launch_app` · `stop_app` · `list_packages` · `app_info` · `open_url` open http(s) URL · `install_apk` install an APK from the computer · `shell` one non-interactive command (deny-listed) · `ask_phone` ask you a question on the phone.

## Privacy and support
Privacy policy: https://roamterm.com/en/privacy/ · Support: support@roamterm.com · License: MIT.

## Source
This repository is a mirror of `apps/claude-plugin/` in the RoamTerm monorepo; changes land there first. The `roamterm` agent itself is distributed from https://roamterm.com.
