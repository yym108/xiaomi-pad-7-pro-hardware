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
- **LPWG 低功耗双击亮屏协议（已实机验证，DPMS 与完整 `s2idle` 均通过）**：
  - 面板 `nt36532_unprepare()` 仅执行 MIPI DCS `0x28`（Display OFF）+ `0x10`（Sleep IN），**跳过 `reset_gpio` 拉低与逻辑供电断电**以保持 TDDI 芯片与 SRAM 存活。
  - **必须在 `nt36532_off()` 之前**（`panel_unpreparing` 阶段）先静默触控中断，再向主机命令寄存器 `0x11c450` 依次执行小米 `o81`/`o82` THP 4 步序列：
    1. `{ 0xbf, 0x11, 0x00, 0x01, 0x00 }`（轮询 `0x11c450 == 0` 确认 ACK，使能双击手势）
    2. `{ 0xbf, 0x1b, 0x00, 0x00, 0x00 }`（轮询 `0x11c450 == 0` 确认 ACK，禁用单击手势防误唤醒）
    3. `{ 0x7b, 0x00 }`（等待 `35 ms`，关闭主动手写笔扫描）
    4. `{ 0x13 }`（等待 `35 ms`，进入 LPWG 手势监听模式）
  - 开启 `tlmm` GPIO `54` 唤醒中断（`enable_irq_wake`）；进入系统 `s2idle` 前需在 SPI 从设备 `pm.suspend` 中 `disable_irq`（保持 wake 属性），待父控制器 `spi4` 恢复后于 `pm.resume` 中 `enable_irq`，避免早于 SPI 控制器恢复读取触发 `-ESHUTDOWN`。
  - 双击触发后从 `0x11c400` 读取 **65 字节**事件包，校验 8 位累加和 `sum & 0xff == 0`，解码 `id = ev[0] >> 3; if (id == 30 && ev[1] == 1) id = ev[2];`，双击固定为 **`id == 15`**（首部 `7f 01 0f ff ...`），单击不产生中断。
  - **Wayland 桌面点亮说明**：若用户态对主触控设备持有 `EVIOCGRAB`，需单独注册未被抓取的唤醒 `input_dev`；KDE KWin 6 的 `DpmsInputEventFilter` 会忽略 `KEY_WAKEUP`，需搭配上报无副作用修饰键（如 `KEY_LEFTSHIFT`）以在纯 DPMS 息屏态直接点亮屏幕。

## 4. 小米焦点触控笔（Focus Pen / P81c）

- 电磁/主动触控信号经由 **NT36532** 采集，支持 Mat2/Mat3 环形电极倾角与 8192 级压感（压感与按键需配合 BLE 链路）。
- **磁吸无线反向充电（Qi TX）**：由 ADSP / `pmic_glink` 小米私有协议控制，详见 [`06-power-pmic-reboot.md`](06-power-pmic-reboot.md)。
