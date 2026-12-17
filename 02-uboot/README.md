# HW02 – Raspberry Pi 4 U-Boot Build

## Objective

Build U-Boot from source for the Raspberry Pi 4 (BCM2711, 64-bit ARM) and validate the generated bootloader using QEMU emulation.

## Build Artifacts

| File | Description |
|---|---|
| `u-boot.bin` | Compiled U-Boot binary |
| `bcm2711-rpi-4-b.dtb` | Raspberry Pi 4 device tree blob |
| `boot.log` | QEMU boot and U-Boot console output |
| `notes.md` | Build process, configuration, issues, and observations |

## Validation

U-Boot was successfully started using QEMU's Raspberry Pi 4 machine model. The U-Boot command prompt was reached, and commands such as `version`, `bdinfo`, and `printenv` were used to inspect the running bootloader.

## Hardware Testing Limitation

A physical Raspberry Pi 4 board was not available. Therefore, SD-card boot and physical serial-console validation were not performed. The validation documented here is based on QEMU emulation only.
