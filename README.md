# Proprietary Vendor Blobs for Motorola Moto G31 (`coful` / `cofud`) — `lineage-24.0` (Android 17)

<p align="center">
  <img src=".github/coful.jpg" alt="Motorola Moto G31 (coful / cofud)" width="600" />
</p>

Pre-extracted vendor blobs from stock firmware `motorola/coful_g/coful:12/S3RWBS32.125-29-2-4-3/3c754f:user/release-keys`, carried forward from `lineage-23.2` for **Android 17 (`CP2A` / LineageOS 24.0)** bring-up.

## Available Branches
| Android | ROM | Vendor Tree Branch | Device Tree Branch |
|---|---|---|---|
| Android 13 | LineageOS 20.0 / crDroid 9 | `lineage-20` | `lineage-20`, `crdroid-9` |
| Android 14 | LineageOS 21.0 / Evolution X 9.x | `lineage-21` | `lineage-21`, `evox-14` |
| Android 15 | LineageOS 22.2 / Project Infinity-X 2.9 | `lineage-22.2` | `lineage-22.2`, `infinityx-15` |
| Android 16 | LineageOS 23.2 / Project Infinity-X 3.12 | `lineage-23.2` | `lineage-23.2`, `infinityx-16` |
| Android 17 | LineageOS 24.0 (WIP bring-up) | `lineage-24.0` | `lineage-24.0` |

## Compatible Device Tree Branch
- [`lineage-24.0`](https://github.com/Gamehacker271/android_device_motorola_coful/tree/lineage-24.0) (LineageOS 24.0)

## Key Adaptations (from `lineage-23.2`)
- Migrated vendor shared library prebuilts to `prebuilt_renderscript_bitcode` to resolve Soong/Ninja `symbols/vendor/lib(64)/*.so` collisions.
- Redirected Android 12 vendor ELFs to ABI compatibility shims/symlinks provided by `DeviceTree`:
  - `libbs33.so` (`libbase` `std::string_view` shims)
  - `libtinyxml3.so` (`libtinyxml2-v34` for `sizeof(XMLDocument)` compatibility)
  - `libu32.so` (`DT_NEEDED[0]` in `mtkfusionrild` to prevent `libmtkutils` interposition)
  - `libstagefright_foundat_33.so` (`libstagefright_foundation-v33` for A12 `AHandler` ABI compatibility)
- Reordered `DT_NEEDED` in `android.hardware.media.c2@1.2-mediatek` (`32`/`64`-bit) so `libcodec2_mtk_c2store.so` loads first.
- Dropped `libcodec2_hidl_plugin`, `libstagefright_bufferpool@2.0.1`, and obsolete `motorola.hardware.health@2.0-service`.

## Usage
Already referenced by `local_manifests/coful.xml` at `vendor/motorola/coful` (`revision="lineage-24.0"`). All files are under GitHub's `100 MiB` limit (no Git LFS required).
