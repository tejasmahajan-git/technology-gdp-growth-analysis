# Technology & Real GDP Growth Analysis

**Technological Growth and Real GDP Growth: Evidence from the United States, China, and Germany (1994–2023)**

An econometric panel study analyzing `90` country-year observations across the United States, China, and Germany over `1994–2023` to test how strongly national technology indicators explain variation in real GDP growth.

## Dataset & Scope

- **Panel:** Balanced `3 countries × 30 years` (`n = 90` observations, no missing values).
- **Sources:**
  - **World Bank:** Real GDP growth and Foreign Direct Investment (FDI) inflows
  - **WIPO / World Bank:** Patent applications
  - **UN Comtrade:** High-technology exports
  - **ITU:** Internet penetration (individuals using the internet)

## Methodology

- **Multiple Linear Regression:** Regressed real GDP growth on `high-tech exports`, `patent filings`, `FDI inflows`, `internet use`, and country dummy variables for the **USA** and **China** (**Germany** as the base case).
- **Nested Model Comparison:** Evaluated the incremental explanatory contribution of the 4 technology indicators beyond baseline country fixed effects (`F(4, 83) = 8.03`, `p < 0.0001`).
- **Robustness Checks:** Tested sensitivity to time trends and macroeconomic downturns (`2009` and `2020`).

## Key Findings

- **Overall Fit:** The full model explains **77.2%** of growth variation (`R² = 0.7721`, **adjusted R² = 0.7557**, `F = 46.87`).
- **Country Effects vs. Indicators:** Country dummies alone account for **68%** of variance; the four technology indicators add **~9 percentage points** of `R²` (`p < 0.0001`).
- **Indicator Significance:**
  - **FDI inflows:** Positive and statistically significant association with real GDP growth.
  - **Patent filings:** Statistically significant negative association, surviving all robustness checks.
  - **High-tech exports & Internet use:** Not statistically significant at the `5%` level.
- **Takeaway:** Headline innovation volume counts alone do not automatically translate into faster real GDP growth; country structure and capital absorption play a decisive role.

## Tools Used

- **Microsoft Excel** (Panel dataset compilation, ANOVA & multiple regression output, diagnostic checks)

## Repository Structure

```text
technology-gdp-growth-analysis/
├── data/
│   └── Country Stats.xlsx                        # USA, China & Germany panel data (1994–2023)
└── report/
    └── Technology_and_GDP_Growth_Project_Report.docx  # Full statistical report & appendices
```
