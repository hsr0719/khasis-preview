# Khasis · Non-Von Neumann Digital Near-Memory Architecture (Public Preview)

> **Status**: `v0.1-preview` (Specification, Benchmarks & Public Schema)  
> **Scope of This Release**: Early timestamped public preview containing architecture specifications, the transport-agnostic `v0.1` binary bridge protocol, cross-region routing trace schema, and reproducible benchmark summaries. **Core RTL routing/scheduling internals and unreleased Chiplet fabric details remain private until the arXiv technical report / v1.0 release.**

[中文简介](#中文简介)

---

## Why Khasis?

Modern continuous-stream GUI agents (e.g., cloud VLM agents and 35B+ software-based multi-brain stacks) face four fundamental physical bottlenecks:
1. **Token / Cloud Cost Wall**: Streaming screenshots continuously consumes huge visual token budgets or relies on temporary free API promos while sending desktop contents to the cloud.
2. **Latency Wall**: Cloud round-trips sit around `1,000–3,000 ms`, unusable for real-time reflexes or deterministic control loops.
3. **OS Blind Spots**: Software agents lose sight and control during BIOS/UEFI, memory training, BSODs, OS reinstalls, or strict anti-cheat environments.
4. **Energy / Memory Wall**: General-purpose CPUs/GPUs waste most energy moving weights between off-chip DRAM and compute units, even during `Batch=1` sparse workloads where 95% of time is idle.

**Khasis** takes a **standard digital CMOS near-memory / digital CIM (PNM)** approach (100% compatible with standard digital EDA tools: `iverilog`, `yosys`, Vivado, Quartus — avoiding analog RRAM/Flash noise and SPICE-only flows):
- **Heterogeneous Region-Level Tile Fabric**: Flexible assembly of asymmetric compute/SRAM tiles with standard register-level Clock Enable (`CE`) sleep gating and event-driven `Valid/Ready` + Credit backpressure.
- **Zero-Token Physical Eye-Hand Peripheral (Planned v0.1–v1.0)**: Low-cost entry SoC FPGA (e.g., Zynq-7010/7020) acts purely as a **video-to-DOM translator & USB HID actuator** for any text-only AI Agent (via MCP/CLI), keeping **0 visual tokens**, **~2–5W standby power**, and **100% BIOS-to-desktop visibility**.
- **Long-Term North Star**: Converge toward biological-brain-class **<= 20W** embodied efficiency with on-chip local plasticity (`WEIGHT_PATCH` interface reserved).

---

## Verified Preview Benchmarks (Up to 2026-12-31)

### 1. `Khasis-Vision` Ultra-Tiny Hardware-Native QAT Vision Expert (Colab Tesla T4)
Trained purely on **8-aligned Depthwise+Pointwise Conv** blocks (`ReLU6`, BN-folded, Power-of-Two W4A8 QAT — no floating-point `LayerNorm`/`GELU`/`Softmax`) using multi-vendor BIOS/stress UI synthetic data with MJPEG compression artifacts (q=32–85), scaling jitter, color drift, and blur:

| Version | Params (L1+L2) | INT4 BRAM | L1 State Acc | L2 Char Acc (W4A8) | L2 Exact Match |
| :--- | ---: | ---: | ---: | ---: | ---: |
| v1 | 82,237 | 40.15 KB | 100.00% | 73.24% | 17.25% |
| v2 | 132,957 | 64.92 KB | 100.00% | 95.49% | 70.50% |
| **v3** | **132,957** | **64.92 KB** | **100.00%** | **99.46%** | **95.42%** |

* **0-LSB Bit-Exact Verification (`Icarus Verilog`)**: 28/28 Python integer reference layers match; full `DSConvBlock` (DW 3×3 + PW 1×1) passes **5,120/5,120** elements with **`max_abs_lsb = 0`** and **58.38% / 61.16% zero-skip rate**.
* **Safety Gate**: Low-confidence predictions (`< 0.98`) or high-risk voltage keywords (`VDD`/`VDDQ`/`VPP`/`VCCSA`/`VSOC`/`Voltage`) fall back to secondary local OCR verification (Fail-Closed).

### 2. Tile Synthesis Tradeoff (`Yosys xc7`)

| Primitive | `khasis_mac8x8_tile` (DSP) | % Zynq-7010 | % Zynq-7020 | `khasis_mac8x8_tile_nodsp` (Zero-DSP) | % Zynq-7010 | % Zynq-7020 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `DSP48E1` | **64** | 80.0% | 29.1% | **0** | 0.0% | 0.0% |
| `LUT` (LUT1–6) | **8,693** | 49.4% | 16.3% | **20,227** | 114.9% | **38.0%** |
| `FDCE` (FF) | 385 | 1.1% | 0.4% | 385 | 1.1% | 0.4% |
| Model INT4 BRAM | 64.92 KB | ~25% | ~10.6% | 64.92 KB | ~25% | ~10.6% |

### 3. Hardware Microarchitecture & Host Runtime Summary
Full audited tables are included in:
- [`benchmarks/khasis_vision_summary.md`](benchmarks/khasis_vision_summary.md)
- [`benchmarks/hardware_summary.md`](benchmarks/hardware_summary.md)
- [`benchmarks/software_summary.md`](benchmarks/software_summary.md)
- [`docs/PROTOCOL_V0_1.md`](docs/PROTOCOL_V0_1.md)
- [`docs/TRACE_SCHEMA.md`](docs/TRACE_SCHEMA.md)

---

## Honest Measurement Scope & Disclaimers

1. **FPGA vs. ASIC Energy**: FPGA on-chip BRAM is standard 6T SRAM with programmable routing overhead (~80–90% of absolute FPGA power). Therefore, FPGA measurements are strictly for **same-board controlled relative trade-offs** (gating on/off, tile granularity, on-chip vs. off-chip traffic); ASIC-level absolute power estimates are modeled separately via process energy tables (28nm/7nm).
2. **Board-Level Watts**: Real physical board power (PS + PL + DDR3 + leakage) and Vivado post-P&R `Fmax`/SAIF numbers will be published after physical bring-up on lab boards.
3. **Core IP Status**: Core NoC routing RTL, scheduling optimizations, and unreleased Chiplet fabric designs are intentionally omitted from this early preview.

---

## 中文简介

**`Khasis`（卡西斯）** 是一个面向 `Batch=1` 稀疏事件流、超低功耗常驻与端侧 AI Agent 的**标准数字 CMOS 近存/存算融合（PNM / Digital CIM）硬件架构**（全程兼容 `iverilog`/`yosys`/Vivado/Quartus，避开模拟存算工艺与噪声瓶颈）。

本仓库为 **`v0.1-preview` 分层开源预览版**，用于固定早期公开时间戳并开放协议规范、路由 Trace Schema 与已验证实测基准表；核心路由 RTL 源码与后续多芯粒（Chiplet）扩展细节暂留私有，将于技术报告 / v1.0 阶段陆续公开。

---

## License

Specifications, documentation, schemas, and benchmark summaries in this preview repository are licensed under **CC BY-NC 4.0** (Attribution-NonCommercial 4.0 International, see [`LICENSE`](LICENSE)). **Commercial use is strictly prohibited without prior written permission.**

本仓库内容采用 **CC BY-NC 4.0（署名-非商业性使用 4.0 国际许可协议）**，仅限个人学习、学术研究与非商业交流；**未经作者书面许可，严禁用于任何商业目的。** 如需商业授权或产学研合作，请通过 GitHub Issue 联系。
