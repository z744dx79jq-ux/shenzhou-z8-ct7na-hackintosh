# 神舟 Z8-CT7NA Hackintosh EFI

神舟战神 Z8-CT7NA 的 OpenCore EFI 配置与折腾记录。

> ⚠️ `config.plist` 已脱敏：SystemSerialNumber / MLB / SystemUUID / ROM 均已抹空，不能直接启动。使用前请用 GenSMBIOS 等工具生成自己的三码填入，不要套用他人的。

## 硬件

- 机型：神舟 Z8-CT7NA（主板 NH5x_7xRCx,RDx）
- CPU：Intel i7-9750H
- 核显：UHD Graphics 630；独显 RTX 2060（NullMoth/1401 驱动，已成功）
- 仿冒机型：MacBookPro16,1
- 系统：macOS 15.8.3 + Windows 11 双系统
- BIOS：1.07.12（保持此版；网传 1.07.13 为 RAx 主板包，跨刷有变砖风险，不要刷）
  - Secure Boot：Disabled
  - TPM Security Device Support：Disable（Windows 升级时需改 Enable）

## EFI 结构

- ACPI（11 个 SSDT）：ALS0 / SBUS / GPI0 / MCHC / PMC / PLUG / PNLF / USBX / XOSI / GPRW / HPET
- Drivers（4 个）：HfsPlus / OpenCanopy / OpenRuntime / ResetNvramEntry
- Kexts（启用中）：Lilu、WhateverGreen、AppleALC、VirtualSMC 及 SMC 系列（BatteryManager / LightSensor / Processor / SuperIO / GPUTemp）、VoodooI2C + VoodooI2CHID、VoodooPS2Controller、VoodooRMI、itlwm、IntelBluetoothFirmware + IntelBTPatcher + BlueToolFixup、RealtekRTL8111 3.0.0、USBToolBox + UTBMap、NVMeFix、RestrictEvents、BrightnessKeys、Sinetek-rtsx、XHCI-unsupported、HibernationFixup、RTCMemoryFixup
  - 未启用：AMFIPass、NMKbdBacklight、NMHDA（保留备用）
  - 注意：HibernationFixup / itlwm / RTCMemoryFixup 版本比 Hackintool 可下载的更新，不要降级；Lilu / VirtualSMC / WhateverGreen / AppleALC 更新要整套一起；SMCGPUTemp / SMCSuperIO 为自制，更新时勿丢

## 折腾记录

- **OpenCore picker 鼠标**：曾极慢。PointerSupport/GopBurstMode 无效（ASUS 专用），固定 1920x1080 无效。最终 AppleInput PointerSpeedMul=2 + 指针轮询间隔收紧到 1–10ms，重启后顺滑（2026-12-19 确认）。
- **有线网卡**：RealtekRTL8111 2.4.2 → 3.0.0（2026-12-19），系统启动正常。
- **双系统时钟**：Windows 注册表 RealTimeIsUniversal=1，时区 China Standard Time。
- **SIP**：自定义配置（Apple Internal / Kext Signing / Filesystem / NVRAM Protections 关闭）。副作用：第三方 App 麦克风/屏幕录制权限弹窗被吞，需手动往 TCC.db 插入授权记录。
- **EFI 清理**（2026-12-20）：30 kexts、11 SSDTs、4 drivers，Tools 文件夹为空（ResetNvramEntry 够用）。

## 已知问题

- 睡眠唤醒未完全解决，自动睡眠关闭；BIOS 无睡眠/充电上限选项，相关工作只能走 USB 映射/SSDT。
- EFI 分区剩余空间较小（约 57 MiB），更新 kext 前注意体积。

## 说明

本仓库为个人折腾记录，不保证适用于其他机器。刷 BIOS、改 EFI 前请自行备份。

## 其他已解决
- 键盘背光灯：已驱动
- 风扇控制：已解决
