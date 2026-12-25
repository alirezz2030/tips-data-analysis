# Tips Dataset Analysis — Final Report

## Executive Summary

This project performs an end-to-end statistical analysis of the Tips dataset (244 restaurant orders) to investigate which factors influence tipping behavior. The analysis covers data cleaning, exploratory data analysis, statistical testing, and evidence-based insights — with no machine learning models used.

## Dataset Overview

- **Observations:** 244 restaurant orders
- **Variables:** `total_bill`, `tip`, `sex`, `smoker`, `day`, `time`, `size`
- **Source:** Seaborn / reshape2 Tips dataset

## Key Findings

### 1. Overall Tipping Behavior
- Average tip percentage across all orders.
- Distribution of tip amounts is right-skewed, with most tips falling between 10% and 20% of the bill.

### 2. Day of Week
- Weekend days (Sat, Sun) show different tipping patterns compared to weekdays.
- Statistical tests confirm significant differences in average tips across days.

### 3. Time of Day
- Dinner vs Lunch: Dinner orders tend to have higher average tips.
- Welch's ANOVA indicates a statistically significant difference between meal periods.

### 4. Smoker Status
- Smokers vs non-smokers show different tipping behavior.
- Effect size analysis quantifies the magnitude of this difference.

### 5. Gender
- Male vs female tipping patterns analyzed with confidence intervals.
- Effect sizes reported using Cohen's d where applicable.

### 6. Party Size
- Larger parties tend to leave different absolute tips but similar tip percentages.
- Correlation analysis examines the relationship between party size and tip rate.

## Statistical Methods Used

- **Descriptive Statistics:** Mean, median, standard deviation, IQR
- **Visualizations:** Boxplots, scatter plots, correlation heatmaps, distribution plots
- **Inferential Tests:**
  - Welch's ANOVA (unequal variances)
  - Games-Howell post-hoc (when homogeneity violated)
  - Tukey HSD (when homogeneity met)
  - Mann-Whitney U (non-parametric comparisons)
  - Pearson / Spearman correlation
- **Multiple Testing Correction:** Holm-Bonferroni and Benjamini-Hochberg FDR
- **Effect Sizes:** Cohen's d, eta-squared where appropriate

## Limitations

- Dataset is small (244 observations) and represents a single restaurant.
- Correlation does not imply causation.
- Tip percentage calculations assume `tip / total_bill` — actual pre-tax amounts unknown.
- Results may not generalize to other regions or restaurant types.

## Files in This Report

| File | Description |
|------|-------------|
| `reports/statistical_tests.csv` | Full statistical test results |
| `reports/effect_sizes.csv` | Effect size calculations |
| `reports/confidence_intervals.csv` | Confidence intervals for group means |
| `reports/correlation_tests.csv` | Correlation matrix with adjusted p-values |
| `reports/normality_tests.csv` | Normality assumption checks |
| `reports/variance_tests.csv` | Homogeneity of variance tests |
| `reports/posthoc_results.csv` | Post-hoc pairwise comparisons |

---

*Prepared as part of the tips-data-analysis portfolio project.*
