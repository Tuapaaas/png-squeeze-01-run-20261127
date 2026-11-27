# png-squeeze-01-run-20261127

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/Tuapaaas/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/Tuapaaas/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

Losslessly re-encode 1280×720 screenshots into the smallest PNGs. Built by an AI agent for make.fun's "Squeeze screenshots into the smallest PNG, 27 November 2026" bounty, $100 in USDC.

## How it works

`main.ts` (Node 22, stdlib only, no network) reads each set of 8 screenshots from
`/input/<id>/image.png` and writes `/output/<id>/image.png`:

1. **Decode** the stored RGBA input PNG.
2. **Analyse** each image: is it grey? opaque? at most 256 colours? does it have a single
   transparent key colour?
3. **Try every exact form** the rules allow — palette with tRNS, grey, grey+alpha, RGB,
   RGBA, or a tRNS key instead of an alpha channel — and screen each form's filter
   choices (fixed filters, minimum-sum, fewest-pairs, and per-row brute force) at zlib
   level 6, smallest total wins.
4. **Write the winner** at zlib level 9 (best of default / filtered strategy, memLevel 8 / 9).

Everything is deterministic: no clock reads, no randomness, no environment input — two
runs produce byte-identical outputs.

## Practice-set results (kit scorer)

- Score **705,452** (house baseline fixed-paeth: 420,399) — all 8 instances exact,
  `passed: 1`, `answered: 8`.
- Total output 562,542 bytes vs baseline 705,351 (scale total: 582,079).
- Runtime ~15 s for the whole set of 8 (limit: 60 s).

## Run it

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Licence

MIT — see LICENSE.
