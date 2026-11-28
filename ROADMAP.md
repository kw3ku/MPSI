# Roadmap

Last updated: 2026-11-28

This note says where the MPSI stands, what the second version adds, and what is planned.
Comments and collaboration are welcome; see the contact details in the README.

## Where the project stands

The published index (v1) is a document-level score: 70% a keyword score built on the Taylor rule
and 30% the tone score of the `ProsusAI/finbert` model. The working paper (revised November 2026)
shows that:

- the monthly index tracks the Federal Funds Rate (r = 0.689 over the paper's 47 months, 0.60 over
  all 55 months with a document) and follows each phase of the 2020–2026 policy cycle;
- the 0.70 and 0.30 weights follow from a precision-weighting rule, with the data giving the
  keyword signal about two thirds of the weight;
- a general-purpose financial language model reads Federal Reserve language poorly, and training on
  Federal Reserve text corrects this.

Every number in the paper is produced by a script; see [REPLICATION.md](REPLICATION.md).

## Version 2, in development

Version 2 changes how stance is measured and how the index is tested.

| | Version 1 | Version 2 |
|---|---|---|
| What is scored | Whole documents, in chunks | Each sentence |
| Model | Keyword list and a general financial tone model | FinBERT fine-tuned on hand-labelled hawkish, dovish and neutral FOMC sentences (Shah, Paturi and Chava 2023) |
| Document date | Meeting date | Public release date, so minutes enter about three weeks after the meeting |
| Corpus | 119 documents | 212 documents, including 50 press conferences (the Chair's words only) |
| Tests | Correlation with the policy rate | Tests in both directions and out-of-sample forecasts, with settings fixed before the scores are seen |

### Results so far

- **Classifier.** Trained on 1996–2019 sentences, it is 61% accurate on held-out test sentences
  (floor 47%). The general-purpose tone model is at 47% on the same sentences.
- **Check on recent language.** On 100 sentences from this corpus labelled by hand by the author,
  the classifier agrees on 72 (floor 49%). A second annotator will be added.
- **Predictive and market tests.** The 2020–2026 sample covers a single policy cycle, which is too
  short for these tests to be informative. They will be run on the longer history described below.

## Planned work

The tests below are listed before they are run, and all of them will be reported whatever they show.

1. **Longer history.** Extend the statement corpus back to 1994, to cover several rate cycles.
2. **Stronger classifier.** Rescore with the RoBERTa model released with the labelled dataset, and
   compare. Extend hand-labelling of 2020–2026 sentences, with a second annotator.
3. **Forward-looking sentences.** Build the index only from sentences about future policy, using a
   filter fixed in advance.
4. **Turning points.** Document when the index changed direction relative to the first rate increase
   in 2022 and the first cut in 2024.
5. **Other targets.** Test against the 2-year yield and inflation at monthly horizons.
6. **Benchmarks.** Compare with a Taylor rule and with published text-based measures.
7. **Whole-word matching.** Match keyword phrases as whole words, and date minutes by their
   release date.
8. **Release.** Publish the v2 code and scores.

## Principles

- Every number in the paper must be produced by a script in this repository.
- Test settings are fixed before results are seen.
- Documents are dated by when the public could read them.
- A model is tested only on text it was not trained on.
