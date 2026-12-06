# Day-Ahead Electricity Price Forecasting — PJM LMP

**Graduation Project** · Alexandria University · Faculty of Science · Department of Statistics
**Supervisor:** Dr. Nesreen Nabil

Hourly forecasting of **day-ahead Locational Marginal Prices (LMP)** at a single PJM pricing node, comparing classical time-series models (SARIMA, Prophet) with gradient-boosted trees (CatBoost, LightGBM, XGBoost, Random Forest), evaluated on a held-out 14-day (336-hour) window.

---

## Headline results

| Setting | Model | MAE (USD/MWh) | R² | What it measures |
|---|---|---:|---:|---|
| With contemporaneous LMP components | CatBoost | 0.348 | 0.988 | Upper bound — the components sum to the target |
| **Leakage-free, 1-step** | **CatBoost** | **1.386** | **0.812** | **Honest forecasting skill** |
| Leakage-free, 336 h recursive | CatBoost | 2.884 | 0.331 | Multi-day horizon, no future information |

**Important — why there are two R² values.** The target is an exact additive identity:

```
total_lmp_da = system_energy_price_da + congestion_price_da + marginal_loss_price_da
```

This identity holds at every timestamp in the data (verified to machine precision). When the three components at time *t* are used as features, the model can partly reconstruct the target by addition, so **R² = 0.988 is an upper bound, not a pure forecasting result**. The leakage-free ablation — which uses only calendar features, target lags/rolling statistics, and 24-hour-lagged LMP components — is the number to quote against the literature: **R² = 0.812, MAE = $1.39/MWh**.

---

## Problem

Given a univariate hourly series of day-ahead LMPs at `pnode_id = 49786` (ATCO-BUS1, 69 kV, AECO zone), build and compare ten model configurations (eight individual models plus two ensembles), identify the best model on a chronological 14-day test window, validate robustness with walk-forward cross-validation, explain the model with SHAP, and quantify how much of the accuracy comes from structural information versus genuine forecasting skill.

## Dataset

| Item | Value |
|---|---|
| Source | [PJM Interconnection — Data Miner 2](https://dataminer2.pjm.com/feed/da_hrl_lmps), feed `da_hrl_lmps` |
| Download mirror | [Day-Ahead Hourly Electricity Price — Kaggle](https://www.kaggle.com/datasets/pythonafroz/day-ahead-hourly-electricity-price) |
| Node | `pnode_id = 49786` — ATCO-BUS1 (AECO zone) |
| Period | 2023-08-01 04:00 UTC → 2023-12-31 05:00 UTC |
| Frequency | Hourly, 3,650 observations |
| Target | `total_lmp_da` (USD/MWh) |
| Features | `system_energy_price_da`, `congestion_price_da`, `marginal_loss_price_da` |
| Split | Last 336 hours (Dec 17 06:00 → Dec 31 05:00) held out |

**Download.** The raw file `da_hrl_lmps.csv` is ~104.7 MB (≈99.9 MiB), essentially at GitHub's 100 MiB hard limit, so it is **not tracked in this repository** (see `.gitignore`). Download it from the [Kaggle mirror](https://www.kaggle.com/datasets/pythonafroz/day-ahead-hourly-electricity-price) (or the original PJM feed above), filter `pnode_id = 49786`, and place the CSV in the project root. For a stable mirror of the exact filtered file, attach it to a GitHub Release and update this link.

---

## Methodology

1. **EDA** — full-sample and one-week plots, distribution and log-transform check, hour × day-of-week heatmap, STL decomposition (period 24).
2. **Stationarity** — ADF rejects a unit root at level (`-4.842`, `p ≈ 4.5e-5`); KPSS flags slow drift (`1.681`, `p < 0.01`); both agree the first difference is stationary.
3. **Feature engineering (22 features)** — cyclical encodings (hour/day-of-week/month), lags `1, 2, 3, 24, 48, 168`, rolling mean/std over 24 h and 168 h, weekend/holiday/peak flags, and the three contemporaneous LMP components.
4. **Models** — Naive, Seasonal Naive (24 h), SARIMA(2,0,2)(1,0,1)[24], Random Forest, XGBoost, LightGBM, CatBoost, Prophet, plus two equal-weight ensembles.
5. **Evaluation** — MAE, RMSE, MAPE, R² on the 14-day test set; 5-fold walk-forward CV; residual diagnostics; error by hour; SHAP; leakage-free ablation; recursive 7-day forecast with 95% bands.

## Model comparison (14-day hold-out)

Metrics use the contemporaneous LMP components, i.e. the `R² = 0.988` upper-bound setting.

| Model | MAE | RMSE | MAPE | R² |
|---|---:|---:|---:|---:|
| **CatBoost** | **0.348** | **0.489** | **1.72%** | **0.988** |
| LightGBM | 0.454 | 0.656 | 2.19% | 0.979 |
| XGBoost | 0.492 | 0.725 | 2.42% | 0.974 |
| Ensemble (tree models only) | 0.506 | 0.741 | 2.44% | 0.973 |
| Random Forest | 0.932 | 1.377 | 4.42% | 0.906 |
| Ensemble (all models) | 1.333 | 1.685 | 6.08% | 0.859 |
| Naive (t-1) | 1.780 | 2.637 | 7.95% | 0.655 |
| Seasonal Naive (t-24) | 2.912 | 3.859 | 14.00% | 0.261 |
| Prophet | 3.344 | 4.173 | 16.01% | 0.137 |
| SARIMA (2,0,2)(1,0,1)[24] | 4.817 | 5.788 | 21.53% | -0.661 |

The all-model ensemble is dragged down by SARIMA and Prophet; restricting it to tree models recovers R² = 0.973, still below CatBoost.

## Leakage-free ablation

No contemporaneous LMP components; LMP components enter only with a 24-hour lag.

| Model | MAE | RMSE | MAPE | R² |
|---|---:|---:|---:|---:|
| **CatBoost (pure 1-step)** | **1.386** | **1.945** | **6.49%** | **0.812** |
| Random Forest (pure 1-step) | 1.426 | 2.047 | 6.80% | 0.792 |
| LightGBM (pure 1-step) | 1.510 | 2.162 | 7.13% | 0.768 |
| XGBoost (pure 1-step) | 1.558 | 2.153 | 7.51% | 0.770 |
| CatBoost (pure 336 h recursive) | 2.884 | 3.672 | 14.05% | 0.331 |

Even the 336-hour recursive rollout (R² = 0.331) stays well ahead of SARIMA (R² = -0.661) and is competitive with published 24-hour benchmark MAEs of 2.1-3.5 USD/MWh, despite the much longer horizon.

## Validation

5-fold walk-forward CV (CatBoost, 336-hour test blocks):

| Fold | Test window | MAE | RMSE | R² |
|---|---|---:|---:|---:|
| 1 | Oct 22 → Nov 5 | 1.544 | 3.458 | 0.859 |
| 2 | Nov 5 → Nov 19 | 1.152 | 2.101 | 0.942 |
| 3 | Nov 19 → Dec 3 | 0.755 | 1.704 | 0.941 |
| 4 | Dec 3 → Dec 17 | 0.556 | 0.972 | 0.972 |
| 5 | Dec 17 → Dec 31 | 0.348 | 0.489 | 0.988 |
| **Mean ± std** | | **0.871 ± 0.479** | | **0.940 ± 0.050** |

## Figures

**Actual vs. predicted — CatBoost, 14-day hold-out** (R² = 0.988 with contemporaneous components)

![Actual vs predicted](figures/actual_vs_predicted.png)

**SHAP summary — CatBoost.** `system_energy_price_da`, `congestion_price_da` and `lag_1` dominate, which is exactly the structural signal the ablation removes.

![SHAP summary](figures/shap_beeswarm.png)

Additional plots: `figures/model_comparison.png`, `figures/forecast_7day.png`, `figures/feature_importance.png`, `figures/shap_bar.png`.

## Reproducing

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
pip install -r requirements.txt

# Place da_hrl_lmps.csv in the project root, then:
jupyter notebook vpjm_lmp_forecasting.ipynb   # Kernel > Restart & Run All
```

The notebook is deterministic (`RANDOM_STATE = 42`) and writes:

```
electricity_price_model.pkl     best model (CatBoost)
predictions_results.csv         336-hour hold-out predictions + residuals
future_predictions.csv          7-day recursive forecast + 95% bands
model_comparison.csv            all model configurations
walk_forward_cv.csv             5-fold CV
benchmark_comparison.csv        versus published results
ablation_comparison.csv         leakage-free pure-forecasting ablation
```

## Project structure

```
.
├── vpjm_lmp_forecasting.ipynb   # full pipeline (EDA → models → ablation → forecast)
├── requirements.txt
├── 0002.docx / Graduation_Project_Report.pdf
├── model_comparison.csv
├── ablation_comparison.csv
├── walk_forward_cv.csv
├── benchmark_comparison.csv
├── predictions_results.csv
├── future_predictions.csv
├── electricity_price_model.pkl
├── figures/
└── da_hrl_lmps.csv              # not tracked — download from PJM (see Dataset)
```

## Benchmarks

| Source | Market | Horizon | MAE | RMSE |
|---|---|---:|---:|---:|
| Lago et al. 2021 — DNN | PJM (US) | 24 h | ~3.00 | ~5.00 |
| Lago et al. 2021 — LEAR | PJM (US) | 24 h | ~3.50 | ~5.50 |
| Nowotarski & Weron 2018 | Nord Pool | 24 h | ~2.10 | ~3.80 |
| **This project — CatBoost (leakage-free, 1-step)** | **PJM (US)** | **336 h** | **1.386** | **1.945** |

These numbers are not directly comparable: the published benchmarks cover multiple years/nodes and a 24-hour rolling horizon, while this project uses a single low-congestion node and one relatively quiet two-week window. See `benchmark_comparison.csv` and Section 6.3 of the report.

## Team

- Hazem Hesham Abdallah Mohamed
- Fares Ahmed Mohamed Mohamed Elsamman
- Ahmed Hassan Ali Hassan
- Ali Jaber Badri Elsayed Ahmed
- Mohamed Hassan Abdelhalim Ali Ahmed

**Supervisor:** Dr. Nesreen Nabil

## References

- Lago, J., Marcjasz, G., De Schutter, B., & Weron, R. (2021). Forecasting day-ahead electricity prices: A review of state-of-the-art algorithms, best practices and an open-access benchmark. *Applied Energy*, 293, 116983.
- Nowotarski, J., & Weron, R. (2018). Recent advances in electricity price forecasting. *Renewable and Sustainable Energy Reviews*, 81, 1548-1568.
- Prokhorenkova, L. et al. (2018). CatBoost: Unbiased boosting with categorical features. *NeurIPS 31*.
- Taylor, S. J., & Letham, B. (2018). Forecasting at scale. *The American Statistician*, 72(1), 37-45.
- PJM Interconnection. Data Miner 2 — Day-ahead hourly LMPs. https://dataminer2.pjm.com
- Kaggle mirror: Day-Ahead Hourly Electricity Price. https://www.kaggle.com/datasets/pythonafroz/day-ahead-hourly-electricity-price

---

Data © PJM Interconnection. Code and report produced for academic purposes.
