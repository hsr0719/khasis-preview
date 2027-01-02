# Khasis Hardware Microarchitecture & Commercial EDA Sign-Off Summary

> **Updated**: 2027-01-02  
> **Toolchains**:  
> - **L0 Open-Source EDA**: `iverilog -g2001 -Wall` + `yosys synth_xilinx -family xc7` (Zynq-7010 `xc7z010clg400-1`, 100 MHz reference)  
> - **Commercial EDA Pre-Board Sign-Off**: Intel Quartus Prime Lite `25.1std.0 Build 1129` on **Cyclone V SoC `5CSEBA6U23I7`** (41,910 ALMs, 112 DSPs, 553 M10K; 50 MHz SDC constraint, `VIRTUAL_PIN` mode)

---

## 1. Commercial EDA Sign-Off: Stage 5 r2 Minimal Bring-Up Top (`khasis_mini_top`)

`khasis_mini_top` integrates the `8×8` PoT MAC tile (with 320-bit physical operand isolation), an X-Y Credit NoC router (2×2 Mesh regression verified), and the `0xAA55` v0.1 frame bridge hardened with a 2-stage async reset synchronizer, registered `rx` input slice, automatic router `ce` gating, and a `TX_TIMEOUT_CYC` watchdog.

### 1.1 Post-Fit Resource Utilization & Regression Status (`5CSEBA6U23I7`, 50 MHz)

| Instance / Metric | ALMs Needed | Dedicated Registers | DSP Blocks | M10K | Verification Status |
| :--- | ---: | ---: | ---: | ---: | :--- |
| `u_tile` (`mac8x8_tile`) | 1,877.4 | 1,559 | 64 | 0 | 320/320 operand-isolation LUTs physically survived post-fit |
| `u_bridge` (`v01_frame_bridge`) | 635.4 | 1,531 | 0 | 0 | CRC16 error recovery (`0xE1`), resync, TX watchdog PASS |
| `u_router` (`xy_credit_router`) | 87.6 | 201 | 0 | 0 | 2×2 Mesh 64 pkts / 129 hops / 104 stalls: **0 drops, 0 deadlocks** |
| Top-level glue | 31.2 | 38 | 0 | 0 | 2-stage reset sync + `rx` slice; 25 virtual pins |
| **Total (`khasis_mini_top`)** | **2,632 / 41,910 (6%)** | **3,329** | **64 / 112 (57%)** | **0** | 0 errors; RTL sim 5/5 top + 4/4 router PASS (0 warnings) |

### 1.2 Dual-Corner Static Timing Analysis (`quartus_sta`, 50 MHz / 20.000 ns SDC)

| Timing Corner | Setup WNS | Hold WNS | Restricted Fmax | Setup / Hold Violations | Worst Setup Path |
| :--- | ---: | ---: | ---: | :---: | :--- |
| **Slow 1100 mV 85°C** | **`+4.707 ns`** | **`+0.272 ns`** | **`65.39 MHz`** | **0 / 0** | Tile output stage (`pot_shift_s1 → out_flat[2]`, 11 logic levels) |
| **Fast 1100 mV 0°C** | **`+12.475 ns`** | **`+0.122 ns`** | **`132.89 MHz`** | **0 / 0** | Internal reg to virtual pin (`tile_ce → led_active`, 1 logic level) |

* `check_timing`: `no_clock=0`, `loops=0`, `latches=0`, `no_output_delay=0`, `multiple_clock=0`.
* **Operand Isolation Audit**: Post-fit netlist preserves all **64** `act_iso[*]|combout` and **256** `wgt_iso[*]|combout` cells (320/320), with timing paths from `tile_ce` to `prod_q` verified at `+9.202 ns` to `+10.160 ns` slack.

### 1.3 Full-Top Real-VCD `quartus_pow` Analysis (50 MHz, 4 Scenarios)

Driven by 50 MHz `Icarus Verilog` VCD waveforms (`60.16–62.32 µs` steady windows, post-reset) mapped per instance onto the post-fit netlist (`11,116 / 11,116 = 100%` explicit SAF entries; **High** Power Estimation Confidence; `4,611 / 11,116 = 41.5%` directly VCD-mapped, remaining `6,505` nodes retained at Quartus vectorless baseline rather than zeroed).

| Scenario | `tile_ce` / `rtr_ce` Duty | Core Dynamic (mW) | Core Static (mW) | I/O Thermal (mW) | Total Thermal (mW) | Avg Toggle (MT/s) | Confidence |
| :--- | :---: | ---: | ---: | ---: | ---: | ---: | :---: |
| `idle_sleep` | `0.00%` / `0.00%` | **28.44** | 412.42 | 8.00 | 448.86 | 4.341 | High |
| `active_dense` | `21.17%` / `3.18%` | **30.22** | 412.44 | 8.00 | 450.66 | 4.591 | High |
| `active_sparse` (50% zero act) | `21.17%` / `3.18%` | **30.28** | 412.44 | 8.00 | 450.72 | 4.607 | High |
| `bridge_loopback` (32× NoC) | `20.54%` / `7.19%` | **30.17** | 412.44 | 8.00 | 450.61 | 4.583 | High |

**Honest Findings & Power Boundaries**:
1. **CE Sleep Gating Delta**: `idle_sleep` lowers Core Dynamic by **`-1.78 mW` (`-5.89%`)** vs. `active_dense` (`-1.82 mW` under default-fill sensitivity check — cross-scenario delta is stable within `0.04 mW`, while absolute dynamic carries ~`6.6 mW` sensitivity to the unmapped baseline).
2. **FPGA Static Leakage Floor**: Cyclone V device Core Static sits at **`412.42–412.44 mW` (`91.5%–91.9%` of total thermal)** and is unaffected by register-level `CE` gating. Clock-enable routing accounts for a constant `13.02 mW` across all four scenarios.
3. **Zero-Skip vs. Accumulator Switching**: At 50% activation sparsity, `active_sparse` lowered DSP block power (`0.61 → 0.60 mW`) and halved `act_iso` toggling, but increased accumulator carry toggling (`reg cell` `4.77 → 4.85 mW`), yielding a net `+0.06 mW` (`+0.20%`) full-top dynamic change. Converting zero-skip into net dynamic savings requires gating the accumulator enable directly with nonzero detection.
4. **Router Overhead**: Local X-Y Credit routing loopback added only **`+0.01 mW`** at the `u_router` hierarchy (`0.27 → 0.28 mW`).
5. **Pre-Board Scope**: Measurements are RTL-VCD + `VIRTUAL_PIN` pre-board sign-off (no physical pin parasitics or board-level voltage/current measurement yet).

---

## 2. L0 Gate-Level IP Resource & Cycle Summary (`Yosys xc7`)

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

## 3. End-to-End Same-Workload Comparisons (L0)

| Workload | Baseline | Coprocessor Result | Gain / Accuracy |
| :--- | :--- | :--- | :--- |
| **64×64 Fast-Weight Recall (incl. MMIO)** | Host Python (`378.86 μs`) / 1-Lane (`55.68 μs`) | 4-Lane burst (`14.35 μs`) | **`26.4×`** vs. Python, **`3.88×`** vs. 1-Lane |
| **64×64 Atomic `AUTO_LEARN`** | Host Python (`1946.94 μs`) | 4-Lane on-chip (`27.10 μs`) | **`71.8×`** vs. Python, **`100.0%`** overwrite (`cos=0.9999`) |
| **512-dim MLA Latent `QKᵀ`** | Q4.12 raw DMA (`2048 B`) | PoT INT8 DMA (`1024 B`) + 4-MAC (`1.28 μs`) | **`2.0×`** bandwidth reduction, KV SQNR **`46.05 dB`**, rel. err **`0.0301%`** |
| **8-Way Softmax Approx.** | FP `exp` + divider | CSD shift + 2-seg PWL + 64-entry LUT (`0.18 μs`) | **0 dividers**, sum error **`0.067%`** |
| **Outlier Rotation (FWHT)** | Direct PoT INT8 (`31.17 dB`) | 16-pt zero-DSP FWHT (`0.02 μs`) | SQNR **`36.27 dB`** (**`+5.1 dB`** gain) |
