# Contributing

Wallet code is unforgiving: a convenience change can cost someone coins. Read the invariants before the style guide.

## Invariants

* Nothing is finalised without on-device change verification (or an explicit override with a warning).
* Batch rows are validated before they leave the import step; rejected rows are always listed.
* Portable mode writes only inside the vault folder — no AppData, no registry.
* Fingerprint changes stop the signing flow.
* Server responses are cross-checked when checksum mode is on.

## Code

1. Branch from `main`.
2. `.\gradlew.bat test` must pass; new transaction logic needs a unit test with a fixture PSBT.
3. One topic per PR. UI changes get a screenshot.
4. Batch import changes need a CSV fixture with malformed rows.

## Commits

`vault: …` · `batch: …` · `device: …` · `server: …` · `ui: …` · `build: …`

## Licence

Apache-2.0. Contributions are accepted under the same terms.
