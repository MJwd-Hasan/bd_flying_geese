# Bangladesh and Vietnam through Akamatsu's Flying Geese Paradigm

This repository is being rebuilt around one research question:

> **Is Bangladesh progressing through the import–domestic production–export sequence (M → P → X) described by Akamatsu, and what explains the difference between its industrial trajectory and Vietnam's?**

The project keeps Akamatsu's Flying Geese Paradigm at its centre. Modern trade, industrial and econometric methods are used to test and explain the sequence; they do not replace the original theoretical framework.

## Research focus

The empirical work will distinguish three stages:

- **M — Imports:** imports of competing final manufactured goods, recorded separately from imported intermediate inputs and capital goods.
- **P — Domestic production:** manufacturing output and productive capacity, preferably measured at the industry level.
- **X — Exports:** exports of the corresponding products or industries, with attention to domestic value added.

The core question is not whether imports, manufacturing and exports are correlated in the aggregate. It is whether the same product or industry shows a credible temporal progression from import dependence to domestic production and then export capacity.

Bangladesh and Vietnam are the focal cases. A selected group of East and Southeast Asian economies will provide historical and regional benchmarks.

## Repository structure

```text
bd_flying_geese/
├── data/
│   └── wdi_data.csv
├── docs/
│   ├── RESEARCH_DESIGN.md
│   ├── DATA_CATALOG.md
│   ├── METHODOLOGY.md
│   └── LITERATURE.md
├── .gitignore
├── README.md
└── requirements.txt
```

**The `data/` directory is reserved for data files only.** The current WDI extract is stored there as a raw input. Research notes, source descriptions and methodology belong in `docs/`.

## Current data

`data/wdi_data.csv` is the existing World Development Indicators extract. It is in long format, with country, indicator and year identifiers. The repository's previous documentation describes coverage of ten Asian economies, 25 indicators and years extending from 1960 to 2025. Coverage is unbalanced: individual country–indicator series do not necessarily cover the full period.

The WDI extract is a starting point for macroeconomic context. **It cannot, by itself, test the product-level M → P → X sequence.** The project will need additional sources, particularly UN Comtrade for product trade and UNIDO for manufacturing production.

The original retrieval date and a complete source-download manifest were not recorded in the previous repository. They must be documented when the data are refreshed. Do not treat the current extract as the latest available release without checking it against the source.

## Proposed empirical structure

The main analytical unit is expected to be **country–industry–year**. A separate **country–product–year** dataset will be used for HS trade analysis. The macroeconomic panel will remain country–year.

The preferred main framework is a joint dynamic system for imports, production and exports, potentially estimated as a panel VAR if the eventual sample and diagnostics support it. Distributed-lag models, panel local projections and product-level trade measures will provide complementary evidence. Firm-level Enterprise Surveys may be used as a separate mechanism analysis; their survey weights must not be applied to macroeconomic observations.

See:

- [Research design](docs/RESEARCH_DESIGN.md)
- [Data catalog and source plan](docs/DATA_CATALOG.md)
- [Methodological and data-quality rules](docs/METHODOLOGY.md)
- [Core literature](docs/LITERATURE.md)

## Research status

This repository is a cleaned starting point for the redesigned study. Earlier exploratory notebooks, generated plots, provisional result tables and the separate political-institutions analysis have been removed from the active project structure. Their results should not be cited as findings of the redesigned M → P → X study.

No new econometric results are claimed in this repository yet. The next step is to refresh and document the source data, audit coverage and construct the product/industry-level analytical datasets before estimation.
