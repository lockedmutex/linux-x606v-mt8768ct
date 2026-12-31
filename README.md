# linux-x606v-mt8768ct

Linux `7.3.5` kernel tree for the **Lenovo Tab M10 FHD Plus (TB-X606V / `achilles6_row_call`)** powered by the MediaTek **MT8768CT** (MT6765 family, 2 GiB RAM, 32 GiB eMMC), configured for headless server operation.

- **Maintainer:** `lockedmutex`
- **Release target:** `v0.2.0` (initial hardware check passed)
- **Target kernel release string:** `7.3.5-x606v-lockedmutex-v0.2.0`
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

`arch/arm64/configs/lenovo-tb-x606v-server.config` is a **Kbuild configuration fragment** layered on top of `arch/arm64/configs/rabbit_r1_defconfig`. It configures the headless port, modular MediaTek CONSYS Wi-Fi, the release string, `-O2`, and Clang ThinLTO. The release build uses Clang/LLVM and LLD 23.1.8 with Cortex-A53 tuning through `KCFLAGS`. It retains the ARMv8-A baseline, Cortex-A53 erratum 843419 workaround, and existing preemption and scheduler settings.

---

## Building

Using Clang/LLVM (`ARCH=arm64 LLVM=1`) with an out-of-tree build directory:

```sh
make -C . O=../out-v0.2.0 ARCH=arm64 LLVM=1 \
  LOCALVERSION= KBUILD_BUILD_USER=lockedmutex KBUILD_BUILD_HOST=x606v-builder \
  rabbit_r1_defconfig lenovo-tb-x606v-server.config

make -C . O=../out-v0.2.0 ARCH=arm64 LLVM=1 \
  LOCALVERSION= KBUILD_BUILD_USER=lockedmutex KBUILD_BUILD_HOST=x606v-builder \
  syncconfig

make -C . O=../out-v0.2.0 ARCH=arm64 LLVM=1 \
  LOCALVERSION= kernelrelease
# Expected: 7.3.5-x606v-lockedmutex-v0.2.0

make -C . O=../out-v0.2.0 ARCH=arm64 LLVM=1 -j"$(nproc)" \
  LOCALVERSION= KBUILD_BUILD_USER=lockedmutex KBUILD_BUILD_HOST=x606v-builder \
  KCFLAGS=-mtune=cortex-a53 \
  Image.gz dtbs modules
```

Passing `LOCALVERSION=` (explicitly empty) prevents `scripts/setlocalversion` from appending `+` when `HEAD` is not at the bare `v7.3.5` upstream tag. Bit-for-bit reproducibility across arbitrary hosts or timestamps is not claimed or guaranteed.

### Recommended Boot Command Line

```text
bootopt=64S3,32N2,64N2 console=ttyS0,921600n1 panic=10 maxcpus=4 clk_ignore_unused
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

The `v0.2.0-rc3` fallback was boot-tested with all eight CPUs, SDR104 microSD,
Wi-Fi, USB, and JEITA charge inhibition. The port corrects microSD card
detect polarity, preserves userspace charge inhibition through JEITA
transitions, protects the audio gate and stock SSPM/DXCC/SPM clocks, and
supports delayed CPU activation in the OPP/passive-devfreq path. The optimized
`v0.2.0` build passed one supervised boot and short hardware check: all eight
CPUs came online, Wi-Fi and USB worked, and the DRAM driver recorded 7,928
successful transitions with no timeouts or devfreq update errors observed.
This does not establish repeat-boot or long-term behavior.

### Known Limitations

- **Delayed CPU activation:** Boot with `maxcpus=4` and bring CPUs 4–7 online sequentially from userspace.
- **`clk_ignore_unused` required:** Boot attempts with unused clock gating enabled have hung or reset. Unused power-domain optimization is also incomplete.
- **Early display IOMMU faults:** A brief burst can occur before the bootloader display DMA engines are quiesced.
- **DVFSRC DRAM OPP transition timeouts:** The initial rc3 fallback run completed transitions without errors, but wait timeouts recurred after recovery. The driver exposes diagnostic counters.
- **Headless operation only:** Display panel, touchscreen, GPU, audio, Bluetooth, GPS, and LTE modem are omitted/disabled.
- **Limited validation:** The microSD enumerated at SDR104 but was read-only during the check. Charging across all JEITA zones, microSD writes and physical hotplug, and extended stability have not been validated.
- **DT binding documentation:** Custom `mediatek,quiesce-on-probe` and `lenovo,tb-x606v` are not yet documented in `Documentation/devicetree/bindings/`.

Keep a verified working boot image and its matching modules before testing a
replacement. See the Alpine recovery guide for fastboot and preloader recovery.

---

## Exclusions

This repository contains **no** proprietary MediaTek firmware, stock partition dumps, calibration/NVRAM data, prebuilt boot images, module archives, SSH/AVB private keys, or device-unique identifiers.
