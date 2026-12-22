# 米客 A14｜CustoMIUIzer A14

[简体中文](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/blob/main/README.md) | English

System UI and interaction customization for **HyperOS 1 / Android 14 / arm64-v8a**, requiring **libxposed API 102 or later**.

[Download official APK](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/releases/download/708-r2612.9/CustoMIUIzer-A14-r2612.9.apk) · [Release notes](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/releases/tag/708-r2612.9) · [Changelog](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/blob/main/CHANGELOG.md)

[Telegram community](https://t.me/customiuizerA14)

## Current stable release

`r2612.9` · versionCode `708` · `tv.withaibuild.customiuizer.r14`

APK: `CustoMIUIzer-A14-r2612.9.apk` (6,616,081 bytes)

SHA-256: `e5ac2470725114fa3d6b29a2d9eec81c84504e4f54e875c82bc1a3dc4643f5b7`

[Source commit](https://github.com/thetvplus/customiuizer-a14/commit/29b42e6e63a2a53339761a38d7b79efeaedf58fc): `29b42e6e63a2a53339761a38d7b79efeaedf58fc`

## Changes

Changes since r2612.8:

- If System update stopped opening after you disabled services in an earlier version, use “Restore update service defaults” to review restrictions and confirm the reset. It works without a saved record and keeps Updater data.
- Choose which system and third-party apps open web links in your default browser. Search by app or package name. Xiaomi quick cards can also turn NFC on temporarily. Both options are off by default. Restart the device after first enabling them.
- Fixed floating windows opened from notifications and tiles, and multi-window controls in Recents. Turning off orientation lock or removing its tile returns rotation control to the system.

## Installation and compatibility

1. Install the official APK; updates with the same signature preserve app data.
2. Enable the module in your Xposed framework and select the required scope.
3. Restart the affected processes or device and follow the settings instructions.

Other Android / HyperOS major versions are unsupported. Do not enable alongside upstream or another CustoMIUIzer fork.

[Published usage guide](https://github.com/thetvplus/customiuizer-a14/blob/29b42e6e63a2a53339761a38d7b79efeaedf58fc/README_EN.md) · [Published compatibility matrix](https://github.com/thetvplus/customiuizer-a14/blob/29b42e6e63a2a53339761a38d7b79efeaedf58fc/COMPATIBILITY.md) · [Project home](https://github.com/thetvplus/customiuizer-a14/blob/main/README_EN.md)

This repository documents published downloads. Unreleased development changes do not describe this APK or its device acceptance.

<img src="https://raw.githubusercontent.com/thetvplus/customiuizer-a14/29b42e6e63a2a53339761a38d7b79efeaedf58fc/app/src/main/res/drawable-nodpi/wechat_donation_code.webp" alt="WeChat donation code" width="320">
