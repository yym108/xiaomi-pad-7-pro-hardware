# Xiaomi Pad 7 Pro (`muyu` / SM8635) Hardware Specification

[中文](README.md)

Verified board-level hardware specifications for the **Xiaomi Pad 7 Pro** (codename `muyu`, model `24091RPADC`, Qualcomm SM8635 / Snapdragon 8s Gen 3), covering memory layout, core MMIO, interrupts and SMMU, QUPv3/CCI buses, GPIO/pinmux tables, display/touch/peripheral wiring, PMIC/SDAM reboot registers, 67W PD_PPS bypass charging, and wireless pen charging protocol notes.

Contains hardware parameters, protocol documentation, and structured JSON data only — no kernel driver source code, firmware blobs, or personal device identifiers.

---

## Licensing

| Scope | License |
|---|---|
| `data/` (machine-readable JSON tables & schemas) | [MIT License](LICENSE-MIT) |
| `README*.md`, `CHECKLIST.md`, `docs/*.md` | [CC BY 4.0](LICENSE-CC-BY-4.0) |

---

## Documentation Index

- Bring-up status checklist: [`CHECKLIST.md`](CHECKLIST.md)
- Machine-readable database: [`data/muyu-hardware.json`](data/muyu-hardware.json)
1. [`docs/01-soc-memory-boot.md`](docs/01-soc-memory-boot.md) — SoC, CPU/PSCI OSI, reserved memory, SimpleFB & ABL handoff
2. [`docs/02-mmio-buses-gpios.md`](docs/02-mmio-buses-gpios.md) — Core MMIO, GIC/SMMU, QUPv3 buses & TLMM pinmux map
3. [`docs/03-display-touch-stylus.md`](docs/03-display-touch-stylus.md) — Dual-DSI vendor detection, dual KTZ8866 backlights, NT36532 & Focus Pen
4. [`docs/04-peripherals-connectivity.md`](docs/04-peripherals-connectivity.md) — UFS, PCIe0/WCN7850, USB-C/DP Alt-Mode, WN8030 keyboard, Hall sensors & fingerprint
5. [`docs/05-audio-camera-media.md`](docs/05-audio-camera-media.md) — Quad AW88261, WCD9395, rear/front cameras, Iris 3.3 & Adreno 735
6. [`docs/06-power-pmic-reboot.md`](docs/06-power-pmic-reboot.md) — SPMI/PMIC, SDAM reboot reasons, 67W PD_PPS bypass charging, wireless pen TX & sleep behavior
