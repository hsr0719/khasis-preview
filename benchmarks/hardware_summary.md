# Khasis Hardware Microarchitecture Synthesis Summary (L0 Verification)

> **Target Devices**: Xilinx Zynq-7010 (`xc7z010clg400-1`, 100 MHz constraint) & Tiny Tapeout SKY130 130nm (`1×1 tile`)  
> **Verification Toolchain**: `iverilog -g2001 -Wall` (31/31 testbenches 0-LSB pass) + `yosys synth_xilinx -family xc7`

## 1. Selected IP Gate-Level Resource & Cycle Measurements (`Yosys xc7`)

| Module | LUT | FF | DSP48E1 | BRAM36 Eq. | Cycles | Latency @ 100 MHz | % Zynq-7010 LUT |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `lif_brainstem_core` | `201` | `142` | `1` | `0.0` | `1` | `0.01 μs` | **`1.14%`** |
| `delta_mac_unit (1-lane)` | `293` | `170` | `5` | `0.0` | `67` | `0.67 μs` | **`1.66%`** |
| `delta_mac_4lane (64x64)` | `3269` | `2789` | `20` | `2.0` | `1105` | `11.05 μs` | **`18.57%`** |
| `aer_thalamus_router (v3 4-stage)` | `1448` | `616` | `4` | `0.0` | `4` | `0.04 μs` | **`8.23%`** |
| `aer_noc_router (4x4 P0 NoC)` | `320` | `304` | `0` | `0.0` | `1` | `0.01 μs` | **`1.82%`** |
| `async_aer_cdc_fifo (GALS CDC)` | `20` | `40` | `0` | `0.0` | `2` | `0.02 μs` | **`0.11%`** |
| `bitnet_ternary_gemv (16-way)` | `395` | `96` | `0` | `0.0` | `1` | `0.01 μs` | **`2.24%`** |
| `bitnet_layer_engine (64x64 BRAM)` | `1140` | `2307` | `0` | `0.5` | `261` | `2.61 μs` | **`6.48%`** |
| `shift_rmsnorm_core (Zero-DSP Norm)` | `249` | `89` | `0` | `0.0` | `130` | `1.3 μs` | **`1.41%`** |
| `ssm_selective_scan_core (v2 3-stage)` | `434` | `414` | `2` | `0.0` | `18` | `0.18 μs` | **`2.47%`** |
| `fwht_hadamard_rot_core (16-pt)` | `1536` | `546` | `0` | `0.0` | `2` | `0.02 μs` | **`8.73%`** |
| `kv_block_quant_axis (v2 2-stage)` | `390` | `215` | `0` | `0.0` | `130` | `1.3 μs` | **`2.22%`** |
| `pot_qk_dot_core (v3 4-stage)` | `500` | `191` | `4` | `0.0` | `130` | `1.3 μs` | **`2.84%`** |
| `fixed_softmax_approx (v3 22-cyc)` | `841` | `507` | `1` | `0.0` | `22` | `0.22 μs` | **`4.78%`** |
| `coprocessor_axil (USE_4LANE=0)` | `3056` | `1518` | `10` | `2.0` | `4288` | `42.88 μs` | **`17.36%`** |
| `coprocessor_axil (USE_4LANE=1)` | `6444` | `4180` | `25` | `2.0` | `1105` | `11.05 μs` | **`36.61%`** |

## 2. End-to-End Same-Workload Comparisons

| Workload | Baseline | Coprocessor Result | Gain / Accuracy |
| :--- | :--- | :--- | :--- |
| **64×64 Fast-Weight Recall (incl. MMIO)** | Host Python (`378.86 μs`) / 1-Lane (`55.68 μs`) | 4-Lane burst (`14.35 μs`) | **`26.4×`** vs. Python, **`3.88×`** vs. 1-Lane |
| **64×64 Atomic `AUTO_LEARN`** | Host Python (`1946.94 μs`) | 4-Lane on-chip (`27.10 μs`) | **`71.8×`** vs. Python, **`100.0%`** overwrite (`cos=0.9999`) |
| **512-dim MLA Latent `QKᵀ`** | Q4.12 raw DMA (`2048 B`) | PoT INT8 DMA (`1024 B`) + 4-MAC (`1.28 μs`) | **`2.0×`** bandwidth reduction, KV SQNR **`46.05 dB`**, rel. err **`0.0301%`** |
| **8-Way Softmax Approx.** | FP `exp` + divider | CSD shift + 2-seg PWL + 64-entry LUT (`0.18 μs`) | **0 dividers**, sum error **`0.067%`** |
| **Outlier Rotation (FWHT)** | Direct PoT INT8 (`31.17 dB`) | 16-pt zero-DSP FWHT (`0.02 μs`) | SQNR **`36.27 dB`** (**`+5.1 dB`** gain) |

## 3. Honest Measurement Boundaries
1. This stage is **L0 zero-cost open-source EDA verification**; it intentionally excludes unmeasured physical board Watts (W) or post-P&R Vivado `Fmax`.
2. Reported latencies and accuracies apply strictly to the listed block sizes (`d=64`, `1×128 / 512-dim` PoT MLA, 8-way Softmax, 100 MHz clock) and are not extrapolated blindly to billion-parameter dense models.
