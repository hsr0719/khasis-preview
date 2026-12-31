# Khasis-Vision Benchmark & Synthesis Summary (M2.1 – M2.4)

> **Date**: 2026-12-31  
> **Scope**: Hardware-native ultra-tiny QAT vision expert evaluated on synthetic multi-vendor BIOS/stress UI images (6 motherboard vendors, 66 unique BIOS labels) with MJPEG compression artifacts (q=32–85), scaling jitter, color drift, and blur.

---

## 1. PoT W4A8 QAT Iteration (Colab Tesla T4 · PyTorch 2.14.1)

| Version | Params (L1+L2) | INT4 BRAM | L2 Steps / Samples | L1 Acc (W4A8) | L1 ROI IoU | L2 Char Acc (W4A8) | L2 Exact Match (W4A8) | Gate Fallback Rate |
| :--- | ---: | ---: | :--- | ---: | ---: | ---: | ---: | ---: |
| v1 | 82,237 | 40.15 KB | T=32 / 6,000 | 100.00% | 0.6754 | 73.24% (CER 26.76%) | 17.25% | 99.33% |
| v2 | 132,957 | 64.92 KB | T=32 / 6,000 | 100.00% | 0.7060 | 95.49% (CER 4.51%) | 70.50% | 64.67% |
| **v3** | **132,957** | **64.92 KB** | **T=64 / 12,000** | **100.00%** | **0.6551** | **99.46% (CER 0.54%)** | **95.42%** | **51.58%** |

- **Fail-Closed Safety Gate**: Any prediction with confidence `< 0.98` or touching high-risk voltage terms (`VDD`, `VDDQ`, `VPP`, `VCCSA`, `VSOC`, `Voltage`, etc.) forces secondary local OCR confirmation before emitting HID actions.

---

## 2. Pure-Integer Reference & Verilog RTL 0-LSB Verification (`Icarus Verilog 12.0`)

| Layer / Scope | Coverage | Elements Checked | Mismatches | Max LSB Diff | Zero-Skip Rate |
| :--- | :--- | ---: | ---: | ---: | ---: |
| **Python Integer Reference** | L1 (15 layers) + L2 (13 layers) = **28 layers** | All layers | **0** | **0** | — |
| **DSP Tile `feat4_dw`** | 3×3 Depthwise (pad=1, stride=1, groups=64) | 2,560 | **0** | **0** | **58.38%** |
| **DSP Tile `feat4_pw`** | 1×1 Pointwise (chained after DW RTL output) | 2,560 | **0** | **0** | **61.16%** |
| **Zero-DSP Tile `DSConvBlock`** | DW 3×3 + PW 1×1 chained (shift-add, 0 DSP) | 5,120 | **0** | **0** | **58.38% / 61.16%** |

---

## 3. Yosys 0.33 Xilinx 7-Series (`xc7`) Synthesis Comparison

| Primitive | `khasis_mac8x8_tile` (DSP) | % Zynq-7010 | % Zynq-7020 | `khasis_mac8x8_tile_nodsp` (Zero-DSP) | % Zynq-7010 | % Zynq-7020 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **`DSP48E1`** | **64** | 80.0% (64/80) | 29.1% (64/220) | **0** | **0.0%** | **0.0%** |
| **`LUT` (LUT1–6)** | **8,693** | 49.4% | 16.3% | **20,227** | 114.9% (fold to 4×4) | **38.0%** |
| **`CARRY4`** | 918 | — | — | 2,966 | — | — |
| **`FDCE` (FF)** | 385 | 1.1% | 0.4% | 385 | 1.1% | 0.4% |
| **Model Weights (INT4 BRAM)** | 64.92 KB | ~25% | ~10.6% | 64.92 KB | ~25% | ~10.6% |

> **Note**: Real camera/KVM frame capture fine-tuning is planned during physical FPGA bring-up.
