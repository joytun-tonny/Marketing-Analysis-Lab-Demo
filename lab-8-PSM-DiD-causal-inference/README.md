# Lab 8: Causal Inference for an Offline Campaign

Estimates how much an offline campaign raised customer spending when the campaign was not assigned at random. Uses 2,400 synthetic customers, of whom 432 received it.

The campaign was more likely to reach customers who already spent more. The generator adds a true lift of **$14.50** per customer, so each estimate can be checked against the right answer.

## Results

| Approach | Estimated lift (95% CI) |
|---|---|
| Compare spending after the campaign only | $50.42 |
| Difference-in-differences, all customers | $15.40 ($14.28 to $16.51) |
| **Matching, then difference-in-differences** | **$14.61 ($12.91 to $16.30)** |

- **The simple comparison is far too high.** Most of the $50 gap existed before the campaign.
- **Difference-in-differences removes most of that bias.** Matching brings the estimate slightly closer to the true value, but with fewer customers the interval is wider. Both intervals contain $14.50.
- **Matching made the groups comparable.** The standardized difference in earlier spending fell from 0.93 to 0.03.
- **By region**, the matched estimates run from $13.15 (North) to $16.25 (East). The generator uses the same lift everywhere, so these gaps are noise.

## Method

- **Matching:** logistic regression predicts each customer's chance of receiving the campaign. Each treated customer is then paired with the control customer closest on that score, within 0.05 and without reuse. This gives 309 pairs, so 123 treated customers are left out.
- **Lift:** a regression with region effects compares the change in spending between the two groups. Standard errors are clustered by customer.

The method assumes both groups would have followed the same trend without the campaign. With one period before and one after, the data cannot test that.

## Files

- `Lab8_PSM_DiD_Causal_Inference.ipynb`: the analysis
- `Lab8_Causal_Inference_PowerBI.pbix`: Power BI report with spending trends, regional lift and matching balance
- `offline_campaign_customers.csv` and `offline_campaign_panel_raw.csv`: the generated data, one row per customer and one row per customer and period
- `psm_covariate_balance.csv`: group differences before and after matching
- `did_region_trends.csv` and `did_regional_lift.csv`: matched results by region
