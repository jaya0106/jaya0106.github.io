# Restaurant POS Sales Analytics & Forecasting

An end-to-end data analysis project on raw restaurant point-of-sale data — cleaning, exploratory analysis, time-series forecasting, menu engineering, and predictive modeling — completed as the final deliverable of a data analyst internship/mentorship.

## Overview

Starting from a raw POS export (orders, table numbers, product names, prices, VAT, order type), this project builds a full analytics pipeline: clean and validate the data, engineer time and order-type features, summarize sales at multiple granularities, forecast future revenue and demand, and turn menu-level data into pricing and promotion recommendations.

## What's covered

**Data cleaning & normalization**
- Identified and handled missing values, duplicate orders, and inconsistent entries (e.g. table numbers for delivery/takeaway orders)
- Normalized date/time fields, price fields, and product/description text formatting

**Feature engineering**
- Extracted `Hour`, `DayOfWeek`, `Month`, and `WeekOfMonth` from order timestamps
- Added `IsWeekend` and order-type flags (`IsDineIn`, `IsTakeaway`, `IsDelivery`)
- Calculated `TotalRevenue` and per-item `ContributionMargin`

**Sales analysis**
- Daily, weekly, and monthly sales summaries (revenue, quantity, order count)
- Top and bottom performing menu items by revenue
- Sales segmented by order type, hour of day, and day of week — including a heatmap of order-type activity by day/hour
- Peak-hour and potential service-bottleneck detection
- Staff-shift sales performance comparison
- Frequently-bought-together item pairs (market basket-style analysis)
- Before/during/after comparison to evaluate the effect of a past promotion period

**Forecasting**
- Used **Facebook Prophet** to forecast daily revenue and daily/weekly demand 30 days ahead, with trend and seasonality components visualized

**Menu engineering & profitability**
- Classified menu items into Star / Plowhorse / Puzzle / Dog categories based on sales volume vs. contribution margin
- Calculated profit margin percentage per item and flagged candidates for price increases, promotion, or removal

**Predictive modeling**
- Trained a **Random Forest Regressor** to predict order revenue from quantity, price, hour, and weekend flag
- Evaluated with MAE, MSE, and RMSE

## Tech stack

- **Python**, **Pandas**, **NumPy** — data cleaning and feature engineering
- **Matplotlib**, **Seaborn** — visualization
- **Prophet** — time-series forecasting
- **Scikit-learn** (Random Forest Regressor) — predictive modeling

## Files

- `restaurant-sales-analysis.ipynb` — the full analysis notebook, cell by cell from raw data to forecasts and model evaluation

## Status

Completed as the final task of a data analyst internship/mentorship. Built and run in Google Colab; the notebook is fully self-contained and can be re-run against a similarly structured POS export.

## My role

I independently designed and executed the full analysis: cleaning, feature engineering, exploratory analysis, forecasting, menu engineering, and predictive modeling, documenting findings at each step.
