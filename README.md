# 米客 A14｜CustoMIUIzer A14

简体中文 | [English](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/blob/main/README_EN.md)

面向 **HyperOS 1 / Android 14 / arm64-v8a** 的系统界面与交互定制模块，需要 **libxposed API 102 或更高版本**。

[下载正式 APK](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/releases/download/701-r2612.2/CustoMIUIzer-A14-r2612.2.apk) · [发行说明](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/releases/tag/701-r2612.2) · [更新记录](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/blob/main/CHANGELOG_CN.md)

[Telegram 交流群](https://t.me/customiuizerA14)

## 当前正式版

`r2612.2` · versionCode `701` · `tv.withaibuild.customiuizer.r14`

APK: `CustoMIUIzer-A14-r2612.2.apk` (6,435,097 bytes)

SHA-256: `3e78ca57f1716dc6da1e973b1d85ebcfcec0fc7587dba934ce336567af4bfc44`

[源码提交](https://github.com/thetvplus/customiuizer-a14/commit/a4060c274ef1e168a6ac073b630c5ca6e6df104e): `a4060c274ef1e168a6ac073b630c5ca6e6df104e`

## 本版变化

自 r2612.1 起的变更：

- 重新整理双排状态栏。可分别设定上下栏高度与间距，并选择时钟、通知、电池读数和网速所在的栏位。切换单排或双排后需重启系统界面。
- 在「系统 → 状态栏 → 电量图标样式」集中选择系统、Duo、iOS 或自定义样式。电池读数在窄栏内按可用宽度缩小，为同栏通知图标留出空间。
- 「系统 → 屏幕」新增最小宽度和系统对比度入口。网速页可直接切换系统网速显示，关闭时保留详细网速配置。
- 通知中心可单独启用天气标记，控制中心可显示磁贴开关的实际状态。修复部分第三方锁屏壁纸更新后导致主题字体回退的问题。
- 已安装用户可覆盖升级并保留设置。动态岛若未显示或无法返回，可检查模式、应用名单和返回开关，再重启相关进程。

## 安装与兼容

1. 下载并安装正式 APK；同签名覆盖安装保留应用数据。
2. 在 Xposed 框架中启用模块并选择所需作用域。
3. 重启相关进程或设备，按设置页提示启用功能。

其他 Android / HyperOS 大版本不在支持范围内。请勿与上游或其他 CustoMIUIzer 派生模块同时启用。

[本版使用说明](https://github.com/thetvplus/customiuizer-a14/blob/a4060c274ef1e168a6ac073b630c5ca6e6df104e/README.md) · [本版兼容矩阵](https://github.com/thetvplus/customiuizer-a14/blob/a4060c274ef1e168a6ac073b630c5ca6e6df104e/COMPATIBILITY.md) · [项目主页](https://github.com/thetvplus/customiuizer-a14)

此仓库只维护正式下载说明。开发分支的未发布内容不代表本 APK 的功能或验收结果。
