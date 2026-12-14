# Flashing Guide: Stock Firmware → OpenIPC v1.0.1 (AK3918AV130 PTZ)

This procedure replaces the vendor kernel, root filesystem and settings partition over a 3.3 V serial console using a microSD card. The vendor bootloader is never modified. Read every step before starting, and first check that your camera matches the board fingerprint in [README §3](README.md#3-is-my-camera-the-same-board).

---

## 1. What you need

### Hardware

| Item | Requirement / notes |
|---|---|
| **Compatible camera** | A verified AK3918AV130 PTZ board (check the fingerprint in the README first) |
| **Camera's own power supply** | Always power the camera from its own USB/DC adapter — **never** from the USB-serial adapter |
| **3.3 V USB-to-serial (UART) adapter** | Strictly **3.3 V logic** (CH340, CP2102, FT232 or PL2303). **A 5 V adapter can damage the SoC.** |
| **microSD card + PC card reader** | Dedicated card formatted **FAT32 (MBR)**. Cards over 32 GB often default to exFAT and must be reformatted to FAT32. |
| **A way to reach 4 PCB pads** | The UART pads are **1.27 mm pitch**: fine-tip soldering iron + flux + thin wire, or a 1.27 mm pogo-pin clip |
| **Multimeter** *(optional)* | Recommended to check GND continuity and confirm 3.3 V before connecting the adapter |

### Software (by OS)

You need a **serial terminal** (`115200 8N1`), a **SHA-256 / CRC32 checker** (Python 3 works on every OS) and a **FAT32 (MBR) formatter**:

| OS | Serial terminal (`115200 8N1`) | Verify checksums | Format SD as FAT32 (MBR) |
|---|---|---|---|
| **Linux** | `picocom -b 115200 /dev/ttyUSB0` *(quit: `Ctrl-A`, then `Ctrl-X`)*; add your user to `dialout` (`sudo usermod -aG dialout "$USER"`, then log in again) | `sha256sum -c SHA256SUMS.txt` + `python3` | `sudo mkfs.vfat -F 32 /dev/sdX1` *(confirm the device with `lsblk` first)* |
| **macOS** | `screen /dev/cu.usbserial-XXXX 115200` *(quit: `Ctrl-A`, then `K`)* or `picocom` | `shasum -a 256 -c SHA256SUMS.txt` + `python3` | `diskutil eraseDisk FAT32 AV130 MBR /dev/diskN` *(confirm with `diskutil list` first)* |
| **Windows** | **PuTTY** (Connection type `Serial`, `COMx`, speed `115200`; find `COMx` in Device Manager or PowerShell `Get-PnpDevice -Class Ports`) | `certutil -hashfile <file> SHA256` + Python 3 | Disk Management / PowerShell `Format-Volume -FileSystem FAT32` *(use Rufus or similar for cards larger than 32 GB)* |

*Optional:* an AI coding/terminal agent can verify files and check every CRC32 you paste back, which removes copy-paste hex typos — as long as it strictly follows the hard rules below instead of improvising.

---

## 2. Hard safety rules (humans and AI agents)

1. **Never write or erase below `0x50000`.** `0x000000–0x03FFFF` holds U-Boot and its environment (at `0x3C000`); `0x040000–0x04FFFF` holds the factory DTB. If `0x000000–0x03FFFF` is damaged, recovery requires desoldering the SPI chip for an external 3.3 V programmer (an in-circuit clip back-powers the board and is not supported).
2. **Never run `saveenv`** (and never persist a `setenv`).
3. **Never place `akv130Lall.bin`, `akv130Lsd.bin` or `akv130Lota.bin` on the SD card.** The vendor U-Boot treats those file names as signed auto-updaters.
4. **Keep U-Boot RAM buffers inside `0x80008000–0x83000000` and clear of `0x81F00000–0x82000000`** (U-Boot stack).
5. **Run one U-Boot command at a time and check every size and CRC32 before moving on.** If anything mismatches or behaves unexpectedly, **stop** — do not improvise. If an `sf update` has already started, stay at `=>` and run **Step 8 (rollback to stock)**.

### Flash partition layout (8 MiB SPI NOR)

| Offset | End | Size | Partition | Written by the first flash? |
|---|---|---|---|---|
| `0x000000` | `0x03FFFF` | 256 KiB | `boot` (`ro`) | **Never** (vendor U-Boot + environment at `0x3C000`) |
| `0x040000` | `0x04FFFF` | 64 KiB | `dtb` (`ro`) | **Never** |
| `0x050000` | `0x24FFFF` | 2048 KiB | `kernel` | `uImage.ak3918av130` (U-Boot reads up to `0x1C0000` / 1,835,008 B) |
| `0x250000` | `0x74FFFF` | 5120 KiB | `rootfs` | `rootfs.squashfs.ak3918av130` |
| `0x750000` | `0x7FFFFF` | 704 KiB | `rootfs_data` | Erased (`0xB0000` B) so OpenIPC creates a clean JFFS2 overlay |

---

## 3. Step-by-step first flash

### Step 1 — Download and verify the release files

Download `uImage.ak3918av130`, `rootfs.squashfs.ak3918av130` and `SHA256SUMS.txt` from the [v1.0.1 release](https://github.com/Fever-r/openipc-ak3918av130/releases/tag/v1.0.1) into one folder and verify them before touching the camera:

```sh
# Linux
sha256sum -c --ignore-missing SHA256SUMS.txt

# macOS
shasum -a 256 -c --ignore-missing SHA256SUMS.txt
```

*(On Windows, run `certutil -hashfile <file> SHA256` on each binary and compare with `SHA256SUMS.txt`.)*

**Check:** both `uImage.ak3918av130` and `rootfs.squashfs.ak3918av130` report `OK` and match the hashes in Step 5.

### Step 2 — Connect the 3.3 V UART adapter

Open the camera and locate the four 1.27 mm UART pads (**VCC, TXD, RXD, GND**). Keep the camera **unplugged** while connecting wires:

| USB-serial adapter pin | Camera board pad | Notes |
|---|---|---|
| **GND** | **GND** | Required common ground |
| **TXD** | **RXD** | Crossed: adapter transmits → camera receives |
| **RXD** | **TXD** | Crossed: camera transmits → adapter receives |
| **VCC** | **Leave unconnected** | The camera uses its own power supply; connecting VCC can back-power the board |

Make sure the adapter's voltage jumper/switch is set to **3.3 V**, open the serial terminal at **`115200 8N1`** (no hardware flow control) and power on the camera.

**Check:** readable stock boot text scrolls in the terminal. *(Nothing or garbled characters: see Troubleshooting before continuing.)*

### Step 3 — Prepare the SD card and catch the U-Boot prompt (`=>`)

1. Format the microSD card as **FAT32 (MBR)** and leave it empty. Eject/unmount it cleanly.
2. **Power off the camera and insert the card before powering back on.** On the tested units, U-Boot did not detect a card inserted after boot (`mmc rescan` reported `MMC: no card present`).
3. Power on while pressing **`Ctrl-C`** repeatedly in the serial terminal to stop autoboot. *(Some vendor U-Boot builds ask for a console password at the autoboot interrupt; this guide does not publish it.)*

**Check:** you are at the U-Boot `=>` prompt, and your stock boot log matches every item of the README fingerprint.

### Step 4 — Make a double-read full 8 MiB stock backup

Read the whole 8 MiB flash twice into two RAM buffers, compare them, write two copies to the card, and read both back. Type one line at a time:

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

**Check:**

* `sf probe 0` reports an 8 MiB SPI NOR chip (both tested units: `ZB25VQ64`, 4 KiB erase).
* Both `crc32` pairs print the **same** 8-hex value (write it down).
* Both `cmp.b` lines report `Total of 8388608 byte(s) were the same`.

Power off the camera, move the card to the PC and check both files:

```sh
python3 -c "import zlib,sys,hashlib;d=open(sys.argv[1],'rb').read();print(len(d),'%08x'%zlib.crc32(d),hashlib.sha256(d).hexdigest())" backup_a.bin
python3 -c "import zlib,sys,hashlib;d=open(sys.argv[1],'rb').read();print(len(d),'%08x'%zlib.crc32(d),hashlib.sha256(d).hexdigest())" backup_b.bin
```

Both files must be **`8388608` bytes**, have identical SHA-256 digests and match the `crc32` U-Boot printed. **Copy the backup to two safe places off the card**, and keep `backup_a.bin` on the card during flashing so the rollback is immediately available. **Never share your backup**: it holds your unit's own settings and device identity.

### Step 5 — Stage the v1.0.1 files on the SD card

Copy the two release binaries to the **root** of the FAT32 card under these exact names:

| SD card file name | Release asset | Size (bytes) | Hex length | Expected CRC32 | Expected SHA-256 |
|---|---|---|---|---|---|
| `v101_uImage.bin` | `uImage.ak3918av130` | `1700576` | `0x19f2e0` | `de4be7ed` | `e254eebd4a707e38190b9c7ccdb0bd3d85f2b7aa77a9f6f49bd988fa342bf6ef` |
| `v101_rootfs.bin` | `rootfs.squashfs.ak3918av130` | `4263936` | `0x411000` | `19a76587` | `2db6b048897fe27a6c0eb0f1f997e9377a30be0983c990ec529169a5c1885bb3` |

Check the card root before unmounting:

* **No** `akv130Lall.bin`, `akv130Lsd.bin` or `akv130Lota.bin` on the card.
* **No** `ws03wifi.conf` on the card (if present, the camera imports it at boot and skips the setup hotspot).

Verify both files directly on the mounted card, then unmount/eject cleanly:

```sh
python3 -c "import zlib,sys,hashlib;d=open(sys.argv[1],'rb').read();print(len(d),hex(len(d)),'%08x'%zlib.crc32(d),hashlib.sha256(d).hexdigest())" /path/to/sd/v101_uImage.bin
python3 -c "import zlib,sys,hashlib;d=open(sys.argv[1],'rb').read();print(len(d),hex(len(d)),'%08x'%zlib.crc32(d),hashlib.sha256(d).hexdigest())" /path/to/sd/v101_rootfs.bin
```

**Check:** length, hex length, CRC32 and SHA-256 of both files on the card match the table exactly.

### Step 6 — Write the kernel, write the rootfs and erase the vendor settings

Insert the card while the camera is powered off, power on and catch the `=>` prompt (`Ctrl-C`).

The flash is untouched until the first `sf update`. Run **one line at a time** and stop on any mismatch:

```text
fatload mmc 0:1 0x80008000 v101_uImage.bin
crc32 0x80008000 0x19f2e0
sf probe 0
sf update 0x80008000 0x50000 0x19f2e0
sf read 0x82000000 0x50000 0x19f2e0
crc32 0x82000000 0x19f2e0
fatload mmc 0:1 0x80500000 v101_rootfs.bin
crc32 0x80500000 0x411000
sf update 0x80500000 0x250000 0x411000
sf read 0x82000000 0x250000 0x411000
crc32 0x82000000 0x411000
sf erase 0x750000 0xb0000
sf read 0x82000000 0x750000 0xb0000
crc32 0x82000000 0xb0000
```

**Check (every item must pass before the next write):**

* The kernel `fatload` reads **`1700576` bytes**; both kernel `crc32` lines print **`de4be7ed`**.
* `sf probe 0` reports the 8 MiB SPI NOR.
* The rootfs `fatload` reads **`4263936` bytes**; both rootfs `crc32` lines print **`19a76587`**.
* Each `sf update` reports written + skipped equal to the file size (`1700576`, then `4263936`), and every `sf read` prints `Read: OK`.
* **Settings erase (mandatory when coming from the stock firmware; run only after both readbacks pass):** `sf erase 0x750000 0xb0000` prints **`SF: 720896 bytes @ 0x750000 Erased: OK`**, and the final `crc32` prints **`0cf480d7`** (all `0xFF`, blank). This stops OpenIPC from adopting the vendor settings filesystem that starts at `0x7A0000`.

*If any check fails after the first `sf update`, **do not boot**. Stay at `=>` and go straight to Step 8 (rollback to stock).*

### Step 7 — First boot, setup and the reset button

**Use a trusted or isolated LAN. Do not port-forward the camera.** During setup the hotspot is open and both the root password and Wi-Fi credentials travel over unencrypted HTTP. Set up in a physically controlled location. After setup the web panel, RTSP and ONVIF still use unencrypted transports.

Boot into OpenIPC:

```text
run boot_normal
```

*(Or power-cycle the camera.)*

1. **Wait about 30–45 seconds.** The serial console shows the sensor driver loading (`sensor_sc3336` or `sensor_sc4336`) and then `openipc-ak3918av130 login:`.
2. On your phone, join the open Wi-Fi hotspot **`AV130-Setup-XXXX`** (`XXXX` = last 4 hex digits of the camera's MAC address).
3. The phone should open the sign-in sheet by itself (or browse to `http://192.168.4.1/`). Set your **root password**, choose your **home Wi-Fi network**, and submit.
4. After **your own setup page** confirms submission and asks you to tap, give the camera's **reset button a short press (under 3 seconds)**. Do not tap on the chime alone: the tap confirms whichever request is pending.
5. Wait for the camera to join your home Wi-Fi. The same root password unlocks the web panel (`http://<camera-ip>/`), SSH (`root@<camera-ip>`), the serial console, RTSP (`rtsp://<camera-ip>:554/` and `/sub`) and ONVIF (`http://<camera-ip>:8000/onvif/device_service`). Before claim, the web listener serves setup, not the normal panel; RTSP and ONVIF stay off. SSH starts but refuses an empty password.

**Check:** you can open the web panel or play `rtsp://<camera-ip>:554/` with credentials entered in your client, and `cat /etc/os-release` over SSH or serial shows `VERSION=-g214672c91`, `BOARD_NAME="AK3918AV130 PTZ"`, and `BUILD_ID=local-av130-hotfix-untested`.

If you change root's password with `passwd` over SSH or serial, run `/usr/sbin/openipc-claim --sync-onvif` interactively as root. Enter the new password at the prompt, not on the command line, then check ONVIF again with the new credential.

#### Reset button reference

| Hold time | Action |
|---|---|
| **Short press (under 3 s)** | Confirms a pending setup claim when your own page asks |
| **3 s to under 5 s** | Reboots the camera, keeping saved Wi-Fi and settings |
| **5 s to under 7 s** | Factory + network reset (clears the password and Wi-Fi; the next boot returns to `AV130-Setup-XXXX`) |
| **After the falling cancellation chime (around 7 s)** | Release to cancel; do not release right at 7 s |

**v1.0-only warning (fixed in v1.0.1):** In v1.0, an 8-second hold does not reset the camera, despite the Wi-Fi panel's advice. To reset, release after the rising reset chime and before the falling cancellation chime. To cancel, keep holding until the falling cancellation chime, then release.

### Step 8 — Rollback to stock (emergency restore)

Restores `0x50000–0x7FFFFF` (vendor kernel, root filesystem, app and your original settings) from `backup_a.bin` without touching U-Boot or the stock DTB. *(Designed and checked offline; not yet run on a camera.)*

**Before writing:** use this camera's own verified backup from Step 4. On the PC, check it is exactly 8,388,608 bytes, match its SHA-256 to your verified backup, and compute the CRC32 of the restore range:

```sh
python3 -c "import zlib,sys;d=open(sys.argv[1],'rb').read();print('%08x'%zlib.crc32(d[0x50000:0x800000]))" backup_a.bin
```

At the U-Boot prompt, run the pre-write checks one at a time:

```text
fatload mmc 0:1 0x80008000 backup_a.bin
crc32 0x80008000 0x800000
sf probe 0
```

**Stop before writing unless all three pass:** `fatload` reports exactly **8,388,608 bytes** loaded, the CRC32 matches the **full-backup** value from Step 4, and `sf probe` reports the expected **8 MiB SPI NOR** with **4 KiB erase sectors**.

Only then, write and read back one command at a time:

```text
sf update 0x80058000 0x50000 0x7b0000
sf read 0x80808000 0x50000 0x7b0000
crc32 0x80808000 0x7b0000
```

**Check:** written plus skipped bytes equal **8,060,928**, `sf read` succeeds, and the final CRC32 matches the restore-range CRC calculated on the PC above. If any check fails, stay at the U-Boot prompt and do not boot.

---

## 4. Quick troubleshooting

* **No text on the serial console:** check 3.3 V logic, `115200 8N1`, TXD/RXD crossed, common GND connected, VCC disconnected, and the camera's own power supply plugged in.
* **Garbled characters:** wrong baud rate (must be `115200`), missing GND wire or wrong logic voltage.
* **`MMC: no card present` in U-Boot:** power off, re-seat the FAT32 (MBR) card, power on again and catch `=>`.
* **Missed `=>` and the stock firmware booted:** nothing was written; power-cycle and press `Ctrl-C` earlier.
* **CRC32 mismatch before any `sf update`:** the flash is untouched. Move the card back to the PC, re-copy and re-hash the file, and retry the `fatload`.
