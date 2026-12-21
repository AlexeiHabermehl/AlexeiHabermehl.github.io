---
title: "Board Diversity and ESG Scores in the NASDAQ-100"
collection: talks
type: "Report"
permalink: /dataanalytics/esg-board-diversity
venue: "American University"
date: 2026-12-21
location: "Washington, DC"
excerpt: "Whether board gender and racial composition can predict a company's ESG score, using panel data on 65 NASDAQ-100 companies, 2016–2023."
---

Tested whether the share of women and Black directors on a company's board helps predict its weighted ESG score (0–10), both when forecasting next year's score and when predicting the score of a company the model has not seen.

**Data:** NASDAQ-100 board composition and ESG scores (environmental, social, governance and weighted average), cleaned to a complete panel of 65 companies × 8 years (520 company-years).

**Methods:** two-way fixed effects models with company-clustered standard errors, pillar-level and reverse-causality checks, and prediction models (OLS and random forests) compared on out-of-sample RMSE using rolling-origin forecasts and leave-one-company-out cross-validation.

**Key findings:**
- Within the same company, a 10-percentage-point increase in women on the board is associated with a 0.12-point higher ESG score (p = 0.007), concentrated in the social pillar; the share of Black directors shows no consistent relationship.
- No evidence of reverse causality: past ESG scores do not predict later board diversity.
- Last year's score predicts this year's to within about 0.34 points; adding board diversity does not reliably improve the forecast (p = 0.28).

[View the full report (interactive HTML)](/files/ESG_Nasdaq_Prediction.html)
