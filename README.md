# Khasis · Non-Von Neumann Digital Near-Memory Architecture (Public Preview)

> **Status**: `v0.3-preview` (2027-01-03 · Specification, Commercial EDA Sign-Off, Edge CPU & Cross-Platform Benchmarks)  
> **Scope of This Release**: Timestamped public preview containing architecture specifications, the transport-agnostic `v0.1` binary bridge protocol, `v0.5` pure-text `Screen DOM` MCP schema with `WindowsLiveScreenBackend` safety boundaries, cross-region routing trace schema, and audited pre-board hardware/platform/edge-CPU benchmark summaries. **Core RTL routing/scheduling internals and unreleased Chiplet fabric details remain private until the arXiv technical report / v1.0 release.**

[中文简介](#中文简介)

---

## Why Khasis?

Modern continuous-stream GUI agents (e.g., cloud VLM agents and large software-based multi-model stacks) face four fundamental physical bottlenecks:
1. **Token / Cloud Cost Wall**: Streaming screenshots continuously consumes huge visual token budgets while sending desktop contents to the cloud.
2. **Latency Wall**: Cloud round-trips sit around `1,000–3,000 ms`, unusable for real-time reflexes or deterministic control loops.
3. **OS Blind Spots**: Software agents lose sight and control during BIOS/UEFI, memory training, BSODs, OS reinstalls, or strict anti-cheat environments.
4. **Energy / Memory Wall**: General-purpose CPUs/GPUs waste most energy moving weights and idling on `Batch=1` sparse workloads where >95% of peak compute sits unused.

**Khasis** takes a **standard digital CMOS near-memory / digital CIM (PNM)** approach (100% compatible with standard digital EDA tools: `iverilog`, `yosys`, Vivado, Quartus — avoiding analog RRAM/Flash noise and SPICE-only flows):
- **Heterogeneous Region-Level Tile Fabric**: Flexible assembly of asymmetric compute/SRAM tiles with register-level Clock Enable (`CE`) sleep gating, physical operand isolation, and event-driven `Valid/Ready` + Credit backpressure.
- **Zero-Token Physical Eye-Hand Peripheral (`v0.1 → v0.5 → v1.0`)**: Low-cost entry SoC FPGA acts purely as a **video-to-DOM translator & USB HID actuator** for any text-only AI Agent (via MCP/CLI), targeting **0 visual tokens**, **~2–5W standby power**, and **100% BIOS-to-desktop visibility**.
- **Long-Term North Star**: Converge toward biological-brain-class **<= 20W** embodied efficiency with on-chip local plasticity (`WEIGHT_PATCH` interface reserved).

---

## Verified Preview Benchmarks (Updated 2027-01-03)

### 1. `Khasis-Vision` Full-Network 0-LSB Sign-Off (33/33 Layers)
Trained purely on **8-aligned Depthwise+Pointwise Conv** blocks (`ReLU6`, BN-folded, Power-of-Two W4A8 QAT — no floating-point `LayerNorm`/`GELU`/`Softmax`) using multi-vendor BIOS/stress UI synthetic data with MJPEG compression artifacts (q=32–85), scaling jitter, color drift, and blur:

| Version | Params (L1+L2) | INT4 BRAM | L1 State Acc | L2 Char Acc (W4A8) | L2 Exact Match |
| :--- | ---: | ---: | ---: | ---: | ---: |
| v1 | 82,237 | 40.15 KB | 100.00% | 73.24% | 17.25% |
| v2 | 132,957 | 64.92 KB | 100.00% | 95.49% | 70.50% |
| **v3** | **132,957** | **64.92 KB** | **100.00%** | **99.46%** | **95.42%** |

* **Full-Network End-to-End 0-LSB Sign-Off (`Icarus Verilog 14.0`)**: **33/33 layers** (L1 19 stages + L2 14 stages, ping-pong chained without resetting to golden vectors) pass **243,883 / 243,883** checked output elements with **`0` mismatches** and **`max_abs_lsb = 0`**, achieving **60.92%** unpadded real-MAC zero-skip rate (`L1 ≈ 0.83 ms`, `L2 ≈ 2.15 ms` estimated @ 100 MHz).
* **Safety Gate**: Low-confidence predictions (`< 0.98`) or high-risk voltage keywords (`VDD`/`VDDQ`/`VPP`/`VCCSA`/`VSOC`/`Voltage`) trigger Fail-Closed confirmation.

### 2. Commercial EDA Sign-Off: Stage 5 r2 Minimal Bring-Up SoC (`Quartus Prime Lite 25.1std.0`)
Target device: **Intel Cyclone V SoC `5CSEBA6U23I7`** (41,910 ALMs, 112 DSPs, 553 M10K; 50 MHz SDC constraint, `VIRTUAL_PIN` pre-board sign-off):

| Metric | `khasis_mini_top` (Stage 5 r2) | Notes |
| :--- | :--- | :--- |
| **Resource Utilization** | **2,632 ALMs (6%)**, 3,329 FFs, 64 DSPs (57%), 0 M10K | Integrates `mac8x8_tile` + `xy_credit_router` + `0xAA55` v0.1 bridge + reset sync / RX slice / TX watchdog |
| **Dual-Corner STA (50 MHz)** | Slow **`65.39 MHz`** (`+4.707 ns`), Fast **`132.89 MHz`** (`+12.475 ns`) | **0 Setup / 0 Hold violations** across both corners |
| **Physical Operand Isolation** | **320 / 320** (`64 act_iso` + `256 wgt_iso`) survived post-fit | Verified in post-fit netlist & timing paths |
| **NoC Regression (2×2 Mesh)** | 64 multi-hop packets, 129 hops, 104 credit stalls | **0 drops, 0 duplicates, 0 overflows, 0 deadlocks** |
| **Full-Top `quartus_pow` (50 MHz, High Conf.)** | `idle_sleep` **`28.44 mW`** vs `active_dense` **`30.22 mW`** (`-1.78 mW` / `-5.89%`) | Honest disclosure: device **Core Static = 412.42–412.44 mW (91.5%–91.9%)**; 50% sparse input did not lower full-top dynamic (`+0.06 mW`) |

### 3. Cross-Platform `Batch=1` Counter-Baseline (Same `132,957`-Param Network)
Measured on an x86-64 desktop host (`Intel Core i5-13600KF` + `NVIDIA GeForce RTX 5060 Ti 8GB` stock BIOS clocks, `PyTorch 2.14.1+cu132`, `onnxruntime 1.32.0`):

| Platform & Runtime | Workload | Latency (Mean / P99 / Max) | Power Metric (Strictly Non-Interchangeable) | Key Takeaway |
| :--- | :--- | :--- | :--- | :--- |
| **RTX 5060 Ti 8GB** (Stock, `FP32` CUDA Graph) | 60 FPS 1-stream E2E (`120 KB` H2D) | `0.227 ms` / `0.242 ms` (burst) | **`11.488 W`** NVML whole-board (`10.362 W` P3 idle; `R²=0.9996`) | Only **`0.0073%`** of `16.1 TFLOPS` FP32 peak (`0.1176%` even at 16 streams / 960 FPS); `191.47 mJ/frame` |
| **i5-13600KF** (1 P-Core, `FP32` ORT 1.32.0) | 60 FPS 1-stream | `0.275 ms` burst / `0.559 ms` P99 / `0.712 ms` max | `~3.76 W` RAPL CPU Package in quiet window (desktop noise `valid=False`) | Matches GPU latency at ~3× lower package power, but lacks BIOS/OS-blind visibility |
| **i5-13600KF** (1 E-Core `FP32` / 1 P-Core dyn. `INT8`) | 60 FPS 1-stream | Max tail **`14.23 ms`** / **`18.15 ms`** | Desktop background drift (`valid=False`) | General-purpose OS scheduling spikes exceed the `16.67 ms` 60 FPS frame budget |

### 4. `Khasis-Vision-Edge` (Tier 2 · `2.96M` Params) Pure-CPU `ORT 1.32.0` Benchmarks
Hardware-native tiny edge stack: `0.78M`-param Detector + `2.18M`-param OCR (`2.96M` total), built from **8-channel aligned** blocks with **DSConv / ReLU6** and **PoT W4A8** hardware-aligned quantization genes. Measured on pure CPU with `ONNX Runtime 1.32.0` (4 threads, `B=1` unless noted):

| Host CPU (`4` threads) | Precision | Detector (`320×576`, B=1) | OCR (`32×256`, B=1 / B=4) | Single-Frame E2E (`Det + 4×OCR`) | 1080p 60-Frame Dirty-Rect Effective Mean | QDQ INT8 Speedup vs. FP32 |
| :--- | :--- | ---: | ---: | ---: | :--- | :---: |
| **Laptop CPU** | **Static QDQ INT8** | **`3.67 ms`** (`272.8 FPS`) | **`0.41 / 1.24 ms`** | **`4.91 ms`** | **`5.83 ms`** (frame-diff mean `1.99 ms`, `90%` frames skipped) | **`2.48×`** (`12.18 ms` FP32 E2E) |
| Laptop CPU | FP32 | — | — | `12.18 ms` | — | baseline |
| **Desktop `i5-13600KF`** | **Static QDQ INT8** | **`9.94 ms`** (`100.6 FPS`) | **`1.04 / 3.35 ms`** | **`13.29 ms`** | **`7.08 ms`** (frame-diff mean `1.82 ms`, `90%` frames skipped) | **`1.64×`** (`21.76 ms` FP32 E2E) |
| Desktop `i5-13600KF` | FP32 | — | — | `21.76 ms` | — | baseline |

* **Desktop Measurement Context**: Foreground interactive use on `i5-13600KF` with background workloads not cleared; presented as-is rather than an isolated quiet-window number.
* **Critical Engineering Finding (Do Not Use Dynamic Quantization on Tiny DSConv)**: Always use `quant_pre_process + quantize_static (QDQ INT8)`. Applying `quantize_dynamic` to lightweight depthwise-separable convolutions injects runtime `DynamicQuantizeLinear` overhead and is **`10×–14×` slower**.

### 5. `Screen DOM` v0.5 Token-Reduction Proxy Summary
A 60-second 1 FPS stream (`1 Full + 5 Incremental Edits + 54 Heartbeats`) occupies only **`2,885 B` / `737` text tokens**:

| VLM Provider (Public Billing Formula Proxy) | Input Resolution | Tokens / Frame | 60s Stream Tokens | Reduction vs. `Screen DOM` |
| :--- | :--- | ---: | ---: | ---: |
| OpenAI `high` detail | `1920×1080` | `1,105` | `66,300` | **`98.89%`** (`98.9%`) |
| Google Gemini | `768×768` tiling | `1,548` | `92,880` | **`99.21%`** |
| Anthropic Claude | scaled ≤ `1568 px` | `1,843` | `110,580` | **`99.33%`** (`99.3%`) |

> **Disclosure**: These VLM token figures are **Public Billing Formula Proxies** calculated from published provider formulas—not live paid API billing measurements.

### 6. `WindowsLiveScreenBackend` Safety Boundary & Plug-and-Play Integration
* **Zero `torch` Runtime**: Pure-CPU ONNX runtime depends only on `onnxruntime` + `numpy` (+ optional `mss` for capture).
* **Safe by Default**: `--dry-run` is the default mode; input injection requires explicit `--live`, which uses pure `ctypes` Win32 `SendInput`.
* **Global Kill-Switch**: `Ctrl+Shift+Esc` / `Pause` key plus a top-left `(0..4, 0..4)` mouse-corner circuit breaker immediately halts the backend.
* **Guardrails**: `safe_rect` coordinate fencing, `50 ms` action throttling, hard-locked OS high-risk hotkeys (`CTRL+ALT+DEL` / `ALT+F4` / `WIN+L`), and full inheritance of the **Fail-Closed** high-risk interception contract.
* **MCP / CLI Plug-and-Play (Relative Paths Only)**:
```json
{
  "mcpServers": {
    "khasis-screen-dom": {
      "command": "python",
      "args": ["./win_live_backend.py", "--dry-run", "serve"]
    }
  }
}
```
```bash
python ./win_live_backend.py --dry-run diff
python ./win_live_backend.py --live --safe-rect 0,0,1920,1080 serve
```
See [`docs/SCREEN_DOM_SCHEMA_V0_5.md`](docs/SCREEN_DOM_SCHEMA_V0_5.md) for the full contract.

### 7. Audited Benchmark & Specification Index
- [`benchmarks/khasis_vision_summary.md`](benchmarks/khasis_vision_summary.md) — QAT progression, 33/33-layer 0-LSB sign-off, Tier-2 `Khasis-Vision-Edge` pure-CPU benchmarks, Yosys `xc7` DSP vs. Zero-DSP tradeoff
- [`benchmarks/hardware_summary.md`](benchmarks/hardware_summary.md) — L0 Yosys IP table + Quartus 25.1 Lite Stage 5 r2 STA & full-top `quartus_pow` breakdown
- [`benchmarks/platform_baseline_summary.md`](benchmarks/platform_baseline_summary.md) — RTX 5060 Ti & i5-13600KF cross-platform `Batch=1` baselines & power-scope boundaries
- [`benchmarks/software_summary.md`](benchmarks/software_summary.md) — Host runtime & memory benchmarks
- [`docs/PROTOCOL_V0_1.md`](docs/PROTOCOL_V0_1.md) — Transport-agnostic `v0.1` binary bridge protocol
- [`docs/SCREEN_DOM_SCHEMA_V0_5.md`](docs/SCREEN_DOM_SCHEMA_V0_5.md) — Pure-text `Screen DOM` v0.5 schema, 4 MCP tools, mock 1080p token-reduction proxies & `WindowsLiveScreenBackend` safety boundary
- [`docs/TRACE_SCHEMA.md`](docs/TRACE_SCHEMA.md) — Cross-region routing trace schema

---

## Honest Measurement Scope & Disclaimers

1. **No Apples-to-Oranges Power Mixing**: NVML whole-board GPU power (includes GDDR7, VRM, PCIe, display idle), Intel RAPL CPU Package power (excludes DRAM/VRM), and Quartus post-fit FPGA core power (`VIRTUAL_PIN`, dominated by ~412 mW device static leakage) measure **different physical boundaries** and must never be directly equated.
2. **Board-Level Watts Pending Bring-Up**: Real physical board power (PS + PL + DDR3 + regulator losses) and physical-pin post-P&R `Fmax` will be published after physical bring-up on lab FPGA hardware.
3. **Core IP Status**: Core NoC routing RTL, scheduling optimizations, and unreleased Chiplet fabric designs are intentionally omitted from this public preview.
4. **VLM Token Proxies**: The `Screen DOM` token-reduction figures are Public Billing Formula Proxies for fixed-resolution 1080p streams, not paid API billing logs. Edge-CPU figures are microbenchmarks from representative hosts; desktop numbers were taken under foreground use without clearing background workloads.

---

## 中文简介

**`Khasis`（卡西斯）** 是一个面向 `Batch=1` 稀疏事件流、超低功耗常驻与端侧 AI Agent 的**标准数字 CMOS 近存/存算融合（PNM / Digital CIM）硬件架构**（全程兼容 `iverilog`/`yosys`/Vivado/Quartus，避开模拟存算工艺与噪声瓶颈）。

本次 **`v0.3-preview`（2027-01-03）** 同步刷新了以下已核验实测资产：
1. **`Khasis-Vision` 33/33 层整网 0-LSB 签核**：243,883 元素端到端乒乓串联 0 误差，去填充零跳过率 `60.92%`；
2. **商业 EDA（Quartus 25.1 Lite · Cyclone V SoC）Stage 5 r2 签核**：最小可上板顶层 `khasis_mini_top` 仅占 `2,632 ALMs (6%)`，Slow `65.39 MHz` / Fast `132.89 MHz` 双角 0 违例，320 路操作数隔离后拟合全存活，并附完整四场景 `quartus_pow` 功耗拆解与静态底噪诚实声明；
3. **RTX 5060 Ti 8GB（`0.0073%` 利用率 / `11.488 W`）& i5-13600KF 同模型对照组**：明确区分板级/封装级/片上核心功耗边界；
4. **`Khasis-Vision-Edge`（Tier 2 · `2.96M` 参数）纯 CPU `ORT 1.32.0` 实测**：笔记本本机 CPU 静态 QDQ INT8（4T）单帧端到端（Det + 4×OCR）`4.91 ms`，1080p 60 帧 Dirty-Rect 有效均值 `5.83 ms`（跳过 `90%`，较 FP32 提速 `2.48×`）；台式机 i5-13600KF 前台有后台负载下端到端 `13.29 ms`、Dirty-Rect 有效均值 `7.08 ms`（提速 `1.64×`）；明确禁用动态量化（`quantize_dynamic` 在轻量深度可分离卷积上反慢 `10×–14×`）；
5. **`Screen DOM` v0.5 纯文本 MCP 规范与 Token 缩减代理摘要**：60s 1 FPS 流仅 `2,885 B` / `737` 文本 Token，对比 OpenAI / Google Gemini / Anthropic Claude 视觉计费公式代理缩减 `98.89% / 99.21% / 99.33%`（代理值，非实付 API 实测）；
6. **`WindowsLiveScreenBackend` 安全边界与即插即用接入规范**：纯 CPU ONNX 零 `torch` 依赖、默认 `--dry-run`、显式 `--live` 才启用纯 `ctypes` Win32 `SendInput`，内置全局熔断、`safe_rect` 坐标护栏、`50 ms` 节流与高危热键硬锁。

核心路由 RTL 源码与后续多芯粒（Chiplet）扩展细节暂留私有，将于技术报告 / v1.0 阶段陆续公开。

---

## License

Specifications, documentation, schemas, and benchmark summaries in this preview repository are licensed under **CC BY-NC 4.0** (Attribution-NonCommercial 4.0 International, see [`LICENSE`](LICENSE)). **Commercial use is strictly prohibited without prior written permission.**

本仓库内容采用 **CC BY-NC 4.0（署名-非商业性使用 4.0 国际许可协议）**，仅限个人学习、学术研究与非商业交流；**未经作者书面许可，严禁用于任何商业目的。** 如需商业授权或产学研合作，请通过 GitHub Issue 联系。
