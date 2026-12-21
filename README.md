# Xiaomi AX3600 Traditional NSS firmware

This repository builds a **Xiaomi AX3600 (stock layout)** image from the
`qosmio/openwrt-ipq` `24.10-nss` branch using GitHub Actions.

> **Firmware identity:** this is OpenWrt 24.10 with Traditional NSS support.
> It is **not ImmortalWrt 24.10.6**. The upstream NSS tree is OpenWrt-based.

## Build

1. Open the **Actions** tab.
2. Select **Build Xiaomi AX3600 Traditional NSS**.
3. Click **Run workflow** on the `main` branch.
4. When the run finishes, open its summary and download the
   `AX3600-Traditional-NSS-firmware` artifact.

The workflow is manual-only; pushing changes does not start a build.

## Target and configuration

- Target: `qualcommax/ipq807x`
- Profile: `xiaomi_ax3600` (not Redmi AX6)
- NSS configuration: upstream `nss-setup/config-nss.seed`
- Device display model: `Xiaomi AX3600 (stock layout)`
- Upstream source: `qosmio/openwrt-ipq`, branch `24.10-nss`

The workflow enables the AX3600 initramfs artifact as well as the regular
sysupgrade image. It uploads all generated files from the target image
directory, together with checksums.

## Important flashing warning

Do not flash an image until you have confirmed that the router's actual NAND
partition map and bootloader match the stock-layout target. A device that has
been repartitioned or uses a modified U-Boot may require a different image or
recovery procedure. Keep a known-good recovery method and backup before
changing firmware. The initramfs/factory artifact and sysupgrade image are not
interchangeable; use only the image and procedure appropriate to the current
running firmware.
