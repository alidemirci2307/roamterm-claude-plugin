---
description: Find the newest crash or ANR on the phone, explain the cause and point to the source file. Optional argument is the app package name.
argument-hint: "[package]"
---
Investigate the newest crash on the user's paired phone. Package filter: "$ARGUMENTS" (if empty, use the package name from the current project, such as `applicationId` in `android/app/build.gradle(.kts)` or `app/build.gradle(.kts)`, or `package` in AndroidManifest.xml; if none is found, search without a filter).

1. Call `crash_report` with the package (if known), `max_blocks` 3. If a call fails or says AI access, ADB or the agent is off, call `setup_status` and tell the user its `next_step`; do not retry blindly.
2. Pick the newest block. Say in plain words: what crashed (exception, ANR or native signal), in which process and thread, and the most likely cause.
3. Find the frames that belong to the user's own code (the app's package name). Search the current project for those classes or files with Grep/Glob and name `path:line` where possible. For Flutter or React Native, also look for Dart or JS frames in the lines before the crash.
4. If the trace is not enough, use `logcat_search` (same package, `level` W, `since_minutes` 10) for context.
5. Suggest a concrete fix. Do not edit files unless the user asks.

Crash logs can contain private data; quote only the lines needed.
