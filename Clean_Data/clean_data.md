# Clean Data

This folder has the cleaning notebook and the clean file.

| File | What it is |
|---|---|
| [loan_default_cleaning.ipynb](loan_default_cleaning.ipynb) | Cleaning notebook, run on Kaggle |
| [loan_default_clean.csv](loan_default_clean.csv) | Clean data (39.1 MB) |

## What was checked and fixed

| Check | Found | What was done |
|---|---|---|
| Missing values | 0 | Nothing to fill |
| Duplicate rows and loan IDs | 0 | Nothing to remove |
| Spelling, capital letters, extra spaces | No problems | No change |
| Values outside the expected range | 0 | No change |
| Outliers (IQR rule) | 0 | No change |
| Work started before age 14 | 10,005 loans (3.92%) | Kept, and marked in `WorkHistoryCheck` |
| Unemployed, but with months in work | 63,292 of 63,824 | Kept. The source does not explain it |
| Loan payment above the stated debt ratio | 162,902 loans (63.8%) | Kept. Read `DTIRatio` with care |

No loan was removed. No value was changed or invented.

## Is the clean file correct?

- It has the same 255,347 loans as the raw file.
- The total of every original number column is the same before and after cleaning.
- `assert` checks test the IDs, the ranges and the groups.
- The file was saved, opened again and checked.

---

## 1. Loan default (clean)

One row is one loan.

**File:** `loan_default_clean.csv`

**Shape:** 255,347 rows and 26 columns (18 original columns and 8 new columns)

**First 5 rows**

| LoanID | Age | Income | LoanAmount | CreditScore | MonthsEmployed | NumCreditLines | InterestRate | LoanTerm | DTIRatio | Education | EmploymentType | MaritalStatus | HasMortgage | HasDependents | LoanPurpose | HasCoSigner | Default | WorkHistoryCheck | AgeBand | IncomeQuartile | ScoreBand | RateBand | TenureBand | LoanToIncome | MonthlyPayment |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| I38PQUQS96 | 56 | 85994 | 50587 | 520 | 80 | 4 | 15.23 | 36 | 0.44 | Bachelor's | Full-time | Divorced | Yes | Yes | Other | Yes | 0 | OK | 51-69 | Q3 | Poor | 13-18% | 5-10 years | 0.59 | 1759.32 |
| HPSK72WA7R | 69 | 50432 | 124440 | 458 | 15 | 1 | 4.81 | 60 | 0.68 | Master's | Full-time | Married | No | No | Other | Yes | 0 | OK | 51-69 | Q2 | Poor | Up to 8% | 1-2 years | 2.47 | 2337.52 |
| C1OZ6DPJ8Y | 46 | 84208 | 129188 | 451 | 26 | 3 | 21.17 | 24 | 0.31 | Master's | Unemployed | Divorced | Yes | Yes | Auto | No | 1 | OK | 36-50 | Q3 | Poor | Above 18% | 2-5 years | 1.53 | 6649.2 |
| V2KKSFM3UN | 32 | 31713 | 44799 | 743 | 0 | 3 | 7.07 | 24 | 0.23 | High School | Full-time | Married | No | No | Business | No | 0 | OK | 26-35 | Q1 (lowest) | Very good | Up to 8% | Under 1 year | 1.41 | 2007.19 |
| EY08JDHTZP | 60 | 20437 | 9139 | 633 | 8 | 4 | 6.51 | 48 | 0.73 | Bachelor's | Unemployed | Divorced | No | Yes | Auto | No | 0 | OK | 51-69 | Q1 (lowest) | Fair | Up to 8% | Under 1 year | 0.45 | 216.77 |

**Original columns**

| Column | Meaning | Type | Missing values |
|---|---|---|---|
| `LoanID` | Code of the loan. Different for every row | Text | 0 |
| `Age` | Age of the borrower in years (18 to 69) | Number | 0 |
| `Income` | Income in one year (15,000 to 149,999) | Number | 0 |
| `LoanAmount` | Money borrowed (5,000 to 249,999) | Number | 0 |
| `CreditScore` | Score for past credit behaviour (300 to 849) | Number | 0 |
| `MonthsEmployed` | Months in work (0 to 119) | Number | 0 |
| `NumCreditLines` | Number of open credit lines (1 to 4) | Number | 0 |
| `InterestRate` | Interest rate in percent (2 to 25) | Number | 0 |
| `LoanTerm` | Length of the loan in months (12, 24, 36, 48 or 60) | Number | 0 |
| `DTIRatio` | Debt divided by income (0.1 to 0.9) | Number | 0 |
| `Education` | High School, Bachelor's, Master's or PhD | Text | 0 |
| `EmploymentType` | Full-time, Part-time, Self-employed or Unemployed | Text | 0 |
| `MaritalStatus` | Single, Married or Divorced | Text | 0 |
| `HasMortgage` | Has a home loan: Yes or No | Text | 0 |
| `HasDependents` | Supports family members: Yes or No | Text | 0 |
| `LoanPurpose` | Auto, Business, Education, Home or Other | Text | 0 |
| `HasCoSigner` | A second person promises to pay: Yes or No | Text | 0 |
| `Default` | **1 = the loan was not paid back**, 0 = paid back | Number | 0 |

**New columns**

| Column | Meaning | Type | Missing values |
|---|---|---|---|
| `WorkHistoryCheck` | "Check" if work started before age 14 (10,005 loans), otherwise "OK" | Text | 0 |
| `AgeBand` | Age group: 18-25, 26-35, 36-50, 51-69 | Text | 0 |
| `IncomeQuartile` | Four equal income groups, from Q1 (lowest) to Q4 (highest) | Text | 0 |
| `ScoreBand` | Credit score group: Poor (below 580), Fair (580-669), Good (670-739), Very good (740-799), Excellent (800 or more) | Text | 0 |
| `RateBand` | Interest rate group: Up to 8%, 8-13%, 13-18%, Above 18% | Text | 0 |
| `TenureBand` | Time in work: Under 1 year, 1-2 years, 2-5 years, 5-10 years | Text | 0 |
| `LoanToIncome` | Loan amount divided by yearly income | Number | 0 |
| `MonthlyPayment` | Monthly payment, worked out from amount, rate and term | Number | 0 |

**Tip:** when you open the file in Python, put the groups in the right order again. The analysis notebook shows how.
