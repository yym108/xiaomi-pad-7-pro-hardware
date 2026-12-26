# 小米平板 7 Pro（`muyu` / SM8635）硬件规格参考

[English](README_EN.md)

本仓库整理并记录小米平板 7 Pro（代号 `muyu`，型号 `24091RPADC`，高通 SM8635 / 骁龙 8s Gen 3）实机验证过的板级硬件规格，包括内存布局、核心 MMIO、中断与 SMMU、QUPv3/CCI 总线、GPIO/Pinmux、显示/触控/外设拓扑、PMIC/SDAM 重启寄存器、67W 快充旁路供电及电池无线反充协议。

仓库仅收录硬件参数、协议说明与结构化 JSON 数据，不包含内核驱动源码、闭源固件或个人设备标识。

---

## 许可证

| 范围 | 许可证 |
|---|---|
| `data/`（JSON 硬件表及 schema） | [MIT License](LICENSE-MIT) |
| `README*.md`、`CHECKLIST.md`、`docs/*.md` | [CC BY 4.0](LICENSE-CC-BY-4.0) |

---

## 设备速览

| 项目 | 规格 / 实测基线 |
|---|---|
| 设备型号 / 代号 | Xiaomi Pad 7 Pro（`24091RPADC` / `muyu`） |
| SoC | Qualcomm SM8635（`cliffs` / Snapdragon 8s Gen 3），ARMv9.2 |
| CPU 拓扑 | 3× Cortex-A520 + 4× Cortex-A720 + 1× Cortex-X4（PSCI 1.0 OSI） |
| GPU | Adreno 735（chip ID `0x43030b00`，实际属 A740 Gen2 代际） |
| 内存 | 8 / 12 / 16 GB SKU（由 ABL 通过 FDT `/memory` 动态传入） |
| 存储 | UFS 4.0（UFSHCI `0x01d84000`，2-lane，`apps_smmu 0x60`） |
| 屏幕 | 11.2" 3200×2136 Dual-DSI（DSC 1.1），天马 / 华星双供（GPIO 26 区分） |
| 触控 / 手写笔 | Novatek NT36532 SPI（`spi4`）+ 小米焦点触控笔（P81c / 磁吸 Qi 反充） |
| 键盘保护套 | Nanosic WN8030 Pogo-Pin（`i2c3 @ 0x4c`，含触控板与背光） |
| 无线 | WCN7850（PCIe0 `17cb:1107` Wi-Fi 7 + UART10 蓝牙） |
| 音频 | 4× AW88261 功放（`i2c11`）+ WCD9395 Codec（SoundWire） |
| 影像 | 后置 50MP S5KJN1（`cci0_i2c1 @ 0x10`）+ 前置 32MP OV32D40（`i2c8 @ 0x10`） |
| 视频编解码 | Iris 3.3 VPU（`0x0aa00000`，2-pipe） |
| 固件验证基线 | HyperOS 3（`OS3.0.307.0` 实机基线） |

---

## 文档与数据索引

### 进度对照表
- [`CHECKLIST.md`](CHECKLIST.md) — 底层硬件规格与 Linux 验证进度对照表

### 机器可读数据
- [`data/muyu-hardware.json`](data/muyu-hardware.json) — 完整结构化硬件规格（MMIO、保留内存、PMIC/SPMI、GPIO/Pinmux、总线外设、显示/影像/无线/电源）

### 专题文档
1. [`docs/01-soc-memory-boot.md`](docs/01-soc-memory-boot.md) — SoC、CPU/PSCI OSI、保留内存、SimpleFB 与 ABL 交接
2. [`docs/02-mmio-buses-gpios.md`](docs/02-mmio-buses-gpios.md) — 核心 MMIO、中断/SMMU、QUPv3 总线与 TLMM 引脚映射
3. [`docs/03-display-touch-stylus.md`](docs/03-display-touch-stylus.md) — Dual-DSI 屏幕双供检测、双 KTZ8866 背光、NT36532 触控与焦点手写笔
4. [`docs/04-peripherals-connectivity.md`](docs/04-peripherals-connectivity.md) — UFS、PCIe0/WCN7850、USB-C/DP Alt-Mode、WN8030 键盘、霍尔与指纹
5. [`docs/05-audio-camera-media.md`](docs/05-audio-camera-media.md) — 四扬声器 AW88261、WCD9395、前后摄像头与 Iris 3.3 / Adreno 735
6. [`docs/06-power-pmic-reboot.md`](docs/06-power-pmic-reboot.md) — SPMI/PMIC、SDAM 重启模式、67W 快充旁路供电、无线反充协议与休眠特性
