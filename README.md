# Bangladesh and Vietnam through Akamatsu's Flying Geese Paradigm

This repository studies the macroeconomic trajectories of Bangladesh and Vietnam through the **M → P → X** sequence:

- **M — Imports:** merchandise imports as a share of GDP.
- **P — Production:** manufacturing value added as a share of GDP.
- **X — Exports:** merchandise exports as a share of GDP.

Medium- and high-technology manufacturing and export indicators are used to describe structural upgrading. The notebooks prepare the ten-country WDI panel and conduct exploratory analysis. The EDA notebook also reports country-wise Chow structural-break tests, ADF unit-root screens and Pesaran–Shin–Smith (PSS) ARDL bounds cointegration tests. Bounds tests are run only when every variable in an equation is screened as I(0) or I(1); the country-level results are not a pooled panel cointegration test.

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
- ADF integration-order screening in levels and first differences.
- Country-specific PSS ARDL bounds cointegration tests for eligible I(0)/I(1) equation variables, with an overall summary of the country-level results.

## Data availability and country labels

The committed WDI extract includes merchandise import value (`TM.VAL.MRCH.CD.WT`), merchandise export value (`TX.VAL.MRCH.CD.WT`) and GDP in current US dollars (`NY.GDP.MKTP.CD`). The notebooks calculate M and X only where the relevant trade value and GDP observations are both available; missing observations are not replaced with goods-and-services trade proxies.

The WDI source uses the labels `Viet Nam`, `Hong Kong SAR, China` and `Korea, Rep.`. The preparation notebooks normalize these to the requested panel labels `Vietnam`, `Hong Kong` and `South Korea`. Indicator coverage still varies by country and year, and every model uses its own complete consecutive annual sample.

## Running the notebooks

Install the packages in `requirements.txt`, then run:

1. `analysis.ipynb` to prepare the WDI-only panel.
2. `eda.ipynb` to produce the descriptive tables and figures.

The notebooks expect to be run from the repository root. The EDA notebook exports prepared data and descriptive tables to `data/`.

## Research boundary

The country-wise Chow, ADF and ARDL bounds procedures are exploratory time-series evidence, not structural causal identification. The ARDL bounds method is not applied when a variable cannot be screened as I(0) or I(1), because the procedure is not valid for I(2) variables. Aggregate WDI indicators remain macroeconomic proxies and do not establish a product-level Flying Geese sequence.
