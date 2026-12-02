# 米客 A14｜CustoMIUIzer A14

简体中文 | [English](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/blob/main/README_EN.md)

面向 **HyperOS 1 / Android 14 / arm64-v8a** 的系统界面与交互定制模块，需要 **libxposed API 102 或更高版本**。

[下载正式 APK](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/releases/download/700-r2612.1/CustoMIUIzer-A14-r2612.1.apk) · [发行说明](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/releases/tag/700-r2612.1) · [更新记录](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/blob/main/CHANGELOG_CN.md)

[Telegram 交流群](https://t.me/customiuizerA14)

## 当前正式版

`r2612.1` · versionCode `700` · `tv.withaibuild.customiuizer.r14`

APK: `CustoMIUIzer-A14-r2612.1.apk` (6,386,325 bytes)

SHA-256: `867a5afc6ea166cbd66b60d3c0a881a5c06cbf3997cb79a34a433acadba53b3f`

[源码提交](https://github.com/thetvplus/customiuizer-a14/commit/25680701d48dc5aedb0f27fc0ae32ae1ad327117): `25680701d48dc5aedb0f27fc0ae32ae1ad327117`

## 本版变化

- 在 HyperOS 1 / Android 14 上，自定义状态栏、动态岛、通知和控制中心。双排状态栏的通知图标、电池信息和网速显示更可靠。
- 自定义桌面布局、Dock、最近任务 DECK 和全面屏手势。动态岛与画中画之间的窗口切换更稳定。
- 支持按应用记忆媒体音量、自定义侧边音量条，以及按键、指纹和网络自动化设置。手动调音会取消待恢复的音量，切换音频输出时会丢弃过期读数。
- 已安装用户可直接覆盖升级，保留现有设置。遇到动态岛显示或返回异常时，可检查模式、应用名单及返回开关，再重启相关进程。

## 安装与兼容

1. 下载并安装正式 APK；同签名覆盖安装保留应用数据。
2. 在 Xposed 框架中启用模块并选择所需作用域。
3. 重启相关进程或设备，按设置页提示启用功能。

其他 Android / HyperOS 大版本不在支持范围内。请勿与上游或其他 CustoMIUIzer 派生模块同时启用。

[本版使用说明](https://github.com/thetvplus/customiuizer-a14/blob/25680701d48dc5aedb0f27fc0ae32ae1ad327117/README.md) · [本版兼容矩阵](https://github.com/thetvplus/customiuizer-a14/blob/25680701d48dc5aedb0f27fc0ae32ae1ad327117/COMPATIBILITY.md) · [项目主页](https://github.com/thetvplus/customiuizer-a14)

此仓库只维护正式下载说明。开发分支的未发布内容不代表本 APK 的功能或验收结果。
