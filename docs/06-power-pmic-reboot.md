# 06 — PMIC / SPMI、重启原因、电池反充与休眠实测

## 1. SPMI Arbiter v7 与 PMIC USID 布局

- `core`: `0x0c400000`
- `cnfg`: `0x0c42d000`
- `obsrvr`: `0x0c440000`
- `intr`: `0x0c4c0000`
- `chnls`: `0x0c500000`
- Execution Environment (`ee`): `0`

已确认 PMIC USID：
- **USID `0` (`pmk8550`)**：PON (`0x1300` / PBS `0x0800`)、RTC (`0x6100` / alarm `0x6200`)、SDAM (`0x7100`)、VADC (`0x9000` / `0x9100`)、GPIOs (`0xb800`, 6 pins)。
- **USID `1` (`pmxr2230`)**：GPIOs (`0x8800`, 12 pins)、LDO15 (`3.3V` FPC)、LDO22 (`2.704..3.304V` WN8030 DVDD)、LDO23 (`1.8V` WN8030 VDDIO)。
- **USID `4` (`pmr735a`)**：`L7`（`pmr735a_l7`，`3.3V / 60mA`，供 FM19511 NFC NTAG）。
- **USID `7` (`pm8550b`)**：eUSB2 Repeater (`0xfd00`)。

## 2. SDAM 重启原因（已实机验证）

- **SDAM 节点**：`pmk8550`（USID `0`）偏移 `0x7100`（PPID `0x071`），字节偏移 **`0x48`**，`bits [7:1]`（`shift=1, width=7`）：
  - `0x01`：进入 Recovery
  - `0x02`：进入 **Fastboot / Bootloader**（已实机验证，冷重启直接进 Fastboot）

> ⚠️ **HyperOS 3 警示**：切勿在未取证核对前盲写其它未验证的 SDAM 偏移（如直接照搬 SM8550 的 `0x85:0x70`），写错可能直接进入 **9008 (EDL)**。

## 3. 小米私有 `pmic_glink` 电池、快充旁路与焦点笔反向无线充协议

通过 ADSP `pmic_glink` 小米 OEM 扩展消息读写：
- **GET opcode**：`0x50`
- **SET opcode**：`0x51`
- 已验证属性（无 `CONFIG_MI_N2N3ANTIBURN` 时的索引）：
  - `XM_PROP_AUTHENTIC` (`0x04`)、`XM_PROP_VERIFY_PROCESS` (`0x13`)、`XM_PROP_VDM_CMD_VERIFIED` (`0x19`)、`XM_PROP_PD_VERIFED` *(sic)* (`0x1f`)
  - `XM_PROP_INPUT_SUSPEND` (`0x35`)、`XM_PROP_FASTCHGMODE` (`0x36`)、`XM_PROP_NIGHT_CHARGING` (`0x37`)
  - `XM_PROP_APDO_MAX` (`0x3b`)、`XM_PROP_POWER_MAX` (`0x3c`，67W 小米 `PD_PPS` 实测读出 `67`)
  - 无线反充与笔状态：`reverse_chg_mode` (`0x47`)、`reverse_chg_state` (`0x48`)、`tx_iout` (`0x61`)、`tx_vout` (`0x62`)、`pen_soc` (`0x63`)、`pen_hall3` (`0x64`)、`pen_hall4` (`0x65`)、`pen_place_err` (`0x66`)
- **焦点笔反向无线充实测行为**：
  - 写入 `reverse_chg_mode = 1` 开启 Qi 反向充电发射，实测 `tx_vout ≈ 6063 mV`、`tx_iout ≈ 162 mA`，可读 `pen_soc`（`0..100`）。
  - `pen_hall3`：`0` = 磁吸吸附，`1` = 脱离。
  - **UI 判据避坑**：第三方磁吸保护壳可能误触发 `pen_hall3 = 0`（attached），此时 `tx_vout = 0`、`power_mw = 0`。判断“正在给笔充电”必须检查实际发射功率（`power_mw > 0` 或 `tx_vout > 1000 && tx_iout > 0`）。
- **旁路供电（Bypass Charging）实测结论（67W 小米 `PD_PPS` 实机验证）**：
  - **真硬件旁路通道（推荐）**：向高通标准属性 `BATT_CHG_CTRL_LIM`（温控档位 `thermal_level`，范围 `0..15`）写入 **`15`**（同时保持 `charge_control_end_threshold = 100`、`input_suspend = 0`）。ADSP 会自动退出 2:1 电荷泵直充、将电池快充电流 `FCC` 压至 `0`，改由 PMIC Buck（`9 V / 3.0 A = 27 W` 动态余量）直供 `Vsys` 承接整机负载：
    - 空载实测：USB 输入 `403 mA @ 8.97 V`（`3.61 W`），电池电流锁在 `-90 mA`（`-0.36 W`）；
    - 4 核 CPU 满载阶跃：USB 输入实时拉升至 **`1156 mA @ 8.93 V`（`10.32 W`）**，电池电流仅 `-137 mA`（`-0.55 W`），卸载后回落至 `369 mA @ 8.98 V`（`3.31 W`）；
    - 写回 `thermal_level = 0` 立即恢复 67W 电荷泵快充（`thermal_level = 14` 为 PMIC Buck 接管 + `~390 mA` 涓流）。
  - **易混淆通道辨析（避坑）**：
    - `BC_CHG_CTRL_LIMIT_EN`（`0x48` / `charge_control_end_threshold`）：在 `PD_PPS` 模式下仅停止充电且维持 Buck 低输入（`~69–153 mA`），电池仍以 `-500 ~ -693 mA` 按迟滞回落至 `start_threshold` 后复充，**不是真旁路**，且不可与 `thermal_level = 15` 叠加（会反向拉低 Buck 输出）。
    - `XM_PROP_INPUT_SUSPEND`（`0x35`）：直接切断 VBUS 输入（`usb.online = 0`），整机 100% 走电池放电，**不是旁路供电**（仅用于标准 PD 卡 1.5A 时 `1 -> 0` 脉冲重触发 AICL）。
    - `XM_PROP_NIGHT_CHARGING`（`0x37`）：ADSP 接受读写（`0/1`），但在中低电量（实测 `69%`）下不阻断快充，属高电量夜间停充策略。

## 4. 休眠特性实测（`s2idle` vs `deep`）

- **`s2idle` + PSCI OSI + WCN7850 WoWLAN + 磁吸键盘唤醒**：
  - 每次 `s2idle` 均可正常进入 `cluster-sleep-2`、`cx`、`pcie_0_gdsc`、`pcie_0_phy_gdsc` 休眠状态（`mx` 全程 `off-0`）。
  - 启用 `control=auto` + `pcie_aspm=powersupersave` 后零 AER 错误，TCP-22 SYN 硬件 pattern-match 直连 SSH 唤醒耗时约 **`~850–890 ms`**，Magic Packet 唤醒约 **`~1.4 s`**，45s 静默零误醒。
  - **WN8030 磁吸键盘按压唤醒（实机验证）**：挂起时必须置位 `sleep_gpio = 1`（逻辑有效，因低有效对应物理拉低）并保持 `tlmm` GPIO `116`（`wn8030_irq`）`enable_irq_wake`（若保持 `sleep_gpio = 0` 未置位，MCU 会在进 `s2idle` 后约 `150–220 ms` 自触发中断导致自醒）；另外挂起关背光后需等待约 `60 ms` 排空 ACK 中断，并在唤醒瞬间屏蔽/释放原始唤醒键 HID 报告以防粘键连发。
  - 注意：`s2idle` 期间 `tick_freeze` 会暂停单调时钟，因此 sysfs/debugfs 中的 `s2idle/time` 和 `Time(ms)` 不会累加完整壁钟休眠时长，应以 `Usage` / `S2idle` 计数与壁钟对比判断。
- **`deep` 休眠**：
  - 实测存在约 **`480 s`（8 分钟及其整数倍）** 的周期性 ADSP `pmic_glink` 心跳自唤醒，与 WoWLAN 改动无关。
