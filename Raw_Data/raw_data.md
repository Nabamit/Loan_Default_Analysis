# Raw Data

This project uses one file. The file is not copied here. This page gives the links and explains the file.

- **Source:** [Loan Default Prediction Dataset on Kaggle](https://www.kaggle.com/datasets/nikhil1e9/loan-default), shared by nikhil1e9
- **First source:** Coursera's Loan Default Prediction Challenge (as stated on the Kaggle page)
- **Licence:** [CC0 1.0, public domain](https://creativecommons.org/publicdomain/zero/1.0/)

## Links to the data

| No. | Dataset | Rows | Columns | Size | See it | Get it |
|---|---|---|---|---|---|---|
| 1 | Loan default | 255,347 | 18 | 24.8 MB | [Kaggle](https://www.kaggle.com/datasets/nikhil1e9/loan-default) or [this repo's history](https://github.com/Nabamit/Loan_Default_Analysis/blob/398846a/data/Loan_default.csv) | [Download CSV](https://raw.githubusercontent.com/Nabamit/Loan_Default_Analysis/398846a/data/Loan_default.csv) |

The notebooks use the download link. It points to a copy in the history of this repo, so no Kaggle account is needed.

---

## 1. Loan default

One row is one loan.

**File:** `Loan_default.csv`

**Shape:** 255,347 rows and 18 columns

**First 5 rows**

| LoanID | Age | Income | LoanAmount | CreditScore | MonthsEmployed | NumCreditLines | InterestRate | LoanTerm | DTIRatio | Education | EmploymentType | MaritalStatus | HasMortgage | HasDependents | LoanPurpose | HasCoSigner | Default |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| I38PQUQS96 | 56 | 85994 | 50587 | 520 | 80 | 4 | 15.23 | 36 | 0.44 | Bachelor's | Full-time | Divorced | Yes | Yes | Other | Yes | 0 |
| HPSK72WA7R | 69 | 50432 | 124440 | 458 | 15 | 1 | 4.81 | 60 | 0.68 | Master's | Full-time | Married | No | No | Other | Yes | 0 |
| C1OZ6DPJ8Y | 46 | 84208 | 129188 | 451 | 26 | 3 | 21.17 | 24 | 0.31 | Master's | Unemployed | Divorced | Yes | Yes | Auto | No | 1 |
| V2KKSFM3UN | 32 | 31713 | 44799 | 743 | 0 | 3 | 7.07 | 24 | 0.23 | High School | Full-time | Married | No | No | Business | No | 0 |
| EY08JDHTZP | 60 | 20437 | 9139 | 633 | 8 | 4 | 6.51 | 48 | 0.73 | Bachelor's | Unemployed | Divorced | No | Yes | Auto | No | 0 |

**Columns**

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

## Good to know

- The source does not name the currency.
- There are no dates in the data.
- The data is **probably synthetic** (made by a computer). The values are spread too evenly, and 10,005 loans show an impossible work history. See [clean_data.md](../Clean_Data/clean_data.md).
