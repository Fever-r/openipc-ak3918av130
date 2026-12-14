# Build inputs for the AV130 v1.0.1 hotfix

The v1.0.1 release preserves the exact image pair booted in the OTA smoke test, including its original local build stamp. The source archive is the hotfix snapshot based on `214672c91e86ad34d6002aed430a4f5cb74cd057`, with test fixtures normalized (content tree `65ba7dcb2ee533576ff3f72e0004a3e3a7d1cfcd`). These notes describe the build inputs; they do not claim an independently reproduced byte-identical image.

Verify the firmware source and legal-info archives against the v1.0.1 `SHA256SUMS.txt`. Start from the extracted firmware source directory on a Linux build host. The board configuration is `ak3918av130_ws03_lite` with Buildroot `2024.02.10`; current prerequisites are documented in the source tree's `README.md` and `Makefile`. The build needs its dependencies in the download cache or reachable at the pinned sources. The separate legal-info archive includes package sources and patches, effective Buildroot/Linux/BusyBox configs, and `legal-info/SOURCE_ACCESS.md` for external inputs.

```sh
out="$PWD/output"
export BUILD_PLATFORM=ak3918av130_lite_yoton-ws03
export BUILD_ID=local-av130-hotfix-untested
export GIT_HASH=214672c91 GIT_BRANCH=av130-v1.0.1-hotfix BUILD_SHA=hotfix-dirty
export SOURCE_DATE_EPOCH=1797188505
export CMAKE_POLICY_VERSION_MINIMUM=3.5
export HOST_CFLAGS="-O2 -std=gnu17"
make BOARD=ak3918av130_ws03_lite TARGET="$out" defconfig
make -C "$out" -j6 BR2_JLEVEL=6 BR2_LOCALVERSION=-g214672c91 \
  "KCPPFLAGS=-fmacro-prefix-map=$out/build/=../" all
make BOARD=ak3918av130_ws03_lite TARGET="$out" repack
```

Check the size of the resulting kernel against the board's `0x1c0000`-byte U-Boot read limit, not just the kernel partition size. Locally rebuilt images are not the tested release artifacts.
