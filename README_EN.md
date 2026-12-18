# 米客 A14｜CustoMIUIzer A14

[简体中文](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/blob/main/README.md) | English

System UI and interaction customization for **HyperOS 1 / Android 14 / arm64-v8a**, requiring **libxposed API 102 or later**.

[Download official APK](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/releases/download/706-r2612.7/CustoMIUIzer-A14-r2612.7.apk) · [Release notes](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/releases/tag/706-r2612.7) · [Changelog](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/blob/main/CHANGELOG.md)

[Telegram community](https://t.me/customiuizerA14)

## Current stable release

`r2612.7` · versionCode `706` · `tv.withaibuild.customiuizer.r14`

APK: `CustoMIUIzer-A14-r2612.7.apk` (6,576,769 bytes)

SHA-256: `f219dc95b194b3c8a5b836c108248b4d589e37d912c16b7a55d31fd1cdd23443`

[Source commit](https://github.com/thetvplus/customiuizer-a14/commit/a7b6a856155bf7b14fccfe3530bcaa274bd333fd): `a7b6a856155bf7b14fccfe3530bcaa274bd333fd`

## Changes

Changes since r2612.6:

- Added an option to replace “Manage space” with the system's “Clear all data” confirmation. Enable it under App management and restart Security. Enabling it does not delete data.
- Fixed a problem restoring Xiaomi updater services. Reboot after upgrading, then select “Open system update” to check the services. If the original record is missing, review the list before confirming a reset.
- Hold Power again to turn off Quick flashlight without changing raise-to-wake settings. Double-pressing Volume Down for the flashlight leaves the camera key unchanged.
- Reduced redundant battery and temperature polling. Fixed readings that failed to resume, missing lock screen icons and incorrect second-row network speed tint.

## Installation and compatibility

1. Install the official APK; updates with the same signature preserve app data.
2. Enable the module in your Xposed framework and select the required scope.
3. Restart the affected processes or device and follow the settings instructions.

Other Android / HyperOS major versions are unsupported. Do not enable alongside upstream or another CustoMIUIzer fork.

[Published usage guide](https://github.com/thetvplus/customiuizer-a14/blob/a7b6a856155bf7b14fccfe3530bcaa274bd333fd/README_EN.md) · [Published compatibility matrix](https://github.com/thetvplus/customiuizer-a14/blob/a7b6a856155bf7b14fccfe3530bcaa274bd333fd/COMPATIBILITY.md) · [Project home](https://github.com/thetvplus/customiuizer-a14/blob/main/README_EN.md)

This repository documents published downloads. Unreleased development changes do not describe this APK or its device acceptance.
