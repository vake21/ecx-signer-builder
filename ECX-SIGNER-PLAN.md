# ECX Signer — plan

ECX Signer is a fork of the ESP32 SeedSigner, adapted to sign **eCash (ECX)**
transactions: the 2026 Bitcoin hard fork with BIP 300/301 drivechains (fork at
block 973,728). It is not the older eCash/XEC coin.

Started 2026-12-02. This file is the working to-do list.

## What we're forking

The ESP32 SeedSigner is **kdmukai/seedsigner-micropython-builder**. It is not
part of the official SeedSigner org; it's run by Keith Mukai, a SeedSigner
maintainer. It builds MicroPython firmware for ESP32-P4 boards that bundles:

| Piece | Path here | Upstream | What it holds |
|---|---|---|---|
| Builder (this repo) | `.` | kdmukai/seedsigner-micropython-builder | build scripts, board support, C drivers |
| SeedSigner app | `deps/seedsigner` (branch `integration/lvgl-mpy`) | kdmukAI-bot/seedsigner | the Python app: screens' logic, PSBT review, settings |
| embit | `deps/embit` (branch `perf/psbt-parse-speedups-v0.8.0`) | kdmukAI-bot/embit | Bitcoin library: keys, addresses, PSBT, sighash |
| LVGL screens | `deps/seedsigner-lvgl-screens` | kdmukAI-bot/seedsigner-lvgl-screens | the C/LVGL screen drawing (icons, labels) |
| others | `deps/cUR`, `deps/esp-secp256k1`, `deps/micropython/upstream`, `ports/esp32/board_common` | | QR/UR decoding, secp256k1, MicroPython, board files |

**All the coin-specific logic is Python**, in the app and embit. The C layers
only need cosmetic changes (the "BTC" icon and network colour).

Git layout: in this repo, `deps/seedsigner` and `deps/embit`, the original repo
is the `upstream` remote and our work goes on an `ecx` branch. There's no
`origin` yet, because the GitHub forks don't exist yet (see "You" below).

The project status upstream: alpha, "test firmware only, never use it with a
real seed or real funds".

## How ECX differs from Bitcoin, for a signer

Checked against the ECX node source (ecash-com/bitcoin, tag
`ecash-v1.2.0-core32.1`) and confirmed on our local ECX node.

**Identical to Bitcoin, so no change needed:**
- keys and seeds (BIP39/BIP32), xpub/zpub version bytes
- addresses: `bc1…`, `1…`, `3…` (our node validates a `bc1q` address as-is)
- derivation paths: coin type `0'`, so `m/84'/0'/0'` and so on
- transaction and PSBT formats, and the signature hash (legacy, BIP143, BIP341)
- the message-signing prefix, which is still "Bitcoin Signed Message"

**Different, and these are what the work is about:**
1. **Replay protection is opt-in, by a marker.** An ECX transaction is
   protected from replay on Bitcoin only if `nLockTime = 499999998` AND at least
   one input has `nSequence < 0xffffffff`. ECX treats that lock time as final,
   while Bitcoin treats it as a lock ~500M blocks away, so it is never valid
   there. Without the marker, the same signed transaction is valid on BOTH
   chains. The signature covers the lock time, so a stock signer signs either
   way. Decision: ECX Signer doesn't check this (see Decisions).
2. **CLTV can't be combined with the marker.** ECX fails height-based
   `OP_CHECKLOCKTIMEVERIFY` when the marker is set (matters for multisig with
   timelocks, HTLCs, vaults).
3. **A new output type, `OP_DRIVECHAIN`** (`b7 01 <slot> 51`). It's the sidechain
   treasury output that drivechain deposits create. It has no address, and
   today the app crashes on it: `models/psbt_parser.py` calls
   `script_pubkey.address()`, which raises "doesn't have address representation".
4. **The ECX node creates PSBT v2 by default** (Bitcoin Core 32.1 behaviour).
   embit already supports v2; it needs testing end to end.
5. **Testnets** use `tb`/`bcrt` like Bitcoin's. Only the P2P magic bytes differ,
   which a signer never sees.

## Decisions (from the user, 2026-12-02)

- **Name:** ECX Signer. Its own logo (chosen 2026-12-02): a milled gold coin holding a key
  whose bow is a lowercase "e". Original artwork, replacing the GPL-2.0 eCash logo used at first.
- **ECX only.** It is not for Bitcoin. Networks are ECX Mainnet / Testnet /
  Regtest.
- **No replay-protection checks.** Splitting coins before using the device is
  the user's responsibility, so the signer doesn't inspect or warn about the
  lock-time marker.
- Hardware: the user is buying an ESP32-P4 board.

## Status

Done:
- [x] Rebranded the screens (`deps/seedsigner-lvgl-screens`, branch `ecx`):
  - ECX Signer logo and wordmark on the splash, screensaver and loading spinner.
  - The logo, network-tinted, beside every amount.
  - eCash-gold accent `#E8A84A`.
  - Checked with the screenshot generator.
- [x] Made the app ECX-only (`deps/seedsigner`, branch `ecx`):
  - ECX network names and ecx/tEcx units.
  - Partner logos off.
  - Donate becomes About (credits SeedSigner, MIT).
  - 484 tests pass.
- [x] Drivechain deposits (app `models/drivechains.py`, `models/psbt_parser.py`,
  `views/psbt_views.py`): treasury inputs set aside, the deposit shown as the
  treasury's growth on a "Deposit to <sidechain>" step with the sidechain
  address, and signing covers only the user's input. 492 tests pass.
- [x] GitHub forks under vake21, each with `ecx` as the default branch:
  ecx-signer-builder, ecx-signer-app, embit, ecx-signer-lvgl-screens.
  `.gitmodules` points at them.
- [x] **First firmware build** (2026-12-02), for WAVESHARE_ESP32_P4_WIFI6_TOUCH_LCD_43
  (chip rev v3.x). Takes ~48 min under Rosetta. Flash-ready in
  `dist/WAVESHARE_ESP32_P4_WIFI6_TOUCH_LCD_43/` (English only). Build with:
  `SS_APP_DIR=$PWD/deps/seedsigner SS_EMBIT_DIR=$PWD/deps/embit make docker-build-all BOARD=WAVESHARE_ESP32_P4_WIFI6_TOUCH_LCD_43 && make dist BOARD=...`
  (use the `.venv` python). Flash: `cd dist/<BOARD> && esptool --chip esp32p4 write_flash @flash_args`.
- [x] Licences: THIRD-PARTY-NOTICES.md + licenses/ (copied into dist/ by `make dist`). READMEs
  and GitHub descriptions rewritten for ECX Signer, crediting SeedSigner and Keith Mukai.
- [x] Signing verified end to end: on an ECX regtest node (found and fixed the PSBT v2 bug in
  `trim()`), then on ECX mainnet with 0.01 ECX (confirmed in block 986,703).
- [x] Upstream pull requests from vake21 (open as of 2026-12-02):
  - SeedSigner/seedsigner#1103: the `trim()` PSBT-version fix (the bug is in SeedSigner too).
  - kdmukai/seedsigner-micropython-builder#73, kdmukai/seedsigner-lvgl-screens#98,
    kdmukai/esp-board-common#24: each adds an MIT `LICENSE` (his own esp-secp256k1 text).
    If merged, update the notices; if declined, make the forks of his code private.
- [x] Installed on the Mac: `gh`, esptool 5.7, CMake, librsvg; Python 3.12
  venv at `~/Desktop/ECX Signer/.venv`; Docker Desktop.

To do (agreed 2026-12-03):
1. **When the board arrives:**
   1. Plug it in and find its port: `python -m serial.tools.list_ports 1a86:55d3`.
   2. Check the chip revision: `esptool -p <port> chip-id`. v3.x uses the existing
      `dist/WAVESHARE_ESP32_P4_WIFI6_TOUCH_LCD_43/`; v1.x needs a
      `BOARD_VARIANT=PRE_REV3` rebuild first.
   3. Flash: `cd dist/<BOARD> && esptool --chip esp32p4 -p <port> write-flash @flash_args`.
   4. Test with a throwaway seed (screen, touch, camera, QR scanning, signing); fix what breaks.
   5. Only then tag `v0.1.0` in the app repo, rebuild and reflash. The firmware takes its
      version from the app's git tags (`tools/_version_bake.py`), so today it shows "ecx".
2. **Optional before the board: Gorilla Wallet deposit test** (never broadcast; ask before any
   real-coin test). https://github.com/agustinkassis/gorilla-wallet is the only wallet found
   (2026-12-03) that builds drivechain deposits and looks able to use an external signer
   (PSBT as animated QR). Read from its source, not run.
   - Add the account xpub as watch-only **with the master fingerprint**, build a deposit PSBT,
     and run it through the app's parser and signing code on the Mac.
   - Its README says watch-only sends are disabled; its UI code says otherwise. Confirm on
     the release (v0.3.0).
   - Don't use Tally (slot 131): eCash's docs say "specification only, no software. Do not
     deposit." The signer doesn't warn about this.
3. **Upstream PRs:** watch the four above (all open, no comments on 2026-12-03) and react to
   Keith's answer on the licence.
4. **CI (deferred):** retarget `.github/` workflows to the vake21 forks once the licence PRs
   are settled and public releases are wanted. No runs on the forks so far.
5. **Other languages (not urgent):** the translation catalogs still say "Bitcoin"/"btc"
   (English is done; firmware is English-only for now).

## Testing without hardware

The app's logic (PSBT parsing, drivechain outputs) is plain
Python and can be tested on the Mac with the app's test suite and embit, before
any board exists. The firmware build needs Docker; the device needs the board.

## References
- ECX node source: https://github.com/ecash-com/bitcoin (tag `ecash-v1.2.0-core32.1`)
  - replay rule: `src/consensus/tx_verify.cpp` (`IsFinalTx`)
  - CLTV rule: `src/script/interpreter.cpp`
  - `OP_DRIVECHAIN`: `src/script/script.h`
- ECX docs: https://github.com/ecash-com/fast-facts (wallets, keys and
  addresses; replay protection)
- Drivechain treasury output layout: LayerTwo-Labs/bip300301_enforcer `lib/types.rs`
