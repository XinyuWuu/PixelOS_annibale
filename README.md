# PixelOS for Redmi K90 (annibale)

PixelOS 17 (Android 17) for the **Redmi K90, China model 2510DRK44C** (Snapdragon 8 Elite, `annibale`).
Personal, unofficial project, provided as is. Tested only on the device listed below.

Downloads: all files (ROM zip, incremental update, `recovery.img`) are on
[SourceForge](https://sourceforge.net/projects/pixelos-annibale/files/seventeen/); each [release](https://github.com/XinyuWuu/PixelOS_annibale/releases) here has the
notes, the SHA-256 checksums and the download links.
Changes: [CHANGELOG.md](CHANGELOG.md).

## Device and firmware

- Tested on the CN Redmi K90 (2510DRK44C). Other models of the same hardware (POCO F8 Pro 2510DPC44G, global
  firmware) are not tested.
- Built on stock HyperOS **CN OS4.0.6.0.XPKCNXM**. The zip contains that release's firmware, so the phone's
  firmware always matches the ROM. Anti-rollback index 1, as stock.
- Stock kernel (GKI 6.6), SELinux enforcing, user build, not rooted. The build reports its real identity; it does
  not spoof Play Integrity.
- Tested with the [WildKernels GKI](https://github.com/WildKernels/GKI_KernelSU_SUSFS) boot image (6.6.118-android15-Wild, KernelSU):
  it boots and works on this ROM.

## Features

- HyperOS Camera 6.7 (the stock app, adapted): watermarks, filters, auxiliary lenses.
- Mainland China: operator names, Xiaomi connectivity probe, 5G SA, signal bars and China Telecom carrier config as
  on stock; Alipay (IFAA) and WeChat (Soter) fingerprint payment.
- Charging, in Settings > Battery and Quick Settings: bypass charging (in games or now; the charger powers the
  phone, the battery rests), charge limit; Xiaomi battery anti-aging service.
- Performance and thermal behaviour from stock (normal profile, game profile in games), battery saver caps.
- Audio and Bluetooth configuration from stock, LHDC, OZO noise suppression, Dolby with the LunarisDolby UI.
- OTA updates with the built-in Updater (Settings > System > Updater).

## Known issues

- HyperOS Camera: MIUI cloud features, MiMotion and display tuning are not available; Motion Photo playback depends
  on the gallery app.

## Install

Requirements: unlocked bootloader, a recent [platform-tools](https://developer.android.com/tools/releases/platform-tools)
(adb/fastboot), and a backup: the first install erases all data.

First install (from HyperOS or another ROM):

1. Download the zip and `recovery.img` of the same release from SourceForge and check their SHA-256.
2. In fastboot: `fastboot flash recovery recovery.img`, then `fastboot reboot recovery`.
3. In recovery: Factory reset > Format data/factory reset.
4. Apply update > Apply from ADB, then on the computer: `adb sideload PixelOS_annibale-<version>.zip`.
   The install takes about 25 minutes. The computer's progress stops at about 94 % while the phone finishes;
   that is normal. A `libfs_mgr ... linear_lookup permission denied` line on the screen is harmless.
   It is done when the phone asks whether to reboot to recovery to install additional packages: answer No.
5. Reboot system. The zip installs to the other slot; the phone boots from it.

Updates keep your data: use the Updater, or sideload the newer zip in recovery without the factory reset. On the
previous release the Updater offers a small incremental update instead of the full zip.

Custom recoveries (OrangeFox, TWRP) that can decrypt `/data` should be able to install the zip from internal
storage, since it is a standard full A/B payload; this is not tested. Coming from another ROM, install the zip first
and then format data (formatting deletes the zip).

Every install and every update (full zip, incremental or Updater) also writes this ROM's recovery, so a custom
recovery is replaced each time; reflash it afterwards if you want to keep it. The ROM itself does not depend on
which recovery is installed.

## Source

| Repo | What |
|---|---|
| [local_manifests](https://github.com/XinyuWuu/local_manifests) | repo manifest for PixelOS; build steps in its README |
| [android_device_xiaomi_annibale](https://github.com/XinyuWuu/android_device_xiaomi_annibale) | device tree |
| [android_vendor_annibale](https://github.com/XinyuWuu/android_vendor_annibale) | product layer (no proprietary files): PixelOS product, DeviceControl (charging and performance controls), Updater feed |
| [android_frameworks_av](https://github.com/XinyuWuu/android_frameworks_av), [android_frameworks_base](https://github.com/XinyuWuu/android_frameworks_base) | PixelOS forks with camera, media and Play Integrity changes |
| [android_device_qcom_sepolicy_vndr](https://github.com/XinyuWuu/android_device_qcom_sepolicy_vndr) | LineageOS fork, one rule for the camera DSP |

Kernel and vendor trees are generated from the stock CN OTA by `extract-os4.sh` in the device tree.

## Credits

[PixelOS](https://github.com/PixelOS-AOSP) and [LineageOS](https://github.com/LineageOS); the
[xiaomi-annibale](https://github.com/xiaomi-annibale) community device, kernel and hardware trees;
[ramshell688](https://gitlab.com/ramshell688)'s
[vendor tree](https://gitlab.com/ramshell688/proprietary_vendor_xiaomi_annibale);
[soytony](https://github.com/soytony) for the HyperOS Camera, display and network work this ROM builds on
([his annibale device tree](https://github.com/soytony/android_device_xiaomi_annibale)); crDroid's
[LunarisDolby](https://github.com/crdroidandroid/android_packages_apps_LunarisDolby).
