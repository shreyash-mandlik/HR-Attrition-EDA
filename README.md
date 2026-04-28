# IBM HR Attrition — Exploratory Data Analysis

An end-to-end EDA of the IBM HR Employee Attrition dataset, identifying the key drivers of voluntary employee turnover and translating findings into actionable HR recommendations.

---

## Dataset

**Source:** `WA_Fn-UseC_-HR-Employee-Attrition.csv` (IBM HR Analytics dataset)

| Property | Value |
|---|---|
| Rows | 1,470 employees |
| Target column | `Attrition` (Yes / No) |
| Overall attrition rate | ~16.1% |
| Nulls / Duplicates | None |

Three constant columns (`EmployeeCount`, `Over18`, `StandardHours`) are dropped during cleaning.

---

## Project Structure

```
├── hr_attrition_eda.ipynb       # Main notebook
├── WA_Fn-UseC_-HR-Employee-Attrition.csv
└── charts/                      # Auto-generated chart PNGs
    ├── attrition_dist.png
    ├── univariate_age_income.png
    ├── income_boxplot.png
    ├── dept_overtime_attrition.png
    ├── job_satisfaction_attrition.png
    ├── bivariate_age.png
    ├── bivariate_income.png
    ├── bivariate_overtime.png
    ├── bivariate_department.png
    ├── bivariate_tenure.png
    ├── bivariate_satisfaction.png
    ├── bivariate_jobrole.png
    └── correlation_heatmap.png
```

---

## Requirements

```
pandas
numpy
matplotlib
seaborn
```

Install with:

```bash
pip install pandas numpy matplotlib seaborn
```

---

## Notebook Sections

| Section | Description |
|---|---|
| 0. Setup & cleaning | Load data, null/duplicate checks, drop constant columns |
| 1. Target distribution | Bar + pie chart of attrition split |
| 2. Univariate analysis | Age and monthly income distributions by attrition label |
| 3. Income boxplot | Median income comparison — stayers vs leavers |
| 4. Department & OverTime | Attrition rate broken down by department and overtime status |
| 5. Job satisfaction | Attrition rate across satisfaction scores 1–4 |
| 4 (B1–B7). Bivariate analysis | Age groups, income bands, overtime, department, tenure, satisfaction scores, job role |
| 5. Correlation heatmap | Pearson correlation of top 12 features against `Attrition_num` |
| 6. Business insights | Five prioritised findings with plain-English explanations |
| 7. Recommendations | Summary action table for HR |

---

## Key Findings

| Priority | Finding | Detail |
|---|---|---|
| 🔴 High | **Overtime → 3× attrition** | ~10% attrition without OT vs ~30% with OT |
| 🔴 High | **Low pay → high flight risk** | Leavers earn ~$4,800/mo median vs ~$6,800 for stayers; sub-$3k band leaves at ~30% |
| 🟡 Medium | **Years 0–3 danger zone** | Attrition peaks in year 1, stays elevated through year 3 |
| 🟡 Medium | **Sales Reps leave at ~40%** | Highest attrition of any job role by a wide margin |
| 🟢 Low | **Job satisfaction is an early warning** | Score 1 (Low) employees leave at ~22% vs ~11% for Score 4 (Very High) |

---

## Recommended Actions

1. **Workload audit** — focus on Sales and HR where structural overtime is most common.
2. **Salary benchmarking** — review and adjust the bottom two income quartiles against market rates.
3. **Structured onboarding** — 30-60-90 day plan, buddy programme, 6-month check-in for all new hires.
4. **Sales-specific review** — stay interviews, quota structure, commission, and promotion timeline review.
5. **Quarterly pulse survey** — 5-question anonymous survey; escalate any team scoring below 2.5.

> All findings are descriptive (correlational), not causal. Recommendations should be validated with domain context before implementation.
