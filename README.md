# AdrenoTurnipDriver_Rizz_FR

Mesa Turnip (Freedreno Vulkan) driver for **Adreno 710, 720, and 722** Android GPUs. Based on the **710 720 & 722** driver by **Vauzi-17** ([Vauzi-17/710](https://github.com/Vauzi-17/710)), modified by **Rizz-fr** with **Claude AI**.

## Tested release: `safe` (branch `sw-safe`)

| | |
|---|---|
| Mesa | commit `2cb8e8d37358242a068e7449ced9058890141538` (Mesa 27.0.0-devel) |
| Vulkan | 1.4.370 |
| Target GPU | Adreno 710 (tested). 720 and 722 are built but untested |
| Tested on | POCO X6 5G (garnet), Snapdragon 7s Gen 2 |
| Tested with | Stray and Luigi's Mansion (Peanuts Native), GTA 5 port by Xhyn |
| Not tested | GameHub, Winlator, other emulators, other devices |

**Warnings**

- This build forces the GPU to high clocks. Patch 17 uses mode `p2` (KGSL governor disabled, turbo forced). Power use and temperature can increase. Watch the temperature the first time you use it.
- No single root cause has been proven for every symptom. This driver is judged by the test results above, not by code analysis alone.
- If a game crashes, note the game name, the minute of the crash, and the Peanuts Native log.

## Patches in `sw-safe`

- **Enabled:** UBWC/gralloc (01, 14–16), performance variant `p2` (17), default env (20), Z/LRZ/BGRA (30–33, 37), sysmem-only rendering (36), per-GPU tuning (40, 50, 56), shader cache auto mode off (65).
- **Disabled:** synchronization and state optimizations (60–63), A8XX-only patches (06–09, 11–12, 18–19, 48, 51–54). A8XX patches are not used on Adreno 710. The synchronization patches are disabled because they were the main suspects for the crashes, but this was not isolated on its own.

Every patch has a header naming its source. Patches marked `From: Vauzi-17` come from the base driver.

## Install

1. Download the zip from **Releases**.
2. Extract it into your emulator's driver folder. For Peanuts Native, put it in `files/gpu_drivers/<folder_name>`, then select it in the launcher.
3. Optional: create `default_env.conf` in `/sdcard/Android/data/<package>/files/` to change `TU_*` variables. An example file is included in the release.

## Build

```bash
MESA_REF=2cb8e8d37358242a068e7449ced9058890141538 BUILD_VERSION=4.9 bash turnip_builder.sh
```

On GitHub Actions, run the *Build & Release (All Branches)* workflow with the same `mesa_ref` and set `extra_branches` to `sw-safe:safe`.

## Branches

| Branch | Contents | Status |
|---|---|---|
| `main` | Builder with patch 01 only | Universal, untested |
| `sw-2` | Vauzi's sw patches with A8XX patches disabled | Crashed in testing |
| `sw-safe` | `sw-2` with synchronization patches disabled | **Tested release** |

## Bug reports and discussion

Report bugs and discuss on Telegram: https://t.me/AdrenoTurnipDriver_Rizz_FR (DMs welcome).
Include the game name, device, minute of the crash, and the Peanuts Native log if you have one.

## Credits

- **Vauzi-17**: base 710 720 & 722 driver ([Vauzi-17/710](https://github.com/Vauzi-17/710)) and the patches marked `From: Vauzi-17`.
- **Rizz-fr + Claude AI**: modifications, Mesa pinning, workflow, and this README.
- **MaxsTechReview (Max Jividen)**: A8XX patches 06 and 09 (currently disabled for Adreno 710).
- **whitebelyash**, **Leb-Sun**, **Alex Sanz**, **Dhruv Mark Collins**, **Hugo223**, **StevenMX**: patches, research, and contributions from the base driver.
- **Mesa project**: source of Turnip (MIT license).

## License

This repository uses GPL-3.0. Mesa remains under the MIT license of the Mesa project.

## AI note

Some patches and scripts in this repository were written or revised with help from a language model (LLM). The results were tested on a device, but the project is still experimental and may cause errors or instability in games that have not been tested.
