# OpenIPC for Anyka AK3918AV130 PTZ Cameras

Local-only, cloud-free OpenIPC firmware for the **Anyka AK3918AV130 PTZ** reference board, verified on both the **Yoton WS03** and **GNCC GP5W**. Both models share identical hardware, flash layout, and GPIO pin mapping outside per-unit factory settings, so the same images run on both without model-specific builds.

> **Check your board fingerprint before flashing:** budget IP cameras frequently change internals without changing the retail model name.

[v1.0.1 Release (Latest)](https://github.com/Fever-r/openipc-ak3918av130/releases/tag/v1.0.1) · [v1.0 Release](https://github.com/Fever-r/openipc-ak3918av130/releases/tag/v1.0) · [Flashing Guide](FLASHING.md) · [OTA Upgrade Guide](UPGRADING-v1.0.1.md) · [Report an Issue](https://github.com/Fever-r/openipc-ak3918av130/issues)

---

## 1. Highlights & Control

- **Dual-stream 2K H.264 RTSP:** `2304×1296` @ 30 fps main stream (`rtsp://<ip>:554/`) + `640×360` @ 30 fps sub-stream (`rtsp://<ip>:554/sub`), with TCP send-stall recovery so brief Wi-Fi hiccups do not drop viewers.
- **Standard NVR & smart-home support:** ONVIF Media1/Media2, PTZ (8 presets), and Imaging (`http://<ip>:8000/onvif/device_service`), ready for Frigate, Home Assistant, Blue Iris, go2rtc, Scrypted, and VLC.
- **Full local API & root Linux:** Browser control panel, HTTP/JSON control endpoints (pan/tilt/presets, snapshots, night mode, audio, LEDs), and root SSH access with on-device CLIs (`ws03ctl`, `ws03-motor`, `ws03-audio`).
- **Two-way audio with DSP:** Speech bandpass, soft expander, and per-sensor notch filters tuned to remove board electrical hum.
- **Phone-friendly first-boot setup:** Broadcasts `AV130-Setup-XXXX` with captive portal setup and a physical reset-button tap to confirm ownership before services open.
- **Built-in OTA (`sysupgrade`):** Once flashed, future updates—or your own custom builds—can be installed over Wi-Fi without opening the camera.

**Current releases:** **v1.0.1 is a full standalone release:** flash [**v1.0.1**](https://github.com/Fever-r/openipc-ak3918av130/releases/tag/v1.0.1) directly from stock firmware using [FLASHING.md](FLASHING.md), or upgrade an existing v1.0 camera over Wi-Fi using [UPGRADING-v1.0.1.md](UPGRADING-v1.0.1.md) (v1.0.1 fixes the 7-second reset cancel boundary, Wi-Fi lease/outage recovery, derived Wi-Fi key storage, and SD recorder stop safety). In `/etc/os-release`, both versions report `VERSION=-g214672c91` and `BOARD_NAME="AK3918AV130 PTZ"` (`BOARD_ID=ws03` stays unchanged for upgrade compatibility); v1.0.1 is identified by `BUILD_ID=local-av130-hotfix-untested` or its release checksums.

---

## 2. Verified Hardware & Brick Risk

| Model | Verified Sensors | Confirmed Functionality |
|---|---|---|
| **Yoton WS03** | SC3336 (`0xCC41`), SC4336 / SC3B2AQ (`0xDC42`) | Dual-stream RTSP, ONVIF, PTZ, two-way audio, IR-cut/IR LED day-night switching, web panel, reset button, in-place OTA upgrades (including v1.0 → v1.0.1). |
| **GNCC GP5W** | SC3336 (`0xCC41`) | Fresh SPI-NOR flash & boot, `AV130-Setup-XXXX` hotspot & captive portal, Wi-Fi, dual-stream RTSP, PTZ, two-way audio, IR-cut/IR LEDs, reset button, reboot persistence, ONVIF controls & `OpenIPC / AK3918AV130` identity (`AV130-` serial). |

### Brick Risk & Recovery

- **Very low hard-brick risk:** The vendor bootloader (`0x0–0x3FFFF`), its environment (`0x3C000`), and the stock DTB (`0x40000–0x4FFFF`) are **never written** and remain mounted read-only (`ro`) in Linux. `saveenv` is never used. Zero cameras were bricked during development and testing.
- **Recoverable soft-bricks:** Power loss mid-flash or a bad custom OTA image leaves the OS unbootable, but U-Boot remains intact—you can re-flash or restore your verified 8 MB stock backup over 3.3 V UART. Bad Wi-Fi or settings can be cleared using the physical reset button.
- **AI-assisted flashing:** Using a coding/terminal agent to verify checksums and check every U-Boot CRC32 removes copy-paste hex typos, provided it strictly obeys the hard safety rules in [FLASHING.md](FLASHING.md).

---

## 3. Is my camera the same board?

Read these values from the stock 3.3 V serial boot log (`115200 8N1`) or a stock flash dump. **Every item must match:**

- **SoC:** Anyka AK3918AV
