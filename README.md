# Loan Default Analysis

A lender loses money when borrowers do not pay back their loans. This project studies 255,347 loans to find out **who defaults more often** and **what the lender can do**. It goes from raw data to a one-page credit policy.

**Tools:** Python, pandas, NumPy, SciPy, statsmodels, matplotlib, seaborn, Plotly, Kaggle Notebooks

**Live dashboard:** [Open the interactive dashboard](https://nabamit.github.io/Loan_Default_Analysis/Dashboard/dashboard.html)

**For managers:** [One-page credit policy recommendation](Report/credit_policy_recommendation.pdf)

## Main results

- **11.61%** of loans end in default (29,653 of 255,347).
- **Age** has the biggest effect: 20.76% default at ages 18-25, but 6.06% at ages 51-69.
- Loans with **interest above 18%** default in 17.02% of cases. Up to 8% interest, it is 6.61%.
- **Risks add up:** the default rate goes from 4.51% with no risk flags to 52.90% with five.
- The **high-risk tier** is only 15.30% of the loans, but it holds 33.14% of the defaults.

![Default rate by number of risk flags](images/06_risk_flags.png)

## Questions

1. What is the default rate, and how is the data spread?
2. Which number columns are different for borrowers who default, and by how much?
3. Which groups of borrowers default more often?
4. Which risks together make a borrower high-risk?
5. Which policy changes could reduce defaults?

## File structure

```
Loan_Default_Analysis/
├── README.md                               Main page (you are here)
├── LICENSE                                 Licence file of this repo
├── Raw_Data/
│   └── raw_data.md                         Links to the raw data and what it contains
├── Clean_Data/
│   ├── clean_data.md                       What the clean file contains
│   ├── loan_default_cleaning.ipynb         Cleaning notebook
│   └── loan_default_clean.csv              Clean data
├── Analysis/
│   ├── analyze_data.md                     Tests used and what they showed
│   └── loan_default_analysis.ipynb         Analysis notebook
├── Dashboard/
│   ├── dashboard.md                        What is in this folder and how to open it
│   ├── loan_default_eda.ipynb              Full story: cleaning, EDA, tests and risk groups
│   ├── dashboard.html                      Interactive dashboard with slicers
│   ├── dashboard_data.js                   Data used by the dashboard
│   └── outputs/                            Every chart as PNG and HTML
├── Report/
│   ├── loan_default_report.pdf             Full report
│   └── credit_policy_recommendation.pdf    One-page credit policy
└── images/                                 Charts used on this page
```

## Step by step

### Step 1. Get the raw data

**Where:** [Raw_Data/raw_data.md](Raw_Data/raw_data.md)

The data is the [Loan Default Prediction Dataset](https://www.kaggle.com/datasets/nikhil1e9/loan-default) from Kaggle. It has 255,347 loans and 18 columns.

### Step 2. Clean the data

**Where:** [Clean_Data/loan_default_cleaning.ipynb](Clean_Data/loan_default_cleaning.ipynb) | **Details:** [Clean_Data/clean_data.md](Clean_Data/clean_data.md)

| Check | Found | What was done |
|---|---|---|
| Missing values, duplicates, outliers | 0 | Nothing to fix |
| Work started before age 14 | 10,005 loans | Kept and marked |
| New columns for the analysis | | 8 added |

All loans were kept. The clean totals match the raw data.

### Step 3. Analyse the data

**Where:** [Analysis/loan_default_analysis.ipynb](Analysis/loan_default_analysis.ipynb) | **Details:** [Analysis/analyze_data.md](Analysis/analyze_data.md)

The analysis looks at one column at a time, then two together, then three or more. There are 17 hypothesis tests, a logistic regression, risk flags and a policy test.

### Step 4. Open the dashboard

**Where:** [Dashboard/dashboard.html](Dashboard/dashboard.html) | **Details:** [Dashboard/dashboard.md](Dashboard/dashboard.md)

The dashboard has four pages: Overview, Borrower groups, Risk flags and Policy test. [Open it here](https://nabamit.github.io/Loan_Default_Analysis/Dashboard/dashboard.html). The notebook [loan_default_eda.ipynb](Dashboard/loan_default_eda.ipynb) tells the full story in one place and makes every chart.

### Step 5. Read the report

**Where:** [Report/loan_default_report.pdf](Report/loan_default_report.pdf) and [Report/credit_policy_recommendation.pdf](Report/credit_policy_recommendation.pdf)

The first PDF explains the full project. The second is a one-page policy for managers.

## Results

| Question | Answer |
|---|---|
| 1. What is the default rate? | 11.61%. The defaulted loans hold 13.15% of the money lent. The values are spread almost evenly |
| 2. What is different for borrowers who default? | They are about 8 years younger, pay 2.72 points more interest, earn less, have worked for less time and borrow more |
| 3. Which groups default more often? | Ages 18-25 (20.76%), the lowest income group (17.38%), interest above 18% (17.02%) and under 1 year in work (16.97%) |
| 4. Which risks together are dangerous? | Ages 18-25 with interest above 18% (30.09%), and any loan with 3 or more risk flags (25.15%) |
| 5. Which policy could help? | Check loans with 3 or more flags by hand. Refusing them all would avoid 33.14% of defaults, but stop 12.96% of good loans |

### The four strongest links

![Default rate by age, interest rate, income and time in work](images/02_four_strongest_links.png)

### Age and interest rate together

![Heat map of the default rate by age and interest rate](images/04_age_and_interest_heatmap.png)

### Three risk tiers

A loan gets one flag for each risk: age below 30, interest above 18%, income below 50,000, less than 24 months in work, no co-signer.

| Tier | Flags | Share of loans | Default rate | What to do |
|---|---|---|---|---|
| Low | 0-1 | 53.17% | 6.76% | Approve in the normal way |
| Medium | 2 | 31.53% | 13.23% | Standard review |
| High | 3-5 | 15.30% | 25.15% | Manual check. Ask for a co-signer or a smaller loan |

![Share of loans and share of defaults in each risk tier](images/07_risk_tiers.png)

### What a stricter rule would do

![Defaults avoided and good loans stopped for each limit](images/08_policy_what_if.png)

## Conclusion

- **A simple rule works.** Counting five risk flags separates safe loans from risky ones.
- **Check, do not refuse.** Most high-risk loans are still paid back, so a manual check is better than an automatic "no".
- **Credit score is weak here.** Its effect is very small in this data. Loan term has no effect.
- **Be careful with age.** It is protected by law in many countries. The rule also works without age, but it finds fewer defaults (18.56% instead of 33.14%).

## Limits

- The data is **probably synthetic** (made by a computer). Test the results on real loans before using them.
- The results show links, not causes.
- There are no dates, no currency name and no information about recovered money.
- The limits for the flags come from the project instructions. They were not tuned.

## Run it yourself

1. Install the tools: `pip install pandas numpy scipy statsmodels matplotlib seaborn plotly kaleido notebook`
2. Open and run `Clean_Data/loan_default_cleaning.ipynb`. It downloads the raw data by itself and saves the clean file.
3. Open and run `Analysis/loan_default_analysis.ipynb`. It reads the clean file from the `Clean_Data` folder.
4. Run `Dashboard/loan_default_eda.ipynb`. It needs Google Chrome to save the PNG charts.

On Kaggle, add the clean file as a dataset before step 3. The notebook finds it by itself.

## Data source

Data: [Loan Default Prediction Dataset](https://www.kaggle.com/datasets/nikhil1e9/loan-default) by nikhil1e9 on Kaggle, licence [CC0 1.0, public domain](https://creativecommons.org/publicdomain/zero/1.0/).

## Author

**Nabamit Dutta** | [GitHub](https://github.com/Nabamit)
