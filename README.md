# OpenIPC for Anyka AK3918AV130 PTZ cameras — v1.0

OpenIPC for the AK3918AV130 PTZ board family, verified on the Yoton WS03 and GNCC GP5W. It provides local RTSP and ONVIF streaming, a web control panel, Wi-Fi setup, PTZ and two-way audio. Check the board fingerprint below before installing: the model name alone is not enough.

[Download v1.0](https://github.com/Fever-r/openipc-ak3918av130/releases/tag/v1.0) · [Report an issue](https://github.com/Fever-r/openipc-ak3918av130/issues)

## 1. Release identity

The firmware identifies itself in `/etc/os-release` as `VERSION=-g214672c91` and `BOARD_NAME="AK3918AV130 PTZ"`. The internal `BOARD_ID=ws03` is unchanged for upgrade compatibility. After an unsuccessful move into day mode, a dawn retry now requires both colour and exposure evidence for three minutes.

## 2. Findings

The tested Yoton WS03 and GNCC GP5W share the same reference board. The compared factory flash dumps are byte-identical outside the per-unit settings area, including the bootloader, device tree, kernel, application and vendor drivers. Both follow the same boot path and use the same `product_type:1` pin map. The same v1.0 images run on both models without a GP5W-specific build.

### Verified on v1.0

| Model | Fitted sensors | Results |
|---|---|---|
| Yoton WS03 (two units) | SC3336 (`0xCC41`) and SC4336 / SC3B2AQ (`0xDC42`) | Both upgraded in place and retained their settings. Both RTSP streams ran during the three-camera soak. The fully assembled, IR-equipped unit made one clean night-to-day switch at dawn and held day mode without flapping. |
| GNCC GP5W (one unit) | SC3336 (`0xCC41`) | Fresh SPI-NOR flash and boot verified. The owner confirmed the setup hotspot and portal, Wi-Fi, live streaming, PTZ, two-way audio, ONVIF controls, and ONVIF device identity (`OpenIPC` / `AK3918AV130`, serial starting `AV130-`). Both RTSP streams ran during the soak. |

All three units ran v1.0 in a 12 h 15 min soak. The strict continuity checks did **not** pass: there were sub-stream timestamp gaps at day/night changes and encoder sequence gaps. The clean dawn switch on the IR-equipped WS03 did not exercise the retry rule because the first switch held. The other two units lacked an attached IR ring, so their dawn results are not representative of IR-lit twilight.

## 3. Is my camera the same board?

Read the fingerprint values from the stock boot log over the 3.3 V serial console, 115200 8N1, or from the stock firmware. All of the following must match:

- SoC Anyka AK3918AV130.
- 64 MB RAM.
- 8 MB SPI NOR (reference chip: ZB25VQ64, 4 KiB erase) with the vendor layout U-Boot 0x0-0x3ffff, U-Boot environment at 0x3c000, device tree 0x40000-0x4ffff, kernel from 0x50000.
- Wi-Fi is an AltoBeam ATBM6132 on USB, ID 007a:6162.
- Image sensor on I2C address 0x30 answering chip id 0xCC41 (SC3336) or 0xDC42 (SC4336/SC3B2AQ).
- MIPI 2-lane.
- The stock app prints `product_type:1` and `ptz product type 0`.
- 15-pin GPIO map: IR-cut 17 and 18 (pulse pair), IR LEDs 56, speaker amplifier 67, status LEDs 68 and 69, reset button 70 (input), two 4-phase PTZ stepper motors on GPIO 24, 25, 26, 27, 50, 58, 65 and 66.

A camera that differs in any item is not supported by this release. Product types 2/3 in the vendor code swap the IR-cut pins.

## 4. Sensors and stock inventory

| Sensor | Chip id | In stock firmware | This release |
|---|---|---|---|
| SC3336 | 0xCC41 | WS03 and GP5W (driver and tuning byte-identical in both stock firmwares) | Supported (open GPL-2.0 driver). |
| SC4336 / SC3B2AQ | 0xDC42 | Both (stock calls it sc3b2aq; it is the SC4336) | Supported (open GPL-2.0 driver). |

Not supported in this release (found in the stock firmware bundles, static inventory): WS03 stock ships 7 sensor drivers and 13 ISP tuning files. GP5W stock ships 9 drivers and 15 tuning files, adding SC2A4F and SC1B3AQ. Other stock-bundled sensors: H63P, F37P, F28P, F26A, SC3332, SC2A4F (GP5W only), SC1B3AQ (GP5W only). SC2337P is referenced only. SC1B5AK and SC2B3AK are handled in the stock firmware by crop modes of its SC3336 driver; this release does not support them. No trace of sc2336, sc3336p, sc4336p or sc3338 in either stock firmware.

Note: the image also contains OpenIPC's generic AV130 package sensor modules (GC1084, GC2063, GC20C3, GC3003, SC3332; a GC2053 is driven by the GC2063 module). OpenIPC's own loader picks one of those when the detected sensor has one of those names, before this release's board hook runs. None of them is tested on these boards.

Any other sensor: the boot log prints `unsupported image sensor '<name>' ... supports SC3336 (chip id 0xcc41) and SC4336/SC3B2AQ (chip id 0xdc42) only` and video stays off. Report the name and the boot log on the [issue tracker](https://github.com/Fever-r/openipc-ak3918av130/issues).

## 5. First flash

**Full step-by-step guide (tools per OS, UART wiring, backup, flash, first boot, rollback, troubleshooting): [FLASHING.md](FLASHING.md).**

This procedure is destructive. Read it all first.

Prerequisites: a 3.3 V USB-serial adapter on the board's UART, a FAT32 microSD card, a PC.

Rules that apply throughout:

- Never write anything below 0x50000 (bootloader, its environment, device tree).
- Never run `saveenv`.
- Never put files named akv130Lall.bin, akv130Lsd.bin or akv130Lota.bin on the card. They trigger the vendor's own updater.

Insert the FAT32 card before you power the camera on: on the units tested, U-Boot did not see a card inserted later (`mmc rescan` reported no card). Stop autoboot at the U-Boot `=>` prompt. Some units' vendor U-Boot asks for a password; this guide does not publish it.

### 5a. Backup

Make a double-read backup of the whole 8 MB flash with two independent reads, compare them on the camera, save twice to the card, re-load and re-compare, then check on the PC.

```text
sf probe 0
sf read 0x80008000 0x0 0x800000
sf read 0x80808000 0x0 0x800000
crc32 0x80008000 0x800000
crc32 0x80808000 0x800000
cmp.b 0x80008000 0x80808000 0x800000
fatwrite mmc 0:1 0x80008000 backup_a.bin 0x800000
fatwrite mmc 0:1 0x80808000 backup_b.bin 0x800000
fatload mmc 0:1 0x80008000 backup_a.bin
fatload mmc 0:1 0x80808000 backup_b.bin
crc32 0x80008000 0x800000
crc32 0x80808000 0x800000
cmp.b 0x80008000 0x80808000 0x800000
```

Both CRC32 values must be equal. Write the value down. The compare must report all 8388608 bytes identical.

On the PC: both files must be 8388608 bytes, have identical SHA-256, and have CRC32 equal to the noted value. Keep two copies off the card. The backup holds your unit's own settings and identity. Never share it.

### 5b. Release files on the card

Copy the two flash files of the release to the root of the card under these names:

| Card file | Release file | Bytes | Hex length | CRC32 | SHA-256 |
|---|---|---:|---|---|---|
| `rc1_flash_uImage.bin` | `uImage.ak3918av130` | 1700832 | `0x19f3e0` | `efcb6e70` | `6ade95c28c24f1c51a86187b406aa0d7fe5334b55a048eb8f16bd7a2aeaa957a` |
| `rc1_flash_rootfs.bin` | `rootfs.squashfs.ak3918av130` | 4263936 | `0x411000` | `feb89725` | `32850141d2e1c355968a4a3b1bd08dd2b57b53b49a8c650f06ac95d3bef06876` |

Check both on the PC before the card goes back into the camera:

```text
python3 -c "import zlib,sys,hashlib;d=open(sys.argv[1],'rb').read();print(len(d),hex(len(d)),'%08x'%zlib.crc32(d),hashlib.sha256(d).hexdigest())" rc1_flash_uImage.bin
python3 -c "import zlib,sys,hashlib;d=open(sys.argv[1],'rb').read();print(len(d),hex(len(d)),'%08x'%zlib.crc32(d),hashlib.sha256(d).hexdigest())" rc1_flash_rootfs.bin
```

### 5c. Write and verify

Stop at any mismatch. Flash is untouched until the first `sf update`.

```text
fatload mmc 0:1 0x80008000 rc1_flash_uImage.bin
crc32 0x80008000 0x19f3e0
sf probe 0
sf update 0x80008000 0x50000 0x19f3e0
sf read 0x82000000 0x50000 0x19f3e0
crc32 0x82000000 0x19f3e0
fatload mmc 0:1 0x80500000 rc1_flash_rootfs.bin
crc32 0x80500000 0x411000
sf update 0x80500000 0x250000 0x411000
sf read 0x82000000 0x250000 0x411000
crc32 0x82000000 0x411000
sf erase 0x750000 0xb0000
sf read 0x82000000 0x750000 0xb0000
crc32 0x82000000 0xb0000
```

What each check must show:

- `fatload` of the kernel reads 1700832 bytes; both kernel `crc32` lines print `efcb6e70`.
- `sf probe 0` reports an 8 MiB SPI NOR.
- Each `sf update` reports written plus skipped bytes equal to the file size (1700832, then 4263936).
- `fatload` of the rootfs reads 4263936 bytes; both rootfs `crc32` lines print `feb89725`.
- Every `sf read` says `Read: OK`.

The erase is mandatory on a unit coming from the vendor firmware, and only after both readbacks match. Expect `SF: 720896 bytes @ 0x750000 Erased: OK`. The final CRC32 must be 0cf480d7, which means blank.

If any check fails after the first `sf update`, do not boot. Stay at the `=>` prompt and run the rollback in 5e. The bootloader, its environment and the device tree are never written, so the rollback can be repeated.

The new firmware keeps its settings in 0x750000-0x7fffff (rootfs_data). On a vendor unit that range still holds the vendor's settings filesystem, which the new firmware would otherwise adopt.

Keep RAM buffers inside 0x80008000-0x83000000 and clear of 0x81f00000-0x82000000 (U-Boot stack).

### 5d. First boot

Run `run boot_normal` or power-cycle the camera. The camera raises a setup hotspot named `AV130-Setup-XXXX`, where XXXX is the last 4 hex digits of its MAC address. Join it from a phone, open the setup page, choose the root password and the home Wi-Fi, then tap the camera's button when the page asks for it. The same password is used for the web page, SSH, the serial console, RTSP and ONVIF. Until a password is set, the camera serves only the setup page: no RTSP, ONVIF or web panel.

### 5e. Rollback to stock

Rollback restores 0x50000-0x7fffff, including the vendor settings, from backup_a.bin. The bootloader is never written.

This rollback sequence is designed and checked offline but has not yet been run on a camera.

```text
fatload mmc 0:1 0x80008000 backup_a.bin
crc32 0x80008000 0x800000
sf probe 0
sf update 0x80058000 0x50000 0x7b0000
sf read 0x80808000 0x50000 0x7b0000
crc32 0x80808000 0x7b0000
```

The first CRC32 must equal your noted backup CRC. The last CRC32 must equal the CRC32 of bytes 0x50000-0x7fffff of your backup, computed on the PC:

```text
python3 -c "import zlib,sys;d=open(sys.argv[1],'rb').read();print('%08x'%zlib.crc32(d[0x50000:0x800000]))" backup_a.bin
```

## 6. Upgrading an earlier build

For cameras already running this port, use OpenIPC's `sysupgrade` with local `--kernel=` and `--rootfs=` files. Both WS03 test units upgraded to v1.0 this way. Do not erase the settings area for an in-place upgrade. The internal `ws03-*` names, `/etc/ws03.conf`, board ID and build platform string are unchanged.

## 7. Known limitations

- Each day/night switch can cause a short timestamp gap on the sub-stream (66–100 ms in the soak). Encoder sequence gaps were also logged.
- Long network send stalls can interrupt video delivery. In the soak, a stall over two seconds recovered without a client reconnect; this is not a guarantee that arbitrarily long stalls will recover.
- Upgraded units keep the old ONVIF manufacturer and model (`Yoton` / `WS03`) in their saved settings, even after a button factory reset. A fresh settings area uses `OpenIPC` / `AK3918AV130`. The hostname and network name stay `ws03-XXXX` by design, where `XXXX` is the last four hex digits of the MAC address.
- GP5W IR-cut, IR LED, reset button and settings persistence across a reboot have not been checked on v1.0. Stock rollback has been checked offline, not on hardware.
- The serial console presents a login prompt and uses the root password after setup. The setup portal hides both the current `AV130-Setup-XXXX` and older `WS03-Setup-XXXX` hotspot names from its Wi-Fi network list.

## 8. Source

`openipc-ak3918av130-v1.0-source.tar.gz` is the tracked OpenIPC firmware tree at `214672c91e86ad34d6002aed430a4f5cb74cd057`. It contains the board profile, build configuration and recipes, kernel patches, open sensor drivers, streamer, web panel, setup tools and tests, as well as the prebuilt components already tracked in the firmware tree. It does not include Git history or a separate bundle of fetched dependencies, and is not a self-contained offline build kit. One change from that commit: a private LAN address in a test fixture (`general/package/ws03-userland/tests/test_claim_handover.py`) was replaced with the documentation address `192.0.2.221`; it is not used by the image. The prebuilt AV130 kernel modules under `general/package/anyka-osdrv-ak3918av130/` are OpenIPC's own package files, carried as in the upstream tree; see THIRD_PARTY_NOTICES.md for their status. The image's `legal-info` and source-offer references are answered by this archive plus the pinned upstream links below.

| Component | Pinned source |
|---|---|
| OpenIPC firmware base | [`ac5c5723a5de8a4a926024e39031c86b80e9cc53`](https://github.com/OpenIPC/firmware/tree/ac5c5723a5de8a4a926024e39031c86b80e9cc53) |
| OpenIPC Linux | [`4e731eda0651a808ef324747c6942311a3bfca26`](https://github.com/OpenIPC/linux/tree/4e731eda0651a808ef324747c6942311a3bfca26) |
| onvif-simple-server | [`c2994f84e7816a22d37e415dfb065251a5942e62`](https://github.com/roleoroleo/onvif_simple_server/tree/c2994f84e7816a22d37e415dfb065251a5942e62) |
| atbm606x-openipc | [`81897066d589a3e3e00db07c2bb0f3e58aae192e`](https://github.com/OpenIPC/atbm_60xx/tree/81897066d589a3e3e00db07c2bb0f3e58aae192e) |
| Buildroot | [`2024.02.10`](https://github.com/buildroot/buildroot/tree/2024.02.10) |

From the extracted source directory on a Linux build host:

```sh
make BOARD=ak3918av130_ws03_lite
```

## 9. Credits and licences

The streamer builds on FluxAlchemist's `ak_rtsp`. The open userland is MIT-licensed and the two board sensor drivers are GPL-2.0. The firmware also uses prebuilt Anyka kernel modules from OpenIPC's AV130 package and SDK-derived ISP tuning files; it is not entirely open source. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md), [LICENSE](LICENSE), and [LICENSE.webui](LICENSE.webui). Notices are also installed at `/usr/share/licenses/` on the camera.

### Acknowledgements

This port stands on earlier reverse-engineering work by others. Thank you to:

- **[FluxAlchemist](https://github.com/FluxAlchemist/LSC_AK3918AV130_cam_custom_firmware)** — the open `ak_rtsp` streamer that drives the Anyka video drivers directly, which our streamer builds on, and the warning to write flash only from U-Boot, never from running Linux.
- **[berobloom](https://github.com/berobloom/LSC-1080p-Anyka-Decloud)** — the flashing lesson this guide's write rule comes from: use `sf update` rather than a large `sf erase` + `sf write`, and always `sf read` the range back right before checking its `crc32`.
- **The Thingino community, including aguaviva** ([discussion #1387](https://github.com/themactep/thingino-firmware/discussions/1387), [#1386](https://github.com/themactep/thingino-firmware/discussions/1386)) — the GP5 teardown, flash dump and vendor U-Boot console path on this board family.
- **dimerr and the [OpenIPC](https://github.com/OpenIPC/firmware) maintainers** — OpenIPC's initial AK3918AV130 target and the AV130 kernel and module packages this image builds on.
- **[roleoroleo](https://github.com/roleoroleo/onvif_simple_server)** — `onvif_simple_server`, the ONVIF and WS-Discovery service.
