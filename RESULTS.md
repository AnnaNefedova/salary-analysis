# Salary prediction — visual results

[← Project overview](README.md)

Visual report of the exploratory analysis, held-out regression and manually implemented gradient descent. Figures are exported from the executed notebooks.

## 1. Data distribution

![Histograms of salary and experience](figures/salary-and-experience-distributions.png)

The dataset contains 30 observations. This is a small educational sample, not a representative labor-market dataset.

## 2. Relationship between experience and salary

![Scatter plot of experience versus salary](figures/salary-vs-experience.png)

The Pearson correlation is 0.978, indicating a strong positive linear association in this sample.

## 3. Model predictions

![Linear regression fit with separate training and test observations](figures/salary-prediction.png)

The held-out R² is 0.9699 on nine observations. The training-only scaling avoids leaking information from the test split.

## 4. Implementation from scratch

![MSE learning curve on a log scale](figures/gradient-descent-convergence.png)

The manually implemented optimizer minimizes training MSE over 400 iterations. Its held-out R² of 0.9700 is close to the scikit-learn baseline.

## Interpretation and reproducibility

Full calculations: [EDA](analysis.ipynb) and [regression and gradient descent](modeling.ipynb). The dataset's units and sampling provenance are undocumented.
