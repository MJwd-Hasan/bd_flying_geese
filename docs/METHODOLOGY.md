# Methodological and data-quality rules

This document records the checks that should govern all future work in the repository. The intention is to avoid repeating problems from earlier exploratory analysis and to keep the empirical claims aligned with the data.

## 1. Data integrity and merging

1. Preserve downloaded source files as immutable raw inputs.
2. Validate the natural observation key for each dataset before reshaping or merging.
3. For the WDI long file, validate `Country Code + Series Code + Time`; country-year alone is not unique.
4. Use ISO3 country codes consistently and retain a country-code mapping.
5. Check duplicate rows, conflicting labels, missing values, units, currency bases and calendar definitions.
6. Never replace missing observations with zero.
7. Do not interpolate or forward-fill the primary dataset by default.
8. Do not merge two long-format indicator tables directly on country and year; reshape each to the intended grain first.
9. Document HS–BEC and HS–ISIC concordances, including non-unique mappings.

## 2. Sampling weights

**Country-level macroeconomic data do not require survey sampling weights.** WDI, IMF, UN Comtrade and UNIDO aggregate observations are not probability samples of firms or people. Do not invent weights or weight countries by GDP merely to make their observations "representative."

Survey weights matter in the separate firm-level module:

- Use the appropriate Enterprise Survey weight for each country and survey wave.
- Retain strata and primary sampling unit information where supplied.
- Estimate country-specific weighted statistics before attempting pooled country comparisons.
- Do not treat cross-sectional survey weights as longitudinal panel weights.
- The Bangladesh 2013/2022 Enterprise Survey panel documentation states that its supplied weights represent the firm population for the interview year, not panel weights. Assess attrition before interpreting panel estimates.
- For Vietnam, consult the survey's technical documentation and justify the selected weight. Use alternative documented weights as sensitivity checks where appropriate.

Do not combine Bangladesh and Vietnam survey weights mechanically. A pooled estimate needs a clearly defined target population and a defensible calibration strategy.

## 3. Defining the M → P → X sequence

A convincing test requires comparable product- or industry-level measures.

- Separate imported final manufactured goods from imported intermediate inputs and capital goods.
- Prefer industry gross output as the primary P measure where comparable data are available.
- Use manufacturing value added as a complementary measure of domestic value creation.
- Match X to the same product or industry represented in M and P.
- Use domestic value-added measures to distinguish gross export growth from domestic value capture.

Aggregate correlations between imports, manufacturing's GDP share and exports are descriptive context, not a direct test of Akamatsu's product-level sequence.

## 4. Transformations and units

- Use constant-price measures for real output growth.
- Do not compare current US-dollar values across time as if they were real production growth.
- For cross-country comparisons, document exchange-rate and purchasing-power conventions.
- Distinguish levels, shares, growth rates and ratios.
- Check ratio denominators and ensure numerator and denominator refer to comparable concepts.
- Use logs only for strictly positive observations and explain how zeros or negative values are handled.
- When calculating annual changes, confirm that observations are from consecutive calendar years. Do not treat a gap as a one-year lag.

## 5. Time-series and panel diagnostics

Before estimation:

1. Plot each series and inspect missing years.
2. Check stationarity with tests whose null hypotheses and deterministic terms are clearly stated.
3. Use second-generation panel procedures or common-factor approaches where cross-sectional dependence is material.
4. Examine cointegration only after assessing the integration order and sample suitability.
5. Check structural breaks using historically motivated dates or a documented multiple-break procedure.
6. Select lags using information criteria, economic reasoning and sample-size constraints.
7. Report the number of countries, industries, years and observations used in each test.
8. Report test statistics, p-values, confidence intervals and the null hypothesis.

For annual data, seasonal decomposition is not appropriate because the observations contain no within-year seasonal information.

ADF and KPSS tests have different null hypotheses and should be interpreted together where appropriate. A Zivot–Andrews test allows one endogenous break under its specified alternative; it is not a general detector of every structural change. A candidate-year Chow test and an unknown-break procedure answer different questions.

## 6. Dynamic models and interpretation

A panel VAR is appropriate only if the panel dimensions and assumptions support it. Check cross-sectional dependence, slope heterogeneity, stability, serial correlation and the sensitivity of the results to lag selection.

Granger causality means predictive precedence conditional on the chosen model. It does not prove structural causation, production relocation or the effect of a policy. Impulse responses from a reduced-form system also depend on the identification scheme; explain the ordering or restrictions used.

Use panel local projections or alternative dynamic specifications as robustness checks only when their assumptions and sample requirements are satisfied. Do not run a long list of tests simply to accumulate significant p-values.

## 7. Correlation and multiple testing

Correlations are useful for describing patterns and generating hypotheses. Trending macroeconomic levels can produce spurious correlations, so distinguish levels from first differences and growth rates.

When screening many indicators or lags, account for multiple comparisons using an appropriate adjustment, such as Holm's family-wise procedure or a false-discovery-rate method. Show sample sizes and the time window behind each reported correlation.

A lagged correlation does not demonstrate a "baton pass" between countries.

## 8. Breaks and historical events

Historically motivated candidate events may include Vietnam's Doi Moi reforms, Vietnam's WTO accession, the global financial crisis, the COVID-19 shock and major shifts in international supply chains.

Do not assume that a break occurred in the year of a named event. State the candidate date before testing, enforce adequate observations in each regime and account for multiple testing where relevant. A detected break indicates parameter instability, not its cause.

## 9. Firm-level analysis

Enterprise Survey data should remain a distinct dataset with a firm-level observation key and survey-design variables. Inspect questionnaire differences, survey years, sector coverage and sampling frames before comparing Bangladesh and Vietnam.

For Bangladesh's 2013/2022 panel, examine panel attrition and distinguish matched firms from repeated cross-sections. Do not compare raw weighted means across countries without establishing that the estimands and populations are comparable.

## 10. Minimum reporting standard

Every main result should state:

- the economic question and theoretical mechanism;
- the outcome and explanatory variables, including official codes;
- the source and retrieval date;
- the country, industry and time coverage;
- the sample size and missing-data treatment;
- the model equation and estimator;
- lag selection and transformations;
- diagnostic results;
- coefficient estimates, uncertainty and economic magnitude; and
- limitations on causal interpretation.

The final paper should distinguish clearly between descriptive evidence, predictive evidence and credible causal identification.
