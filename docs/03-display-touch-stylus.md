# 03 — 显示、双背光、触控与手写笔

## 1. Dual-DSI 面板与供应商识别

- 控制器：`mdss_dsi0`（`0x0ae94000` / PHY `0x0ae95000`）+ `mdss_dsi1`（`0x0ae96000` / PHY `0x0ae97000`）双通道同步输出。
- 物理分辨率：`3200 × 2136`，DSC 1.1 压缩传输。
- 面板复位：`tlmm` GPIO `2`（低有效）。
- 逻辑供电：`vreg_l8b_1p9`。
- **双供应商面板自动识别**：通过 `tlmm` GPIO `26`（`lcd_id`）输入电平区分，无需硬编码：

| `GPIO 26` 电平 | 面板厂商 | 对应触控固件名 |
|---|---|---|
| `0`（Low） | **天马（Tianma）** | `novatek_nt36532_o81_fw_tm.bin` |
| `1`（High） | **华星（CSOT）** | `novatek_nt36532_o81_fw_csot.bin` |

> 备注：两种面板的时序与 DSC 参数一致，仅初始化 DCS 命令序列不同；引导早期可直接复用 ABL 留下的 `SimpleFB`（`0xe3940000`）。

## 2. 双 KTZ8866 背光控制器

本机使用**两颗**独立 Kinetic KTZ8866（I2C 地址均为 `0x11`），分别挂载在不同 QUPv3 控制器上：
- 主背光：`i2c0`（`0x00a80000`）地址 `0x11`
- 副背光：`i2c12`（`0x00890000`）地址 `0x11`

**实机踩坑记录**：灭屏/关机前必须**同时熄灭两颗 KTZ8866**，否则切换视频流瞬间可能出现花屏闪烁。调光时两个背光设备也应同步写入亮度值。

## 3. Novatek NT36532 SPI 触控（TDDI）

- 总线：`spi4`（`0x00a90000`），`cs0`，`spi-max-frequency = 19.2 MHz`。
- 中断引脚：`tlmm` GPIO `54`（`EDGE_RISING`）。
- 厂商区分：`tlmm` GPIO `26`（读取一次后释放，避免与面板驱动争抢共享 GPIO）。
- DPMS/息屏恢复后需重载 TDDI 固件并同步恢复手写笔模式。
- **LPWG 息屏保电实测**：在 `nt36532_unprepare()` 仅执行 MIPI DCS `0x28`（Display OFF）+ `0x10`（Sleep IN）且跳过 `reset_gpio` 与 `vddio` 断电时，TDDI 芯片与 SRAM 保持存活（`0x11c478` 固件校验头可读），向 `0x11c450` 下发 `0x13` / `13 01` 均被固件消费清零，但 `novatek_nt36532_o81_fw_tm.bin`（THP 固件）启用双击手势中断的具体子命令尚未完全查明。

## 4. 小米焦点触控笔（Focus Pen / P81c）

- 电磁/主动触控信号经由 **NT36532** 采集，支持 Mat2/Mat3 环形电极倾角与 8192 级压感（压感与按键需配合 BLE 链路）。
- **磁吸无线反向充电（Qi TX）**：由 ADSP / `pmic_glink` 小米私有协议控制，详见 [`06-power-pmic-reboot.md`](06-power-pmic-reboot.md)。
