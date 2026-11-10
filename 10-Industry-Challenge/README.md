# Industry Challenge: Home Credit Default Risk

This notebook is an independent modeling exercise using a Home Credit default-risk train/test dataset. It is not an official competition, course, publication, endorsement, or certification. The notebook demonstrates a possible modeling workflow; its scores are not a leaderboard result or guarantee of generalization.

## Notebook

- [`home-credit-risk-modeling.ipynb`](./home-credit-risk-modeling.ipynb) explores the data, builds models, evaluates predictions, and writes a submission-shaped CSV.

## Local data setup

The source files are not distributed or tracked by Git. If you are authorized to use the dataset, place the files at:

```text
10-Industry-Challenge/
└── input/
    ├── train.csv
    ├── test.csv
    └── sample_submission.csv
```

The notebook writes generated output under `output/`. Input and output CSVs are excluded by `.gitignore`; do not force-add them. Obtain data from an authorized source and verify its terms before use or redistribution.

## Validation and responsible modeling

Install the base requirements and `requirements-challenge.txt` before running the notebook.

Use a local validation strategy that matches the prediction task. Check class imbalance, leakage, data splits, probability calibration where relevant, and the suitability of the selected metric. Keep the held-out test set out of model selection. Document assumptions, package requirements, and any deviations from the notebook before presenting a result.
