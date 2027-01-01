# 米客 A14｜CustoMIUIzer A14

简体中文 | [English](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/blob/main/README_EN.md)

面向 **HyperOS 1 / Android 14 / arm64-v8a** 的系统界面与交互定制模块，需要 **libxposed API 102 或更高版本**。

[下载正式 APK](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/releases/download/711-r2701.1/CustoMIUIzer-A14-r2701.1.apk) · [发行说明](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/releases/tag/711-r2701.1) · [更新记录](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/blob/main/CHANGELOG_CN.md)

[Telegram 交流群](https://t.me/customiuizerA14)

## 当前正式版

`r2701.1` · versionCode `711` · `tv.withaibuild.customiuizer.r14`

APK: `CustoMIUIzer-A14-r2701.1.apk` (6,723,134 bytes)

SHA-256: `70a446a70ce98e8d8a2ac3828350408f792dc3d6d6b32c1a773799739c3a421b`

[源码提交](https://github.com/thetvplus/customiuizer-a14/commit/fea9fa5150354408017fbcdb15140bf5bee8cf26): `fea9fa5150354408017fbcdb15140bf5bee8cf26`

## 本版变化

自 r2612 起的变更：

- 「VPN 自动开关」可排除指定 Wi-Fi、所有 Wi-Fi 或移动数据，也可只在所选网络上自动连接。修复部分客户端在自动连接时把主界面带到前台的问题。
- 修复同屏调光时先开始的手势覆盖新亮度的问题。锁屏左右长按可独立调整，关闭后恢复原生点击。
- 双卡移动数据开关跟随当前数据卡。双排信号在一张卡隐藏或停用后恢复原生图标。
- 修复换曲后锁屏或动态岛仍显示旧封面的问题。按应用记忆音量时，保留通过音量面板和控制中心做出的手动调整。
- 新增可选的 ADB 安装防闪退开关。手机管家缺少必要组件时会取消安装。建议升级后重启设备。

## 安装与兼容

1. 下载并安装正式 APK；同签名覆盖安装保留应用数据。
2. 在 Xposed 框架中启用模块并选择所需作用域。
3. 重启相关进程或设备，按设置页提示启用功能。

其他 Android / HyperOS 大版本不在支持范围内。请勿与上游或其他 CustoMIUIzer 派生模块同时启用。

[本版使用说明](https://github.com/thetvplus/customiuizer-a14/blob/fea9fa5150354408017fbcdb15140bf5bee8cf26/README.md) · [本版兼容矩阵](https://github.com/thetvplus/customiuizer-a14/blob/fea9fa5150354408017fbcdb15140bf5bee8cf26/COMPATIBILITY.md) · [项目主页](https://github.com/thetvplus/customiuizer-a14)

此仓库只维护正式下载说明。开发分支的未发布内容不代表本 APK 的功能或验收结果。

<img src="https://raw.githubusercontent.com/thetvplus/customiuizer-a14/fea9fa5150354408017fbcdb15140bf5bee8cf26/app/src/main/res/drawable-nodpi/wechat_donation_code.webp" alt="微信赞赏码" width="320">
