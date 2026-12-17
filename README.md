# Sony A7S III (`ILCE-7SM3`, Ver. 5.01) Custom Feature Suite

Complete source code, build scripts, and hardened USB launchers ported and **100% binary-verified** directly against official **Sony ILCE-7SM3 Firmware Ver. 5.01** (`BODYDATA.DAT` SHA-256 `dbdd8b02ed81d6f0...`).

| Module | Directory | Mode | What it does |
|---|---|---|---|
| **Internal 4.2K CinemaDNG RAW (v3.4)** | `internal-raw/` | 100% RAM-only | Uncompressed 16-bit Linear 4.2K (`4288×2408`, 23.976 fps, zero-drop) directly to Slot-2 CFexpress Type A (`exFAT`/`FAT32` multi-clip `FX3POOL3`), dual-slot Red-REC auto-sync + Trash trigger, plus DaVinci Resolve DNG + 24-bit WAV unpacker |
| **Permanent Suite (`opengated`)** | `permanent-suite/` | Persistent (reversible) | Permanent 3:2 Open Gate (`3840×2560` 24/25/30p + S&Q 60p `1920×1280`) + in-camera 3:2 playback (`avdec8k`), 7-ratio anamorphic de-squeeze, custom boot splash, live false color / waveform / exposure / WB overlays, permanent hibernation-safe USB-C 3.0 SSD recording, and built-in DOOM launcher |
| **USB-C 3.0 SSD Recording** | `usb-ssd-standalone/` | 100% RAM-only | Standalone hibernation-safe USB-C 3.0 SSD recorder & probe |
| **Native DOOM on A7S III** | `doom/` | RAM-only or via `opengated` | Native ARM64 DOOM with hardware speaker audio & camera controls *(bring your own `DOOM1.WAD` — not included)* |
| **Exposure & WB Overlays** | `exposure-wb-overlays/` | LUTs + OSD tools | False-color / exposure / white-balance monitoring LUTs and OSD scope tools |
| **Fuji Film Simulation LUTs** | `fuji-luts/` | `.cube` LUTs | S-Log3 → Classic Chrome / Eterna / Provia / Velvia / Acros `.cube` generator and LUT pack |

> **Target & Safety**: Built strictly for **Sony ILCE-7SM3 (A7S III) Firmware Ver. 5.01** (every single one of the `1,237` Open Gate/Playback sites, `41` runtime guards, `109` Unicorn-emulated DRVPARAM stored records, CP-B `SyncRawOut`/`HDMI` addresses, `appFw.so` `sysmode`, `libObj.so` `InfraInput`/`GRM`, `libmpr.so` `s_recSequenceInfo` (`stride 0x1AC8`), and `libInfraMediaCommon.so` SCSI patches is verified bit-exact against official Ver. 5.01 binaries).
>
> **Important First-Run Note**: Because this port was verified offline against the official Ver. 5.01 firmware binaries and simulator (not yet hardware-run on a physical A7S III body), test the **100% RAM-only** modules (`internal-raw/`, `usb-ssd-standalone/`, `doom/`, and `permanent-suite/check_status.command`) first before running `permanent-suite/install_permanent.command`. On `install_permanent.command`, `installer.c` automatically executes a live read-only hardware `--self-check` of all subsystems and aborts with zero flash writes if anything mismatches.

## Verified ILCE-7SM3 Ver. 5.01 Offset Map

- `appFw.so` `native_mode()` (`sysmode`): `0x07f721f8`
- `libObj.so` `InfraInput::GetInstance()`: `0x002d0ea8` · `GRM` singleton: `0x002d1588`
- `libmpr.so` `s_recSequenceInfo`: `0x0037f270` (`mng[4]` base `+0x08`, stride `0x1AC8`, `slot_id` `+0x280`)
- `libInfraMediaConfig.so` `mp_infraIns`: `0x0001c498`
- `libInfraMediaCommon.so` `devinfo`: `0x00072540` / `0x0007252c` · `mcmn_drv_scsi_open`: `0x0003e558` · `"/dev/sda"`: `0x0004e4df`
- `cpapp-b.bin` `CP_HDMI_DBG_BASE`: `0x014a7349` · `CP_SSRW_DESC`: `0x011a3190` · `CP_SYNCRAW_META`: `0x01400840` · `CP_REC_08C0_L`: `0x00bcfff8` · `CP_DMM_G_UNITS`: `0x01422128` · `CP_OUTSZ_GUARD0`: `0x013ec2dc` · `CP_STORED_BASE`: `0x01fe0504`
- `av-cam.bin` `AVCAM_SENTINEL`: `0x00bf25e4` · `avdec8k` DMM `cinc→mov`: `0x002128fc`, `0x00212984`
- `nflasha15` `startBTCore.sh` (`503 B`) & `DeviceInfo.xml` (`517 B`): bit-identical to FX3 7.02

## Quick Start (macOS)

1. Double-click **`SETUP_MAC.command`** in the repository root (installs `pyusb`, `libusb-package`, `pycryptodomex` into `.venv` and runs all offline self-tests).
2. Connect your **A7S III (Ver. 5.01)** in **USB Mass Storage** mode and run any module's `.command` launcher.

## Rebuilding From Source (Optional)

```bash
.venv/bin/pip install ziglang
.venv/bin/python internal-raw/build_raw_rec.py
.venv/bin/python usb-ssd-standalone/build_usb_ssd_mount.py
.venv/bin/python doom/build_fx3_doom.py
A7S3_FW_ROOT=/path/to/a7s3_501/nflasha15_unpacked .venv/bin/python permanent-suite/build_deploy.py
```

## Credits

- USB transport & Open Gate foundation: [ArcaneLantern/fx3-open-gate-test](https://github.com/ArcaneLantern/fx3-open-gate-test)
- Sony PMCA protocol layer: [ma1co/Sony-PMCA-RE](https://github.com/ma1co/Sony-PMCA-RE)
- DOOM engine: [ozkl/doomgeneric](https://github.com/ozkl/doomgeneric) (GPL-2.0)
