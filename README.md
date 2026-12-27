# 米客 A14｜CustoMIUIzer A14

简体中文 | [English](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/blob/main/README_EN.md)

面向 **HyperOS 1 / Android 14 / arm64-v8a** 的系统界面与交互定制模块，需要 **libxposed API 102 或更高版本**。

[下载正式 APK](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/releases/download/710-r2612/CustoMIUIzer-A14-r2612.apk) · [发行说明](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/releases/tag/710-r2612) · [更新记录](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/blob/main/CHANGELOG_CN.md)

[Telegram 交流群](https://t.me/customiuizerA14)

## 当前正式版

`r2612` · versionCode `710` · `tv.withaibuild.customiuizer.r14`

APK: `CustoMIUIzer-A14-r2612.apk` (6,671,562 bytes)

SHA-256: `2f5c408f213df01faf5a77fb519eccb38b2057bd84e7eada9be0731cdb3c4490`

[源码提交](https://github.com/thetvplus/customiuizer-a14/commit/ed7642a64db2a2746707c7744b654eba4813d58a): `ed7642a64db2a2746707c7744b654eba4813d58a`

## 本版变化

r2612 月度定版。

- 新增可选的 Vintage 界面和阿拉伯语。可覆盖升级并保留设置，备份恢复仅支持米客 A14 的 CUI2 格式。
- iOS Deck 打开小窗后仍能堆叠，旋转时不再套用旧方向的卡片位置。改进多窗口、桌面手势和 Dock。
- 双排状态栏可分别调整高度、间距和内容。控制中心可独立显示电量百分比，修复部分设备启用亮度百分比后的系统界面崩溃。
- 系统更新打不开时，可检查并恢复更新服务默认状态，无需旧记录，也不会清空更新程序数据。
- 支持指定应用用默认浏览器打开外链、小米刷卡自动开启 NFC、直接进入清除数据确认框，以及去除静态壁纸压暗。
- 自动 VPN 连接失败后可重试，手动断开仍会暂停。改进按应用音量恢复，修复截图、定位和音频可视化等开关关闭后仍可能生效的问题。建议升级后重启设备。

## 安装与兼容

1. 下载并安装正式 APK；同签名覆盖安装保留应用数据。
2. 在 Xposed 框架中启用模块并选择所需作用域。
3. 重启相关进程或设备，按设置页提示启用功能。

其他 Android / HyperOS 大版本不在支持范围内。请勿与上游或其他 CustoMIUIzer 派生模块同时启用。

[本版使用说明](https://github.com/thetvplus/customiuizer-a14/blob/ed7642a64db2a2746707c7744b654eba4813d58a/README.md) · [本版兼容矩阵](https://github.com/thetvplus/customiuizer-a14/blob/ed7642a64db2a2746707c7744b654eba4813d58a/COMPATIBILITY.md) · [项目主页](https://github.com/thetvplus/customiuizer-a14)

此仓库只维护正式下载说明。开发分支的未发布内容不代表本 APK 的功能或验收结果。

<img src="https://raw.githubusercontent.com/thetvplus/customiuizer-a14/ed7642a64db2a2746707c7744b654eba4813d58a/app/src/main/res/drawable-nodpi/wechat_donation_code.webp" alt="微信赞赏码" width="320">
