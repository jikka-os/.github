<p align="center">
  <img src="./banner.svg" alt="JikkaOS Banner" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Android-17-E02437?style=for-the-badge&logo=android&logoColor=white" />
  <img src="https://img.shields.io/badge/Base-Resurrected%20Remix%2017.0-111114?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Theme-Red%20%26%20Black%20AMOLED-E02437?style=for-the-badge" />
</p>

## What is JikkaOS?

**JikkaOS** is a custom Android 17 ROM built on top of **Resurrected Remix 17.0 (LineageOS 24.0)** with a cohesive **crimson red (`#E02437`) & pure AMOLED black** look out of the box, **PikaOS wallpapers**, custom boot animation, lean bundled GApps, and curated power-user utilities.

### Highlights
- **Red & Black AMOLED Styling:** Dark Mode enabled on first boot, `#E02437` crimson accent, full **Remixer** customization engine (107 lockscreen clocks, 13 QS looks, Now Bar, Flatline, Nightstand, Game Space), and custom 1080×2400 red-on-black **JikkaOS** boot animation.
- **PikaOS Wallpapers:** `Wallpaper_PikaOS_Parrot_8K` default boot wallpaper + all 29 PikaOS wallpapers bundled in `JikkaWallpapers`.
- **Bundled Essentials:** Lean GMS (`gms_pico`), BSG GCam (`MGC_9.4.103_V43_snap`), [MKM](https://github.com/zenithblue-oss/mkm), [ApexCore](https://github.com/zenithblue-oss/apexcore), and [DeviceInsight](https://github.com/zenithblue-oss/DeviceInsight).

---

## Repositories

| Repository | Purpose |
| --- | --- |
| [`jikkaos_manifest`](https://github.com/jikka-os/jikkaos_manifest) | Repo manifest (forked from `ResurrectedRemixOS/manifest`, branch `rr-17.0`) |
| [`vendor_jikka`](https://github.com/jikka-os/vendor_jikka) | JikkaOS overlays, boot animation, PikaOS wallpapers, and bundled apps |
| [`vendor_rr`](https://github.com/jikka-os/vendor_rr) | Resurrected Remix vendor fork with JikkaOS branding |
| [`android_device_realme_samurai`](https://github.com/jikka-os/android_device_realme_samurai) | Realme X2 Pro (`RMX1931` / `samurai`) device tree |
| [`android_kernel_realme_sm8150_qpr2`](https://github.com/jikka-os/android_kernel_realme_sm8150_qpr2) | Realme X2 Pro (`sm8150`) 4.14.357-openela kernel with Android 17 Clang 22 fixes |
| [`android_packages_apps_RealmeParts`](https://github.com/jikka-os/android_packages_apps_RealmeParts) | Realme device settings |
| [`vendor_lunaris_dolby`](https://github.com/jikka-os/vendor_lunaris_dolby) | Dolby Atmos prebuilts (with fixed `odm/lib64` path) |

---

## Quick Start (Realme X2 Pro — `samurai`)

```bash
mkdir jikkaos && cd jikkaos
repo init -u https://github.com/jikka-os/jikkaos_manifest.git -b rr-17.0 --git-lfs --depth=1

# Copy the samurai local manifest
mkdir -p .repo/local_manifests
cp .repo/manifests/local_manifests_examples/samurai.xml .repo/local_manifests/

# Sync sources
repo sync -c -j8 --force-sync --no-clone-bundle --no-tags --optimized-fetch --prune

# Fetch BSG GCam APK (excluded from git due to 100 MB limit)
./vendor/jikka/apps/fetch_gcam.sh

# Unpack PrebuiltGmsCoreVic.apk from EROFS APEX (for Linux 4.14 kernels)
./vendor/jikka/gms/extract_gmscore.sh

# Build
source build/envsetup.sh
breakfast samurai
mka bacon
```
