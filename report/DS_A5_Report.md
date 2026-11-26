# DS-A5 | Time-Series Rolling Evaluation Lab

**Title:** Rolling Time-Series Forecasting of Marine Phosphate
Concentrations under Biogeochemical Drift

**Name:** Massam Ali

## 1. Data Provenance and Feature Availability

### 1.1 Data Source and Temporal Coverage

The dataset was obtained from the Hawaii Ocean Time-series
(HOT) bottle data extraction portal. The original dataset
contains 35,974 observations and 17 variables, covering
October 2010 to December 2024. Among these observations,
7,175 contain phosphate measurements. The original data file was retained without modification, and its version was recorded using a SHA256 checksum
to ensure reproducibility.

### 1.2 Data Preparation

Missing-value indicators (-9) were converted to NaN,
and sampling dates and times were combined into a single
timestamp. Observations were arranged chronologically
and restricted to the near-surface pressure interval
of 0–30 dbar. Phosphate concentrations were aggregated into monthly
means. Missing months were retained without interpolation
to preserve the original temporal structure.

![Monthly near-surface phosphate concentrations](../figures/monthly_phosphate.png)

**Figure 1.** Monthly variation in near-surface phosphate
concentrations at Station ALOHA between 2010 and 2024.

### 1.3 Feature-Availability Map

The observation time and data availability time were
treated separately to reduce temporal information leakage.
Documented nutrient release metadata covered 118 of
129 relevant cruises. The remaining 11 cruises had
undocumented release dates.

| Feature or label | Role | Availability |
|---|---|---|
| Calendar month | Calendar information | Known in advance |
| Month_sin | Ridge predictor | Known in advance |
| Month_cos | Ridge predictor | Known in advance |
| Historical phosphate | Persistence predictor | After documented release |
| Previous-year phosphate | Seasonal-naive predictor | After documented release |
| Monthly phosphate | Training label | After month completion and documented release |
| Future phosphate | Evaluation label | Retrospective evaluation only |

Monthly observations with undocumented availability
were excluded from eligible training windows. Documented
nutrient release dates were used as availability proxies,
while exact historical measurement versions remain
unverified.

## 2. Forecasting Methodology

### 2.1 Persistence and Seasonal-naive Baselines

Persistence and seasonal-naive forecasting were used
as baseline methods. Persistence predicts phosphate
concentration using the most recent historically
available observation. Seasonal-naive forecasting uses
the corresponding month of the previous year, provided
that the measurement was available before the forecast
origin.

Unavailable seasonal-naive predictions were retained
as missing values.

### 2.2 Ridge Regression

Ridge regression was selected as the forecasting model,
with a regularization parameter (alpha) of 1.0.
Calendar months were transformed into sine and cosine
features to represent annual seasonality.

The model pipeline consisted of StandardScaler and
Ridge regression. No additional environmental predictors
or hyperparameter optimization were included.

### 2.3 Expanding-Window Rolling Evaluation

An expanding-window approach was implemented with a
one-month forecasting horizon. The initial training
period covered 60 calendar months, with a minimum
requirement of 12 eligible training observations.

| Parameter | Configuration |
|---|---|
| Forecasting target | Monthly phosphate concentration |
| Pressure interval | 0–30 dbar |
| Temporal resolution | Monthly |
| Forecast horizon | One month |
| Evaluation method | Expanding window |
| Initial training period | 60 months |
| Minimum training observations | 12 |
| Candidate forecast origins | 111 |
| Ridge alpha | 1.0 |
| Random seed | 42 |
| Evaluation metrics | MAE and RMSE |

A total of 111 forecast records were generated.
Among these, 15 common origins contained observed
phosphate concentrations and valid predictions from
all three forecasting methods.

### 2.4 Preprocessing and Leakage Assertions

A new model pipeline was initialized at each rolling
origin. Standardization and Ridge regression were
fitted exclusively using eligible training observations.

Temporal leakage assertions were executed to verify
chronological ordering, unique monthly observations,
non-missing training labels and documented availability
dates preceding the forecast origin.

All implemented assertions passed. However, these
checks establish consistency with the documented
release-date proxies rather than independently
verified historical measurement versions.

Raw forecasting predictions and training-window
information were automatically saved in
results/rolling_predictions.csv.

## 3. Forecasting Results

### 3.1 Model Performance

A total of 111 rolling forecast records were generated
between October 2015 and December 2024. However, only
15 common evaluation origins contained valid observations
and predictions from all three forecasting methods.

**Table 1.** Forecasting performance across common
evaluation origins.

| Model | MAE (µmol/kg) | RMSE (µmol/kg) | Origins |
|---|---:|---:|---:|
| Persistence | 0.0171 | 0.0218 | 15 |
| Seasonal-naive | 0.0271 | 0.0353 | 15 |
| Ridge regression | 0.0275 | 0.0325 | 15 |

Persistence produced the lowest MAE and RMSE among
the three forecasting methods. Seasonal-naive produced
a slightly lower MAE than Ridge regression, whereas
Ridge regression produced a lower RMSE than seasonal-naive.

The results indicate that Ridge regression did not improve
forecasting accuracy relative to the persistence baseline
over the evaluated origins.

### 3.2 Error-over-Time Analysis

Absolute forecasting errors varied across the evaluation
period. Although persistence produced the lowest overall
errors, its performance was not consistently superior
at every forecast origin.

![Absolute forecasting error over time](../figures/forecast_error_over_time.png)

**Figure 2.** Temporal variation in absolute forecasting
errors for persistence, seasonal-naive and Ridge regression
across 15 common evaluation origins.

Relatively large forecasting errors were observed during
specific periods, indicating limitations in the ability
of the models to represent changes in phosphate
concentrations.

The figure represents only common scored origins.
Connecting lines do not indicate continuous error
measurements between these origins.

The individual predictions, absolute errors and performance
metrics are retained in the following files:

- results/rolling_predictions.csv
- results/rolling_errors.csv
- results/performance_summary.csv

## 4. Drift and Critical-Period Failure Diagnosis

### 4.1 Temporal Drift

The common evaluation origins were divided into two
periods: before 2020 and from 2020 onwards. Mean phosphate
concentration, standard deviation and forecasting errors
were compared to identify potential temporal drift.

**Table 2.** Comparison of phosphate concentrations
and persistence errors between evaluation periods.

| Parameter | Before 2020 | 2020 onwards |
|---|---:|---:|
| Evaluation origins | 9 | 6 |
| Mean phosphate (µmol/kg) | 0.0404 | 0.0601 |
| Standard deviation (µmol/kg) | 0.0151 | 0.0207 |
| Persistence MAE (µmol/kg) | 0.0173 | 0.0168 |

The later period exhibited higher mean phosphate
concentrations and greater variability, suggesting
a potential change in the distribution of the
forecasting target.

Despite this change, persistence maintained relatively
stable forecasting performance across both periods.

The observed differences suggest potential temporal
drift. However, the limited and unevenly distributed
evaluation origins prevent confirmation of statistically
significant drift.

The year 2020 was selected as a descriptive comparison
boundary rather than a statistically identified
change point.

### 4.2 Critical-Period Failure

The maximum absolute forecasting error was identified
for each method to examine periods of poor forecasting
performance.

**Table 3.** Critical forecasting periods and maximum
absolute errors.

| Model | Period | Actual | Predicted | Absolute error |
|---|---|---:|---:|---:|
| Persistence | Dec 2024 | 0.0360 | 0.0860 | 0.0500 |
| Seasonal-naive | Oct 2015 | 0.0360 | 0.1180 | 0.0820 |
| Ridge regression | Oct 2015 | 0.0360 | 0.0985 | 0.0625 |

All concentrations and errors are expressed in µmol/kg.

All three methods overestimated phosphate concentrations
during their respective critical periods.

Delayed measurement availability may limit the
responsiveness of persistence, while seasonal-naive
forecasting assumes recurring annual patterns.
Calendar-based Ridge regression cannot explicitly
represent abrupt changes in marine biogeochemical
processes.

Although persistence performed best overall, its failure
in December 2024 demonstrates that lower average errors
do not guarantee reliable predictions at every origin.

The specific biogeochemical causes of these forecasting
failures remain unresolved.

The supporting numerical results are retained in:

- results/drift_summary.csv
- results/critical_period_summary.csv

## 5. Monitoring, Retraining and Fallback Plan

### 5.1 Monitoring Strategy

Forecasting performance should be monitored using MAE
and RMSE whenever new observed phosphate concentrations
become available.

The mean and standard deviation of phosphate
concentrations should also be monitored to identify
potential changes in the target distribution.

The historical evaluation results provide reference
values for subsequent performance monitoring.

| Monitoring indicator | Reference value |
|---|---:|
| Persistence MAE | 0.0171 |
| Persistence RMSE | 0.0218 |
| Seasonal-naive MAE | 0.0271 |
| Seasonal-naive RMSE | 0.0353 |
| Ridge MAE | 0.0275 |
| Ridge RMSE | 0.0325 |

All error metrics are expressed in µmol/kg.

### 5.2 Retraining Strategy

Ridge regression should be retrained when new phosphate
measurements with documented availability become
eligible for training.

Standardization and model fitting must be repeated
using only the updated training window. Temporal
leakage assertions must be checked before generating
new forecasts.

### 5.3 Fallback Strategy

Persistence is recommended as the primary forecasting
method because it achieved the lowest MAE and RMSE
during the rolling evaluation.

| Condition | Recommended action |
|---|---|
| New eligible observations | Update training window |
| Increasing forecasting errors | Review performance and potential drift |
| Ridge underperforms persistence | Retain persistence |
| Fewer than 12 eligible training observations | Use persistence if available |
| Unknown measurement availability | Exclude affected training observations |
| Failed temporal leakage assertion | Suspend forecasting and inspect data |
| No eligible historical phosphate | Suspend prediction |

The proposed monitoring and retraining conditions are
based on the retrospective evaluation results.
Their effectiveness has not been independently
validated under operational forecasting conditions.

## 6. Findings and Limitations

### 6.1 Key Findings

- Persistence achieved the lowest MAE (0.0171 µmol/kg)
  and RMSE (0.0218 µmol/kg) across 15 common
  evaluation origins.

- Ridge regression did not outperform the persistence
  baseline, representing a negative experimental result.

- Higher mean phosphate concentrations and increased
  variability after 2020 suggest potential temporal drift.

- All three forecasting methods overestimated phosphate
  concentrations during their respective critical periods.

- Temporal leakage assertions passed under the
  documented release-date availability assumptions.

### 6.2 Limitations

- Documented nutrient release dates were used as
  proxies for historical data availability. Exact
  historical measurement versions remain unverified.

- Only 15 of the 111 rolling forecast records were
  suitable for common evaluation, limiting the
  generalizability of the results.

- Missing monthly observations and delayed nutrient
  releases restricted the available training data.

- Calendar-based Ridge regression does not explicitly
  represent the physical and biogeochemical processes
  controlling phosphate concentrations.

- The drift diagnosis was descriptive rather than
  statistically validated.

### 6.3 Conclusion

The expanding-window rolling evaluation demonstrated
that increased model complexity does not necessarily
improve forecasting accuracy. Persistence provided the
most reliable overall predictions under the evaluated
conditions.

The results emphasize the importance of temporal
information boundaries, baseline comparisons and
continuous performance monitoring in marine
biogeochemical time-series forecasting.

## 7. Reproducibility and AI-Use Disclosure

### 7.1 Computational Reproducibility

The analysis was implemented in Python using a Jupyter
Notebook within Visual Studio Code. A dedicated virtual
environment was established to maintain consistent
computational dependencies.

| Component | Reproducibility information |
|---|---|
| Programming language | Python 3.15.0 |
| Development environment | Visual Studio Code |
| Computational environment | Python virtual environment |
| Dependencies | requirements.txt |
| Python version | python_version.txt |
| Random seed | 42 |
| Data version | SHA256 checksum |
| Original dataset | Data/raw/HOT_bottle_raw.txt |
| Processed dataset | Data/processed/HOT_forecast_data.csv |
| Source notebook | notebooks/DS_A5_Rolling_Evaluation.ipynb |
| Numerical outputs | results/ |
| Generated figures | figures/ |

The original dataset, processed observations, model
predictions, evaluation metrics and generated figures
were retained to support reproducibility.

### 7.2 Failed Runs and Negative Results

During implementation, several unsuccessful runs
occurred due to syntax errors, indentation errors,
undefined variables following kernel restarts and
incomplete initialization of rolling evaluation records.

These issues were addressed through debugging and
re-execution of the relevant notebook cells.

The negative forecasting result was retained rather
than excluded: Ridge regression did not outperform
the persistence baseline.

### 7.3 AI-Use Disclosure

GenAI was used to assist with method selection, Python code development, debugging. The generated code was executed locally, and numerical
outputs were inspected during implementation. AI assistance did not independently establish the exact historical availability or measurement versions of the HOT dataset. This limitation remains explicitly documented. Detailed AI interactions, accepted and rejected
suggestions, failed runs and verification procedures
are documented in AI_use_log.md.

## References

1. Hawaii Ocean Time-series (HOT). Bottle Data
   Extraction Portal. University of Hawaii.

   https://hahana.soest.hawaii.edu/hot/hot-dogs/bextraction.html

2. Hawaii Ocean Time-series (HOT). Data Processing
   and Release Status. University of Hawaii.

   https://hahana.soest.hawaii.edu/hot/Dreamweaver/Current.status2.html