# Retail Demand Forecasting — Summary of Findings

## 1. Data Overview

- **Rows and Date Range:** 420,285 cleaned rows covering dates from **2010-02-05 to 2012-10-26** across **45 stores** and **81 departments**.
- **Cleaning Actions:** Replaced `NaN` values in Markdown fields with `0`, assuming that no promotion was run. Filtered out 1,285 negative-sales records to focus on genuine demand.

## 2. EDA Insights

- **Extreme Seasonality:** Weekly sales spike dramatically during Thanksgiving and Christmas, while remaining highly stable otherwise.
- **Holidays:** Holiday weeks experience an average sales premium of **7.16%** over non-holiday weeks.
- **Macroeconomic Resilience:** Fuel Price, CPI, and Unemployment showed negligible correlation with weekly sales.
- **Dominant Departments:** A small group of departments — **92, 95, and 38** — generates the vast majority of overall sales.

## 3. Store Clusters

- **Cluster 0 — High-Volume Giants:** 19 large stores with high sales volume (~**$22,104/week**) and stable demand.
- **Cluster 1 — Seasonal Mid-Tier:** 17 mid-sized stores with moderate sales (~**$11,675/week**) and a massive **10% holiday uplift**.
- **Cluster 2 — Low-Volume Volatile:** 9 smaller stores with lower sales (~**$8,707/week**) and highly volatile demand.

## 4. Model Results

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Naive (lag_52) | 1,758 | 3,694 | 0.972 |
| Linear Regression | **1,440** | **2,912** | **0.983** |

## 5. Next Steps for Module 24

- Utilize regularization, such as Ridge or Lasso, to prevent overfitting on the numerous Markdown fields and dummy variables.
- Explore non-linear algorithms such as Random Forest or XGBoost to better capture non-linear interactions during peak holidays.
