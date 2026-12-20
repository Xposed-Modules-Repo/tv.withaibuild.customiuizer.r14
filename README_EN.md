# 米客 A14｜CustoMIUIzer A14

[简体中文](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/blob/main/README.md) | English

System UI and interaction customization for **HyperOS 1 / Android 14 / arm64-v8a**, requiring **libxposed API 102 or later**.

[Download official APK](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/releases/download/707-r2612.8/CustoMIUIzer-A14-r2612.8.apk) · [Release notes](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/releases/tag/707-r2612.8) · [Changelog](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/blob/main/CHANGELOG.md)

[Telegram community](https://t.me/customiuizerA14)

## Current stable release

`r2612.8` · versionCode `707` · `tv.withaibuild.customiuizer.r14`

APK: `CustoMIUIzer-A14-r2612.8.apk` (6,607,217 bytes)

SHA-256: `0fe605db090e37c6708257bff62b62b5a009379dc951de1aed001b0b28923c95`

[Source commit](https://github.com/thetvplus/customiuizer-a14/commit/b303173cd4c7c704942471bff8a7b4a238674f69): `b303173cd4c7c704942471bff8a7b4a238674f69`

## Changes

Changes since r2612.7:

- Added “Always show battery percentage” under System → Control Center. It is off by default. Restart System UI after enabling it. The status bar and lock screen keep their own settings.
- Fixed maintenance switches getting stuck after system app upgrades. Restores preserve later manual changes. “Open system update” checks the daily job service first.
- Fixed VPN reconnections after manual disconnects, Wi-Fi rules disconnecting a new session, and stale location rules changing location settings.
- Fixed battery exemptions being lost after sleep and audio capture continuing after the visualizer was turned off. Reboot after upgrading.

## Installation and compatibility

1. Install the official APK; updates with the same signature preserve app data.
2. Enable the module in your Xposed framework and select the required scope.
3. Restart the affected processes or device and follow the settings instructions.

Other Android / HyperOS major versions are unsupported. Do not enable alongside upstream or another CustoMIUIzer fork.

[Published usage guide](https://github.com/thetvplus/customiuizer-a14/blob/b303173cd4c7c704942471bff8a7b4a238674f69/README_EN.md) · [Published compatibility matrix](https://github.com/thetvplus/customiuizer-a14/blob/b303173cd4c7c704942471bff8a7b4a238674f69/COMPATIBILITY.md) · [Project home](https://github.com/thetvplus/customiuizer-a14/blob/main/README_EN.md)

This repository documents published downloads. Unreleased development changes do not describe this APK or its device acceptance.

<img src="https://raw.githubusercontent.com/thetvplus/customiuizer-a14/b303173cd4c7c704942471bff8a7b4a238674f69/app/src/main/res/drawable-nodpi/wechat_donation_code.webp" alt="WeChat donation code" width="320">
