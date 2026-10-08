> English translation of [engine-plugins-route.md](engine-plugins-route.md) (Japanese original) from upstream branch `research/flash-savings` @ 7d92eaa, since deleted upstream. Translated 2026-10-08; the Japanese original is authoritative.

# The route to installing engines later (plugins)

Conclusion: **it works**. This chip executes code directly from Flash (XIP), so it is enough to write an engine into free Flash space and jump to it through the `engine_t` function pointers. Nothing is expanded into RAM. There is no need to reflash the firmware each time. The scale is that of a 2.0 release, and it **requires making the per-part engine state a union** (the same foundation as the 6/8-track proposal).

## Rationale

- The app runs in the XIP window (0x02000000..), and the user data area (0x93000..) also stays visible to XIP as plaintext via `fl_plain_window_init`.
  Code placed in the same location as the user slots can be executed as is.
- Engines are already abstracted by `engine_t` (name / page_title / edit[8] / presets / note_on / render / amp / desc / block / keys / done). `ENGINES[]` is append-only. A plugin is self-contained as "one entry in this table + constant data + code".
- Placement: 0xEA000–0xFC000 (72 KB, the SDK's USR area, unused by Felucca). One engine is 2–5 KB
  (ANALOG 2.3, LOFI 2.1, PHASE 1.6, FM6 5.2, GRAIN 4.9, DRUM 8.5), so 10 or more fit.
- For writing, it is enough to add `ENG_*` to SysEx, of the same form as the existing `SMP_BEGIN / SMP_WRITE / SMP_END`. Engines are installed from the editor's list.

## Design

| Item | Content |
| --- | --- |
| Package (`.feng`) | Header (magic, ABI version, engine name, required RAM, size, CRC) + linked image. Each is linked at a fixed address per slot, with no relocation. The editor picks the image that fits a free slot (the project builds images for all slots in CI) |
| ABI | The main firmware passes `felucca_api_t` (a version number + a function table: dsp helpers, tables such as `SINE`, `voice_amp`, `mulq15`, `clamp`…, and a read-only accessor for `track_t`) to the plugin's `init(api)`. The plugin returns an `engine_t *`. A different version is rejected. Today everything is a single TU with all functions static, so cutting this boundary is the bulk of the work |
| Call range | Within XIP (0x02000000..0x020FFFFF) is inside the 23-bit call range. Calls through function pointers use absolute addresses, so this is irrelevant |
| **RAM** | The biggest constraint. Engines that need only `voice_t.s[8]` / `ph[3]` are fine right away. For those with per-part static state (GRAIN 28 KB, PHYS 51 KB, DRUM 7 KB), the main firmware lends a "per-part engine pool". = making the engine state a union (the 6/8-track section of the research notes). The required RAM is written in the plugin's header, and anything exceeding it is not installed |
| CPU | Falls outside the net of `target_budget.py`. The plugin has a guard that watches the main firmware's `cpu_q8` and drops voices on overload. The host-measured instructions/sample is written in the package, and the editor warns |
| Safety | A broken plugin brings down the audio ISR. To the existing boot-loop guard (UBOOT after 2 failures), add "boot with the plugin that was active just before disabled on the next boot" (marked in .noinit) |
| Numbering and compatibility | Engine numbers 32–63 are reserved for plugins and mapped to slot k. Saved data that references a plugin that is not installed shows `NO ENGINE` and is silent (the same treatment as `NO PACK` for sample packs). Factory presets are inside the package |
| UI | The labels and enum names of `param_desc_t` are constants on the plugin side and can be used as pointers as is. Parameter icons are chosen by `icons.c` from the label name, so they are automatic |
| Testing | Build the same C on the host too, and put it into regress's golden / CPU checks. The ABI header is the contract |
| Toolchain | Users do not compile. Third parties can build with the JieLi toolchain + the ABI header (GPL) |

## Effect as Flash savings

If rarely used engines (SLICE 10 KB, WHEEL, TRIO, FORMANT, GRAIN, NOISE…) are removed from the base image and become "installed by those who want them", the base image becomes a further 20–30 KB lighter. Base image = core engines + loader.

## Order

1. Make the engine state a union (RAM: the common foundation for 6/8 tracks and plugins).
2. Cut out the ABI: gather the dsp helpers and tables into `felucca_api_t`, and run one existing engine (a light one such as LOFI) as "built in but via the API" to firm up the contract.
3. Loader + slot area + `ENG_*` protocol + safe mode.
4. The editor's list and CI package builds.
5. Move some of the built-in engines into packages.

## Out of scope

- Relocatable code (PIC) and a dynamic linker. Fixed per-slot linking is enough.
- Register access from plugins (pure DSP only, in line with the principle of confining it to hal/).
- Static allocation of RAM on the plugin side (borrow the main firmware's pool).
