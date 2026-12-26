# 小米平板 7 Pro（`muyu` / SM8635）底层硬件适配对照表

> **最后更新**：2026-12-26  
> 状态图例：`✅ 已验证` · `🔧 待验收/待收口` · `⚠️ 存在异常/实验性` · `⏳ 未适配`

## 1. 核心平台与引导基础

| 子系统 | 硬件规格已查明 | Linux 已验证 | 已知问题 / 剩余缺口 |
|---|:---:|:---:|---|
| CPU / PSCI OSI / 温控 | ✅ | ✅ | 8 核（3×A520 + 4×A720 + 1×X4），`cluster-sleep-2` 可用，三簇被动温控降频（`75/78°C`） |
| 物理内存（8/12/16 GB） | ✅ | ✅ | 依赖 bootloader FDT `/memory` 动态继承（12 GB 实测 18 段 `11797 MiB`） |
| UFS 4.0 存储 | ✅ | ✅ | `0x01d84000`（2-lane，`apps_smmu 0x60`），`spm_lvl=5` / `rpm_lvl=5` |
| 重启模式（SDAM） | ✅ | ✅ | `pmk8550` `0x71:0x48` bits `[7:1] = 2` 可冷重启进 Fastboot |

## 2. 显示、图形与视频

| 子系统 | 硬件规格已查明 | Linux 已验证 | 已知问题 / 剩余缺口 |
|---|:---:|:---:|---|
| 内置 Dual-DSI 屏幕 | ✅ | ✅ | `3200×2136 @ 120Hz` DSC 1.1；GPIO 26 自动区分天马 / 华星 |
| 双背光（KTZ8866） | ✅ | ✅ | `i2c0@0x11` + `i2c12@0x11`，灭屏/关机前需同时熄灭防闪花 |
| GPU（Adreno 735） | ✅ | ✅ | `0x43030b00`，需按 A740 Gen2 处理（`hwcg` / UBWC / 时间戳） |
| Iris 3.3 VPU 硬解/硬编 | ✅ | ✅ | `0x0aa00000`（2-pipe），4K60 H.264/HEVC/VP9/AV1 VA-API 零拷贝 |
| 外接 DP0 Alt-Mode | ✅ | ⚠️ | **已知硬件/链路异常（暂停排查）**：解锁前原厂 HyperOS 经 C 转 HDMI 2.1 主动转接线直连显示器即出现撕裂与局部彩色纹；主线 Linux 下无论 `1080p@60`/`720p@60`、正反插、HDMI 2.0/2.1 或强制 8 bpc（`bpp=24`），HBR2（`5.4 Gbps`×4 lane）均在 LT2 卡死于 Lane 2/3（`0x00202: 77 11`）或 `mainlink READY` 后约 `417 ms` 掉链；已核出两处主线 DT 与原厂 FDT 差异（`vreg_l3b_0p9` `880 mV`→`912 mV`、`orientation-gpios` `gpio29`→`gpio122`），单提至 `912 mV` 仍 LT2 失败；后续待测 2-lane（`data-lanes = <0 1>`）或 HBR `2.7 Gbps`（`link-frequencies`） |
| 外接 DP 音频 | 🔧 | ⏳ | 待与 DP 视频异常一并验证 |

## 3. 触控、手写笔、键盘与物理按键

| 子系统 | 硬件规格已查明 | Linux 已验证 | 已知问题 / 剩余缺口 |
|---|:---:|:---:|---|
| 触摸屏（NT36532 SPI） | ✅ | ✅ | `spi4`，支持息屏恢复；**低功耗双击亮屏（LPWG）✅ 已验证**（DPMS 与完整 `s2idle` 均通过；面板保电 + pre-off 4 步 `0xbf`/`0x7b`/`0x13` 协议，65 字节事件包 `id=15`） |
| 焦点触控笔（P81c） | ✅ | ✅ | 8192 压感、70° 倾角、三侧键（BLE L2CAP ATT + THP）；BlueZ `[LE] MaxConnectionInterval=88` 消除 `0x1e` 拒绝循环 |
| 触控笔无线反充（Qi TX） | ✅ | ✅ | `pmic_glink` OEM `0x50`/`0x51`；第三方磁吸壳可能误触发 `pen_hall3=0` |
| 磁吸键盘 / 触控板 / 背光 | ✅ | ✅ | `i2c3@0x4c` WN8030 + QTEE MiAuth + 100 级背光；需 LDO22 软启动防 OCP；**`s2idle` 按压唤醒 ✅ 已验证**（`sleep_gpio=1` 逻辑有效/物理拉低 + `tlmm` GPIO 116 中断唤醒） |
| 电源键 / 音量键 | ✅ | ✅ | `pmk8550` PON + `pmxr2230` GPIO 6 |
| 合盖霍尔（`SW_LID`） | ✅ | ✅ | `tlmm` GPIO 99 |
| 360° 反折霍尔（`SW_TABLET_MODE`） | ✅ | 🔧 | `tlmm` GPIO 100，待实机反折验证 |
| 侧边指纹（FPC） | ✅ | ⚠️ | `vreg_l15b_3p3` + `fpcmuy` QTEE 可用但稳定性尚不足（实验性） |

## 4. 连接性、USB 与传感器

| 子系统 | 硬件规格已查明 | Linux 已验证 | 已知问题 / 剩余缺口 |
|---|:---:|:---:|---|
| WCN7850 Wi-Fi 7 | ✅ | ✅ | PCIe0 `17cb:1107`，支持 ASPM L1.1/L1.2；`s2idle` 硬件 WoWLAN 已通（裸 `s2idle` 下 TCP-22 pattern 唤醒 `~850 ms`） |
| WCN7850 蓝牙 5.4 | ✅ | ✅ | `uart10`（最高 `3.2 Mbps`）；`systemctl suspend` 下需钩子避免 D 状态锁死 |
| USB-C（Peripheral） | ✅ | ✅ | DWC3 `0x0a600000` + eUSB2 Repeater，Gadget 正常 |
| USB-C（Host / OTG） | ✅ | 🔧 | Stage 1 HS-OTG 已验证（`dr_mode="otg"` + `usb-role-switch` + `pmic-glink port@0`，支持 U 盘/HID 与自动切回 `device`）；Stage 2 USB 3.0（5 Gbps）待验证 |
| ADSP 传感器 | ✅ | ✅ | 加速度计 / 环境光 / 磁力计（经 `hexagonrpcd` + `iio-sensor-proxy`） |
| NFC 标签（`FM19511`） | ✅ | ⏳ | 复旦微 `fm,fm19511`（原厂模块 `fm_ntag_i2c`），`i2c12@0x57`（与副背光同总线），`tlmm` GPIO 170 中断（`bias-pull-up`，DT `flags=0x00`），供电 `pmr735a`（USID 4）`L7` `3.3V / 60mA`；为双接口 NTAG 标签（用于一碰传，非读卡/刷卡型控制器），主线未适配 |

## 5. 音频与摄像头

| 子系统 | 硬件规格已查明 | Linux 已验证 | 已知问题 / 剩余缺口 |
|---|:---:|:---:|---|
| 四扬声器（AW88261） | ✅ | ✅ | `i2c11@0x34..37` + AudioReach `QUINARY_MI2S_RX` |
| 内置麦克风（WCD9395） | ✅ | 🔧 | `AMIC1 + AMIC3` + `swr2` 环回有信号，待实听验收与 UCM2 增益微调 |
| 后置 50MP 摄像头（S5KJN1） | ✅ | ✅ | `cci0_i2c1@0x10`，`4080×3072 @ 30fps` 彩色直出 |
| 前置 32MP 摄像头（OV32D40） | ✅ | ✅ | `i2c8@0x10`，`3264×2448 @ 30fps` / `6528×4896 @ 10fps` 彩色直出 |

## 6. 电源、快充、休眠与杂项

| 子系统 | 硬件规格已查明 | Linux 已验证 | 已知问题 / 剩余缺口 |
|---|:---:|:---:|---|
| 电池计 / 67W `PD_PPS` 快充 | ✅ | ✅ | 双电荷泵 + 空电预充冷启全通；非小米头自动回落 24W 标准 PD |
| 旁路供电（Bypass Charging） | ✅ | ✅ | 67W `PD_PPS` 实机验通：`thermal_level=15`（`BATT_CHG_CTRL_LIM=15`）退出电荷泵由 PMIC Buck（9V/3A）直供 `Vsys`，4 核满载实测 `3.6W→10.3W` 电池锁在 `-90~-137 mA`；注意 `BC_CHG_CTRL_LIMIT_EN`（`0x48` / `charge_control_end_threshold`）仅迟滞停充回落、`XM_PROP_INPUT_SUSPEND`（`0x35`）为断 VBUS |
| `s2idle` 休眠 | ✅ | 🔧 | `cluster-sleep-2` / `cx` / `pcie_0_gdsc` 正常进入；待拔线 30 min 纯电功耗复测与 NM 唤醒重连优化 |
| `deep` 休眠 | ✅ | ⚠️ | 存在 `~480 s`（及整数倍）ADSP `pmic_glink` 周期性自唤醒 |
| 线性马达（Haptics） | ⏳ | ⏳ | 未适配 |
| 红外遥控 | ⏳ | ⏳ | 未适配 |
