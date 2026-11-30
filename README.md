# Data Drift Monitoring with Evidently

Detecting distribution shift between a **reference** dataset and a **production** dataset using [Evidently](https://github.com/evidentlyai/evidently) and the UCI Adult (Census Income) data.

In real ML systems, models are trained on one population and deployed on another. When the incoming data changes, model performance can quietly degrade. This project shows how to detect that drift, compare detection methods, and turn checks into automated pass/fail tests.

---

## What this project does

1. **Creates a realistic drift scenario.** The data is split by education level. The reference set excludes Some-college, HS-grad and Bachelors, and the production set contains only those three groups.
2. **Generates drift and data quality reports** for all 15 features.
3. **Compares three drift detection approaches** to show how method choice changes the conclusion.
4. **Adds automated tests** (drift thresholds, missing values) that could run in a monitoring pipeline.
5. **Validates the detector** with a controlled experiment: no drift vs injected drift.

---

## Dataset

| Property | Value |
|---|---|
| Source | [UCI Adult dataset](https://archive.ics.uci.edu/dataset/2/adult) (train + test combined) |
| Rows | 48,842 |
| Features | 6 numerical, 9 categorical (including the income label `class`) |
| Reference rows | 14,155 |
| Production rows | 34,687 |

Missing values exist in `workclass`, `occupation` and `native-country`.

---

## Drift detection methods compared

| Method | Numerical columns | Categorical columns | How it decides |
|---|---|---|---|
| Default | Wasserstein distance | Jensen-Shannon distance | Distance above 0.1 |
| PSI | Population Stability Index | Population Stability Index | PSI above 0.2 |
| KS / chi-square | Kolmogorov-Smirnov test | Chi-square test | p-value below 0.05 |

Distance-based methods measure **how big** a shift is. P-value tests measure **whether** a shift is statistically significant, which on large datasets flags even tiny differences.

---

## Key results

| Run | Drifted columns |
|---|---|
| Real split: default method | 5 of 15 (education, education-num, age, occupation, native-country) |
| Real split: PSI | 2 of 15 (education, education-num) |
| Experiment: random split, no changes | 0 of 15 |
| Experiment: age +10 years, hours-per-week x1.3 | 2 of 15 (age, hours-per-week) |

**Findings**

- Education drift is expected by design. Age, occupation and native-country also drift because they are correlated with education.
- The income label `class` did **not** drift (score 0.03), so the target distribution stayed stable.
- PSI was much stricter than the default method. The choice of method is a real design decision, not a detail.
- The detector raised **no false alarms** on a random split and caught **exactly** the two columns that were modified.

**Automated tests (3 passed, 2 failed)**

| Test | Result | Meaning |
|---|---|---|
| Drifted columns ≤ 5 | Pass | 5 columns drifted, right at the limit |
| Drift in `age` | **Fail** | Score 0.19 vs threshold 0.10, a real shift |
| Drift in `hours-per-week` | Pass | Score 0.09 |
| Drift in `class` (target) | Pass | Score 0.03 |
| No missing values in `occupation` | **Fail** | 1,907 missing values in production |

The failures are real data issues, which is exactly what a monitoring system should catch.

---

## Project structure

```
├── Lab1_final.ipynb      # Main notebook
├── reports/              # Generated HTML reports (open in a browser)
│   ├── baseline_drift.html
│   ├── summary_production.html
│   ├── summary_reference.html
│   ├── drift_default.html
│   ├── drift_psi.html
│   ├── drift_ks_chisquare.html
│   ├── test_report.html
│   ├── experiment_no_drift.html
│   └── experiment_synthetic_drift.html
└── README.md
```

---

## How to run

```bash
# 1. Create and activate an environment
conda create -n drift-lab python=3.10 -y
conda activate drift-lab

# 2. Install dependencies
pip install evidently==0.7.0 pandas numpy jupyter

# 3. Open the notebook and run all cells
jupyter notebook Lab1_final.ipynb
```

The reports are saved to the `reports/` folder. Open any `.html` file in a browser to explore the interactive charts.

---

## Issues solved along the way

| Problem | Cause | Fix |
|---|---|---|
| Hard-coded API token in the original notebook | Security risk | Removed. Evidently Cloud is no longer offered as SaaS, so reports are saved locally |
| `SSLCertVerificationError` when loading data | OpenML certificate mismatch | Loaded the dataset directly from the UCI repository |
| `KeyError: 'HS-grad'` in `DataSummaryPreset` | Evidently bug when production categories are missing from reference | Generated summaries for each dataset separately |
| `Wasserstein isn't applicable to feature of type cat` | Wasserstein only works on numbers | Set separate methods for numerical and categorical columns |

---

## Tools

Python 3.10 · Evidently 0.7.0 · pandas · NumPy · Jupyter

---

## Author

**Hiral Rana**, Master's in Data Analytics, Northeastern University
[Portfolio](https://hiralr2931.github.io/hiral-portfolio-) · [GitHub](https://github.com/HiralR2931) · [LinkedIn](https://linkedin.com/in/ranahiral)
