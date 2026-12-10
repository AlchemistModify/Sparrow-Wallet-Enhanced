<div align="center">
  <img src="assets/banner.svg" alt="Sparrow Wallet — Enhanced" width="100%">
</div>

<h1 align="center">Sparrow Wallet — Enhanced</h1>

<p align="center">
  <b>Self-custody with less friction: portable vault, batched PSBT payouts, hardware devices that just appear, coin control that is readable.</b>
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/Download-Latest%20Release-2ea44f?style=for-the-badge&logo=windows&logoColor=white" alt="Download latest release"></a>
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/Portable%20ZIP-No%20install-1f6feb?style=for-the-badge&logo=archive&logoColor=white" alt="Portable ZIP"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10/11 x64">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-2.4.1-38bdf8" alt="Version 2.4.1">
  <img src="https://img.shields.io/badge/license-Apache--2.0-blue" alt="Apache-2.0">
  <img src="https://img.shields.io/badge/upstream-Sparrow%202.3.0-lightgrey" alt="Upstream 2.3.0">
  <img src="https://img.shields.io/badge/mainnet%20only-bitcoin-orange" alt="Bitcoin">
</p>

> **Unofficial enhanced fork.** Built on **Sparrow Wallet** by *Craig Raw* and contributors (Apache-2.0). Not affiliated with the project. Credit and licence at the bottom.

---

## Why this fork

Sparrow is the best desktop wallet for people who actually want to hold their own keys — clean PSBT flow, honest coin control, real multisig. It is also Java, writes to `%APPDATA%`, and expects you to sign one transaction at a time on a hardware device.

Enhanced is a Windows build of the same wallet with the parts power users keep scripting around:

| | Upstream 2.3.0 | **Enhanced 2.4.1** |
|---|:---:|:---:|
| Full PSBT / multisig / coin control | ✅ | ✅ |
| Hardware wallet support | ✅ | ✅ auto-detect + fingerprint pinning |
| Portable vault (no AppData, no registry) | ❌ | ✅ |
| Batch payouts — 1 PSBT, 1 signature round | ❌ | ✅ |
| Coin-control presets with policy labels | ❌ | ✅ |
| UTXO health view (dust, stale, KYC-free) | ❌ | ✅ |
| Change output verified on device by default | ❌ | ✅ |
| Bundled JRE — nothing to install | ❌ | ✅ |
| Multi-wallet dashboard | ❌ | ✅ |

The wallet logic, cryptography and PSBT handling are upstream. This fork does not invent transaction rules — it removes the ceremony around them.

---

## Screenshots

<div align="center">
  <img src="assets/screenshot-wallet.svg" alt="Wallet overview with UTXO health" width="100%">
  <sub><b>Wallet.</b> Balance, keystore state and UTXO health on one screen. Dust is flagged, not buried.</sub>
</div>

<br>

<div align="center">
  <img src="assets/screenshot-batch.svg" alt="Batch PSBT payout" width="100%">
  <sub><b>Batch.</b> 14 recipients, one fee, one on-device confirmation, one change verification.</sub>
</div>

<br>

<div align="center">
  <img src="assets/screenshot-devices.svg" alt="Hardware device management" width="100%">
  <sub><b>Devices.</b> Auto-detected, fingerprints pinned, journal of every signing step.</sub>
</div>

---

## Download

<table>
  <tr>
    <td width="50%" align="center">
      <h3>Installer <code>.exe</code></h3>
      <p>Recommended. Bundled JRE, start-menu entry, optional file associations for <code>.psbt</code>.</p>
      <a href="../../releases/latest"><b>Sparrow-Wallet-Enhanced-Setup-2.4.1.exe</b></a><br>
      <sub>~9.7 MB · x64 · signed</sub>
    </td>
    <td width="50%" align="center">
      <h3>Portable <code>.zip</code></h3>
      <p>Unzip to a stick and run <code>Sparrow.exe</code>. Vault, config and logs stay in the folder, DPAPI-wrapped.</p>
      <a href="../../releases/latest"><b>Sparrow-Wallet-Enhanced-2.4.1-portable.zip</b></a><br>
      <sub>~10.9 MB · x64 · no install</sub>
    </td>
  </tr>
</table>

**Requirements:** Windows 10 21H2+ / Windows 11 · x64 · 300 MB free · Java is bundled (no separate install) · Bitcoin Core or a public server for chain data.

<details>
<summary><b>First launch: SmartScreen</b></summary>

**Windows protected your PC → More info → Run anyway.** One time; the installer is signed.

Sparrow verifies its own release hashes on startup, and this fork keeps that check enabled — if the build is tampered with, it says so before you touch a key.
</details>

---

## Quick start

1. Install or unzip, launch.
2. *File → New Wallet*. Choose a keystore (hardware, air-gapped, multisig, or a watch-only xpub).
3. Connect to a server: your own Bitcoin Core (recommended), or a public server from the built-in list.
4. Receive. Coin control shows every UTXO with maturity, origin and label.
5. Send with a preset (**Privacy first** / **Fee saver** / **Consolidate dust**) instead of hand-picking inputs.

Batch payouts: *Send → Batch PSBT*, paste `address,amount` lines or import CSV, check the flagged rows, export one PSBT.

---

## Batch PSBT — rules

* One fee for the whole set, one signature round, one change verification.
* Each row is validated: checksum, script type, dust threshold, duplicates.
* Rows added from your own labels are marked known; anything else gets an amber *verify out of band* flag.
* Rejected rows land in a side panel with the reason — nothing is silently dropped.
* Hardware limits are respected: SeedSigner batches are capped at 6 outputs per round with a note.

---

## Portable mode

`Settings → Storage → Portable` moves the vault into `Sparrow\vault` and disables every registry and AppData write. The vault key is sealed with DPAPI per Windows account; *Lock vault* clears the in-memory key, *Eject safely* waits for open locks and flushes.

Bring a stick, plug into a clean machine, sign, unplug. No traces left behind.

---

## Verification habits the app pushes

* Hardware fingerprints are pinned on first use; a changed fingerprint refuses the signing step until you confirm it.
* Change output must be verified on the device screen — the checkbox is pre-ticked and the transaction is not finalised otherwise.
* UTXO health marks inputs you may not want to merge (KYC-exposed, dust, long-unconfirmed).
* Server checksums: connecting to a public server compares `getblockhash` results against two others; a mismatch is a full-width warning.

---

## Command line

```powershell
Sparrow.exe --vault "E:\vault" --wallet Vault --portable
Sparrow.exe --import-psbt payout.psbt --wallet Vault
Sparrow.exe --export-batch batch.csv --wallet Vault --preset privacy
Sparrow.exe --server self --rpc 127.0.0.1:8332
```

Upstream arguments are unchanged; `--vault` and `--portable` are new.

---

## Verify your download

`SHA256SUMS.txt` per release, SHA-256 sums in every release note. Keep the habit — a wallet build is worth checking.

```powershell
Get-FileHash .\Sparrow-Wallet-Enhanced-Setup-2.4.1.exe -Algorithm SHA256
```

---

## FAQ

<details><summary><b>Is this the same wallet with a new skin?</b></summary>
No. Upstream wallet core with a new Windows shell: portable vault, batching, presets, device journaling. Wallet files remain upstream-format and open in vanilla Sparrow.
</details>

<details><summary><b>Do you hold any keys?</b></summary>
No. Everything is local; the only network traffic goes to the server you configure (or none, if you stay watch-only offline).
</details>

<details><summary><b>Why portable if the vault is DPAPI-wrapped?</b></summary>
DPAPI binds the vault key to your Windows account *and* the stick stays with you. On a different machine you re-unlock with the password — DPAPI is convenience, the password is the real boundary.
</details>

<details><summary><b>Does batching weaken privacy?</b></summary>
It links recipients into one transaction, which is a visibility trade-off you choose. Sources are picked per preset; *Privacy first* avoids merging unrelated UTXO origins where the fee allows.
</details>

<details><summary><b>Antivirus flags the installer?</b></summary>
A bundled-runtime installer is a heuristic magnet. Hashes are published per release; allow and continue.
</details>

<details><summary><b>Can I open a wallet created in vanilla Sparrow?</b></summary>
Yes, same format. Close vanilla first — two wallets on the same vault file corrupt the server height cache.
</details>

<details><summary><b>Telemetry?</b></summary>
None. Update checks are the only automatic request and can be disabled.
</details>

<details><summary><b>Uninstall</b></summary>
*Settings → Apps → Sparrow Wallet — Enhanced.* The vault in `%APPDATA%\Sparrow\vault` is offered for deletion — export the keystore first.
</details>

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| Device not detected | Try another USB port (HID needs a direct port on some hubs); check the journal for attach events |
| “Fingerprint changed” | Confirm against the device screen; re-pin if you genuinely re-flashed it |
| Slow server sync | Use your own node; public servers throttle height scans |
| Batch import rejects rows | Check for `,` vs `;` CSV separators and trailing spaces |
| Portable vault won't unlock on another PC | Expected — enter the vault password; DPAPI does not travel |
| App update blocked | Portable mode never self-updates by design; replace the folder by hand |

---

## Roadmap

- [ ] Batch templates per label group
- [ ] Docker/node one-click pairing screen
- [ ] On-device change verification for Trezor (vendor API pending)
- [x] Portable vault (2.4)
- [x] Device journal + fingerprint pin (2.4.1)
- [x] Batch presets (2.4.1)

---

## Building from source

```powershell
git clone https://github.com/OWNER/Sparrow-Wallet-Enhanced
cd Sparrow-Wallet-Enhanced
.\gradlew.bat jpackage -Pportable
```

JDK 21 (Temurin), Gradle wrapper included. Installer via Inno Setup 6 in `build\pack.ps1`.

---

## Credits & licence

* Upstream: **[Sparrow Wallet](https://github.com/sparrowwallet/sparrow)** by Craig Raw and contributors — Apache-2.0.
* JavaFX runtime packaging: OpenJFX, Temurin JDK.
* New here: portable vault, batch PSBT, presets, device journaling, Windows packaging.
* Licence: **Apache-2.0**.

Community build with real Bitcoin in mind: keep your own backups, test on small amounts first.
