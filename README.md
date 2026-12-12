# CHX ANTICHEAT — Android source project

Kotlin / Android Studio project. Minimum Android 8.0 (API 26), target SDK 35.

## Features
- Root and temporary-root *indicators*: common `su` paths, Magisk/KernelSU/APatch artifact paths and package presence, build tags/type, and visible mount hints.
- Heuristic artifact checks that may remain after an uninstall/unroot, where readable artifacts still exist.
- SHA-256 baseline for a user-selected folder via Storage Access Framework, then comparison for modified, missing, and added files.
- Today's screen-interactive duration using Android UsageStats events (Android 9/API 28+); requires user to grant Usage Access in Settings.
- Basic package-installed check for Free Fire and Free Fire MAX.

## Build
1. Open this folder in Android Studio.
2. Use JDK 17 and allow Gradle sync.
3. Build > Build Bundle(s) / APK(s) > Build APK(s).

## Important limitations
- A normal third-party app cannot reliably determine that a phone was previously rooted if root was removed and all artifacts/logs were erased. It can only report artifacts it can still observe. Hidden root and kernel-level modifications may evade checks.
- Root scan is heuristic, not a certification. A clean result means no checked indicator was found, not proof of a clean device.
- Android restricts access to private game data such as `/data/user/0/<package>`. The SHA-256 scan only covers the folder selected by the user and files Android permits the app to read.
- SHA-256 compares against the locally created baseline. It does not prove that the baseline itself is official or trustworthy.
- Screen-active time requires the user to manually grant Usage Access. It reports today's device screen interactive time based on Android usage events. Usage history availability varies by Android version/manufacturer; Android 8 devices will show an unsupported message for this screen-event method.
- This app is an audit utility. It does not modify game files or bypass game security.
