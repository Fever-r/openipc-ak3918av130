# Upgrade an AV130 camera from v1.0 to v1.0.1

**This writes flash.** This OTA guide is for a camera matching the [board fingerprint](README.md#3-is-my-camera-the-same-board) and already running this project's **v1.0** firmware. Do not use it on stock firmware or another OpenIPC image. New installs from stock firmware should flash **v1.0.1 directly** using [FLASHING.md](FLASHING.md). v1.0.1 was verified by OTA on one SC4336-equipped WS03.

Before starting, have your own verified 8 MiB stock backup in two places off the camera, keep the verified v1.0 image pair available, and have a 3.3 V UART recovery path. Use stable power and a trusted LAN. Do not power-cycle while the updater is running. Do not wipe settings or run `saveenv`.

## 1. Download and stage the pair

Download `uImage.ak3918av130`, `rootfs.squashfs.ak3918av130`, and `SHA256SUMS.txt` from [v1.0.1 only](https://github.com/Fever-r/openipc-ak3918av130/releases/tag/v1.0.1). Check both image hashes on your PC against this table before transferring either:

| File | Bytes | SHA-256 |
|---|---:|---|
| `uImage.ak3918av130` | 1,700,576 | `e254eebd4a707e38190b9c7ccdb0bd3d85f2b7aa77a9f6f49bd988fa342bf6ef` |
| `rootfs.squashfs.ak3918av130` | 4,263,936 | `2db6b048897fe27a6c0eb0f1f997e9377a30be0983c990ec529169a5c1885bb3` |

For example, on Linux run `sha256sum -c --ignore-missing SHA256SUMS.txt` and require `OK` for **both** files. The checksum list also names the source assets.

From SSH, verify `/usr/lib/os-release` reports `BUILD_ID=local-20261213-214672c91`, `BOARD_ID=ws03` and `BUILD_PLATFORM=ak3918av130_lite_yoton-ws03`. Check `df -Pk /tmp` shows at least 6,084 KiB free and `grep '^MemAvailable:' /proc/meminfo` shows at least 9,370 KiB. Stop if either check fails.

Transfer the verified files to `/tmp` on the camera. For example, with OpenSSH on your PC, set `CAMERA` to the camera's LAN address and use:

```sh
ssh "root@$CAMERA" 'umask 077; set -C; cat > /tmp/uImage.ak3918av130' < uImage.ak3918av130
ssh "root@$CAMERA" 'umask 077; set -C; cat > /tmp/rootfs.squashfs.ak3918av130' < rootfs.squashfs.ak3918av130
```

Both transfers must succeed. If a destination already exists or a transfer fails, stop before attempting the update.

## 2. Verify on the camera and run the pinned updater

The block below is for the camera's **root SSH shell**. Failed checks stop the block before the flash write. It checks the installed v1.0 build, the board's flash layout and protected partitions, both staged hashes, the on-camera updater hash, and the space needed for handoff. `-z` keeps the pinned updater; `-f` bypasses the updater's normal checks, which is why the explicit checks are required. **Do not use those flags on another image pair.**

```sh
(
  set -eu
  v=/usr/lib/os-release
  grep -qxF 'BUILD_ID=local-20261213-214672c91' "$v"
  grep -qxF 'BOARD_ID=ws03' "$v"
  grep -qxF 'BUILD_PLATFORM=ak3918av130_lite_yoton-ws03' "$v"
  grep -Eq '(^| )root=/dev/mtdblock3( |$)' /proc/cmdline
  grep -q ' /overlay jffs2 ' /proc/mounts
  ! grep -qE ' /mnt/mmc[^ ]* ' /proc/mounts || exit 1
  awk '
    $1=="mtd0:" && $2=="00040000" && $4=="\"boot\"" { ++a }
    $1=="mtd1:" && $2=="00010000" && $4=="\"dtb\"" { ++b }
    $1=="mtd2:" && $2=="00200000" && $4=="\"kernel\"" { ++c }
    $1=="mtd3:" && $2=="00500000" && $4=="\"rootfs\"" { ++d }
    $1=="mtd4:" && $2=="000b0000" && $4=="\"rootfs_data\"" { ++e }
    END { exit !(a==1 && b==1 && c==1 && d==1 && e==1 && NR==6) }
  ' /proc/mtd
  test "$(cat /sys/class/mtd/mtd0/flags)" = 0x0
  test "$(cat /sys/class/mtd/mtd1/flags)" = 0x0
  test ! -e /tmp/sysupgrade.lock && test ! -L /tmp/sysupgrade.lock || exit 1
  test ! -e /tmp/ota-v1.0.1.out && test ! -L /tmp/ota-v1.0.1.out || exit 1
  test -f /etc/ws03.env && test ! -L /etc/ws03.env || exit 1
  test "$(wc -c < /etc/ws03.env)" -eq 4096
  test "$(readlink -f /usr/sbin/fw_setenv)" = /usr/sbin/fw_printenv
  awk '{ sub(/#.*/, ""); if (NF) { ++n; if (NF==3 && $1=="/etc/ws03.env" && $2=="0x0" && $3=="0x1000") ++ok } }
    END { exit !(n==1 && ok==1) }' /etc/fw_env.config
  printf '%s\n' \
    'e254eebd4a707e38190b9c7ccdb0bd3d85f2b7aa77a9f6f49bd988fa342bf6ef  /tmp/uImage.ak3918av130' \
    '2db6b048897fe27a6c0eb0f1f997e9377a30be0983c990ec529169a5c1885bb3  /tmp/rootfs.squashfs.ak3918av130' \
    '6a4fc71537e2e2f68c682315bd7126844b19c4ebb29bfd9bb1c28de9b6310f80  /usr/sbin/sysupgrade' \
    '3d9064419f406db6e6bd33bf9a3b69eaab54d4e6c959907c4927c16e30342280  /usr/sbin/fw_printenv' |
    sha256sum -c -
  /etc/init.d/S95ws03 stop
  /etc/init.d/S96onvifserver stop
  /etc/init.d/S85ws03httpd stop
  ! pidof ak_rtsp ws03-motor >/dev/null || exit 1
  sync
  awk '/^MemAvailable:/ { ok=($2>=3546) } END { exit !ok }' /proc/meminfo
  test ! -e /tmp/sysupgrade.lock && test ! -L /tmp/sysupgrade.lock || exit 1
  umask 077
  set -C
  nohup setsid /usr/sbin/sysupgrade -z -f \
    --kernel=/tmp/uImage.ak3918av130 \
    --rootfs=/tmp/rootfs.squashfs.ak3918av130 \
    </dev/null >/tmp/ota-v1.0.1.out 2>&1 &
)
```

If a gate fails after services are stopped, do not improvise or rerun. If the updater was launched, leave power connected while it finishes. SSH is expected to disconnect; on the test unit it returned in about two minutes.

## 3. Verify the reboot

Reconnect using the existing SSH host key. Run `grep -E '^(VERSION|BUILD_ID)=' /usr/lib/os-release`: `VERSION` stays `-g214672c91`; a successful v1.0.1 upgrade shows `BUILD_ID=local-av130-hotfix-untested`. That is the original label of the exact OTA-tested image pair. Check the web panel and both authenticated RTSP streams (`/` and `/sub`). The overlay and login settings should be unchanged.

If the camera does not return, do not repeat an unconfirmed OTA. Use the UART recovery path and your verified backup; stock rollback in the v1.0 guide was checked offline, not on hardware.
