# 01 — SoC、内存布局与引导交接

> **范围**：小米平板 7 Pro（`muyu` / `24091RPADC`） · **SoC**：Qualcomm SM8635（`cliffs` / Snapdragon 8s Gen 3）

## 1. CPU 拓扑与 PSCI OSI 空闲状态

ARMv9.2 八核（1+4+3），`entry-method = "psci"`，`psci-1.0` / `smc`：

| 核心 | MPIDR | 微架构 | 簇 |
|---|---|---|---|
| `cpu0..cpu2` | `0x000` / `0x100` / `0x200` | Cortex-A520 | Silver |
| `cpu3..cpu6` | `0x300` / `0x400` / `0x500` / `0x600` | Cortex-A720 | Gold |
| `cpu7` | `0x700` | Cortex-X4 | Gold+ |

实测已验证 **PSCI OSI（OS-Initiated）模式** 可正常工作：

| 状态名 | PSCI 参数 | 进入延迟 (us) | 退出延迟 (us) | 最小驻留 (us) |
|---|---|---|---|---|
| `silver-rail-power-collapse` | `0x40000004` | 550 | 750 | 6700 |
| `gold-rail-power-collapse` | `0x40000004` | 550 | 1050 | 7951 |
| `gold-plus-rail-power-collapse` | `0x40000004` | 500 | 1350 | 7480 |
| `cluster-sleep-0` | `0x41000044` | 750 | 2350 | 9144 |
| `cluster-sleep-1` | `0x41001344` | 1561 | 2801 | 8550 |
| `cluster-sleep-2` | `0x4100b344` | 2800 | 4400 | 10150 |

## 2. 物理内存与 SKU 兼容策略

`muyu` 存在 **8 GB / 12 GB / 16 GB** 多种内存 SKU。

> **重要工程结论**：绝对不要在内核/DTB/UEFI 中写死单一 12 GB 内存布局（否则 8 GB 机型会越界访问不存在的物理地址）。高通 ABL 会通过 `x0` 传入的 FDT `/memory` 节点给出当前机器真实的可用内存段（实测 12 GB SKU 传入 **18 个内存段，合计 `11797 MiB`**，Linux 启用后可用内存约 `10.85 GiB`）。

静态 12 GB 参考段（仅作对照）：
- `0x00a1980000` (size `0x0036680000`)
- `0x00e34b0000` (size `0x001c350000`)
- `0x08c0000000` (size `0x00c0000000`)
- `0x0980000000` (size `0x0180000000`)

## 3. 关键保留内存（Reserved Memory）

| 区域名 | 起始地址 | 大小 | 用途 / 备注 |
|---|---|---|---|
| `gunyah_hyp` | `0x80000000` | `0x00e00000` | Hypervisor |
| `cpusys_vm` | `0x80e00000` | `0x00400000` | CPU VM |
| `tags` | `0x81200000` | `0x004e0000` | 启动标签 |
| `xbl_dtlog` | `0x81a00000` | `0x00040000` | XBL DT 日志 |
| `aop_image` | `0x81c00000` | `0x00060000` | AOP 固件 |
| `aop_cmd_db` | `0x81c60000` | `0x00020000` | `qcom,cmd-db` |
| `aop_config` | `0x81c80000` | `0x00020000` | AOP 配置 |
| `uefi_log` | `0x81ce4000` | `0x00010000` | 原厂 UEFI 日志 |
| `smem` | `0x81d00000` | `0x00200000` | `qcom,smem` |
| `mpss` | `0x8bc00000` | `0x0cd00000` | MPSS 保留区 |
| `gpu_microcode` | `0x9899a000` | `0x00002000` | GPU 微码 |
| `video` | `0x9899c000` | `0x00800000` | Iris VPU |
| `cvp` | `0x9919c000` | `0x00700000` | CVP |
| `cdsp` | `0x99900000` | `0x01400000` | CDSP |
| `camera` | `0x9b300000` | `0x00800000` | 相机固件 |
| `wpss` | `0x9bb00000` | `0x01900000` | WPSS |
| `adsp_slpi` | `0x9d400000` | `0x04500000` | ADSP / SLPI |
| `ramoops` | `0xa7000000` | `0x00400000` | 内核 ramoops 保留区 |
| `tz_apps` | `0xd8800000` | `0x093b0000` | TZ Apps |
| `cont_splash_fb` | `0xe3940000` | `0x02b00000` | ABL 连续帧缓冲 |

## 4. 早期帧缓冲（SimpleFB）

| 参数 | 值 |
|---|---|
| 基址 | `0xe3940000` |
| 大小 | `0x02b00000` (43 MiB) |
| 分辨率 | `3200 × 2136` |
| Stride | `12800` bytes (`3200 × 4`) |
| 像素格式 | `a8r8g8b8` |
| 依赖电源域 | `RPMHPD_MMCX` (`opp_nom`) |

## 5. 固件与 A/B 引导基线

- 已验证原厂固件基线：**HyperOS 3（`OS3.0.307.0`）**。
- Android Boot Image header version **4**（`boot_a` / `boot_b`），无独立 `ramdisk` 时亦可由 ABL 直启。
- 在 A/B 双系统场景下，Slot A 可保持原厂 HyperOS 不变，Slot B 放第三方内核/引导。
