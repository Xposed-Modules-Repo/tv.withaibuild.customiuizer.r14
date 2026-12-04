# 米客 A14｜CustoMIUIzer A14

[简体中文](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/blob/main/README.md) | English

System UI and interaction customization for **HyperOS 1 / Android 14 / arm64-v8a**, requiring **libxposed API 102 or later**.

[Download official APK](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/releases/download/701-r2612.2/CustoMIUIzer-A14-r2612.2.apk) · [Release notes](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/releases/tag/701-r2612.2) · [Changelog](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/blob/main/CHANGELOG.md)

[Telegram community](https://t.me/customiuizerA14)

## Current stable release

`r2612.2` · versionCode `701` · `tv.withaibuild.customiuizer.r14`

APK: `CustoMIUIzer-A14-r2612.2.apk` (6,435,097 bytes)

SHA-256: `3e78ca57f1716dc6da1e973b1d85ebcfcec0fc7587dba934ce336567af4bfc44`

[Source commit](https://github.com/thetvplus/customiuizer-a14/commit/a4060c274ef1e168a6ac073b630c5ca6e6df104e): `a4060c274ef1e168a6ac073b630c5ca6e6df104e`

## Changes

Changes since r2612.1:

- Reworked the dual-row status bar. Set the row heights and gap separately, and choose a row for the clock, notifications, battery readings and network speed. Restart System UI after switching between single and dual rows.
- Choose System, Duo, iOS or Custom under System → Status bar → Battery icon style. Battery readings shrink to fit narrow lanes while leaving room for a notification icon in the same lane.
- System → Screen adds Smallest width and a system contrast entry. The network speed page can toggle the native indicator and keeps your detailed formatting settings when it is off.
- Enable weather in the notification shade independently. Control Center can show the actual state after toggling a tile. Fixed a theme-font reset after changing the lock screen wallpaper from some third-party apps.
- Install over your existing version to keep your settings. If Dynamic Island fails to appear or return, check its mode, app lists and return settings, then restart the affected processes.

## Installation and compatibility

1. Install the official APK; updates with the same signature preserve app data.
2. Enable the module in your Xposed framework and select the required scope.
3. Restart the affected processes or device and follow the settings instructions.

Other Android / HyperOS major versions are unsupported. Do not enable alongside upstream or another CustoMIUIzer fork.

[Published usage guide](https://github.com/thetvplus/customiuizer-a14/blob/a4060c274ef1e168a6ac073b630c5ca6e6df104e/README_EN.md) · [Published compatibility matrix](https://github.com/thetvplus/customiuizer-a14/blob/a4060c274ef1e168a6ac073b630c5ca6e6df104e/COMPATIBILITY.md) · [Project home](https://github.com/thetvplus/customiuizer-a14/blob/main/README_EN.md)

This repository documents published downloads. Unreleased development changes do not describe this APK or its device acceptance.
