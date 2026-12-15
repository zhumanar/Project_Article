# Data-Driven Early Identification of At-Risk Students in University Physical Education: A Longitudinal Learning Analytics and Adaptive Retesting Simulation Study

This repository contains the reproducible computational pipeline, statistical scripts, supervised machine learning cross-validation benchmarks, and Monte Carlo simulation code accompanying the manuscript submitted to *Education and Information Technologies* (Springer Nature).

## Repository Contents

* `reproduce_analysis_EN.ipynb` — Complete Jupyter Notebook reproducing all descriptive statistics, longitudinal paired comparisons, quartile risk classifications, repeated stratified 5-fold cross-validation ML benchmarks, ADEMP Monte Carlo simulations (20,000 replications per scenario), summary CSV tables, and high-resolution figures (300 DPI).
* `tables/` — De-identified summary CSV outputs corresponding to Tables 1–5 in the manuscript:
  * `sample_characteristics.csv` — Baseline anthropometric summary statistics ($N = 120$).
  * `longitudinal_statistics.csv` — Paired longitudinal changes, 95% confidence intervals, Cohen's $d_z$, and Spearman rank correlations ($\rho$).
  * `quartile_classification.csv` — Diagnostic classification metrics (Sensitivity, Specificity, PPV, Cohen's $\kappa$, and bootstrap ROC AUC) for Year 1 predictors of Year 2 lowest-quartile membership.
  * `ml_metrics.csv` — Internal $10 \times 5$-fold stratified cross-validation benchmarking comparing the equal-weight composite index against L2-regularized logistic regression, random forest, and gradient boosting classifiers.
  * `simulation_thresholds.csv` — Monte Carlo simulation results for single-trial screening precision across reliability levels ($r \in [0.75, 0.99]$) and selection cutoffs ($q \in \{10\%, 25\%, 33\%\}$).
  * `simulation_budgets.csv` — Two-stage adaptive borderline retesting vs. random retesting precision across secondary trial budgets ($b = 0$ to $120$) under independent ($\gamma = 0$) and correlated ($\gamma = 0.50$) errors.
* `figures/` — Publication-grade visual outputs (`Figure 1`–`Figure 10`) generated at 300 DPI.

## Data Availability & Privacy Statement

In accordance with institutional ethics approval and participant privacy protections, individual-level raw student assessment records (`данные.xlsx`) are restricted and excluded from this public repository. De-identified summary datasets are provided in `tables/`, and individual-level data are available from the corresponding author upon reasonable request.

## Requirements & Execution

To run the computational pipeline locally, install the required Python packages (Python 3.10+):

```bash
pip install numpy pandas scipy scikit-learn matplotlib openpyxl jupyter
```

Launch Jupyter Lab or Jupyter Notebook and run all cells in `reproduce_analysis_EN.ipynb`:

```bash
jupyter notebook reproduce_analysis_EN.ipynb
```

## Citation

If you use this code or simulation framework in your research, please cite the accompanying manuscript:

> [Author 1], [Author 2], & [Author 3]. (2026). Data-Driven Early Identification of At-Risk Students in University Physical Education: A Longitudinal Learning Analytics and Adaptive Retesting Simulation Study. *Education and Information Technologies* (Manuscript submitted for publication).
<img width="432" height="639" alt="image" src="https://github.com/user-attachments/assets/49d28d44-bd04-46b5-a701-eece633f19b2" />
