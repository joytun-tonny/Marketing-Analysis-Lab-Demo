# Lab 7: A/B Testing a Website Redesign

Tests whether a redesigned site converts better, using 7,000 synthetic visitors split evenly between two versions.

## Results

| | Control | Redesign | Difference (95% CI) | p-value |
|---|---|---|---|---|
| Conversion | 8.26% | 10.57% | +2.31 points (0.95 to 3.68) | 0.001 |
| Revenue per visitor | $4.18 | $5.55 | +$1.38 ($0.59 to $2.16) | 0.0006 |

Both differences are statistically significant, so the redesign wins this test.

## Method

- **Sample size:** a power analysis for a 2-point lift (80% power, 5% significance) asks for 3,366 visitors per version. The test has 3,500.
- **Conversion:** chi-square test, with a confidence interval for the difference.
- **Revenue:** Welch's t-test, which allows the two versions to have unequal variance.

## Files

- `Lab7_AB_Testing_Power_Stats.ipynb`: the analysis
- `website_ab_test_results.csv`: visitor-level data
- `AB_Verification.xlsx` and `ab_test_summary_for_sheets.csv`: the same tests checked in a spreadsheet
