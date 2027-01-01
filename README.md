# A Comparative Study of Linear and Tree-Based Classification Models for Breast Cancer Diagnosis

This project compares six classification models for predicting whether a breast tumor is benign or malignant, using the Wisconsin Diagnostic Breast Cancer data. The analysis was done in R.

This was completed as a course project for STA 545 in Fall 2025 at the University at Buffalo.

## Data

The Wisconsin Diagnostic Breast Cancer data set has 569 observations and 30 predictors that describe cell nuclei measured from digitized images (for example, radius, texture, concavity, and smoothness). The response is the diagnosis: benign (B) or malignant (M).

The data are publicly available from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic). To run the code, save the file as `data/wbc.csv`.

## Methods

- Explored the correlation structure and class separation with a correlation heatmap and density plots.
- Split the data into 70% training and 30% test sets.
- Fit six models: logistic regression, ridge and lasso logistic regression (tuned with 10-fold cross-validation), a pruned classification tree, random forest, and logistic regression on the first 10 principal components.
- Compared models by test-set misclassification rate.
- Used bootstrap resampling of the test set to estimate the variability of the misclassification rate.

## Main Results

| Model | Test Misclassification Rate |
|---|---|
| Logistic Regression | 5.26% |
| Ridge | 2.92% |
| Lasso | 2.34% |
| Pruned Tree | 11.11% |
| Random Forest | 4.09% |
| PCA + Logistic | 3.51% |

- Lasso had the lowest misclassification rate and the smallest bootstrap variability.
- The first 10 principal components explained about 95% of the total variance.
- Random forest ranked perimeter worst, concave points worst, and area worst as the most important predictors.

## Files

- [`code/breast_cancer_classification.qmd`](code/breast_cancer_classification.qmd): full R code (Quarto)
- [`Breast_Cancer_Classification_Report.pdf`](Breast_Cancer_Classification_Report.pdf): final report

## How to Run

1. Download the data and save it as `data/wbc.csv`.
2. Install the R packages listed at the top of the code file.
3. Open `code/breast_cancer_classification.qmd` in RStudio and click Render, or run the code chunk.

## Author

Kakoli Khatun
