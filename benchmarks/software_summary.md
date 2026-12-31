# Host Runtime Software Benchmark Summary

> **Environment**: Windows 11 (AMD64) / Python 3.12 (CPU-only, zero VRAM, isolated temporary SQLite)

| Subsystem | Load | Measured Result |
| :--- | :--- | :--- |
| **LIF Brainstem & Zero-LLM Reflex** | `1,000` ticks + `4,000` events | LIF P50 **`5.1 μs`**; Reflex P50 **`1.3 μs`** (`2,000` risky inputs blocked) |
| **Hysteresis Routing Gate Ablation** | `1,000` noisy routing steps | Switches reduced `458` → **`10`** (**`-97.82%`** jitter) |
| **SQLite FTS5 + RRF Retrieval** | `1,000` turns + `100` queries | P50 **`4.66 ms`** (P95 `7.94 ms`), bad-sample leak **`0`** |
| **8 KB Q2.14 Delta-Rule Fast-Weight (Surprise Gate)** | `40` overwrites + `20` repeats | Overwrite **`100.0%`**; repeat-write skip **`100.0%`** |
| **ActionBus Schema Guard + Rate Limiter** | `2,000` mixed requests | **`76,666 ops/s`** (`1,000` allowed / `1,000` blocked) |
| **Streaming Think/Code Filter** | `2,000` streams (`414 KB`) | **`12.83 MB/s`**, leaked tags **`0`** |
| **P0 Barge-In Queue Clear** | `500` queued interrupts | P50 **`0.9 μs`** (P95 `1.3 μs`) |
