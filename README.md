# Scorecard Monitoring Demo (PSI / KS / AUROC)

A small public-data demo of how scorecard variables can be monitored with PSI, KS and AUROC.
Built on public data only. Not based on any employer data, models or thresholds.

## Data
UCI "Default of Credit Card Clients" (Yeh, I-C., 2009. https://doi.org/10.24432/C55S3H), CC BY 4.0.
30,000 credit card clients in Taiwan. Monthly repayment status (PAY_*), bill amounts (BILL_AMT*)
and payment amounts (PAY_AMT*) for April to September 2005; target = default next month.
The data has no origination date, so the six monthly columns are used as the time axis.

## Method
- PSI for numeric variables: 10 quantile bins from the April distribution (bins may merge when many zeros).
- PSI for delinquency: share of clients with 2+ months overdue, April as the reference.
- KS and AUROC: each month's variable used on its own to separate defaulters from non-defaulters.
  Direction is ignored (AUROC = max(AUC, 1 - AUC)). For a 0/1 indicator, AUROC = 0.5 + KS / 2.
- Baseline: a logistic-regression score on 8 variables, built on a random 50% sample and checked
  on the other 50% (n = 15,000): score PSI 0.001, KS 0.373, AUROC 0.716.
- Ratio variables: utilization = bill amount / credit limit (reference: April);
  repayment ratio = payment / previous month's bill, capped at 1, clients with a previous bill <= 0
  excluded (reference: May; n = 25,292 to 26,825 per month).
## Findings
**1. A PSI spike that turned out to be a data issue**
Using raw PAY values, September (PAY_0) showed PSI 0.926 against April. Value `1` appears only
in PAY_0 (3,688 rows vs 0, 0, 2, 4, 28 in the other months), which looks like a coding difference
between columns, not a behaviour change. The cause is not confirmed by the codebook.
After switching to a consistent definition (2+ months overdue), September PSI falls to 0.000.

| Month | Share 2+ months overdue | PSI vs Apr | KS | AUROC |
|---|---|---|---|---|
| Apr | 10.3% | 0.000 | 0.180 | 0.590 |
| May | 9.9% | 0.000 | 0.192 | 0.596 |
| Jun | 11.7% | 0.002 | 0.213 | 0.607 |
| Jul | 14.0% | 0.013 | 0.246 | 0.623 |
| Aug | 14.7% | 0.018 | 0.289 | 0.645 |
| Sep | 10.4% | 0.000 | 0.287 | 0.644 |

**2. A real drift in payment amounts**
| Month | BILL_AMT PSI | PAY_AMT PSI |
|---|---|---|
| Apr | 0.000 | 0.000 |
| May | 0.003 | 0.001 |
| Jun | 0.010 | 0.002 |
| Jul | 0.023 | 0.023 |
| Aug | 0.041 | 0.110 |
| Sep | 0.068 | 0.133 |

**3. Same PSI breach, different story**
Both ratio variables cross PSI 0.1 in August, but their discrimination behaves differently.

| Month | Utilization PSI | KS | AUROC | Repayment ratio PSI | KS | AUROC |
|---|---|---|---|---|---|---|
| Apr | 0.000 | 0.141 | 0.566 | | | |
| May | 0.003 | 0.138 | 0.565 | 0.000 | 0.145 | 0.595 |
| Jun | 0.022 | 0.139 | 0.566 | 0.026 | 0.146 | 0.592 |
| Jul | 0.068 | 0.132 | 0.561 | 0.054 | 0.151 | 0.604 |
| Aug | 0.105 | 0.125 | 0.559 | 0.143 | 0.144 | 0.606 |
| Sep | 0.143 | 0.112 | 0.551 | 0.165 | 0.160 | 0.608 |

Utilization drifts and loses some discrimination (KS 0.141 to 0.112). The repayment ratio drifts
but keeps its power (AUROC 0.595 to 0.608). The same PSI breach calls for different reactions:
investigate the first, keep watching the second. The changes are small and no significance
test was run.

**4. Stable variables with little power**
Development vs. random holdout (nothing should change, so PSI is about 0):
| Variable | PSI | KS | AUROC |
|---|---|---|---|
| PAY_0 | 0.000 | 0.366 | 0.684 |
| PAY_2 | 0.001 | 0.289 | 0.637 |
| PAY_3 | 0.001 | 0.251 | 0.626 |
| LIMIT_BAL | 0.001 | 0.174 | 0.619 |
| PAY_AMT1 | 0.002 | 0.158 | 0.611 |
| PAY_AMT2 | 0.002 | 0.146 | 0.606 |
| BILL_AMT1 | 0.002 | 0.051 | 0.519 |
| AGE | 0.002 | 0.032 | 0.505 |
AGE and BILL_AMT1 add almost no discrimination: candidates for removal even though they are stable.
PSI rule of thumb used: below 0.1 stable, 0.1 to 0.25 worth a look, above 0.25 investigate.

## Files
| File | Description |
|---|---|
| `scorecard_demo.ipynb` | Analysis notebook |
| `delinquency_monthly.csv` | Monthly 2+ months-overdue share, PSI, KS, AUROC |
| `delinquency_monthly_raw.csv` | First pass with raw PAY values (shows the 0.926 spike) |
| `amount_monthly_psi.csv` | Monthly PSI of bill and payment amounts |
| `amount_monthly_discrimination.csv` | Monthly KS and AUROC of payment amounts |
| `variable_monitoring.csv` | Variable-level PSI, KS, AUROC (development vs holdout) |

## Limitations
- Exploratory demo, not a production model. Variables chosen for demonstration only.
- Each month's KS and AUROC use that month's variable against the same next-month default flag,
  so later months are naturally closer to the outcome. This approximates, not replaces,
  true out-of-time monitoring.
- Unweighted, single random split, no confidence intervals.
- The cause of the PAY_0 coding difference is an assumption.
