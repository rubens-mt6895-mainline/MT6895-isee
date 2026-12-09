# Rubens Microtrust ISEE

Out-of-tree build of the Microtrust ISEE (TEEI) driver for MT6895, packaged as the loadable module `isee.ko`.

> **Example only — no longer maintained.** This driver now lives in the [`port/rubens-clean`](https://github.com/rubens-mt6895-mainline/linux/tree/port/rubens-clean) branch of [rubens-mt6895-mainline/linux](https://github.com/rubens-mt6895-mainline/linux). This repository is kept as a build reference and will not receive further updates.

## Origin

Ported from the GPL-2.0 driver in [ProjectRubens/android_kernel_xiaomi_mt6895](https://github.com/ProjectRubens/android_kernel_xiaomi_mt6895) (`drivers/tee/teei/400`), a kernel tree for MT6895 devices. Original copyright and license headers are preserved.

## Requirements

- Microtrust UTOS device, GIC SPI 189, and the firmware's no-map shared-memory reservation.
- When bringing the recorded [kernel change](https://github.com/rubens-mt6895-mainline/linux/commit/de2e4339e4c00348cae989ef08c74d07debdd83a) into a fresh checkout, rebuild **Image and the external board DTB** — the Rubens kernel replaces the loader DTB with its embedded one.
- The module refuses to register the transport unless the firmware-reported address and size match the live tree and every page lies outside the kernel linear map.

## Notes

- Defaults to discovery mode (`allow_stage1=N`) and stays resident until reboot, because the firmware can retain shared queue addresses.
- The switch thread is pinned with `kthread_bind()` to CPU7, and the stock secure-context migration request is issued before it is woken.
- Kbuild targets the prepared Rubens arm64 kernel; sysmod packaging installs the module under the matching kernel release.
