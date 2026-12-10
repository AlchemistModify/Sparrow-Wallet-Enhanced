# Security policy

## Supported versions

| Version | Supported |
|---|---|
| 2.4.x | ✅ |
| 2.3.x (upstream) | upstream tracker |

## Reporting

Private advisory (*Security → Advisories*). Do not post seeds, xprvs or PSBTs with signature material — public keys and addresses are fine.

Include: version, wallet type, device, whether portable vault mode was active.

In scope: vault key sealing and unlock, portable path handling, device transport, server checksum bypass, batch validation gaps, updater trust.

## Targets

Ack 24 h · assessment 5 days · fix 10 days for high severity. Key-handling bugs jump the queue.

## Critical class

* Any path where a private key or seed reaches disk unencrypted without consent.
* Any device flow that can sign without showing the change output.
* Any server response accepted without the checksum cross-check when it is enabled.

## Build provenance

* Tag linked in release notes; build on a clean VM (Windows 11 23H2, Temurin JDK 21 pinned).
* Bundled JRE checksum published alongside the artefacts.
* Developer signing certificate fingerprint in `docs/signing.md`; verify it independently.
* `SHA256SUMS.txt` per release, SHA-256 sums in each release note.
