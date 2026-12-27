# Install CSWM Karaoke PRO on Android

This guide covers the official **v1.0.4** Android APK release.

## 1. Download the APK

1. Open the [official v1.0.4 release page](https://github.com/cswm-dev/cswm-karaoke-pro-releases/releases/tag/v1.0.4).
2. Expand **Assets** if needed.
3. Tap **`CSWM-Karaoke-PRO-v1.0.4.apk`** to download.
4. Wait for the download to finish.

**Do not select GitHub's Code → Download ZIP**; that archive is not the app installer.

## 2. Install on Android

1. Open the downloaded APK from your browser's downloads or your phone's Files app.
2. Review any Android security prompt. If prompted to allow installation from that source, enable it only if you trust the source and intend to install this APK.
3. Tap **Install** and wait for completion.
4. Open **CSWM Karaoke PRO** and check that the song catalog loads.

**Minimum Android version:** Android 7.0 (API 24). Installation and playback may vary by device and connectivity.

## Updating an existing installation

For an in-place update, Android requires a compatible package name and signing identity, plus a higher version code than the currently installed version. This release uses package `com.comesingwithme.karaoke` and version code `7`.

If Android reports a signature conflict or refuses the update, **do not immediately uninstall the existing app**. Uninstalling may delete local app data. Check the installed app version and contact support.

GitHub Releases downloads do **not** automatically update installed Android apps. Check the [latest releases page](https://github.com/cswm-dev/cswm-karaoke-pro-releases/releases/latest) for future versions.

## Verify the downloaded APK (optional, recommended)

Expected SHA-256:

```text
B3C750691544D36ED914F5A72D2BBBA21F368CAB00F11563DB68BC6E2E90BD50
```

On Windows, open PowerShell in the folder containing the downloaded APK and run:

```powershell
(Get-FileHash .\CSWM-Karaoke-PRO-v1.0.4.apk -Algorithm SHA256).Hash
```

The output should match the expected checksum exactly. You can also consult [SHA256SUMS.txt](SHA256SUMS.txt).

## Safety

- Download only from the official GitHub repository and release page.
- Do not install an APK if its checksum differs from the published value.
- Do not share private account information in public issue reports.
