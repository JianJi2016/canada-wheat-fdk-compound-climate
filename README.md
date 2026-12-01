# Compound climate events and Fusarium-damaged kernels in Canadian wheat

District-level data, model code and projected FDK (Fusarium-damaged kernel) risk for
Canadian wheat under compound climate conditions.

This repository contains the processed data tables and the JavaScript (`.mjs`) modelling
code supporting the analysis: historical FDK observations and submission coverage, compound
climate-event metrics derived from POWER, ERA5 and CMIP6/NEX inputs, thermal-time phenology,
fitted probability models, and 2027-2066 projections.

## Repository layout

```
.
├── README.md                        this file
├── README_file_descriptions.txt     one-line description of every data file
├── Model/                           modelling code and fitted model parameters
└── Model Processed Data/            processed data tables (CSV) and audits (JSON)
    ├── multiregion_spring_20261028/ US spring-wheat trial extraction and weather
    └── quebec_transfer_20261028/    Quebec spring-wheat trial extraction and weather
```

## Data dictionary

`README_file_descriptions.txt` lists all 65 files with a short description of each table,
including its coverage, units and known limitations. Read it before using any table: several
files carry explicit caveats (for example `legacy_*` tables use earlier exposure-window and
thermal-threshold definitions and should not be mixed with the current series, and
`quebec_*` tables contain overlapping published marginal means rather than independent
replicates).

## Model code

| File | Purpose |
| --- | --- |
| `Model/prepare_historical_weather_features_and_audit_fdk_models.mjs` | Historical data preparation, thermal-time phenology, stage-specific weather features, exploratory model auditing. |
| `Model/wheat_fdk_model_training_and_calibration_functions.mjs` | Shared functions for feature preparation, model fitting, probability calibration and evaluation. |
| `Model/train_and_evaluate_wheat_fdk_models_holdout_1998_2012_2025.mjs` | Trains and calibrates FDK models, temporal model selection, held-out evaluation. |
| `Model/project_western_wheat_fdk_probabilities_2027_2066.mjs` | Projects western district FDK threshold-exceedance probabilities. |
| `Model/project_cwrs_scores_across_canadian_agricultural_regions.mjs` | Projects CWRS model scores across Canadian agricultural regions. |
| `Model/wheat_fdk_fitted_probability_models.json` | Fitted CWRS and CWAD probability-model parameters, including selected models and comparators. |

The scripts are ES modules and require Node.js only; no external package installation is
documented in this release.

## Data sources

All third-party inputs originate from public, citable sources:

- **Canadian Grain Commission (CGC)** - Fusarium-damaged kernel and DON sample summaries,
  wheat grade distributions and shares, Fusarium downgrading factors, licensed-facility wheat
  exports, and reporting-district definitions.
- **Statistics Canada** - wheat area, yield and production by region, and crop-statistics
  publication status.
- **USDA Production, Supply and Distribution (PSD)** - Canadian wheat production, exports,
  global shares and export rank.
- **NASA POWER** - daily temperature, relative humidity and precipitation for western CGC
  reporting districts, 1995-2025.
- **ERA5** and **NEX-GDDP-CMIP6** - historical and projected climate-event metrics, including
  multi-model ensembles and thermal-threshold sensitivity.
- **Published US spring-wheat trial data** and a **Quebec spring-wheat thesis** - damage, DON,
  heading and treatment marginal means, with partial-season onsite weather.

## Notes

- `Model Processed Data/western_cgc_district_daily_power_weather_1995_2025.csv` is the single
  largest file (about 61 MB) and holds daily district-level weather records.
- Data files are stored byte-for-byte as produced by the analysis pipeline; no line-ending or
  encoding normalisation is applied by this repository.
- Province/region naming follows the source agencies and changes over the 1995-2025 period;
  `cgc_reporting_district_to_statcan_region_crosswalk_1995_2025.csv` and
  `saskatchewan_post2016_region_to_cgc_district_allocation_weights.csv` document the
  correspondence used.

## Reuse

Code and derived tables are shared to support academic reproducibility. The underlying
observations remain subject to the terms of the originating agencies listed above; please cite
those sources when reusing them, and cite this repository for the processed tables and derived
metrics.
