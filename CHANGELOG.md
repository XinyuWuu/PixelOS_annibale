# Changelog

Newest first. Each release lists user-visible changes; the source history is in the repos listed in the README.

## 20261229-0824

- Android 17 QPR2 (PixelOS 17.2), security patch level 2026-12-05: app lock, network traffic indicator, new Pixel Launcher and
  Pixel apps.
- New: **Kixel**, a second Home app with KISS search (apps, contacts, settings, shortcuts, calculator, web), a Grid and a List
  drawer, gestures, a separate dock size, backup and restore. Pixel Launcher stays the default; choose under Settings >
  Default Home app. Recents follows the chosen Home after a restart.
- Play Integrity: PixelOS's own spoofing is now included (Settings > System > Spoofing). The first release had it turned off.
- Same stock firmware and kernel as before (CN HyperOS OS4.0.6.0.XPKCNXM).
- Fixed: the Updater can install updates. The first release's Updater cannot, so **install this version in recovery**
  (`adb sideload`, without the factory reset; see the README).
- Includes PixelOS's fixes up to 2026-12-26, among them a lock screen crash with patterns larger than 3x3.
- There is no way back to 20261127-1140 without erasing the data.

## 20261127-1140

- PixelOS 17 (Android 17) on the CN HyperOS OS4.0.6.0.XPKCNXM vendor and firmware (included in the zip).
- HyperOS Camera 6.7 with watermarks, filters and the auxiliary lenses.
- Mainland China: operator names, connectivity probe, 5G SA, signal bars, China Telecom carrier config,
  Alipay (IFAA) and WeChat (Soter) fingerprint payment.
- Charging controls in Settings > Battery and Quick Settings: bypass charging (in games or now), charge limit;
  battery anti-aging service.
- Stock performance, thermal and audio configuration; OZO noise suppression; LunarisDolby.
- Built-in Updater for OTA updates.
