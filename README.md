# OIBSIP: Oasis Infobyte Data Science Internship

**Author:** Friday Inalegwu | **Role:** Data Science Intern, Oasis Infobyte (OIBSIP)

This repository holds my task submissions for the Oasis Infobyte Data Science internship. Each task is a commented, fully executed Jupyter notebook with its dataset, charts and a README.

## Tasks

| Task | Project | Folder | Headline result |
|---|---|---|---|
| 1 | Iris Flower Classification | [DataScience-Task1-IrisClassification](DataScience-Task1-IrisClassification/) | Decision Tree best on the test set (96.7% accuracy); petal measurements are the most discriminative features |
| 2 | Unemployment Analysis with Python | [DataScience-Task2-UnemploymentAnalysis](DataScience-Task2-UnemploymentAnalysis/) | Average unemployment rate rose from 9.61% before the COVID-19 lockdown to 20.19% after it |
| 5 | Sales Prediction Using Python | [DataScience-Task5-SalesPrediction](DataScience-Task5-SalesPrediction/) | Degree-2 Polynomial Regression best (R² 0.987); TV is the most impactful channel |

## Tech stack

Python, pandas, NumPy, scikit-learn, matplotlib, seaborn and Jupyter Notebook.

## Repository structure

```
OIBSIP/
├── README.md
├── requirements.txt
├── DataScience-Task1-IrisClassification/
├── DataScience-Task2-UnemploymentAnalysis/
└── DataScience-Task5-SalesPrediction/
```

Every task folder contains the notebook, a README, an `images/` folder with the saved charts and a `requirements.txt`. Tasks 2 and 5 also contain their dataset CSV.

## How to run

```bash
# clone the repository, then from its root folder:
pip install -r requirements.txt
jupyter notebook
```

Then open the notebook inside any task folder and choose Run All.

## Dataset sources

- Task 1: scikit-learn built-in Iris dataset
- Task 2: "Unemployment in India" (originally on Kaggle), taken from a [public GitHub mirror](https://github.com/vedant0321/Unemloyment_analysis_in_india)
- Task 5: Advertising dataset from *An Introduction to Statistical Learning*, taken from a [public GitHub mirror](https://github.com/justmarkham/scikit-learn-videos/blob/master/data/Advertising.csv)
