# Bangladesh and Vietnam through Akamatsu's Flying Geese Paradigm

This repository studies the macroeconomic trajectories of Bangladesh and Vietnam through the **M → P → X** sequence:

- **M — Imports:** merchandise imports as a share of GDP.
- **P — Production:** manufacturing value added as a share of GDP.
- **X — Exports:** merchandise exports as a share of GDP.

Medium- and high-technology manufacturing and export indicators are used to describe structural upgrading. The current stage is **data preparation and exploratory analysis only**; no econometric models are estimated.

## Repository structure

```text
bd_flying_geese/
├── analysis.ipynb       # WDI-only country-year panel preparation
├── eda.ipynb            # Descriptive analysis for Bangladesh and Vietnam
├── data/
│   └── WDI.csv          # Raw World Development Indicators extract
├── docs/                # Research design, data catalog, methodology and literature
├── requirements.txt
└── README.md
```

## Data source and scope

The notebooks load the committed `data/WDI.csv` file and filter to the ten-country panel:

Bangladesh, China, Hong Kong, Indonesia, Japan, Malaysia, Singapore, South Korea, Thailand and Vietnam.

The analysis notebook reshapes the WDI long-format extract into a country–year panel. The EDA notebook focuses on Bangladesh and Vietnam and provides:

- Country-wise missingness for M, P and X.
- Over-time plots for M, P, X, medium/high-tech manufacturing and medium/high-tech exports.
- Original levels overlaid with one-year first differences.
- Mean, median, standard deviation and coefficient of variation across the requested time windows.
- Correlation heatmaps for the core indicators and supporting macroeconomic variables.

## Important data-availability limitation

The current committed WDI extract does **not** include all requested indicator codes. In particular, the merchandise import value (`TM.VAL.MRCH.CD.WT`), merchandise export value (`TX.VAL.MRCH.CD.WT`), GDP in current US dollars (`NY.GDP.MKTP.CD`) and real effective exchange rate (`PX.REX.REER`) series are absent from the extract.

Consequently, merchandise imports and exports as a percentage of GDP cannot yet be calculated from this file. The notebooks explicitly audit missing indicators and do not substitute total goods-and-services trade shares for merchandise trade shares. Add the missing WDI series to `data/WDI.csv` before interpreting M and X results.

## Running the notebooks

Install the packages in `requirements.txt`, then run:

1. `analysis.ipynb` to prepare the WDI-only panel.
2. `eda.ipynb` to produce the descriptive tables and figures.

The notebooks expect to be run from the repository root. The EDA notebook exports prepared data and descriptive tables to `data/`.

## Research boundary

This stage is intentionally limited to data auditing, descriptive statistics, visualization and correlation. **No models, causal claims, unit-root tests or cointegration procedures are included.** Aggregate WDI indicators are macroeconomic proxies and do not establish a product-level Flying Geese sequence.
