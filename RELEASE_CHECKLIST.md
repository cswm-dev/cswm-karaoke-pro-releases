# CSWM Karaoke PRO — Publication checklist

This is an **internal preparation checklist**. Remove or revise internal-only notes before making this document public, if necessary.

## Artifact

- [x] Approved APK filename and version identified: `CSWM-Karaoke-PRO-v1.0.4.apk`
- [x] APK byte size verified: `64,777,970`
- [x] APK SHA-256 verified: `B3C750691544D36ED914F5A72D2BBBA21F368CAB00F11563DB68BC6E2E90BD50`
- [x] Read-only static inspection performed
- [x] Compared B0006 and B0007 with Android SDK 36.0.0 apksigner; both verify and share signing certificate SHA-256 `AB690C4B3116E4D56E7EAADB819C449C34C4FE7E4A79E9DD553F29093AD3E4F3`
- [ ] Record owner acceptance of residual embedded build-path metadata

## GitHub

- [x] Dedicated release repository created
- [x] Private repository access verified
- [x] README and installation instructions prepared
- [x] Checksum file and release notes prepared
- [ ] Review all public-facing wording and support details
- [ ] Obtain explicit approval to change repository visibility to Public
- [ ] Obtain explicit approval to upload the exact approved APK as a GitHub Release asset
- [ ] Confirm public download link and checksum after publication

## Product

- [x] Owner reported current Auto Sync functioning acceptably
- [x] Adaptive Auto Sync V2 optimization deferred until after release
- [ ] Confirm owner sign-off on previously accepted Phone B results and any known functional limitations
- [ ] Confirm no new blocking issue has arisen since device acceptance

## Boundaries

- No private source code, secrets, signing keys, Firebase admin credentials, or internal recovery bundles in this repository.
- Do not rebuild or re-sign B0007 without a separate change-control decision.
- Do not modify production Firebase, Auto Sync, or song catalog as part of release documentation.
- Do not mark the release complete until the public asset is accessible and its checksum matches.

- [ ] Confirm renamed public asset `CSWM-Karaoke-PRO-v1.0.4.apk` still has the approved SHA-256 before publishing.
