# LuckRing 鸿蒙 SDK

用于在鸿蒙应用中接入支持 K6 协议的 LuckRing 戒指。当前版本为 **1.0.0**，接入环境为 DevEco Studio 6.0.2 Release、HarmonyOS API 22。

| 应用类型 | 下载 | 接入方式 |
| --- | --- | --- |
| ArkTS 原生 Stage 应用 | [下载原生 SDK](releases/1.0.0/LuckRing-HarmonyOS-SDK-1.0.0.zip) | 将包内的 `libs/luckring_sdk.har` 放入工程根目录的 `libs/`，按包内教程配置依赖和蓝牙权限。 |
| Flutter 鸿蒙应用 | [下载 Flutter 鸿蒙 SDK](releases/1.0.0/LuckRing-Flutter-HarmonyOS-SDK-1.0.0.zip) | 将包内两个 HAR 放入 `ohos/libs/`，按包内教程注册桥接插件。该包已包含原生 SDK。 |

Flutter 接入基线为 Flutter OHOS `3.35.8-ohos-1.0.3`，对应的 `@ohos/flutter_ohos` 引擎版本为 `1.0.0-94c70607379`。

解压后从包内的 `README.md` 开始，跟随示例完成扫描和连接。`API.md` 提供调用示例，`NOTIFICATIONS.md` 说明来电与通知配置，`TROUBLESHOOTING.md` 可用于排查接入问题。也可直接查阅[完整接口清单](releases/1.0.0/INTERFACES.md)。

## 校验下载包

在 PowerShell 中运行 `Get-FileHash -Algorithm SHA256 <ZIP文件路径>`，将结果与下表核对。解压后可用包内的 `SHA256SUMS.txt` 核对各 HAR。

| 1.0.0 下载包 | SHA-256 |
| --- | --- |
| ArkTS 原生 | `c22f213286ea4979a964266a9caded639696ca05e7178ecdc9a1af3657d68861` |
| Flutter 鸿蒙 | `f25544c5c5082f81c24d1bb4bf052ae6529e0f8356a433a6c4d3f8eca4be9c70` |
