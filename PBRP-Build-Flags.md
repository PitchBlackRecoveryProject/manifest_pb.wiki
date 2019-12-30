This section provides custom PBRP Build Flags that can be used while building for devices. These flags are expected to used inside `BoardConfig.mk` of your device tree.

PBRP Official Support
======
Using this flag a device can be marked for official build and hence auto deployment of the build (if proper rights).

`PB_OFFICIAL := TRUE`
> **NOTE**: Official flags are always tested against the device tree for verification.

PBRP GO Support
======
PBRP GO is a lite version of the real PBRP for devices like mtk which have limited recovery partition size. The recovery built will only support limited themes.

`PB_GO := TRUE`

Disable dm-verity by default
======
dm-verity is enabled by default in PBRP, this build flag disables that by default.

`PB_DISABLE_DEFAULT_DM_VERITY := TRUE`

Force Use of `dd` for Flashing Recovery 
======
There are many old devices (like mt65xx variants) which follow traditional approach to flash recovery which can cause issues while flashing. **This is a EXPERIMENTAL flag, enable only if u are facing the same kind of issue.**

`PB_FORCE_DD_FLASH := TRUE`