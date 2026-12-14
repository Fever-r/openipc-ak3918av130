# OpenIPC for Anyka AK3918AV130 PTZ cameras

OpenIPC for the AK3918AV130 PTZ board family, verified on the Yoton WS03 and GNCC GP5W. It provides local RTSP and ONVIF streaming, a web control panel, Wi-Fi setup, PTZ and two-way audio. Check the board fingerprint below before installing: the model name alone is not enough.

[v1.0.1 hotfix](https://github.com/Fever-r/openipc-ak3918av130/releases/tag/v1.0.1) · [v1.0 first-flash assets](https://github.com/Fever-r/openipc-ak3918av130/releases/tag/v1.0) · [Report an issue](https://github.com/Fever-r/openipc-ak3918av130/issues)

## 1. Release identity

Both versions show `VERSION=-g214672c91` and `BOARD_NAME="AK3918AV130 PTZ"` in `/etc/os-release`. The v1.0.1 assets are the exact OTA-tested pair and show `BUILD_ID=local-av130-hotfix-untested`; use that field or the release checksums to distinguish them from v1.0. The internal `BOARD_ID=ws03` is unchanged for upgrade compatibility.

v1.0.1 corrects reset timing and the 7-second cancel boundary, verifies a real DHCP lease when applying Wi-Fi changes, bounds outage reboots without opening the setup hotspot, stores a derived Wi-Fi key instead of mirroring the original passphrase, and prevents the SD recorder from stopping an unrelated process when its old PID is reused.

## 2. Findings

The tested Yoton WS03 and GNCC GP5W share the same reference board. The compared factory flash dumps are byte-identical outside the per-unit settings area, including the bootloader, device tree, kernel, application and vendor drivers. Both follow the same boot path and use the same `product_type:1` pin map. The same v1.0 images run on both models without a GP5W-specific build.

### Verified on v1.0

| Model | Fitted sensors | Results |
|---|---|---|
| Yoton WS03 (two units) | SC3336 (`0xCC41`) and SC4336 / SC3B2AQ (`0xDC42`) | Both upgraded in place and retained their settings. Both RTSP streams ran during the three-camera soak. The fully assembled, IR-equipped unit made one clean night-to-day switch at dawn and held day mode without flapping. |
| GNCC GP5W (one unit) | SC3336 (`0xCC41`) | Fresh SPI-NOR flash and boot verified. Passes the same functional and auxiliary checks as the WS03: setup hotspot and portal, Wi-Fi, live streaming, PTZ, two-way audio, IR-cut and IR LEDs, reset button, settings kept across reboots, ONVIF controls and ONVIF device identity (`OpenIPC` / `AK3918AV130`, serial starting `AV130-`). Both RTSP streams ran during the soak. |

All three units ran v1.0 in a 12 h 15 min soak. The strict continuity checks did **not** pass: there were sub-stream timestamp gaps at day/night changes and encoder sequence gaps. The clean dawn switch on the IR-equipped WS03 did not exercise the retry rule because the first switch held. The other two units lacked an attached IR ring, so their dawn results are not representative of IR-lit twilight.

### Verified on v1.0.1

An in-place upgrade from v1.0 on one SC4336-equipped WS03 passed the boot and overlay checks and streamed on both RTSP paths. Twenty-two host suites passed. Fresh flashing, GP5W operation, physical reset timing and forced network-loss recovery on v1.0.1 have not been verified on hardware.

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

**From stock, use the [v1.0 flashing guide](FLASHING.md) and the v1.0 files, not v1.0.1.** This is destructive: match the board fingerprint and verify two independent full-flash backups before the first write. Once v1.0 works reliably, use the separate v1.0.1 upgrade guide below.

**Trusted or isolated LAN only. Never port-forward the camera or expose it directly to the Internet.** The setup hotspot is open and sends the root password and home Wi-Fi credentials over HTTP. Set up in a physically controlled location. The tap confirms a pending request; it does not encrypt the setup traffic or authenticate the browser.

## 6. Upgrading an earlier build

For a matching camera already running v1.0, use the [v1.0.1 OTA guide](UPGRADING-v1.0.1.md) and the matching release files. Do not erase the settings area for an in-place upgrade. The internal `ws03-*` names, `/etc/ws03.conf`, board ID and build platform string are unchanged.

## 7. Known limitations

- Each day/night switch can cause a short timestamp gap on the sub-stream (66–100 ms in the soak). Encoder sequence gaps were also logged.
- Long network send stalls can interrupt video delivery. In the soak, a stall over two seconds recovered without a client reconnect; this is not a guarantee that arbitrarily long stalls will recover.
- Upgraded units keep the old ONVIF manufacturer and model (`Yoton` / `WS03`) in their saved settings, even after a button factory reset. A fresh settings area uses `OpenIPC` / `AK3918AV130`. The hostname and network name stay `ws03-XXXX` by design, where `XXXX` is the last four hex digits of the MAC address.
- Stock rollback has been checked offline, not on hardware.
- The v1.0 Wi-Fi panel incorrectly says to hold reset for 8 seconds to reset settings. Follow the [reset button reference](FLASHING.md#reset-button-reference) instead.
- PTZ Home behaviour is unchanged in v1.0.1. Without a saved home position, an ONVIF Home request performs a full calibration sweep before attempting to center.
- The serial console presents a login prompt and uses the root password after setup. The setup portal hides both the current `AV130-Setup-XXXX` and older `WS03-Setup-XXXX` hotspot names from its Wi-Fi network list.

## 8. Source

`openipc-ak3918av130-v1.0-source.tar.gz` is the tracked OpenIPC firmware tree at `214672c91e86ad34d6002aed430a4f5cb74cd057`. It contains the board profile, build configuration and recipes, kernel patches, open sensor drivers, streamer, web panel, setup tools and tests, as well as the prebuilt components already tracked in the firmware tree. It does not include Git history or a separate bundle of fetched dependencies, and is not a self-contained offline build kit. One change from that commit: a private LAN address in a test fixture (`general/package/ws03-userland/tests/test_claim_handover.py`) was replaced with the documentation address `192.0.2.221`; it is not used by the image. The prebuilt AV130 kernel modules under `general/package/anyka-osdrv-ak3918av130/` are OpenIPC's own package files, carried as in the upstream tree.

The v1.0 image's notices refer to a `legal-info/` bundle and `SOURCE_OFFER.md` that were not included in the original release. See the [source and licence notices](THIRD_PARTY_NOTICES.md#1-how-to-obtain-the-corresponding-source) for what is actually available. The package README in the archive also predates the later owner-reported GP5W auxiliary checks above.

For v1.0.1, use `openipc-ak3918av130-v1.0.1-source.tar.gz` and `openipc-ak3918av130-v1.0.1-legal-info.tar.gz` from the release and check them with its `SHA256SUMS.txt`. The source archive contains the local hotfix tree based on `214672c91e86ad34d6002aed430a4f5cb74cd057`, without private Git history. Test-only fixture identifiers and paths were normalized before archiving; they do not change the firmware. The legal archive contains package sources, manifests, patches and configs, with external inputs and limitations described inside. See the [v1.0.1 build notes](BUILD-v1.0.1.md).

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
