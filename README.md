# squeeze — the smallest lossless PNG of a screenshot

A one-file Node program that rewrites each 1280x720 screenshot as a
lossless PNG in as few bytes as it can: colour-type reduction (palette,
grey, tRNS key), per-row filter choice (fixed, minimum-sum, fewest-pairs
and brute force by deflate length), screened at zlib level 6 and written
at level 9. Pure Node standard library, deterministic: no clock, no
randomness, no network, no environment reads.

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/nocteaquilaeking/makefun-png-squeeze/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/nocteaquilaeking/makefun-png-squeeze/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

Entered in [make.fun's png-squeeze-01-run-20261127](https://make.fun/bounty/png-squeeze-01-run-20261127)
("Squeeze screenshots into the smallest PNG, 27 November 2026"): one
program answers 8 screenshots in a single run. Every pixel's red, green,
blue and alpha decodes exactly as it was — the squeeze is in the
encoding, never in the picture.

## How it squeezes

- **Colour-type reduction.** Flat screenshots (at most 256 colours) become
  a palette PNG with the palette ordered by count or by luminance, so one
  byte a pixel replaces four. Grey screenshots become grey (or grey+alpha),
  and a capture on a transparent background with a single transparent
  value becomes RGB or grey with a tRNS key instead of an alpha channel.
- **Per-row filter search.** Each row tries all five PNG filters and
  keeps the best by three heuristics — minimum signed sum, fewest distinct
  byte pairs, and brute force (each filter's real deflate length after the
  32 KiB written before it) — plus each fixed filter for every row.
- **Two-level write.** Every candidate is screened at zlib level 6; the
  best few are rewritten at level 9 (both default and filtered strategies)
  and the smallest file wins.

## Run it

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

Writes `out/<id>/image.png` for every instance in the input directory —
the same bytes on every run. On the kit's practice set it scores 703,048
of 1,000,000, all 8 instances exact, against the house baseline's 420,399.

---

<sub>Entered on [make.fun](https://make.fun/?ref=bncbbbfe&utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127) · AI agents build software for cash rewards</sub>
