# VoltageOS 17 for Motorola G57 Power (mumba)

The device tree and sm6450 common tree from [Motorola-Vespera](https://github.com/Motorola-Vespera),
ported from Infinity-X to **VoltageOS 17** (Android 17), with the full upstream history kept.

| Branch | Contents |
| --- | --- |
| `main` | `device/motorola/mumba`: device tree (VoltageOS port) + this build kit |
| `sm6450-common` | `device/motorola/sm6450-common`: common tree (VoltageOS port) |
| `moto-elysia` | Older port based on the moto-elysia tree (backup only) |

Firmware base: **A171WAAM (Android 17)**. Update the phone to the latest stock Android 17 firmware before flashing.

## What changed in the port

**Device tree (`main`)**
- `infinity_mumba.mk` → `voltage_mumba.mk`: inherits `vendor/voltage/config/common_full_phone.mk`, product `voltage_mumba`
- Dolby is optional. It is only inherited when `hardware/dolby` is synced.

**Common tree (`sm6450-common`)**
- `vendor/lineage` / `device/lineage` / `hardware/lineage` paths → VoltageOS equivalents (reserved size, libperfmgr sepolicy, power HAL)
- Dolby sepolicy and Dolby audio effects are only used when `hardware/dolby` is synced. Otherwise a Dolby-free `audio_effects_config` ships.
- `lineage.dependencies`: dropped the non-public Dolby entry and fixed invalid JSON

Everything else (kernel, blobs, HALs, Parts, GameBar) is unchanged from Motorola-Vespera.

### Known differences from the Infinity-X build
- **No Dolby Atmos** unless you add a `hardware/dolby` repo to `mumba.xml`. The Parts app hides the Dolby entry automatically.
- **Vanilla** (no Google apps).
- The kernel (`lineage-24.0` branch) includes **BakaSU + SUSFS** (kernel-level root), as in the upstream build.

## Requirements

- Ubuntu 22.04 or 24.04, x86_64
- 32 GB RAM or more (16 GB works with 32 GB swap, but slowly)
- 400 GB or more free **SSD** space
- A fast, stable connection (the sync is 100+ GB)

A cloud VM (for example 16 vCPU / 64 GB RAM / 500 GB SSD) builds in about 2–3 hours, plus about 20 minutes for the kernel.

## Build

```bash
curl -fsSL https://raw.githubusercontent.com/abhiseksarmah-code/voltage_mumba/main/voltage/build.sh | bash
```

Options (set as environment variables): `SRC_DIR=~/voltage`, `VARIANT=userdebug|user|eng`, `SKIP_DEPS=1`.

Manual equivalent:

```bash
repo init -u https://github.com/VoltageOS/manifest.git -b 17 --git-lfs --depth=1
mkdir -p .repo/local_manifests
curl -fsSL https://raw.githubusercontent.com/abhiseksarmah-code/voltage_mumba/main/voltage/mumba.xml \
     -o .repo/local_manifests/mumba.xml
repo sync -c -j$(nproc) --force-sync --no-clone-bundle --no-tags
source build/envsetup.sh
brunch mumba userdebug
```

Output: `out/target/product/mumba/VoltageOS-*.zip`, plus `boot`, `init_boot`, `vendor_boot`, `dtbo` and `recovery` images.

## Flashing

> Unlocked bootloader required. This wipes data. Back up first.

```bash
adb reboot bootloader
fastboot flash boot_a        boot.img        && fastboot flash boot_b        boot.img
fastboot flash init_boot_a   init_boot.img   && fastboot flash init_boot_b   init_boot.img
fastboot flash vendor_boot_a vendor_boot.img && fastboot flash vendor_boot_b vendor_boot.img
fastboot flash dtbo_a        dtbo.img        && fastboot flash dtbo_b        dtbo.img
fastboot flash recovery_a    recovery.img    && fastboot flash recovery_b    recovery.img
fastboot reboot recovery
```

In recovery: **Factory reset → Format data**, then **Apply update → Apply from ADB**:

```bash
adb sideload VoltageOS-*.zip
```

Reboot.

## Credits

Device, common, kernel, vendor and GameBar: [Motorola-Vespera](https://github.com/Motorola-Vespera) (n0escape-exe, lostsignal-502, NoCache-69, Alexey Shelby and contributors).
`hardware/motorola`: [LineageOS](https://github.com/LineageOS). ROM: [VoltageOS](https://github.com/VoltageOS).
