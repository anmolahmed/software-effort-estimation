# Software Effort Estimation: MLP, MLR and Random Forest

Artificial Intelligence for Engineers (1502410), University of Sharjah. Regression course project.

## Files
- `Software_Effort_Estimation.ipynb`: main project notebook, already run, with outputs.
- `ARFF_to_CSV.ipynb`: converts the original `china.arff` to `china.csv`.
- `china.arff`: original dataset from Zenodo.
- `china.csv`: the converted dataset used by the notebook (499 projects, 19 columns).
- `figures/`, `tables/`: every figure and table produced by the notebook, used in the report.
- `requirements.txt`: Python packages needed to run locally.

## How to run (Google Colab)
1. Upload `Software_Effort_Estimation.ipynb` to Colab.
2. Runtime > Run all, then upload `china.csv` when asked.
3. The run takes about 3 minutes. Figures and tables are downloaded as zip files at the end.

## Dataset
China dataset (PROMISE repository), Zenodo record 268446: https://zenodo.org/records/268446

## Method summary
- 75/25 train/test split (seed 42); the same test set is used for all three models.
- Removed: ID, constant Dev.Type, effort-derived columns (leakage), Duration, and the Added/Changed/Deleted breakdown (it sums exactly to Input+Output+Enquiry+File+Interface in every project).
- No missing values. IQR outliers detected; keeping them gave lower CV error.
- Log transform of size features and effort.
- Feature selection: forward stepwise (required for regression), compared with LASSO and RFE. Each method is re-run inside every CV fold. Stepwise is used: AFP, Interface, Enquiry.
- MLP: one hidden layer; 54 trials varying neurons (5-100), activation (logistic, tanh, relu) and solver (adam, lbfgs, sgd); alpha and tolerance fixed. Best converged trial: 5 neurons, logistic, lbfgs.
- Results: MLR has the lowest test error (MAE 2,190 person-hours, R² 0.45).

## Reproducibility
- The saved outputs, figures and tables in this package all come from ONE run. Its package versions are in `requirements.txt` and `tables/Table_software_versions.csv`.
- With other library versions the numbers can change slightly, and a different MLP trial may win. Use the numbers of a single run throughout the report.
- No upper cap is applied to predictions. Cross-validation scores (training set) and test-set scores are reported in separate tables.


## Results (test set, 125 projects)

| Model | MAE (person-hours) | R² |
|---|---|---|
| Multiple linear regression | 2,190 | 0.45 |
| Random Forest | 2,349 | 0.44 |
| MLP | 2,405 | 0.33 |
