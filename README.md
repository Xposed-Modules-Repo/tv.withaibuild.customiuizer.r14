# 米客 A14｜CustoMIUIzer A14

简体中文 | [English](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/blob/main/README_EN.md)

面向 **HyperOS 1 / Android 14 / arm64-v8a** 的系统界面与交互定制模块，需要 **libxposed API 102 或更高版本**。

[下载正式 APK](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/releases/download/707-r2612.8/CustoMIUIzer-A14-r2612.8.apk) · [发行说明](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/releases/tag/707-r2612.8) · [更新记录](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/blob/main/CHANGELOG_CN.md)

[Telegram 交流群](https://t.me/customiuizerA14)

## 当前正式版

`r2612.8` · versionCode `707` · `tv.withaibuild.customiuizer.r14`

APK: `CustoMIUIzer-A14-r2612.8.apk` (6,607,217 bytes)

SHA-256: `0fe605db090e37c6708257bff62b62b5a009379dc951de1aed001b0b28923c95`

[源码提交](https://github.com/thetvplus/customiuizer-a14/commit/b303173cd4c7c704942471bff8a7b4a238674f69): `b303173cd4c7c704942471bff8a7b4a238674f69`

## 本版变化

自 r2612.7 起的变更：

- 新增「系统 → 控制中心 → 始终显示电量百分比」。默认关闭，开启后重启系统界面。普通状态栏与锁屏沿用原设置。
- 修复部分维护开关在系统应用升级后无法关闭的问题。恢复时保留后来手动修改的状态，「打开系统更新」会先检查每日任务服务。
- 修复手动断开 VPN 后切换目标触发重连、Wi-Fi 规则误断新连接，以及旧规则继续切换定位的问题。
- 修复休眠后电池优化白名单丢失、关闭音频可视化后仍可能采集的问题。升级后建议重启设备。

## 安装与兼容

1. 下载并安装正式 APK；同签名覆盖安装保留应用数据。
2. 在 Xposed 框架中启用模块并选择所需作用域。
3. 重启相关进程或设备，按设置页提示启用功能。

其他 Android / HyperOS 大版本不在支持范围内。请勿与上游或其他 CustoMIUIzer 派生模块同时启用。

[本版使用说明](https://github.com/thetvplus/customiuizer-a14/blob/b303173cd4c7c704942471bff8a7b4a238674f69/README.md) · [本版兼容矩阵](https://github.com/thetvplus/customiuizer-a14/blob/b303173cd4c7c704942471bff8a7b4a238674f69/COMPATIBILITY.md) · [项目主页](https://github.com/thetvplus/customiuizer-a14)

此仓库只维护正式下载说明。开发分支的未发布内容不代表本 APK 的功能或验收结果。

<img src="https://raw.githubusercontent.com/thetvplus/customiuizer-a14/b303173cd4c7c704942471bff8a7b4a238674f69/app/src/main/res/drawable-nodpi/wechat_donation_code.webp" alt="微信赞赏码" width="320">
