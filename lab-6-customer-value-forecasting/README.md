# Lab 6: Customer Lifetime Value and Demand Forecasting

Predicts what each customer will spend over the next 12 months, and forecasts daily demand for the next 90 days. Uses 22,363 synthetic transactions from 1,500 customers.

![Power BI dashboard with the demand forecast, value tiers and top customers](dashboard.png)

## Results

- **Value is concentrated.** The top 20% of customers hold 93% of predicted 12-month value.
- **Many customers have probably left.** The median predicted value is $17, against an average of $321.
- **The demand forecast is uncertain.** On the last forecast day it predicts about $396, with an 80% range from below zero to $1,083. It shows direction, not a number to plan stock on.

## Method

- **Customer value:** BG/NBD predicts how often customers buy, and Gamma-Gamma predicts how much they spend.
- **Demand:** Prophet with weekly and yearly seasonality.

Neither forecast has been tested on held-out data yet. That is the natural next step.

## Files

- `Lab6_CLV_Prophet_Forecasting.ipynb`: the analysis
- `Lab6_CLV_Prophet_PowerBI.pbix` and `.pdf`: the dashboard
- `*.csv`: generated transactions and both forecasts
