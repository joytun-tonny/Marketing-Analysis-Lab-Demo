# Marketing Analysis Lab Demo

Six hands-on marketing analytics labs in Python, from conversion funnels to causal inference. They were completed for DS 4115 Marketing Analytics at United International University.

**All data is synthetic.** Each notebook generates its own data with a fixed seed, so every result can be reproduced. The findings show the methods, not real customer behaviour.

| Lab | Question | Methods | Main result |
|---|---|---|---|
| [2. Conversion funnel](lab-2-conversion-funnel) | Where do visitors drop off? | Funnel analysis, data cleaning, correlation | 70.6% of sessions leave before adding to cart |
| [4. Market basket](lab-4-market-basket) | What is bought together? | Apriori, association rules, Power BI | 84 strong rules from 8,000 baskets, with lift up to 8.2 |
| [5. Churn prediction](lab-5-churn-prediction) | Who will cancel, and why? | SMOTE, logistic regression, XGBoost, SHAP | Logistic regression beats XGBoost (ROC AUC 0.763 vs 0.732) |
| [6. Customer value and demand](lab-6-customer-value-forecasting) | Who is worth keeping? | BG/NBD, Gamma-Gamma, Prophet, Power BI | The top 20% of customers hold 93% of predicted 12-month value |
| [7. A/B testing](lab-7-ab-testing) | Did the redesign work? | Power analysis, chi-square, Welch's t-test | Conversion rose 2.3 points (95% CI 0.95 to 3.68) |
| [8. Causal inference](lab-8-PSM-DiD-causal-inference) | Did an offline campaign raise spending? | Propensity score matching, difference-in-differences, Power BI | Estimated lift of $14.61 per customer (95% CI $12.91 to $16.30), against a true $14.50 |

![Power BI dashboard from Lab 6: demand forecast, value tiers and top customers](lab-6-customer-value-forecasting/dashboard.png)

## Run it

**In the browser:**
[Lab 2](https://colab.research.google.com/github/joytun-tonny/Marketing-Analysis-Lab-Demo/blob/main/lab-2-conversion-funnel/Lab2_Conversion_Funnel_EDA.ipynb) ·
[Lab 4](https://colab.research.google.com/github/joytun-tonny/Marketing-Analysis-Lab-Demo/blob/main/lab-4-market-basket/Lab4_Market_Basket_Apriori.ipynb) ·
[Lab 5](https://colab.research.google.com/github/joytun-tonny/Marketing-Analysis-Lab-Demo/blob/main/lab-5-churn-prediction/Lab5_Subscription_Churn_SHAP.ipynb) ·
[Lab 6](https://colab.research.google.com/github/joytun-tonny/Marketing-Analysis-Lab-Demo/blob/main/lab-6-customer-value-forecasting/Lab6_CLV_Prophet_Forecasting.ipynb) ·
[Lab 7](https://colab.research.google.com/github/joytun-tonny/Marketing-Analysis-Lab-Demo/blob/main/lab-7-ab-testing/Lab7_AB_Testing_Power_Stats.ipynb) ·
[Lab 8](https://colab.research.google.com/github/joytun-tonny/Marketing-Analysis-Lab-Demo/blob/main/lab-8-PSM-DiD-causal-inference/Lab8_PSM_DiD_Causal_Inference.ipynb) (opens in Google Colab)

**On your computer:**

```bash
git clone https://github.com/joytun-tonny/Marketing-Analysis-Lab-Demo.git
cd Marketing-Analysis-Lab-Demo
pip install -r requirements.txt
jupyter notebook
```

The `.pbix` files need Power BI Desktop.

## Author

Joytun Nessa Tonny
