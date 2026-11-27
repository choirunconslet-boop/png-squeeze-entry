# png-squeeze-01 — lossless PNG re-compressor

Entry for "Squeeze screenshots into the smallest PNG, 27 November 2026"
(`png-squeeze-01-run-20261127`, $100, deadline 29 Nov 2026 12:00 WIB).

## What it does

`main.ts` (Node 22, builtins only) reads each `/input/<id>/image.png`
(1280x720 RGBA, stored PNG) and writes a losslessly recompressed PNG to
`/output/<id>/image.png`, pixel-exact in every channel including fully
transparent pixels' colours.

1. **Decode** the stored input PNG to raw RGBA.
2. **Pick the lossless form**: palette (type 3, ≤256 colours, transparent
   entries first) ordered by count or by luminance; grey (0) / grey+alpha
   (4) when every pixel is grey; RGB (2) / RGBA (6) otherwise; a single
   fully-transparent colour value becomes a tRNS key instead of an alpha
   channel when the image allows it.
3. **Pick per-row filters** from fixed 0/1/2/4, minimum-signed-sum,
   fewest-distinct-pairs, and brute force (each row's five filters weighed
   by a level-4 deflate against the 32 KiB written before it).
4. **Screen** every candidate at zlib level 6, re-deflate the best three
   at level 9 (default, filtered and RLE strategies, memLevel 8/9), and
   write the smallest file with only IHDR / PLTE / tRNS / IDAT / IEND,
   bit depth 8, no interlace.
5. Deterministic: fixed candidate order, first-on-tie, no clock or
   environment reads, so two runs write identical bytes.

## Local verification (practice set, kit's own checker)

Ran on the kit's practice set (8 instances), verified with the kit's
`scorer/checker/png.mjs` decoder: all 8 outputs decode pixel-exact
(every channel, 1280x720).

| instance | theme | bytes | scale_bytes | ratio | points |
|----------|-------|------:|------------:|------:|-------:|
| i001 | flat  | 12,496 | 13,547 | 0.922 | 718.4 |
| i002 | rich  | 51,852 | 55,063 | 0.942 | 705.5 |
| i003 | alpha | 106,644 | 107,892 | 0.988 | 674.4 |
| i004 | grey  | 105,605 | 110,521 | 0.956 | 696.3 |
| i005 | flat  | 16,552 | 18,669 | 0.887 | 742.3 |
| i006 | rich  | 178,840 | 185,295 | 0.965 | 689.9 |
| i007 | alpha | 60,890 | 64,285 | 0.947 | 701.9 |
| i008 | grey  | 24,897 | 26,807 | 0.929 | 714.2 |

Mean 705.3 points → practice score **705,347** (scale alone scores
666,667; the house fixed-paeth baseline scores ~420,000 on the same
set; the reference compressor scores ~760,000–790,000).

Runtime: ~21 s for the whole 8-instance set locally (limit 60 s).
Two consecutive runs produce byte-identical outputs (determinism
checked with `diff -r`).

## Run locally

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=<kit>/practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Licence

MIT (see LICENSE).
