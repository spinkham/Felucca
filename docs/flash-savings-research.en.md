> English translation of [flash-savings-research.md](flash-savings-research.md) (Japanese original) from upstream branch `research/flash-savings` @ 7d92eaa, since deleted upstream. Translated 2026-10-08; the Japanese original is authoritative.

# Felucca Flash Savings Research (as of 1.0.1)

Scope: `build/felucca.bin` (app slot, XIP) and the layout of the whole 1 MiB SPI NOR.
Measurements were taken by actually building this repository at 20c275e with the JieLi toolchain (clang 4.0.1, 20250324.1)
(same procedure as `build_app()` in `tools/build.py`; the SDK is not needed). All numbers are in bytes.

## 1. Current state

| Item | Value |
| --- | --- |
| App image (.text+.rodata+.ram_text+.data) | 476,996 |
| App slot `APP_SLOT` (`app.ld` XIP LENGTH 0x8DFBC) | 581,564 |
| Free | 104,568 (18 %) |
| RAM .data+.bss | 88,884 / 98,304 (9.4 KiB free) |
| POOL | 329,952 / 344,064 (13.8 KiB free) |

RAM is also down to its last 10 %, so ideas of the "move the table into RAM" or "generate at boot and keep in RAM" kind are not usable.
There are three ways to reduce Flash: (a) reduce/compress constant data, (b) reduce code, (c) change the layout.

### 1.1 Image breakdown (per symbol, objdump -t)

| Category | Bytes | Share | Main symbols |
| --- | ---: | ---: | --- |
| Samples (IMA ADPCM) | 194,056 | 40.7 % | `SMP_DATA` |
| Code (.text, 557 functions) | 171,604 | 36.0 % | `draw_graph` 12,284 / `fm1_main` 9,050 / `ui_draw` 8,858 / `ed_handle` 8,594 / `ui_input` 7,814 / `fm1_alnk0_irq` 6,056 |
| Fonts (Inter Tight S/M/L) | 41,883 | 8.8 % | `AF_M_DATA` 13,030 / `AF_S_DATA` 10,410 / `AF_L_DATA` 4,864 / `AF_*_G` 7,296 / `AF_*_KERN+KD` 6,135 |
| Icons (Fukiai 12/16/24 px) | 19,995 | 4.2 % | `AI12_DATA` 9,000 / `AI16_DATA` 6,528 / `AI24_DATA` 4,032 |
| DSP tables (`felucca_tables.h`) | 11,816 | 2.5 % | `FM6_EXP2` 4,100 / `SINE` 2,050 / `PITCH_OCT` 768 / plus 12 tables of 256–514 |
| String literals | 7,951 | 1.7 % | labels, menus, console |
| Keycaps and knob arcs | 5,185 | 1.1 % | `KC_DATA` 4,393 |
| Parameter descriptors | 3,396 | 0.7 % | `param_desc_t` arrays (`ENG_*` 220 ×14, `TP`, `GP`) |
| Other (presets, FM6 factory patches, palette…) | ~21,000 | 4.4 % | `FM6_FACTORY` 1,024 / `PATTERNS` 468 / `PAGES` 444 … |

Sample breakdown (from the `SMP_ZONES` offsets):

| Set | Bytes | Contents |
| --- | ---: | --- |
| PIANO | 41,350 | 5 zones × 0.75 s, no loop (one-shot) |
| FLUTE | 31,422 | 3 zones × 0.95 s: 0.40 s attack + 0.55 s loop section |
| SAX | 31,422 | same as above |
| PERC (generated drums) | 46,276 | 11 sounds synthesized by `gen_waves.py` (kick/snare/hats/clap/toms/rim/cowbell/crash/ride) |
| PERC (CC0 hand percussion) | 21,536 | tamb/shaker/conga/claves/wood |
| SLICE BREAK | 22,050 | 2 s @ 22.05 kHz. The generated drums of PERC arranged in 16th notes |

Code breakdown by source file (functions mapped to files via debug info; final size after inlining):

| File | Code | Notes |
| --- | ---: | --- |
| ui_draw.c | 16,885 | card/column drawing |
| main.c | 14,356 | the console etc. are inlined into `fm1_main` as single-call functions |
| ui_graph.c | 14,102 | 23 kinds of graph in the single function `draw_graph` |
| editor.c | 10,644 | SysEx editor (`ed_handle`) |
| ui_input.c | 10,418 | |
| project.c | 6,422 | of which `proj_import`, the legacy FUN1–FUN6 format loader, is 1,304 |
| phys_dsp.c | 6,268 | |
| audio.c | 6,108 | audio ISR (all per-block functions are inlined) |
| ui.c | 6,068 | |
| eng_fm6.c + fm6_core.c | 5,314 | |
| fm4_convert.c | 2,374 (+ data 492) | conversion for the retired DIGITAL engine |

## 2. Proposals (ordered by effect × risk)

### A. Data side (no CPU cost, large effect)

| # | Proposal | Savings (measured/computed) | Where to change | Risk / verification |
| --- | --- | ---: | --- | --- |
| A1 | **Huffman-encode the icons** (same `huff_pack` as font M/L; drawing uses the existing `cv_alpha_hc`) | **−10,554** (19,560→9,006, measured) | `gen_aa_icons.py`; route the icon blit in `gfx.c` through `cv_alpha_hc` | Slightly slower drawing (icons are small). Compare with the UI render tests |
| A2 | **Reduce font horizontal phases from 4 to 2 (L from 2 to 1)** | **−16,945** (41,775→24,830, measured) | `gen_aa_font.py` `PHASES, PHASES_L = 2, 1` | Placement precision goes from 1/4 px to 1/2 px. The 0.25 px threshold in `text_spacing_test.py` must be relaxed to 0.5 px. Appearance needs to be checked |
| A2' | Phases of 1 (no subpixel) | −24,317 (→17,458, measured) | same, `1, 1` | Kerning unchanged. Inter-character jitter up to 0.5 px |
| A3 | **Cut `FM6_EXP2` from 1025 to 257 points** (interpolation stays as is, `f>>16`) | **−3,072** | `gen_tables.py`, `fm6_core.c` `k = f >> 16` | Maximum relative error 9.2e-7 (−121 dB). Golden hashes change (FM6 only) |
| A4 | Drop 21 unused icons from generation (`X_TRK2..4`, `X_UNDO/REDO`, `X_LOCK`, `TAPE` …) | −1,512 (12 px) | `gen_aa_icons.py` EXTRA | None |
| A5 | Draw the keycap `KC_DATA` at run time (`cv_rrect` + S font) | −4,393 | `gfx.c cv_keycap`, `gen_aa_keycaps.py` | Higher drawing cost (footer only). Compare appearance with the render tests |
| A6 | Reduce `SINE` to a quarter wave of 257 points | −1,536 | `gen_tables.py`, referencing sites (FM6/drum/dsp) | A few folding instructions added to FM6 per-sample. Check with `target_budget` |
| A7 | Lower bound on kerning pairs `--kern-min 4` | −1,227 | `build.py` argument | Letter spacing changes by 1/16–3/16 px. Check with `text_spacing_test` |

### B. Samples (the largest block, 194 KB)

| # | Proposal | Savings (computed) | Notes |
| --- | --- | ---: | --- |
| B1 | **Delete PERC and make percussion DRUM-engine synthesis only** (decided: `flash-savings-plan.md` phase 1) | **−67,812** (generated 46,276 + CC0 21,536) | `eng_drum.c` already plays GM 35..81 with DRUM voices (`DRUM_GM`). SAMPLE PERC keeps only the CC0 hand percussion, and the GM numbers of the generated drums are forwarded to DRUM synthesis (branch in `eng_sample.c` note_on). The sound changes → update goldens |
| B2 | **Shorten the FLUTE/SAX loop section** (0.55 s → ~0.15 s, crossfade loop) | −about 25,000 | Trim the loop length in `gen_samples.py cc0_entries` and crossfade in `sampleio`. Zone format unchanged |
| B3 | **Store PIANO/FLUTE/SAX at 16 kHz** (the per-zone `rate` is already in the format) | −about 28,500 (104 KB × 27 %) | Per-set `TR` in `gen_samples.py`. `eng_sample.c` uses `z->rate`, so no change needed. High frequencies are lost |
| B4 | PIANO from 5 to 3 zones | −16,540 | Pitch-shift range ±4→±6 semitones |
| B5 | Synthesize SLICE BREAK at run time from PERC/DRUM | −22,050 | BREAK is currently a rearrangement of the PERC generated drums, so the information is duplicated. However, SLICE assumes a single ADPCM buffer plus a decoder-state table, so making it a virtual source is a medium-sized rework. Alternative: make BREAK 16 kHz (−6,000) |
| B6 | Optionally install some factory samples (PIANO etc.) into the USR slots as a "sample pack" from the Web editor | −41,350 to −104,000 | Product decision. If USR1–3 (80 KiB×3) have room, they load as-is with the existing `SMP_WRITE` |

B1+B2+B3 give about −100 KB (the free space in the slot doubles).

### C. Code side

Measured compiler/attribute combinations (baseline is the minsize approach of `FELUCCA_SIZE`):

| Setting | Image | Delta | Verdict |
| --- | ---: | ---: | --- |
| Current (-Os + main-loop functions minsize) | 476,996 | 0 | |
| -Os only (`FELUCCA_SIZE=0`) | 485,064 | +8,068 | minsize is worth 8 KB |
| **Extend minsize to all non-DSP files** (usb/midi/seq/chord/motion/panel/lcd/gfx/ota/params/main/engines/fm4_convert …) | 473,988 | **−3,008** | Only an addition to `size_fns.py SIZE_FILES`. No change in `target_budget` → **recommended** |
| Same + noinline | 474,788 | −2,208 | Inlining small minsize functions makes them smaller, so noinline is counterproductive |
| -Oz globally | 461,728 | −15,268 | Per-sample helpers become calls and CPU rises (`slicer_track` budget exceeded by over 20 %). Not acceptable without on-device measurement |
| -fno-inline-functions | 464,272 | −12,724 | Two thirds of the savings are in eng_*/audio/perform (DSP side). Same CPU risk |
| -mllvm -inline-threshold=0 | 472,104 | −4,892 | Same as above |
| -fdata-sections + --gc-sections / -fmerge-all-constants / -fno-jump-tables / -fshort-enums / -fomit-frame-pointer | 476,996 | 0 | No effect because it is a single TU |

Conclusion: the safe reductions achievable with flags alone stop at C1 (−3 KB). Beyond that, it is a trade against CPU.
The breakdown for `-fno-inline-functions` (main.c −12.5 KB, ui_draw.c −6.3 KB, audio.c −5.3 KB, editor.c −4.0 KB …) shows that
clang's behavior of "unconditionally inlining a static function with a single call" produces huge functions,
which increases long-distance branches (3,219 six-byte instructions) and spills. However, adding IR-level
`noinline` to the main-loop functions shrank only −576, so DSP inlining policy dominates over splitting up the huge functions themselves.

| # | Proposal | Savings | Notes |
| --- | --- | ---: | --- |
| C1 | Extend `SIZE_FILES` to all non-DSP files | −3,008 (measured) | table above |
| C2 | `__attribute__((noinline))` on the **per-block functions** of the audio ISR / each render (`track_render`, `events_block`, `dv_setup`, `grain_block`…) | estimated −3,000 to −6,000 | Once per block, so no CPU impact. Do not touch the per-sample helpers (`fm6_op_run`, `dv_*_run`, `pf_svf`). `target_budget.py` is the guard |
| C3 | `FELUCCA_CDC=0` (USB serial console) | −5,524 (measured) | Debug feature. Option: set it to 0 only for release builds |
| C4 | Remove the retired-DIGITAL conversion (`fm4_convert.c` + `DIGITAL_PRESETS` + `ENG_FM4_GONE`) | −about 3,300 | DIGITAL sounds from before 1.0 would no longer be converted to FM6 (compatibility) |
| C5 | Remove loading of the old FUN1–FUN5 projects (FUN6+ only) | −about 1,500 to 2,000 | Projects from 0.9 and earlier become incompatible |
| C6 | `FELUCCA_ICONS=0` (per-parameter icons) | −2,308 (measured) | Visual regression. A1 is the better deal |
| C7 | Make `min/max/def` of `param_desc_t` int8 and `label/unit` string-table indexes | −about 1,500 | About half of `TP` 1,820 / `ENG_*` 3,080 |
| — | `FELUCCA_UAC=0` / `FELUCCA_UART=0` | −1,820 / −456 | Small relative to the features lost. Not recommended |
| — | `FELUCCA_OTA=0` | −14,924 | The editor goes away too, so not acceptable |
| — | `FELUCCA_SLICE=0` | −10,068 (+BREAK −22,050) | The measurement did not regenerate the headers. `gen_samples.py slice_on()` does not write BREAK when SLICE=0, so a normal build gets about −32 KB in total |

### D. Flash layout (1 MiB)

| Range | Use |
| --- | --- |
| 0x00000–0x04000 | Header, SDK SPL (16 KiB) |
| 0x04000–0x93000 | App area: `app_area_head` + **app slot 581,564** + `cfg_tool.bin` + `eq_cfg_hw.bin` |
| 0x93000–0x97000 | **Unused 16 KiB** (the SDK's VM descriptors start at 0x93000. Felucca's `FL_DATA_LO` is 0x97000. The loader only scans [0x93000,0xFC000) to clean up update records) |
| 0x97000–0x9F000 | Projects 4 × (A/B 4 KiB) |
| 0x9F000 | FM6 bank A |
| 0xA0000–0xDC000 | User samples 3 × 80 KiB |
| 0xDC000–0xE0000 | User presets 2 × (A/B) |
| 0xE0000–0xE5000 | OTA loader staging (20 KiB) |
| 0xE5000–0xE9000 | **Unused 16 KiB** |
| 0xE9000–0xEA000 | SDK BTIF |
| 0xEA000–0xFC000 | SDK **USR 72 KiB — not used by Felucca** |
| 0xFC000–0xFE000 | Settings A/B |
| 0xFE000 | FM6 bank B |
| 0xFF000 | SDK key_mac |

| # | Proposal | Effect | Notes |
| --- | --- | ---: | --- |
| D1 | Take 0x93000–0x97000 into the app slot (`APP_SLOT`, `app.ld` XIP LENGTH, `fm1pkg_make.py`, loader `LDR_APP_HI`, the 0x93000 boundary in `fl_plain_window_init`, `console.c flr`) | +16,384 | The layout change ripples into the installer/loader/tests (`ldr_test.c`, `storage_test.c`). Last resort |
| D2 | Make 0xEA000–0xFC000 (72 KiB) a "factory sample area" and synthesize and write regenerable material (BREAK, generated drums) on first boot | −68,000 from the app | Harmless because the whole image is written back when returning to the official firmware. But "synthesize at run time in the first place", as in B1/B5, is simpler |
| D3 | Use the same 72 KiB as USR4 (a fourth user sample slot) | User capacity +72 KiB | If the Flash shortage is about the user-sample side, this is the direct solution |

## 3. Recommended roadmap

1. **Immediate, no risk (about −18 KB)**: A1 icon Huffman (−10.5 KB), A3 FM6_EXP2 (−3.1 KB), A4 unused icons (−1.5 KB), C1 minsize extension (−3.0 KB).
   All are changes to generator scripts or build settings, and can be verified with the UI render/golden tests of `tests/run_tests.sh`.
2. **Adopt after checking appearance (about −17 to −22 KB)**: A2 font phases of 2 (−16.9 KB), A5 keycaps drawn at run time (−4.4 KB).
   Compare using the PNGs in `build/ui_new/`. The threshold in `text_spacing_test.py` needs updating.
3. **Sound design decisions (about −70 to −100 KB)**: B1 PERC generated drums → DRUM synthesis (−46 KB), B2 shorter loops (−25 KB), B3 16 kHz (−28 KB).
   Update the goldens with `GOLDEN_UPDATE=1`. With B1, the SAMPLE PERC sounds become DRUM engine sounds.
4. **Compatibility trade-offs (about −5 KB)**: C4 DIGITAL conversion, C5 old FUN formats.
5. **Better not to do**: applying -Oz / -fno-inline-functions globally (CPU), `FELUCCA_OTA=0`.

Doing all of 1–3 gives about −105 to −140 KB, and the app's free space goes from 104 KB to 210–245 KB (36–42 % of the slot).

## 4. Reproducing the measurements

```
# Build the app with the toolchain only (no SDK needed)
python3 - <<'PY'
import sys, os; sys.path.insert(0, "tools"); os.environ["JIELI_TOOLCHAIN"] = os.path.expanduser("~/.jieli/toolchain")
import build; build.OUT.mkdir(exist_ok=True); build.generate()
img, syms, dis, rt = build.build_app(); print(len(img), build.APP_SLOT - len(img))
PY
~/.jieli/toolchain/common/bin/objdump -t build/felucca.elf     # symbol sizes
~/.jieli/toolchain/common/bin/objdump -h build/felucca.o       # per -ffunction-sections unit
python3 tests/target_budget.py build/felucca.dis tests/target_budget.txt   # DSP loop instruction counts
```

The per-file breakdown was obtained by mapping functions to files via `!DISubprogram` from `clang -g -S -emit-llvm -Xclang -disable-llvm-optzns`
and summing the objdump -t sizes.

## 5. Appendix: measured JieLi BLE stack (estimate for "we want to add BLE")

This is the result of actually linking `apps/demo/demo_ble` of the AC79 SDK (gitcode mirror, current fw-AC79_AIoT_SDK) (BLE only, no Classic, no SDRAM, FreeRTOS,
TRANS_DATA = peripheral transparent data: the configuration closest to BLE MIDI) with the same JieLi toolchain.
The SDK's default flags are **-Oz -flto** (Felucca uses -Os).

| Item | Measured |
| --- | ---: |
| Flash (.text: code + rodata + RAM initial values) | **280,576 B** |
| Static RAM (.ram0_data 13,924 + .ram0_bss 25,288) | **39,212 B** |
| Heap (BT lbuf/pool and FreeRTOS task stacks: malloc, does not show up statically) | estimated +20 to 40 KB |
| RAM0 (0x1C00000..0x1C7FE00) | 512 KiB: Felucca already uses all of it. No SDRAM |

Flash breakdown (symbols after LTO classified by name; they get mixed, so treat as a rough guide): BT host 40 KB, BT controller 25 KB + most of "other"
(connection handling, HCI, merged rodata tables 32 KB), FreeRTOS/OS 27 KB, SDK drivers/system 65 KB, RF 8 KB,
and about 25 KB of things Felucca does not need such as FAT/update/keys. For the libraries alone (per object, -Os, before gc),
the BLE part of btctrler.a is 170 KB, the BLE part of btstack.a is 81 KB, and wl_rf_common.a is 31 KB.

**Estimate for adding it to Felucca: Flash +240 to 260 KB (assuming -Oz LTO), RAM +60 to 80 KB.**

| | Free (Flash) | Verdict |
| --- | ---: | --- |
| Now | 104 KB | Does not fit |
| After phases 1–3 | 211 KB | Does not fit |
| After phases 1–4 | 260 to 270 KB | Barely, no margin |
| 1–4 + remove SLICE (−32 KB) + remove CDC (−5.5 KB) | about 300 KB | Flash fits (margin 40 to 60 KB) |

RAM is a separate problem: Felucca has 9 KB free (RAM) + 14 KB (POOL). To make 60 to 80 KB, one of `dly_buf` 128 KB (maximum delay time),
`cv_px` 59.5 KB (canvas), `sl_buf` 32 KB (SLICER), or `gr_p` 28 KB (GRAIN) has to be cut.

Barriers other than size (these are the essential ones):
1. The libraries assume the SDK runtime: FreeRTOS tasks (btctrler_task, btstack_task, ll_thread), `os_*`, `sys_timer`,
   `lbuf`/`malloc`, clock and power management, `request_irq`. Felucca is bare-metal, and register access is only in hal/
   (`build.py mmio_check`). The contents of the binary (LLVM bitcode) cannot be passed through this check.
2. Interrupts: the BLE event IRQ has to run above the audio ISR (render of up to ~5 ms), and the render is pushed back at every connection event
   (7.5 to 50 ms). Measuring the CPU headroom is required.
3. Non-volatile storage: bonding information uses the SDK's VM area (0x93000..). Felucca's data is at 0x97000.., so the layout needs to be reconciled.
   The regions for RF calibration (BTIF 0xE9000) and the MAC (key_mac 0xFF000) are already preserved.
4. License: Felucca is GPL-3.0-only. The SDK libraries are bitcode without source. Bundling them
   would conflict with the GPL's Corresponding Source requirement, so either an exception clause (consent of all copyright holders, including external contributors)
   or separate distribution is needed.

The official firmware V15 runs BLE MIDI + the FM sound engine on the same chip, so building on the SDK (RTOS) is physically feasible.
The realistic paths to add this to Felucca are a "BLE build" (remove SLICE/CDC, carry out through phase 4, cut 70 KB of RAM),
or using only the controller and writing a minimal in-house GATT (one BLE MIDI service) (even that is in the 150 KB class + an OS adapter).
