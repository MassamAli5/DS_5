# DS-A5: Time-Series Rolling Evaluation Lab

## Project Overview

Rolling time-series forecasting of near-surface marine
phosphate concentrations using Hawaii Ocean Time-series
(HOT) data.

The study compares persistence, seasonal-naive and Ridge
regression using an expanding-window rolling evaluation,
with temporal availability checks, drift diagnosis and
a monitoring strategy.

## Repository Structure

| File or folder | Description |
|---|---|
| Data/raw/ | Original dataset and release metadata |
| Data/processed/ | Processed monthly observations |
| notebooks/ | Jupyter Notebook and executable source |
| results/ | Numerical results and verification records |
| figures/ | Generated figures |
| report/ | Markdown report and PDF |
| requirements.txt | Frozen Python dependencies |
| python_version.txt | Recorded Python version |
| AI_use_log.md | AI-use disclosure and failed runs |
| style.css | PDF report formatting |

## Computational Environment

- Python 3.15.0
- Visual Studio Code
- Jupyter Notebook
- Random seed: 42
- Dependencies: requirements.txt

## Reproduction Instructions

1. Clone or download the repository.
2. Open the project folder in Visual Studio Code.
3. Create a Python virtual environment.

```powershell
python -m venv .venv
```

4. Activate the virtual environment.

```powershell
.\.venv\Scripts\Activate.ps1
```

5. Install the recorded dependencies.

```powershell
python -m pip install -r requirements.txt
```

6. Open notebooks/DS_A5_Rolling_Evaluation.ipynb.
7. Select the virtual environment as the notebook kernel.
8. Restart the kernel and run all cells.

Numerical results and figures are automatically saved
in their corresponding project folders.

## Data Source

Hawaii Ocean Time-series (HOT):

https://hahana.soest.hawaii.edu/hot/hot-dogs/bextraction.html

Data release metadata:

https://hahana.soest.hawaii.edu/hot/Dreamweaver/Current.status2.html

The original dataset is preserved, and its SHA256
checksum is recorded in results/data_checksum.txt.

## Main Results

| Model | MAE | RMSE |
|---|---:|---:|
| Persistence | 0.0171 | 0.0218 |
| Seasonal-naive | 0.0271 | 0.0353 |
| Ridge regression | 0.0275 | 0.0325 |

Persistence achieved the lowest forecasting errors
across 15 common evaluation origins.

## Limitations

Documented release dates were used as proxies for
historical data availability. Exact historical
measurement versions remain unverified.

The limited number of common evaluation origins
restricts the generalizability of the findings.

## AI-Use Disclosure

AI assistance, failed runs, accepted and rejected
suggestions, and verification procedures are documented
in AI_use_log.md.