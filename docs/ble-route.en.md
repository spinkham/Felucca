> English translation of [ble-route.md](ble-route.md) (Japanese original) from upstream branch `research/flash-savings` @ 7d92eaa, since deleted upstream. Translated 2026-10-08; the Japanese original is authoritative.

# The route to BLE MIDI (policy memo and drafts)

The conclusion first: **it does not go into the mainline (1.x). If it goes in at all, it ships as a separate "BLE edition" build, with what it loses stated explicitly.**
The basis for the numbers is section 5 of [flash-savings-research.en.md](flash-savings-research.en.md) (the SDK's demo_ble, actually linked:
Flash 280,576 B, static RAM 39 KB + heap). The request is Issue #17 (open, with 3 "+1"-type voices).

## 1. What is lost

| What is lost | Reason | Scale |
| --- | --- | --- |
| SLICE engine | Flash: to make room for the BLE edition (−32 KB, including BREAK) | 1 engine |
| USB serial console | Flash −5.5 KB (a debugging feature) | For developers |
| Maximum delay time | RAM: `dly_buf` 128 KB → 64 KB gives +64 KB | 2.97 s → 1.49 s |
| Either GRAIN or SLICER | RAM: `gr_p` 28 KB / `sl_buf` 32 KB. If halving the delay is not enough | 1 engine or insert |
| (Samples) | FLUTE / SAX are already packed in phase 1B; only PIANO and BREAK are built in | None |
| The guarantee of zero audio dropouts | BLE's IRQ runs above the audio ISR. While connected, render time is eaten into | Unknown until measured on hardware |
| Bare-metal purity | FreeRTOS and the SDK runtime (bitcode) are bundled. Parts appear that neither the hal/-only register checks nor the host tests can reach | Design |

Flash budget: after phases 1–3, 274 KB (291 KB with phase 4) + 37 KB from removing SLICE/CDC ≈ 310–330 KB of free space, against BLE's 240–260 KB. Margin 50–90 KB.
RAM budget: current free space 23 KB + 64 KB from halving the delay = 87 KB, against BLE's 60–80 KB. Cutting GRAIN/SLICER adds +28–32 KB.

## 2. License

- Felucca is GPL-3.0-only. The SDK's `btctrler.a` / `btstack.a` / `wl_rf_common.a` / `cpu.a` / `system.a` are
  LLVM bitcode without source. An executable that bundles them cannot provide the GPL's "Corresponding Source", so it cannot be distributed under the current license as it stands.
- There are two possible paths.
  1. **Separate distribution**: make the BLE edition's `.fwsc` a separate deliverable from Felucca itself, and ship it as an "aggregate" combining the GPL part's source with the Apache-2.0 SDK binaries (redistributable).
     Since they are linked into one, this is gray area by a strict GPL reading.
  2. **Exception clause**: write into `LICENSE` an additional permission (a GPL §7 additional permission) that "allows distribution linked with the libraries of the JieLi AC79 SDK".
     This needs the consent of all copyright holders. The only external contributor is PR #2 (keremimo), so it is realistic at present.
- Either way, "No vendor material" and "Radio (Felucca never enables the Bluetooth / Wi-Fi radio)" in `LICENSING.md` would have to be rewritten.
- Radio: firmware that enables the radio falls outside the premises of the certifications (FCC/CE, etc.) that the official firmware obtained. A notice is needed at distribution time.

## 3. The route (if it is done, in this order)

| Stage | Content | Gate |
| --- | --- | --- |
| 0 | Phases 1–3 (mainline, unrelated to BLE) | Do not touch BLE until they are done |
| 1 | **Throwaway prototype**: add to the SDK's demo_ble a BLE MIDI service (one GATT: 03B80E5A-EDE8-4B33-A751-6CE34EC4C700 / 7772E5DB-3868-4112-A1A9-F2669D106BF3) and a dummy load equivalent to the audio ISR (70 % occupancy at a 2.9 ms period), and measure the render delay while connected and while sending notifications | If the delay is within 10 % of the ISR period, continue; if it exceeds that, stop |
| 2 | Decide the license (1 or 2 above) and give a policy reply to Issue #17 | Do not implement until decided |
| 3 | In the mainline, prepare only a build flag `FELUCCA_BLE` (default 0) and the MIDI entry points: a port that feeds BLE reception into `midi_event()`, and for transmission a branch in `midi_out_event()` shared with USB MIDI. `FELUCCA_BLE=1` forces `FELUCCA_SLICE=0 FELUCCA_CDC=0` and halves `DLY_MAX` | Mainline behavior unchanged (all tests pass) |
| 4 | BLE edition build: an adapter for the SDK runtime (making FreeRTOS coexist with Felucca's main loop: the audio ISR and TIMER5 stay as they are, the BT task goes on the RTOS), and allocating the VM area (0x93000..0x97000) to bonding storage | Reproduce the phase 1 measurement on real hardware |
| 5 | Distribution: `felucca-ble-X.Y.fwsc` as a separate file, with what is lost stated in the README | |

## 4. Draft: README (English, one paragraph after "Features" or before "Support")

```markdown
## Bluetooth MIDI

Felucca has no Bluetooth MIDI, and the 1.x releases will not get it. The stock firmware's Bluetooth
runs on the chip vendor's closed-source Bluetooth libraries. Felucca is free software (GPL-3.0-only)
and links no vendor code, so those libraries cannot simply go in; and they are big: measured on the
vendor's own BLE-only example, about 250 KB of flash and 60-80 KB of RAM on a part with 512 KB of RAM,
which Felucca already uses for its voices, effects and screen.

A separate "BLE edition" is being looked at. It would have to give things up: the SLICE engine, the
USB serial console, half of the delay's maximum time, possibly GRAIN or the SLICER, and it would carry
the vendor's Bluetooth binaries under their own licence. Whether it happens depends on one measurement
first: that Bluetooth traffic does not interrupt the audio. Progress is tracked in
[issue #17](https://github.com/hugelton/Felucca/issues/17).

Until then: USB MIDI works with phones, tablets and computers over a cable (class compliant, no driver),
and the TRS MIDI input takes a Bluetooth-MIDI-to-TRS adapter or a keyboard's MIDI out.
```

## 5. Draft: reply to Issue #17 (English, close after posting: state "not planned")

```markdown
Thanks everyone for the interest. Here is where Bluetooth MIDI stands, and why this issue is being
closed for now.

1. **Putting BLE in means losing other things.** The vendor's Bluetooth stack (controller, host and
   the RTOS it needs) takes about 250 KB of flash and 60-80 KB of RAM, measured by linking the vendor's
   own BLE-only example with Felucca's toolchain. To make that room, Felucca would have to drop the
   SLICE engine and the USB serial console, halve the delay's maximum time, and possibly lose GRAIN or
   the SLICER. This is not a software problem we can code our way around: the FM-1's flash chip is
   1 MB (and its RAM 512 KB), and Felucca already uses it for the thirteen engines, the samples, the
   effects and the screen.

2. **There is a licence problem with the SoC vendor's Bluetooth libraries.** They are closed binaries.
   Felucca is GPL-3.0 and links no vendor code, so they cannot go into the firmware as it is; a BLE
   edition would have to be a separate download with its own licence terms.

If people are prepared to give those things up, we will consider a separate BLE edition in the next
major update. Until then, the ways in are USB MIDI (phones, tablets and computers over a cable,
class compliant, no driver) and the TRS MIDI input (with a Bluetooth-MIDI-to-TRS adapter or a
keyboard's MIDI out).

Closing this for now; it will be reopened when that work starts.
```

## 6. What we will not do

- Putting BLE into the mainline 1.x.
- Starting to integrate the SDK runtime without the phase 1 measurement.
- Building and distributing the BLE edition before the license is decided.
