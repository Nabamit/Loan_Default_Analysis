# Dashboard

**Live dashboard:** [Open it here](https://nabamit.github.io/Loan_Default_Analysis/Dashboard/dashboard.html)

## Files

| File | What it is |
|---|---|
| [loan_default_eda.ipynb](loan_default_eda.ipynb) | Full story in one notebook: cleaning, EDA, tests table and risk groups. It also makes the charts and the dashboard data |
| [dashboard.html](dashboard.html) | Interactive dashboard |
| [dashboard_data.js](dashboard_data.js) | Data for the dashboard, made by the notebook from the clean file |
| [outputs/](outputs/) | 8 charts, each as PNG and HTML |

## How to open it

- **Online:** use the live link above.
- **On your computer:** download `dashboard.html` and `dashboard_data.js` into the same folder. Then open `dashboard.html` in a browser. No internet is needed.

## Pages

The pages are in the dark menu on the left.

| Page | What it shows |
|---|---|
| Overview | Share of defaults in each risk tier, default rate by age, interest rate, income and time in work, and a heat map of age and interest rate |
| Borrower groups | Job type, credit score, education, loan purpose, marital status, co-signer, dependents and mortgage |
| Risk flags | Default rate by number of flags, the three risk tiers, and each flag alone |
| Policy test | Choose the flags and the limit. See how many defaults are avoided and how many good loans are stopped |

## Slicers

The slicers are above the number cards. Click one to open its list. You can choose more than one group.

| Slicer | Choices |
|---|---|
| Age | 18-25, 26-35, 36-50, 51-69 |
| Interest rate | Up to 8%, 8-13%, 13-18%, above 18% |
| Income group | Q1 (lowest) to Q4 (highest) |
| Time in work | Under 1 year to 5-10 years |
| Employment | Four job types |
| Loan purpose | Five purposes |
| Co-signer | Yes or no |

## How to use it

- Use the buttons at the top right to show the default rate, defaults, loans, or money in defaulted loans.
- Click a bar, a part of the ring chart or a heat map cell. The other charts and the number cards change.
- Click it again to remove the filter, or click **Clear all filters**.
- Point at a chart to see the exact numbers.
- On a phone, tap **Show filters** to see the slicers.

## Charts in the outputs folder

| Chart | PNG | HTML |
|---|---|---|
| Paid back and default | [PNG](outputs/01_default_split.png) | [HTML](outputs/01_default_split.html) |
| The four strongest links | [PNG](outputs/02_four_strongest_links.png) | [HTML](outputs/02_four_strongest_links.html) |
| The weaker links | [PNG](outputs/03_weaker_links.png) | [HTML](outputs/03_weaker_links.html) |
| Age and interest rate together | [PNG](outputs/04_age_and_interest_heatmap.png) | [HTML](outputs/04_age_and_interest_heatmap.html) |
| Effect sizes | [PNG](outputs/05_effect_sizes.png) | [HTML](outputs/05_effect_sizes.html) |
| Risk flags | [PNG](outputs/06_risk_flags.png) | [HTML](outputs/06_risk_flags.html) |
| Risk tiers | [PNG](outputs/07_risk_tiers.png) | [HTML](outputs/07_risk_tiers.html) |
| Policy test | [PNG](outputs/08_policy_what_if.png) | [HTML](outputs/08_policy_what_if.html) |
