# G-Helper · FX707ZR XTU

**华硕天选 3 Plus / ASUS TUF Gaming F17 FX707ZR**　·　[English](README.en.md)　·　[源码](https://github.com/m1tsake/g-helper/tree/15f68e924d3514146c4d1321c1332e5dcf1a06a8)　·　[测试记录](tests/README.md)

如果你的 FX707ZR 只调 CPU 功耗时不生效，勾选自定义风扇曲线后 GPU 风扇又停转，可以看看这个实验版。它在 G-Helper 的「风扇与功耗」里加了一个选项，用 Intel XTU 设置 PL1、PL2，风扇交给 BIOS。

基于 [seerge 和贡献者的 G-Helper v0.291](https://github.com/seerge/g-helper/releases/tag/v0.291)。这是个人维护的非官方版本，目前只在一台机器上做过短测。其他机型请使用[官方版](https://github.com/seerge/g-helper/releases)。

> [!IMPORTANT]
> **XTU 7.14.x 按接口检测，10.x 不支持。** 只有 **7.14.2.71** 有实机测试记录。7.14.2.135 和其他 7.14.x 会先检查接口，尚未实机验证。i7-12700H 不在 [Intel 官方支持范围](https://www.intel.com/content/www/us/en/download/17881/intel-extreme-tuning-utility-intel-xtu.html)内。若 XTU 不支持你的机器，请跳过，保留系统安全设置。

**[下载 Windows x64 压缩包](https://github.com/m1tsake/g-helper-fx707zr-xtu/releases/download/v0.291-xtu.2/GHelper-FX707ZR-XTU-v0.291-xtu.2-win-x64.zip)**　·　[预发布说明](https://github.com/m1tsake/g-helper-fx707zr-xtu/releases/tag/v0.291-xtu.2)　·　[SHA-256](https://github.com/m1tsake/g-helper-fx707zr-xtu/releases/download/v0.291-xtu.2/SHA256SUMS.txt)　·　[完整源码 ZIP](https://github.com/m1tsake/g-helper-fx707zr-xtu/releases/download/v0.291-xtu.2/GHelper-FX707ZR-XTU-v0.291-xtu.2-source.zip)

## XTU 兼容性

| 版本 | 验证情况 |
| --- | --- |
| 7.14.2.71 | 本机早期构建完成限值写入、回读和恢复。新版另外通过了只读接口探测。 |
| 其他 7.14.x，含 7.14.2.135 | 实验性支持。通过运行时检查后才尝试写入。仅做模拟用例，未装机验证。 |
| 10.x 和其他系列 | 不尝试写入。Intel 将 10.x 用于较新的 Core Ultra 平台。 |

[7.14.2.135 发行说明](https://downloadmirror.intel.com/873886/XTU-7.14.2.135-ReleaseNotes.pdf)列出驱动及系统支持变更，未承诺此接口兼容。程序会核对三个客户端库与后台服务的版本、批量写入方法、控件名称及单位、实时调节能力和允许值。检查失败时不会改用华硕 CPU 功耗写入。可先在解压后的[完整源码](https://github.com/m1tsake/g-helper-fx707zr-xtu/releases/download/v0.291-xtu.2/GHelper-FX707ZR-XTU-v0.291-xtu.2-source.zip)根目录，用管理员 Windows PowerShell 5.1 执行 `& .\app\Mode\XtuBridge.ps1 -ProbeOnly`。通过表示能读取并识别接口，写入仍需单独回读验证。

## 开始使用

1. **确认环境。** Windows x64、[.NET 10 桌面运行时 x64](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)、ASUS System Control Interface、Windows PowerShell 5.1。XTU 需按默认路径安装，服务 `XTU3SERVICE` 运行即可，界面可以关掉。请勿同时用其他工具写 PL1/PL2。XTU 忙碌、启用开机恢复配置或控件不可用时，此功能会拒绝写入。
2. **保留原版。** 两个版本共用设置。先备份 `%APPDATA%\GHelper\config.json` 和原程序。在原版里关闭各个要用的模式的自定义风扇曲线和功耗限制，确认风扇已恢复自动控制，再从托盘退出。若风扇仍异常，先停止负载并排查。
3. **单独解压试用。** 核对压缩包哈希，解压到新目录，接通电源，以管理员身份运行 `GHelper.exe`。文件未签名。测试期间先保留现有开机启动设置，避免同时运行两个版本。
4. **先勾选 XTU，再应用功耗。** 打开「风扇与功耗」，勾选「Intel XTU 限功耗 · BIOS 自动风扇」。确认风扇曲线变灰，设置 PL1、PL2，最后勾选「应用功耗限制」。XTU 开关对所有模式生效，功耗值和应用选项按模式保存。代码接受 5 ≤ PL1 ≤ 90、PL1 ≤ PL2 ≤ 115 W，具体还受硬件限制。这些是检查范围，不是建议值。
5. **看回读，再看风扇。** 勾号表示当次读回的限值与设置一致。它不代表 CPU 实际功耗，也不保证固件之后不会改写。先短时观察两只风扇和温度。若负载下风扇异常停转或温度异常，立即停止负载并恢复原版。

## 如何退出和恢复

先取消「应用功耗限制」，等操作完成，再从托盘正常退出。程序会尝试恢复接管前的功耗值。如果读回值已被外部改动，则保留外部值。超时、崩溃、强制结束或恢复失败后，请单独核对 PL1/PL2，必要时重启并复查。**退出后**恢复备份的配置和原程序，再运行原版。原先保存的自定义风扇设置在关闭 XTU 后可能再次生效。

此版本关闭了 G-Helper 自身的后台更新检查，点击版本号仍通往官方发布页。修改版的更新请看[这里](https://github.com/m1tsake/g-helper-fx707zr-xtu/releases)。

## 实测与边界

在 FX707ZR、BIOS 316、i7-12700H、RTX 3070 Laptop 上，同源测试版的三段 CPU 封装功耗均值为 **30.71 → 39.27 → 30.03 W**，对应设定 **30 → 40 → 30 W**。三个阶段的 GPU 风扇读数都在 3000–3100 RPM。[查看方法和 30 个样本](tests/README.md)。

这次只验证了短时间内调整 CPU 功耗和维持自动风扇。没有验证长时间游戏、重启、睡眠唤醒及其他机器，也不能据此断定电池掉电或 EDP 降频的原因。发布包不包含电池脚本、个人配置或 Intel XTU 安装文件。

## 源码与反馈

本仓库存放下载说明和测试数据。[独立源码分支](https://github.com/m1tsake/g-helper/tree/fx707zr-xtu)保留了上游历史、[构建命令](https://github.com/m1tsake/g-helper/tree/15f68e924d3514146c4d1321c1332e5dcf1a06a8#build-from-source-on-windows-x64)和 [本版修改](https://github.com/m1tsake/g-helper/commit/15f68e924d3514146c4d1321c1332e5dcf1a06a8)。由 m1tsake 于 2026-12-16 修改，沿用 [GNU GPL v3](LICENSE)。感谢 seerge 和所有上游贡献者。

遇到问题请在[本仓库反馈](https://github.com/m1tsake/g-helper-fx707zr-xtu/issues)，附机型、BIOS、XTU 版本、操作步骤和去除个人信息的报错。请勿将修改版问题提交到官方仓库。
