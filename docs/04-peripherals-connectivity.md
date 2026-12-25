# 04 — 存储、无线、USB-C、键盘与传感器

## 1. UFS 4.0 存储

- 控制器：`ufs_hc` @ `0x01d84000`（size `0x3000`），GIC SPI `265`。
- PHY：`ufs_phy` @ `0x01d80000`（size `0x2000`），2-lane per direction。
- 复位：`tlmm` GPIO `178`（低有效）。
- IOMMU：`apps_smmu` SID `0x60`，`dma-coherent`。
- 供电：`vcc = vreg_l12b`，`vccq = vreg_l3d_1p2`。

## 2. PCIe0 与 WCN7850 Wi-Fi 7 / 蓝牙

### Wi-Fi 7（PCIe0）
- 设备 ID：`17cb:1107`（WCN7850 `hw2.0`）。
- 控制器窗口：
  - `parf`: `0x01c00000` (size `0x3000`)
  - `dbi`: `0x60000000` (size `0x0f1d`)
  - `elbi`: `0x60000f20` (size `0x00a8`)
  - `atu`: `0x60001000` (size `0x1000`)
  - `config`: `0x60100000` (size `0x100000`)
  - `IO`: `0x60200000` (size `0x100000`)
  - `MEM`: `0x60300000` (size `0x3d00000`)
- 控制引脚：`PERST#` = GPIO `33`（低有效），`WAKE#` = GPIO `81`（低有效），`CLKREQ#` = GPIO `118`，`wlan_enable` = GPIO `35`（高有效）。
- SMMU / ITS：Root port SID `0x1400` / EP SID `0x1401`。
- 实测支持 **ASPM L0s/L1 与 L1.1/L1.2 Substates**，`pcie_aspm=powersupersave` 下无 AER 错误。
- **WoWLAN 硬件能力**：`disconnect`、`magic packet`、`pattern match`（最多 22 条，长度 1–134 B，最大偏移 114 B）、`GTK rekey`、`net detect`。驱动工作在 `NATIVE_WIFI` rx decap 模式（802.3 偏移 `≥ 12` 的匹配模式需按 `+18` 转换至 802.11 帧）。

### 蓝牙（UART10）
- 总线：`uart10`（`0x00888000`，`qupv3_1 SE2`），最高 `3.2 Mbps`。
- 引脚：TX/RX `gpio42,43`，CTS/RTS `gpio40,41`。
- 使能：`bt_enable` = GPIO `156`（高有效）。
- 休眠时钟：`pmk8550` GPIO `3`。

## 3. USB-C（DWC3 + DP0 Alt-Mode + SBU Mux）

- USB 控制器：`usb_1`（`0x0a600000`，size `0xfc100`），GIC SPI `133`/`130`/`131`，SMMU SID `0x40`。
- eUSB2 Repeater：`pm8550b`（SPMI USID `7`）偏移 `0xfd00`（`tune-usb2-amplitude = 0x0c`）。
- Type-C 正反插方向：`tlmm` GPIO `29`（高有效）。
- DP0 Alt-Mode 控制器：`mdss_dp0`（`0x0af54000`）。
- SBU/AUX 切换：`wcd_usbss`（`i2c0 @ 0x0e`），复位 GPIO `119`（高有效）。

## 4. Nanosic WN8030 磁吸键盘 / 触控板 / 背光

- 总线：`i2c3`（`0x00a8c000`，`qupv3_0 SE3`），地址 `0x4c`，400 kHz。
- 控制引脚：
  - `irq`: GPIO `116`（`EDGE_RISING`）
  - `reset`: GPIO `127`（低有效）
  - `sleep`: GPIO `98`（低有效）
  - `status`: GPIO `128`（高有效）
- 供电：`vddio = vreg_l23b_1p8`，`dvdd = vreg_l22b_3p3`。
- **上电避坑（非常重要）**：温重启且连着键盘时，直接将 `pmxr2230 ldo22` 拉到 3.3 V 会触发 **PMIC OCP 硬重启（`pdreason=0x2`）**。必须先保持 `reset/sleep` 有效，再分步软启动 `dvdd`（`2.70 V → 3.00 V → 3.30 V`）。

## 5. 按键、霍尔传感器与指纹

- **音量加**：`pmxr2230`（USID `1`）GPIO `6`（低有效）。
- **音量减**：`pmk8550` PON RESIN（中断 `0x0/0x13/0x6`）。
- **电源键**：`pmk8550` PON PWRKEY（中断 `0x0/0x13/0x7`）。
- **合盖霍尔**：`tlmm` GPIO `99`（低有效，`SW_LID`）。
- **360° 反折霍尔**：`tlmm` GPIO `100`（低有效，`SW_TABLET_MODE`）。
- **FPC 指纹传感器**：供电轨为 `pmxr2230 ldo15`（`vreg_l15b_3p3`）。
