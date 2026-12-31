<!-- SPDX-License-Identifier: BSD-2-Clause -->
<!-- Copyright (c) 2026 lockedmutex -->

# linux-x606v-mt8768ct

Linux `7.3.5` kernel source tree for headless ARM64 operation on the
**Lenovo Tab M10 FHD Plus (TB-X606V / `achilles6_row_call`)**, powered by the
MediaTek **MT8768CT** (MT6765 family).

- **Maintainer:** `lockedmutex`
- **Source release:** `v0.3.0` (VMODEM device-tree fix)
- **Kernel release string:** `7.3.5-lockedmutex-v0.3.0`

Project SemVer is independent of the Linux version. Test images use the
next project minor with `-unstable` before the version, for example
`7.3.5-lockedmutex-unstable-v0.4.0`. Install matching modules for each
kernel release and retain the previous modules for rollback.
- **Architecture:** ARM64 (`aarch64`)
- **Upstream base:** `a4376ad5c2620e9a4f9fc7710f4fdd7d3b328ced`
- **License:** Linux kernel GPL-2.0-only; project README and configuration
  fragment BSD-2-Clause. See [Licensing & Exclusions](#licensing--exclusions)
  for the device-tree licensing.

> [!WARNING]
> **Experimental software & battery safety:** This is an experimental,
> out-of-tree hardware enablement kernel — it is **not** a mainlined or
> production-certified kernel. Flashing a boot image can render a device
> unbootable without verified backups and working fastboot/BROM recovery.
> Charging relies on a software JEITA thermal monitor layered on the TI
> BQ25601 driver; always verify live battery temperature, voltage, and current
> limits on your own unit, monitor aged lithium-ion cells for heat or swelling,
> and do not rely on this port for unattended operation until extended
> stability testing is complete.

---

## Project Overview & Supported Hardware

This repository tracks device-specific kernel patches, Device Tree support,
and a layered Kbuild configuration fragment for running Linux natively on the
Lenovo TB-X606V as a headless, distribution-independent ARM64 device.

| Specification | Value |
| --- | --- |
| Model / Codename | Lenovo Tab M10 FHD Plus (`TB-X606V` / `achilles6_row_call`) |
| SoC | MediaTek MT8768CT (MT6765 family, octa-core Cortex-A53) |
| PMIC | MediaTek MT6357 |
| Memory | 2 GiB LPDDR4X |
| Internal storage | 32 GiB eMMC (`11230000.mmc`, HS400) |
| Removable storage | microSD slot (`11240000.mmc`, UHS-I SDR104 capable) |
| Wireless | MediaTek CONSYS Wi-Fi (loadable modules; requires user-extracted firmware) |
| USB | USB 2.0 MUSB dual-role controller (PIO mode, gadget NCM/ACM/ECM/RNDIS) |
| Charger / Type-C | TI BQ25601 (`ti,bq25601`) + Willsemi WUSB3801 (`willsemi,wusb3801`) |
| Backlight | SGMicro SGM37604A (`sgmicro,sgm37604a`, initialized to `0`) |
| Console | UART0 (`ttyS0`, `921600n1`) and `ramoops` pstore (`0x6ff00000`, `0xe0000`) |

---

## Hardware Support Matrix

Status reflects the `v0.2.0` headless build unless otherwise noted.

| Subsystem | Status | Notes |
| --- | --- | --- |
| Boot & early console (`uart0`, `ramoops`) | **Working** | Requires `maxcpus=4 clk_ignore_unused`; `ramoops@6ff00000` avoids LK mblock conflict |
| CPU cluster 0 (`cpu0`–`cpu3`, `schedutil`) | **Working** | Active from early boot |
| CPU cluster 1 (`cpu4`–`cpu7`, `schedutil`) | **Partial** | Boots cleanly only when brought online sequentially from userspace after `maxcpus=4` |
| Internal eMMC (`11230000.mmc`) | **Working** | HS400 root/data verified; protect bootloader/stock partitions in userspace |
| External microSD (`11240000.mmc`) | **Partial** | `cd-gpios` fixed (`GPIO_ACTIVE_HIGH`); SDR104 enumerated read-only during `v0.2.0` check (RW tested on earlier RCs); physical hotplug untested |
| USB gadget (MUSB PIO, NCM/ACM) | **Working** | Built in; Inventra DMA disabled due to MT6765 stalls under bidirectional traffic |
| CONSYS Wi-Fi (`wlan0`) | **Working** | Built as loadable modules; requires proprietary firmware from your own device |
| Battery charger & software JEITA (`bq25601`) | **Partial** | Fail-closed init and userspace inhibition verified; tested under limited ambient conditions only (not across all JEITA zones) |
| Type-C detection (`wusb3801`) | **Working** | IRQ wired on GPIO 152 |
| Fuel gauge & battery temp (`mt6357-gauge`) | **Working** | Supplies battery temperature to software JEITA monitor |
| Thermal zones & CPU cooling | **Working** | SoC, CPU big/little, GPU, and battery zones registered |
| Watchdog & reboot-mode (`mtk-wdt`) | **Working** | Built in |
| DVFSRC DRAM scaling (`10012000.dvfsrc`) | **Working in short tests** | Keeping VMODEM enabled restored scaling past delayed regulator cleanup on two boots. Long-term validation pending. |
| Backlight (`sgm37604a`) | **Working** | Default brightness `0` for headless power savings |
| Display DMA quiescing (`ovl0`, `ovl_2l0`, `rdma0`) | **Partial** | Quiesces stock LK DMA on probe; brief early M4U fault burst can occur prior to probe |
| Unused clock gating / power domains | **Partial** | `clk_ignore_unused` still required; unused power-domain optimization incomplete |
| Display panel & touchscreen | **Unsupported** | Disabled/omitted in headless build |
| GPU (PowerVR) | **Unsupported** | Disabled/omitted in headless build |
| Audio | **Unsupported** | Disabled/omitted in headless build (audio AHB/AXI bus gate retained) |
| Camera | **Unsupported** | Outside headless scope; omitted |
| Bluetooth & GPS | **Unsupported** | Disabled (`# CONFIG_MTK_CONN_BT/GPS is not set`) |
| Cellular / LTE modem | **Unsupported** | Disabled/omitted (`# CONFIG_MTK_CCCI is not set`) |

---

## Upstream Lineage & Attribution

This repository preserves the complete, non-shallow upstream Git history
leading to our base commit — nothing in upstream history has been rewritten:

- **Direct upstream base commit:** `a4376ad5c2620e9a4f9fc7710f4fdd7d3b328ced`
  (`achilles6` branch of
  [`TMartinPPC/android-kernel-mt6765-rabbitr1`](https://github.com/TMartinPPC/android-kernel-mt6765-rabbitr1),
  `1,488,528` upstream commits).
- **Upstream ancestry & related work:** Derived from
  [`haretic/android-kernel-mt6765-rabbitr1`](https://github.com/haretic/android-kernel-mt6765-rabbitr1)
  and informed by MediaTek MT6765 mainline efforts including
  [`omamobile`](https://github.com/omamobile/omamobile).
- **Original upstream documentation & licensing:** Preserved untouched in
  [`README`](README), [`COPYING`](COPYING), [`LICENSES/`](LICENSES/),
  [`CREDITS`](CREDITS), and [`MAINTAINERS`](MAINTAINERS).

---

## Kernel Features & Device-Specific Modifications

The following hardware changes build on upstream commit `a4376ad5c262`:

1. **Board Device Tree & LK handoff**
   ([`mt6765-lenovo-tb-x606v.dts`](arch/arm64/boot/dts/mediatek/mt6765-lenovo-tb-x606v.dts),
   registered in `arch/arm64/boot/dts/mediatek/Makefile` with `-@` symbols):
   - `lk-dtbo-sink` quarantine (including `swtp`) so stock `dtbo[0]` fixups
     apply without injecting conflicting nodes onto `x606v_i2c5`.
   - `ramoops@6ff00000` (`0xe0000` bytes) avoiding the LK mblock `R[8]`
     conflict at stock `0x47c90000`.
   - Board wiring for MT6357 PMIC/AUXADC/fuel gauge, BQ25601 charger (GPIO 2
     IRQ), WUSB3801 Type-C (GPIO 152 IRQ), eMMC, microSD, MUSB PIO gadget,
     CONSYS Wi-Fi, thermal zones, watchdog, and SGM37604A backlight (default `0`).
   - Opt-in `mediatek,quiesce-on-probe` on `ovl0`, `ovl_2l0`, and `rdma0`.
2. **Probe-time display DMA quiescing**
   (`drivers/gpu/drm/mediatek/mtk_disp_ovl.c`,
   `drivers/gpu/drm/mediatek/mtk_disp_rdma.c`):
   - Strictly gated on `priv->data->mt6765` and `mediatek,quiesce-on-probe`;
     resets active bootloader OVL/RDMA DMA engines without masking IRQs or
     suppressing faults.
3. **Fail-closed software JEITA charging protection**
   (`drivers/power/supply/bq256xx_charger.c`):
   - Fails closed on init and on missing, invalid, or out-of-range battery
     temperatures.
   - Separates userspace charge inhibition, JEITA thermal policy, and hardware
     state under `bq->lock` so zone transitions or recovery cannot override an
     intentional userspace inhibit request.
   - Forces disable writes (`force = true`), drops regcache on errors
     (`REGCACHE_FLAT_S` on cached variants), skips `REG_RST` on removal when
     JEITA is active, and disables charging on suspend/shutdown.
   - Fixes an inherited fault-reporting switch (`state.chrg_stat` →
     `state.chrg_fault`) in `bq256xx_get_charger_property()`.
4. **MicroSD card detect polarity** (`mt6765-lenovo-tb-x606v.dts`):
   - Corrected `11240000.mmc` `cd-gpios` to `GPIO_ACTIVE_HIGH` to match stock
     DT and live GPIO state (`HIGH` inserted, `LOW` removed).
5. **MT6765 clock flags** (`drivers/clk/mediatek/clk-mt6765.c`):
   - Marked `CLK_TOP_SSPM_SEL`, `CLK_TOP_DXCC_SEL`, and `CLK_TOP_SPM_SEL` as
     `CLK_IS_CRITICAL` (matching stock `0x800` flags) and kept `CLK_IFR_AUDIO`
     alive with `CLK_IGNORE_UNUSED`.
6. **Delayed CPU policy & OPP retry handling**
   (`drivers/devfreq/governor_passive.c`, `drivers/opp/core.c`):
   - Initializes passive devfreq from currently online CPU policies under
     `maxcpus=4`, lazily attaches secondary cluster policies upon
     `CPUFREQ_POSTCHANGE` notifications (allocating outside `devfreq->lock`),
     and skips transient online CPUs without policies.
   - Ignores `opp->removed` entries retained by external references in
     `_opp_is_duplicate()` so deferred probe retries succeed cleanly.
7. **DVFSRC timeout diagnostics** (`drivers/soc/mediatek/mtk-dvfsrc.c`):
   - Separates controller-idle and target-wait failures into read-only
     `atomic64_t` sysfs attributes (`idle_timeouts`, `wait_timeouts`) with
     rate-limited MT6765 register dumps.
8. **Layered headless configuration**
   ([`lenovo-tb-x606v-server.config`](arch/arm64/configs/lenovo-tb-x606v-server.config)):
   - Enables watchdog, reboot-mode, MUSB PIO, EXT4, ZRAM (`zstd`), cgroups,
     namespaces, nftables, WireGuard, pstore, modular CONSYS Wi-Fi, BTF,
     `-O2` (`CONFIG_CC_OPTIMIZE_FOR_PERFORMANCE=y`), Clang ThinLTO
     (`CONFIG_LTO_CLANG_THIN=y`), and release suffix
     `-lockedmutex-v0.3.0` (`# CONFIG_LOCALVERSION_AUTO is not set`).
   - Retains `CONFIG_ARM64_ERRATUM_843419=y` and the generic ARMv8-A baseline;
     disables mismatched/unused panel, touch, GPU, audio, BT, GPS, LTE, and
     Binder options.

---

## Building

### Prerequisites

The validated `v0.2.0` release was built using **Clang/LLVM 23.1.8** and
**LLD 23.1.8** (`ARCH=arm64 LLVM=1`) with `-mtune=cortex-a53` passed via
`KCFLAGS`. Required host tools and development libraries:

- `clang`, `lld`, `llvm` (`llvm-ar`, `llvm-nm`, `llvm-objcopy`,
  `llvm-objdump`, `llvm-strip`)
- `make`, `bc`, `bison`, `flex`, `perl`, `python3`, `tar`, `gzip`, `zstd`
- `dtc` (device-tree compiler)
- `pahole` (`dwarves`, required for `CONFIG_DEBUG_INFO_BTF=y`)
- `elfutils` (`libelf`) and OpenSSL development headers

### Build Instructions

Using an out-of-tree build directory (`../out-v0.2.0`):

```sh
# 1. Layer the TB-X606V fragment on top of rabbit_r1_defconfig
make -C . O=../out-v0.2.0 ARCH=arm64 LLVM=1 \
  LOCALVERSION= KBUILD_BUILD_USER=lockedmutex KBUILD_BUILD_HOST=x606v-builder \
  rabbit_r1_defconfig lenovo-tb-x606v-server.config

# 2. Resolve Kconfig dependencies
make -C . O=../out-v0.2.0 ARCH=arm64 LLVM=1 \
  LOCALVERSION= KBUILD_BUILD_USER=lockedmutex KBUILD_BUILD_HOST=x606v-builder \
  syncconfig

# 3. Verify the exact kernel release string
make -C . O=../out-v0.2.0 ARCH=arm64 LLVM=1 \
  LOCALVERSION= kernelrelease
# Expected: 7.3.5-lockedmutex-v0.3.0

# 4. Build compressed kernel, DTBs, and loadable modules
make -C . O=../out-v0.2.0 ARCH=arm64 LLVM=1 -j"$(nproc)" \
  LOCALVERSION= KBUILD_BUILD_USER=lockedmutex KBUILD_BUILD_HOST=x606v-builder \
  KCFLAGS=-mtune=cortex-a53 \
  Image.gz dtbs modules
```

Passing `LOCALVERSION=` (explicitly empty) prevents `scripts/setlocalversion`
from appending `+` when `HEAD` is not at the bare `v7.3.5` tag.

**Reproducibility note:** The configuration commands above have been verified
to keep the configured project version in `kernelrelease`.
Bit-for-bit binary reproducibility across arbitrary hosts, toolchains, or
build timestamps is **not** claimed or guaranteed.

### Recommended Boot Command Line

```text
bootopt=64S3,32N2,64N2 console=ttyS0,921600n1 panic=10 maxcpus=4 clk_ignore_unused
```

---

## Generated Artifacts & Kernel Modules

The kernel build produces the following distributable artifacts (Android boot
image wrapping and userspace initramfs packaging are intentionally kept out of
this repository):

| Artifact | Path in Build Output | Description |
| --- | --- | --- |
| `Image.gz` | `arch/arm64/boot/Image.gz` | Compressed ARM64 kernel (`18,415,851 B` for `v0.2.0`) |
| `mt6765-lenovo-tb-x606v.dtb` | `arch/arm64/boot/dts/mediatek/mt6765-lenovo-tb-x606v.dtb` | Compiled TB-X606V Device Tree (`57,359 B`, built with `-@`) |
| Modules archive | `modules_install` → `/lib/modules/7.3.5-x606v-lockedmutex-v0.2.0/` | All **9** loadable kernel modules and `depmod` metadata |
| `kernel.config` | `.config` | Final resolved Kconfig used for the build |
| `System.map` | `System.map` | Kernel symbol table for debugging/oops decoding |

### Loadable Kernel Modules (9 total)

All modules must match the booted kernel's `vermagic`
(`7.3.5-x606v-lockedmutex-v0.2.0 SMP preempt mod_unload aarch64`):

- **MediaTek CONSYS Wi-Fi stack (5 modules, built as `=m` so `/lib/firmware`
  is mounted before firmware load):**
  - `lib/crc/crc8.ko`
  - `drivers/staging/mtk-connectivity/btif/mtk_btif_drv.ko`
  - `drivers/staging/mtk-connectivity/wmt/wmt_drv.ko`
  - `drivers/staging/mtk-connectivity/wlan_adaptor/wmt_chrdev_wifi.ko`
  - `drivers/staging/mtk-connectivity/gen4m/wlan_drv_gen4m.ko`
- **Inherited from `rabbit_r1_defconfig` (4 modules):**
  - `fs/pstore/pstore_zone.ko`
  - `fs/pstore/pstore_blk.ko`
  - `sound/soc/codecs/snd-soc-aw87390.ko`
  - `sound/soc/codecs/snd-soc-aw88395-lib.ko`

USB NCM/ACM gadget support is built into the kernel.

**Proprietary firmware (not distributed here):** CONSYS Wi-Fi requires firmware
extracted from your own tablet's stock `vendor` partition
(`WIFI_RAM_CODE_soc1_0_1_1.bin`, `soc1_0_patch_mcu_1_1_hdr.bin`,
`soc1_0_ram_mcu_1_1_hdr.bin`, `soc1_0_ram_wifi_1_1_hdr.bin`,
`soc1_0_ram_bt_1_1_hdr.bin`, `WMT_SOC.cfg`, `wifi.cfg`, `txpowerctrl.cfg`).

---

## Installation Overview & Userspace Separation

This repository is strictly distribution-independent kernel source code. High-level
installation workflow:

1. Build or obtain the verified kernel artifacts (`Image.gz`,
   `mt6765-lenovo-tb-x606v.dtb`, matching modules archive, `kernel.config`)
   and verify `SHA256SUMS`.
2. Install the matching modules into `/lib/modules/<kernelrelease>/` on your
   rootfs and run `depmod -a` **before** booting a new kernel release.
3. Wrap `Image.gz`, `mt6765-lenovo-tb-x606v.dtb`, your initramfs, and the
   recommended command line into an Android boot image compatible with the
   stock LK bootloader (preserving `dtbo[0]` compatibility via `lk-dtbo-sink`).
4. Keep a verified working boot image and its matching modules for rollback
   over fastboot or MediaTek BROM/preloader recovery.
5. Configure userspace to bring secondary CPUs (`cpu4`–`cpu7`) online
   sequentially after boot when using `maxcpus=4`.

Initramfs generation, rootfs setup, OpenRC services, secondary-CPU activation
scripts, and Android boot image packaging are maintained separately in the
companion **`alpine-x606v`** project.

---

## Validation Summary & Optimization Benchmarks

The `v0.2.0` release passed **one supervised hardware boot and short check**
on the Lenovo TB-X606V:

- Booted with `maxcpus=4 clk_ignore_unused`; all 8 CPUs came online (`cpu7` at
  `18.520 s` kernel time).
- Both CPU policies scaled via `schedutil`, and `10012000.dvfsrc:dram`
  transitioned across all three OPPs (`1534`/`2392`/`3200 MHz`), recording
  `7,928` transitions at `92.93 s` uptime with `idle_timeouts=0`,
  `wait_timeouts=0`, and zero devfreq update errors.
- USB gadget (`usb0`), CONSYS Wi-Fi (`wlan0`, all 5 modules loaded), JEITA
  temperature source (`mt6357-battery`) with charging inhibited (`95%`,
  `32.5 °C`), thermal zones, and cooling devices operated as expected.
- External microSD enumerated at UHS-I SDR104 (read-only during this check).

### Optimization Benchmark (`v0.2.0-rc3-fallback` vs `v0.2.0`)

Switching from `-Os`/no-LTO (`rc3-fallback`) to `-O2`, Clang ThinLTO, and
`-mtune=cortex-a53` (`v0.2.0`) increased compressed `Image.gz` size by
`+12.0%` (`16,443,245 B` → `18,415,851 B`) and produced **no measurable
throughput improvement** in short BusyBox benchmarks:

| Measurement | `rc3-fallback` (`-Os`, no LTO) | `v0.2.0` (`-O2`, ThinLTO, A53) | Change |
| --- | ---: | ---: | ---: |
| Single-thread `awk` workload | `4.46 s` | `4.49 s` | `+0.7%` |
| 8× parallel `awk` workload | `6.19 s` | `6.17 s` | `-0.3%` |
| 1 GiB `/dev/zero` → `/dev/null` copy proxy | `0.21146 s` | `0.21199 s` | `+0.3%` |
| SoC temp before / after load | `43.7 / 52.2 °C` | `41.1 / 51.9 °C` | `-2.6 / -0.3 °C` |

*Caveat:* `rc3-fallback` was sampled later in boot, at a higher starting
temperature, and while experiencing active DVFSRC wait timeouts; deltas cannot
be isolated to compiler flags alone. OpenSSL CLI was absent, so AES/SHA
throughput was not measured.

---

## Known Limitations

- **`clk_ignore_unused` remains required:** Boot attempts without
  `clk_ignore_unused` hung or reset despite adding stock `CLK_IS_CRITICAL`
  flags to `sspm_sel`, `dxcc_sel`, and `spm_sel` plus `CLK_IGNORE_UNUSED` on
  `ifr_audio`. Unused power-domain optimization is also incomplete.
- **`maxcpus=4` and delayed CPU online remain required:** Cluster 1
  (`cpu4`–`cpu7`) must be brought online sequentially from userspace after
  early boot.
- **Early display M4U faults:** A brief burst of `10205000.m4u` faults can
  occur before bootloader display DMA engines are quiesced on probe.
- **DRAM scaling:** On v0.2.0, regulator cleanup at 31 seconds disabled
  VMODEM and VXO22. Keeping VXO22 alone still caused wait timeouts.
  With VMODEM held on and VXO22 released, two short tests completed
  315 and 362 DRAM transitions after cleanup with zero timeouts.
  v0.3.0 changes the board DTB only. Overnight stability and the idle
  power cost of retaining VMODEM remain unmeasured.
- **Headless scope only:** Display panel, touchscreen, GPU, audio, camera,
  Bluetooth, GPS, and cellular/LTE modem are disabled or unsupported.
- **Incomplete microSD & charging coverage:** Physical microSD hotplug and
  `v0.2.0` write checks have not been executed. Charging safety and thermal
  behavior have only been validated under tested ambient/inhibited conditions
  — not across all JEITA temperature zones.
- **Long-term stability incomplete:** Extended continuous-load burn-in and
  repeat-boot validation of the final `v0.2.0` build remain pending.
- **DT binding schemas:** Custom `lenovo,tb-x606v` and
  `mediatek,quiesce-on-probe` properties are not yet documented under
  `Documentation/devicetree/bindings/`.

---

## Contributing

Contributions should follow standard Linux kernel and project conventions:

- Preserve the upstream Linux source layout and licensing headers; do not
  rewrite upstream commit history.
- Use `git commit -s` to provide a valid Developer Certificate of Origin
  (`Signed-off-by:`) matching your commit authorship.
- Follow Conventional Commits (e.g., `fix(mmc): ...`, `feat(soc): ...`,
  `docs: ...`) with a clear body explaining problem, implementation, affected
  components, and validation (explicitly distinguishing **hardware-tested**
  from **offline-only** checks).
- Run `./scripts/checkpatch.pl --strict` on patches before submission.
- **Source only:** Never submit prebuilt boot images, module tarballs,
  proprietary firmware, partition dumps, private signing keys, credentials, or
  device-unique identifiers.

---

## Licensing & Exclusions

- Changes to existing kernel files retain those files' GPL-2.0-only
  terms; see [`COPYING`](COPYING) and [`LICENSES/`](LICENSES/).
- [`mt6765-lenovo-tb-x606v.dts`](arch/arm64/boot/dts/mediatek/mt6765-lenovo-tb-x606v.dts)
  is distributed as a whole under **GPL-2.0-only**, using the GPL option
  for the inherited TB-X606F device tree. Only the original TB-X606V
  contributions to that file are also offered under **BSD-2-Clause**.
- This README and the standalone
  [`lenovo-tb-x606v-server.config`](arch/arm64/configs/lenovo-tb-x606v-server.config)
  fragment use [**BSD-2-Clause**](LICENSES/preferred/BSD-2-Clause).

This repository contains **no** proprietary MediaTek firmware, stock partition
dumps, calibration/NVRAM data, prebuilt boot images, module archives, private
keys, credentials, or device-unique identifiers.
