# Task 5: Sales Prediction Using Python

**Author:** Friday Inalegwu | **Track:** Data Science | **Programme:** Oasis Infobyte Internship (OIBSIP)

## Objective

Predict product sales from advertising spend on three media channels (TV, Radio and Newspaper), and identify which channel has the greatest impact on sales.

## Dataset

The classic `Advertising.csv` dataset from the book *An Introduction to Statistical Learning*. It was downloaded without a login from a public GitHub mirror: [justmarkham/scikit-learn-videos](https://github.com/justmarkham/scikit-learn-videos/blob/master/data/Advertising.csv). The values are identical to a second public mirror ([nguyen-toan/ISLR](https://github.com/nguyen-toan/ISLR/blob/master/dataset/Advertising.csv)). The unnamed index column in the source was dropped.

- 200 markets, 4 numeric columns: TV, Radio, Newspaper (advertising spend in thousands of dollars) and Sales (thousands of units)
- No missing values and no duplicate rows

## Steps

1. Load the data and run EDA: null check, descriptive statistics and a pairplot.
2. Scatter plots of Sales against TV, Radio and Newspaper spend.
3. Correlation matrix heatmap.
4. 80/20 train and test split (160 training and 40 test samples).
5. Train a Linear Regression baseline, a degree-2 Polynomial Regression and a Random Forest Regressor.
6. Evaluate with MAE, RMSE and R².
7. Residual analysis for the best model.
8. Interpret channel impact with coefficients, standardised coefficients and permutation importance.

## Key results

Test set results (40 markets):

| Model | MAE | RMSE | R² |
|---|---|---|---|
| **Polynomial Regression (degree 2)** | **0.5262** | **0.6426** | **0.9869** |
| Random Forest (200 trees) | 0.6289 | 0.7577 | 0.9818 |
| Linear Regression (baseline) | 1.4608 | 1.7816 | 0.8994 |

- **Best model:** Polynomial Regression (degree 2). Its residuals scatter randomly around zero (mean 0.017, standard deviation about 0.65), with no obvious systematic pattern.
- **Most impactful channel: TV.** Standardised coefficients are TV 3.76, Radio 2.79 and Newspaper 0.06. Random Forest permutation importance is TV 1.39, Radio 0.54 and Newspaper 0.00.
- **Radio is the most efficient per dollar:** the Linear Regression coefficients are 0.189 for Radio, 0.045 for TV and 0.003 for Newspaper (extra thousand units of sales per extra thousand dollars of spend).
- **Newspaper has almost no independent effect.** It correlates with Sales (0.23), but this is largely explained by its correlation with Radio spend (0.35).
- Correlations with Sales: TV 0.782, Radio 0.576, Newspaper 0.228.
- **Limitations:** a small dataset, a single train and test split, and observational data, so the results show association and not cause.

## Screenshots

### Pairplot
![Pairplot](images/01_pairplot.png)

### Sales against each channel
![Scatter plots](images/02_scatter_plots.png)

### Correlation heatmap
![Correlation heatmap](images/03_correlation_heatmap.png)

### Model comparison
![Model comparison](images/04_model_comparison.png)

### Residual analysis of the best model
![Residual plot](images/05_residual_plot.png)

### Channel impact
![Channel impact](images/06_channel_impact.png)

## How to run

```bash
# from the repository root
pip install -r DataScience-Task5-SalesPrediction/requirements.txt
cd DataScience-Task5-SalesPrediction
jupyter notebook Task5_Sales_Prediction.ipynb
```

To execute the notebook from the command line and refresh the saved outputs and charts:

```bash
jupyter nbconvert --to notebook --execute --inplace Task5_Sales_Prediction.ipynb
```

## Files

- `Task5_Sales_Prediction.ipynb`: the commented notebook, saved with its outputs
- `Advertising.csv`: the dataset
- `images/`: chart images saved by the notebook
- `requirements.txt`: Python dependencies
