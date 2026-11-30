# IT Analysis — Expenditure & Variance Dashboard

An executive Power BI report analyzing enterprise IT expenditure across **Plan**, **Forecast**, and **Actuals** from **January 1, 2014 to December 31, 2018**, including geographic filtering, business-area variance analysis, and cost sub-group breakdowns.

## Overview & Key Metrics

- **Total Plan:** 900.40M
- **Total Actuals:** 866.41M (tracking under plan overall)
- **Reporting Scope:** Multi-year spend comparison across Actuals, Forecast, and Plan with regional and business-area slicing
- **Page 1 (Executive Spend & Breakdowns):** Headline KPIs (`Sum of Plan`, `Sum of Actual`), `Region` filter (`Africa & Asia`, `Aus and NZ`, `Canada`, `Europe`, `Latin America`, `USA`), time-series line chart (`Sum of Actual`, `Sum of Forecast`, `Sum of Plan`), `Sum of Actual by Cost Element Group` (`Labor`, `Depr & Amort`, `Hardware & Soft...`), and `Sum of Actual vs Plan` across business areas (`Infrastructure`, `R&D`, `IT`, etc.)
- **Page 2 (Variance & Sub-Group Detail):** `Sum of Actual vs Plan` variance visuals, `Business Area` filter (`BU`, `Distribution`, `Infrastructure`, `Manufacturing`, `Office & Administrative`, `R&D`, `Services`), and a detailed breakdown table of `Cost Element Sub-Group` across `Sum of Actual`, `Sum of Plan`, and `Sum of Actual vs Plan`

## Repository Contents

 — Power BI report file
- `README.md` — Project overview, metrics, and page guide

## Key Takeaways & Next Steps

While overall actual spend (**866.41M**) sits below the **900.40M** plan, reviewing the monthly trajectory, cost element groups, and sub-group variances highlights where spend is concentrated and where variances build up. Next steps include isolating key regional and business-area variances, examining the year-end uptick, and inspecting specific sub-group line items driving overruns or savings.
