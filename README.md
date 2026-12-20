# io.github.yarbtu.devicespoof# DeviceSpoof

An Xposed / LSPosed module for per-app device information spoofing.

## Features

- Device Build props: brand, manufacturer, model, device, product, board, hardware, display, build ID, bootloader, fingerprint, serial
- Device identifiers: Android ID, IMEI (slot 1 / slot 2), MEID
- Network: Wi-Fi MAC / BSSID / SSID, Bluetooth MAC
- SIM / carrier: SIM operator (MCC+MNC), operator name, country ISO (flag), subscriber ID (IMSI), ICCID, phone number
- Location & system: GPS latitude / longitude, timezone, locale
- Per-app configuration: each target app can have its own independent profile (or inherit the default profile)
- Offline model presets and map-based GPS picker inside the manager app

## Compatibility

- Android 10+ (API 29+)
- LSPosed (libxposed API 101)

## Install

1. Download the signed APK from the [latest release](https://github.com/yarbtu/DeviceSpoof/releases).
2. Install the APK, then enable **DeviceSpoof** in LSPosed and select the target apps (scope).
3. Open the manager app, configure the fields you want to spoof, select the effective apps, and save.
4. Force stop and reopen the target app.

## Links

- Source code: https://github.com/yarbtu/DeviceSpoof
- Releases: https://github.com/yarbtu/DeviceSpoof/releases
