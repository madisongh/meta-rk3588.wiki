On the RK356x and RK3588 (and possibly other chips) booting from eMMC.  May possibly apply to other Rockchip SoCs and other boot media.

The first-stage bootloader (`idblock.img`) is loaded by the boot ROM starting at sector 34, just after the GPT header. If that fails, the boot ROM checks for additional copies at 1024-sector intervals (1088, 2122, 3136, and 4160).

The SPL in the first-stage loader tries locating a partition called `uboot` for the second-stage loader (U-Boot/trusted OS FIT). If that partition is not present, it looks for the second-stage loader at sector 16384 (0x4000), with up to three additional fallback copies at 4096-sector intervals (sectors 0x5000, 0x6000, and 0x7000).
