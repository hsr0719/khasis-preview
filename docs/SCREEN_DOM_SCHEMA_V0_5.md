# Khasis `Screen DOM` v0.5 Pure-Text Protocol & MCP Tool Contract (Preview)

> **Status**: `v0.5-preview` (2027-01-03 · Public Schema & Interface Specification)  
> **Goal**: Replace continuous screenshot uploads (`1–2 FPS` cloud VLM loops) with a deterministic, zero-visual-token pure-text UI skeleton + incremental diff protocol usable by any text-only AI Agent over MCP stdio or CLI.

---

## 1. Three-Layer Zero-Visual-Token Funnel

1. **L0 Dirty-Rect Gate (Hardware / Edge)**: Compute frame deltas and restrict downstream work strictly to changed regions (`dirty_rects`); static regions consume zero inference budget.
2. **L1 Local UI Skeleton Translator**: Extract semantic UI nodes (`btn`, `inp`, `txt`, `sel`, `dlg`, `err`) with bounding boxes, values, states, and confidence scores into a compact pure-text `Screen DOM`.
3. **L2 Unified MCP / CLI Agent Interface**: Expose 4 deterministic tools over JSON-RPC 2.0 MCP stdio (supporting both newline-delimited JSON and `Content-Length` framing, locked per connection) with strict **Fail-Closed** hardware safety guardrails.

---

## 2. Minimal `Screen DOM` Schema

### 2.1 Node Object (`DomNode`)
```json
{
  "id": "dram_vdd",
  "t": "inp",
  "lbl": "DRAM VDD",
  "box": [120, 160, 420, 34],
  "val": "1.10V",
  "st": ["focus", "risk"],
  "conf": 0.99
}
```
* `t`: `"btn" | "inp" | "txt" | "sel" | "dlg" | "err"`
* `box`: `[x, y, w, h]` integer pixel coordinates (top-left origin)
* `val`: omitted when `null`; `st`: omitted when empty (`"focus" | "disabled" | "checked" | "risk"`)
* `rev`: strictly monotonic integer frame revision (never wall-clock timestamp)

### 2.2 Compact Pure-Text Diff Wire Format (Default)
* Unchanged heartbeat (`23 B`):
```text
@rev=2 base=2 unchanged
```
* Incremental update (`+` added, `~` updated, `-` removed, `!` fail-closed safety alert):
```text
@rev=2 base=1 mode=bios res=1280x800 +0 ~2 -0
~ inp#tcl "tCL" [120,260,200,34] val="36" st=focus
~ sel#mem_freq "DRAM Frequency" [120,110,420,34] val="DDR5-4800"
```

---

## 3. Core MCP Tool Contract (4 Tools)

| Tool | Parameters | Behavior & Deterministic Fail-Closed Guardrails |
| :--- | :--- | :--- |
| **`screen_dom_diff`** | `since_rev?: int (0)`<br>`format?: "compact" \| "json"`<br>`include_full?: bool` | Returns incremental node diff since `since_rev` (`0` = full snapshot), UTF-8 `byte_len`, `est_tokens`, `dirty_rects`, and `safety_alert`. |
| **`hid_click`** | `target_id?: str` or `x, y: number`<br>`button?: "left" \| "right" \| "middle"`<br>`confirm_risk?: bool (false)`<br>`expected_rev?: int` | Rejects mismatched `expected_rev` (`STALE_REV`), out-of-bounds/non-finite coords (`OUT_OF_BOUNDS`), and risky/low-confidence (`conf < 0.98`) nodes without `confirm_risk=true` (`NEED_CONFIRM`). |
| **`hid_type`** | `text?: str`, `keys?: str \| str[]`<br>`target_id?: str`, `clear_first?: bool`, `enter?: bool`<br>`confirm_risk?: bool (false)`<br>`expected_rev?: int` | Enforces `STALE_REV`, `TEXT_TOO_LONG`, risky target guard, and high-risk key blocking (`F10`, `DEL`, `CTRL+ALT+DEL`) unless `confirm_risk=true`. |
| **`watch_event`** | `rule: {type: "text_appear" \| "text_change" \| "node_gone" \| "mode_change" \| "dirty_rect", ...}`<br>`timeout_ms?: int (5000)`, `poll_ms?: int (20)` | Server-side event wait eliminating client-side polling token waste; returns `{matched, timeout, rev, elapsed_ms, node}`. |

* **Protocol Fail-Closed**: Unknown methods return JSON-RPC `-32601`; unknown tools or unexpected arguments return `-32602`; frames exceeding `1 MiB` are rejected with `-32600`.

---

## 4. Reference Mock Benchmark (1080p PNG vs. `Screen DOM`)

Measured with a pure-standard-library valid `1920×1080` 8-bit RGB UI-style PNG (verified signature, IHDR, per-chunk CRC32, IEND) against a 13-node BIOS tuning `Screen DOM` session (`bios_oc`):

| Payload | Size (Bytes) | Estimated Text Tokens | Byte Reduction vs. 1080p PNG |
| :--- | ---: | ---: | ---: |
| 1080p Mock UI PNG (1 frame) | `113,302 B` | — | baseline |
| `Screen DOM` Full JSON | `1,676 B` | `419` | `98.52%` |
| `Screen DOM` Full Compact | `880 B` | `220` | `99.22%` |
| `Screen DOM` Single-Edit Incremental | `161 B` | `41` | `99.86%` |
| `Screen DOM` Unchanged Heartbeat | `23 B` | `6` | `99.98%` |

### 60-Second 1 FPS Continuous Stream (1 Full + 5 Incremental Edits + 54 Heartbeats = `2,885 B` / `737` Text Tokens)

| Visual Token Proxy (**Public Billing Formulas, Not Live API**) | Tokens / Frame | 60s Stream Tokens | Screen DOM Share | Token Reduction |
| :--- | ---: | ---: | ---: | ---: |
| OpenAI `high` detail (`1920×1080`) | `1,105` | `66,300` | `1.11%` | **`98.89%`** |
| Anthropic Claude (scaled ≤1568 px; raw `2,765`) | `1,843` (`2,765`) | `110,580` (`165,900`) | `0.67%` | **`99.33%`** |
| Google Gemini (`768×768` tiling) | `1,548` | `92,880` | `0.79%` | **`99.21%`** |

> **Disclaimer**: Visual token counts are **Public Billing Formula Proxies** calculated from published provider pricing/tiling formulas for fixed-resolution 1080p streams, **not live paid API billing measurements**.

---

## 5. `WindowsLiveScreenBackend` Safety Boundary & Plug-and-Play Integration

### 5.1 Runtime & Dependency Boundary
* **Pure-CPU ONNX Runtime, Zero `torch`**: The live backend depends only on `onnxruntime` + `numpy` for inference and optional `mss` for screen capture. PyTorch is neither required nor imported at runtime.
* **Hardware-Aligned Model Genes**: Uses the Tier-2 `Khasis-Vision-Edge` stack (8-channel alignment, DSConv/ReLU6, PoT W4A8) served through static QDQ INT8 ONNX models.

### 5.2 Safe-by-Default Execution (`--dry-run` vs. `--live`)
* **Default `--dry-run`**: Launches in a non-actuating safety mode. All tool calls, coordinate checks, and planned HID actions are evaluated and returned, but no OS input is injected.
* **Explicit `--live`**: Only when the operator explicitly passes `--live` does the backend enable real input injection using pure `ctypes` Win32 `SendInput` (no additional driver dependency).

### 5.3 Global Kill-Switch & Guardrails
* **Global Kill-Switch**:
  * Key chord: `Ctrl+Shift+Esc` or the `Pause` key immediately disarms the backend.
  * Mouse-corner circuit breaker: moving the pointer into the top-left `(0..4, 0..4)` pixel corner immediately trips the kill-switch.
* **Coordinate Fence (`safe_rect`)**: Every click/type coordinate must fall within the configured `safe_rect`; out-of-bounds, non-finite, or unparsed coordinates are rejected (`OUT_OF_BOUNDS`).
* **Throttle**: HID actions are rate-limited to a minimum `50 ms` interval between injected events.
* **OS High-Risk Hotkey Hard Lock**: `CTRL+ALT+DEL`, `ALT+F4`, and `WIN+L` are blocked by default (`OS_HOTKEY_BLOCKED`) even when `confirm_risk=true` is supplied, unless explicitly unlocked with `--allow-os-hotkeys`.
* **Fail-Closed Inheritance**: All schema-level Fail-Closed protections (confidence `< 0.98`, high-risk voltage/BIOS nodes, `STALE_REV`, `NEED_CONFIRM`, `TEXT_TOO_LONG`) remain enforced end-to-end in the live backend.

### 5.4 Generic MCP Configuration (Antigravity / WorkBuddy)
Use **relative paths only**; never embed machine-specific absolute paths in shared configs:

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

To actuate input, explicitly switch `--dry-run` to `--live` and add `["--safe-rect", "0,0,1920,1080"]`.

### 5.5 CLI Integration Examples

```bash
# Inspect available commands and safety options (no input injected)
python ./win_live_backend.py --help

# Safe dry-run smoke & one-shot diff (default)
python ./win_live_backend.py --dry-run smoke
python ./win_live_backend.py --dry-run diff --since-rev 0 --fmt compact

# Explicit live MCP session with coordinate fencing
python ./win_live_backend.py --live --safe-rect 0,0,1920,1080 serve
```

* Relative script paths are shown for portability; resolve them from the repository root of your local checkout.
* Keep `--dry-run` for development, CI, and schema tests. Use `--live` only on an interactive desktop you control, and verify the global kill-switch before automation starts.
