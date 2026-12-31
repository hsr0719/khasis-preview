# Khasis v0.1 Transport-Agnostic Binary Bridge Protocol

This specification defines the minimal `v0.1` binary framing protocol between a **host / ARM bridge layer** and the **`Khasis` FPGA accelerator / peripheral**. It is strictly transport-agnostic so the exact same codec runs over AXI/HPS bridges (SoC FPGA), UART, or TCP sockets without modifying upper-layer logic.

## 1. Frame Layout

```text
+----------+---------+---------+----------+--------------+----------+
| Sync     | Type    | Seq     | Len      | Payload      | CRC16    |
| 2 Bytes  | 1 Byte  | 1 Byte  | 2 Bytes  | N Bytes      | 2 Bytes  |
| 0xAA 0x55| uint8   | uint8   | uint16LE | binary/JSON  | uint16LE |
+----------+---------+---------+----------+--------------+----------+
```

- **Sync**: Fixed magic bytes `0xAA 0x55` for stream resynchronization.
- **Type**: Message opcode (downlink commands vs. uplink responses/IRQs).
- **Seq**: Rolling sequence number (`0–255`) for request/ACK matching and idempotency.
- **Len**: Payload byte length `N` (little-endian `uint16`).
- **CRC16**: `CRC-16/CCITT-FALSE` computed over `Type | Seq | Len | Payload`.

## 2. Minimal Command & Report Set

### Downlink (Host / ARM → Khasis PL)
| Type | Name | Purpose |
| :--- | :--- | :--- |
| `0x01` | `EXEC_TASK` | Dispatch a bounded task (`task_id`, `target_region`, parameters) |
| `0x02` | `SET_WATCHDOG` | Configure low-power ROI / frame-diff watchdog (`roi`, `timeout_ms`) |
| `0x03` | `HID_ACTION` | Send physical USB HID key/mouse action (only after safety gate passes) |
| `0x04` | `WEIGHT_PATCH` | Reserved write path for tile weight loading / future on-chip fast-weight plasticity |

### Uplink (Khasis PL → Host / ARM)
| Type | Name | Purpose |
| :--- | :--- | :--- |
| `0x81` | `ACK_RESULT` | Command completion status (`seq`, `status_code`, compact metrics) |
| `0x82` | `IRQ_EVENT` | Asynchronous alert (`POST_FAIL`, `BSOD`, `STRESS_ERR`, `POPUP_OCR_REQ`, `THERMAL`) |
| `0x83` | `TELEMETRY` | Cycle counters (`active_cycles`, `idle_cycles`, zero-skip counts) |

## 3. Transport Abstraction & Flow Control

- All physical links (`AXI/HPS`, `UART`, `TCP`) sit behind a minimal `FrameTransport` interface (`send_frame` / `recv_frame`).
- Flow control uses a **software sliding-window Credit mechanism** rather than assuming dedicated hardware handshake pins, allowing zero-rewrite portability between SoC FPGA Linux and external USB/network hosts.
- **Fail-Closed Rule**: Any CRC mismatch, malformed length, or unexpected frame drops the frame and requests resync; safety-critical actions (e.g., BIOS voltage edits) require secondary local OCR confirmation before `HID_ACTION` is emitted.
