On the RK356x and RK3588 (and possibly other chips) booting from eMMC.  May possibly apply to other Rockchip SoCs and other boot media.

The first-stage bootloader (`idblock.img`) is loaded by the boot ROM starting at sector 34, just after the GPT header. If that fails, the boot ROM checks for additional copies at 1024-sector intervals (1088, 2122, 3136, and 4160).

The SPL in the first-stage loader tries locating a partition called `uboot` for the second-stage loader (U-Boot/trusted OS FIT). If that partition is not present, it looks for the U-Boot FIT image at sector 16384 (0x4000).

Multiple copies of the of the U-Boot FIT can be supported.  By default, the SPL is built with `CONFIG_SPL_FIT_IMAGE_MULTIPLE=2`, allowing for one backup copy, should the primary copy fail to load.  Multiple copies are expected to directly follow each other at intervals of `CONFIG_SPL_FIT_IMAGE_KB`.  For RK3588, this defaults to 4096 (4 MiB or 8192 sectors); for RK3566/68, it defaults to 2048 (2MiB, or 4096 sectors).

Redundancy for the U-Boot FIT is also possible by putting one copy in the `uboot` partition and one copy at sector 16384; the SPL will fall back to using the sector-based location if loading from the `uboot` partition fails.