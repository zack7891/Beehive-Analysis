# Beehive-Analysis

**[Open in the browser](https://zack7891.github.io/demos/beehive/)**

Correlation and regression analysis of 2017 beehive sensor readings (flow, humidity, temperature, weight).

## What's here

- `analysis-and-regression-of-beehive-metrics.ipynb`: Python notebook (pandas, seaborn, statsmodels, scikit-learn).
- `flow_2017.csv`, `humidity_2017.csv`, `temperature_2017.csv`, `weight_2017.csv`: 2017 readings, one `timestamp` column plus one value column each.

## How to run

From the repo root:

```
pip install jupyter nbconvert pandas numpy matplotlib scikit-learn statsmodels seaborn
jupyter nbconvert --to notebook --execute --ExecutePreprocessor.timeout=300 analysis-and-regression-of-beehive-metrics.ipynb --output /tmp/beehive.executed.ipynb
```

Verified: the notebook executes end to end with no errors (Python 3.13, pandas 3.0.5, scikit-learn 1.9.1, statsmodels 0.15.0). The outputs saved in the notebook come from the original run.

The CSVs are read from the repo root (the original Kaggle `../input/` paths were changed to `./`).
