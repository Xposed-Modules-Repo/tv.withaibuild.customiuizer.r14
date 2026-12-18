# 米客 A14｜CustoMIUIzer A14

简体中文 | [English](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/blob/main/README_EN.md)

面向 **HyperOS 1 / Android 14 / arm64-v8a** 的系统界面与交互定制模块，需要 **libxposed API 102 或更高版本**。

[下载正式 APK](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/releases/download/706-r2612.7/CustoMIUIzer-A14-r2612.7.apk) · [发行说明](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/releases/tag/706-r2612.7) · [更新记录](https://github.com/Xposed-Modules-Repo/tv.withaibuild.customiuizer.r14/blob/main/CHANGELOG_CN.md)

[Telegram 交流群](https://t.me/customiuizerA14)

## 当前正式版

`r2612.7` · versionCode `706` · `tv.withaibuild.customiuizer.r14`

APK: `CustoMIUIzer-A14-r2612.7.apk` (6,576,769 bytes)

SHA-256: `f219dc95b194b3c8a5b836c108248b4d589e37d912c16b7a55d31fd1cdd23443`

[源码提交](https://github.com/thetvplus/customiuizer-a14/commit/a7b6a856155bf7b14fccfe3530bcaa274bd333fd): `a7b6a856155bf7b14fccfe3530bcaa274bd333fd`

## 本版变化

自 r2612.6 起的变更：

- 新增「清除全部数据」选项。在「应用与工具 → 应用管理」开启后重启手机管家，即可用系统确认框替代应用的「管理空间」。开启时不会删除数据。
- 修复部分设备无法恢复小米系统更新服务的问题。升级后重启手机，在「打开系统更新」中检查服务。原记录缺失时，请核对列表后再确认恢复。
- 快速手电筒可再次长按电源键关灯，保留原有抬起唤醒设置。双击音量减开灯不再干扰相机键。
- 减少状态栏电池和温度读数的重复采样，修复重新开启后读数不刷新、锁屏图标消失及第二行网速着色异常。

## 安装与兼容

1. 下载并安装正式 APK；同签名覆盖安装保留应用数据。
2. 在 Xposed 框架中启用模块并选择所需作用域。
3. 重启相关进程或设备，按设置页提示启用功能。

其他 Android / HyperOS 大版本不在支持范围内。请勿与上游或其他 CustoMIUIzer 派生模块同时启用。

[本版使用说明](https://github.com/thetvplus/customiuizer-a14/blob/a7b6a856155bf7b14fccfe3530bcaa274bd333fd/README.md) · [本版兼容矩阵](https://github.com/thetvplus/customiuizer-a14/blob/a7b6a856155bf7b14fccfe3530bcaa274bd333fd/COMPATIBILITY.md) · [项目主页](https://github.com/thetvplus/customiuizer-a14)

此仓库只维护正式下载说明。开发分支的未发布内容不代表本 APK 的功能或验收结果。
