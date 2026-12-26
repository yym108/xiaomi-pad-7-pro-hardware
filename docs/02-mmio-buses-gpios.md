# 02 — 核心 MMIO、中断、SMMU 与 QUPv3 总线 / 引脚映射

## 1. 核心 SoC MMIO 窗口

| 模块 | 基址 | 大小 | 关键属性 |
|---|---|---|---|
| `ipcc` | `0x00406000` | `0x001000` | APSS/LPASS/CDSP/ADSP 邮箱中断 |
| `gpi_dma1` | `0x00800000` | `0x060000` | 服务 `qupv3_1` |
| `qupv3_1` | `0x008c0000` | `0x002000` | SMMU SID `0x423` |
| `gpi_dma0` | `0x00a00000` | `0x060000` | 服务 `qupv3_0` |
| `qupv3_0` | `0x00ac0000` | `0x002000` | 触控 / 键盘 / 主背光 / SBU |
| `trng` | `0x010c3000` | `0x001000` | 硬件真随机数 |
| `pcie0` (`parf`) | `0x01c00000` | `0x003000` | DBI `0x60000000` / ELBI `0x60000f20` / ATU `0x60001000` / CFG `0x60100000` / IO `0x60200000` / MEM `0x60300000+0x03d00000`；SMMU/ITS SID `0x1400`（RP）/ `0x1401`（EP） |
| `ufs_phy` | `0x01d80000` | `0x002000` | QMP UFS PHY |
| `ufs_hc` | `0x01d84000` | `0x003000` | GIC SPI `265`, SMMU SID `0x60`, 2-lane |
| `remoteproc_adsp` | `0x03000000` | `0x010000` | ADSP PAS |
| `gpu` | `0x03d00000` | `0x040000` | `cx_mem 0x03d9e000`, `cx_dbgc 0x03d61000`, GIC SPI `300` |
| `gmu` | `0x03d6a000` | `0x035000` | Adreno GMU |
| `adreno_smmu` | `0x03da0000` | `0x040000` | 独立 GPU SMMU-500 |
| `lpass_rxmacro` | `0x06ac0000` | `0x001000` | LPASS RX Macro |
| `swr1` | `0x06ad0000` | `0x010000` | SoundWire Master 1（WCD9395 RX） |
| `lpass_txmacro` | `0x06ae0000` | `0x001000` | LPASS TX Macro |
| `swr2` | `0x06d30000` | `0x010000` | SoundWire Master 2（WCD9395 TX） |
| `lpass_vamacro` | `0x06d44000` | `0x001000` | LPASS VA Macro |
| `lpass_tlmm` | `0x06e80000` | `0x020000` | LPASS 低功耗引脚 |
| `usb_1_dwc3` | `0x0a600000` | `0x0fc100` | GIC SPI `133`/`130`/`131`, SMMU SID `0x40`, 支持 HS-OTG `usb-role-switch` |
| `iris_vpu` | `0x0aa00000` | — | Iris 3.3（2-pipe） |
| `cci0` | `0x0ac15000` | `0x001000` | GIC SPI `426` |
| `camss` | `0x0acb6000` | — | Camera ISP/CSIPHY |
| `mdss` | `0x0ae00000` | `0x001000` | 显示子系统 |
| `mdss_dsi0` / `phy` | `0x0ae94000` / `0x0ae95000` | — | Dual-DSI 主通道 |
| `mdss_dsi1` / `phy` | `0x0ae96000` / `0x0ae97000` | — | Dual-DSI 从通道 |
| `mdss_dp0` | `0x0af54000` | — | Type-C DP Alt-Mode |
| `pdc` | `0x0b220000` | `0x010000` | SPI 映射窗口 `0x174000f0` |
| `aoss_qmp` | `0x0c300000` | `0x000400` | AOSS 邮箱 |
| `spmi_arb` | `0x0c400000` | — | `cnfg 0x0c42d000`, `obsrvr 0x0c440000`, `intr 0x0c4c0000`, `chnls 0x0c500000`（EE 0） |
| `tlmm` | `0x0f100000` | `0x300000` | GIC SPI `208`, 179 GPIOs（保留 `8..11`, `56..60`） |
| `apps_smmu` | `0x15000000` | `0x100000` | 系统 SMMU-500 |
| `gic_dist` / `its` / `redist` | `0x17100000` / `0x17140000` / `0x17180000` | — | GICv3 + ITS |
| `qfprom` | `0x221c8000` | `0x001000` | eFuse |
| `llcc` | `0x25000000` | `0x200000` | Last-Level Cache |
| `remoteproc_cdsp` | `0x32300000` | `0x010000` | CDSP PAS |

## 2. 已启用 QUPv3 与 CCI 总线清单

| 总线 | 基址 | GIC SPI | 引脚 / 功能 | 挂载设备 |
|---|---|---|---|---|
| `i2c0` (`qupv3_0 SE0`) | `0x00a80000` | 353 | `gpio52,53` (`qup0_se0`) | `0x0e` WCD9395 USB-SS；`0x11` KTZ8866 主背光 |
| `i2c3` (`qupv3_0 SE3`) | `0x00a8c000` | 356 | `gpio12,13` (`qup0_se3`) | `0x4c` Nanosic WN8030 键盘/触控板 MCU |
| `spi4` (`qupv3_0 SE4`) | `0x00a90000` | 357 | `gpio16,17,18,19` (`qup0_se4`) | `cs0` Novatek NT36532 TDDI 触控/手写笔 |
| `i2c8` (`qupv3_1 SE0`) | `0x00880000` | 373 | `gpio0,1` (`qup1_se0`) | `0x10` OmniVision OV32D40 前摄 |
| `uart10` (`qupv3_1 SE2`) | `0x00888000` | 584 | `gpio42,43` + CTS/RTS `gpio40,41` | WCN7850 蓝牙 HCI（最高 `3.2 Mbps`） |
| `i2c11` (`qupv3_1 SE3`) | `0x0088c000` | 585 | `gpio44,45` (`qup1_se3`) | `0x34/35/36/37` 四路 AW88261 功放 |
| `i2c12` (`qupv3_1 SE4`) | `0x00890000` | 586 | `gpio176,177` (`qup1_se4`) | `0x11` KTZ8866 副背光；`0x57` 复旦微 FM19511 NFC NTAG 标签 |
| `cci0_i2c1` | `0x0ac15000` | 426 | `gpio72,73` (`cci_i2c_sda1/scl1`) | `0x10` Samsung S5KJN1 后摄 |

## 3. 关键 TLMM / LPASS / PMIC GPIO 汇总

### 主 TLMM（`0x0f100000`）
| GPIO | 信号 | 极性 / 触发 | 说明 |
|---|---|---|---|
| 2 | `disp0_reset_n` | 低有效 | 屏幕复位 |
| 3 | `cam_front_rst` | 低有效 | 前摄 OV32D40 复位 |
| 14 | `cam_wide_rst` | 低有效 | 后摄 S5KJN1 复位 |
| 26 | `lcd_id` | 输入 | `0` = 天马，`1` = 华星（CSOT） |
| 29 | `usb_c_orientation` | 高有效 | Type-C 正反插方向（原厂 FDT 另有 `gpio122` 差异待结合 DP0 复核） |
| 30 | `spkr_top_left_rst` | 高有效 | AW88261 `0x34` 复位 |
| 33 | `pcie0_perst_n` | 低有效 | PCIe0 复位 |
| 35 | `wlan_enable` | 高有效 | WCN7850 Wi-Fi 使能 |
| 54 | `touch_int` | 上升沿 | NT36532 中断 |
| 81 | `pcie0_wake_n` | 低有效 | PCIe0 唤醒 |
| 98 | `wn8030_sleep` | 低有效 | 键盘 MCU 休眠 |
| 99 | `lid_hall` | 低有效 | 合盖霍尔（`SW_LID`） |
| 100 | `tablet_hall` | 低有效 | 360° 反折霍尔（`SW_TABLET_MODE`） |
| 116 | `wn8030_irq` | 上升沿 | 键盘 MCU 中断（支持 `wakeup-source`） |
| 118 | `pcie0_clk_req_n` | 专用功能 | PCIe0 时钟请求 |
| 119 | `wcd_usbss_rst` | 高有效 | WCD9395 USB-SS 复位 |
| 123 | `spkr_top_right_rst` | 高有效 | AW88261 `0x36` 复位 |
| 124 | `spkr_bot_right_rst` | 高有效 | AW88261 `0x37` 复位 |
| 127 | `wn8030_reset` | 低有效 | 键盘 MCU 复位 |
| 128 | `wn8030_status` | 高有效 | 键盘 MCU 状态 |
| 149 | `spkr_bot_left_rst` | 高有效 | AW88261 `0x35` 复位 |
| 156 | `bt_enable` | 高有效 | WCN7850 蓝牙使能 |
| 170 | `ntag_irq` | 上拉输入（DT `flags=0x00`） | 复旦微 FM19511 NFC NTAG 中断 |
| 178 | `ufs_reset_n` | 低有效 | UFS 复位 |

### 其它 GPIO 域
- `lpass_tlmm`（`0x06e80000`）GPIO `12`：`wcd9395_reset_n`（低有效）
- `pmxr2230`（SPMI USID 1）GPIO `6`：`volume_up_n`（低有效，音量加）
- `pmk8550`（SPMI USID 0）GPIO `3`：`sleep_clk`（`func1`，给 WCN7850 提供休眠时钟）
