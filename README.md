# Customer Churn Intelligence Dashboard

**Built by Tejas Bhanushali** | ASU MS Data Science | May 2026

[![Python](https://img.shields.io/badge/Python-3.10+-blue)](https://python.org)
[![Tableau](https://img.shields.io/badge/Tableau-Dashboard-orange)](https://public.tableau.com)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-green)](https://scikit-learn.org)

---

## What this project does

End-to-end customer churn analysis for a telecom company, from raw data to
a machine learning model to an executive Tableau dashboard.

**Headline results:**
- 7,032 customers analysed
- 78.5% prediction accuracy
- 1,659 high risk customers identified
- $133,457 monthly revenue at risk

---

## Dashboard Preview

![Dashboard](dashboard_screenshot.png)

---

## Live Dashboard

[View on Tableau Public](https://public.tableau.com/app/profile/tejas.bhanushali8635/viz/CustomerChurnIntelligenceDashboard/Dashboard1?publish=yes)

---

## Project Structure

```
├── churn_analysis.ipynb      # Full Python notebook — EDA + ML model
├── churn_predictions.csv     # Model output — all customers scored
├── churn_dashboard.twbx      # Tableau workbook (open in Tableau Desktop)
├── churn_analysis.png        # EDA charts
├── feature_importance.png    # Top 10 churn drivers chart
└── WA_Fn-UseC_-Telco-Customer-Churn.csv  # Raw dataset
```

---

## How to run the Python notebook

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
jupyter notebook churn_analysis.ipynb
```

---

## How to open the Tableau dashboard

1. Download `churn_dashboard.twbx`
2. Open in Tableau Desktop or Tableau Public
3. Or view live: [Tableau Public Link](https://public.tableau.com/app/profile/tejas.bhanushali8635/viz/CustomerChurnIntelligenceDashboard/Dashboard1?publish=yes)

---

## Key findings

- Month-to-month customers churn at **42%** vs 3% for two-year contracts
- Fiber optic customers churn at **42%** despite paying the most
- Top churn drivers: Total Charges, Tenure, Monthly Charges
- 1,659 high risk customers represent **$133,457** monthly revenue at risk

---

## Tech stack

| Layer | Tool |
|---|---|
| Data cleaning | Python, Pandas |
| Exploratory analysis | Matplotlib, Seaborn |
| ML model | scikit-learn Random Forest |
| Dashboard | Tableau Public |

---

**Tejas Bhanushali**
[LinkedIn](https://linkedin.com/in/tejas-b-6a28aa263/) · [GitHub](https://github.com/Tejasb11802)
