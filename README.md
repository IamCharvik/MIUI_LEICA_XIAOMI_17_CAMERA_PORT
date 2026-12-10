# MIUI Camera Port for Stone | Leica Edition

A port of Xiaomi's MIUI Camera for **Stone**, bringing the native MIUI photography experience to AOSP-based custom ROMs, featuring Leica color profiles, advanced camera modes, and Electronic Image Stabilization (EIS).

**Ported and maintained by:** [Elija (@elija016)](https://t.me/elija016)

## ✅ Working Features

- Rear Photo
- Front Photo
- Ultrawide
- Macro
- Rear Portrait
- Front Portrait
- Rear Video
- Front Video
- Slow Motion
- Documents
- Pro Video
- Short Film / Vlog Pro (Nostalgia Template)
- Electronic Image Stabilization (EIS)
- Leica Authentic
- Leica Vibrant

## Requirements

- Supported device: Stone
- AOSP-based custom ROM
- Magisk, KernelSU / KernelSU Next, or a compatible custom recovery
- Compatible mounting metamodule for KernelSU versions that require one

**Note:** Root access is not mandatory. Users without root can install the recovery-flashable version.

## Installation

### Magisk

1. Download the MIUI Camera module ZIP from the Releases section.
2. Open Magisk Manager.
3. Navigate to the **Modules** section.
4. Tap **Install from storage**.
5. Select the downloaded module ZIP.
6. Reboot your device.
7. Open MIUI Camera and grant the required permissions.

### KernelSU / KernelSU Next

1. Download a compatible mounting metamodule, such as [Meta OverlayFS](https://github.com/KernelSU-Modules-Repo/meta-overlayfs/releases).
2. Open KernelSU Manager.
3. Install the metamodule from the Modules section.
4. Reboot your device.
5. Download and install the MIUI Camera module ZIP.
6. Reboot your device again.
7. Open MIUI Camera and grant the required permissions.

> **Note:** If a compatible mounting metamodule is already installed, skip steps 1–4.

### Custom Recovery (Rootless Installation)

If you prefer to keep your device unrooted, you can install MIUI Camera directly through a compatible AOSP or custom recovery.

1. Download **`MIUI_LEICA_CAM_STONE_RECOVERY.zip`** from the Releases section.
2. Reboot your device into recovery mode.
3. Flash the downloaded ZIP using your recovery's installation or ADB sideload option.
4. Once the installation is complete, reboot into the system.
5. Open MIUI Camera and grant the required permissions.

> **Note:** This installation method does not require Magisk, KernelSU, or any mounting metamodule. You may need to reflash the ZIP after updating or reinstalling your ROM.

## Uninstallation

### Magisk / KernelSU

1. Open Magisk or KernelSU Manager.
2. Remove the MIUI Camera module from the Modules section.
3. Reboot your device.

### Custom Recovery

Recovery-based installations cannot be removed through a root manager. Depending on your ROM and the installation method, restoring a clean ROM backup or reinstalling the ROM may be required.

## Bug Reporting

When reporting an issue, please include:

- ROM name and Android version
- Installation method
- Root solution and version (if applicable)
- Description of the issue
- Relevant logcat

Report issues through GitHub Issues or Telegram.

## Credits

- **Xiaomi** — Original MIUI Camera application.
- **Leica** — Leica imaging profiles.
- **Elija** — Camera porting, fixes, and maintenance.

## Disclaimer

This is an unofficial MIUI Camera port and is not affiliated with Xiaomi or Leica. Compatibility may vary depending on your ROM and Android version.

Install at your own risk.

## Contact

**Developer:** Elija  
**Telegram:** [@elija016](https://t.me/elija016)

If you appreciate my work, consider giving this repository a ⭐.
