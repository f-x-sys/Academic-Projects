# UCI Bank Marketing Classification

Predicting term-deposit subscriptions to help prioritize marketing calls using information available before contact.

## Executive summary

This project uses the UCI Bank Marketing dataset, with 45,211 observations, to predict whether a customer will subscribe to a term deposit (`y = yes/no`). The project summary reports 11 pre-contact predictors and a workflow covering exploratory analysis, preprocessing, feature selection, model comparison, cross-validation, hyperparameter tuning, threshold selection, and held-out test evaluation.

XGBoost was selected as the final model. Reported test Average Precision (AP) was **0.3858**, with an **F1-score of 0.4145** at a decision threshold of **0.1787**. Among the 100 highest-ranked test observations, **77% subscribed**. These results support investigating customer ranking as a way to allocate limited calling capacity.

**Evidence status:** The results and workflow below come from the prior project summary. The Bank Marketing notebook, data, saved model, and original environment were unavailable when this documentation was prepared. Results have not been independently reproduced, and `requirements.txt` is a provisional dependency list rather than a verified environment lock.

## Dataset and prediction scope

- **Source:** [UCI Machine Learning Repository — Bank Marketing](https://archive.ics.uci.edu/dataset/222/bank+marketing).
- **Context:** Telephone marketing campaigns by a Portuguese banking institution.
- **Size:** 45,211 observations, consistent with the full original dataset variant; confirm the exact input file in the notebook.
- **Target:** Whether a customer subscribes to a term deposit.
- **Inputs:** 11 pre-contact predictors, as reported in the project summary. The exact feature list requires notebook verification.

The intended prediction point is before a marketing call. Features must therefore be available at that point. In particular, the current call's duration cannot be used for this purpose. The project summary states that unavailable information was excluded; the actual feature exclusions should be checked against the notebook before reproducing or deploying the model.

## Methodology

The prior project summary describes the following completed stages:

1. Exploratory data analysis and data preparation.
2. Feature engineering, preprocessing, and feature selection.
3. Classification model development and comparison.
4. Cross-validation, hyperparameter tuning, and XGBoost selection.
5. Classification threshold optimization using validation data.
6. Held-out test evaluation, Top-K analysis, and permutation importance.

The other candidate algorithms, split proportions, random seeds, preprocessing settings, cross-validation design, and tuned parameters are not available in the supplied context. Time-based validation was discussed but not implemented.

For reproduction, verify that preprocessing and feature selection are fitted within training folds, model and threshold selection use development data only, and the held-out test set is reserved for final evaluation.

## Reported results

| Measure | Value | Interpretation |
| --- | ---: | --- |
| Selected model | XGBoost | Final model reported by the project |
| Tuned cross-validation AP | 0.3846 | Development-stage ranking performance |
| Held-out test AP | 0.3858 | Precision-recall performance across score thresholds |
| Selected decision threshold | 0.1787 | Cutoff used to classify a customer as a predicted subscriber |
| Test F1-score | 0.4145 | Harmonic mean of precision and recall at the selected cutoff |
| Test Top-100 precision | 77% | 77 subscribers among the 100 highest-ranked test observations |
| Leading permutation-importance feature | `poutcome` | Outcome of a previous marketing campaign |

AP is not classification accuracy. Its interpretation depends on the positive-class prevalence, which should be reported from the actual test split. Top-100 precision describes one selected group in the historical test set; it is not an expected conversion rate for every future campaign.

## Key findings

- **Ranking is directly relevant to limited call capacity.** Top-100 precision evaluates the customers a team might contact first, whereas a single classification cutoff answers a different operational question.
- **The selected cutoff was below 0.50.** A threshold of 0.1787 produced the reported F1-score. Its suitability for deployment still depends on contact costs, customer value, and available capacity.
- **Previous campaign outcome mattered.** `poutcome` had the highest reported permutation importance. This indicates predictive contribution in the evaluated model; it does not establish a causal effect or the direction of that effect.
- **Development and test AP were close.** The reported values are consistent across those evaluations, but do not establish stability over time or quantify uncertainty.

The available summary does not include competitor scores, so the size of XGBoost's advantage over other models cannot be stated.

## Business implications

A marketing team could score eligible customers before contact, sort them by predicted subscription score, and select the highest-ranked customers up to its call budget. Top-K performance should be evaluated at several realistic campaign sizes rather than assuming that Top-100 performance applies to a larger list.

For a yes/no calling rule, the reported threshold can serve as an experimental starting point. An operating threshold should then be selected using validation data and business costs. Model scores should not be treated as calibrated probabilities without checking calibration.

A prospective pilot should compare the proposed targeting approach with the existing process, measuring subscriptions, cost per subscription, and incremental value. Historical classification results alone do not demonstrate additional subscriptions caused by contacting a customer or prove campaign profitability.

## Limitations

- **Class imbalance:** Accuracy alone can conceal weak subscriber detection. Report precision, recall, AP, and the positive-class prevalence alongside operational Top-K measures.
- **Historical data:** Customer behavior, products, and campaign practices may differ from current conditions.
- **No time-based validation:** The reported evaluation does not directly test performance on a later campaign period. A chronological holdout is a useful next step where the available chronology supports it.
- **Incomplete reproducibility evidence:** The notebook and environment were unavailable. Exact features, data loading, split design, model settings, package versions, and reported outputs still require verification.
- **Limited performance detail:** Confidence intervals, full precision/recall results, and calibration results were not supplied. The Top-100 result is based on a small selected subset.
- **Predictive rather than causal evidence:** Feature importance and subscription scores do not measure the incremental effect of a marketing call.

## V2 — Proposed Development

**Objective:** Extend the existing project rather than recreate the same analysis.

Potential extensions:

1. **Probability Calibration:** Examine reliability curves and compare calibrated versus uncalibrated probabilities.
2. **Cost-Sensitive Targeting:** Introduce marketing contact costs, expected subscription value, and campaign capacity constraints.
3. **Model Explainability:** Extend permutation importance with SHAP, where appropriate.
4. **Model Robustness:** Evaluate stability across customer segments and, if suitable temporal information becomes available, across future campaign periods.
5. **Alternative Modeling:** Compare additional approaches such as class weighting, calibrated models, or alternative gradient-boosting implementations.
6. **Business Simulation:** Compare model-based targeting against random targeting under explicitly defined economic assumptions.
7. **Deployment Readiness:** Define prediction inputs, preprocessing consistency, monitoring requirements, and data availability checks.

These are candidate extensions, not previously completed tasks. Prioritize them based on available data, time, and learning objectives.

## Installation and notebook use

Place these three files at the root of the project repository alongside the actual project files. No notebook filename or repository layout is assumed here.

Create an isolated Python environment:

```sh
python -m venv .venv
```

Activate it on Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Or on macOS/Linux:

```sh
source .venv/bin/activate
```

Install the provisional packages and launch JupyterLab:

```sh
python -m pip install -r requirements.txt
python -m jupyterlab
```

Open the actual Bank Marketing notebook and select the environment's Python kernel. Obtain the required dataset variant from the linked UCI page, inspect the notebook's data-loading cell, and configure its input location accordingly. Restart the kernel and run all cells in order.

**Before claiming a reproducible release:** reconcile the requirements with every notebook import, verify a compatible Python version, record package versions from a successful clean run, and document the actual data-loading procedure, feature list, split settings, seeds, and tuned parameters. Confirm that the resulting metrics match the table above. Installing this unpinned list alone does not guarantee reproduction.

## Repository hygiene

The supplied `.gitignore` excludes local environments, caches, Jupyter checkpoints, secrets, and common generated model files. Notebook files, CSV data, and report figures are not ignored globally, so review their contents before committing. Commit the final notebook and any data-source instructions needed to reproduce it.

## Data attribution

Dataset reference: Moro, S., Rita, P., and Cortez, P. (2014). *Bank Marketing* [Dataset]. UCI Machine Learning Repository. [Dataset DOI](https://doi.org/10.24432/C5K306).

Consult the [UCI dataset page](https://archive.ics.uci.edu/dataset/222/bank+marketing) for dataset documentation and license terms. This README does not assign a license to the project's code.

