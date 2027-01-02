# Cross-Platform `Batch=1` Counter-Baseline: RTX 5060 Ti 8GB & i5-13600KF

> **Updated**: 2027-01-02  
> **Locked Workload**: Real `KhasisL1Net` (`(1, 3, 72, 128)`, 38,611 params, 2.08M MACs) + `KhasisL2Net` (`(1, 1, 24, 128)`, 94,346 params, 7.77M MACs) = **`132,957` parameters / `9,858,944` MACs (`19.718 MFLOPs/frame`)**.

> [!IMPORTANT]
> **Strict Power-Scope Isolation (No Apples-to-Oranges Mixing)**:
> 1. **GPU (`NVML`)**: `P_total` is **whole-board power** (GPU die + GDDR7 + VRM + PCIe + desktop display output idle floor). It must **not** be directly equated with FPGA/ASIC on-chip core dynamic power.
> 2. **CPU (`Intel RAPL` via `HWiNFO64`)**: `CPU Package Power` covers IA cores + Uncore/ring, **excluding DDR4 DRAM and motherboard VRM**. Under a live Windows desktop, background wakeups violated the strict `|post_idle - pre_idle| < 0.2 W` drift gate across all 4 automated sandwich runs (`valid=False`), so CPU `ΔP` deltas are **not** claimed as exact isolated compute watts.
> 3. **FPGA (`quartus_pow`)**: Pre-board post-fit `VIRTUAL_PIN` core power (see [`hardware_summary.md`](hardware_summary.md)) is dominated by ~412 mW device static leakage and excludes external DDR3/board rails.

---

## 1. Testbed & Reproducibility Metadata

| Component | Configuration |
| :--- | :--- |
| **CPU / Memory** | `Intel Core i5-13600KF` (6P+8E, hardware `AVX-VNNI` `VPDPBUSD`) + `DDR4-3200 CL18` |
| **GPU** | `NVIDIA GeForce RTX 5060 Ti 8GB` (Blackwell `sm_120`, 36 SMs, Driver `621.01`, **Factory OC card at stock BIOS clocks**, manual OC disabled; `max SM 3090 MHz`, `max MEM 14001 MHz`) |
| **OS & Runtime** | Windows 11 desktop steady state (display attached); Python `3.14.0`, `PyTorch 2.14.1+cu132`, `CUDA 13.2`, `cuDNN 92400`, `onnxruntime 1.32.0` (CPU provider), `nvidia-ml-py` |
| **Precision Policy** | GPU: TF32 disabled for true IEEE `FP32`; native `FP16`/`BF16`; no fake-quant `INT4` (no native consumer `W4A8 PoT` kernel). CPU: ONNX `FP32` and `ort.quantize_dynamic(QInt8)` (`ConvInteger`/`MatMulInteger`). |
| **E2E Transfer** | Pinned CPU → GPU async H2D (`FP32`: `122,880 B`; `FP16/BF16`: `61,440 B`), assuming preprocessing is complete. |

---

## 2. RTX 5060 Ti 8GB: FPS Linearity & Multi-Stream Utilization (`FP32` CUDA Graph E2E)

### 2.1 Continuous Quiet-Window Linearity Check (100% Locked in `P3`, 236/236 samples per stage)

| Stage | Measured FPS | Drops | `P_total` (W) | `ΔP` vs. Idle Avg (W) | `E_delta` (mJ/f) | P-State |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Pre-idle (`15 s`) | — | — | `10.350` (`std 0.770`) | — | — | `P3: 236` |
| `30 FPS` | `30.0` | `0` | `10.848` | `+0.486` | `16.20` | `P3: 236` |
| `60 FPS` | `60.0` | `0` | `11.379` | `+1.017` | `16.95` | `P3: 236` |
| `120 FPS` | `120.0` | `0` | `12.536` | `+2.174` | `18.12` | `P3: 236` |
| Post-idle (`15 s`) | — | — | `10.374` (`std 0.413`) | — | — | `P3: 236` |

* **Idle Baseline**: `P_idle_avg = 10.362 W`, pre/post drift = **`0.024 W`** (`< 0.3 W`).
* **Linear Fit**: **`R² = 0.9996`**, slope = **`18.831 mJ/frame`**.

### 2.2 Multi-Stream Concurrency Scaling (60 FPS CUDA Graph E2E, Shared Weights)

| Streams | Aggregate FPS | Drops | Mean Tick (ms) | `P_total` (W) | `ΔP` (W) | `E_total` (mJ/f) | Effective Compute | Share of Measured `16.1 TFLOPS` FP32 Peak | P-State |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | `60.0` | `0` | `0.271` | `11.360` | `+0.998` | `189.34` | `1.183 GFLOPs/s` | **`0.0073%`** | `P3: 189` |
| **4** | `240.0` | `0` | `0.915` | `12.181` | `+1.819` | `50.76` | `4.732 GFLOPs/s` | **`0.0294%`** | `P3: 189` |
| **16** | `960.0` | `0` | `3.565` | `16.209` | `+5.847` | `16.89` | `18.929 GFLOPs/s` | **`0.1176%`** | `P3: 163, P0: 27` |

### 2.3 Peak `Batch=1` Latency & 60 FPS Steady-State Highlights (200 Warmup + 2,000 Events)

| Mode | Precision | Mean (ms) | P99 (ms) | Wall FPS | 60 FPS Steady `P_total` (W) | 60 FPS `E_total` (mJ/f) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| Eager / L1+L2 Device-Only | `FP32` | `3.5825` | `4.1662` | `277.5` | `13.917` (E2E) | `231.96` |
| **CUDA Graph / L1+L2 Device-Only** | `FP32` | **`0.1487`** | `0.1494` | **`6,695.3`** | — | — |
| **CUDA Graph / L1+L2 End-to-End** | `FP32` | **`0.2274`** | `0.2421` | **`4,384.5`** | **`11.488`** | **`191.47`** |
| CUDA Graph / L1+L2 End-to-End | `FP16` | `0.2198` | `0.2202` | `4,521.9` | `11.377` | `189.63` |
| CUDA Graph / L1+L2 End-to-End | `BF16` | `0.2283` | `0.2301` | `4,356.1` | `11.444` | `190.74` |

* **Launch Overhead**: `FP32` CUDA Graph beats Eager by **`24.1×`** (`0.1487 ms` vs. `3.5825 ms`).
* **H2D Tax**: Transferring `120 KB` raises `FP32` CUDA Graph latency by **`+52.9%`** (`0.1487 → 0.2274 ms`).
* **Tensor Core Under-Utilization**: On tiny `Batch=1` depthwise-separable layers, `FP16` / `BF16` Device-Only (`0.2102` / `0.2186 ms`) are **`1.41×` / `1.47×` slower** than `FP32`.

---

## 3. Intel Core i5-13600KF: Single-Core `ORT 1.32.0` & OS Tail-Latency Control

Pinned strictly via Win32 thread affinity (`intra_op=1, inter_op=1, ORT_SEQUENTIAL, ORT_ENABLE_ALL`) to a single P-Core (`CPU 0`) or E-Core (`CPU 12`).

### 3.1 Burst `Batch=1` Throughput (200 Warmup + 2,000 Iterations)

| Core | Precision / Backend | Mean (ms) | P50 (ms) | P99 (ms) | Max (ms) | Wall FPS |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **P-Core (`CPU 0`)** | **`FP32` (`ORT 1.32.0`)** | **`0.2751`** | `0.2677` | `0.3463` | `3.1418` | **`3,632.5`** |
| **P-Core (`CPU 0`)** | `INT8` (Dynamic `ConvInteger`) | `3.8854` | `3.8096` | `5.1619` | `8.6930` | `257.3` |
| **E-Core (`CPU 12`)** | **`FP32` (`ORT 1.32.0`)** | **`0.5021`** | `0.4917` | `0.6719` | `2.0611` | **`1,990.3`** |
| **E-Core (`CPU 12`)** | `INT8` (Dynamic `ConvInteger`) | `5.0315` | `5.0275` | `5.4945` | `12.0350` | `198.7` |

### 3.2 60 FPS Steady-State Tail Latency (30 s Windows) & RAPL Noise Boundary

| Core | Precision | Measured FPS | Drops | P50 (ms) | P99 (ms) | Max Tail (ms) | RAPL Package Power (`30s-30s-30s` Sandwich) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| **P-Core (`CPU 0`)** | `FP32` | `60.0` | `0` | `0.4231` | `0.5594` | `0.7120` | `3.764 W` load vs. `3.361 W` quiet post-idle (`valid=False`, pre-idle `8.399 W`) |
| **P-Core (`CPU 0`)** | `INT8` (dyn.) | `60.0` | `0` | `3.9772` | `5.8150` | **`18.1458`** | `8.088 W` (Windows background drift, `valid=False`) |
| **E-Core (`CPU 12`)** | `FP32` | `60.0` | `0` | `0.6426` | `0.7459` | **`14.2328`** | `8.369 W` (Windows background drift, `valid=False`) |
| **E-Core (`CPU 12`)** | `INT8` (dyn.) | `60.0` | `0` | `5.0934` | `5.5749` | `5.9075` | `6.427 W` (drift `0.630 W`, `valid=False`) |

**Key Takeaways**:
1. Single-core `ORT FP32` (`0.275 ms`) is **7.3× faster** than PyTorch CPU (`2.005 ms`) and nearly matches RTX 5060 Ti CUDA Graph E2E (`0.227 ms`) at ~3× lower quiet-window package power (`~3.76 W` vs. `11.49 W` GPU board).
2. Dynamic `INT8` (`31× DynamicQuantizeLinear`) is **10×–14× slower** than `FP32` on tiny depthwise-separable layers due to runtime quant/dequant overhead.
3. Even with `< 0.65 ms` median latency, general-purpose desktop OS scheduling introduces **`14.23 ms`** (E-Core `FP32`) and **`18.15 ms`** (P-Core dynamic `INT8`, exceeding the `16.67 ms` 60 FPS frame budget) tail-latency spikes—reinforcing the case for dedicated deterministic hardware pipelines with physical HDMI/HID visibility.
