> English translation of [flash-savings-plan.md](flash-savings-plan.md) (Japanese original) from upstream branch `research/flash-savings` @ 7d92eaa, since deleted upstream. Translated 2026-10-08; the Japanese original is authoritative.

# Felucca Flash Savings Implementation Plan

The underlying research is in [flash-savings-research.en.md](flash-savings-research.en.md). This document turns the items that can be
"done safely" into an order and procedures. Decision: **percussion carries no samples and is synthesis only** (the DRUM engine).

Baseline (1.0.1, 20c275e): image 476,996 B / slot 581,564 B / free 104,568 B.

| Phase | Content | Expected | Cumulative free |
| --- | --- | ---: | ---: |
| 1A | Remove SAMPLE PERC; percussion is DRUM synthesis only | −67.8 KB | 172 KB |
| 1B | Take FLUTE / SAX out of the built-in data and deliver them to user slots as a "sample pack" from the Web editor (PIANO and BREAK stay built in) | −62.8 KB | 235 KB |
| 2 | Lossless data compression, table shrinking, build settings | −17.6 KB | 253 KB |
| 3 | Adopt after checking the visuals (font, key caps) | −21.3 KB | 274 KB |
| 4 | Subject to a listening judgment (optional): PIANO and BREAK at 16 kHz | −17 KB | 291 KB |

The built-in samples become PIANO 41 KB + BREAK 22 KB = 63 KB (194 KB today).

Working principles:
- 1 step = 1 PR. In each PR, pass the `image ... B` line of `./build.sh` and `tests/run_tests.sh`, and confirm with `tests/target_budget.py` that the
  loop instruction counts have not increased. For steps that do not touch the CPU, `target_budget.txt` should not change.
- Changes to generated artifacts (font, icons, samples) are to be completed only within `tools/gen_*.py` and, where necessary, the drawing side of `gfx.c`, and
  format numbers (engine numbers, SET indices, preset numbers, P_*/G_* ids) must not be moved at all.
- For steps that change the sound, update the golden files with `GOLDEN_UPDATE=1 sh tests/run_tests.sh` and write "the list of renders that changed" in the PR.

---

## Phase 1A: Remove SAMPLE PERC (−67,812 B + a few hundred B of code)

### 1.1 Policy

- Remove the PERC set (11 generated drum sounds, 46,276 B; 5 CC0 hand-percussion sounds, 21,536 B) from `SMP_DATA`.
- **SET index 4 remains under the name "PERC" (0 zones)**. The SET enumeration (`SMP_ALL_NAMES`, `SMP_NALL` = 5 + USR 3),
  the USR1–3 numbers (5, 6, 7), and the preset numbers stay as they are now. Same idea as TRANH's "alias set": only the data is absent.
- Compatibility of saved material: sounds in SAMPLE with SET = PERC (projects, user presets, favorites, the editor's PRESET/SET/UP_PUT,
  the drum-track conversion of FUN1–FUN5) are converted at load time to the **DRUM engine (KIT STD, other parameters at defaults, preset 0)**.
  This only adds one more case in the same place as the "load-time conversion" that `drum_from_phys` (core.h) and `fm4_convert` already do.
- The GM note → drum sound mapping already exists on the DRUM side as `DRUM_GM[47]` (35..81), and includes congas, claves, bells and cymbals.
  Hand percussion (tamb/shaker/wood) gets assigned to hi-hat/claves-type sounds. The timbre changes.
- SLICE's BREAK is synthesized and baked from gen_waves.py's drum WAVs, so there is **no impact** (it does not use the PERC set's data).

### 1.2 Procedure

1. `tools/gen_samples.py`
   - `main()`: instead of `b.gm_kit(have_cc0)`, use `b.sets.append(("PERC", len(b.zones), 0))` and `b.kinds["PERC"] = "kit"`.
     The computation of `SMP_NPRESETS` / `SMP_PERC_PRESET` (`perc = index of "PERC"`) simply comes out as 4.
   - Delete `GM_KIT`, `GM_ROLE_WORDS`, `GM_KEEP`, `GM_FADE`, `GM_CC0_ROLES`, and `gm_kit()`. Keep `gm_kit_sources(False)` and
     `gm_kit_entry()` because `break_loop()` uses them (delete the CC0 branch). Remove `("KIT", "kit")` from `CC0_SETS`.
   - `header()`: confirm that `smp_set_t` does not break even for a set with 0 zones (`{"PERC", z0, 0}`).
   - The cache key is included in the hash of the script itself, so it is invalidated automatically.
2. `firmware/src/eng_sample.c`
   - Delete `smp_perc_set()` and `sample_keys()`, and remove `ENG_SAMPLE.keys` (DRUM owns the GM keyboard).
   - `smp_user_scan` / zone validation: check whether anywhere treats a set with `n == 0` as "silent" (a loop over `SMP_SETS[i].n` runs 0 times, which is fine).
3. `firmware/src/core.h`: next to `drum_from_phys`, add
   `static int drum_from_sample_perc(uint32_t engine, int16_t *e)`: if `engine == 4 && (uint32_t)e[0] % SMP_NALL == SMP_PERC_PRESET`,
   set `e[]` to DRUM's defaults (`ENG_DRUM.edit[k].def`: KIT 0 STD, KICK 0, DRV 0) and return 1.
   (`SMP_NALL`/`SMP_PERC_PRESET` are defined from engines.c onward, so the function body goes in `eng_drum.c` or `engines.c`, and core.h holds only the declaration.)
4. Call sites of the conversion (all in the same form, immediately after `drum_from_phys`):
   - The path equivalent to `proj_phys()` in `project.c` (all formats, on every load, idempotent) — change `proj_drums_to_part()` to
     `d->engine = ENGI_DRUM; d->preset = 0`, and delete `proj_legacy_perc()` and the PERC branch of `PROJ_DEF_KEEP`.
   - Record loading in `upreset.c` (around line 80).
   - The receiving side of `editor.c` `UP_PUT` / `PRESET` / `SET G_ENGSEL`, preset-number resolution in `favorites.c`, and the `TRK_DEF` family in `ui.c`.
5. `params.c enum_orig()` / `ui.c preset_orig()`: widen the "alias" test to `SMP_SET_ORIG[v] != v || SMP_SETS[v].n == 0`,
   so that the SET knob and GRAIN's SRC (the same `SMP_ALL_NAMES`) skip PERC. Make the counting of `SMP_NALIAS` use the same condition.
6. `eng_grain.c`: fix the comments that assume PERC. Changing `GR_MAXZ 32 → 16` (the user-slot limit) would also slightly reduce pool RAM (optional).
7. Tests
   - `tests/hostsim.c` `host_legacy_sample_perc()` → `host_drum_kit()`, which sets DRUM KIT defaults (regress `job_drums`, perform_test, DRUMS=1, tracks_demo).
   - `tests/chord_test.c` 312–316: make the SAMPLE PERC kit determination use DRUM (`chord_kit` treats DRUM as a kit in `oneshot`).
   - `tests/digital_test.c` 45: remove the dependence on `smp_perc_set()`.
   - `tests/project_test.c` 189–191: change the expected value so that FUN2 → part 4 becomes `ENGI_DRUM`.
   - `GOLDEN_UPDATE=1`: only `drums/*` (GM kit) and the mixes that used SAMPLE PERC should change. The hashes of SAMPLE/PIANO..SAX
     **must not change** (the data offsets do not move). If they change, the generator's ordering is wrong.
8. Documentation and accompanying material
   - README: "drums are the DRUM engine or the SAMPLE engine's GM kit" → DRUM only. `web/EDITOR_PROTOCOL.md` lines 114/269/312/316/331.
   - Delete `assets/samples-cc0/KIT/`, the 5 KIT lines in `ATTRIBUTION.txt`/`CREDITS.txt`, and "KIT" in `tools/fetch_cc0.py`
     (license notices should list only the materials actually used).
   - The SAMPLE description in `BUILDING.md` (the passage on the "generated drum kit").

### 1.3 Verification

- `./build.sh`: about `samples: 5 sets, 11 zones, ~104,200 B ADPCM`, image about 409 KB.
- `tests/run_tests.sh` all pass (after updating golden). `target_budget.py`: `sample_render` unchanged, `drum_*` unchanged.
- On the device: load old projects (FUN6/FUN7 from 0.9, FUN8 from 1.0), and the drum tracks sound via DRUM. The SET knob skips PERC.
  Even if SET is forced to 4 from the Web editor, it is converted to DRUM rather than going silent, or at the very least it does not crash.

---

## Phase 1B: FLUTE / SAX to a sample pack (−62,844 B)

### Policy

- What remains built in is PIANO (41,350 B, SET 0, alias SET 1) and SLICE's BREAK (22,050 B, generated). FLUTE (SET 2) and SAX (SET 3) are
  removed from `SMP_DATA`, and, as with PERC, their numbers are kept as "name-only sets with 0 zones". USR1–3 (5, 6, 7) do not move.
- The material is brought in from the Web editor as a **sample pack**: at build time, slot images (`flute.fsmp`, `sax.fsmp`:
  512 B header + zone table + ADPCM, exactly the "User sample slot" in `web/EDITOR_PROTOCOL.md`) are made with `sampleio.user_slot` and placed on the site. The editor
  writes them into the slots with the existing `SMP_BEGIN / SMP_WRITE / SMP_END`. The CC0 attribution (`ATTRIBUTION.txt`) is bundled with the pack.
- **Retired set → slot of the same name**: when SAMPLE / GRAIN plays SET 2 (FLUTE), if there is a user slot named "FLUTE",
  it plays that one instead (resolved by the name in the slot header; one extra step in the zone resolution of `eng_sample.c`). If there is none, it is silent. With this, old projects,
  old presets, and GRAIN presets that use FLUTE/SAX as SRC sound the same as today once the pack is installed. Saved values are not rewritten.
- SAMPLE's factory presets are PIANO only. The preset rows for FLUTE / SAX remain, but while no slot of the same name exists they are hidden from browsing under the same rule as PERC
  (0 zones). For GRAIN factory presets whose SRC is FLUTE / SAX, either replace them with PIANO or show them only
  when a slot of the same name exists.

### Procedure

1. `tools/gen_samples.py`: make FLUTE / SAX in `CC0_SETS` the `"pack"` kind, do not write them to `SMP_DATA`, and emit empty sets such as `{"FLUTE", z0, 0}`.
   From the result of the same `cc0_entries()`, write `build/pack/flute.fsmp` and `sax.fsmp` with `sampleio.user_slot()` (this may be split out into `tools/gen_pack.py`).
2. `eng_sample.c`: add to the zone resolution "if the built-in set has n == 0, use the USR slot of the same name (usr_nz > 0, header name matches)".
   `gr_find` / `gr_stamp` in `eng_grain.c` also go through the same resolution (the mechanism by which the index follows slot uploads already exists).
3. `web/editor.html`: add to the samples panel "Factory pack: FLUTE → USR2, SAX → USR3" (slots selectable, with an overwrite confirmation).
   `web/make_site.py` copies `build/pack/*.fsmp` and `ATTRIBUTION.txt` to the site. Put one (optional) step, "also install the sample pack",
   at the end of the installer.
4. UI: the display when a sound referencing FLUTE / SAX is selected without the pack installed (`NO PACK`, beside the preset name in ui_draw.c).
5. Tests: `preset/SAMPLE/02_FLUTE`, `03_SAX` and the corresponding GRAIN rows disappear from golden (the PIANO rows are unchanged). New: load a slot image
   into the RAM image (the host path of `SMP_USER_XIP`) and check that FLUTE sounds via name resolution, and that it is silent without crashing when there is no slot.
   Round-trip the pack's SysEx writing with something equivalent to `tests/install_test.py`.
6. Documentation: README (SAMPLE: PIANO built in, FLUTE / SAX and your own sounds from the editor), `EDITOR_PROTOCOL.md`, `LICENSING.md`
   (CC0 is on the pack side), and the Samples section of `BUILDING.md`.

### Verification

- `./build.sh`: `samples: 5 sets, 6 zones, ~63,400 B ADPCM`, image about 346 KB, free about 235 KB.
- On the device: before installing the pack, PIANO and BREAK sound, and FLUTE/SAX are silent with the indication shown. After installing, FLUTE/SAX in 0.9/1.0 projects sound the same.
- If USR2 is overwritten with your own sample, FLUTE becomes silent again, and reinstalling the pack restores it.

---

## Phase 2: Lossless reduction (−17.6 KB, sound and visuals unchanged)

| # | Change | Saving | Files |
| --- | --- | ---: | --- |
| 2.1 | Huffman-encode the icon cells (the same `huff_pack` as font M/L, drawn with the existing `cv_alpha_hc`) | −10,554 | `tools/gen_aa_icons.py`, the icon blit in `gfx.c`, `tools/aa_raster.py` |
| 2.2 | Remove 21 unused icons from EXTRA (`X_TRK2..4(_O)`, `X_UNDO/REDO`, `X_LOCK`, `X_PLUS/MINUS`, `X_UP/DOWN`, `X_CHECK`, `X_DOC`, `X_FX`, `X_HUGELTON`, `X_PAUSE`, `X_PLAY_O`, `X_POWER`, `TAPE`) | −1,512 | `tools/gen_aa_icons.py` (keep the enum in the order of `assets/icons.json`: cut only EXTRA) |
| 2.3 | `FM6_EXP2` from 1025 → 257 points; make the index in `fm6_core.c` `f >> 16`, and the interpolation denominator 16 bit too | −3,072 | `tools/gen_tables.py`, `fm6_core.c` 51–52 |
| 2.4 | Add non-DSP files to `size_fns.py SIZE_FILES` (usb, midi_uart, midi_control, midi_clock, seq, song_chain, chord, motion, panel, lcd, gfx, ota, ota_hw, fm6_bank, slice_store, params, editor_fm6, ui_layer, ui_name, ui_slice, main, libc, storage_hw, engines, fm4_convert) | −3,008 | `tools/size_fns.py` |

Procedure and verification:
- 2.1: add `AI<S>_HC` (the code table) and a per-cell byte-offset table to the output of `gen_aa_icons.py`. The calls in `icons.c`/`ui_draw.c`
  only change from `cv_alpha` to `cv_alpha_hc`. Confirm that the full-screen PNGs from `tests/ui_render.c` are **pixel-for-pixel identical**
  (it is lossless, so zero difference is the pass condition). Check the drawing cost in the draw cost table of `ui_render`.
- 2.3: the error is at most 9.2e-7 (−121 dB). FM6's golden will change (rounding), so use `GOLDEN_UPDATE=1`. It is within the tolerance of `tests/fm6_test.c`.
  `target_budget.py`: `fm6_op_run` unchanged.
- 2.4: this is the existing `FELUCCA_SIZE` mechanism, so even if it fails it can be reverted with the environment variable `FELUCCA_SIZE=0`. Confirm that the budget line of `fm1_timer5_irq` is
  within 10 % (unchanged in measurement).

---

## Phase 3: Adopt after checking the visuals (−21.3 KB)

| # | Change | Saving | Verification |
| --- | --- | ---: | --- |
| 3.1 | The font's horizontal phases `PHASES, PHASES_L = 2, 1` | −16,945 | View `build/ui_new/*.png` side by side with the 4-phase version. The S/M threshold of `tests/text_spacing_test.py` 0.25 → 0.5 px |
| 3.2 | Draw the key caps (`KC_DATA`) at run time with `cv_rrect` + the S font, keeping the knob arc (584 B) | −4,393 | PNG comparison of the footer. Pass the layout lint (overflow/overlap) |

Alternative to 3.1: phase 1 (`1, 1`) gives −24,317, but the letter-spacing jitter becomes up to 0.5 px, so stop at 2 first.

---

## Phase 4 (optional, subject to a listening judgment): shrinking the built-in samples

| # | Change | Saving (computed) | Notes |
| --- | --- | ---: | --- |
| 4.1 | Store PIANO at 16 kHz (the zone's `rate` already exists; `eng_sample.c` unchanged) | −about 11,000 | Highs above 8 kHz are lost |
| 4.2 | BREAK at 16 kHz | −about 6,000 | Hi-hats get duller. Low priority |
| 4.3 | PIANO from 5 → 3 zones | −16,540 | Pitch-shift range ±4 → ±6 semitones |

FLUTE / SAX are on the pack side, so shortening loops or going to 16 kHz becomes a question of how the pack is made and does not concern the firmware's own Flash.

Reducing the ADPCM bit depth (3 bit) drops SNR to 15 dB on SAX, so we **do not adopt it**. zlib/LZMA-type compression cannot be used on the device because of per-voice random access and
RAM (9 KB free) (see research 2.B).

---

## What we do not adopt

- `-Oz` globally / `-fno-inline-functions` / `-mllvm -inline-threshold`: most of the saving comes from DSP inline expansion, and per-sample calls would increase.
- `FELUCCA_OTA=0`: the editor goes away too. `FELUCCA_UAC=0` / `UART=0`: small relative to the feature.
- Changing the Flash layout (slot expansion +16 KB): ripples into the installer/loader/tests. Phases 1–3 are enough, so deferred.
- Removing the old formats (FUN1–FUN5) or the DIGITAL conversion: loses compatibility for only −3 to 5 KB. Deferred.

## Progress record

| Phase | PR | Image | Free | Notes |
| --- | --- | ---: | ---: | --- |
| 0 (baseline) | — | 476,996 | 104,568 | 1.0.1 |
| 1A | | | | |
| 1B | | | | |
| 2 | | | | |
| 3 | | | | |
