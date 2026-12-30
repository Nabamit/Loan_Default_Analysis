# Analysis

**Notebook:** [loan_default_analysis.ipynb](loan_default_analysis.ipynb) | **Data:** [loan_default_clean.csv](../Clean_Data/loan_default_clean.csv) (255,347 loans)

## What was done

| Type | What was done |
|---|---|
| Univariate (one column) | Average, middle value, spread and shape of each column |
| Bivariate (two columns) | Default rate in every group, box plots, correlation |
| Multivariate (three or more) | Heat maps, pair plot, logistic regression, risk flags |
| Hypothesis tests | 17 tests, with effect sizes |
| Policy test | What happens if loans with many risk flags are not approved |

## The five questions

### 1. What is the default rate, and how is the data spread?

**11.61%** of loans end in default (29,653 of 255,347). They hold 13.15% of the money lent. The values are spread almost evenly in every column, so the data is probably synthetic.

### 2. Which number columns are different for borrowers who default, and by how much?

| Column | Average, default | Average, paid back | Cohen's d | Size |
|---|---|---|---|---|
| Age | 36.56 | 44.41 | -0.53 | Medium |
| Interest rate (%) | 15.90 | 13.18 | 0.41 | Small |
| Income | 71,844.72 | 83,899.17 | -0.31 | Small |
| Months in work | 50.24 | 60.76 | -0.31 | Small |
| Loan amount | 144,515.31 | 125,353.66 | 0.27 | Small |
| Credit score | 559.29 | 576.23 | -0.11 | Very small |
| Credit lines | 2.59 | 2.49 | 0.09 | Very small |
| Debt ratio | 0.51 | 0.50 | 0.06 | Very small |
| Loan term (months) | 36.05 | 36.02 | 0.00 | None |

### 3. Which groups of borrowers default more often?

| Column | Highest default rate | Lowest default rate |
|---|---|---|
| Age | 18-25: **20.76%** | 51-69: 6.06% |
| Income | Q1 (lowest): 17.38% | Q4 (highest): 9.02% |
| Interest rate | Above 18%: 17.02% | Up to 8%: 6.61% |
| Time in work | Under 1 year: 16.97% | 5-10 years: 8.95% |
| Job type | Unemployed: 13.55% | Full-time: 9.46% |
| Education | High School: 12.88% | PhD: 10.59% |
| Co-signer | No: 12.87% | Yes: 10.36% |
| Dependents | No: 12.72% | Yes: 10.50% |
| Marital status | Divorced: 12.53% | Married: 10.40% |
| Credit score | Poor: 12.47% | Excellent: 9.81% |
| Mortgage | No: 12.35% | Yes: 10.88% |
| Loan purpose | Business: 12.33% | Home: 10.23% |

### 4. Which risks together make a borrower high-risk?

Each loan gets one flag for each risk: age below 30, interest above 18%, income below 50,000, less than 24 months in work, no co-signer.

| Flags | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| Loans | 40,460 | 95,298 | 80,519 | 32,312 | 6,327 | 431 |
| Default rate | 4.51% | 7.71% | 13.23% | 22.95% | 34.50% | 52.90% |

| Tier | Flags | Loans | Default rate | 95% range | Share of defaults |
|---|---|---|---|---|---|
| Low | 0-1 | 135,758 | 6.76% | 6.62-6.89% | 30.93% |
| Medium | 2 | 80,519 | 13.23% | 13.00-13.47% | 35.93% |
| High | 3-5 | 39,070 | 25.15% | 24.72-25.58% | 33.14% |

Ages 18-25 with interest above 18% default in 30.09% of cases. The rule gives almost the same result in two random halves of the data (25.43% and 24.87% in the high tier).

### 5. Which policy changes could reduce defaults?

| Approve up to | Loans approved | New default rate | Defaults avoided | Good loans stopped |
|---|---|---|---|---|
| 4 flags | 99.83% | 11.54% | 0.77% | 0.09% |
| 3 flags | 97.35% | 10.96% | 8.13% | 1.93% |
| **2 flags** | **84.70%** | **9.17%** | **33.14%** | **12.96%** |
| 1 flag | 53.17% | 6.76% | 69.07% | 43.91% |
| 0 flags | 15.85% | 4.51% | 93.85% | 82.88% |

Refusing the high tier also stops 12.96% of the good loans. So a manual check is better than an automatic "no". Without the age flag, the same limit approves 91.24% of loans and avoids 18.56% of defaults.

## Hypothesis tests

**How to read the table**

- **H0** is the start idea: "there is no difference" or "there is no link".
- **p-value:** how easily chance alone could give this result. We made 17 tests, so the limit is 0.05 / 17 = **0.0029**.
- **Effect size:** how big the difference is. With 255,347 loans, almost everything has a small p. So the effect size matters more.

**Why these tests?**

- **Mann-Whitney U** compares a number in two groups. It does not need a bell-shaped spread, and these columns are flat. A Welch t-test was also made as a second check.
- **Chi-square** tests the link between two label columns. All expected counts are far above 5.
- **One-way ANOVA** compares an average in more than two groups. Levene's test (p = 0.476) shows that the spreads are similar, so ANOVA fits.

| No. | H0 | Test | p-value | Effect size | Result | Meaning |
|---|---|---|---|---|---|---|
| 1 | Age is the same for both groups | Mann-Whitney U | below 1e-300 | d = -0.53 | Reject H0 | Defaulters are younger. Medium effect |
| 2 | Interest rate is the same | Mann-Whitney U | below 1e-300 | d = 0.41 | Reject H0 | They pay more interest |
| 3 | Income is the same | Mann-Whitney U | below 1e-300 | d = -0.31 | Reject H0 | They earn less |
| 4 | Months in work are the same | Mann-Whitney U | below 1e-300 | d = -0.31 | Reject H0 | They have worked for less time |
| 5 | Loan amount is the same | Mann-Whitney U | below 1e-300 | d = 0.27 | Reject H0 | They borrow more |
| 6 | Credit score is the same | Mann-Whitney U | 8.4e-67 | d = -0.11 | Reject H0 | Very small difference |
| 7 | Credit lines are the same | Mann-Whitney U | 1.7e-46 | d = 0.09 | Reject H0 | Very small difference |
| 8 | Debt ratio is the same | Mann-Whitney U | 2.4e-22 | d = 0.06 | Reject H0 | Very small difference |
| 9 | Loan term is the same | Mann-Whitney U | 0.783 | d = 0.00 | **Keep H0** | No difference found |
| 10 | Education has no link with default | Chi-square | 3.9e-46 | V = 0.029 | Reject H0 | Very weak link |
| 11 | Job type has no link | Chi-square | 1.7e-114 | V = 0.046 | Reject H0 | Very weak link |
| 12 | Marital status has no link | Chi-square | 3.1e-44 | V = 0.028 | Reject H0 | Very weak link |
| 13 | Mortgage has no link | Chi-square | 8.0e-31 | V = 0.023 | Reject H0 | Very weak link |
| 14 | Dependents have no link | Chi-square | 1.1e-68 | V = 0.035 | Reject H0 | Very weak link |
| 15 | Loan purpose has no link | Chi-square | 1.1e-26 | V = 0.022 | Reject H0 | Very weak link |
| 16 | Co-signer has no link | Chi-square | 7.1e-87 | V = 0.039 | Reject H0 | Very weak link |
| 17 | Interest rate is the same for every loan purpose | One-way ANOVA | 0.550 | eta² = 0.00001 | **Keep H0** | No difference found |

## All columns at the same time

A logistic regression gives **odds ratios**. Above 1 means higher odds of default. Below 1 means lower odds.

| Change | Odds ratio |
|---|---|
| Unemployed, compared with full-time | 1.56 |
| Interest rate, 5 points higher | 1.41 |
| Loan amount, 50,000 higher | 1.24 |
| Income, 10,000 higher | 0.92 |
| 12 more months in work | 0.89 |
| With a co-signer | 0.76 |
| Age, 10 years older | 0.67 |

The model is used only to compare the columns, not to predict.

## Small differences from the first project notes

The first notes in this repo said 16.9% default for under 12 months in work, and d = -0.52 for age. The exact values are 16.97% and -0.531. The reason is rounding. All other results are the same.

## Limits

- The data is probably synthetic. Test the results on real loans first.
- The data shows links, not causes.
- There are no dates and no information about recovered money.
- The flag limits come from the project instructions. They were not tuned.
