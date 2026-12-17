# HW02 – Build Notes

## 1. Target Platform

- Board: Raspberry Pi 4 Model B
- SoC: Broadcom BCM2711
- Architecture: ARM64 (AArch64)
- Bootloader: U-Boot
- Emulator: QEMU 11.0.3
- Host environment: Ubuntu 22.04 running under WSL2

## 2. Source Code

U-Boot source directory:

`~/workspace/u-boot/u-boot`

QEMU source directory:

`~/workspace/qemu-11.0.3`

## 3. Build Configuration

U-Boot was configured for the Raspberry Pi 4 target and compiled using the AArch64 toolchain.

The generated artifacts include:

- `u-boot.bin`
- `arch/arm/dts/bcm2711-rpi-4-b.dtb`

## 4. QEMU Validation

QEMU was started using the Raspberry Pi 4 machine model:

```bash
qemu-system-aarch64 \
    -M raspi4b \
    -kernel u-boot.bin \
    -dtb arch/arm/dts/bcm2711-rpi-4-b.dtb \
    -display none \
    -serial null \
    -serial mon:stdio
```

The U-Boot console was successfully reached.

The following commands were used:

- `version` – displays the U-Boot version and build information.
- `bdinfo` – displays board and memory information.
- `printenv` – displays U-Boot environment variables.

## 5. Observations

- U-Boot identified the emulated board as Raspberry Pi 4 Model B.
- DRAM initialization was reported as 960 MiB.
- The U-Boot command prompt was reached.
- MMC initialization reported a card timeout because no usable SD card was attached.
- Ethernet was not available in the emulated setup.
- EFI variable persistence and RNG-related warnings were observed.

These messages did not prevent reaching the U-Boot prompt.

## 6. Issues and Limitations

- QEMU was built from source because a suitable local QEMU executable was not initially available.
- An initial download command contained an incorrect option spacing; it was corrected using `curl -o`.
- Physical Raspberry Pi 4 hardware was unavailable, so SD-card boot and physical serial-console testing could not be performed.
- Raspberry Pi firmware files such as `start4.elf`, `fixup4.dat`, and `disable-bt.dtbo` were not present in the workspace and are not included.

## 7. Validation Result

**QEMU validation: Successful.**

U-Boot started under QEMU and provided an interactive command prompt.

**Physical board validation: Not performed.**
