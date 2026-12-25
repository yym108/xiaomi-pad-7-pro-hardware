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
- **USID `7` (`pm8550b`)**：eUSB2 Repeater (`0xfd00`)。

## 2. SDAM 重启原因（已实机验证）

- **SDAM 节点**：`pmk8550`（USID `0`）偏移 `0x7100`（PPID `0x071`），字节偏移 **`0x48`**，`bits [7:1]`（`shift=1, width=7`）：
  - `0x01`：进入 Recovery
  - `0x02`：进入 **Fastboot / Bootloader**（已实机验证，冷重启直接进 Fastboot）

> ⚠️ **HyperOS 3 警示**：切勿在未取证核对前盲写其它未验证的 SDAM 偏移（如直接照搬 SM8550 的 `0x85:0x70`），写错可能直接进入 **9008 (EDL)**。

## 3. 小米私有 `pmic_glink` 电池与焦点笔反向无线充协议

通过 ADSP `pmic_glink` 小米 OEM 扩展消息读写：
- **GET opcode**：`0x50`
- **SET opcode**：`0x51`
- 已验证属性：`pen_soc`、`tx_vout`、`tx_iout`、`reverse_chg_state`、`reverse_chg_mode`、`pen_hall3`、`pen_hall4`、`pen_place_err`。
- 实测行为：
  - 写入 `reverse_chg_mode = 1` 开启 Qi 反向充电发射，实测 `tx_vout ≈ 6063 mV`、`tx_iout ≈ 162 mA`，可读 `pen_soc`（`0..100`）。
  - `pen_hall3`：`0` = 磁吸吸附，`1` = 脱离。
  - **UI 判据避坑**：第三方磁吸保护壳可能误触发 `pen_hall3 = 0`（attached），此时 `tx_vout = 0`、`power_mw = 0`。判断“正在给笔充电”必须检查实际发射功率（`power_mw > 0` 或 `tx_vout > 1000 && tx_iout > 0`）。

## 4. 休眠特性实测（`s2idle` vs `deep`）

- **`s2idle` + PSCI OSI + WCN7850 WoWLAN**：
  - 每次 `s2idle` 均可正常进入 `cluster-sleep-2`、`cx`、`pcie_0_gdsc`、`pcie_0_phy_gdsc` 休眠状态（`mx` 全程 `off-0`）。
  - 启用 `control=auto` + `pcie_aspm=powersupersave` 后零 AER 错误，TCP-22 SYN 硬件 pattern-match 直连 SSH 唤醒耗时约 **`~850–890 ms`**，Magic Packet 唤醒约 **`~1.4 s`**，45s 静默零误醒。
  - 注意：`s2idle` 期间 `tick_freeze` 会暂停单调时钟，因此 sysfs/debugfs 中的 `s2idle/time` 和 `Time(ms)` 不会累加完整壁钟休眠时长，应以 `Usage` / `S2idle` 计数与壁钟对比判断。
- **`deep` 休眠**：
  - 实测存在约 **`480 s`（8 分钟及其整数倍）** 的周期性 ADSP `pmic_glink` 心跳自唤醒，与 WoWLAN 改动无关。
