# 米客 A14｜CustoMIUIzer A14

[简体中文](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/blob/main/README.md) | English

System UI and interaction customization for **HyperOS 1 / Android 14 / arm64-v8a**, requiring **libxposed API 102 or later**.

[Download official APK](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/releases/download/709-r2612.10/CustoMIUIzer-A14-r2612.10.apk) · [Release notes](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/releases/tag/709-r2612.10) · [Changelog](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/blob/main/CHANGELOG.md)

[Telegram community](https://t.me/customiuizerA14)

## Current stable release

`r2612.10` · versionCode `709` · `tv.withaibuild.customiuizer.r14`

APK: `CustoMIUIzer-A14-r2612.10.apk` (6,616,249 bytes)

SHA-256: `c74816fd58a39414ca7a8bf167574cccf04404db4070109d74671e5248e0057b`

[Source commit](https://github.com/thetvplus/customiuizer-a14/commit/9ebc06c85a1916ae05186561c65eda9893714d99): `9ebc06c85a1916ae05186561c65eda9893714d99`

## Changes

Changes since r2612.9:

- iOS Deck now stays stacked when a floating window opens. Cards use the correct positions after rotation and need fewer layout passes as they settle.
- Turning off screenshot customization restores system defaults for new screenshots. Custom quality applies only to the screenshot being saved.
- The music visualizer stops requesting frames sooner when idle. The hidden apps page requests the list again if the launcher has yet to respond when the page is recreated.

## Installation and compatibility

1. Install the official APK; updates with the same signature preserve app data.
2. Enable the module in your Xposed framework and select the required scope.
3. Restart the affected processes or device and follow the settings instructions.

Other Android / HyperOS major versions are unsupported. Do not enable alongside upstream or another CustoMIUIzer fork.

[Published usage guide](https://github.com/thetvplus/customiuizer-a14/blob/9ebc06c85a1916ae05186561c65eda9893714d99/README_EN.md) · [Published compatibility matrix](https://github.com/thetvplus/customiuizer-a14/blob/9ebc06c85a1916ae05186561c65eda9893714d99/COMPATIBILITY.md) · [Project home](https://github.com/thetvplus/customiuizer-a14/blob/main/README_EN.md)

This repository documents published downloads. Unreleased development changes do not describe this APK or its device acceptance.

<img src="https://raw.githubusercontent.com/thetvplus/customiuizer-a14/9ebc06c85a1916ae05186561c65eda9893714d99/app/src/main/res/drawable-nodpi/wechat_donation_code.webp" alt="WeChat donation code" width="320">
