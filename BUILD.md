# BUILD.md — png-squeeze

## Algorithm

`main.ts` (single file, pure JS, Node built-ins `fs`/`path`/`zlib` only):

1. **Decode** — generic PNG decoder: inflates IDAT, unfilters rows,
   expands colour types 0/2/3/4/6 (with PLTE/tRNS) to RGBA. Inputs are
   stored type-6, but nothing assumes that.
2. **Analyse** — distinct colours (capped at 256), all-opaque, all-grey,
   single transparent key (all non-opaque pixels alpha 0, one colour, no
   opaque pixel sharing it).
3. **Forms** — palette (type 3) in two orders (by count, by luminance;
   transparent entries first so tRNS is short) when ≤256 colours; grey
   (0, +tRNS key) or grey+alpha (4) when grey; RGB (2, +tRNS key) or
   RGBA (6) otherwise. Palette forms are not also tried as RGB.
4. **Filters** — per form: fixed 0–4, per-row minimum signed-sum,
   per-row fewest distinct byte pairs. The winning channel form also
   gets per-row brute force (each row's five filters weighed by a
   level-4 zlib run against the preceding 32 KiB of chosen output).
5. **Screening** — every candidate compressed at zlib level 6; the best
   two re-compressed at level 9 with both `Z_DEFAULT_STRATEGY` and
   `Z_FILTERED`; smallest total wins (including PLTE/tRNS chunk
   overhead). Own CRC-32 + chunk writer; single IDAT.
6. **Determinism** — fixed work per image, no clock/environment reads,
   no randomness. Two runs on the practice set produce byte-identical
   outputs (verified by sha256).

## Practice-set results (kit scorer, `program/scorer/score.ts`)

| id | theme | scale bytes | my bytes | my points (x1000) | baseline bytes | baseline points |
|----|-------|-------------|----------|-------------------|----------------|-----------------|
| i001 | flat | 13,547 | 12,496 | 718,370 | 25,099 | 98,174 |
| i002 | rich | 55,063 | 52,273 | 700,442 | 59,994 | 606,962 |
| i003 | alpha | 107,892 | 108,156 | 665,035 | 107,297 | 670,343 |
| i004 | grey | 110,521 | 106,248 | 692,439 | 159,860 | 369,051 |
| i005 | flat | 18,669 | 16,552 | 742,251 | 30,157 | 256,428 |
| i006 | rich | 185,295 | 178,840 | 689,890 | 203,550 | 600,987 |
| i007 | alpha | 64,285 | 60,890 | 701,871 | 78,176 | 522,608 |
| i008 | grey | 26,807 | 24,900 | 714,083 | 44,018 | 238,641 |

- **My total score: 703,048** (passed 8/8, answered 8/8).
- **House baseline (fixed-paeth 1.0.0) total score: 420,399** (passed 8/8).
- Margin: **+282,649**. Beats the baseline on 7 of 8 instances; i003 is
  the one exception (108,156 vs 107,297 bytes — the alpha theme's
  brute-force filter choice screened at level 6 does not win at level 9
  there; a known, small, accepted loss).
- Runtime for 8 instances: **~13 s** on this VM (wall budget is 60 s).
- Repo size: **~21 KB total** (main.ts ~18 KB + README.md + LICENSE +
  BUILD.md), far under the 1 MiB cap.

## Verification

- Losslessness: every output decoded with the kit checker's own
  `decodePng` and compared byte-for-byte against the input RGBA —
  all 8 exact, including transparent pixels' colours. The kit scorer
  also reports "exact" for all 8.
- Determinism: two full runs, sha256 of all 8 outputs identical.
- Format: only IHDR/PLTE/tRNS/IDAT/IEND, bit depth 8, non-interlaced,
  colour types 0/2/3/4/6, one zlib stream, every output ≤4 MiB
  (largest 178,840 bytes).

## What was tried and dropped

- **Custom optimal-parsing deflate (zopfli-lite, prototyped in /tmp,
  not shipped):** hash-chain match finder + forward-DP optimal parsing
  with two Huffman iterations, verified to round-trip exactly. On the
  practice streams it beat zlib level 9 by ~0.9% on i001/i008 but was
  worse on i005 (+1.3%), and cost 6.5–10 s per 922 KB stream — far too
  slow to fit 8 instances in 60 s in pure JS. Dropped; zlib level 9
  screening ships instead.
- **Per-row brute force on every form:** measured ~8.4 s for all forms
  on the practice set; restricted to the winning channel form only
  (palette brute force never won in benchmarks).
- **Block-split deflate (separate zlib stream per 64–256 KiB chunk):**
  measured worse than a single stream on most instances (cross-chunk
  match loss dominates); dropped.
- **Z_RLE strategy:** far worse on every instance; dropped.
- Gemini's pre-build warning that per-row brute force would blow the
  60 s budget was checked against measurement: full brute-force
  screening costs ~8.4 s for the set, and the shipped restricted form
  fits in the ~13 s total runtime. Verified, not assumed.

## Gemini reviews

- **Pre-build spec review (gemini-3.5-flash-lite):** no hard-rule
  violations; flagged palette/tRNS ordering, the transparent-key guard,
  and grey+alpha stride as correctness risks (all three are handled:
  palette indices are remapped through the sorted order, the key guard
  requires zero opaque pixels sharing the key, and every filter/sample
  path uses the form's own bytes-per-pixel). Warned brute force may be
  too slow — measured, found affordable in restricted form.
- **Post-build code review (gemini-3.5-flash-lite):** PASS on losslessness,
  checker-format compliance (only IHDR/PLTE/tRNS/IDAT/IEND, bit depth 8,
  non-interlaced, colour types 0/2/3/4/6, one zlib stream, ≤4 MiB),
  determinism (no clock/randomness; sorted instance order), and
  performance (13 s vs 60 s wall). Remaining items it flagged are
  coordinator-side, not code: bundle every authoring session explicitly,
  pass `--keypair` explicitly on submit, run `makefun check` before
  submit. Note: Gemini's remark about environment reads refers to the
  `MAKEFUN_INPUT_DIR`/`MAKEFUN_OUTPUT_DIR` overrides — the same
  mechanism the kit starter and house baseline use; they only select
  directories (defaulting to `/input` and `/output`) and are not a
  source of variation, as the byte-identical repeat runs confirm.
