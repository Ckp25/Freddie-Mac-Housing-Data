# Findings so far: early default on 2007 Freddie Mac loans

Data: Freddie Mac's 2007 sample of 50,000 loans. All are fixed rate, and none are interest-only.

## The question
You are Freddie Mac. A bank offers you a loan. Using only what is known that day, how likely is an early default?

## Target
- **1 (early default):** 90+ days late, home taken by the lender, or a bad ending (codes 02, 03, 09), within 24 months of the first payment.
- **0:** none of these happened in that time. It does not mean the loan never defaulted later.
- 2,449 of 49,962 loans (4.9%) are early defaults. Another 38 loans have no records in their first 24 months and are left out.
- 90+ days is Freddie Mac's own "seriously delinquent" line. Of loans that reached 3 months late, 93% went on to reach 4.
- 24 months catches about 30% of all the defaults we can see for these loans.
- Months are counted from the calendar, because `loan_age` restarts when a loan is modified.

## What each column showed
| Column | Early default rate | Information Value |
|---|---|---|
| `fico` | 18.4% (560-599) down to 0.6% (800-839) | 0.879 |
| `ltv` | 0.6% (11-20) up to 11.1% (91-100) | 0.381 |
| `dti` | 2.1% (10-19) up to 8.1% (60-65) | 0.179 |
| `n_borrowers` | 6.8% (one) vs 3.2% (two or more) | 0.148 |
| `term` | 1.3% (up to 15 years) vs 5.4% (30 years) | 0.121 |
| `channel` | 6.0% (third party) vs 3.6% (retail) | 0.068 |

**Hidden risk:** investors default about as often as people in their main home (5.4% vs 4.9%). But they have better credit and more cushion. Compared with loans of similar FICO and CLTV, they default 1.37 times as often as expected.

## Left out of the model
- **`rate`:** it reflects the lender's own view of the risk. Used as a benchmark instead.
- **`cltv`, `mi_pct`:** they mostly repeat `ltv`.
- **`state`:** it would teach the model about a crash that had not happened yet.
- **`zip3`:** it can stand in for race or income.
- **`seller`:** mixed up with location and channel.

## Logistic regression
Fitted on 70% of the loans and tested on the other 30%. All VIFs are below 1.5, so the features barely overlap.

| Feature | Odds ratio | 95% range |
|---|---|---|
| One borrower | 2.49 | 2.23 to 2.78 |
| Investor | 1.99 | 1.65 to 2.39 |
| Cash-out refinance (vs purchase) | 1.82 | 1.59 to 2.08 |
| Plain refinance (vs purchase) | 1.77 | 1.54 to 2.03 |
| LTV, per 10 points | 1.54 | 1.47 to 1.61 |
| Second home | 1.46 | 1.12 to 1.91 |
| Third-party channel | 1.37 | 1.23 to 1.53 |
| Loan size, per $100k | 1.37 | 1.30 to 1.44 |
| Second loan on the home | 1.35 | 1.17 to 1.57 |
| DTI, per 10 points | 1.21 | 1.16 to 1.27 |
| DTI missing | 1.09 | 0.76 to 1.57 (no clear effect) |
| FICO, per 20 points | 0.75 | 0.73 to 0.76 |
| Term of 20 years or less | 0.59 | 0.46 to 0.75 |

- **Ranking:** test AUC is 0.823. The lender's interest rate alone scores 0.652.
- **Concentration:** the riskiest 10% of test loans hold 41% of the early defaults, and the riskiest 20% hold 62%.
- **Calibration:** predicted and actual rates are close. In the riskiest group, 20.9% was predicted and 20.1% happened.

## Logistic regression vs LightGBM
On the same 2007 split, logistic regression scores 0.823 and LightGBM 0.820. LightGBM was not tuned, so this is a first comparison.

## Would it have seen 2007 coming?
Each model was trained on an earlier year, then used to predict the 2007 loans.

| Trained on | Default rate that year | Predicted for 2007 | Actual 2007 | Model AUC | Lender rate AUC |
|---|---|---|---|---|---|
| 2004 | 0.80% | 0.98% | 4.91% | 0.765 | 0.664 |
| 2006 | 1.95% | 2.10% | 4.91% | 0.817 | 0.664 |

- **The ranking holds.** The 2004 model still sorts 2007 loans better than the lender's interest rate does. Its outcomes were nearly all known before 2007, so this is the fairer comparison.
- **The level does not.** The 2004 model predicts about one fifth of the defaults that happened.
- **Borrowers explain little of the jump.** On the features used here, 2007 borrowers look only slightly riskier than 2004 borrowers (0.98% vs 0.80%). Most of the rise came from something the features do not capture, such as falling house prices and job losses.
- **What this means:** the model can choose between loans, but expected loss needs a stress scenario on top.

### Which effects changed between years
| Feature | 2004 | 2006 | 2007 |
|---|---|---|---|
| FICO, per 20 points | 0.76 | 0.76 | 0.74 |
| One borrower | 2.33 | 2.31 | 2.43 |
| LTV, per 10 points | 1.31 | 1.43 | 1.54 |
| Plain refinance | 1.07 | 1.37 | 1.81 |
| Second loan | 0.63 | 1.30 | 1.30 |
| Loan size, per $100k | 0.69 | 1.11 | 1.38 |

(Odds ratios.) Borrower risks stayed steady. Risks tied to the house price grew.

### Final PD model: drop loan size and second loan
Both effects changed direction between years. Without them, the 2004 model's AUC on 2007 rises from 0.765 to 0.804, and the 2006 model's slips from 0.817 to 0.812. These features were chosen by looking at 2007, so 2008 is kept aside as the final unseen test.

## What a default costs (2007 loans)
- 57.9% of early defaults ended badly, 17.0% were paid off, 2.5% are still going, and 22.6% were sold or removed.
- When an early default ended badly and a loss was recorded, the average loss was about $105,500, or 52.5% of the balance.
- Per early default, that is roughly 30% to 42%. The low end assumes the sold and removed loans lost nothing. The high end assumes they lost as much as the bad endings.

Loss by LTV, for every loan that ended badly with a recorded loss:

| LTV | Loans | Insured | Loss, % of balance |
|---|---|---|---|
| Up to 60 | 223 | 0% | 50.7% |
| 61-70 | 429 | 0% | 56.4% |
| 71-80 | 1,842 | 0% | 55.0% |
| 81-90 | 643 | 99.8% | 45.7% |
| Above 90 | 706 | 98.2% | 33.9% |

The worst losses are just below the insurance cutoff at 80, not at the highest LTVs. The pattern fits insurance paying back part of the loss.

## Limits
- These are associations, not proof of cause.
- The interest rate is only a rough stand-in for the lender's view of risk. It also moves with the market and the loan length.
- FICO and DTI effects are not straight lines, but this model treats them as if they were.
- Only approved loans are in the data, and it has no race or gender, so fairness between those groups cannot be tested.

## Next
1. Turn PD and LGD into a break-even fee by FICO and LTV.
2. Test the final PD model once on 2008.
3. Repeat with 36-month and 60-month windows.
4. Add a stress scenario.
