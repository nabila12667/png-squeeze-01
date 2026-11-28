# png-squeeze-01

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/nabila12667/png-squeeze-01/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/nabila12667/png-squeeze-01/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

Squeeze screenshots into the smallest PNG — an entry for make.fun's
"Squeeze screenshots into the smallest PNG, 27 November 2026" bounty.

## What it does

`main.ts` (Node 22, no dependencies, no network) reads the eight
1280x720 screenshots from `/input/<id>/image.png` and writes a lossless
re-encoding to `/output/<id>/image.png`, as small as it can:

- Decodes the stored RGBA PNG, then tries every lossless form: a palette
  (colour type 3) when the image holds at most 256 colours, grey
  (type 0) or grey+alpha (type 4) when every pixel is grey, RGB (type 2)
  when opaque, RGBA (type 6) otherwise, plus a tRNS transparent-key form
  when the image has a single fully-transparent value.
- For each form it tries fixed filters and per-row adaptive filters
  (minimum-sum and fewest-distinct-pairs heuristics) and compresses each
  candidate with zlib level 9, keeping the smallest whole file; the
  winner's filtered data is re-tried with the Z_FILTERED strategy and a
  smaller memory level.
- Fully deterministic: fixed work, no clock, no randomness.

## Practice result

On the kit's practice set it scores **702,184** (house baseline
fixed-paeth: 420,399; the scale compressor: 666,661), all eight instances
pixel-exact, in about 14 seconds for the whole set — well inside the
60-second wall.

## Run it

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Licence

MIT.
