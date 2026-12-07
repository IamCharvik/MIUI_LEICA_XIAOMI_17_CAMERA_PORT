# Xiaomi 17 Pudding Camera port for AOSP

Unofficial MIUI/Leica Camera port, adapted for the Sunstone camera stack on a unified Gemstone AOSP ROM.

**[Download the flashable all-in-one ZIP](https://github.com/IamCharvik/MIUI_LEICA_XIAOMI_17_CAMERA_PORT/releases/download/v0.1.9-combined-test/PuddingCamera-Sunstone-v0.1.9-ALL-IN-ONE-TEST.zip)** · [Release notes](https://github.com/IamCharvik/MIUI_LEICA_XIAOMI_17_CAMERA_PORT/releases/tag/v0.1.9-combined-test)

Current package: **v0.1.9-combined-test**, containing **APK23a**. The ZIP is a GitHub Release asset, not part of the Git checkout. Download the named module ZIP; GitHub's automatically generated **Source code** archives are not flashable modules.

## Compatibility

- Tested hardware: Sunstone running a unified Gemstone AOSP ROM.
- Installer requires Android 17 / SDK 37, ARM64 with the ARM32 runtime, and the checked vendor camera/native-library versions.
- Physical Moonstone and other devices have not been tested. A shared device tree or an exposed mode alone does not establish compatibility.
- KernelSU or Magisk is required. The installer checks the native stack and aborts if it differs; retain these checks.

This is a **test release**. APK23a and the same native dependencies worked together on the test phone, but a fresh install of this merged v0.1.9 ZIP has not yet been device-tested. It passed 39 host installer scenarios and 8 permission-service scenarios.

## Install

1. Download `PuddingCamera-Sunstone-v0.1.9-ALL-IN-ONE-TEST.zip` from the release.
2. Verify its SHA-256 against `SHA256SUMS` below or the release checksum asset.
3. Disable unrelated/older Camera replacement modules and reboot before installing if they conflict. The installer detects the checked previous Camera modules.
4. Install the module ZIP through KernelSU or Magisk while Android is running, then reboot.
5. Open Camera and grant Camera, microphone and the media permissions it requests.

This package includes the Camera APK, Portrait model/native-access support, EIS compatibility and all four front-video mirror libraries. Separate model/EIS/native-access/mirror add-ons are not needed: recognized previous add-ons are disabled only after all combined preflight checks succeed. App data is preserved by the module.

If installation aborts, preserve the root-manager installation log. Additional native/ABI diagnostics are written to `Download/PuddingCamera-diagnostics` when preflight reaches that stage. To uninstall, disable/remove the module through your root manager and reboot.

## Included fixes and features

- Main Photo at 12 MP, physical 0.6× ultrawide and macro camera support.
- Rear native Portrait blur, aperture control, natural colours and orientation; front Portrait with model/DSP support.
- Front Photo/Portrait mirroring and saved front Video matching its preview when Mirror front camera is enabled.
- 1080p/30 Video and EIS compatibility, Pro Video controls and previously verified Nostalgia Short-film export.
- Silent 4× slow motion from 720p/120 capture with playback and save fixes.
- Documents crop/enhance, prompt thumbnails and Video-to-Documents session repair.
- Saved-photo Leica Authentic and software Vibrant adaptation, original Leica watermark options.
- 35 bundled Photo filters and six local Short-film resource sets.
- Beauty panel/save crash fixes, watermark colour-format repair and front Photo saving fixes.
- Internet permission removed, update paths disabled and 35 optional/undefined/sensitive permission requests removed. Four privileged grants remain for capture/media/wake/background launch.

## Verification limits

- Actual upright front HEVC mirror and rear recording/audio passed on APK23a; native AVC/HEVC mirror controls passed. Actual app AVC, Mirror OFF and landscape recording were not freshly tested.
- Earlier modes retain their previous test evidence; all were not repeated on APK23a. EIS quality has not been quantitatively remeasured.
- Actual Beauty smoothing strength remains unverified. Nostalgia export was tested; the other five Short-film exports were not.
- Vibrant uses a Xiaomi Leica Vivid software adaptation for saved rear SDR photos; exact Pudding ISP processing and live-preview matching are not claimed.

## Integrity

File: `PuddingCamera-Sunstone-v0.1.9-ALL-IN-ONE-TEST.zip`  
Size: **207,811,547 bytes**  
SHA-256:

```text
36a08dc45a65a1ad6f61f9dab65ca0dd54164cbc87bdb835e2808df8d255ff81
```

The APK uses a test signing key. Its SHA-256 is `d523aed94835a1751743ed96676f5322ff4ef7328c345487ef659ebabe0ad00f`. ZIP payload hashes, APK signature/alignment and archive integrity were checked before release preparation.

Xiaomi/Leica names and original Camera resources belong to their respective owners. This is an unofficial community port, not an official Xiaomi or Leica release.
