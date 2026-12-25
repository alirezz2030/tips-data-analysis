# Notebook Quality Audit — Tips Data Analysis

## Audit Summary

| Notebook | Status | Issues | Notes |
|----------|--------|--------|-------|
| `01_business_and_data_understanding.ipynb` | Pending | None | Define analytical questions |
| `02_data_cleaning.ipynb` | Pending | None | Handle missing values, duplicates |
| `03_exploratory_data_analysis.ipynb` | Pending | None | Distributions, correlations |
| `04_statistical_analysis.ipynb` | Pending | None | ANOVA, post-hoc, effect sizes |
| `05_insights_and_findings.ipynb` | Pending | None | Interpret results |
| `06_final_report.ipynb` | Pending | None | Consolidated findings |

## Common Issues to Watch For

1. **Missing Values:** Check `total_bill`, `tip`, `size` for NaNs before analysis.
2. **Duplicate Rows:** Verify no duplicate order records.
3. **Outliers:** IQR method recommended for `total_bill` and `tip` columns.
4. **Data Types:** Ensure `day`, `time`, `sex`, `smoker` are treated as categorical.
5. **Tip Percentage:** Calculate `tip / total_bill * 100` for rate-based analysis.

## Reproducibility Checklist

- [ ] All notebooks run top-to-bottom without errors
- [ ] Random seeds set for any stochastic operations
- [ ] File paths use relative paths from `notebooks/` directory
- [ ] Output CSVs saved to `reports/`
- [ ] Figures saved to `reports/figures/`

---

*Audit template for the tips-data-analysis portfolio project.*
