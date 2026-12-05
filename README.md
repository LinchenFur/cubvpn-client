# CubVPN 客户端

这里只发布编译好的客户端安装包，不包含源代码。

## 下载

在 [Releases](https://github.com/LinchenFur/cubvpn-client/releases) 下载最新版本：

| 平台 | 文件 | 说明 |
| --- | --- | --- |
| Windows 10/11 x64 | `CubVPN-<版本>-windows-x64.zip` | 解压后运行 `FlClash.exe` |
| Android 8.0+ | `CubVPN-<版本>-android.apk` | 安装包名 `com.relay.client` |

## 安装

**Windows**：解压到任意目录，双击 `FlClash.exe`。exe 必须和 `data` 目录、同目录 DLL 放在一起，不能只复制 exe。

**Android**：允许安装未知来源应用后安装 APK。覆盖安装不会清除已登录状态。

## 使用

1. 打开客户端，使用面板账号登录。
2. 登录后自动拉取订阅，节点和流量随账户状态更新。
3. 需要切换线路时，在客户端代理页选择出口节点。

面板地址：https://cubvpn.cubland.space

## 版本

| 版本 | 日期 | 说明 |
| --- | --- | --- |
| 0.9.5 | 2026-12-06 | 统一账号登录，订阅自动同步，流量按 GB 显示 |
