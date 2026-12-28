# CS611 Assignment 1 — Group 7, Dataset C, 4-bit format selection

Choose one of five 4-bit formats (MXFP E2M1, MXFP E1M2, MXINT4, MXUINT4, BFP4) for the weight matrix `W_C` so that the quantized product stays close to the original calibration output `Y = W @ X_cal`. Four cheaper selectors are compared with brute force. Results and discussion are in `Report.pdf`.

**Result on Dataset C: every selector picks MXFP E2M1, the format the exhaustive scale search also finds (output error 12.031 %).**

## Folder contents

```text
Group7_4bit_Dataset-C/
├── README.md
├── Report.pdf
├── W_C.npy, X_cal.npy        data used by all notebooks (W_C.txt, X_cal.txt are text copies)
├── Algo-1/algo1_block_importance.ipynb
├── Algo-2/algo2_columnwise_k.ipynb
│         algo2_topk_masks.ipynb
│         algo2_generic_feature_union.ipynb
├── Algo-3/algo3_histogram_selector.ipynb
└── Algo-4/algo4_calibration_sampling.ipynb
```

| File | Shape | Role |
| --- | --- | --- |
| `W_C.npy` | (100, 100) float32 | Dataset C weights |
| `X_cal.npy` | (100, 256) float32 | Calibration inputs (not a test set) |

## Requirements

Python 3.9+ with `numpy`, `pandas`, `jupyter` (and `nbconvert`, installed with Jupyter). No other packages are imported.

```bash
pip install numpy pandas jupyter
```

## How to run

Every notebook loads the data from the **parent folder** (`../W_C.npy`, `../X_cal.npy`), so run each one from inside its own `Algo-*` folder. Start from the folder that contains this README.

Run all cells and save the outputs in place (each takes seconds to about a minute):

```bash
cd Algo-1 && jupyter nbconvert --to notebook --execute --inplace algo1_block_importance.ipynb && cd ..
cd Algo-2 && jupyter nbconvert --to notebook --execute --inplace algo2_columnwise_k.ipynb && cd ..
cd Algo-2 && jupyter nbconvert --to notebook --execute --inplace algo2_topk_masks.ipynb && cd ..
cd Algo-2 && jupyter nbconvert --to notebook --execute --inplace algo2_generic_feature_union.ipynb && cd ..
cd Algo-3 && jupyter nbconvert --to notebook --execute --inplace algo3_histogram_selector.ipynb && cd ..
cd Algo-4 && jupyter nbconvert --to notebook --execute --inplace algo4_calibration_sampling.ipynb && cd ..
```

Or interactively: `cd Algo-3`, run `jupyter notebook`, open the notebook and choose *Run All*.

Outputs written next to the notebooks: `Algo-4/W_quantized_fast.npy` and `W_quantized_reference.npy`; `Algo-2/generic_vs_bruteforce_comparison.csv` and the `topk_vs_bruteforce_results/` CSVs. If the data files are moved, edit the path cell at the top of each notebook (`W_PATH`/`X_CAL_PATH`; `WEIGHTS_PATH`/`CALIBRATION_PATH` in Algo-4; `WEIGHT_DATASETS["Dataset C"]` in `algo2_generic_feature_union.ipynb`) and re-run that cell before the cells that call `np.load`.

## Shared format conventions (same in every notebook)

All five formats use 4 element bits, row-wise blocks of 32 weights and one shared 8-bit power-of-two exponent per block (exponent range −127 … 127), about 4.32 bits per weight. Rounding is round-to-nearest, ties to even, then saturate. The weights are used as supplied (FP32); nothing is rescaled or shuffled.

| Format | Allowed magnitudes / codes | Baseline exponent |
| --- | --- | --- |
| E2M1 | {0, 0.5, 1, 1.5, 2, 3, 4, 6} × block scale | floor(log2(max\|w\|)) − 2 |
| E1M2 | {0, 0.5, 1, 1.5, 2, 2.5, 3, 3.5} × block scale | shift of −1 from the E2M1 rule |
| MXINT4 | signed codes −8 … 7, step 0.25 × 2^e | floor(log2(max\|w\|)) |
| MXUINT4 | codes 0 … 15, decoded as (q − 8) × 2^e (zero at code 8) | fits the negative extent by 8 and the positive extent by 7 |
| BFP4 | Flexpoint codes −8 … 7 × 2^e | Autoflex: ceil(log2(max\|w\|)) − 3, `BFP_ALPHA = 1` |

MXUINT4 is scored with this midpoint zero point. A plain unsigned format would be ineligible, because `W_C` contains negative weights (49.5 %). Its storage overhead is the same 4 bits per code plus the shared exponent; the zero offset is a fixed constant, so it adds no per-block storage.

Reported error: `100 * ||Y − Wq @ X_cal||_F / ||Y||_F`.

Two references are used for comparison:

- **Full baseline.** Quantize the whole matrix at the baseline exponents and measure the real output error.
- **Brute force / exponent search.** Try exponents in a ±3 window around the baseline for every block, widen to ±5 if the best sits on the window edge, and keep the combination with the smallest real output error.

## The four selectors

| Notebook | Idea | Scores the formats on |
| --- | --- | --- |
| `Algo-1/algo1_block_importance.ipynb` | Score each weight by `W² × calibration-row energy`; rank 32-weight blocks and keep blocks until they carry 50 % (`THRESHOLD = 0.5`) of the importance. Near-ties are refined (`TIE_MODE = "refine"`). | The selected blocks only |
| `Algo-2/algo2_columnwise_k.ipynb` | Keep the 28 weight columns (top 27.5 %) with the largest `sum_r \|W_ri\|`. | `W[:, S] @ X_cal[S, :]` |
| `Algo-2/algo2_topk_masks.ipynb` | Mark the largest 20 % of `\|W\|` and of `\|X_cal\|` entries; keep product terms where either is marked (union mode). | A sparse set of product terms |
| `Algo-2/algo2_generic_feature_union.ipynb` | Take the top 20 % weight columns and top 20 % calibration rows, keep the union of their indices. | `W[:, S] @ X_cal[S, :]` |
| `Algo-3/algo3_histogram_selector.ipynb` | Histogram selector (GHS-2): rank formats from a weighted weight histogram, accept early if the lead is clear, otherwise refine a row sample and the survivors with local exponent moves (±3, including pairs of blocks). The exhaustive search appears only as an evaluation reference and is never called by the selector (a check cell in the notebook verifies this). | Histogram, then sampled rows, then survivors |
| `Algo-4/algo4_calibration_sampling.ipynb` | Quantize every weight, but multiply by only 32 calibration columns: the highest-energy column plus 31 seeded random ones (rescaled). Near-ties are decided on the full calibration set. | Sampled calibration columns |

## Results on Dataset C (see `Report.pdf` for full tables)

- All selectors pick **MXFP E2M1**, matching the exhaustive search.
- Exhaustive-search errors: E2M1 12.031 %, MXINT4 / BFP4 / MXUINT4 13.452 %, E1M2 14.004 %.
- Algorithm 1 uses 39.0 % of the operations of a full baseline pass; Algorithm 4 uses 13.9 %.
- Algorithm 3 reaches 12.031 % (the exhaustive error) with 52.7 % of its roundings (185,264 of 351,800).
- Percentages from sampled scoring in different notebooks are not directly comparable; compare the chosen format and the rank order.

## Notes

- `X_cal` is calibration data; no held-out test set was supplied, so `X_TEST_PATH` / `TEST_PATH` stay unset.
- Do not rescale or shuffle `W_C` or `X_cal`.
- Algo-3 has an optional `RUN_TEST_SUITE` flag (default `False`) that needs extra generator scripts which are not part of this package.

## Group 7

Naitikkumar H Patel (261110039), S Aditya (261110057), Jaimin Gajera (261110028), Krish Kalgude. See `Report.pdf` for roll numbers and details.
