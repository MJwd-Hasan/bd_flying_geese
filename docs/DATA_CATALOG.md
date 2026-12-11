# Data catalog and source plan

## 1. Data currently in the repository

### World Development Indicators

**File:** `data/wdi_data.csv`

**Format:** long-form CSV.

**Fields:**

| Field | Meaning |
|---|---|
| `Country Name` | Country or economy name |
| `Country Code` | Country/economy code, normally ISO3 |
| `Series Name` | WDI indicator label |
| `Series Code` | Official WDI indicator code |
| `Time` | Calendar year represented as text in the raw extract |
| `Time Code` | WDI time identifier |
| `Value` | Observation value; some missing values may be represented by `..` |

The correct long-format observation key is normally `Country Code + Series Code + Time`. Do not deduplicate this file using country and year alone because several indicators are recorded for each country-year.

The previous repository documentation describes ten economies, 25 indicator codes and a 1960–2025 calendar span. This does not mean all indicators are observed in every year. Recalculate the coverage matrix from the file before using any sample.

The source retrieval date was not preserved in the old project documentation. Record a new retrieval date and source release when refreshing the extract.

## 2. Indicators present in the WDI extract

The previous WDI workflow identifies the following 25 series codes. Confirm the code labels against current World Bank metadata when refreshing the file.

| WDI code | Indicator / analytical role |
|---|---|
| `BX.KLT.DINV.WD.GD.ZS` | Foreign direct investment, net inflows (% of GDP) |
| `NE.EXP.GNFS.ZS` | Exports of goods and services (% of GDP) |
| `NE.GDI.FTOT.KD` | Gross capital formation, constant-price measure |
| `NE.GDI.FTOT.KD.ZG` | Gross capital formation growth |
| `NE.GDI.FTOT.ZS` | Gross capital formation (% of GDP) |
| `NE.IMP.GNFS.ZS` | Imports of goods and services (% of GDP) |
| `NE.TRD.GNFS.ZS` | Trade (% of GDP) |
| `NV.AGR.TOTL.ZS` | Agriculture value added (% of GDP) |
| `NV.IND.MANF.KD` | Manufacturing value added, constant-price measure |
| `NV.IND.MANF.KD.ZG` | Manufacturing value-added growth |
| `NV.IND.MANF.ZS` | Manufacturing value added (% of GDP) |
| `NV.IND.TOTL.ZS` | Industry value added (% of GDP) |
| `NV.SRV.TOTL.ZS` | Services value added (% of GDP) |
| `NY.GDP.MKTP.KD` | GDP, constant-price measure |
| `NY.GDP.MKTP.KD.ZG` | GDP growth |
| `NY.GDP.PCAP.KD` | GDP per capita, constant-price measure |
| `NY.GDP.PCAP.KD.ZG` | GDP-per-capita growth |
| `SP.POP.GROW` | Population growth |
| `SP.POP.TOTL` | Total population |
| `SP.POP.TOTL.FE.IN` | Female population |
| `SP.POP.TOTL.FE.ZS` | Female population (% of total) |
| `SP.POP.TOTL.MA.IN` | Male population |
| `SP.POP.TOTL.MA.ZS` | Male population (% of total) |
| `TX.MNF.TECH.ZS.UN` | Medium- and high-tech exports (% of manufactured exports) |
| `TX.VAL.TECH.MF.ZS` | High-technology exports (% of manufactured exports) |

### WDI interpretation cautions

- Manufacturing value added in constant prices measures real value added; manufacturing value added as a percentage of GDP measures relative economic importance. They answer different questions.
- FDI net inflows are not equivalent to manufacturing FDI, technology transfer or domestic supplier development.
- Gross capital formation and gross fixed capital formation are not interchangeable labels.
- High-technology and medium/high-technology export shares describe export composition. They do not reveal domestic value added or independently establish technological capability.
- Female population share is demographic, not a measure of female employment or labour-force participation.

## 3. Additional sources required for the main research question

| Source | Required information | Intended role |
|---|---|---|
| [UN Comtrade](https://comtrade.un.org/) | Annual imports and exports by reporter, partner, HS product and trade flow | Product-level M and X; market competition |
| [UNIDO Industrial Statistics](https://stat.unido.org/) | Manufacturing output, value added, employment, establishments and investment by ISIC industry | Main P measures |
| [World Bank WDI](https://databank.worldbank.org/source/world-development-indicators) | GDP, sector shares, investment, labour, trade and macroeconomic controls | Country-year context |
| [IMF Data](https://data.imf.org/) | Balance of payments, exchange rates, prices, financial and external-sector indicators | Macroeconomic conditions |
| [OECD Trade in Value Added](https://www.oecd.org/en/topics/sub-issues/trade-in-value-added.html) | Domestic and foreign value added in exports and production linkages | Domestic value capture and GVC participation |
| [World Bank Enterprise Surveys](https://www.enterprisesurveys.org/en/data) | Firm-level exports, imported inputs, technology, finance, infrastructure and productivity | Firm-level mechanisms |
| [ILOSTAT](https://ilostat.ilo.org/data/) | Employment, wages and labour-market structure | Workforce and skills |
| [UNCTADstat](https://unctadstat.unctad.org/) | Investment and trade indicators | Supplementary investment and trade evidence |
| [Harvard Growth Lab Atlas](https://atlas.hks.harvard.edu/) | Product complexity and diversification measures | Product-space and upgrading analysis |

Availability is not uniform across countries, years and industry classifications. The source audit must record coverage before the final country sample or estimation period is selected.

## 4. Product and industry classification

UN Comtrade commonly reports trade by HS product codes, while industrial production data are usually organised by ISIC industry. A concordance is needed to connect the two.

Record:

- HS revision and reporting basis;
- BEC revision used to classify final, intermediate and capital goods;
- ISIC revision used for industrial production;
- concordance source and version;
- one-to-many mapping decisions; and
- sensitivity results under alternative aggregation levels.

Never describe a product-to-industry mapping as exact when the concordance is many-to-many.

## 5. Data refresh and provenance record

For every downloaded source, maintain a small source manifest outside the raw-data directory. Record:

| Field | Example entry |
|---|---|
| Source | World Bank WDI |
| Dataset/release | World Development Indicators |
| Download date | Fill in on retrieval |
| Countries | ISO3 list |
| Indicators/classification | Official codes or revision |
| Period | Actual first and last observation |
| Original file name | Source download name |
| Local file name | Repository path |
| Transformation | None for the raw source |
| Notes | Revisions, missingness and known breaks |

Raw data should never be overwritten by cleaned or transformed data. Keep derived analysis files separate from the source extract.
