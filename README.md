# Xiaomi AX3600 Traditional NSS firmware

This repository builds a **Xiaomi AX3600 OpenWrt expand-layout** image from
[LiBwrt/LibWrt](https://github.com/LiBwrt/LibWrt), branch `25.12-nss`,
using GitHub Actions.

## Firmware identity

- Base: LibWrt 25.12-nss, using ImmortalWrt 25.12 LuCI and package feeds.
- NSS: Traditional Qualcomm NSS driver stack, including NSS ECM and ath11k NSS integration.
- Kernel series: 6.12.
- Target: `qualcommax/ipq807x`.
- Device profile: `xiaomi_ax3600` (**OpenWrt expand layout**).
- Source commit is pinned in the workflow for reproducible builds.

This is **not** the official prebuilt ImmortalWrt 25.12.2 image with modules injected.
It is a full source build from the LibWrt 25.12-nss integration branch. The project
tracks ImmortalWrt 25.12 components while carrying its own NSS kernel and driver
integration.

## Build

1. Open the **Actions** tab.
2. Select **Build Xiaomi AX3600 Traditional NSS**.
3. Click **Run workflow** on the `main` branch.
4. When the run finishes, open its summary and download the
   `AX3600-Expand-Layout-Traditional-NSS-firmware` artifact.

The workflow is manual-only; pushing changes does not start a build.

## Expected output

The workflow checks for both:
- the regular `sysupgrade.bin` image;
- the `initramfs-factory.ubi` recovery/initramfs image.

It also uploads checksums and build information.

## Important flashing warning

**Do not flash based only on the model name.** The expand-layout image is intended
for an AX3600 whose NAND partition map and bootloader are compatible with the
OpenWrt expand-layout scheme. This device has previously been used with modified
U-Boot / enlarged-partition firmware, so verify the router's *current* partition
map, U-Boot environment, and recovery path before flashing. Back up important
partitions first. The initramfs-factory.ubi and sysupgrade.bin serve different
purposes and are not interchangeable.
