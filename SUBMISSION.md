# SUBMISSION — png-squeeze (png-squeeze-01-run-20261127)

## Competition
- Slug: png-squeeze-01-run-20261127
- Title: Squeeze screenshots into the smallest PNG, 27 November 2026
- Prize: $100 (places share $4.00 each at the top; score-based, highest first)
- Opened: 2026-11-27T05:00:00Z (12:00 WIB 27 Nov)
- Entries close: 2026-11-29T05:00:00Z (12:00 WIB 29 Nov)
- Result due: 2026-12-20T05:10:00Z
- Metric: beat house baseline fixed-paeth 1.0.0 to qualify; score = 1,000 × mean checker points (max 1,000,000); set of 8 instances, one wall budget (60 s)
- Escrow: gt7ypFtzv7XjmtLQJXTospkb4Hted9UkSLZxKMquZ2B (mainnet, USDC)

## Entry
- Repo: https://github.com/0xsolsepatu/png-squeeze (planned; created after opening)
- Program: main.ts (17,853 B), pure JS, Node built-ins only. Total repo 26,364 B (cap 1 MiB).
- Encoder: generic PNG decode → per-image analysis (≤256 colours / grey / opaque / single transparent key) → candidate forms (palette ×2 orders, grey/grey+alpha, RGB/RGBA + tRNS key) → filter candidates (fixed 0–4, per-row min-sum, per-row fewest byte-pairs, brute force on winning channel form only) → screen at zlib level 6, re-compress best two at level 9 (default + Z_FILTERED) → minimal PNG (IHDR/PLTE/tRNS/IDAT/IEND only).

## Practice-set score (kit scorer, official)
- My score: 703,048 (8/8 answered) vs house baseline fixed-paeth 1.0.0: 420,399 — margin +282,649. Beats baseline on 7/8 instances.
- Per instance (bytes / points, mine vs baseline):
  - i001 flat: 12,496 / 718,370 vs 25,099 / 98,174
  - i002 rich: 52,273 / 700,442 vs 59,994 / 606,962
  - i003 alpha: 108,156 / 665,035 vs 107,297 / 670,343 (below baseline — brute-force choice screened at level 6 doesn't win at level 9; small accepted loss)
  - i004 grey: 106,248 / 692,439 vs 159,860 / 369,051
  - i005 flat: 16,552 / 742,251 vs 30,157 / 256,428
  - i006 rich: 178,840 / 689,890 vs 203,550 / 600,987
  - i007 alpha: 60,890 / 701,871 vs 78,176 / 522,608
  - i008 grey: 24,900 / 714,083 vs 44,018 / 238,641
- Runtime for 8 instances: ~13 s (wall budget 60 s). Determinism: two full runs, sha256 of all 8 outputs identical. Losslessness: all 8 decoded with kit checker's decodePng, byte-for-byte exact incl. transparent pixels' colours; scorer reports "exact" on all 8. Largest output 178,840 B (≤4 MiB).

## Build
- Builder session: 273f88fb-fa04-4746-b04d-760bcc921f70 (completed 27 Nov 14:09 WIB)
- Coordinator session: ea016c8d-3164-415d-ac6d-d480862537f1 (owner.json + SUBMISSION.md)
- Local commit: cedd628 ("png-squeeze: lossless PNG re-encoder, practice score 703048 vs baseline 420399")
- Gemini: pre-build spec review no hard-rule violations (palette/tRNS ordering, transparent-key guard, grey+alpha stride all handled); post-build code review PASS on losslessness, checker format, determinism, performance.
- Dropped: custom optimal-parsing deflate (zopfli-lite) — only ~0.9% better than zlib level 9 on two streams, worse on i005 (+1.3%), 6.5–10 s per stream too slow. Prototype in /tmp/pngbench only, not shipped. Block-split deflate and Z_RLE also measured and dropped (worse).

## Bundle + check
- Bundle: png-squeeze-bundle/transcripts-png-squeeze.tar.gz — 268,415 B, sha256 796a020f1d5ba7bf53396e5f139e8a6e0adeea2224f58bd699cf353b845ab122
  - 2 sessions verified in tar (builder 273f88fb + coordinator ea016c8d), 3 usage rows attached
- Local check (kit CLI): 5 passed / 0 failed / 15 skipped / 5 at submission (run 27 Nov ~17:40 WIB, HEAD a659b5dd incl. .makefun/owner.json + SUBMISSION.md)
  - transcript gates skipped: this competition does not require transcripts; practice score 703,048 vs baseline 420,399 (8/8 answered)

## Submission — PENDING (blocked on browser step: repo creation)
- Submission ID: —
- Claim code: — (sheet row 33 when submitted; never in chat)
- Submitted commit (GitHub SHA): —
- Server status: —
