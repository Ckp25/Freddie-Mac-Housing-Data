# Freddie Mac data dictionary

Plain-English guide to every column in the 2007 sample files. Definitions follow Freddie Mac's [General User Guide, July 2026](https://www.freddiemac.com/fmac-resources/research/pdf/general_user_guide_july_2026.pdf). Column names are ours, because the raw files have no header.

## Origination file: one row per loan

Everything here describes the loan when it was made, so these columns can be model features (except the IDs).

| # | Column | Group | Meaning | Codes |
|---|---|---|---|---|
| 1 | `fico` | Borrower | Credit score when the loan was made, 300-850. Higher is safer. | 9999 = not available |
| 2 | `first_payment_date` | Loan terms | Month the first payment is due (YYYYMM). |  |
| 3 | `first_time_buyer` | Borrower | Is this borrower a first-time home buyer? | Y = yes<br>N = no<br>9 = not available or not applicable |
| 4 | `maturity_date` | Loan terms | Month the last scheduled payment is due (YYYYMM). |  |
| 5 | `msa` | Property | Metro area code of the home. | blank = not in a metro area, or unknown |
| 6 | `mi_pct` | Cushion | Mortgage insurance: percent coverage that protects against loss if the borrower defaults, 1-55. | 0 = no insurance<br>999 = not available |
| 7 | `units` | Property | Number of homes in the building, 1-4. | 99 = not available |
| 8 | `occupancy` | Property | How the borrower uses the home. | P = main home<br>S = second home<br>I = investment<br>9 = not available |
| 9 | `cltv` | Cushion | All known loans on the home when the loan was made, as a percent of its value. Not updated later. | 999 = not available |
| 10 | `dti` | Borrower | Monthly debt payments as a percent of monthly income. | 999 = not available, which includes any DTI above 65 and all HARP loans |
| 11 | `upb` | Loan terms | Original loan amount in dollars, rounded to the nearest 1,000. |  |
| 12 | `ltv` | Cushion | This loan alone, as a percent of the home's value. | 999 = not available |
| 13 | `rate` | Loan terms | Original interest rate in percent. |  |
| 14 | `channel` | Who made it | How the loan reached the lender. | R = retail (direct)<br>B = broker<br>C = correspondent<br>T = third party, type not specified<br>9 = not available |
| 15 | `prepay_penalty` | Loan terms | Is there a fee for paying early? | Y = yes<br>N = no |
| 16 | `amort_type` | Loan terms | Fixed or adjustable interest rate. | FRM = fixed<br>ARM = adjustable |
| 17 | `state` | Property | Two-letter US state or territory of the home. |  |
| 18 | `property_type` | Property | Type of home. | SF = single-family house<br>PU = planned development<br>CO = condo<br>CP = co-op<br>MH = manufactured home<br>99 = not available |
| 19 | `zip3` | Property | First three digits of the postal code. | 000 = unknown |
| 20 | `loan_id` | ID | Unique loan ID. Joins this file to the performance file. F07Q1... = fixed rate, 2007, quarter 1. | First letter: F = fixed<br>A = adjustable |
| 21 | `purpose` | Loan terms | Why the loan was taken. | P = buying a home<br>C = refinance and take cash out<br>N = refinance without cash out<br>R = refinance, type not specified<br>9 = not available |
| 22 | `term` | Loan terms | Scheduled length of the loan in months (360 = 30 years). |  |
| 23 | `n_borrowers` | Borrower | Number of people responsible for the loan. | For loans before 2018 Q2, 2 = more than one borrower<br>99 = not available |
| 24 | `seller` | Who made it | Company that sold the loan to Freddie Mac. | OTHER = seller had under 1% of that quarter's loan volume |
| 25 | `super_conforming` | Loan terms | Is the loan above the normal size limit? | Y = yes<br>N = no |
| 26 | `pre_harp_id` | Special program | ID of the older loan that a relief refinance replaced. | blank = not a relief refinance |
| 27 | `special_program` | Special program | Affordable lending program. Only reported for loans funded from March 2015. | H = Home Possible<br>F = HFA Advantage<br>R = Refi Possible<br>blank = none or not available |
| 28 | `harp` | Special program | Is this a relief refinance loan? | Y = yes<br>N = no |
| 29 | `valuation_method` | Property | How the home's value was set. Only reported for loans made from 2017. | 1 = appraisal waived<br>2 = appraisal<br>3 = other<br>4 = waiver plus property data report<br>7 = not available |
| 30 | `interest_only` | Loan terms | Does the loan start with a period of interest-only payments? | Y = yes<br>N = no |
| 31 | `vantage` | Borrower | VantageScore 4.0, another credit score, 300-850. | 9999 = not available |

## Performance file: one row per loan per month

Everything here happens after the loan is made. Use it to build the target and losses, never as a feature for a day-one model.

| # | Column | Group | Meaning | Codes |
|---|---|---|---|---|
| 1 | `loan_id` | ID | Unique loan ID. Joins this file to the origination file. |  |
| 2 | `period` | Time | Month this row describes (YYYYMM). |  |
| 3 | `current_upb` | Balance | What the borrower still owes at the end of the month, in dollars. |  |
| 4 | `status` | Lateness | How late the borrower is this month. Used to build the target. | 00 = current or under 30 days late<br>01 = 30-59 days<br>02 = 60-89 days<br>03 = 90-119 days, and so on<br>RA = lender has taken the home (REO)<br>XX = not available |
| 5 | `loan_age` | Time | Number of scheduled payments since the loan started. RESTARTS if the loan is modified. |  |
| 6 | `remaining_months` | Time | Scheduled payments left. Uses the new end date if the loan is modified. |  |
| 7 | `defect_date` | Ending | Month a defect in how the loan was made or serviced was settled (YYYYMM). | blank = none |
| 8 | `modified` | Help for borrower | Have the loan's terms been changed? | Y = changed this month<br>P = changed in an earlier month<br>blank = never |
| 9 | `end_code` | Ending | Why the loan's balance went to zero. Only filled in when the loan ends. | 01 = paid off, early or on schedule<br>02 = sold to a third party<br>03 = short sale or written off<br>09 = lender took the home and sold it (REO)<br>15 = whole loan sale<br>16 = reperforming loan securitization<br>96 = defect found before a credit event<br>blank = not ended |
| 10 | `end_date` | Ending | Month the loan ended (YYYYMM). |  |
| 11 | `current_rate` | Balance | Interest rate this month, including any change from a modification. |  |
| 12 | `deferred_upb` | Balance | Part of the balance that is not charged interest, in dollars. |  |
| 13 | `last_paid_date` | Lateness | Month the loan is paid up to (YYYYMM), whenever the money arrived. Lateness is based on this. |  |
| 14 | `mi_recoveries` | Loss | Money received from mortgage insurance, in dollars. | negative = money recovered |
| 15 | `sale_proceeds` | Loss | Money received from selling the home, after selling costs, in dollars. | negative = money recovered |
| 16 | `other_recoveries` | Loss | Other money received, such as rent, refunds or hazard insurance, in dollars. | negative = money recovered |
| 17 | `total_expenses` | Loss | Legal, upkeep, tax, insurance and other costs added together, in dollars. | positive = cost |
| 18 | `legal_costs` | Loss | Legal costs, in dollars. | positive = cost |
| 19 | `upkeep_costs` | Loss | Repairs, inspections, HOA fees and utilities, in dollars. | positive = cost |
| 20 | `taxes_insurance` | Loss | Taxes and insurance owed, in dollars. | positive = cost |
| 21 | `misc_expenses` | Loss | Other costs such as title or auction fees, in dollars. | positive = cost |
| 22 | `actual_loss` | Loss | Final loss on the loan, in dollars. Used later for LGD. Only calculated for end codes 02, 03, 09 and 15. | positive = loss<br>negative = gain<br>blank = not calculated |
| 23 | `total_mod_cost` | Help for borrower | Running total of what modifications and deferrals have cost, in dollars. |  |
| 24 | `rate_step` | Help for borrower | Did the latest modification raise the rate in steps? | Y = yes<br>N = no<br>blank = never modified |
| 25 | `payment_deferral` | Help for borrower | Were missed payments moved to the end of the loan? | C = this month<br>P = in an earlier month<br>blank = no deferral recorded |
| 26 | `eltv` | Balance | Estimated current loan-to-value, in percent. Only reported from April 2017. | 999 = not available |
| 27 | `upb_at_removal` | Ending | Balance owed just before the loan ended, in dollars. Used later for EAD. |  |
| 28 | `unpaid_interest` | Loss | Interest owed at default, in dollars. Only for end codes 02, 03, 09 and 15. |  |
| 29 | `disaster` | Lateness | Is the lateness due to a disaster? Only reported from January 2014. | Y = yes<br>blank = no |
| 30 | `assistance_plan` | Help for borrower | Temporary help the borrower is on. | F = forbearance<br>R = repayment plan<br>T = trial period<br>blank = none |
| 31 | `monthly_mod_cost` | Help for borrower | Cost of modifications and deferrals this month, in dollars. |  |
| 32 | `interest_bearing_upb` | Balance | Part of the balance that is charged interest, in dollars. |  |
| 33 | `mi_cancelled` | Balance | Has the mortgage insurance been cancelled? Only reported from 2015. | Y = yes<br>N = no<br>7 = not applicable or not available |
| 34 | `servicer` | Who runs it | Company collecting the payments. | OTHER = smaller company, not named |
| 35 | `cramdown_cost` | Loss | Cost of a court-ordered cut to the loan in bankruptcy, in dollars. Not reported for loans that ended by September 2025. |  |
