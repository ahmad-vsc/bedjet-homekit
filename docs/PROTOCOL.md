# BedJet V3 Bluetooth LE protocol

What this plugin knows about talking to a BedJet V3 over Bluetooth LE, written
down so other projects can reuse it. The code is in
[`src/bedjet/protocol.ts`](../src/bedjet/protocol.ts).

The UUIDs and packet layout were checked against
[ESPHome's bedjet component](https://github.com/esphome/esphome/tree/dev/esphome/components/bedjet)
and pybedjet. This covers only what the plugin uses. It isn't a full
specification, and it isn't from BedJet.

## GATT

| Purpose | UUID |
|---|---|
| Service | `00001000-bed0-0080-aa55-4265644a6574` |
| Status (notify) | `00002000-bed0-0080-aa55-4265644a6574` |
| Device name | `00002001-bed0-0080-aa55-4265644a6574` |
| Command (write) | `00002004-bed0-0080-aa55-4265644a6574` |

The BedJet accepts one BLE connection at a time. If the phone app is connected,
nothing else can connect.

## Commands

Each command is two bytes: an opcode and a value.

| Command | Opcode | Value |
|---|---|---|
| Press button | `0x01` | `0x01` off, `0x02` cool, `0x03` heat |
| Set target temperature | `0x03` | °C × 2 |
| Set fan speed | `0x07` | step 0 to 19, where percent = 5 + 5 × step |

Examples: `01 03` starts heating, `03 40` sets 32 °C, `07 07` sets the fan to 40%.

## Status notifications

The plugin reads these bytes from the first fragment and ignores anything
shorter than 19 bytes. Temperatures are °C × 2.

| Byte | Meaning |
|---|---|
| 1 | Packet format, `0x56` for V3 |
| 3 | Packet type, `0x01` for status |
| 4, 5, 6 | Time remaining: hours, minutes, seconds |
| 7 | Outlet air temperature |
| 8 | Target temperature |
| 9 | Mode (below) |
| 10 | Fan step, 0 to 19 |
| 13, 14 | Minimum and maximum allowed temperature |
| 17 | Ambient temperature |

Modes: `0` standby, `1` heat, `2` turbo, `3` extended heat, `4` cool (fan only),
`5` dry, `6` wait.

## Connection behavior worth knowing

- **Run one GATT operation at a time.** BlueZ rejects overlapping operations with
  `DBusError: In Progress`. This plugin puts every operation through one queue.
- **A link can die without a disconnect event.** Commands sent on a dead link can
  disappear without an error. In our measurements a healthy unit sent status
  about every 300 ms, so 15 seconds of silence is treated as a dead link.
- **Back off when reconnecting.** Retrying immediately on a busy radio makes it
  worse. The delay doubles up to a limit and resets once a connection has lasted
  12 seconds.
- **Put a time limit on every operation.** A stuck D-Bus call would otherwise
  block the queue forever.
