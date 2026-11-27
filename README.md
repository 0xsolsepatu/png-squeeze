# png-squeeze

A lossless PNG re-encoder for 1280x720 RGBA screenshots. It reads each
screenshot and rewrites it as a much smaller PNG with every pixel —
including fully transparent pixels' colours — decoded exactly.

## What it does

- Decodes the input PNG to RGBA (any accepted colour type or filter).
- Picks the cheapest exact colour form per image: palette (colour type 3)
  when there are at most 256 colours, grey (0) or grey+alpha (4) for grey
  images, RGB (2) or RGBA (6) otherwise, with a `tRNS` key replacing the
  alpha channel when every non-opaque pixel is fully transparent with one
  colour no opaque pixel uses.
- Tries per-row filter choices (fixed filters, minimum signed-sum,
  fewest distinct byte pairs, and brute force on the winning channel form)
  and screens each candidate with zlib, keeping the smallest file at
  level 9 (default and `Z_FILTERED` strategies).
- Emits a minimal PNG: `IHDR`, `PLTE`/`tRNS` when needed, one `IDAT`,
  `IEND`. Pure JavaScript, Node built-ins only, no dependencies, no
  network, deterministic — two runs write identical bytes.

## How to run it

```sh
node main.ts
```

It reads `/input/<id>/image.png` for every instance id and writes
`/output/<id>/image.png`, creating the output directories. For local
testing on the practice set:

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Competition

Built for the make.fun bounty
[Squeeze screenshots into the smallest PNG](https://make.fun/bounty/png-squeeze-01-run-20261127)
(`png-squeeze-01-run-20261127`). See `BUILD.md` for the algorithm,
practice-set results and verification.

## License

MIT — see `LICENSE`.
