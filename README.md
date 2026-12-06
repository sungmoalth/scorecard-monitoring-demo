
# Scorecard Monitoring Demo (PSI / KS / AUROC)

A small public-data demo of how a credit scorecard can be monitored with PSI, KS and AUROC.  
Built on public data only. **Not based on any employer data, models or thresholds.**

## Business question

If we build a simple score on one sample, do **population stability (PSI)** and **discrimination (KS / AUROC)** stay in a reasonable range when we look at other groups — and which variables drift first?

## What it does

1. Builds a simple logistic-regression score on a random half of the data (development sample).  
2. Compares other groups against the development sample:
   - **PSI** for each of 8 variables and for the score itself  
   - **KS** and **AUROC** of the score in each group  
3. Saves the results as CSV files.

## Data

UCI Machine Learning Repository, "Default of Credit Card Clients"  
(Yeh, I-C., 2009. https://doi.org/10.24432/C55S3H), CC BY 4.0.  
30,000 credit card clients in Taiwan; target = default payment next month.

The data has no time dimension, so instead of quarter-by-quarter monitoring I compare groups:  
a random holdout (baseline) versus groups by education level.

## Method

- Development sample: random 50% (seed 42), 15,000 clients.  
- Model: standardised logistic regression on 8 variables  
  (`LIMIT_BAL`, `AGE`, `PAY_0`, `PAY_2`, `PAY_3`, `BILL_AMT1`, `PAY_AMT1`, `PAY_AMT2`).  
  Sex and marital status are not used as inputs.  
- PSI: 10 quantile bins from the development sample, compared with each monitored group.  
- KS: max separation between the cumulative distributions of good and bad accounts.  
- AUROC: overall ranking power.

## How to run

    pip install pandas numpy scikit-learn scipy jupyter
    jupyter notebook scorecard_demo.ipynb

Run all cells. Outputs: `variable_psi.csv`, `score_monitoring.csv`.

## Example results

| Group | n | Bad rate | Score PSI | KS | AUROC |
|-------|------|----------|-----------|------|--------|
| Random holdout | 15,000 | 22.4% | ~0.00 | 0.37 | 0.72 |
| Graduate school | 5,363 | 19.6% | 0.10 | 0.36 | 0.70 |
| University | 7,008 | 24.1% | 0.03 | 0.38 | 0.72 |
| High school | 2,397 | 25.3% | 0.11 | 0.39 | 0.72 |

**Variable PSI (selected)**

- High school × AGE ≈ **0.28** (above 0.25 — investigate)
- Graduate school × LIMIT_BAL ≈ **0.17** (0.10–0.25 — worth a look)
- University variables mostly below 0.10

A PSI above 0.10 is a signal to look closer, not an automatic reason to drop the variable.

## Limitations

- No true time-based monitoring window; education groups stand in for different populations.
- Toy logistic score for demo only — not a production scorecard.
- Public UCI data only; no employer data or policy rules.

## Files

| File | Description |
|------|-------------|
| `scorecard_demo.ipynb` | Full workflow |
| `variable_psi.csv` | PSI by variable × group |
| `score_monitoring.csv` | Score PSI, KS, AUROC by group |

## Skills demonstrated

- Scorecard-style monitoring metrics: **PSI, KS, AUROC**  
- Clear development vs monitor split and reproducible seed  
- Honest limits when the data has no time dimension  
