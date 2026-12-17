# Yulu Bike-Sharing Demand Analysis — EDA & Hypothesis Testing

Identifying which factors drive demand for Yulu's shared electric bikes using exploratory analysis and statistical hypothesis tests.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?logo=scipy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

---

## Business problem

Yulu, an Indian micro-mobility provider, wants to understand which variables significantly affect the number of electric-bike rentals, so it can plan fleet placement, pricing and promotions.

## Dataset

10,886 hourly records with `datetime`, `season`, `holiday`, `workingday`, `weather`, `temp`, `atemp`, `humidity`, `windspeed`, and rental counts (`casual`, `registered`, `count`).

## Approach

1. **Data preparation** – type conversion (datetime, categories), null and duplicate checks, outlier detection with box plots.
2. **EDA** – univariate, bivariate and multivariate plots, hourly demand curves, correlation heatmap.
3. **Hypothesis testing** (α = 0.05), choosing each test after checking its assumptions:

| Question | Test | Result |
|---|---|---|
| Do working days and weekends/holidays differ in rides? | Two-sample **t-test** | Not significant (p ≈ 0.23): demand is similar |
| Does weather affect rides? | Shapiro–Wilk + Levene → **Kruskal–Wallis** (ANOVA assumptions failed) | Significant (p ≈ 3.5e-44) |
| Does season affect rides? | Shapiro–Wilk + Levene → **Kruskal–Wallis** | Significant (p ≈ 2.5e-151) |
| Are weather and season independent? | **Chi-square** test of independence | Dependent (p ≈ 1.5e-7) |

## Key insights

- Demand peaks at **8 AM and 5–6 PM**, matching office commute hours.
- Weather and season both significantly change ride volume; working day vs weekend does not.
- Rides drop sharply when humidity is below 20%.
- `temp` and `atemp` are highly correlated, so only one is needed for modelling.

## Business recommendations

- Make sure bikes are available at metro stations, offices and residential zones before peak hours.
- Off-peak discounts and weather-based dynamic pricing.
- Rainy-season promotions and weekend subscription plans for leisure riders.
- Build a demand-forecasting model to rebalance the fleet ahead of high-demand periods.

## Tech stack

Python · pandas · NumPy · SciPy (stats) · Matplotlib · Seaborn · Google Colab

## Repository contents

```
Yulu-EDA-study/
├── yulu case study.ipynb   # Full analysis notebook
└── README.md
```

## How to run

```bash
pip install pandas numpy scipy matplotlib seaborn jupyter
jupyter notebook "yulu case study.ipynb"
```

Place the dataset as `bike_sharing.csv` in the same folder as the notebook.

## Skills demonstrated

`Exploratory data analysis` · `Hypothesis testing (t-test, ANOVA assumptions, Kruskal–Wallis, Chi-square)` · `Assumption checking (Shapiro–Wilk, Levene, Q-Q plots)` · `Data visualisation` · `Business recommendations`

## Author

**Bhavesh Baviskar** · [GitHub](https://github.com/BhaveshBaviskar21)
