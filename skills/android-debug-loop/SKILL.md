---
name: android-debug-loop
description: Build the Android app in the current project, install it on the user's paired RoamTerm phone, launch it, watch logcat and crash reports, fix problems and repeat. Use when the user wants to run, test or debug their app on their real phone.
---
# Android debug loop on the paired phone

Uses the roamterm MCP tools. AI access is off by default and only the user can turn it on in the RoamTerm app on the phone. Never try to get around a refusal, the `shell` deny-list or the rate limit (30 calls per minute).

## Before the loop
1. Call `setup_status`. If `ready` is false, tell the user its `next_step` and stop until it is done. If any later tool call fails, call `setup_status` first.
2. Call `device_status` to confirm the phone, Android version and ADB state.
3. Find the package name from the project: `applicationId` in `app/build.gradle(.kts)`, `android/app/build.gradle(.kts)` (Flutter, React Native) or `package` in AndroidManifest.xml. Debug builds may add a suffix (`applicationIdSuffix`); check with `list_packages` (`filter` set to the base name) after install.

## Loop
1. Build a debug APK from the project root:
   - Gradle: `./gradlew assembleDebug` (Windows `gradlew.bat assembleDebug`); output `app/build/outputs/apk/debug/*.apk`. With flavors use `assembleFlavorDebug` and `.../apk/<flavor>/debug/`.
   - Flutter: `flutter build apk --debug` (add `--flavor <f>` if the project uses flavors); output `build/app/outputs/flutter-apk/app-debug.apk` (or `app-<flavor>-debug.apk`).
   - React Native: `cd android && ./gradlew assembleDebug`; output `android/app/build/outputs/apk/debug/app-debug.apk`.
   Locate the file with a file search; if several APKs exist, pick the newest debug one. Use an absolute path.
2. `install_apk` with that path (replace on).
3. `launch_app` with the package (add `activity` only if the launcher activity does not start).
4. Wait a few seconds, then `crash_report` (package set) and `logcat_search` (package set, `level` W or E, `since_minutes` 5). Use `ui_tree` or `screenshot` to confirm the app reached the expected screen.
5. If something is wrong: read the trace, fix the code, and go back to step 1. Stop after three failed attempts at the same problem and ask the user.

## Rules
- Install only APKs built from the user's own project, never downloaded ones.
- Screenshots, logs and UI trees may contain private data. Summarize, do not paste them.
- Use `stop_app` to restart cleanly; do not use `shell` for things a dedicated tool does.
- Remind the user that they can cut AI access at any time on the phone.
