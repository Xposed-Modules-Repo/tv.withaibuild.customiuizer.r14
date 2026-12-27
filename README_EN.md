# 米客 A14｜CustoMIUIzer A14

[简体中文](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/blob/main/README.md) | English

System UI and interaction customization for **HyperOS 1 / Android 14 / arm64-v8a**, requiring **libxposed API 102 or later**.

[Download official APK](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/releases/download/710-r2612/CustoMIUIzer-A14-r2612.apk) · [Release notes](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/releases/tag/710-r2612) · [Changelog](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/blob/main/CHANGELOG.md)

[Telegram community](https://t.me/customiuizerA14)

## Current stable release

`r2612` · versionCode `710` · `tv.withaibuild.customiuizer.r14`

APK: `CustoMIUIzer-A14-r2612.apk` (6,671,562 bytes)

SHA-256: `2f5c408f213df01faf5a77fb519eccb38b2057bd84e7eada9be0731cdb3c4490`

[Source commit](https://github.com/thetvplus/customiuizer-a14/commit/ed7642a64db2a2746707c7744b654eba4813d58a): `ed7642a64db2a2746707c7744b654eba4813d58a`

## Changes

Monthly release r2612.

- Choose the new Vintage theme or Arabic interface. Updating in place keeps your settings. Restore supports A14 CUI2 backups only.
- iOS Deck stays stacked with a floating window and discards stale card positions on rotation. Improved multi-window controls, launcher gestures and Dock behavior.
- Adjust status bar rows, spacing and contents independently. Control Center can show its own battery percentage. Fixed a SystemUI crash when showing brightness percentages on some devices.
- If System Update fails to open, inspect the updater services and restore their defaults without an old record or loss of updater data.
- Open links from selected apps in the default browser, enable NFC for Xiaomi card use, reach the system clear-data prompt directly or remove static wallpaper dimming.
- Automatic VPN retries failed connections and respects manual disconnects. Improved per-app volume restoration and fixed screenshot, location and audio capture rules that could outlive their switches. Restart the device after upgrading.

## Installation and compatibility

1. Install the official APK; updates with the same signature preserve app data.
2. Enable the module in your Xposed framework and select the required scope.
3. Restart the affected processes or device and follow the settings instructions.

Other Android / HyperOS major versions are unsupported. Do not enable alongside upstream or another CustoMIUIzer fork.

[Published usage guide](https://github.com/thetvplus/customiuizer-a14/blob/ed7642a64db2a2746707c7744b654eba4813d58a/README_EN.md) · [Published compatibility matrix](https://github.com/thetvplus/customiuizer-a14/blob/ed7642a64db2a2746707c7744b654eba4813d58a/COMPATIBILITY.md) · [Project home](https://github.com/thetvplus/customiuizer-a14/blob/main/README_EN.md)

This repository documents published downloads. Unreleased development changes do not describe this APK or its device acceptance.

<img src="https://raw.githubusercontent.com/thetvplus/customiuizer-a14/ed7642a64db2a2746707c7744b654eba4813d58a/app/src/main/res/drawable-nodpi/wechat_donation_code.webp" alt="WeChat donation code" width="320">
