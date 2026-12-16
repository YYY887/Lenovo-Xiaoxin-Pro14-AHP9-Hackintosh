# Lenovo XiaoXin Pro 14 AHP9 Hackintosh

这份仓库记录本机的 OpenCore 配置。2026 年 11 月 15 日的内置 EFI 快照可以通过现有 rEFInd 引导 macOS Tahoe 26.7.2；仓库中的机器标识已清空。

| 项目 | 当前配置 |
| --- | --- |
| 电脑 | Lenovo XiaoXin Pro 14 AHP9 |
| 处理器 | AMD Ryzen 7 8745H |
| 核显 | Radeon 780M |
| 系统 | macOS Tahoe 26.7.2 (25G332) |
| 引导 | rEFInd → OpenCore 1.0.8，保留 Windows 双系统 |
| 无线网卡 | MediaTek MT7921 (`14c3:7961`) |
| 蓝牙 | MediaTek USB (`0489:e0cd`) |

## 当前状态

- 内置盘启动、系统登录、USB 鼠标及 780M 硬件加速已在本机确认。显卡加速还依赖安装在 macOS 系统中的 [nullarc](https://github.com/luuumi-dev/nullarc)；仅复制本仓库的 EFI 不会安装它。
- Wi-Fi、蓝牙、触摸板、扬声器和电池管理仍需逐项验证。`config.plist` 中存在相关驱动不等于功能已经确认可用。
- 仓库收录当前内置 EFI 所引用的 `EFI/OC` 文件；不收录 Windows、Lenovo、rEFInd 文件、macOS 镜像、安装日志和旧 EFI 备份。

## 使用

1. 先备份目标电脑整个 EFI 分区，并留好可启动的回退 U 盘。本配置只针对上表这台机器。
2. 在 `EFI/OC/config.plist` 的 `PlatformInfo → Generic` 中生成并填入**你自己的** `SystemSerialNumber`、`MLB`、`SystemUUID` 和 `ROM`。仓库里的这四项为空值或零值，不能当作个人机器标识使用。不要将填好的文件提交到公开仓库。
3. 把 `EFI/OC` 放到目标 EFI 分区。现有 rEFInd 的 macOS 项指向 `\EFI\OC\OpenCore.efi`；保留原有的 `EFI/Microsoft`、`EFI/Lenovo`、`EFI/Boot` 与 `EFI/refind`。
4. 首次启动先从已有 U 盘或固件启动菜单测试，确认 Windows 与 Tahoe 都能启动后，再使用内置引导。不要用本仓库覆盖整块 EFI 分区。

## 验证与来源

发布前使用 OpenCore 1.0.8 的 `ocvalidate` 检查公开版 `config.plist`，结果为 `No issues found`。公开版清除了机器标识，未在真机上重新启动验证。原始内置 EFI 未改动。

配置参考了 [TongFang 7840HS Hackintosh](https://github.com/kevin8717/TongFang-7840HS-Hackintosh) 与各驱动项目。仓库内的第三方二进制归其原作者所有，详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。本仓库不包含 macOS 或 nullarc 的系统端加速组件。
