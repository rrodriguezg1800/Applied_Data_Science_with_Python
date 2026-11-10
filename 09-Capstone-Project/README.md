# Capstone Project: Telecom Churn and Retention

This project explores customer churn analysis and value-oriented retention planning using an anonymized telecom dataset. It is an independent learning and portfolio exercise, not an official assignment, course, publication, or endorsement of any institution or data provider.

## Notebook and overview

- [`telecom-churn-retention-analysis.ipynb`](./telecom-churn-retention-analysis.ipynb) contains the main analysis.
- [`dataset-overview.md`](./dataset-overview.md) summarizes the expected input tables and known field descriptions.

## Local data setup

The customer-level data files are not distributed or tracked by Git. If you are authorized to use them, place the files here:

```text
09-Capstone-Project/
└── telecom/
    ├── Client.csv
    └── Record.csv
```

The analysis notebook searches for a `telecom` directory next to itself or under the repository root. Do not publish these records or any extracts unless you have verified the data owner's permission, applicable license, privacy requirements, and de-identification status.

## Reproducibility

Use the root installation instructions and install `requirements-capstone.txt` to set up Python, Jupyter, and the model libraries. Run the main notebook from top to bottom after verifying the data paths. Results may vary with package versions, random seeds, or changes to the input data. Interpret modeled churn risk as an analytical estimate, not a causal explanation or a guaranteed business outcome.

## Data and attribution

The source and redistribution terms for local input data are not asserted by this repository. Verify them with the data provider before use. Cite the source of data, methods, and external evidence in any derivative analysis.
