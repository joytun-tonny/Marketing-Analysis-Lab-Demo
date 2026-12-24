# Lab 4: Market Basket Analysis

Finds products that are bought together, using the Apriori algorithm on 8,000 synthetic baskets and 28 products.

## Results

- **56** frequent itemsets at 3% minimum support.
- **84** strong rules (support of at least 4%, confidence of at least 40%, lift of at least 1.5).
- The strongest group is pasta, marinara sauce and parmesan, with a lift of **8.2**.

Most rules have 100% confidence because the generator always adds bundled products together. Real baskets would give much weaker rules.

## Files

- `Lab4_Market_Basket_Apriori.ipynb`: the analysis
- `apriori_association_rules.csv`: the 84 rules
- `Lab4_Market_Basket_PowerBI.pbix`: Power BI report

The notebook needs `mlxtend` 0.23.4. Versions 0.24 and 0.25 fail on this data.
