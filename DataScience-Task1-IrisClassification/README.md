# Task 1: Iris Flower Classification

**Author:** Friday Inalegwu | **Track:** Data Science | **Programme:** Oasis Infobyte Internship (OIBSIP)

## Objective

Train machine learning classifiers that identify the species of an iris flower (Setosa, Versicolor or Virginica) from four physical measurements, compare the models, and declare the best one with a justification.

## Dataset

The Iris dataset that ships with scikit-learn, loaded with `sklearn.datasets.load_iris()`. No download is needed.
Reference: [scikit-learn Iris dataset documentation](https://scikit-learn.org/stable/datasets/toy_dataset.html#iris-plants-dataset).

- 150 samples, 50 per species (perfectly balanced classes)
- 4 numeric features: sepal length, sepal width, petal length, petal width (all in cm)
- No missing values

## Steps

1. Load the dataset into a pandas DataFrame.
2. Exploratory data analysis: shape, data types, missing values, descriptive statistics and class balance.
3. Visualisation: pairplot by species, box plots for each feature and a correlation heatmap.
4. Feature selection discussion using ANOVA F-scores and per-species means.
5. Stratified 80/20 train and test split (120 training and 30 test samples).
6. Train four classifiers: Logistic Regression, K-Nearest Neighbours, Decision Tree (max depth 3) and Random Forest (200 trees).
7. Evaluate each model with accuracy, confusion matrix and classification report (precision, recall, F1).
8. Cross-check with 5-fold stratified cross-validation, then declare the best model.

## Key results

| Model | Test accuracy (30 samples) | 5-fold CV accuracy (mean) |
|---|---|---|
| **Decision Tree (max depth 3)** | **0.9667** | 0.9600 |
| K-Nearest Neighbours (k = 5) | 0.9333 | 0.9733 |
| Logistic Regression | 0.9333 | 0.9533 |
| Random Forest (200 trees) | 0.9000 | 0.9600 |

- **Best model: Decision Tree.** It has the highest accuracy on the held-out test set (29 of 30 flowers correct). Its only error is one Versicolor flower predicted as Virginica. It is also the easiest model to explain.
- **Most discriminative features:** petal length (F-score 1180.2) and petal width (F-score 960.0). Sepal length (119.3) is moderately useful and sepal width (49.2) is the weakest. The Random Forest importances agree (petal length 0.454, petal width 0.412).
- Setosa is classified perfectly by every model. All errors are at the Versicolor and Virginica boundary.
- **Caveat:** with only 30 test flowers the differences between models are one or two samples. In cross-validation K-Nearest Neighbours scored highest (0.9733), and the differences between the four models are within one standard deviation, so they are effectively equivalent on this dataset.

## Screenshots

### Pairplot by species
![Pairplot](images/01_pairplot.png)

### Box plots
![Box plots](images/02_boxplots.png)

### Correlation heatmap
![Correlation heatmap](images/03_correlation_heatmap.png)

### Confusion matrices
![Confusion matrices](images/04_confusion_matrices.png)

### Model comparison
![Model comparison](images/05_model_comparison.png)

### Random Forest feature importance
![Feature importance](images/06_feature_importance.png)

## How to run

```bash
# from the repository root
pip install -r DataScience-Task1-IrisClassification/requirements.txt
cd DataScience-Task1-IrisClassification
jupyter notebook Task1_Iris_Classification.ipynb
```

To execute the notebook from the command line and refresh the saved outputs and charts:

```bash
jupyter nbconvert --to notebook --execute --inplace Task1_Iris_Classification.ipynb
```

## Files

- `Task1_Iris_Classification.ipynb`: the commented notebook, saved with its outputs
- `images/`: chart images saved by the notebook
- `requirements.txt`: Python dependencies
