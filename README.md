# Salary Prediction & Work Experience

**Anna Nefedova** · HSE University · Coursework, 2026

A reproducible analysis of work experience and salary, combining exploratory data analysis, ordinary least squares and gradient descent implemented from scratch.

**[Visual report — all charts](RESULTS.md)** · [Exploratory notebook](analysis.ipynb) · [Modeling notebook](modeling.ipynb)

## Research questions

How strongly are salary and experience associated in the sample? Can a simple linear model predict held-out salaries, and can the original scikit-learn fit be approximated by implementing the optimizer manually?

## Selected visual results

![Linear regression fit with training and test observations](figures/salary-prediction.png)

The model captures the positive association between salary and experience. The nine-observation held-out split has R² of 0.9699; the result is encouraging but cannot establish reliable performance outside the small dataset.

![Gradient descent training loss](figures/gradient-descent-convergence.png)

Implementing the gradients directly illustrates the link between MSE optimization and fitted regression parameters. [All figures and interpretations](RESULTS.md).

## Project highlights

- 30 observations; no missing values or exact duplicates.
- Pearson correlation between experience and salary: **0.978**.
- Min–max scaling fitted on training data only to avoid data leakage.
- Reimplemented linear regression using the MSE gradient, with 400 iterations.

### Held-out model evaluation (9 observations)

| Model | MAE | RMSE | R² |
| --- | ---: | ---: | ---: |
| scikit-learn linear regression | 3,401.78 | 4,354.99 | 0.9699 |
| Manual gradient descent | 3,421.32 | 4,348.60 | 0.9700 |

Errors are in the dataset's original salary units.

## Repository structure

- [RESULTS.md](RESULTS.md) — full visual report and interpretation.
- [figures/](figures/) — standalone PNG figures.

- [analysis.ipynb](analysis.ipynb) — EDA, visualization and exploratory scaling.
- [modeling.ipynb](modeling.ipynb) — leakage-aware preprocessing, training, metrics and convergence.
- [data/salary.csv](data/salary.csv) — supplied coursework dataset.
- [requirements.txt](requirements.txt) — environment dependencies.

## View the project

Start with the images in this README or open the [visual report](RESULTS.md) to browse all figures. The notebook is the reproducible code-and-analysis artifact; GitHub normally renders it as a notebook. If the notebook opens as raw JSON or its preview fails, use the standalone visual report or open the notebook in Jupyter.

## Run locally

```bash
pip install -r requirements.txt
jupyter lab
```

Open the notebooks from the repository root and run all cells. The included outputs were regenerated with the supplied CSV.

## Limitations

This small coursework dataset is not a representative labor-market survey. Currency, sampling and original source are undocumented; the dataset is included with the submitter's permission. A high R² on a test split containing nine observations does not demonstrate reliable performance in a larger population. Association is not causation.

**Tools:** pandas, NumPy, Matplotlib, Seaborn, scikit-learn.

The original coursework used AI assistance to clarify programming techniques. The English portfolio presentation, additional checks and reproducibility fixes were prepared with AI assistance.
