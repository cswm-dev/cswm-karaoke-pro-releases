# Installing CSWM Karaoke PRO on Android

**Status:** The official APK is not public yet. Follow these steps only after the approved GitHub Release has been published.

## Before you install

1. Open the official repository: https://github.com/cswm-dev/cswm-karaoke-pro-releases
2. Open **Releases** and select the approved version `v1.0.4` when available.
3. Download the APK asset named `CSWM_Karaoke_PRO_v1.0.4_B0007_RC05.apk`.
4. Check the SHA-256 digest against [SHA256SUMS.txt](SHA256SUMS.txt). Do not install a file with a different digest.

## Install

1. On your Android phone, open the downloaded APK.
2. If Android requests permission to install from that source, review the prompt and allow it only for the source you trust.
3. Complete the Android installer prompts.
4. Open CSWM Karaoke PRO and confirm it launches and loads its song catalog.

**Android requirement:** The APK declares minimum Android SDK 24 (Android 7.0). Device compatibility and behavior may vary.

## Existing installation

The package ID is `com.comesingwithme.karaoke`. Android normally requires the same signing identity for an in-place upgrade. **Do not uninstall an existing installation merely to bypass a signature mismatch**; doing so can remove locally stored app data. Report a signature mismatch before proceeding.

## Verify on Windows (PowerShell)

Run in the directory containing the downloaded APK:

```powershell
(Get-FileHash .\CSWM_Karaoke_PRO_v1.0.4_B0007_RC05.apk -Algorithm SHA256).Hash
```

Expected digest:

```text
B3C750691544D36ED914F5A72D2BBBA21F368CAB00F11563DB68BC6E2E90BD50
```

## Important

- Install only a release asset from the official repository.
- GitHub's **Code > Download ZIP** is not the Android app.
- Never share login credentials or private data in public issue reports.
