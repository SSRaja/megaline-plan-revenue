# Megaline: which prepaid plan brings in more revenue

A statistical analysis of two prepaid mobile plans, Surf (`$20` a month) and Ultimate (`$70` a month): what customers use, what they end up paying once overage is counted, and whether the difference between the plans holds up.

It is the Sprint 3 project (Statistical Data Analysis) of TripleTen's Data Scientist program. The brief and the data come from the course, and Megaline, a telecom operator, is the course's scenario.

**Notebook:** [megaline-plan-revenue.ipynb](megaline-plan-revenue.ipynb)

## Results

- **Ultimate brings in more per customer:** `$72.31` per user-month against `$60.71` for Surf (p about 3e-15). With each customer counted once instead of once per month, `$71.82` against `$58.19` (p about 5.7e-8).
- **The two plans' customers use about the same:** roughly 430 minutes, 31 to 38 texts and 17 GB a month. That fits inside Ultimate's allowances and often exceeds Surf's, so Surf users pay overage in most months while Ultimate users almost never do.
- **Surf revenue is uneven.** Its standard deviation is `$55` against `$11` for Ultimate, and it depends on a minority of heavy users.
- **No reliable regional difference.** NY-NJ looked lower per user-month (p about 0.044), but not once each customer counts once (p about 0.48).

![Average monthly revenue per user by plan, for each month of 2018](charts/10-revenue-by-month.png)

Surf's average bill climbs from `$20` toward `$71` through the year as usage grows, while Ultimate stays flat near `$70`.

![Distribution of monthly revenue by plan](charts/11-revenue-histogram.png)

Ultimate bills are almost always exactly `$70`. Surf bills start at `$20` and have a long tail of overage.

## What the result does and doesn't support

Ultimate earns more per customer, and more predictably. That makes it the plan to look at first for the advertising budget, but revenue per customer is only one input. The data has nothing on what it costs to win a customer for each plan, how many people an ad converts, how long customers stay or what each plan costs to serve.

The same care applies to upgrade offers. Billing Surf customers' usage again on Ultimate's terms shows who would have paid less there. The answer depends on the months without recorded activity:

| Months counted | Surf users | Would have paid less on Ultimate | Their average bill, Surf to Ultimate |
|---|---|---|---|
| Subscribed months with recorded activity | 332 | 85 (26%) | `$113.60` to `$78.73` |
| Every subscribed month, months without activity billed the plan's fee | 339 | 51 (15%) | `$108.15` to `$76.71` |

The second row rests on an assumption the data can't confirm: that a month without activity costs `$20` on Surf and `$70` on Ultimate. Under it, 34 of the 85 no longer come out ahead. Either way this says who would have saved money, not who would switch: the data has no record of offers, plan changes or how customers respond to price.

## Approach

- Checked and fixed the five tables: dates stored as text, no duplicates, no missing values apart from churn dates.
- Applied Megaline's billing rules: every call rounded up to a whole minute, monthly data rounded up to whole GB, overage charged only above the plan's allowance.
- Aggregated usage per user per month and calculated each month's bill.
- Compared the plans with means, variances, histograms and box plots.
- Tested two hypotheses with a t-test for independent samples (Levene's test decides whether the variances are treated as equal), at alpha 0.05, per user-month and again per user.

## What was added after the course project

The last section before the conclusion: a count of subscribed months without recorded activity, and the two upgrade comparisons above. The recommendation was reworded to say what the data can't support. Everything else is the project as submitted. The charts use one common style, set in a cell after the imports. The numbers they show are unchanged. The four charts by month now have month names and their legend above the bars.

## Limits

- **Months without activity aren't billed here.** Revenue is calculated only for months with a call, text or data session. 1,057 of the 3,313 subscribed user-months have none, and the data doesn't say whether the monthly fee was charged for them. If it was, the averages per subscribed month would be `$48.07` for Surf and `$71.56` for Ultimate, so the gap would be wider.
- Monthly observations of the same customer aren't independent, which is why the per-user tests are there.
- 500 users from one year, with a user base that grows through the year (6 user-months in January, 469 in December).
- About 2% of activity is dated after the customer's churn date. It was kept, and removing it changes no conclusion.

## Data

Five files from the TripleTen course, not included in this repository:

- `megaline_users.csv`: `user_id`, `first_name`, `last_name`, `age`, `city`, `reg_date`, `plan`, `churn_date`
- `megaline_calls.csv`: `id`, `user_id`, `call_date`, `duration`
- `megaline_messages.csv`: `id`, `user_id`, `message_date`
- `megaline_internet.csv`: `id`, `user_id`, `session_date`, `mb_used`
- `megaline_plans.csv`: allowances and prices of the two plans

## Run it

The notebook looks for the data in `/datasets` (the course platform), then in a `data/` folder next to the notebook. Setting the `DATA_DIR` environment variable overrides both.

```
python3.9 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt jupyter
jupyter notebook megaline-plan-revenue.ipynb
```

`requirements.txt` pins the versions the notebook was last run with, on Python 3.9.

## Tools

Python, pandas, NumPy, Matplotlib, SciPy, Jupyter
