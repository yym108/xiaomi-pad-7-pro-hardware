# 05 — 音频、摄像头、视频编解码与 GPU

## 1. 音频子系统

### 四路智能功放（AW88261）
挂载于 `i2c11`（`0x0088c000`，`qupv3_1 SE3`，400 kHz）：

| 声道 | 位置 | I2C 地址 | 复位 GPIO（高有效） | 备注 |
|---|---|---|---|---|
| 0 | `SpkrTopLeft` | `0x34` | `tlmm` 30 | `dvdd = vreg_l7b_1p8`，需关闭 PLL check |
| 1 | `SpkrBotLeft` | `0x35` | `tlmm` 149 | 同上 |
| 2 | `SpkrTopRight` | `0x36` | `tlmm` 123 | 同上 |
| 3 | `SpkrBotRight` | `0x37` | `tlmm` 124 | 同上 |

### WCD9395 Codec 与 SoundWire
- Codec：`qcom,wcd9395-codec`，复位 `lpass_tlmm` GPIO `12`（低有效）。
- `lpass_rxmacro` `0x06ac0000` / `swr1` `0x06ad0000`。
- `lpass_txmacro` `0x06ae0000` / `swr2` `0x06d30000`。
- `lpass_vamacro` `0x06d44000`。
- 麦克风偏置：`micbias1..4 = 2.75 V`；内置双麦路径对应 `AMIC1 + AMIC3`。

## 2. 摄像头

| 位置 | 传感器 | 控制总线与地址 | MCLK | 复位 GPIO | CSI Lanes / 链路频率 | 旋转角 |
|---|---|---|---|---|---|---|
| 后置广角（50MP） | Samsung `S5KJN1` | `cci0_i2c1` (`0x0ac15000`) `@ 0x10` | `MCLK0` (`gpio64`, 24 MHz) | `tlmm` 14（低有效） | 4-lane, `700 MHz` | `90°` |
| 前置（32MP） | OmniVision `OV32D40` | `i2c8` (`0x00880000`) `@ 0x10` | `MCLK4` (`gpio68`, 19.2 MHz) | `tlmm` 3（低有效） | 4-lane, `842.4 MHz` | `270°` |

- 供电：后摄 `l1n(1.05V)` / `l3n(2.8V)` / `l4n(1.8V)` / `l7n(2.8V AF)`；前摄 `l2n(1.2V)` / `l5n(1.8V)` / `l6n(2.8V)`。

## 3. 视频编解码（Iris 3.3 VPU）

- 基址：`0x0aa00000`。
- 架构：**Iris 3.3（2-pipe）**，需要配合 `cliffs` QoS 寄存器预设工作（不同于早期 SM8550/8650 3-pipe 配置）。

## 4. GPU（Adreno 735）

- GPU 基址：`0x03d00000`（`cx_mem 0x03d9e000`, `cx_dbgc 0x03d61000`, GIC SPI `300`）。
- GMU 基址：`0x03d6a000`（size `0x35000`，OPP `220 MHz` / `550 MHz`）。
- Adreno SMMU：`0x03da0000`（size `0x40000`）。
- Chip ID：`0x43030b00`。
- **关键勘误**：在部分上游表中该 ID 被归入 A750 代际并豁免若干特性，实际硬件行为属于 **A740 Gen2**（不应设置 A750 的 UBWC merged UFC / TP flaghint 位，应使用 A740 的时钟门控表 `hwcg` 与时间戳寄存器）。
