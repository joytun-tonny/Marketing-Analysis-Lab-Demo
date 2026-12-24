# Lab 5: Subscription Churn Prediction

Predicts which of 6,000 synthetic subscribers will cancel, then uses SHAP to explain why. 12.2% of them churn.

## Results on 1,500 held-out customers

| Model | ROC AUC |
|---|---|
| **Logistic regression** | **0.763** |
| XGBoost | 0.732 |

The simpler model ranks customers better here. At the default threshold, XGBoost finds 57% of the customers who churn, but only 24% of those it flags really leave. A retention team would need to weigh that against the cost of an offer.

![Contract type and tenure have the largest effect on predicted churn](plots/shap_summary_beeswarm.png)

One-year and two-year contracts lower the predicted risk most. Short tenure and more support tickets raise it.

## Method

The data is split before SMOTE is applied, so the test set keeps its real class balance.

## Files

- `Lab5_Subscription_Churn_SHAP.ipynb`: the analysis
- `subscription_churn_logs.csv`: the generated data
- `plots/`: ROC curves and SHAP plots
