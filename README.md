# 米客 A14｜CustoMIUIzer A14

简体中文 | [English](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/blob/main/README_EN.md)

面向 **HyperOS 1 / Android 14 / arm64-v8a** 的系统界面与交互定制模块，需要 **libxposed API 102 或更高版本**。

[下载正式 APK](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/releases/download/705-r2612.6/CustoMIUIzer-A14-r2612.6.apk) · [发行说明](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/releases/tag/705-r2612.6) · [更新记录](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/blob/main/CHANGELOG_CN.md)

[Telegram 交流群](https://t.me/customiuizerA14)

## 当前正式版

`r2612.6` · versionCode `705` · `tv.withaibuild.customiuizer.r14`

APK: `CustoMIUIzer-A14-r2612.6.apk` (6,546,805 bytes)

SHA-256: `aba331d246de63995b0cc73126dfc76fba80a305d5c3f4ae85d9eceaf1f3c4ac`

[源码提交](https://github.com/thetvplus/customiuizer-a14/commit/e238ada4368aa7a36fdebcc56070dbd8aa39c151): `e238ada4368aa7a36fdebcc56070dbd8aa39c151`

## 本版变化

自 r2612.5 起的变更：

- 新增「去除壁纸压暗」，支持桌面和锁屏静态壁纸。请为小米壁纸开启模块作用域，启用后重启手机。
- 修复 iOS Deck 横屏卡片与竖屏状态栏方向不一致的问题。退出最近任务或转回竖屏时恢复状态栏。
- 修复自动 VPN 在连接失败后切回应用仍不重试的问题，保留手动断开的选择。
- 修复覆盖备份后无法立即恢复的问题。仅支持米客 A14 的 CUI2 备份。
- 修复部分开关关闭后仍影响壁纸缩放、模糊、亮度和应用选择菜单的问题。

## 安装与兼容

1. 下载并安装正式 APK；同签名覆盖安装保留应用数据。
2. 在 Xposed 框架中启用模块并选择所需作用域。
3. 重启相关进程或设备，按设置页提示启用功能。

其他 Android / HyperOS 大版本不在支持范围内。请勿与上游或其他 CustoMIUIzer 派生模块同时启用。

[本版使用说明](https://github.com/thetvplus/customiuizer-a14/blob/e238ada4368aa7a36fdebcc56070dbd8aa39c151/README.md) · [本版兼容矩阵](https://github.com/thetvplus/customiuizer-a14/blob/e238ada4368aa7a36fdebcc56070dbd8aa39c151/COMPATIBILITY.md) · [项目主页](https://github.com/thetvplus/customiuizer-a14)

此仓库只维护正式下载说明。开发分支的未发布内容不代表本 APK 的功能或验收结果。
