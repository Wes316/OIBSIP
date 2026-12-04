# Task 2: Unemployment Analysis with Python

**Author:** Friday Inalegwu | **Track:** Data Science | **Programme:** Oasis Infobyte Internship (OIBSIP)

## Objective

Explore unemployment data for India to find regional and monthly patterns, and measure the impact of the COVID-19 pandemic and lockdown on unemployment rates.

## Dataset

"Unemployment in India" (`Unemployment in India.csv`), originally published on Kaggle under the title "Unemployment in India". The copy in this folder was downloaded without a login from a public GitHub mirror: [vedant0321/Unemloyment_analysis_in_india](https://github.com/vedant0321/Unemloyment_analysis_in_india). It is identical to a second public mirror ([Yuvraj-arch79/unemployment-india-analysis](https://github.com/Yuvraj-arch79/unemployment-india-analysis)).

- Monthly estimates for 28 regions of India from May 2019 to June 2020, split by rural and urban area
- Columns: Region, Date, Frequency, Estimated Unemployment Rate (%), Estimated Employed, Estimated Labour Participation Rate (%), Area
- 768 rows in the file, of which 28 are completely empty lines, leaving 740 valid records

## Steps

1. Load the data, inspect the shape and data types.
2. Clean: strip spaces from column names and text, rename columns, remove the 28 empty rows, check for duplicates, convert the date column to datetime.
3. Region-wise average unemployment rates, and rural against urban.
4. Month-wise trend of the average unemployment rate.
5. Time-series line chart for six major states (Maharashtra, Uttar Pradesh, Tamil Nadu, Delhi, Bihar, Karnataka).
6. Bar chart of the top 10 states by average unemployment rate.
7. Correlation heatmap of the unemployment rate, employed count and labour participation rate.
8. Pre-COVID against post-COVID comparison (split at 1 April 2020).
9. Written observations after every chart and table.

## Key results

| Finding | Value |
|---|---|
| Valid records after cleaning | 740 (28 regions, May 2019 to June 2020) |
| Highest average unemployment rate | Tripura 28.35%, Haryana 26.28%, Jharkhand 20.58%, Bihar 18.92%, Himachal Pradesh 18.54% |
| Lowest average unemployment rate | Meghalaya 4.80%, Odisha 5.66%, Assam 6.43% |
| Rural against urban average | 10.32% against 13.17% |
| Monthly average, May 2019 to Mar 2020 | between 8.87% and 10.70% |
| Monthly average, Apr 2020 and May 2020 | 23.64% and 24.88% |
| Monthly average, Jun 2020 | 11.90% |
| Pre-COVID mean unemployment rate | 9.61% |
| Post-COVID mean unemployment rate | 20.19% (+10.58 points, +110%) |
| Labour participation rate, before and after | 43.82% to 38.05% |
| Largest increases after the lockdown | Puducherry +56.12 points, Jharkhand +30.94, Tamil Nadu +28.57, Bihar +23.00, Karnataka +15.88 |

**Notes and limitations**

- The dataset has no separate "employment rate" column, so the heatmap uses the estimated employed count. The correlations are weak (unemployment rate and employed count -0.22, labour participation rate close to 0 with both).
- Pre-COVID is May 2019 to March 2020 (11 months) and post-COVID is April to June 2020 (3 months), which includes the partial recovery in June 2020.
- State averages are simple means of monthly estimates and are not weighted by population.

## Screenshots

### Monthly trend
![Monthly trend](images/01_monthly_trend.png)

### Major states over time
![Major states time series](images/02_state_time_series.png)

### Top 10 states
![Top 10 states](images/03_top10_states.png)

### Correlation heatmap
![Correlation heatmap](images/04_correlation_heatmap.png)

### Pre-COVID against post-COVID
![Pre and post COVID](images/05_pre_post_covid.png)

## How to run

```bash
# from the repository root
pip install -r DataScience-Task2-UnemploymentAnalysis/requirements.txt
cd DataScience-Task2-UnemploymentAnalysis
jupyter notebook Task2_Unemployment_Analysis.ipynb
```

To execute the notebook from the command line and refresh the saved outputs and charts:

```bash
jupyter nbconvert --to notebook --execute --inplace Task2_Unemployment_Analysis.ipynb
```

## Files

- `Task2_Unemployment_Analysis.ipynb`: the commented notebook, saved with its outputs
- `Unemployment in India.csv`: the dataset
- `images/`: chart images saved by the notebook
- `requirements.txt`: Python dependencies
