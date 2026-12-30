# linux-x606v-mt8768ct

Linux `7.3.5` kernel tree for the **Lenovo Tab M10 FHD Plus (TB-X606V / `achilles6_row_call`)** powered by the MediaTek **MT8768CT** (MT6765 family, 2 GiB RAM, 32 GiB eMMC), configured for headless server operation.

- **Maintainer:** `lockedmutex`
- **Planned release:** `v0.1.0` *(not yet tagged; rebranded build pending hardware validation)*
- **Target kernel release string:** `7.3.5-x606v-lockedmutex-v0.1.0`
- **License:** GNU General Public License v2 (`COPYING` and `LICENSES/`); Device Tree file is dual-licensed `(GPL-2.0-only OR MIT)`. All original Linux, upstream fork, and contributor copyrights and authorship remain intact.

> [!WARNING]
> **Experimental software & battery safety:** This kernel is experimental, out-of-tree hardware enablement code. Flashing a `boot` image can render a device unbootable if you do not have verified backups and working fastboot/BROM recovery. Charging uses a software JEITA thermal monitor on top of the TI BQ25601 charger driver — always verify live battery temperature, voltage, and current limits on your unit, monitor aged lithium-ion packs closely for heat or swelling, and do not rely on this port for unattended operation until extended stability testing is complete.

---

## Upstream Lineage & Attribution

This repository contains the complete, non-shallow upstream Git history leading to our base commit — nothing in upstream history has been rewritten:

- **Direct upstream base commit:** `a4376ad5c2620e9a4f9fc7710f4fdd7d3b328ced` (`achilles6` branch of [`TMartinPPC/android-kernel-mt6765-rabbitr1`](https://github.com/TMartinPPC/android-kernel-mt6765-rabbitr1), `1,488,528` upstream commits).
- **Upstream ancestry & related efforts:** Derived from [`haretic/android-kernel-mt6765-rabbitr1`](https://github.com/haretic/android-kernel-mt6765-rabbitr1) and MediaTek MT6765 mainline-derived work including [`omamobile`](https://github.com/omamobile/omamobile).
- **Original Linux README:** Preserved untouched in [`README`](README). See [`COPYING`](COPYING), [`LICENSES/`](LICENSES/), and [`MAINTAINERS`](MAINTAINERS) for upstream licensing, attribution, and kernel documentation.

On top of `a4376ad5c`, the consolidated initial project commit adds:

1. Lenovo TB-X606V Device Tree (`arch/arm64/boot/dts/mediatek/mt6765-lenovo-tb-x606v.dts`, registered in `arch/arm64/boot/dts/mediatek/Makefile`) with `lk-dtbo-sink` quarantine for stock `dtbo[0]`, `ramoops@6ff00000`, `wusb3801` Type-C IRQ on GPIO 152, `sgm37604a` backlight defaulting to `0`, and opt-in `mediatek,quiesce-on-probe` on display DMA engines.
2. Probe-time bootloader OVL/RDMA DMA quiescing (`drivers/gpu/drm/mediatek/mtk_disp_ovl.c`, `drivers/gpu/drm/mediatek/mtk_disp_rdma.c`) gated behind `mediatek,quiesce-on-probe`.
3. Fail-closed software JEITA charging suspension on init and on missing/invalid/out-of-range battery temperatures (`drivers/power/supply/bq256xx_charger.c`).
4. Headless server Kbuild configuration fragment (`arch/arm64/configs/lenovo-tb-x606v-server.config`).

---

## Kernel Configuration

`arch/arm64/configs/lenovo-tb-x606v-server.config` is a **Kbuild configuration fragment** layered on top of `arch/arm64/configs/rabbit_r1_defconfig` (not a standalone defconfig). It enables watchdog, reboot-mode, MUSB PIO gadget, EXT4, ZRAM/zstd, cgroups/namespaces, `nftables`, WireGuard, `pstore`/`ramoops`, `SGM37604A` backlight, modular MediaTek CONSYS Wi-Fi (`=m`), disables unused/mismatched headless subsystems (GPU, panel, touch, audio, BT, GPS, LTE modem, Binder), and overrides `CONFIG_LOCALVERSION` to `-x606v-lockedmutex-v0.1.0` (`CONFIG_LOCALVERSION_AUTO` disabled).

---

## Building

Using Clang/LLVM (`ARCH=arm64 LLVM=1`) with an out-of-tree build directory:

```sh
make -C . O=../out-v0.1.0 ARCH=arm64 LLVM=1 \
  LOCALVERSION= KBUILD_BUILD_USER=lockedmutex KBUILD_BUILD_HOST=x606v-builder \
  rabbit_r1_defconfig lenovo-tb-x606v-server.config

make -C . O=../out-v0.1.0 ARCH=arm64 LLVM=1 \
  LOCALVERSION= KBUILD_BUILD_USER=lockedmutex KBUILD_BUILD_HOST=x606v-builder \
  syncconfig

make -C . O=../out-v0.1.0 ARCH=arm64 LLVM=1 \
  LOCALVERSION= kernelrelease
# Expected: 7.3.5-x606v-lockedmutex-v0.1.0

make -C . O=../out-v0.1.0 ARCH=arm64 LLVM=1 -j"$(nproc)" \
  LOCALVERSION= KBUILD_BUILD_USER=lockedmutex KBUILD_BUILD_HOST=x606v-builder \
  Image.gz dtbs modules
```

Passing `LOCALVERSION=` (explicitly empty) prevents `scripts/setlocalversion` from appending `+` when `HEAD` is not at the bare `v7.3.5` upstream tag. Bit-for-bit reproducibility across arbitrary hosts or timestamps is not claimed or guaranteed.

### Recommended Boot Command Line

```text
bootopt=64S3,32N2,64N2 console=ttyS0,921600n1 panic=10 nr_cpus=4 clk_ignore_unused
```

---

## Loadable Kernel Modules & Firmware Requirements

With `lenovo-tb-x606v-server.config`, the MediaTek CONSYS Wi-Fi stack is built as loadable modules so `/lib/firmware` is mounted before firmware loading:

- `lib/crc/crc8.ko`
- `drivers/staging/mtk-connectivity/btif/mtk_btif_drv.ko`
- `drivers/staging/mtk-connectivity/wmt/wmt_drv.ko`
- `drivers/staging/mtk-connectivity/wlan_adaptor/wmt_chrdev_wifi.ko`
- `drivers/staging/mtk-connectivity/gen4m/wlan_drv_gen4m.ko`

When changing the kernel release string (`UTS_RELEASE`), matching modules **must** be installed under `/lib/modules/<kernelrelease>/` (followed by `depmod -a`) before booting the new kernel if Wi-Fi is required. USB NCM gadget support is built into the kernel.

**Proprietary firmware (not distributed here):** CONSYS Wi-Fi requires device firmware extracted from your own tablet's stock `vendor` partition (`WIFI_RAM_CODE_soc1_0_1_1.bin`, `soc1_0_patch_mcu_1_1_hdr.bin`, `soc1_0_ram_mcu_1_1_hdr.bin`, `soc1_0_ram_wifi_1_1_hdr.bin`, `soc1_0_ram_bt_1_1_hdr.bin`, `WMT_SOC.cfg`, `wifi.cfg`, `txpowerctrl.cfg`).

Userspace packaging, external initramfs generation, OpenRC services, and Android boot image wrapping are maintained separately in **`alpine-x606v`**.

---

## Validation Status & Known Limitations

- **Hardware-tested baseline (prior release string `7.3.5-android17-0-r1-itskenny0+`):** Booted on Lenovo TB-X606V with headless Alpine Linux `3.25.1`, USB NCM/ACM gadget, 5 GHz Wi-Fi via loadable modules, `0` `10205000.m4u` IOMMU fault IRQs/s after probe-time DMA quiescing, `SGM37604A` backlight at `0`, 3 consecutive software reboots, and a 30-minute idle soak test.
- **Offline-only validation (rebranded release `7.3.5-x606v-lockedmutex-v0.1.0`):** Clean Clang/LLVM build of `Image.gz`, DTBs, and modules; verified `kernelrelease`, module `vermagic`, single-line `CONFIG_LOCALVERSION` diff versus the prior baseline config, byte-identical DTB, and AVB/`fdtoverlay` checks. **Not yet flashed or tested on hardware.**

### Known Limitations

- **Four active CPU cores (`nr_cpus=4`):** Cluster 1 (`cpu4–cpu7`) hangs during early boot.
- **`clk_ignore_unused` required:** Gating unused clocks at `~0.89 s` triggers a `~60 s` BL31/watchdog reset loop.
- **External microSD enumeration failure:** `11240000.mmc` probes but fails card enumeration (`cmd=8/55 error=0x2`).
- **DVFSRC DRAM OPP transition timeouts:** `10012000.dvfsrc` logs non-fatal `timeout! target OPP: 3/5` warnings during dynamic scaling.
- **Headless operation only:** Display panel, touchscreen, GPU, audio, Bluetooth, GPS, and LTE modem are omitted/disabled.
- **Incomplete power management validation:** Extended continuous-power burn-in and battery longevity verification are still pending.
- **DT binding documentation:** Custom `mediatek,quiesce-on-probe` and `lenovo,tb-x606v` are not yet documented in `Documentation/devicetree/bindings/`.

---

## Exclusions

This repository contains **no** proprietary MediaTek firmware, stock partition dumps, calibration/NVRAM data, prebuilt boot images, module archives, SSH/AVB private keys, or device-unique identifiers.
