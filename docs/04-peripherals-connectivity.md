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
- **Focus Pen BLE 连接参数避坑**：焦点笔空闲时会持续请求 `95–105 ms`（`0x004c..0x0054`）、`latency=1`、`timeout=5000 ms` 的 LE 连接参数更新；Linux 内核默认 `le_conn_max_interval = 40`（`50 ms`）会导致每 `1.02 s` 拒绝一次（`Invalid LL Parameters 0x1e`）。将 BlueZ `[LE] MaxConnectionInterval` 放宽至 `≥ 84`（实测 `88` = `110 ms`）即可正常接受并消除拒绝循环。

## 3. USB-C（DWC3 + DP0 Alt-Mode + SBU Mux）

- USB 控制器：`usb_1`（`0x0a600000`，size `0xfc100`），GIC SPI `133`/`130`/`131`，SMMU SID `0x40`。
- **双角色 OTG（Stage 1 HS-OTG 已验证）**：将 `pmic-glink/connector@0/ports/port@0` 绑定至 `usb_1/port` 并启用 `dr_mode = "otg"`、`usb-role-switch`、`CONFIG_USB_DWC3_DUAL_ROLE=y` 后，UCSI 可在插入 U 盘/外设时自动切 `host`（`xhci-hcd` 正常枚举 USB 2.0 存储与 HID 接收器）并在插回主机时自动切回 `device` Gadget；USB 3.0 SuperSpeed（`usb3-phy`）尚待进一步验证。
- eUSB2 Repeater：`pm8550b`（SPMI USID `7`）偏移 `0xfd00`（`tune-usb2-amplitude = 0x0c`）。
- Type-C 正反插方向：`tlmm` GPIO `29`（高有效；原厂 FDT 另有 `gpio122` 差异待结合 DP0 复核）。
- DP0 Alt-Mode 控制器：`mdss_dp0`（`0x0af54000`）。
  - **链路异常实测记录**：经 USB-C 转 HDMI 2.1 主动转接线输出时，原厂 HyperOS 解锁前即存在撕裂与局部彩色纹；主线 Linux 下 HBR2（`5.4 Gbps × 4 lane`）在 `1080p@60`/`720p@60`、正反插、HDMI 2.0/2.1 或强制 8 bpc 下均出现 LT2 卡死于 Lane 2/3（`0x00202: 77 11`）或 `mainlink READY` 后约 `417 ms` 掉链；已核对原厂 FDT 存在两处差异（`vreg_l3b_0p9` `880 mV → 912 mV`、`orientation-gpios` `gpio29 → gpio122`），单提至 `912 mV` 仍 LT2 失败，后续待测 2-lane 或 HBR `2.7 Gbps`。
- SBU/AUX 切换：`wcd_usbss`（`i2c0 @ 0x0e`），复位 GPIO `119`（高有效）。

## 4. Nanosic WN8030 磁吸键盘 / 触控板 / 背光

- 总线：`i2c3`（`0x00a8c000`，`qupv3_0 SE3`），地址 `0x4c`，400 kHz。
- 控制引脚：
  - `irq`: GPIO `116`（`EDGE_RISING`，支持 `wakeup-source`）
  - `reset`: GPIO `127`（低有效）
  - `sleep`: GPIO `98`（低有效）
  - `status`: GPIO `128`（高有效）
- 供电：`vddio = vreg_l23b_1p8`，`dvdd = vreg_l22b_3p3`。
- **上电避坑（非常重要）**：温重启且连着键盘时，直接将 `pmxr2230 ldo22` 拉到 3.3 V 会触发 **PMIC OCP 硬重启（`pdreason=0x2`）**。必须先保持 `reset/sleep` 有效，再分步软启动 `dvdd`（`2.70 V → 3.00 V → 3.30 V`）。
- **`s2idle` 按压唤醒（已实机验证）**：挂起时置位 `sleep_gpio = 1`（逻辑有效，因该引脚低有效对应物理拉低）并对 `tlmm` GPIO `116` 启用 `enable_irq_wake()`，可稳定休眠并在按任意键时直接唤醒系统（若保持 `sleep_gpio = 0` 未置位会导致进 `s2idle` 后约 `150–220 ms` 自醒）；背光非零时需在挂起关背光后等待约 `60 ms` 排空 ACK 中断，并在唤醒窗口屏蔽/补发全零 HID 松键报告防止唤醒键连发。

## 5. 按键、霍尔传感器、指纹与 NFC 标签

- **音量加**：`pmxr2230`（USID `1`）GPIO `6`（低有效）。
- **音量减**：`pmk8550` PON RESIN（中断 `0x0/0x13/0x6`）。
- **电源键**：`pmk8550` PON PWRKEY（中断 `0x0/0x13/0x7`）。
- **合盖霍尔**：`tlmm` GPIO `99`（低有效，`SW_LID`）。
- **360° 反折霍尔**：`tlmm` GPIO `100`（低有效，`SW_TABLET_MODE`）。
- **FPC 指纹传感器**：供电轨为 `pmxr2230 ldo15`（`vreg_l15b_3p3`）。
- **NFC 标签（复旦微 `FM19511`）**：挂载于 `i2c12`（`0x00890000`，地址 `0x57`，与副背光共享总线），原厂模块名 `fm_ntag_i2c`；中断 `tlmm` GPIO `170`（`bias-pull-up`，原厂 DT 中断 `flags = 0x00` 由驱动配置触发沿）；供电 `pmr735a`（SPMI USID `4`）`L7`（`pmr735a_l7`，`3.3 V / 60 mA`）。属双接口 NTAG 标签（用于一碰传，非读卡/刷卡型 NFC 控制器）。
