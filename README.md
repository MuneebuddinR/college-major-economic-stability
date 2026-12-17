# College Major vs. Economic Stability

Can the field of study someone picks in college tell us anything about their economic stability afterwards? This data science project looks at earnings, wages and rent burden using three public datasets, with exploratory analysis, machine learning models and statistical tests. It was a team project for CS 418 (Introduction to Data Science).

## Data

All data is public and included under `data/raw data/`.

| Dataset | What it gives us |
|---|---|
| College Scorecard, Field of Study (April 2025) | Earnings and debt by field of study |
| Bureau of Labor Statistics, Occupational Employment and Wage Statistics (May 2024, national) | Employment and wages by occupation |
| Zillow Observed Rent Index (ZORI), by metro area | Rent levels by place |

## Method

- Cleaning and exploratory analysis of each dataset
- Models: linear regression, random forest regression, decision tree regression and classification, and k-means clustering
- Statistics: Pearson correlation and one-way ANOVA
- Predictors used: debt (to predict earnings), total employment (to predict wages) and state (to predict rent)

## Findings

Differences between groups exist and are statistically significant, mostly because the samples are large, but each predictor on its own is a weak predictor of its outcome. Debt is negatively correlated with earnings, employment is barely related to wages, and state explains little of rent. The honest conclusion is that predicting earnings, wages or rent needs richer features than these. The full write-up is at the end of `notebooks/CS_418_Final_Project.ipynb`.

## Run it

Python 3.10+ is recommended.

```bash
pip install -r requirements.txt
jupyter notebook
```

Open `notebooks/CS_418_Final_Project.ipynb` and run all cells. Run it from inside the `notebooks/` folder, because it reads the data with a relative path. `CS_418_Progress_Report.ipynb` is the earlier midpoint version.

`src/main.py` is only the start of a Streamlit dashboard (a title and imports); the analysis lives in the notebooks.

## Team

Ahmad, Ansh Pardeshi, Muneebuddin Rizwan, Shazaib Dawood and Kareem Mohsin.
