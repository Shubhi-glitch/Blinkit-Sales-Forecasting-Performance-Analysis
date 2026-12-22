# Blinkit sales analysis and prediction

What drives an item's sales in a grocery outlet, and how well can it be predicted? Python, scikit-learn and Power BI on 8,523 item records.

## Results

Models were trained on 80% of the rows (6,818) and tested on the other 20% (1,705):

| Model | MAE | RMSE | R² |
|---|---|---|---|
| Linear regression | 52.31 | 62.49 | 0.01 |
| Random forest | **32.67** | **43.52** | **0.52** |
| Random forest, tuned by 3-fold CV | 39.94 | 49.60 | 0.38 |

What this shows:

- A linear model explains almost nothing here. The random forest explains about half of the variation.
- Tuning made the test result **worse**. The search picked its settings by cross-validation, where its own error was higher still (MAE 44.42). Such a gap suggests the test split may be easier than it should be, for example through near-identical rows on both sides. That needs checking before trusting the 0.52.

## Approach

1. Clean the categories and fill missing item weights
2. One-hot encode the categorical columns inside a scikit-learn pipeline
3. Compare linear regression with a random forest, then tune with `RandomizedSearchCV` (20 settings, 3 folds)
4. Check residuals and feature importance

The notebook covers sales by fat content, item type, outlet size, outlet type, location and age.

## Files

| File | Contents |
|---|---|
| `Blinkit_Sales_Forecasting_&_Performance_Analysis.ipynb` | Full analysis with outputs |
| `blinkit_data.csv` | Dataset |

Open the notebook in [Google Colab](https://colab.research.google.com) or Jupyter, and upload the CSV next to it.

## Next

- Split by item, so the same product never appears in both train and test
- The data has no order dates, so this predicts sales per item and not future months. A true forecast needs dated sales.
