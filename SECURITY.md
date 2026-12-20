# Security

Sparky Bluetooth has no internet permission, account, ads or tracking. It reads paired Bluetooth device names/state locally after Bluetooth permission and stores selected/connected device addresses in private app preferences for the widget. Tapping a widget device attempts A2DP/headset profile connect/disconnect by reflection; if blocked, Android may show a companion-device association prompt for that device before one retry, otherwise Bluetooth settings opens. No device data leaves the phone.

Never commit keystores, passwords, tokens or local SDK paths. Release APKs should be signed with a keystore kept offline or in a password manager.

The widget broadcast receiver is exported for widget and Bluetooth state broadcasts. Treat displayed connected state as best effort, as another app could potentially trigger refresh/state broadcasts.
