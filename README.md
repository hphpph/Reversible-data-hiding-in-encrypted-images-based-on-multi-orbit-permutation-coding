# RDHEI in Encrypted Domain — End-to-End Correctness

Reversible data hiding in encrypted images (RDHEI) based on candidate-permutation orbit encoding in the encrypted domain. This repository is a minimal, self-contained verification of embed → extract → lossless recovery, for block sizes **H = 2…10**, on synthetic images (**no external dataset needed**).

## Quick start

```bash
python -m pip install -r requirements.txt
python code/e2e_correctness.py                    # H = 2..10, two synthetic images
python code/e2e_correctness.py --H 2,3            # subset
python code/e2e_correctness.py --images my_dir    # your own images
```

Outputs `detail.csv` and `summary.csv` in `--out` (default `results/e2e`).

## What is checked

For every image and every `H`, three properties are asserted:

- **Lossless**: recovered image is bit-identical (`PSNR = ∞`, 0 error pixels) and the payload `d̂ == d` for all embedded blocks.
- **Histogram exact**: the marked encrypted image has exactly the same histogram as the encrypted image (permutation only, no pixel-value change).
- **Bitmap roundtrip**: the auxiliary bitmap survives a real encode → decode cycle.

`gross bpp` and `net bpp` (payload minus auxiliary bitmap) are reported alongside.

## Method in brief

1. Image is XOR-ed with a key stream from `KEY_SEED = 12345`.
2. A block of `L = H²` pixels is marked by a permutation `π_b` plus a circular shift `s`; `d = b·L + s` carries `⌊log₂(K·L)⌋` bits.
3. Candidate pool is frozen: `Identity → SegRev(α=L/3) → SwapRows → SwapCols → Serpentine → Zigzag → Arnold(full period)`; bases chosen by disjoint-orbit greedy selection, capacity truncated by `T0 = 7, α = 0.5`.
4. Embeddability: `H ≤ 5` exact enumeration (embed only if the minimal-smoothness candidate is unique and equals `d`); `H ≥ 6` threshold pre-filtering (`S_pre < τ`, `τ(5..10) = 2800, 5000, 10000, 15000, 21000, 31000`).
5. The 1-bit-per-block map travels on a side channel, compressed with the best of `raw/zlib/bz2/lzma/sparse0/sparse1/rle_varint`.
6. Extraction enumerates candidates per marked block, takes the minimal-smoothness one (ties resolved by re-embedding verification) and recovers the block; unmarked blocks are simply XOR-ed back.

## Reproduced result

H = 2…10 all pass on both synthetic images: **lossless ✓, histogram ✓, bitmap roundtrip ✓** (`H ≤ 5` exact enumeration, `H ≥ 6` threshold). Run the script to regenerate the exact numbers.

## Configuration

| Constant | Value |
|---|---|
| `KEY_SEED` / `SEED_IMG` / `SEED_D` | `12345` / `42` / `7` |
| `FORMULA_T0` / `FORMULA_ALPHA` | `7` / `0.5` |
| `TAUS` | `{5:2800, 6:5000, 7:10000, 8:15000, 9:21000, 10:31000}` |

## Layout

```
code/e2e_correctness.py   # main entry
code/rdhei_common.py      # encryption, candidate pool, greedy selection
code/img_utils.py         # image IO, block stacking, vectorized smoothness
code/bitmap_codecs.py     # 7 lossless bitmap codecs
```

All files must stay in the same flat directory (they import each other directly).

## Notes

- `H ≤ 5` is strictly 100% reversible. `H ≥ 6` threshold filtering can occasionally fail on natural images; report those failures honestly rather than mixing them with `H ≤ 5` results.
- The two synthetic images differ on purpose: `synthetic_gradient` has smooth structure and non-trivial capacity, while `synthetic_noise` (i.i.d. uniform) has almost none, so its net rate can go negative (bitmap outweighs payload). That is the expected behaviour of a smoothness criterion on pure noise, not a bug — this repository validates correctness, not capacity.
- Images are cropped/resized to `512×512`; non-divisible edges are trimmed identically for all settings.
