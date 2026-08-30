# IBM HR Employee Attrition Analysis
**Course:** DATA 445 — Business Analytics — SAIT  
**Status:** Completed — August 2026  
**Team:** Group 6

---

## Overview

End-to-end HR analytics project on the IBM HR Employee Attrition dataset, applying the 5W-1H business problem framework, star schema data modelling in Excel Power Pivot, exploratory pivot analysis, logistic regression classification, and Goal Seek sensitivity analysis to identify the key drivers of employee attrition and recommend cost-effective retention strategies.

**Dataset:** 1,470 IBM employee records — [Kaggle IBM HR Analytics](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)  
**Tools:** Python · pandas · scikit-learn · Excel (Power Pivot, Goal Seek) · Jupyter Notebooks

---

## Key Findings

### Attrition by Role
Overall attrition rate: **16.1%**

| Job Role | Attrition Rate |
|----------|---------------|
| Sales Representative | **39.8%** |
| Laboratory Technician | 23.9% |
| Human Resources | 23.1% |
| Research Scientist | 16.1% |
| Manager | 4.9% |

Front-line and entry-level roles drive the majority of attrition.

### Logistic Regression Model

| Metric | Value |
|--------|-------|
| Accuracy | **77.4%** |
| Train/Test Split | 78% / 22% |

**Strongest predictors (coefficient, p-value):**

| Feature | Coefficient | Direction |
|---------|-------------|-----------|
| Overtime | +1.49 | ↑ attrition |
| Job Satisfaction | −0.28 | ↓ attrition |
| Work-Life Balance | −0.27 | ↓ attrition |

**Overtime impact:** Employees working overtime leave at nearly **3× the rate** of those who do not (30.5% vs. 10.4%)

### Goal Seek & Sensitivity Analysis
- Tripling monthly income reduces attrition probability by approximately the same margin as a **3-point improvement in job satisfaction**
- Non-monetary interventions (flexible work, job satisfaction programs) are significantly more cost-effective than salary increases alone as a retention strategy

---

## Data Model

Star schema built in Excel Power Pivot:
- **Fact_EmployeeAttrition** (central fact table)
- **Dim_JobRole** · **Dim_Department** · **Dim_Education** · **Dim_Satisfaction**

---

## Project Structure

```
ibm-hr-attrition/
│
├── notebooks/
│   ├── 01_eda_pivot_analysis.ipynb        # EDA and pivot table analysis
│   └── 02_logistic_regression.ipynb       # Model building and evaluation
│
├── excel/
│   └── star_schema_power_pivot.xlsx        # Star schema and Goal Seek analysis
│
└── README.md
```

---

## Libraries Used

```
pandas · numpy · scikit-learn · seaborn · matplotlib · jupyter
```
