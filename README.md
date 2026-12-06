# Scorecard Monitoring Demo (PSI / KS / AUROC)

A small public-data demo of how a credit scorecard can be monitored with PSI, KS and AUROC.
Built on public data only. Not based on any employer data, models or thresholds.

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

##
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

```bash
pip install pandas numpy scikit-learn scipy jupyter
jupyter notebook scorecard_demo.ipynb
