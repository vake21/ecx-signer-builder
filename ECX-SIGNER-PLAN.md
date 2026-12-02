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
   way. The signer just can't tell which chain a transaction is for. That's
   the main safety gap to close.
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

## You (things only you can do)

1. **Create the GitHub forks** (or install the `gh` CLI and I'll do it). Fork
   these three into your account:
   - https://github.com/kdmukai/seedsigner-micropython-builder (rename it
     `ecx-signer-builder` if you like)
   - https://github.com/kdmukAI-bot/seedsigner
   - https://github.com/kdmukAI-bot/embit

   Then tell me your GitHub username. I'll add them as `origin`, push the `ecx`
   branches, and point `.gitmodules` at your forks.
2. **Check licensing before publishing.** The SeedSigner app and embit are MIT
   (keep their copyright notices). The **builder, the LVGL screens and
   esp-board-common have no license file**, which by default means no right to
   redistribute modified copies. Ask Keith Mukai (kdmukai) before making your
   fork public, or keep it private for now. Also, don't call the product
   "SeedSigner": it's the project's name.
3. **Buy a board.** The release target is the **Waveshare ESP32-P4-WIFI6-Touch-
   LCD-4.3** (~$43, 480×800 screen, camera included). Check its chip revision
   when it arrives (the README's step 4); v3.x is the default build.
4. **Install Docker Desktop** (the firmware only builds inside Docker) and
   **esptool ≥ 5.3** (`pip install esptool`) to flash.
5. **Decide:**
   - **ECX-only, or ECX and Bitcoin?** Same seed, same addresses, so one device
     could sign both. Recommendation: ECX-only by default, with the replay
     check making the chain explicit.
   - **What to do with an unprotected transaction:** refuse, or warn and allow?
     Recommendation: a full-screen warning that it's also valid on Bitcoin,
     with an explicit "sign anyway".
   - Unit labels: "ECX" and "sats"?

## Me (code changes), in order

### 1. Replay-protection check (the key ECX feature)
- `deps/seedsigner/src/seedsigner/models/psbt_parser.py`:
  - read the lock time: `psbt.tx.locktime` for v0; for v2, the fallback or
    required lock time.
  - read each input's sequence.
  - classify the transaction as **ECX-only** (marker plus a non-final sequence),
    **valid on both chains** (no marker), or **marker but all sequences final**
    (a broken marker: still valid on Bitcoin).
- `views/psbt_views.py`: add a review step that shows the result. Use a green
  "ECX only" badge or the warning flow above. Also flag CLTV-locked inputs when
  the marker is present.
- Tests with ECX PSBT fixtures (v0 and v2, marked and unmarked), generated from
  our ECX node.

### 2. Drivechain deposit outputs
- `psbt_parser._parse_outputs`: detect `OP_DRIVECHAIN` (`0xb7`) outputs before
  calling `.address()`. Show them as "Drivechain deposit → slot N (name)",
  using the slot names we already keep in eCash Meter.
- The device signs only its own inputs; the treasury input needs no signature.
- Test with a real deposit PSBT.

### 3. Labels and branding
- Unit names: `models/settings_definition.py` (`ALL_BTC_DENOMINATIONS`, the
  "Bitcoin network" setting) and `gui/lvgl_config.py` (the "BTC" abbreviation).
- The amount icon and network colour in the C screens:
  `deps/seedsigner-lvgl-screens/components/seedsigner/gui_constants.cpp` (BTC
  logo), `screen_helpers.cpp` (orange mainnet colour), `components.h`
  (`BtcAmount`).
- The app name, the About and donation text (`views/settings_views.py`), and
  the boot or splash screen.

### 4. Scanning and other checks
- `models/decode_qr.py`: address prefixes are unchanged, but check which URI
  scheme ECX wallets put in QR codes (`bitcoin:` or something new) and accept
  both.
- Message signing (`helpers/embit_utils.py`): the prefix is identical, so a
  signed message doesn't say which chain it's for. Label it on screen.
- PSBT v2 end to end: sign a v2 PSBT from the ECX node. Bitcoin Core's
  `psbt_version` option is the fallback to v0.

### 5. Builder and release
- Point `.gitmodules` at your forks. Retarget CI (`.github/`, `.gitlab-ci.yml`,
  Forgejo) to publish under your account.
- Rewrite the README for ECX Signer and keep the "test only" warnings.
- Build for the Waveshare P4 4.3; flash; run the test flow from the README
  (load a SeedQR, sign a PSBT, verify an address) with ECX test data.

## Testing without hardware

The app's logic (PSBT parsing, the replay check, drivechain outputs) is plain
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
