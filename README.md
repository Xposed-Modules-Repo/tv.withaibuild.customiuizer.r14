# 米客 A14｜CustoMIUIzer A14

简体中文 | [English](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/blob/main/README_EN.md)

面向 **HyperOS 1 / Android 14 / arm64-v8a** 的系统界面与交互定制模块，需要 **libxposed API 102 或更高版本**。

[下载正式 APK](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/releases/download/709-r2612.10/CustoMIUIzer-A14-r2612.10.apk) · [发行说明](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/releases/tag/709-r2612.10) · [更新记录](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/blob/main/CHANGELOG_CN.md)

[Telegram 交流群](https://t.me/customiuizerA14)

## 当前正式版

`r2612.10` · versionCode `709` · `tv.withaibuild.customiuizer.r14`

APK: `CustoMIUIzer-A14-r2612.10.apk` (6,616,249 bytes)

SHA-256: `c74816fd58a39414ca7a8bf167574cccf04404db4070109d74671e5248e0057b`

[源码提交](https://github.com/thetvplus/customiuizer-a14/commit/9ebc06c85a1916ae05186561c65eda9893714d99): `9ebc06c85a1916ae05186561c65eda9893714d99`

## 本版变化

自 r2612.9 起的变更：

- 打开小窗后，iOS Deck 仍保持卡片堆叠。修复横竖屏切换时卡片位置错乱的问题，减少卡片停稳前的重复布局。
- 关闭截图自定义后，新截图恢复系统设置。自定义压缩质量只作用于正在保存的截图。
- 减少音乐频谱静止时的帧回调，修复隐藏应用页面重建后可能一直等不到名单的问题。

## 安装与兼容

1. 下载并安装正式 APK；同签名覆盖安装保留应用数据。
2. 在 Xposed 框架中启用模块并选择所需作用域。
3. 重启相关进程或设备，按设置页提示启用功能。

其他 Android / HyperOS 大版本不在支持范围内。请勿与上游或其他 CustoMIUIzer 派生模块同时启用。

[本版使用说明](https://github.com/thetvplus/customiuizer-a14/blob/9ebc06c85a1916ae05186561c65eda9893714d99/README.md) · [本版兼容矩阵](https://github.com/thetvplus/customiuizer-a14/blob/9ebc06c85a1916ae05186561c65eda9893714d99/COMPATIBILITY.md) · [项目主页](https://github.com/thetvplus/customiuizer-a14)

此仓库只维护正式下载说明。开发分支的未发布内容不代表本 APK 的功能或验收结果。

<img src="https://raw.githubusercontent.com/thetvplus/customiuizer-a14/9ebc06c85a1916ae05186561c65eda9893714d99/app/src/main/res/drawable-nodpi/wechat_donation_code.webp" alt="微信赞赏码" width="320">
