# Khasis Cross-Region Routing Trace Schema (`JSONL`)

This schema defines the standard event-trace format exchanged between software-level heterogeneous MoE / multi-brain routers and the `Khasis` macro architecture simulator / FPGA replay harness.

## 1. Per-Line JSON Object Fields

| Field | Type | Description |
| :--- | :--- | :--- |
| `step_id` | `int` | Monotonic event / step index |
| `ts_ms` | `float` | Logical timestamp in milliseconds |
| `src_region` | `string` | Source brain region ID (e.g., `brainstem`, `thalamus`, `vision`, `action`) |
| `dst_region` | `string` | Target brain region ID |
| `active_tile_mask` | `string` | Binary bitmask of activated tiles in the target cluster (e.g., `0b001111`) |
| `payload_bytes` | `int` | Bytes moved across the inter-region link for this event |
| `latency_budget_ms` | `float` | Target deadline for completing this routed event |

## 2. Primary Summary Metrics

- **Active Sparsity (%)**: Average fraction of tiles active per step.
- **Hotspot Ratio (Load Skew)**: Peak region traffic divided by mean region traffic.
- **Burst Peak Concurrency**: Maximum number of simultaneous events within a sliding window.
- **Total Inter-Region Bytes**: Cumulative data movement proxy for energy modeling.

## 3. Sample

See [`../examples/routing_trace_sample.jsonl`](../examples/routing_trace_sample.jsonl).
