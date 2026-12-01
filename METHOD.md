# Method: does money buy wins, step by step

This is the full version of the [README](README.md): every model, number and check, in the order I did them. All numbers come from `mlb_regression_v2.ipynb`.

## 1. Checking the data

Before trusting any model, I wanted to know exactly what was in the file and whether it matched what our class slides said.

- Loaded `data/df_final_merged.csv`: 721 rows, one per team-season (Lahman Baseball Database plus public team payroll data)
- Counted rows by year: 30 teams in every season, except 31 in 2022 and none in 2020 (a 60-game season)
- Found the extra 2022 row: the Washington Nationals appear twice, with $80.0M payroll and 71 wins, and with $114.6M and 55 wins. Their real record was 55–107, so I dropped the 71-win row
- Corrected the date range: the data covers 2000–2024 (24 seasons), not 2000–2025 as the slides said. 24 × 30 = 720 team-seasons
- Checked the model columns for missing values: none

## 2. Replicating the class model

I first rebuilt the class model exactly as it was (original 721 rows), so every change after this could be compared with it.

- Ran an ordinary least squares regression: wins on home attendance, roster churn (distinct players used), average age, manager points and payroll (nominal dollars)
- R² 0.481, n = 721. Payroll significant (p < 0.001), about $21.3M per extra win in nominal dollars
- Payroll alone: R² 0.093, about $14.0M per extra win (nominal)
- Compared effect sizes (wins per one-standard-deviation rise):

| Variable | Wins per +1 SD |
|---|---|
| Manager points | +4.90 |
| Payroll (nominal) | +2.42 |
| Average age | +2.19 |
| Attendance | +1.52 |
| Roster churn | -2.72 |

The biggest effect came from manager points. They are built from Manager of the Year votes, which are cast after the season and mostly go to teams that won, so part of that effect runs from wins to votes, not votes to wins (reverse causality). Attendance has the same problem in a milder form: fans show up for winning teams.

## 3. Adjusting payroll for inflation

Payroll in 2000 and in 2024 are not comparable dollars. Instead of picking a price index, I measured each team against its own league that season.

- Defined `payroll_rel` = team payroll ÷ league-average payroll that season. 1.5 means the team spent 50% more than the average team that year
- League-average payroll: $55.7M in 2000, $153.7M in 2024. $100M was 1.8× the average in 2000 and 0.65× in 2024
- Applied the same fix to attendance (`attendance_rel`)
- Payroll alone, inflation-adjusted: R² 0.150, up from 0.093 nominal. Correlation with wins rose from 0.305 to 0.388
- Re-ran the 5-variable model with both adjusted variables (n = 720): R² 0.475, but payroll's coefficient fell to -0.03 (p = 0.984, about -0.01 wins per +1 SD)

| Variable | Wins per +1 SD (inflation-adjusted, with manager points) |
|---|---|
| Manager points | +4.80 |
| Attendance (relative) | +3.50 |
| Average age | +1.97 |
| Payroll (relative) | -0.01 |
| Roster churn | -2.06 |

## 4. Why payroll "disappeared"

The fix made payroll a better predictor on its own, yet it vanished in the full model. That looked like "money doesn't matter at all", so I checked why before reporting anything.

- Dropped manager points only: R² 0.332, payroll still not significant (p = 0.714)
- Found the overlap: relative payroll and relative attendance have a correlation of 0.755. Big-market, high-revenue teams both spend more and draw bigger crowds, so attendance was absorbing payroll's effect
- Attendance is also partly an outcome of winning, the same problem as manager points. So the defensible model drops both

## 5. Final model: only what's known before the season

I kept only variables a front office knows or controls before Opening Day, and that the season's result can't drive.

- Wins on `payroll_rel`, roster churn and average age (n = 720): R² 0.271

| Variable | Coefficient | 95% CI | p-value | Wins per +1 SD |
|---|---|---|---|---|
| Payroll (relative) | 7.21 | 4.81 to 9.62 | < 0.001 | +2.89 |
| Roster churn | -0.50 | -0.62 to -0.38 | < 0.001 | -3.12 |
| Average age | 3.22 | 2.14 to 4.30 | < 0.001 | +2.90 |

- +10% of league-average payroll -> +0.72 wins (95% CI 0.48 to 0.96)
- Cost per win in 2024 dollars: one full league-average payroll ($153.7M) buys 7.21 wins, so one win ≈ $153.7M ÷ 7.21 ≈ $21.3M, about 14% of the average payroll

## 6. All models side by side

| Model | n | R² | Payroll p-value | $ per extra win |
|---|---|---|---|---|
| Payroll only, nominal | 721 | 0.093 | < 0.001 | $14.0M (nominal) |
| Class model, 5 variables, nominal | 721 | 0.481 | < 0.001 | $21.3M (nominal) |
| Class model, inflation-adjusted | 720 | 0.475 | 0.984 | n/a (not significant) |
| Inflation-adjusted, no manager points | 720 | 0.332 | 0.714 | n/a (not significant) |
| Payroll only, inflation-adjusted | 720 | 0.150 | < 0.001 | $13.1M (2024 $) |
| **Final: payroll + roster churn + age** | **720** | **0.271** | **< 0.001** | **$21.3M (2024 $)** |

R² fell from 0.48 to 0.27. The 0.48 leaned on two variables that partly measure the result, so it was using the answer to predict the answer. Every variable in the final model is known before the season.

## 7. Limitations

- Observational data: payroll is not randomly assigned, so this is association, not a causal effect
- Reverse causality also runs through payroll: winning teams earn more revenue and can then spend more
- Roster churn partly measures injuries and mid-season sell-offs, which losing can cause
- One season per row and no team fixed effects, so stable team traits (market size, ownership) are only partly controlled
- The final model explains 27% of the variation in wins; most of what decides a season is not in it
