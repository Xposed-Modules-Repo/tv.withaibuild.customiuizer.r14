# 米客 A14｜CustoMIUIzer A14

[简体中文](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/blob/main/README.md) | English

System UI and interaction customization for **HyperOS 1 / Android 14 / arm64-v8a**, requiring **libxposed API 102 or later**.

[Download official APK](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/releases/download/705-r2612.6/CustoMIUIzer-A14-r2612.6.apk) · [Release notes](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/releases/tag/705-r2612.6) · [Changelog](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/blob/main/CHANGELOG.md)

[Telegram community](https://t.me/customiuizerA14)

## Current stable release

`r2612.6` · versionCode `705` · `tv.withaibuild.customiuizer.r14`

APK: `CustoMIUIzer-A14-r2612.6.apk` (6,546,805 bytes)

SHA-256: `aba331d246de63995b0cc73126dfc76fba80a305d5c3f4ae85d9eceaf1f3c4ac`

[Source commit](https://github.com/thetvplus/customiuizer-a14/commit/e238ada4368aa7a36fdebcc56070dbd8aa39c151): `e238ada4368aa7a36fdebcc56070dbd8aa39c151`

## Changes

Changes since r2612.5:

- Added “Remove extra wallpaper dimming” for still wallpapers on the Home and Lock screens. Include Xiaomi Wallpaper in the module scope and reboot after enabling the option.
- Fixed the portrait status bar appearing beside landscape iOS Deck cards. The bar returns when you leave Recents or rotate back to portrait.
- Auto VPN can retry a failed connection when you return to an app. Manual disconnections still pause automation.
- Fixed backups failing to restore immediately after an overwrite. Only CUI2 backups from A14 are supported.
- Fixed options that could keep affecting wallpaper zoom, blur, brightness and app choosers after being turned off.

## Installation and compatibility

1. Install the official APK; updates with the same signature preserve app data.
2. Enable the module in your Xposed framework and select the required scope.
3. Restart the affected processes or device and follow the settings instructions.

Other Android / HyperOS major versions are unsupported. Do not enable alongside upstream or another CustoMIUIzer fork.

[Published usage guide](https://github.com/thetvplus/customiuizer-a14/blob/e238ada4368aa7a36fdebcc56070dbd8aa39c151/README_EN.md) · [Published compatibility matrix](https://github.com/thetvplus/customiuizer-a14/blob/e238ada4368aa7a36fdebcc56070dbd8aa39c151/COMPATIBILITY.md) · [Project home](https://github.com/thetvplus/customiuizer-a14/blob/main/README_EN.md)

This repository documents published downloads. Unreleased development changes do not describe this APK or its device acceptance.
