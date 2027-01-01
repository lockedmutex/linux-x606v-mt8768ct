<!-- SPDX-License-Identifier: BSD-2-Clause -->
<!-- Copyright (c) 2026 lockedmutex -->

# Linux for the Lenovo TB-X606V

This is a Linux kernel port for the Lenovo Tab M10 FHD Plus (TB-X606V),
which uses the MediaTek MT8768CT. It lets the tablet run as a headless
Linux server. The [Alpine Linux port](https://github.com/lockedmutex/alpine-linux-x606v)
provides CI builds, matching modules, and instructions for signing an
image and booting or recovering the device.

## What works

The v0.4.0 source release builds Linux `7.3.11-lockedmutex-v0.4.0`.
On the TB-X606V, it passed short tests for USB networking and SSH, Wi-Fi,
internal eMMC, microSD detection, and DRAM frequency scaling. All eight
CPU cores came online, and the charge limiter started. The port keeps
the VMODEM regulator enabled because switching it off caused DRAM
frequency changes to time out.

Keep `maxcpus=4 clk_ignore_unused` on the boot command line. Alpine brings
the other four cores online after boot. Removing `clk_ignore_unused`
can prevent booting; the clock dependency is still under investigation.
Long-duration power testing, microSD hotplug, and charging and thermal
edge cases need more testing. The screen, touch, audio, Bluetooth,
cameras and cellular modem are outside the current headless scope.

## Source layout

- `arch/arm64/boot/dts/mediatek/mt6765-lenovo-tb-x606v.dts` describes the
  tablet's hardware, regulators and boot settings.
- `arch/arm64/configs/lenovo-tb-x606v-server.config` adds the tablet's
  settings on top of `rabbit_r1_defconfig`.
- `drivers/` contains the kernel drivers. Changes for this device cover
  MediaTek clocks, storage, USB, charging and DRAM scaling. The patches
  are in Git history rather than a separate patch directory.

The tree builds on the [MT6765 Rabbit R1 kernel fork](https://github.com/TMartinPPC/android-kernel-mt6765-rabbitr1/tree/achilles6)
and merges updates from Linux stable.

## Building

Use the [Alpine build guide](https://github.com/lockedmutex/alpine-linux-x606v/blob/main/docs/build.md)
for CI outputs, dependencies and boot image packaging. For a source build,
use Clang and LLD 23.1.8, plus the standard kernel build dependencies,
including pahole 1.31 or newer for BTF.

```sh
make O=../out-x606v ARCH=arm64 LLVM=1 LOCALVERSION= \
  rabbit_r1_defconfig lenovo-tb-x606v-server.config
make O=../out-x606v ARCH=arm64 LLVM=1 LOCALVERSION= \
  KCFLAGS=-mtune=cortex-a53 Image.gz dtbs modules
```

Install modules for the exact kernel release and keep a known-good
boot image and its modules for rollback.

## Contributing

Issues and patches are welcome. Include the exact tablet model, kernel
version, a short description of what you tested and relevant logs with
device identifiers removed. Sign off commits with `git commit -s`.
Keep firmware, keys and generated images out of the source tree.
Kernel and device-tree licensing follows the SPDX identifiers in each
file; this README and the tablet config fragment are BSD-2-Clause.
