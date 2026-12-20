# Sparky Bluetooth

4x1 home-screen widget for up to four paired Bluetooth devices.

> **One-touch connect/disconnect where Android allows it.** Connected devices first, duplicate devices shown once, more device icons.

## Download

Download **Sparky-Bluetooth.apk** from the **Releases** page of this repository. Check the SHA-256 in `SHA256SUMS.txt` before installing. Sideloaded APK, not on Google Play unless stated otherwise.

## Screenshots

![Sparky Bluetooth icon](screenshots/icon.png)

App icon. Device screenshots to be added.

## Privacy

No internet, account, ads, tracking, polling, wake lock or foreground service.

## Features


- 4x1 home-screen widget (resizable horizontally)
- Launcher icon at all densities (Bluetooth rune with Sparky bolt)
- Pick up to four paired devices in the app
- Connected devices shown first with a green tile
- Duplicate devices fixed: same-name/alias entries are shown once, connected entry wins
- More device icons: buds/headphones, Cubinote/printer, Shield/TV, Toyota/Touch&Go car and watch by name, plus speakers, car audio, watches, phones and computers where Android reports the device class
- One-touch connect/disconnect: tapping a widget device tries the A2DP then headset Bluetooth profile directly
- If Android blocks the direct attempt, it asks for companion-device association for that device and retries once, then opens Bluetooth settings
- No internet, account, ads, tracking, polling, wake lock or foreground service
- Updates on Bluetooth connect/disconnect broadcasts, app open, or manual refresh

## Limits


Direct connect/disconnect is best effort, not guaranteed. It calls hidden A2DP/headset profile `connect`/`disconnect` methods by reflection; Android or the phone maker may block those calls, and non-audio devices (for example some printers, watches and car systems) may not respond to either profile. A successful call only means Android accepted the request, not that the device has finished connecting. If the direct attempt fails, the app requests companion-device association for that one device (system prompt, user can decline) and retries once, then opens Bluetooth settings.

Note: the in-app help text in v1.7 still says direct connect/disconnect needs Android 17 APIs. That wording is stale for this build and should be fixed in the next build; the widget itself attempts direct connect/disconnect first.

Connected state uses Android Bluetooth broadcasts plus a best-effort connected check. Some devices may show as paired until a connect/disconnect broadcast is seen.

## Permissions


- `BLUETOOTH_CONNECT` on Android 12 and above, to read paired device names/state and attempt profile connect/disconnect
- Legacy `BLUETOOTH` up to Android 11

No location, internet, storage, contacts, microphone, camera or accessibility permission. Companion-device association is not a manifest permission: Android shows its own prompt for the chosen device, and declining falls back to Bluetooth settings.

## Build


Requires JDK 17 and Android SDK platform 35/build-tools 35.0.0.

```bash
export ANDROID_HOME=/path/to/android-sdk
./build.sh
```

Without `KEYSTORE` set this produces an unsigned aligned APK. To sign with your own keystore:

```bash
KEYSTORE=/path/to/your.keystore ./build.sh
```

Passwords are prompted by `apksigner` and are not stored in the repo.

## Licence


MIT. See `LICENSE`.

Sparky Bluetooth is an original clean-room app inspired by the idea of a Bluetooth home-screen widget. It does not use HaraldDeck code, name, icon or assets.

## Download


See GitHub Releases for `Sparky-Bluetooth.apk` v1.7. The release APK is debug-signed for personal/testing use, not Play Store. Check the SHA-256 in `SHA256SUMS.txt`.
