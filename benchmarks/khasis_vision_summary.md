# Khasis-Vision Benchmark & Full-Network 0-LSB Sign-Off Summary

> **Updated**: 2027-01-03  
> **Scope**: Hardware-native ultra-tiny QAT vision expert evaluated on synthetic multi-vendor BIOS/stress UI images (6 motherboard vendors, 66 unique BIOS labels) with MJPEG compression artifacts (q=32–85), scaling jitter, color drift, and blur.

---

## 1. PoT W4A8 QAT Iteration (Tesla T4 · PyTorch 2.14.1)

| Version | Params (L1+L2) | INT4 BRAM | L2 Steps / Samples | L1 Acc (W4A8) | L1 ROI IoU | L2 Char Acc (W4A8) | L2 Exact Match (W4A8) | Gate Fallback Rate |
| :--- | ---: | ---: | :--- | ---: | ---: | ---: | ---: | ---: |
| v1 | 82,237 | 40.15 KB | T=32 / 6,000 | 100.00% | 0.6754 | 73.24% (CER 26.76%) | 17.25% | 99.33% |
| v2 | 132,957 | 64.92 KB | T=32 / 6,000 | 100.00% | 0.7060 | 95.49% (CER 4.51%) | 70.50% | 64.67% |
| **v3** | **132,957** | **64.92 KB** | **T=64 / 12,000** | **100.00%** | **0.6551** | **99.46% (CER 0.54%)** | **95.42%** | **51.58%** |

- **Fail-Closed Safety Gate**: Any prediction with confidence `< 0.98` or touching high-risk voltage terms (`VDD`, `VDDQ`, `VPP`, `VCCSA`, `VSOC`, `Voltage`, etc.) forces secondary local confirmation before emitting HID actions.

---

## 2. Full-Network End-to-End 0-LSB Verification (`Icarus Verilog 14.0`)

Verified on an x86-64 workstation using `iverilog -g2001` / `vvp` with **end-to-end ping-pong buffer chaining** (each stage consumes the previous stage's RTL/testbench output buffer directly without resetting to golden vectors).

### 2.1 Summary Across All 33 Stages

| Metric | L1 Chain | L2 Chain | Full Network Total |
| :--- | ---: | ---: | ---: |
| Covered Stages | **19** (11× `khasis_mac8x8_tile` + 7× DW + 1× Pool) | **14** (8× `khasis_mac8x8_tile` + 6× DW) | **33** |
| Pass / Fail | **19 / 0** | **14 / 0** | **33 / 0** |
| Checked Output Elements | **85,547** | **158,336** | **243,883** |
| `mismatches` | **0** | **0** | **0** |
| `max_abs_lsb` | **0** | **0** | **0** |
| Unpadded Real-MAC Zero-Skip Rate | **40.54%** | **66.38%** | **60.92%** |
| Measured Tile Cycles | 56,994 | 155,520 | 212,514 |
| Est. Total Cycles (incl. DW/Pool) | 82,626 (`≈ 0.83 ms` @ 100 MHz) | 215,424 (`≈ 2.15 ms` @ 100 MHz) | 298,050 |

### 2.2 Key Edge Cases & Honest Verification Boundaries

1. **Real RTL Tile Coverage**: 19 compute-heavy stages (L1 `stem`, `feat0..6_pw`, `cls_head`, `roi_fc1`, `roi_fc2`; L2 `l2_stem`, `l2_blk3..6_pw`, `l2_seq_pw1`, `l2_seq_pw2`, `l2_classifier`) execute directly through the unmodified `khasis_mac8x8_tile` RTL module.
2. **Bit-Exact Behavioral Chaining**: Depthwise (`dw_pe_behav`) and `AdaptiveAvgPool2d(1)` (`avgpool_behav`) stages run as bit-exact Verilog behavioral engines inside the same chained testbench until dedicated DW/Pool RTL submodules are frozen.
3. **`pot_shift == 0` Bypass & Non-8-Multiple Heads**: Verified `l2_seq_dw2` (`pot_shift=0`, 10,240 elements, 0 LSB) and padded 8-lane output heads (`cls_head` 128→7, `roi_fc2` 32→4, `l2_classifier` 192→74 T=64 = 4,736 elements) at signed `INT32` accumulator logits.
4. **Host / PS Floating-Point Boundary**: `argmax`/`softmax`, `Sigmoid` (`roi_fc2`), and `log_softmax` + CTC decoding (`l2_classifier`) remain strictly on the host/PS side.
5. **Unpadded Zero-Skip Accounting**: Reported `60.92%` counts only real unpadded MACs so zero-padding to 8-lane boundaries does not inflate sparsity numbers.

---

## 3. Yosys Xilinx 7-Series (`xc7`) Tile Synthesis Comparison

| Primitive | `khasis_mac8x8_tile` (DSP) | % Zynq-7010 | % Zynq-7020 | `khasis_mac8x8_tile_nodsp` (Zero-DSP) | % Zynq-7010 | % Zynq-7020 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **`DSP48E1`** | **64** | 80.0% (64/80) | 29.1% (64/220) | **0** | **0.0%** | **0.0%** |
| **`LUT` (LUT1–6)** | **8,693** | 49.4% | 16.3% | **20,227** | 114.9% (fold to 4×4) | **38.0%** |
| **`CARRY4`** | 918 | — | — | 2,966 | — | — |
| **`FDCE` (FF)** | 385 | 1.1% | 0.4% | 385 | 1.1% | 0.4% |
| **Model Weights (INT4 BRAM)** | 64.92 KB | ~25% | ~10.6% | 64.92 KB | ~25% | ~10.6% |

> **Note**: Real camera/KVM frame capture fine-tuning is planned during physical FPGA bring-up.

---

## 4. `Khasis-Vision-Edge` (Tier 2 · `2.96M` Params) Pure-CPU `ORT 1.32.0` Benchmarks

Tier-2 edge vision stack: **`0.78M`-param Detector + `2.18M`-param OCR = `2.96M` parameters**, retaining the hardware-aligned design genes: **8-channel alignment**, **DSConv / ReLU6**, and **PoT W4A8** quantization. Measured on pure CPU with `ONNX Runtime 1.32.0` (`4` intra-op threads, `B=1` unless noted), **Static QDQ INT8**:

### 4.1 Per-Host Results

| Host CPU (`4T`) | Workload / Precision | Detector (`320×576`, B=1) | OCR (`32×256`, B=1 / B=4) | Single-Frame E2E (`Det + 4×OCR`) | 1080p 60-Frame Dirty-Rect Effective Mean | QDQ INT8 Speedup |
| :--- | :--- | ---: | ---: | ---: | :--- | :---: |
| **Laptop CPU** | **Static QDQ INT8** | **`3.67 ms`** (`272.8 FPS`) | **`0.41 / 1.24 ms`** | **`4.91 ms`** | **`5.83 ms`** (frame-diff mean `1.99 ms`, `90%` skipped) | **`2.48×`** vs. `12.18 ms` FP32 E2E |
| Laptop CPU | FP32 | — | — | `12.18 ms` | — | baseline |
| **Desktop `i5-13600KF`** | **Static QDQ INT8** | **`9.94 ms`** (`100.6 FPS`) | **`1.04 / 3.35 ms`** | **`13.29 ms`** | **`7.08 ms`** (frame-diff mean `1.82 ms`, `90%` skipped) | **`1.64×`** vs. `21.76 ms` FP32 E2E |
| Desktop `i5-13600KF` | FP32 | — | — | `21.76 ms` | — | baseline |

* **Desktop Context**: `i5-13600KF` numbers were collected during foreground interactive use with background workloads **not cleared**; they are reported as-is without quiet-window isolation.
* **Dirty-Rect Protocol**: 1080p 60-frame sequence effective mean includes per-frame 4×-stride `uint8` delta computation (frame-diff mean above); static frames skip both Detector and OCR (`90%` skipped).

### 4.2 Critical Engineering Finding: Static QDQ Only for Tiny DSConv

* **Required Path**: `quant_pre_process + quantize_static (QDQ INT8)`.
* **Prohibited Path**: Never apply `quantize_dynamic` to lightweight depthwise-separable convolutions. Runtime `DynamicQuantizeLinear` overhead makes execution **`10×–14×` slower** on these tiny layers despite nominal INT8 weights.
