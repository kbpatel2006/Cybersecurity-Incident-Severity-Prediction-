# Cybersecurity Incident Severity Prediction

### Machine Learning · Security Analytics · Risk-Based Incident Triage

An end-to-end cybersecurity analytics project that examines **5,000 recorded security incidents** and develops supervised classification models to identify incidents associated with unusually high financial losses. The project combines relational data integration, exploratory analysis, leakage-aware machine learning, model interpretation, and practical recommendations for security operations teams.

> **Core question:** Which characteristics of a recorded cybersecurity incident are associated with high financial impact, and how can those signals inform security-investment and investigation priorities?

## Project at a glance

| | |
|---|---|
| **Data** | 5,000 incident records, 15 employee records, 50 asset records, and 5 threat categories |
| **Prediction task** | Binary classification of **high financial impact among recorded incidents** |
| **High-impact cutoff** | **$310,395**, the 75th percentile of financial impact in the random-split training set |
| **Models** | Majority-class baseline, Logistic Regression, Random Forest |
| **Best F1-score** | **58.9%** (Logistic Regression) |
| **Logistic Regression ROC AUC** | **0.820** on the held-out random test split |
| **Tools** | Python, Pandas, NumPy, scikit-learn, Matplotlib, Seaborn, Jupyter Notebook, Google Colab |

## Why this project matters

Security analysts rarely have unlimited time to investigate every alert with equal urgency. A high volume of routine incidents can obscure less frequent incidents with serious financial consequences. This analysis examines two complementary questions:

- **Incident frequency:** Which threats appear most often in the recorded data?
- **Financial severity:** Which observable characteristics are associated with costly incidents?

The goal is to explore whether a simple, interpretable model could **assist** analyst prioritization, rather than automate response decisions or claim to predict attacks before they occur.

## Data and integration

The analysis uses the **Corporate Cyber Security Analytics** dataset, provided as four related CSV files:

| File | Records | Role |
|---|---:|---|
| `incidents.csv` | 5,000 | Incident details, timestamps, resolution and breach fields, financial impact |
| `employees.csv` | 15 | Employee metadata, department and training status |
| `assets.csv` | 50 | Asset metadata and vulnerability scores |
| `threats.csv` | 5 | Threat categories and severity |

Incident records are left-joined to the other tables using `employee_id`, `asset_id`, and `threat_id`. The notebook verifies that the merge retains the original incident count and unique incident IDs, then checks missing values, duplicates, and basic distributions.

The source bundle also contains `cybersecurity_database.db`, a SQLite representation of the data. **The notebook only requires the four CSV files.**

## Analysis workflow

```text
Four source tables
        │
        ▼
Data inspection and validated relational joins
        │
        ▼
Exploratory data analysis
(threat frequency, training, departments,
 vulnerability, financial impact)
        │
        ▼
Training-only high-impact threshold
        │
        ▼
Feature preprocessing + model training
        │
        ▼
Baseline vs. Logistic Regression vs. Random Forest
        │
        ▼
Precision / Recall / F1 / ROC AUC
        │
        ├──► Permutation feature importance
        └──► Chronological holdout evaluation
        │
        ▼
Risk interpretation and security recommendations
```

### Exploratory findings

- **Phishing** represented **2,274 incidents (45.5%)**, followed by **malware** with **1,467 incidents (29.3%)**. Together, they made up **74.8%** of recorded incidents.
- **Ransomware** had substantially higher mean financial impact, approximately **$825,340 per incident**, compared with approximately **$144,950 for phishing**.
- Higher **asset vulnerability scores** were generally associated with higher incident financial impact.
- Financial losses were **strongly right-skewed**: relatively few very expensive incidents increased the mean above the median.
- Employee training and department patterns were explored, but the small number of unique employees limits what can be concluded about their relative risk or training effectiveness.

These are **associations within the supplied incident dataset**, not causal findings.

## Machine learning methodology

**Target.** The classifier labels an already-recorded incident as high impact when its financial loss meets or exceeds the **75th percentile of the training records**. In the random 80/20 split, that threshold was **$310,395**. The target is derived *after* the training/test split to avoid setting the cutoff using test-set outcomes.

**Predictors used:**

- `vulnerability_score`
- `threat_severity`
- `threat_name`
- `asset_type`
- `security_training`

**Leakage controls.** Financial impact itself and post-incident variables such as resolution time and amount of data breached are excluded from model inputs. Missing-value imputation, standardization, and one-hot encoding are fitted through scikit-learn pipelines on training data.

**Models:**

1. **Majority-class baseline** provides a benchmark for an imbalanced target.
2. **Logistic Regression** provides a relatively interpretable linear classifier, with balanced class weights.
3. **Random Forest** captures nonlinear feature interactions, also with balanced class weights.

The notebook uses `random_state=42`, an 80/20 split, and evaluates models on held-out records.

### Held-out random-split results

| Metric | Majority-class baseline | Logistic Regression | Random Forest |
|---|---:|---:|---:|
| Accuracy | 75.2% | 74.3% | 72.6% |
| Precision | 0.0% | **48.8%** | 46.8% |
| Recall | 0.0% | 74.2% | **75.8%** |
| F1-score | 0.0% | **58.9%** | 57.9% |
| ROC AUC | — | **0.820** | 0.805 |

The majority-class baseline appears competitive on accuracy but **never identifies a high-impact incident**. For the business problem, recall and precision are therefore more informative than accuracy alone.

**Preferred starting model: Logistic Regression.** It produced slightly higher precision and F1-score than Random Forest, while Random Forest achieved slightly higher recall. This preference is not a claim of optimal operational cost: a security team that places a much higher penalty on missed expensive incidents might prefer a different threshold or model.

### Feature importance and time-based testing

Permutation importance on the held-out set, using **F1-score**, identified:

| Feature | Mean decrease in F1 when shuffled |
|---|---:|
| Asset vulnerability score | 0.156 |
| Threat severity | 0.103 |
| Employee training status | 0.005 |
| Asset type | 0.001 |
| Threat name | 0.001 |

Feature importance reflects model dependence, **not causal influence**. Related features may share predictive information.

A separate **chronological evaluation** trained Logistic Regression on earlier incidents and tested it on later incidents:

| Metric | Chronological holdout |
|---|---:|
| Accuracy | 76.6% |
| Precision | 49.6% |
| Recall | 72.3% |
| ROC AUC | 0.817 |

This test uses a **separately calculated $316,035 cutoff** from the earlier training records, so it is not a perfectly controlled comparison with the random split. Results were broadly similar, although recall declined slightly.

## Security recommendations

**Prioritize vulnerable assets.** Use vulnerability assessments, patching and configuration reviews to focus attention on assets historically associated with higher financial impact.

**Reduce common incident volume.** Investigate phishing-resistant controls, email protection and endpoint monitoring given the concentration of phishing and malware incidents.

**Prepare for high-cost events.** Maintain tested backups, incident-response exercises and recovery plans for ransomware and other financially severe threats.

**Pilot analyst-assisted scoring.** Treat the classifier as an additional signal in a supervised security-operations workflow. Measure missed incidents, investigation workload and performance on new data before considering deployment.

## Run the notebook

### Option A: Google Colab

1. Open [Google Colab](https://colab.research.google.com/).
2. Choose **File → Upload notebook** and select `Final_Project (1).ipynb` (or rename it to `Final_Project.ipynb` in your repository).
3. Run the setup cell. When prompted, upload `employees.csv`, `incidents.csv`, `threats.csv` and `assets.csv`.
4. Select **Runtime → Run all** to reproduce the data checks, charts and evaluation outputs.

### Option B: Local Jupyter

Requires a Python environment with Jupyter and the libraries used in the notebook:

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install jupyter pandas numpy matplotlib seaborn scikit-learn
jupyter notebook
```

Place the four CSV files in the same working directory as the notebook, then execute the cells in order. Package versions are not pinned in the current notebook, so minor differences across environments are possible.

### Suggested repository layout

```text
cybersecurity-incident-analysis/
├── README.md
├── Final_Project.ipynb
├── employees.csv
├── incidents.csv
├── threats.csv
├── assets.csv
├── Cybersecurity_Executive_Summary.pdf       # optional
└── Cybersecurity_Consulting_Presentation.pdf # optional
```

Only publish datasets if their licenses and sharing terms allow it. Otherwise, document how to obtain them and exclude the raw files from the public repository.

## Limitations

- **Conditional prediction only:** The dataset contains recorded incidents but no non-incident population. This model does **not** predict the likelihood of a cyberattack occurring.
- **Limited entity diversity:** Just 15 unique employees and 50 assets appear repeatedly. The results may not transfer to unseen users, assets or organizations.
- **Operational timing:** Some fields used for prediction must actually be available at the point of triage for a real deployment to be valid.
- **Modeling assumptions:** The 75th-percentile threshold is a project definition, not an industry benchmark. Default classification thresholds were not optimized using explicit operational costs.
- **Causality and deployment:** Associations do not establish which security controls will reduce losses. No live SOC deployment or prospective external validation was performed.

## Project scope

This is an **academic exploratory and predictive analytics project**, not a production intrusion-detection system. The notebook, model evaluation and written recommendations are intended to demonstrate analytical methodology and inform further investigation.
