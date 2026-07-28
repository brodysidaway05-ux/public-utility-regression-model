# AFM 244 — Week 10 Quiz: Seasonal Revenue Regression

A Jupyter notebook that fits and compares two ordinary least squares (OLS) regression models predicting **revenue** from **production**, with seasonal dummy variables and interaction terms. The two models are trained on a training subset of the data and evaluated on a held-out testing subset using **mean absolute percentage error (MAPE)**.

> This README was generated from reading the notebook code. The description of the input CSV is inferred from the column names the code references, not verified against the actual data file.

---

## What the notebook does

1. **Loads** a CSV of monthly-style observations (`AICPA_regressionAnalysisData.csv`).
2. **Parses** the `date` column to datetime.
3. **Builds seasonal features:**
   - `spring_DV` — dummy = 1 if the month is March, April, or May.
   - `fall_DV` — dummy = 1 if the month is September, October, or November.
   - `spring_interaction` = `production` × `spring_DV`.
   - `fall_interaction` = `production` × `fall_DV`.
4. **Splits** the data into training (`type == 'dt4training'`) and testing (`type == 'dt4testing'`) sets.
5. **Fits two models** on the training set:
   - **Model A:** `revenue ~ const + production + spring_DV + spring_interaction`
   - **Model B:** `revenue ~ const + production + fall_DV + fall_interaction`
6. **Predicts** revenue on the testing set for each model and computes the absolute percentage error per row.
7. **Compares** the two models by their mean absolute percentage error.
8. **Plots** actual revenue against each model's predicted revenue over time.

The core idea is to test whether a spring seasonal effect (Model A) or a fall seasonal effect (Model B) does a better job explaining the relationship between production and revenue.

---

## Input data

The notebook expects a file named **`AICPA_regressionAnalysisData.csv`** in the same directory as the notebook.

Based on the columns the code uses, the CSV appears to contain at least:

| Column       | Used for                                                        |
|--------------|-----------------------------------------------------------------|
| `date`       | Parsed to datetime; drives the seasonal dummy variables         |
| `type`       | Row label; values `dt4training` and `dt4testing` split the data |
| `production` | Independent (predictor) variable                                |
| `revenue`    | Dependent (target) variable                                     |

I have not inspected the CSV itself, so there may be additional columns, and the exact date frequency and row count are unknown to me. You may want to confirm the column names and `type` values match your file before running.

---

## Requirements

- Python 3
- pandas
- numpy
- matplotlib
- statsmodels

Install with:

```bash
pip install pandas numpy matplotlib statsmodels
```

I'm not certain which exact versions this was written against, so if you hit a compatibility issue you may want to pin versions from a working environment.

---

## How to run

1. Place `AICPA_regressionAnalysisData.csv` in the same folder as the notebook.
2. Open `AFM244_Week10Quiz.ipynb` in Jupyter or Google Colab (the notebook metadata indicates it was authored in Colab).
3. Run the cells top to bottom.

---

## Output

- **Model A / Model B coefficients** — printed via `.params`.
- **Per-row assessment tables** — testing rows with predicted revenue and absolute percentage error for each model.
- **Two MAPE values** — the mean absolute percentage error for Model A and for Model B, used to compare accuracy.
- **A line chart** — actual revenue (purple), Model A predicted (blue), and Model B predicted (red) plotted against date.

---

## Notes / known limitations

- The final plotting cell defines `label=` values for each line but does **not** call `plt.legend()`, so no legend will render as written. It also has no `plt.show()`. Adding both would make the chart's labels visible.
- Absolute percentage error divides by actual `revenue`. If any testing-row `revenue` is `0`, that row's error will be undefined (division by zero). You may want to verify no zero-revenue rows exist in the testing set.
- Model comparison here is a straightforward MAPE comparison on a single train/test split; it does not include cross-validation or statistical significance testing of the coefficients.

---

## File structure

```
.
├── AFM244_Week10Quiz.ipynb          # the notebook
└── AICPA_regressionAnalysisData.csv # input data (not included here)
```
