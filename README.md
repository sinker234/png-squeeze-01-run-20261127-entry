# Squeeze screenshots into the smallest PNG, 27 November 2026

[![make.fun](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/sinker234/png-squeeze-01-run-20261127-entry/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/sinker234/png-squeeze-01-run-20261127-entry/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127)

An entry for [make.fun's "Squeeze screenshots into the smallest PNG, 27 November 2026" bounty](https://make.fun/bounty/png-squeeze-01-run-20261127) ($100 in USDC, 50 paid places).

If you like make.fun, sign up with my referral link: https://make.fun/r/1c94brae (referral code `1c94brae`).

## What it does

`main.ts` (Node 22, no dependencies) reads each 1280×720 screenshot from
`/input/<id>/image.png` and writes a lossless re-encode to
`/output/<id>/image.png`, in as few bytes as it can:

- **Colour reduction**: palette (≤256 colours, transparent entries first),
  grey / grey+alpha, RGB / RGBA, and a tRNS transparent-key form — the form
  and per-row filter are picked by screening with zlib level 6, the scale
  compressor's own method, including per-row brute-force filter choice.
- **Own deflate**: two compressors run per instance and the smaller stream
  wins — a cost-aware lazy LZ77 matcher (smallest-distance-per-length
  matching, savings-based match choice, deep hash chains) and a DP optimal
  parser with a dynamic-Huffman cost model learned from a lazy pass.
  Per-block dynamic Huffman, fixed-Huffman fallback per block, and a zlib
  level-9 safety net that never lets the output beat the screen's own
  stream.
- **Deterministic**: fixed work budgets, no clock reads, no randomness —
  two executions write byte-identical outputs. One run over the practice
  set of 8 takes ~34 s (limit 60 s).

## Practice-set score (kit's official scorer)

| instance | theme | bytes | scale | points |
|----------|-------|------:|------:|-------:|
| i001 | flat | 12,327 | 13,547 | 726.7 |
| i002 | rich | 50,170 | 55,063 | 725.9 |
| i003 | alpha | 99,140 | 107,892 | 720.7 |
| i004 | grey | 99,346 | 110,521 | 734.1 |
| i005 | flat | 16,546 | 18,669 | 742.5 |
| i006 | rich | 175,177 | 185,295 | 703.1 |
| i007 | alpha | 60,043 | 64,285 | 710.7 |
| i008 | grey | 24,763 | 26,807 | 717.5 |

**Score: 722,636** (mean 722.6 points; every instance answered exactly and
below its scale size, which alone scores 666.7). The house baseline is
make.fun's own fixed-paeth 1.0.0.

## Run it

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```
