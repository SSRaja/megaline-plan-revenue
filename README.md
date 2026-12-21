# Megaline: which prepaid plan brings in more revenue

A statistical data analysis for Megaline, a telecom operator with two prepaid plans, Surf and Ultimate. It works out each customer's monthly bill from their calls, texts and data use, compares how the two plans' users behave, and tests whether revenue differs between the plans and between regions.

## The question

Which plan brings in more revenue per customer, so the commercial department knows where to put the advertising budget? And does average revenue in the NY-NJ area differ from other regions?

## Data

The data comes from the TripleTen Data Scientist course and isn't included in this repository. The notebook reads five tables from `/datasets/`, the path used on the course platform: 500 users and their calls, messages and internet sessions in 2018, plus the two plans' terms.

## Approach

- Checked and fixed each table (dates stored as text converted to dates, no missing values or duplicates apart from the expected gaps in churn dates).
- Applied Megaline's billing rules: every call rounded up to a whole minute, monthly data rounded up to whole GB, extra charges only above the plan's allowance.
- Aggregated usage per user per month and calculated each month's bill.
- Compared minutes, texts, data and revenue between the plans with means, variances, standard deviations, histograms and box plots.
- Tested two hypotheses with the t-test for two independent samples, using Levene's test to decide whether the variances can be treated as equal (alpha 0.05), both per user-month and with each customer counted once, plus a check that leaves out months after a customer left.

## Key results

- Users of both plans need about the same each month: roughly 430 minutes, 31 to 38 texts and 17 GB of data. Surf users go over their data allowance in 58% of months; Ultimate users pay extra in only 6% of months.
- **Ultimate brings in more per customer:** `$72.31` per user-month against `$60.71` for Surf (p about 3e-15), and `$71.82` against `$58.19` with each customer counted once (p about 5.7e-8). Ultimate's revenue is also much steadier (standard deviation `$11` against `$55`).
- Surf still brought in more in total in this sample, because it has twice as many customers.
- **Regions:** NY-NJ looked lower per user-month (`$59.92` against `$65.22`, p about 0.044), but the difference doesn't hold with each customer counted once (p about 0.48), so there is no reliable evidence that the region differs.
- **Recommendation:** put more of the advertising budget behind Ultimate, and treat Surf customers who often pay extra as candidates for an upgrade offer.

## Charts

The `charts/` folder holds the notebook's twelve charts: average minutes, messages, data and revenue per month for each plan, and a histogram and a box plot of each.

## Tools

Python, pandas, NumPy, Matplotlib, SciPy, Jupyter Notebook

## Files

```
README.md
megaline-plan-revenue.ipynb   the analysis notebook, with its outputs
charts/                       the charts from the notebook as PNG files
```
