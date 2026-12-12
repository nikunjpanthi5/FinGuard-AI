# FinGuard AI

**An Intelligent Financial Crime Detection and Risk Management System**

FinGuard AI is an academic capstone project that combines machine learning, anomaly detection, graph analytics, and explainable AI to identify potentially fraudulent financial transactions and suspicious activity.

## Objectives

- Detect potentially fraudulent financial transactions.
- Analyze suspicious transaction patterns for AML-oriented investigation.
- Present risk indicators and investigation context through a dashboard.
- Explain model predictions to support human review.
- Explore quantum machine learning as an optional experimental component.

## Planned modules

1. **Fraud detection:** supervised machine learning on public transaction datasets.
2. **AML analysis:** suspicious-pattern analysis and transaction-network graph analytics.
3. **Risk dashboard:** review alerts, transaction details, and risk indicators.
4. **Explainable AI:** feature-level explanations to support investigation.
5. **Experimental QML:** a limited comparison with classical methods; not a core system dependency.

## Planned datasets

| Dataset | Intended use |
|---|---|
| PaySim | Mobile-money fraud detection |
| IBM AML-Data | AML-oriented transaction and network analysis |
| ULB Credit Card Fraud | Separate benchmark and optional QML experiment |

Each dataset will have its own pipeline. Different domains and schemas will not be merged into one training table.

## Proposed technology

- **Data and ML:** Python, Pandas, NumPy, scikit-learn, XGBoost
- **Graph analytics:** NetworkX
- **Explainability:** SHAP, where appropriate
- **Backend:** FastAPI
- **Frontend:** React and Tailwind CSS
- **Database:** PostgreSQL
- **Visualization:** Plotly
- **Experimental QML:** PennyLane or Qiskit Machine Learning

Technology choices are provisional and may change during implementation.

## Repository structure

```text
FinGuard-AI/
├── backend/       # API and application services
├── datasets/      # Dataset documentation (not raw datasets)
├── docs/          # SRS, proposal, and technical documentation
├── frontend/      # Web interface
├── notebooks/     # Exploratory analysis and experiments
├── reports/       # Evaluation and project reports
├── src/           # Reusable data and ML code
├── tests/         # Automated tests
├── README.md
└── requirements.txt
```

## Development status

**Current stage:** Planning and requirements analysis.

Features and performance results will only be marked complete after implementation and verification. No experimental results are claimed at this stage.

## Responsible-use statement

FinGuard AI is an academic decision-support prototype using public or simulated data. Its outputs are risk indicators for human review, not proof of criminal activity, legal or regulatory determinations, or certified compliance advice. It does not connect to real banking systems or autonomously block payments.

## Data and security guidelines

- Do not commit raw datasets, personal information, credentials, API keys, or production secrets.
- Record dataset provenance, license, permitted use, preprocessing, and limitations.
- Document experiment configurations, data splits, random seeds, and evaluation metrics.
- Keep commits small, focused, and descriptive.
