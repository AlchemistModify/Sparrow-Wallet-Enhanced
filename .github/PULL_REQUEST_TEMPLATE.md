## What

Closes #

## Type

- [ ] Vault / portable
- [ ] Batch PSBT
- [ ] Coin control / presets
- [ ] Device transport
- [ ] Server
- [ ] UI / CLI / build

## Invariants

- [ ] Change verification still blocks finalisation
- [ ] Batch rows validated and rejections listed
- [ ] Portable mode writes only inside the vault folder
- [ ] Fingerprint change still halts signing

## Checks

- [ ] `.\gradlew.bat test` passes
- [ ] PSBT fixture added for transaction logic
- [ ] Tested on regtest and mainnet (small amount)
- [ ] Changelog entry under *Unreleased*
