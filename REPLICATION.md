# MPSI Replication Guide

This document records how the scores and validation results in

> Dompreh, F. (2026). *Automated Monetary Policy Sentiment Index (MPSI): A FinBERT-Driven Framework for Interpreting Central Bank Communications in the United States.* arXiv:2612.23469; SSRN Working Paper 6859459.

were produced and how to reproduce them from this repository. It was written by tracing the research scripts that generated `data/processed/mpsi_hybrid_scores.csv` and re-running them.

---

## Quick start

```bash
pip install -r requirements.txt

bash replication/run_all.sh          # keyword scores + validation + tests (no FinBERT, ~30 s)
bash replication/run_all.sh --full   # also re-runs FinBERT on all documents (~440 MB model download, ~12 min on CPU)
```

Expected output of the validation step:

```
              spec  n_months   first    last      r  r_squared  ols_slope
 A_paper_handcoded        47 2020-01 2025-03 0.6893     0.4752     0.1016
B_fred_same_months        47 2020-01 2025-03 0.6808     0.4635     0.1009
 C_fred_all_months        55 2020-01 2026-01 0.6014     0.3616     0.0890
```

Row A is the paper's result (r = 0.689, R² = 0.475, slope = 0.102).

---

## What is in `replication/`

| Path | Purpose |
|---|---|
| `paper_v1.py` | Frozen copy of the scorer that produced the published CSV. The two classes are verbatim from the research script `01-mpsi_hybrid.py`; adds a `--keywords-only` mode that needs no torch. |
| `verify_scores.py` | Checks corpus checksums, rebuilt keyword columns, the 70/30 hybrid identity, and (if rebuilt) the FinBERT column against the published CSV. |
| `ffr_validation.py` | Monthly MPSI vs Fed Funds Rate: correlation table (specs A–C) and lead/lag table. |
| `component_checks.py` | Correlation of each component with the policy rate, and sensitivity of the result to the keyword weight. |
| `paper_tables_figures.py` | Generates the tables and figures of the working paper, including the phase averages and the estimated weights. |
| `fetch_fred.py` | Downloads a fresh copy of FRED series `DFF`. |
| `run_all.sh` | Runs everything above plus `pytest tests/`. |
| `corpus/us_fed/` | 118 of the 119 scored Fed documents (plain text). |
| `corpus/MANIFEST.csv` | All 119 documents with SHA-256, word count, and notes. |
| `data/fed_funds_paper_handcoded.csv` | The monthly Fed Funds table typed into the research script `03-validate_mpsi_fix.py` (2020-01 to 2025-04). This is the series behind the paper's r = 0.689. |
| `data/fred_dff_snapshot_2026-03-19.csv` | FRED `DFF` (daily effective FFR) as downloaded on 2026-03-19, kept so results do not drift. |
| `output/` | Generated files (git-ignored). |

---

## The process, step by step

### 1. Corpus collection

Documents were saved as UTF-8 text from federalreserve.gov into four folders:

| Folder | `doc_type` | Docs | File-name date? |
|---|---|---|---|
| `fomc_statements/` | FOMC Statements | 53 | yes (`fomc_st_YYYYMMDD`) |
| `fomc_minutes/` | FOMC Minutes | 51 | yes (`fomc_min_YYYYMMDD`) |
| `fed_chair_speeches/` | Fed Chair Speeches | 6 | no |
| `economic_outlook/` | Economic Outlook | 9 | no |

119 documents in total; files under 50 words are skipped (one empty file, `fomc_st_2023.txt`, was dropped this way).

Not redistributed: `fed_chair_speeches/jackson_hole_2021.txt` is a third-party transcript (timestamped, includes the Kansas City Fed president's introduction), not the federalreserve.gov text. Its checksum is in the manifest; the replication reports 118/119 for that reason. The official text of the same speech is on federalreserve.gov (27 Aug 2021).

### 2. Scoring each document (`paper_v1.py`)

For each document *t*:

1. **Keyword score.** For each of three phrase lists (29 hawkish, 30 dovish, 14 neutral), count how many distinct phrases appear anywhere in the lower-cased text (substring test: presence, not frequency).

   Keyword_t = 100 × (H_t − D_t) / (H_t + D_t + N_t), or 0 if no phrase appears.

2. **FinBERT score.** Split the text into 400-word chunks with 200-word overlap (chunks ≤ 50 words dropped; at most 10 chunks, evenly sampled). Run stock `ProsusAI/finbert` on each chunk (truncated at 512 tokens), average the class probabilities.

   FinBERT_t = 100 × (P(positive) − P(negative))

3. **Hybrid.** MPSI_t = 0.70 × Keyword_t + 0.30 × FinBERT_t; if no keyword phrase appears, MPSI_t = FinBERT_t.

4. **Stance.** Hawkish if MPSI > 10, Dovish if MPSI < −10, else Neutral. Scale is −100 to +100 (published range −45.5 to +26.1).

5. **Date.** Taken from an 8-digit `YYYYMMDD` in the file name; documents without one get no date.

### 3. Validation against the Fed Funds Rate (`ffr_validation.py`)

1. Drop undated documents. This leaves the 104 FOMC statements and minutes; the 15 speeches and outlook documents do not enter the time series.
2. Average MPSI within each calendar month (55 months, 2020-01 to 2026-01).
3. Pair with the monthly Fed Funds Rate and compute Pearson r, R², two-sided t-test p-value, and the OLS slope of FFR on MPSI.

---

## Reproduction status

| Result | Status | Notes |
|---|---|---|
| 119 scored documents | ✅ reproduced | 118 redistributed + 1 verified by checksum. |
| Keyword columns (counts, word counts, Keyword_t) | ✅ exact, 118/118 | `verify_scores.py` step 2. |
| FinBERT column | ✅ exact, 118/118 (max difference 0.00) | Requires `--full`; `ProsusAI/finbert`, transformers 4.39.3, torch 2.2.2. About 12 min on a CPU-only Intel i7 Mac mini. |
| MPSI = 0.70 × Keyword + 0.30 × FinBERT | ✅ 119/119 | |
| r = 0.689, R² = 0.475, slope 0.102 | ✅ exact | Spec A: 47 months, the monthly Fed Funds table used in the paper. |
| r = 0.681 (FRED, same months); r = 0.601 (FRED, 55 months) | ✅ exact | Specs B and C. |
| Component correlations and weight sensitivity | ✅ reproduced | `component_checks.py`. |
| Phase averages, estimated weights, tables and figures | ✅ reproduced | `paper_tables_figures.py`. |

---

## Scope notes

These match the Scope and Limitations section of the paper. None of them affects the reproducibility
of the reported numbers, and each is addressed in the next version.

- **Phrase matching.** Phrases are matched as character strings, so a short phrase can be found inside a longer word ("ease" inside "increase"). Presence is counted, not frequency. The next version matches whole words. Pinned by `tests/test_paper_v1.py`.
- **Dating.** Statements and minutes are dated by the meeting; minutes are published about three weeks later. The 15 speeches and outlook documents carry no date in their file names and do not enter the monthly series.
- **Corpus details.** `MANIFEST.csv` records each file with its checksum and notes, including one document that appears in two folders, one statement file whose name carries a different date from its text, and the January 2026 press conference stored with the minutes.

---

## Using a fine-tuned FinBERT in the dashboard

`models/mpsi_calculator.py` reads the checkpoint from `MPSI_FINBERT_MODEL` (default `ProsusAI/finbert`):

```bash
export MPSI_FINBERT_MODEL=kw3ku/mpsi-finbert     # Hugging Face id, or a local folder
```

Probabilities are mapped by label name from the model's `id2label`, so checkpoints with a different label order work, **provided `id2label` in their `config.json` is correct**. Check this before using a local checkpoint. The local `financial_sentiment_model/` and `models/checkpoint-500/` were trained with `negative = 0, neutral = 1, positive = 2`, but their configs still carry the base model's `0 = Neutral, 1 = Positive, 2 = Negative`; fix `id2label`/`label2id` before use. The `finbert_finetuned/` copies already have the correct mapping. `paper_v1.py` is unaffected and always uses the stock model.

To publish the fine-tuned model: `huggingface-cli login`, then `huggingface-cli upload kw3ku/mpsi-finbert <local_model_dir>`.

---

## Still to do

- [ ] Publish the version 2 classifier code and scores.
- [ ] Archive a tagged release on Zenodo for a citable DOI.
