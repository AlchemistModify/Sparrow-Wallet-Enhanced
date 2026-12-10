# Changelog

All notable changes to **Sparrow Wallet — Enhanced**.
Format: Keep a Changelog · SemVer. Fork history starts at 2.4.0.

## [Unreleased]

### Added

### Changed

### Fixed

## [2.4.1] — 2026-12-08

### Added
- Device journal: attach, psbt hand-off, signature and change-verification events in one timeline.
- Fingerprint pinning with hard stop on change.
- Batch presets (*Privacy first*, *Fee saver*, *Consolidate dust*).
- Row validation report for batch imports (checksum, script type, dust, duplicates).

### Fixed
- Portable mode still wrote the server height cache to `%LOCALAPPDATA%` when launched from a UNC path.
- *Eject safely* could return before open file handles were flushed.

### Changed
- Change verification on device is pre-ticked and blocks finalisation.
- Installer signed.

## [Unreleased]

### Added

### Changed

### Fixed

## [2.4.0] — 2026-11-26

### Added
- Portable vault mode (DPAPI-sealed key, no registry, no AppData).
- Batch PSBT: CSV / line import, one fee, one signing round, 6-output cap for QR-only devices.
- UTXO health view (dust, stale, KYC-exposed, long-unconfirmed).
- Multi-wallet dashboard.
- Bundled JRE; `--vault`, `--portable`, `--export-batch`, `--import-psbt`.
- Server checksum cross-check against two extra servers.

### Changed
- Update check is opt-in on portable builds.
- Vault path configurable per wallet set.

## Upstream baseline (inherited)

* 2.3.0 — 2026-09-12 — PSBT v2 fields.
* 2.2.4 — 2026-07-01 — Trezor Safe 5 support.
