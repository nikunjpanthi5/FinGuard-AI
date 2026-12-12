# Notebooks

Use this directory for exploratory data analysis and controlled experiments.

## Suggested workflow

1. Start with a dataset inspection notebook: schema, types, missing values, duplicates, and class balance.
2. Record the source version and preprocessing assumptions.
3. Keep exploratory work separate from reusable production code.
4. Set and record random seeds where applicable.
5. Use documented data splits and avoid target leakage.
6. Evaluate imbalanced classification with precision, recall, F1, PR-AUC, ROC-AUC, and confusion matrices.
7. Move stable, tested functions into `src/` rather than importing notebook state into the application.

## Suggested naming

Use ordered, descriptive names, for example:

- `01_paysim_data_inspection.ipynb`
- `02_paysim_preprocessing.ipynb`
- `03_paysim_baseline_models.ipynb`
- `04_aml_transaction_exploration.ipynb`
- `05_aml_graph_analysis.ipynb`
- `06_ulb_qml_experiment.ipynb` (optional)

Do not commit raw datasets, secrets, or large generated artifacts. Clear unnecessary notebook outputs before committing, and ensure notebooks can be understood and rerun by another team member.
