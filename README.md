# 设备牛 DeviceCow

Windows 桌面宠物 + 飞牛 NAS 采集端。桌宠负责陪伴与状态提示，采集端负责在 NAS 上读取硬件数据，两端通过 `http://<NAS>:8670` 的只读接口通信。

## 下载

| 端 | 版本 | 文件 |
| --- | --- | --- |
| Windows 客户端 | 1.3.3 | [devicecow-1.3.3-x64-Setup.exe](https://github.com/Mycf6213/devicecow/releases/download/v1.3.3/devicecow-1.3.3-x64-Setup.exe) · 108.3 MB |
| NAS 采集端 | 1.1.0 | [devicecow-agent-1.1.0.fpk](https://github.com/Mycf6213/devicecow/releases/download/v1.3.3/devicecow-agent-1.1.0.fpk) · 207 KB |

版本页：[releases](https://github.com/Mycf6213/devicecow/releases)

## 安装

**Windows 客户端**：双击安装包，默认装到 `%LOCALAPPDATA%\Programs\com-fnospet-devicecow`。安装包未做代码签名，首次运行若出现「Windows 已保护你的电脑」，点「更多信息 → 仍要运行」即可；下载后建议按下方 SHA-256 核对。

**NAS 采集端**：飞牛应用中心 → 手动安装 → 选择下载好的 `.fpk`。装完在向导里设置访问口令，端口固定 8670。已装 1.0.x 的可以直接覆盖安装，数据不清空。

## 两端如何连线

1. 采集端装好后，浏览器打开 `http://<NAS-IP>:8670` 能看到状态页，说明服务已起。
2. 客户端设置页填 NAS 地址（如 `192.168.9.101:8670`）与访问口令，点连接。
3. 客户端每 8 秒拉一次状态，同时带上 `X-DeviceCow-Client: <版本>` 头；采集端 24 秒内收到过头即认为客户端在线，状态页右上角显示「客户端 vX · N 秒前」，断开后转红。

## 更新源

客户端「设置 → 关于」里的更新源填下面任意一条：

- GitHub Pages：`https://mycf6213.github.io/devicecow/version.json`
- jsDelivr CDN：`https://cdn.jsdelivr.net/gh/Mycf6213/devicecow@main/version.json`
- 原始地址：`https://raw.githubusercontent.com/Mycf6213/devicecow/main/version.json`

检查更新只做「比对 → 提示 → 打开下载页」，不会静默替换安装包。

## 校验

| 文件 | 大小 | SHA-256 |
| --- | --- | --- |
| devicecow-1.3.3-x64-Setup.exe | 108,294,943 | `8049136290d1818a087dd0026cbb5f6555d41fd0ac494f18f07db1281c462fa6` |
| devicecow-agent-1.1.0.fpk | 212,053 | `293fa47cfe598a06e7dd550305c9693ffc2608c239b8ec78572b4080536d4aa1` |

PowerShell 里核对：`Get-FileHash .\devicecow-1.3.3-x64-Setup.exe -Algorithm SHA256`

## 已知限制

- 两端均未签名：Windows 首次运行会提示 SmartScreen，fpk 在应用中心安装时提示未签名。
- 采集端不支持自更新，升级靠应用中心覆盖安装。
- 客户端检查更新依赖上面的 version.json，若网络打不开 GitHub 域名，换个更新源地址即可。