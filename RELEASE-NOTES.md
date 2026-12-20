# Sparky Bluetooth v1.7

Big revamp: direct one-touch connect/disconnect from the widget.

- Tap a widget device to connect it, tap again to disconnect it
- Direct attempt uses the A2DP profile first, then headset, via hidden profile methods reached by reflection
- If Android blocks the direct attempt, the app requests companion-device association for that device (system prompt) and retries once
- If that still fails, or companion access is declined, it opens Bluetooth settings with a plain message
- 4x1 home-screen widget (targetCellWidth 4, targetCellHeight 1, min 250x40dp, resizable horizontally, no polling)
- Duplicate devices fixed and more device icons, carried over from v1.4
- Launcher/round icon PNGs at all densities (no adaptive-icon entry in this APK, legacy PNG is used)
- No internet, account, ads, tracking, polling, wake lock or foreground service

Limits and risks:

- Best effort only: hidden profile connect/disconnect may be blocked by Android/OEM policy, and non-audio devices may not respond to A2DP/headset profiles
- A successful direct call means Android accepted the request, not that connection finished; widget refreshes after about 900ms and on connect/disconnect broadcasts
- Companion association needs user approval in the Android prompt; older Android versions may not support the association APIs used and fall back to settings
- In-app help text still says direct connect/disconnect needs Android 17 APIs; that wording is stale in v1.7 and should be fixed next build
- Widget receiver is exported so Android can deliver widget/Bluetooth broadcasts; other apps could in theory trigger a refresh or fake state broadcast, so treat connected state as best effort

APK: `Sparky-Bluetooth.apk`, 38,577 bytes, SHA-256 `7512b0facbe5a448a375d99cd2b9281c64fca766a2b15607c03ff61905ebf116`.
Package `com.mark.sparkybluetooth`, versionCode 8, versionName 1.7, minSdk 26, targetSdk 35.
Permissions: legacy `BLUETOOTH` up to Android 11 and `BLUETOOTH_CONNECT` only. No new permission for one-touch connect; companion association is a system prompt, not a manifest permission.
Debug-signed (same certificate as earlier Sparky builds, installs over v1.4) for personal/testing use, not Play Store. Not device tested yet.
