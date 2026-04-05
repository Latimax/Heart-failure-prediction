# Heart Failure Prediction

This project contains a Jupyter notebook, [heart_failure_prediction.ipynb](/c:/Users/Latimax/Desktop/Project/Data%20Science/Heart%20failure%20prediction/heart_failure_prediction.ipynb), that explores a clinical heart failure dataset and builds a simple baseline model to predict the `DEATH_EVENT` outcome.

## Project Files

- [heart_failure_prediction.ipynb]: the full analysis workflow.
- [heart_failure_clinical_records_dataset.csv]: the source dataset used by the notebook.

## What the Notebook Contains

The notebook is organized as a straightforward end-to-end analysis:

1. **Library imports**
   It imports `numpy`, `pandas`, `matplotlib`, `seaborn`, and the required `scikit-learn` utilities for splitting data, training a model, and evaluating predictions.
2. **Dataset loading**
   The CSV file is loaded into a pandas DataFrame and the first five rows are displayed to confirm the structure.
3. **Data preprocessing checks**
   The notebook checks for missing values, reviews column types with `df.info()`, summarizes numeric columns with `df.describe().T`, and checks for duplicate rows.
4. **Exploratory data analysis**
   It explores the target variable `DEATH_EVENT`, plots histograms for all features, and generates a correlation heatmap.
5. **Feature analysis**
   It compares three important variables against the target using boxplots:
   `age`, `serum_creatinine`, and `ejection_fraction`.
6. **Model preparation**
   The target column `DEATH_EVENT` is separated from the input features, then the data is split into training and test sets using a 70/30 split.
7. **Baseline model training**
   A logistic regression model with the `liblinear` solver is trained as a simple baseline classifier.
8. **Model evaluation**
   The notebook prints a classification report, displays a confusion matrix, and reports overall accuracy.

## Dataset Snapshot

Based on the saved notebook output:

- The dataset has **299 rows** and **13 columns**.
- The notebook reports **no missing values**.
- The notebook reports **no duplicate rows**.
- `DEATH_EVENT` is the prediction target.

## Current Saved Result

In the saved notebook output, the logistic regression baseline reaches **83.33% accuracy** on the test split.

Because `train_test_split()` is used without a fixed `random_state`, this result may change when the notebook is run again.

## How to Run

Open [heart_failure_prediction.ipynb] in Jupyter Notebook or VS Code and run the cells from top to bottom.

Required Python packages:

- `numpy`
- `pandas`
- `matplotlib`
- `seaborn`
- `scikit-learn`
- `jupyter`
