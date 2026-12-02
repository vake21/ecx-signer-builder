# Third-party notices

ECX Signer firmware is built from the projects below. Each keeps its own
copyright and licence; the full licence texts are in [`licenses/`](licenses/).
A copy of this file and that folder is placed next to every firmware image by
`make dist`, so the notices travel with the binaries.

ECX Signer is an independent project. It is **not affiliated with or endorsed
by** SeedSigner, eCash.com, or any project listed here.

## Software

| Component | Where it comes from | Copyright | Licence | Text |
|---|---|---|---|---|
| SeedSigner (the Python app, as modified for ECX Signer) | [SeedSigner/seedsigner](https://github.com/SeedSigner/seedsigner), via [kdmukAI-bot/seedsigner](https://github.com/kdmukAI-bot/seedsigner) | © 2021 SeedSigner | MIT | [SeedSigner-MIT.txt](licenses/SeedSigner-MIT.txt) |
| embit | [diybitcoinhardware/embit](https://github.com/diybitcoinhardware/embit), via [kdmukAI-bot/embit](https://github.com/kdmukAI-bot/embit) | © 2020 Stepan Snigirev | MIT | [embit-MIT.txt](licenses/embit-MIT.txt) |
| MicroPython | [micropython/micropython](https://github.com/micropython/micropython) v1.27.0 | © 2013-2025 Damien P. George and contributors | MIT (bundled libraries listed in its licence file) | [MicroPython-LICENSE.txt](licenses/MicroPython-LICENSE.txt) |
| LVGL | [lvgl/lvgl](https://github.com/lvgl/lvgl) | © 2025 LVGL Kft | MIT | [LVGL-MIT.txt](licenses/LVGL-MIT.txt) |
| esp-secp256k1 | [kdmukAI-bot/esp-secp256k1](https://github.com/kdmukAI-bot/esp-secp256k1) | © 2026 kdmukai | MIT | [esp-secp256k1-MIT.txt](licenses/esp-secp256k1-MIT.txt) |
| libsecp256k1-zkp | [ElementsProject/secp256k1-zkp](https://github.com/ElementsProject/secp256k1-zkp) | © 2013 Pieter Wuille | MIT | [secp256k1-zkp-MIT.txt](licenses/secp256k1-zkp-MIT.txt) |
| cUR (UR / animated-QR decoding) | [odudex/cUR](https://github.com/odudex/cUR), via [kdmukAI-bot/cUR](https://github.com/kdmukAI-bot/cUR) | © 2025 Krux Contributors | BSD-2-Clause-Patent | [cUR-BSD-2-Clause-Patent.txt](licenses/cUR-BSD-2-Clause-Patent.txt) |
| ESP-IDF (system libraries compiled into the firmware) | [espressif/esp-idf](https://github.com/espressif/esp-idf) v5.5.5 | © Espressif Systems | Apache-2.0; its bundled third-party components (newlib, FreeRTOS, lwIP, mbedTLS, …) are listed with their licences in the second file | [ESP-IDF-Apache-2.0.txt](licenses/ESP-IDF-Apache-2.0.txt), [ESP-IDF-third-party-COPYRIGHT.rst](licenses/ESP-IDF-third-party-COPYRIGHT.rst) |

### Components without a published licence

These are by Keith Mukai (kdmukai / kdmukAI-bot) and had **no licence file**
upstream as of 2026-12-02:

- [kdmukai/seedsigner-micropython-builder](https://github.com/kdmukai/seedsigner-micropython-builder) (this repository's origin)
- [kdmukAI-bot/seedsigner-lvgl-screens](https://github.com/kdmukAI-bot/seedsigner-lvgl-screens)
- [kdmukAI-bot/esp-board-common](https://github.com/kdmukAI-bot/esp-board-common)

Without a licence, copyright law reserves all rights to their author; GitHub's
terms permit viewing and forking on GitHub. A licence has been requested. Until
one is granted, ECX Signer's modifications to these repositories are offered
under the same terms as the originals, and all original copyright remains with
the author.

## Fonts and icons

| Asset | Copyright | Licence | Text |
|---|---|---|---|
| Open Sans (interface text) | © 2020 The Open Sans Project Authors ([googlefonts/opensans](https://github.com/googlefonts/opensans)) | SIL Open Font License 1.1 | [OFL-1.1.txt](licenses/OFL-1.1.txt) |
| Inconsolata (keyboard and fixed-width text) | © 2006 The Inconsolata Project Authors ([cyrealtype/Inconsolata](https://github.com/cyrealtype/Inconsolata)) | SIL Open Font License 1.1 | [OFL-1.1.txt](licenses/OFL-1.1.txt) |
| Font Awesome Free 6 (some button icons) | Font Awesome Free 6 by @fontawesome — https://fontawesome.com | Icons: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); font: SIL OFL 1.1 ([fontawesome.com/license/free](https://fontawesome.com/license/free)). Used unmodified, as a subset of glyphs. | [OFL-1.1.txt](licenses/OFL-1.1.txt) |
| SeedSigner icon font | © 2021 SeedSigner | MIT | [SeedSigner-MIT.txt](licenses/SeedSigner-MIT.txt) |

## The eCash logo

The eCash coin logo used in the ECX Signer wordmark, the loading screen and
beside amounts is taken from `ecash-logo.svg` in
[ecash-com/ecash-wallet-mobile](https://github.com/ecash-com/ecash-wallet-mobile)
(commit `7465d94`), which is licensed **GPL-2.0**. The unmodified source file is
included here as [`licenses/ecash-logo.svg`](licenses/ecash-logo.svg) with the
licence text in [`licenses/eCash-logo-GPL-2.0.txt`](licenses/eCash-logo-GPL-2.0.txt).
ECX Signer's versions of it are renderings of that file: rasterised, scaled,
and (for the wordmark) placed beside the text "ECX Signer" set in Open Sans.
They can be regenerated from the SVG with `scripts/png_to_lvgl.py` in
ecx-signer-lvgl-screens.

The eCash name and logo identify the eCash (ECX) network; their use here is to
show which network ECX Signer works with, not to suggest endorsement.
