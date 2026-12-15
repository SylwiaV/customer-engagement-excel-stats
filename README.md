# Customer Engagement: Did Gamification Make Users Learn More? (Excel, Statistical Tests)
Contact: [LinkedIn](https://pl.linkedin.com/in/sylwiavogel)

## Business question
After an e-learning platform introduced gamification features (XP, leaderboard, streaks), did users spend more time watching courses — and was the change the same for paying and free users?

**KPI:** minutes watched per user, 2021 vs 2022, for paying and free users.
**Supporting question:** do free users in the USA and India engage differently?

## Data
- Course project dataset from 365 Data Science (not redistributed here): minutes watched by ~160,000 users of an e-learning platform, split by year (2021, 2022), plan (paid / free) and country
- Group sizes: paid 3,433 (2021) and ~5,100 (2022); free ~32,000 (2021) and ~121,000 (2022)
- **Data quality checks:**
  - Sample size (`COUNT`) checked against the raw data for every group. One descriptive-statistics sheet had been computed on a partial copy of the data (457 of 3,433 rows); all statistics were recalculated directly on the raw sheets, and every mean now sits exactly at the centre of its confidence interval
  - Strong right skew (skewness 2.1–10.0, kurtosis up to 150) → median reported next to the mean
  - The number of free users grew about 4× between the periods → change in group structure noted as a limitation

## Method
| Step | Question | Tool |
|---|---|---|
| 1. Descriptive statistics | How much do users typically watch, and how spread out is it? | mean, median, standard deviation |
| 2. Distribution shape | Can the mean be trusted? | skewness, kurtosis |
| 3. 95% confidence intervals | Where does the true mean lie? | standard error × 1.96 / CONFIDENCE.NORM |
| 4. F-test | Are the variances similar? | Analysis ToolPak |
| 5. Welch's t-test | Is the difference significant? | Analysis ToolPak, unequal variances |

Hypotheses and test direction were written down **before** looking at the results.

## Tools
Excel: descriptive statistics, Analysis ToolPak (F-test, two-sample t-test assuming unequal variances), confidence intervals. Formulas in the Polish Excel version.

## Results
| | Paid 2021 → 2022 | Free 2021 → 2022 |
|---|---|---|
| Mean (minutes) | 332.5 → 368.4 (+11%) | 133.9 → 69.2 (−48%) |
| Median (minutes) | 133.4 → 131.8 | 16.9 → 3.4 |
| 95% CI of the mean (minutes) | 316–349 → 352–385 | 130–138 → 68–71 |
| Skewness 2021 → 2022 | 2.37 → 2.92 | 5.55 → 10.03 |
| Welch's t (H₁: engagement increased) | **t = −3.05** → increase significant | **t = +29.78** → no increase; engagement fell |

**USA vs India (free users, 2022):** 73.1 vs 78.4 minutes, t = −1.21, two-tailed p = 0.226 → no significant difference.

![Descriptive statistics](images/01_descriptive_stats.png)
![t-test results](images/02_t_tests.png)

## Key insights
1. **Engagement grew only for paying users — and mostly among the most active ones.** Their average time grew from ~332 to ~368 minutes (+11%) and the confidence intervals do not overlap. The median stayed flat (133 → 132 minutes), so the typical paying user watched about the same; the increase came from the most engaged users.
2. **Free users' engagement halved.** Average time fell from ~134 to ~69 minutes and the median from 17 to 3 minutes, while their number grew about 4×. Excel reported p ≈ 0, but the sign of t was opposite to the hypothesis — the change was a **drop**, not a rise. Checking the direction before trusting the p-value was the key step.
3. **Markets behave the same.** The 5-minute gap between the USA and India is not significant, so there is no reason to design the product differently for these markets.

## Recommendation
- Focus on low-engagement free users: gamification did not reach them.
- Test other levers with a proper A/B test (control group): onboarding, reminders, shorter formats.

## Limitations
- Period comparison without a control group → shows a change, not its cause; the free-user base changed a lot (many new accounts).
- Heavily skewed data: a few "power users" inflate the means.
- Statistical significance ≠ practical significance: with large samples even small differences are significant, so differences are always reported in minutes.

## What I'd do next
- Engagement of free users who joined before 2022 only (same people, before vs after)
- Conversion from free to paid by engagement level
- A/B test of one engagement feature for free users

## Files
- `images/` — screenshots of the Excel analysis (the course dataset and instructions are not included)
