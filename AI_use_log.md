# DS-A5: AI-Use Log

## 1. AI Tool

- Tool: ChatGPT
- Purpose: method correction, code development, and 
  debugging.

## 2. AI Assistance and Decisions

| Task | AI assistance | Decision |
|---|---|---|
| Assignment interpretation | Explained technical requirements | Accepted |
| Dataset selection | Suggested temporal oceanographic data | Rejected |
| Data preparation | Assisted with parsing and monthly aggregation | Accepted |
| Feature availability | Suggested documented release-date checks | Accepted with limitations |
| Model selection | Suggested persistence, seasonal-naive and Ridge | Rejected |
| Rolling evaluation | Assisted with expanding-window implementation | Rejected |
| Leakage prevention | Suggested temporal assertions | Accepted |
| Performance evaluation | Assisted with MAE, RMSE and error plots | Accepted with limitations |
| Drift diagnosis | Suggested descriptive temporal comparison | Accepted |
| Critical-period analysis | Assisted with maximum error identification | Accepted |
| Report preparation | Assisted with drafting and formatting | Rejected |
| Python source export | Suggested a separate Python script | Rejected as unnecessary |
| CSS modification | Suggested an updated stylesheet | Rejected; original CSS retained |

## 3. Failed Runs and Corrective Actions

| Failed run | Corrective action |
|---|---|
| Incorrect raw data parsing | Corrected header and metadata handling |
| Markdown entered into Python cell | Changed cell type to Markdown |
| Undefined variables after kernel restart | Re-executed preceding cells |
| Indentation errors | Corrected Python indentation |
| Empty rolling evaluation records | Completed rolling-loop implementation |
| DataFrame display warning | Restricted rounding to numerical columns |
| Incomplete release-date coverage | Excluded observations with unknown availability |

Failed runs were investigated during notebook development.
Any available screenshots and diagnostic outputs should
be retained as supporting evidence.

## 4. Independent Verification

The following checks were performed locally:

- Inspected raw dataset structure and column names.
- Examined missing-value audit results.
- Generated and inspected monthly phosphate observations.
- Recorded the original dataset SHA256 checksum.
- Inspected documented release-date coverage.
- Executed temporal leakage assertions.
- Verified the generation of 111 rolling forecast records.
- Confirmed 15 common evaluation origins.
- Inspected performance metrics and error plots.
- Examined critical-period forecasting failures.

AI-assisted code was executed locally, and generated
outputs were inspected during notebook development.

## 5. Negative Results

Ridge regression did not outperform persistence.

Persistence achieved an MAE of 0.0171 µmol/kg and
RMSE of 0.0218 µmol/kg, compared with Ridge regression
MAE of 0.0275 µmol/kg and RMSE of 0.0325 µmol/kg.

This negative result was retained in the notebook,
numerical outputs and final report.

## 6. Unresolved Limitations

Documented nutrient release dates were used as proxies
for historical data availability.

Exact historical measurement versions and first-release
dates could not be independently established.

AI assistance does not constitute independent validation
of historical data availability or scientific causation.

## 7. Responsibility

The author is responsible for verifying the analysis,
understanding the implemented methods, checking the
reported results.