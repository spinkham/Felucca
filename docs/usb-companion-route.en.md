> English translation of [usb-companion-route.md](usb-companion-route.md) (Japanese original) from upstream branch `research/flash-savings` @ 7d92eaa, since deleted upstream. Translated 2026-10-08; the Japanese original is authoritative.

# Route to a USB companion device

Instead of putting BLE MIDI, external storage, a microphone and radio on the FM-1 itself, the FM-1 becomes a USB host and hands these off to a **battery-powered companion device** (ESP32-S3 family, native USB). The increase on the main unit is about 10 KB of flash / 2-4 KB of RAM. The BLE stack (240 KB + 70 KB RAM + a non-public binary) and the licensing problem move to the companion side.

## Premises (hardware)

| Fact | Impact |
| --- | --- |
| **The FM-1 does not supply VBUS** (confirmed) | The companion must be battery-powered. Only devices that can enumerate without VBUS qualify (the ESP32-S3 native USB does not look at VBUS) |
| Companion candidates are ESP32-S3 family boards (AtomS3 / StampS3, etc.) | The USB-C of M5StickC / Plus / Plus2 is a UART bridge and cannot act as a USB device |
| The USB core is MUSB-compatible (hal/fm1_usb.h) | The host-mode procedure is standard MUSB. A single device with no hub, so MULTIPOINT is not needed |
| The PHY has CPU-force bits for the OTG signals (`CPU_IDDIG`, `CPU_AVALID`, `CPU_SESSEND`, `CPU_VBUSVALID`, `HOST_DISC`), plus D+/D- pull-downs and line-state readout | A host session can be started without relying on the VBUS comparator. The presence of a device can be detected from its pull-up |
| VBUS (5 V present) can be read from bit5 (LDO5V_DET) of `P3_LDO5V_CON` on P33 (full charge from bit0 of `P3_CHG_READ`). The current "external power" indication is inferred from `usb.config`, so it is to be replaced | VBUS is a hint, not a role (a PC is possible; length of the A phase). With an OTG charging cable the unit becomes host while VBUS is present. CC does not reach the SoC, so DRP would require a hardware change and is rejected |

## Decision (at boot and on plug/unplug): VBUS is a hint, the bus state decides

```
No VBUS (LDO5V_DET=0)   -> No PC is present (a PC always supplies VBUS). B probing only:
                           pull-downs ON, read D+ -> High N times in a row: companion (battery-powered) -> host session
                           (IDDIG=0, VBUSVALID forced, SESSION) -> enumerate -> key. Low -> Idle
VBUS present (LDO5V_DET=1) -> A-device phase (1-2 s): D+ pull-up ON, wait for reset / SOF -> received: PC, lock into device mode
                           not received -> B probing: D+ High -> companion (via OTG charging cable: host while charging)
                                                      D+ Low  -> charger only. Show only the charging indication, repeat A/B at a low rate
While hosting: re-decide on HOST_DISC / babble and on LDO5V edges (LDO5V_EDGE_WKUP)
```

- A charger (BC1.2 DCP shorts D+/D-) gives no SOF in A and D+ Low in B -> charge only.
- The "pull-up blinking" toward a PC happens only while VBUS is present and the other side is silent (a charger, or a silent companion).
- **Powered hubs are out of scope**: going through a hub requires the hub class (port power, reset, address routing, MUSB MULTIPOINT). OTG charging cables (data passed straight through, VBUS injection only) have no hub, so they are in scope.
- CC1/CC2 are assumed not to reach the SoC (directly under the UFP Rd). If the board connects them to an ADC, "host present" could be known immediately, but this works without it.

## Hot-plug

| State | Plug/unplug detection | Action |
| --- | --- | --- |
| Idle | LDO5V edge (P33 `LDO5V_EDGE_WKUP_EN`, pending bit): VBUS arrival = PC / charger / OTG charging cable | A-device phase |
| Idle | Waiting with the host session held open: MUSB CONN interrupt from the companion's pull-up | 100 ms debounce -> reset -> enumerate -> key |
| Device mode | SOF stops -> suspend (`usb.suspended`); disappearance of LDO5V confirms removal | Idle |
| Host mode | MUSB DISCON interrupt, PHY `HOST_DISC` | Abort transfers -> Idle |

- P33 is a serial transfer, so read it in the main loop (the first tick after rendering, the same place as the current USB/UART polling). Do not touch it from the audio ISR.
- On the removal side too, wait 50-100 ms for stability (contact bounce).
- Removal during a transfer: a slot write writes the header last, so even if removed midway the slot ends up "empty". Microphone recording is stopped and what was captured is kept. For MIDI, `midi_release()`.
- One point is unconfirmed: whether CONN is raised in a session with `CPU_VBUSVALID` forced without VBUS (experiment 1). If it is not raised, read D+ every 100 ms only while waiting.

## Confirming the companion with a key

In USB the host starts every transfer, so "the companion hands over the key first" is implemented as **the first IN transfer right after enumeration carries the key**:

1. Enumeration: `GET_DESCRIPTOR` -> `SET_ADDRESS` -> `SET_CONFIG`. First-pass check by VID/PID and product string (if they differ, close host mode and go to Idle).
2. First transfer: the vendor control request `GET_KEY` (or the first bulk IN). The companion returns a fixed-length key (e.g. 16 B: magic + protocol version + companion type + nonce).
3. If the key does not match or does not arrive within 200 ms -> end the session, Idle. No retry on that connection afterwards (re-decided on unplug/replug).
4. If it matches -> start the companion protocol. The key's nonce is mixed into the checks of subsequent frames (to exclude wrong connections and stale companions).

The key is an identifier, not a secret. No encryption is needed. The main unit holds a table of keys and supported protocol versions, and rejects unknown versions.

## Protocol (one vendor-specific bulk pair, no additional class drivers)

| Function | Main unit -> companion | Receiving side on the main unit |
| --- | --- | --- |
| Storage | `LIST`, `GET name` -> `.fsmp` (slot image) in 512 B frames | Into a USR slot via the existing `SMP_WRITE` path. The main unit has no FAT |
| Microphone | `MIC START/STOP` -> 22.05 kHz 16 bit mono, 512 B frames (44 KB/s) | Recorded into a slot. Not for monitoring use |
| Wireless MIDI (BLE / Wi-Fi) | The companion terminates BLE MIDI -> MIDI byte stream | To `midi_event()`. For sending, a branch in `midi_out_event()` |
| Companion status | `STATUS` -> battery, BLE connection, file count | One line in MENU |

Frame: `[len u16][type u8][seq u8][payload][crc16]`. The main unit holds only one frame's worth of buffer (512 B).

## Increase on the main unit (estimate)

| Part | Flash | RAM |
| --- | ---: | ---: |
| Host SIE (control, bulk IN/OUT, CONN/DISC interrupts) | 3 KB | EP buffers 64 B × 3 |
| Enumeration + key check | 1.5 KB | 64 B |
| OTG decision state machine | 1 KB | — |
| Frames and commands | 2 KB | 512 B |
| Connection to the MIDI / slot paths, MENU display | 2 KB | — |
| Total | **about 10 KB** | **2-4 KB** |

While in host mode, the main unit's USB MIDI / CDC / UAC stop (same core).

## Experiments to do first (half a day each)

1. Stop device mode, start a session with pull-downs + forced `CPU_VBUSVALID` / `CPU_IDDIG`, plug in an AtomS3, and check whether D+ High and the CONN interrupt are visible.
2. Check that enumeration succeeds and `GET_KEY` returns the key.
3. Bulk IN/OUT loopback of 1 MB, checking for no errors with the audio ISR running (watch ISR latency with `cpu_q8`).

If all three pass, it fits within the mainline 1.x scope. If not, stop here (there is no alternative on the main unit side).

## Not doing

- Writing MSC / UAC / HID class drivers on the main unit (one companion protocol is enough).
- Encryption or authentication of the key. Identification only.
- Hub support (including a companion behind a powered hub), multiple companions.
