# CSWM Karaoke PRO v1.0.4 — Release Candidate B0007 / RC05

**Status: Prepared; not yet published.**

## Release identity

- Package: `com.comesingwithme.karaoke`
- Version: `1.0.4` (version code `7`)
- Candidate: `B0007 / RC05`
- APK asset: `CSWM-Karaoke-PRO-v1.0.4.apk`
- Size: `64,777,970 bytes`
- SHA-256: `B3C750691544D36ED914F5A72D2BBBA21F368CAB00F11563DB68BC6E2E90BD50`

## Verification summary

- The candidate APK's SHA-256 matches the approved release checksum.
- Archive integrity and basic Android manifest checks were reviewed.
- Targeted inspection found build-time Dart path metadata in the native Flutter libraries; it was classified as a low-risk metadata disclosure, not a credential.
- A basic scan found no matches for several common secret formats. This is **not** a guarantee that the app has no vulnerabilities or secrets.
- Prior Phone B functional acceptance was reported for this candidate.

## Publication gate

**Not yet approved for public distribution.** Confirm original signing-certificate continuity, owner acceptance of residual build-path disclosure, and final release authorization before publishing.

## Installation

See [INSTALLATION.md](INSTALLATION.md).

## Scope

This release does **not** include the deferred Auto Sync V2 adaptive quota optimization. The existing synchronization workflow is being retained.

## Internal artifact traceability

The original approved build artifact is `CSWM_Karaoke_PRO_v1.0.4_B0007_RC05.apk`. The public asset name `CSWM-Karaoke-PRO-v1.0.4.apk` is a filename-only change; the APK bytes, package, version code, and signature must remain unchanged.
