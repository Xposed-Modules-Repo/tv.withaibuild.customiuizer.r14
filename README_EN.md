# 米客 A14｜CustoMIUIzer A14

[简体中文](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/blob/main/README.md) | English

System UI and interaction customization for **HyperOS 1 / Android 14 / arm64-v8a**, requiring **libxposed API 102 or later**.

[Download official APK](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/releases/download/711-r2701.1/CustoMIUIzer-A14-r2701.1.apk) · [Release notes](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/releases/tag/711-r2701.1) · [Changelog](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/blob/main/CHANGELOG.md)

[Telegram community](https://t.me/customiuizerA14)

## Current stable release

`r2701.1` · versionCode `711` · `tv.withaibuild.customiuizer.r14`

APK: `CustoMIUIzer-A14-r2701.1.apk` (6,723,134 bytes)

SHA-256: `70a446a70ce98e8d8a2ac3828350408f792dc3d6d6b32c1a773799739c3a421b`

[Source commit](https://github.com/thetvplus/customiuizer-a14/commit/fea9fa5150354408017fbcdb15140bf5bee8cf26): `fea9fa5150354408017fbcdb15140bf5bee8cf26`

## Changes

Changes since r2612:

- Automatic VPN can now skip selected Wi-Fi networks, all Wi-Fi or mobile data, or connect only on the networks you choose. Fixed an issue that could bring some VPN clients to the foreground during connection.
- An earlier gesture can no longer overwrite a newer brightness setting on the same display. Configure each lock screen long press separately and restore the original tap action by turning it off.
- The mobile data toggle follows the selected data SIM. Stacked signal indicators return to the system icons when a SIM is hidden or disabled.
- Fixed stale album art on the lock screen and Dynamic Island after track changes. Per-app volume now respects manual adjustments in the volume panel and Control Center.
- An optional setting cancels ADB installs when a missing component would cause Security to crash. We recommend restarting the device after upgrading.

## Installation and compatibility

1. Install the official APK; updates with the same signature preserve app data.
2. Enable the module in your Xposed framework and select the required scope.
3. Restart the affected processes or device and follow the settings instructions.

Other Android / HyperOS major versions are unsupported. Do not enable alongside upstream or another CustoMIUIzer fork.

[Published usage guide](https://github.com/thetvplus/customiuizer-a14/blob/fea9fa5150354408017fbcdb15140bf5bee8cf26/README_EN.md) · [Published compatibility matrix](https://github.com/thetvplus/customiuizer-a14/blob/fea9fa5150354408017fbcdb15140bf5bee8cf26/COMPATIBILITY.md) · [Project home](https://github.com/thetvplus/customiuizer-a14/blob/main/README_EN.md)

This repository documents published downloads. Unreleased development changes do not describe this APK or its device acceptance.

<img src="https://raw.githubusercontent.com/thetvplus/customiuizer-a14/fea9fa5150354408017fbcdb15140bf5bee8cf26/app/src/main/res/drawable-nodpi/wechat_donation_code.webp" alt="WeChat donation code" width="320">
