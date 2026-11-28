# Energy Consumption Analysis and Intelligent Modeling

An undergraduate **Introduction to Artificial Intelligence** course project exploring electricity consumption patterns, data-driven estimation and fuzzy-rule modeling in energy systems.

This repository presents two related investigations: (1) household electricity consumption analysis and one-step forecasting, and (2) an exploratory fuzzy inference model for HVAC energy use. The notebooks are organized for readability and reproducibility. The original exploratory work is retained separately for reference.

> **Scope:** The fuzzy HVAC notebook is a heuristic inference model; it is **not** a demonstrated fuzzy-PID closed-loop controller. Model evaluations in the cleaned notebooks are not claims about energy savings, physical control performance or generalization to unseen buildings.

## What is included

| Notebook | Question | Methods |
| --- | --- | --- |
| [`01_household_consumption.ipynb`](notebooks/01_household_consumption.ipynb) | Can recent electricity consumption and calendar variables predict the next hourly observation? | Time-series EDA, lag features, chronological train/test split, seasonal-naïve baseline, linear regression, random forest |
| [`02_hvac_fuzzy_model.ipynb`](notebooks/02_hvac_fuzzy_model.ipynb) | How can simple fuzzy rules relate temperature and humidity to a normalized energy-use score? | Normalization, fuzzy membership functions, weighted rule inference, response-surface visualization, descriptive comparison |

The archived course notebooks additionally experiment with **MLP regression** and **ARIMA** and explore alternative fuzzy membership functions and rule bases. Those exploratory experiments have not been separately reproduced or benchmarked in the cleaned notebooks.

## Repository structure

```text
energy-consumption-intelligent-modeling/
├── notebooks/
│   ├── 01_household_consumption.ipynb
│   └── 02_hvac_fuzzy_model.ipynb
├── original-notebooks/        # Original source notebooks, outputs removed
│   ├── household_original.ipynb
│   ├── timeseries_original.ipynb
│   └── hvac_original.ipynb
├── data/
│   ├── household_power_sample.csv
│   ├── HVAC_Dynamic_Fuzzy_PID_2017_with_Target.csv
│   └── README.md
├── figures/                   # Optional exported visualizations
├── requirements.txt
├── .gitignore
└── README.md
```

## Getting started

Requires Python 3.10+.

```bash
python -m venv .venv
source .venv/bin/activate    # Windows: .venv\Scripts\activate
python -m pip install -r requirements.txt
jupyter lab
```

Open `notebooks/01_household_consumption.ipynb` or `notebooks/02_hvac_fuzzy_model.ipynb` and run cells top-to-bottom. The notebooks also support launching Jupyter from the repository root.

**Household data:** The bundled sample covers only the **first 60,000 minute-level records** from the supplied CSV. For the full analysis, put the original `Household_power_consumption.csv` into `data/`. It will be used automatically. The full CSV is intentionally ignored by Git due to its size. The provided input uses a `datetime` column; both combined and separate Date/Time formats are supported by the cleaned notebook.

## Analysis and evaluation

### Household power

1. Parse timestamps, clean numeric consumption and aggregate minute readings to hourly mean active power (kW).
2. Visualize the time series and its average hour-of-day profile.
3. Construct time/calendar features and lagged power features (previous hour, previous day and preceding 24-hour mean).
4. Train regression models using the **earliest 80% of usable observations**; evaluate on the remaining **latest 20%**.
5. Compare MAE, RMSE and R² with a **24-hour seasonal-naïve** prediction benchmark.

**Interpretation:** These are *one-step predictions* that use historical measurements available at each prediction time. They should not be presented as recursive or long-horizon forecasts. Results depend on whether the supplied sample or the full dataset is used; execute the notebook to generate numerical scores.

### HVAC fuzzy rules

1. Scale temperature, relative humidity and recorded HVAC energy use into [0,1].
2. Define low/medium/high memberships for temperature and humidity.
3. Apply a documented 3×3 **heuristic rule table** and weighted-average inference.
4. Visualize the inferred response surface and compare the output score with normalized recorded energy usage.

**Interpretation:** The rule table is illustrative and was not fitted on a training set. The descriptive MAE is not an out-of-sample model-performance claim. No HVAC plant, dynamic feedback loop or PID controller is executed in this notebook.

## Development notes and known limitations

- The legacy household notebooks were initially written for `Date` and `Time` columns while the supplied full CSV uses a combined `datetime` column; the clean notebook handles both formats.
- Several legacy model sections use random train/test splitting for temporal data, redundant feature construction or transformations fitted before splitting. The clean household pipeline uses a chronological holdout and lag-only historical predictors.
- The legacy forecasting section labels an experiment as forecasting 2008 but does not establish that its input data or 180 recursive steps correspond to that calendar period. No such calendar-specific forecast is claimed here.
- The HVAC data contains PID-related fields, but plotting fuzzy outputs alone does not establish a functioning fuzzy-PID controller. The cleaned notebook avoids that claim.
- Neither notebook constitutes a production-ready energy management solution. Rolling-origin validation, external test data, feature robustness checks and a dynamic HVAC plant model are possible extensions.

## Data attribution

Two CSVs were supplied with the original student project. **Their original creators, download URLs, licenses and permission to redistribute have not been independently verified.** Please inspect [`data/README.md`](data/README.md), confirm the dataset source/license and remove datasets from a public repository if redistribution is not allowed. The included small household sample is a subset of the user-supplied file, not a new independently licensed dataset.

## Project context

Academic coursework in artificial intelligence, with applications to energy consumption, data analysis and control-related modeling.

## Maintainer

[Raha Sajed](https://github.com/raha-sajed)

## License

No license has been assigned. Source code is provided for academic review; reuse permissions are not granted automatically. Add a license only after confirming ownership and any course or third-party constraints.
