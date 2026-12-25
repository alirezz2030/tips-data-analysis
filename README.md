# 🍽️ Tips Dataset Analysis

An end-to-end **Data Analysis and Statistical Analysis** project using Python and the Tips dataset. The project moves from data understanding and cleaning to exploratory analysis, statistical testing, and an evidence-based final report.

> **Project scope:** Data Analysis only. No Machine Learning models, classification algorithms, or predictive modeling are used.

---

## 📊 Project Highlights

- **244 observations** across restaurant orders (tips, total bill, time, day, smoker, size).
- **Variables:** total_bill, tip, sex, smoker, day, time, size.
- Exploratory analysis, confidence intervals, bootstrap sampling, Welch's ANOVA, post-hoc comparisons, effect sizes, and correlation tests.
- Identifies which factors influence tipping behavior (day, time, smoker, party size, gender).

---

## 🔍 Key Findings

- **Average tip rate** across all bills.
- **Tip differences by day:** Weekend vs weekday tipping patterns.
- **Smoker vs non-smoker:** How smoking status affects tip amount.
- **Time of day:** Lunch vs Dinner tipping behavior.
- **Party size:** Correlation between party size and tip percentage.
- **Gender differences:** Male vs female tipping behavior.

---

## 🗂️ Project Workflow

| Notebook | Stage | Purpose |
|----------|-------|---------|
| `01_business_and_data_understanding.ipynb` | Business & Data Understanding | Define analytical questions and inspect the dataset. |
| `02_data_cleaning.ipynb` | Data Cleaning | Assess missing values, duplicates, invalid values, and potential outliers. |
| `03_exploratory_data_analysis.ipynb` | Exploratory Data Analysis | Explore distributions, relationships, and correlations. |
| `04_statistical_analysis.ipynb` | Statistical Analysis | Calculate confidence intervals, test assumptions, run ANOVA, post-hoc tests, effect sizes, and correlation tests. |
| `05_insights_and_findings.ipynb` | Insights & Findings | Interpret results and formulate evidence-based recommendations. |
| `06_final_report.ipynb` | Final Report | Present consolidated findings and limitations. |

---

## 📁 Repository Structure

```
tips-data-analysis/
│
├── data/
│   ├── raw/tips.csv              # Original dataset (244 records)
│   └── processed/tips_cleaned.csv # Cleaned, analysis-ready dataset
│
├── notebooks/
│   ├── 01_business_and_data_understanding.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_exploratory_data_analysis.ipynb
│   ├── 04_statistical_analysis.ipynb
│   ├── 05_insights_and_findings.ipynb
│   └── 06_final_report.ipynb
│
├── reports/
│   ├── figures/                     # All visualizations (PNG)
│   ├── data_quality_report.csv
│   ├── statistical_tests.csv
│   ├── normality_tests.csv
│   ├── variance_tests.csv
│   ├── posthoc_results.csv
│   ├── confidence_intervals.csv
│   ├── effect_sizes.csv
│   ├── correlation_tests.csv
│   ├── final_report.md
│   └── notebook_quality_audit.md
│
├── src/
│   └── __init__.py
│
├── .gitignore
├── requirements.txt
└── README.md
```

---

## 🛠️ Tools and Technologies

Python, JupyterLab, Pandas, NumPy, Matplotlib, Seaborn, SciPy, and Statsmodels.

---

## 🚀 Installation

```bash
# Clone the repository
git clone https://github.com/alirezz2030/tips-data-analysis.git
cd tips-data-analysis
python -m pip install -r requirements.txt
```

## ▶️ How to Run

The notebooks use paths relative to the `notebooks` directory. Start JupyterLab from that directory:

```bash
cd notebooks
jupyter lab
```

Run notebooks in numerical order. Earlier notebooks create the cleaned dataset and analytical CSV reports used by later stages.

---

## 📈 Selected Visualizations

- Tip distribution by day of week
- Total bill vs Tip scatter plot with regression
- Boxplots: Tip by smoker status, sex, and time
- Correlation heatmap of numerical variables

---

## 📄 Final Report

- [Read the final report (Markdown)](reports/final_report.md)
- [Open the final report (PDF)](reports/final_report.pdf)
- [Read the notebook quality audit](reports/notebook_quality_audit.md)

---

## 📊 Statistical Notes

Welch's ANOVA is used for comparing group means without assuming equal variances. Post-hoc comparisons use Games-Howell when the variance-homogeneity assumption is not supported and Tukey HSD where appropriate. Holm correction is applied to multiple comparisons. Correlation p-values are adjusted using Benjamini-Hochberg false-discovery-rate correction.

Statistical significance is interpreted together with confidence intervals, effect sizes, and dataset limitations.

## ▶️ Live Demo (Colab)

Instantly run any notebook in your browser — no installation required. Colab is often accessible from regions where MyBinder is blocked.

| Notebook | Launch in Colab |
|---|---|
| `01_business_and_data_understanding.ipynb` | [![Open In Colab](https://colab.research.google.com/assets/embed_button.png)](https://colab.research.google.com/github/alirezz2030/tips-data-analysis/blob/main/notebooks/01_business_and_data_understanding.ipynb) |
| `02_data_cleaning.ipynb` | [![Open In Colab](https://colab.research.google.com/assets/embed_button.png)](https://colab.research.google.com/github/alirezz2030/tips-data-analysis/blob/main/notebooks/02_data_cleaning.ipynb) |
| `03_exploratory_data_analysis.ipynb` | [![Open In Colab](https://colab.research.google.com/assets/embed_button.png)](https://colab.research.google.com/github/alirezz2030/tips-data-analysis/blob/main/notebooks/03_exploratory_data_analysis.ipynb) |
| `04_statistical_analysis.ipynb` | [![Open In Colab](https://colab.research.google.com/assets/embed_button.png)](https://colab.research.google.com/github/alirezz2030/tips-data-analysis/blob/main/notebooks/04_statistical_analysis.ipynb) |
| `05_insights_and_findings.ipynb` | [![Open In Colab](https://colab.research.google.com/assets/embed_button.png)](https://colab.research.google.com/github/alirezz2030/tips-data-analysis/blob/main/notebooks/05_insights_and_findings.ipynb) |
| `06_final_report.ipynb` | [![Open In Colab](https://colab.research.google.com/assets/embed_button.png)](https://colab.research.google.com/github/alirezz2030/tips-data-analysis/blob/main/notebooks/06_final_report.ipynb) |

---

## 👤 Author

**Alireza** — Data Analyst / Machine Learning Enthusiast

GitHub: [github.com/alirezz2030](https://github.com/alirezz2030)  
LinkedIn: [linkedin.com/in/narimannamjo](https://linkedin.com/in/narimannamjo)

## 👤 Author

**Alireza** — Data Analyst / Machine Learning Enthusiast

GitHub: [github.com/alirezz2030](https://github.com/alirezz2030)  
LinkedIn: [linkedin.com/in/narimannamjo](https://www.linkedin.com/in/narimannamjo)

---

## 🔗 Share

If you found this project useful, feel free to share it:

[![Share on LinkedIn](https://img.shields.io/badge/Share%20on-LinkedIn-blue?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/shareArticle?mini=true&url=https://github.com/alirezz2030/tips-data-analysis&title=Tips%20Dataset%20Analysis&summary=An%20end-to-end%20statistical%20data%20analysis%20project%20using%20Python%20and%20the%20Tips%20dataset.&source=https://github.com/alirezz2030)

---

*Portfolio project built to demonstrate end-to-end data analysis and statistical skills.*
