# MeridianCare Urgent Care Network — Patient Demand & Staffing Forecast

Time-series forecasting and operational capacity analysis for a 31-clinic urgent care network using R (`fpp3`, `fable`, `tsibble`, `feasts`, `ggplot2`). Evaluates univariate and dynamic regression models over 10 years of monthly visit data (2015–2024) to support Q1 2025 clinical staffing decisions while preventing ex-post data leakage.

---

## Project Goals
- Forecast monthly patient visit demand for **Q1 2025 (Jan–Mar 2025)** across MeridianCare’s **31 urgent care clinics** to support quarterly board planning and staffing budgets (~$45,000–$55,000 in labor cost per 1,000 scheduled clinical staff-hours).
- Select a forecasting model that is both **statistically sound** and **operationally deployable** using strictly ex-ante (known-in-advance) inputs.
- Translate forecast bias (Mean Error direction) and residual diagnostics into practical staffing safety buffers, audit common `fable` forecasting pipeline bugs, and recommend an entry strategy for zero-history clinic expansion.

---

## Dataset Description & Variables
- **Source File:** `MeridianCare_Visits.csv`
- **Coverage:** **120 monthly observations** (Jan 2015 – Dec 2024; 10 years of clinic network operations)
- **Validation Split:** Strict chronological split — **108 training months** (Jan 2015 – Dec 2023) and **12 holdout months** (Jan 2024 – Dec 2024)

| Variable | Type | Range (Mean) | Description | Known Ex-Ante? |
| :--- | :--- | :--- | :--- | :---: |
| `Month` | Date (`yearmonth`) | `2015 Jan` – `2024 Dec` | Monthly time index (`tsibble`) | Yes |
| `Visits` *(Target)* | Numeric (thousands) | `16.80` – `33.10` (`24.77`) | Monthly patient visits across 31 clinics | Target |
| `StaffHours` | Integer (thousands) | `41.0` – `70.0` (`54.3`) | Scheduled clinical staff-hours (budgeted 2 months ahead) | **Yes** |
| `Outreach` | Integer | `0` – `8` (`3.43`) | Monthly community outreach campaigns (committed 6 weeks ahead) | **Yes** |
| `HolidayWeek` | Binary (`0`/`1`) | `0` – `1` (`0.20`) | Indicator for months with a major U.S. federal holiday week | **Yes** |
| `FluIndex` | Numeric | `0.10` – `6.00` (`2.77`) | Regional influenza severity score (published ~3 weeks *after* month-end) | **No** |

---

## Exploratory Data Analysis
- **Trend & Seasonality:** Patient visits grew steadily from ~16K–25K/month in 2015 to ~25K–33K/month in 2024, with strong annual winter peaks (Dec–Jan) and summer troughs (Jul–Aug).
- **Holiday Surges:** Months containing federal holiday weeks (Nov, Dec, Jan) consistently cluster at the top of seasonal peaks, averaging **3,000–6,000 more visits** than surrounding non-holiday winter months.
- **Training Correlations with `Visits`:** `FluIndex` (`r = 0.778`), `StaffHours` (`r = 0.503`), `HolidayWeek` (`r = 0.482`), and `Outreach` (`r = 0.105`).

---

## Project Structure & Workflow
```
meridiancare_forecasting/
├── meridiancare_forecast.R   # End-to-end fpp3 / fable pipeline (EDA, modeling, diagnostics, holdout tournament)
└── README.md                 # Full project walkthrough, model benchmarks, and executive recommendations
```

1. **Time-Series Setup:** Parse `Month` via `yearmonth(my(Month))` into a `tsibble` and enforce a chronological 108/12 train-holdout split.
2. **Baseline Modeling:** Fit an auto-selected pure `ARIMA(2,0,2)(1,1,1)[12] w/ drift` model (`AICc = 287.75`, holdout `MASE = 0.451`).
3. **Dynamic Regression Selection (`M1` vs. `M2` vs. `M3`):** Compare external-regressor specifications on both `AICc` and prospective operational feasibility.
4. **Diagnostics & 5-Model Holdout Evaluation:** Run Lag-12 Ljung-Box white-noise tests and benchmark `MEAN`, `SNAIVE`, `TSLM`, `ARIMA`, and `M1_DR` on unseen 2024 data.

---

## Models & Key Results

### 1. Preventing Ex-Post Data Leakage (`M2` Rejected, `M1` Deployed)
- **`M2`** (`trend() + season() + FluIndex + StaffHours + Outreach + HolidayWeek`) achieved the lowest training AICc (**225.71** vs. **275.19** for `M1`), driven by `FluIndex` (`r = 0.778`).
- **Deployment Decision:** `M2` and `M3` were **rejected** because `FluIndex` is published ~3 weeks after each month closes—making it unavailable for prospective Q1 2025 forecasting without fabricating future values. **`M1`** was deployed using strictly ex-ante operational inputs (`StaffHours`, `Outreach`, `HolidayWeek`).

### 2. Residual Diagnostics (Ljung-Box Test, Lag = 12)
- **`M1` (Deployed):** `p = 0.6998` — passes white-noise verification (no remaining autocorrelation; calibrated prediction intervals).
- **`M2`:** `p = 0.0762` (borderline) | **`M3`:** `p = 0.0222` (fails white-noise check).

### 3. Five-Model Holdout Accuracy Benchmark (Jan–Dec 2024)

| Model | Holdout RMSE | MAE | MASE | Mean Error (ME) | Notes |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **`TSLM`** (`trend + season`) | `0.614` | `0.522` | `0.434` | `+0.346` | Static trend/season baseline; no operational levers |
| **`ARIMA`** (Pure Univariate) | `0.634` | `0.542` | `0.451` | `+0.303` | `ARIMA(2,0,2)(1,1,1)[12] w/ drift` |
| **`M1_DR`** *(Deployed)* | **`0.760`** | **`0.686`** | **`0.570`** | **`+0.250`** | **49.4% RMSE reduction vs. SNAIVE**; lowest bias (`ME`) & white-noise residuals |
| **`SNAIVE`** (Seasonal Naïve) | `1.502` | `1.233` | `1.026` | `+1.150` | Repeats prior year; misses 2024 summer operational activity |
| **`MEAN`** | `5.059` | `4.305` | `3.581` | `+4.305` | Uninformed historical average |

### 4. Key Operational Coefficient Insight
- `StaffHours` ($\beta = 0.1104, p < 0.0001$): Each additional 1,000 scheduled clinical hours (~$45K–$55K labor cost) is associated with ~110 visits. Crucially, this reflects **reverse causation** (operations schedules more staff when expecting high demand) rather than staffing generating patient visits.

---

## Business Recommendations
1. **Deploy `M1_DR` for Q1 2025 Staffing Planning:** Cuts holdout RMSE by **49.4%** over Seasonal Naïve (`1.502` → `0.760`), tracks summer activity shifts where `SNAIVE` lags, and runs exclusively on known-in-advance inputs.
2. **Apply a +250-Visit Safety Buffer:** A positive Mean Error (`ME = +0.250`) indicates systematic mild under-forecasting. Because urgent care understaffing carries asymmetric clinical and regulatory risk compared to modest overstaffing, leadership should add a ~250-visit buffer—especially during holiday peaks.
3. **Zero-History Market Expansion (New State Clinics):** Do not extrapolate Dynamic Regression coefficients to markets with zero historical data. Anchor capital expenditure (CapEx) estimates using **analogy-based market sizing** (demographically similar clinics) and stress-test optimistic, base, and conservative scenarios via **structured expert elicitation (Delphi panel)**.

---

## References
- Hyndman, R. J., & Athanasopoulos, G. (2021). *Forecasting: Principles and Practice (3rd ed.)*. OTexts. (`fpp3` / `fable` / `tsibble` / `feasts`)
- Ljung, G. M., & Box, G. E. P. (1978). *On a measure of lack of fit in time series models.* Biometrika, 65(2), 297–303.
- Burnham, K. P., & Anderson, D. R. (2002). *Model Selection and Multimodel Inference: A Practical Information-Theoretic Approach.* Springer.
