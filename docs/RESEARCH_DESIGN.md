# Research design

## 1. Research problem

This study asks whether Bangladesh is developing along the industrial path described by Kaname Akamatsu's Flying Geese Paradigm, with Vietnam serving as the principal comparative case. The empirical focus is the import–domestic production–export sequence:

`M → P → X`

The purpose is not simply to compare GDP growth or export totals. It is to examine whether imports of manufactured products are followed by the development of domestic production in the corresponding industries and, later, by exports from those industries. The study will then investigate why the progression may be stronger in some industries or countries than in others.

The starting point must remain open-minded. Bangladesh may already show elements of the sequence in garments or other industries. The research should test how broad, deep and technologically advanced that progression is rather than assume in advance that Bangladesh has either succeeded or failed.

## 2. Main research question

**Is Bangladesh progressing through Akamatsu's M → P → X sequence, and what explains the similarities and differences between Bangladesh and Vietnam?**

### Supporting questions

1. Do imports of manufactured goods precede the growth of domestic production in the corresponding industries?
2. Does domestic production subsequently lead to export expansion?
3. How widely does this sequence appear across manufacturing industries in Bangladesh and Vietnam?
4. Which factors—investment, FDI, imported technology and inputs, productivity, workforce skills, finance, infrastructure and domestic supplier linkages—are associated with movement between the stages?
5. How similar are the countries' export baskets, especially in textiles and apparel, and how has that competition changed?
6. What do conditional projections imply about Bangladesh's prospects for broader industrial upgrading?

## 3. Theoretical framework

### 3.1 Akamatsu as the organising theory

Akamatsu's original contribution describes industrial development through successive patterns of imports, domestic production and exports. The product-level sequence is the central empirical object in this study.

The wider Flying Geese framework also concerns industrial upgrading and the spread of production across economies. These ideas inform the comparative analysis, but the study will not assume that every country must reproduce an identical historical sequence.

### 3.2 Modern extensions

Three strands of modern research will help explain the mechanisms behind the sequence:

- **International investment and production relocation:** foreign direct investment, technology transfer, production networks and the development of local suppliers.
- **Global value chains:** the distinction between gross exports and the domestic value added retained by the exporting economy.
- **Product space and economic complexity:** the role of existing productive capabilities and product relatedness in determining which industries an economy can enter next.

These approaches extend the empirical investigation while keeping Akamatsu's M → P → X sequence as the organising framework.

## 4. Operationalising M, P and X

The three stages must be measured at a comparable product or industry level. Aggregate imports, manufacturing value added and exports as percentages of GDP are useful context, but they do not establish that the same products moved through the sequence.

### 4.1 Imports (M)

Imports should be divided into conceptually distinct categories:

1. **Competing final manufactured goods:** imported finished products that may initially satisfy domestic demand before domestic producers develop.
2. **Intermediate goods:** inputs used by domestic manufacturers.
3. **Capital goods:** machinery and equipment used to expand or improve production.

The first category is closest to the initial import stage in the product-level sequence. The latter two are important for explaining how production capacity develops. Combining all imports into a single measure would conceal these different mechanisms.

Use UN Comtrade product-level trade records and an appropriate Broad Economic Categories (BEC) classification to distinguish end-use categories. Document the HS and BEC revisions and any concordance used.

### 4.2 Domestic production (P)

The preferred measure is manufacturing gross output by industry, ideally in constant prices. Supporting measures include:

- manufacturing value added;
- industrial production or production-volume indices;
- manufacturing employment;
- manufacturing establishments;
- gross fixed capital formation by industry; and
- labour productivity.

UNIDO industrial statistics should be the preferred source where comparable country–industry coverage is available. WDI manufacturing value added provides macroeconomic context, not a substitute for product- or industry-level gross output.

### 4.3 Exports (X)

Measure exports of the corresponding products or industries using UN Comtrade. Consider:

- real export value and export growth;
- export intensity, where a consistent production denominator is available;
- product and destination-market shares;
- revealed comparative advantage;
- export diversification and concentration; and
- domestic value added embodied in exports, where TiVA or input–output data are available.

Gross exports should not be treated as equivalent to domestically generated value added.

## 5. Research hypotheses

The hypotheses below are proposed for testing. They are not assumed findings.

**H1 — Import to production.** In a given country–industry, imports of competing final manufactured goods help predict subsequent domestic production. The expected sign and timing must be interpreted alongside productive imports and domestic demand.

**H2 — Production to export.** In a given country–industry, domestic production helps predict subsequent exports of the corresponding products.

**H3 — Comparative progression.** The strength, timing and breadth of the M → P → X progression differ between Bangladesh and Vietnam.

**H4 — Industrial capabilities.** Investment, technology access, labour productivity and workforce skills are positively associated with the development of domestic production and export capacity.

**H5 — Domestic value capture.** Stronger domestic supplier linkages are associated with a higher domestic value-added contribution to exports.

**H6 — Apparel competition.** Bangladesh and Vietnam have overlapping export specialisation in selected apparel products and destination markets, but the degree of overlap varies across products and over time.

**H7 — Product relatedness.** Existing productive capabilities and relatedness to current exports help predict entry into new and more sophisticated manufactured products.

The empirical section should report the null and alternative hypotheses, variable definitions, expected signs, lag structure, sample size and decision rules for every formal test.

## 6. Countries and observation period

Bangladesh and Vietnam are the focal countries. A regional benchmark group should include economies at different stages of industrial development, for example Japan, the Republic of Korea, China, Malaysia, Thailand, Indonesia and the Philippines. Singapore and Hong Kong may be useful in supplementary comparisons, but their roles as trade and financial hubs require care when interpreting manufacturing indicators.

Use overlapping windows determined by actual data coverage rather than imposing a common period before checking availability.

Suggested starting windows are:

- **Historical macroeconomic comparison:** approximately 1986 onward, with Bangladesh's earlier history discussed separately where data allow.
- **Industry and product analysis:** approximately 1995 onward, subject to UNIDO and Comtrade coverage.
- **Value-chain analysis:** the common observed period available in the selected TiVA release.

These are planning windows, not guaranteed balanced samples. The data audit must establish the final start and end years for every variable and country.

## 7. Data structure

Maintain separate analytical datasets at their correct level of observation:

| Dataset | Observation key | Purpose |
|---|---|---|
| Macroeconomic panel | Country–year | Economic context and national conditions |
| Industrial panel | Country–industry–year | Main production and industrial-transition analysis |
| Product-trade panel | Country–HS product–year; partner retained where needed | Imports, exports, competition and market access |
| Firm survey | Firm identifier and survey wave | Firm-level mechanisms and constraints |

Use ISO3 codes for country identifiers. Keep the raw source files unchanged. Create derived analytical files separately and document every transformation.

Do not merge two long-format indicator files solely on country and year. First validate each file's natural key and then pivot or reshape it to the intended analytical grain. Otherwise, a merge can multiply rows and produce invalid observations.

Mapping HS products to ISIC industries requires concordance tables. The relationship is not always one-to-one; document aggregation rules and test whether the findings change under alternative mappings.

## 8. Proposed econometric strategy

### 8.1 Main dynamic system: panel VAR

A panel VAR is a candidate main model because imports, production and exports can influence one another over time. Define the system for country–industry unit (i):

[
Y_{it} =
egin{bmatrix}
M_{it}\
P_{it}\
X_{it}
end{bmatrix}
]

and estimate the general form:

[
Y_{it} = A_1Y_{i,t-1}+cdots+A_pY_{i,t-p}
+mu_i+lambda_t+arepsilon_{it}.
]

Here, (mu_i) denotes unit effects and (lambda_t) denotes common time effects where supported by the estimator and specification.

The three equations jointly describe the dynamics of imports, production and exports. The central restrictions of interest include whether lagged imports help predict production and whether lagged production helps predict exports.

Estimate separate specifications that distinguish final-goods imports from intermediate and capital-goods imports. A system that combines all imports into one measure would be difficult to interpret.

The panel VAR should only be used if the eventual number of country–industry units, time dimension, missingness pattern and estimator assumptions make it defensible. A panel containing only Bangladesh and Vietnam at the country level is not enough to justify a large regional panel VAR. If suitable production data cannot be assembled, use carefully specified country-level time-series models and describe their limitations.

Recommended outputs include joint lag-exclusion tests, impulse-response functions and forecast-error variance decompositions. These describe dynamic predictive relationships; they do not, by themselves, identify structural causal effects.

### 8.2 Transition-mechanism models

Use complementary dynamic panel or distributed-lag specifications to examine the conditions associated with each transition.

A production equation can be written as:

[
P_{cst} = alpha +
sum_{j=1}^{p}eta_j M_{cs,t-j}
+gamma'Z_{c,t-1}
+mu_{cs}+lambda_t+epsilon_{cst},
]

where (c), (s) and (t) denote country, industry and year. (Z) contains theoretically selected explanatory variables such as investment, technology access, skills, finance and infrastructure.

An export equation can be written as:

[
X_{cst} = alpha +
sum_{j=1}^{p}delta_j P_{cs,t-j}
+sum_{j=1}^{p}	heta_j M_{cs,t-j}
+phi'Z_{c,t-1}
+mu_{cs}+lambda_t+
u_{cst}.
]

These specifications should be treated as explanatory associations unless a credible identification strategy supports a causal interpretation. Some controls may be mediators rather than confounders; the total association and channel analysis should therefore be distinguished.

### 8.3 Local projections

Panel local projections can provide a useful robustness analysis of responses across future horizons. They are especially relevant when the research question concerns the timing of the production response to imports or the export response to production.

### 8.4 Additional supporting methods

Subject to the sample and diagnostic results, consider:

- Toda–Yamamoto causality tests for suitable time-series systems;
- Dumitrescu–Hurlin panel non-causality tests when their panel assumptions are satisfied;
- panel ARDL or error-correction models when integration and cointegration properties justify them;
- structural-break tests for historically motivated changes; and
- product-level RCA, export similarity and concentration measures.

These methods answer different questions. They should not be presented as interchangeable evidence of causality.

## 9. Explaining the constraints

Separate the two transitions because the constraints on domestic production may differ from the constraints on exporting.

### 9.1 Constraints on M → P

Investigate investment, access to finance, FDI composition, machinery imports, technology licensing, electricity reliability, labour skills, productivity and regulatory conditions.

### 9.2 Constraints on P → X

Investigate production costs, productivity, quality standards, logistics, port performance, export-market access, exchange-rate conditions, product concentration and the availability of competitive domestic suppliers.

Use firm-level World Bank Enterprise Survey data as a separate supporting module where suitable observations and questionnaires are available. Analyse Bangladesh and Vietnam survey samples using their own survey design information before attempting pooled comparisons.

## 10. Bangladesh–Vietnam apparel competition

Use product-level HS trade records rather than total national exports. Begin with HS Chapters 61 and 62 for apparel and selected related textile products in Chapters 50–60 and 63.

The main measures should include:

**Revealed Comparative Advantage (Balassa):**

[
RCA_{c,p} =
rac{X_{c,p}/X_c}{X_{w,p}/X_w}.
]

**Export Similarity Index (Finger–Kreinin):**

[
ESI_{BV}=100sum_p min(s_{B,p},s_{V,p}).
]

**Export concentration:**

[
HHI_c=sum_p s_{c,p}^{2}.
]

Extend these comparisons to shared destination markets, product-level market shares and export unit values where data quality permits. Similarity indicates overlap in export composition; it does not prove that one country caused the other's market-share changes.

## 11. Future prospects

Forecast the underlying indicators rather than claiming that a country will definitively become a follower goose by a particular year.

Construct three conditional scenarios:

1. **Baseline:** continuation of observed investment, productivity, industrial composition and export trends.
2. **Upgrading:** stronger productive investment, technology adoption, skills, infrastructure and domestic supplier linkages.
3. **Downside:** persistent financing, energy, logistics and diversification constraints.

Use an appropriate parsimonious time-series or panel forecasting model after testing stability and forecast performance. Validate forecasts using rolling-origin evaluation and report prediction intervals. Explain that scenarios are conditional projections, not certainties.

## 12. Expected contribution

The intended contribution is a more direct empirical assessment of Akamatsu's M → P → X sequence than can be obtained from aggregate GDP and trade indicators alone. The study will distinguish final imports from productive imports, connect production and exports at the industry or product level, and investigate whether export expansion is accompanied by stronger domestic value capture.

The Bangladesh–Vietnam comparison will help explain why the sequence may be broad in some industries and narrow in others. Claims of novelty should be made only after a systematic review of existing empirical studies.

## 13. Limits and interpretation

The research must distinguish description, prediction and causal identification. Correlations and Granger-causality tests do not prove that production has relocated from one economy to another. FDI inflows do not automatically measure manufacturing investment or technology transfer. High-technology export shares do not directly measure domestic technological capability. Gross exports do not reveal the domestic value retained.

A conclusion that Bangladesh has or has not become a follower goose should be based on the breadth, persistence and quality of the observed product- or industry-level sequence, with uncertainty and data limitations clearly reported.
