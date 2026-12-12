# Dataset Documentation

This directory contains dataset documentation and, where appropriate, small non-sensitive metadata files. Do not commit downloaded raw datasets or generated transaction records.

## Planned datasets

### 1. PaySim — primary fraud-detection dataset

- Source: https://www.kaggle.com/datasets/ealaxi/paysim1
- Intended use: mobile-money transaction fraud classification.
- Notes: PaySim is a synthetic dataset. Document the exact downloaded version, schema, class distribution, and any preprocessing performed.
- Leakage caution: inspect fields such as `isFlaggedFraud` before modeling. Exclude rule-generated or target-proxy fields when they could leak the label or create an unrealistic evaluation.

### 2. IBM AML-Data — AML-oriented analysis

- Official repository: https://github.com/IBM/AML-Data
- Kaggle distribution: https://www.kaggle.com/datasets/ealtman2019/ibm-transactions-for-anti-money-laundering-aml
- IBM Box distribution: https://ibm.box.com/v/AML-Anti-Money-Laundering-Data
- Intended use: suspicious transaction analysis and transaction-network exploration.
- Notes: inspect the exact downloaded release and its documentation before recording column names, labels, or assumptions. Treat generated labels and scenarios as synthetic ground truth, not evidence of real-world criminality.

### 3. ULB Credit Card Fraud — optional benchmark

- Kaggle: https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud
- Zenodo: https://zenodo.org/records/7395559
- Intended use: separate benchmark for classical models and a small experimental quantum-ML comparison.
- Notes: this is a distinct anonymized credit-card dataset, not a mobile-money dataset. Keep its pipeline and results separate from PaySim and IBM AML-Data.

## Dataset handling rules

1. Record the source URL, access date, dataset version, license, and permitted use.
2. Keep raw files outside version control. The repository `.gitignore` excludes common data formats and local data directories.
3. Never place personal, confidential, or account-identifying information in the repository.
4. Preserve an untouched source copy locally and write preprocessing steps as reproducible code.
5. Record row counts, columns, data types, missing values, duplicates, class balance, and filtering decisions.
6. Use documented train/validation/test splits. Avoid leakage across related entities or time periods where applicable.
7. Report precision, recall, F1, PR-AUC, ROC-AUC, confusion matrix, and relevant false-positive/false-negative rates. Do not rely on accuracy alone.
8. Do not merge datasets with different domains, schemas, or label definitions into a single training table.

## Suggested local layout

```text
datasets/
├── README.md
├── raw/          # Downloaded source files; never commit
├── processed/    # Reproducibly derived files; never commit
└── metadata/     # Non-sensitive dataset cards and schema notes
```

## Dataset card template

For each dataset, document:

- Name and source:
- Version / access date:
- License and permitted use:
- Original purpose:
- Unit of observation:
- Number of records and features:
- Target / label definition:
- Class distribution:
- Missing values and data quality:
- Preprocessing and exclusions:
- Known limitations and potential bias:
- Split strategy:
- Intended experiments:
