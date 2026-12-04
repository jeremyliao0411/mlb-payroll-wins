# Method

This is the detailed version of the [README](README.md): every model, number and check, in the order I worked through them. All numbers come from `mlb_regression.ipynb`.

## Checking the data

Before trusting any model, I wanted to know exactly what was in the file and whether it matched what our class presentation said.

- The file `data/df_final_merged.csv` has 721 rows, one per team-season (Lahman Baseball Database plus public team payroll data)
- Every season has 30 teams, except 31 in 2022 and none in 2020 (the COVID season, 60 games instead of 162)
- The extra 2022 row is the Washington Nationals listed twice: $80.0M payroll with 71 wins, and $114.6M with 55 wins. Their real record was 55–107, so I dropped the 71-win row
- The class presentation reported 750 team-seasons. I found that number came from the payroll-only data (2000–2025, minus 2020); the other team stats stop at 2024, so the model data has 24 seasons × 30 teams = 720 team-seasons
- The model columns have no missing values

## Rebuilding the class model

I first rebuilt the class model exactly as it was, on the original 721 rows, so I could compare every later change against it.

- Ordinary least squares: wins on home attendance, roster churn (distinct players used), average age, manager points and payroll in raw dollars
- R² 0.481, n = 721. Payroll is significant (p < 0.001), about $21.3M per extra win in mixed-year dollars
- Payroll alone: R² 0.093, about $14.0M per extra win in mixed-year dollars
- To compare variables measured on different scales, I converted each one to wins per one-standard-deviation rise:

| Variable | Wins per +1 SD |
|---|---|
| Manager points | +4.90 |
| Payroll (raw dollars) | +2.42 |
| Average age | +2.19 |
| Attendance | +1.52 |
| Roster churn | -2.72 |

The biggest effect came from manager points. They are built from Manager of the Year votes, which are cast after the season and mostly go to teams that won, so part of that effect runs from wins to votes, not votes to wins (reverse causality). Attendance has the same problem in a milder form: fans show up for winning teams.

## Adjusting payroll across seasons

Payroll in 2000 and in 2024 are not comparable dollars. Instead of a price index like CPI, I decided to measure each team against its own league that season. That takes out general inflation and also the fact that baseball salaries grew much faster than prices.

- `payroll_rel` = team payroll ÷ league-average payroll that season. 1.5 means the team spent 50% more than the average team that year
- League-average payroll was $55.7M in 2000 and $153.7M in 2024, so $100M was 1.8× the average in 2000 and 0.65× in 2024
- I applied the same fix to attendance (`attendance_rel`)
- Payroll alone, adjusted: R² 0.150, up from 0.093. Its correlation with wins rose from 0.305 to 0.388
- Back in the five-variable model (n = 720): R² 0.475, but payroll's coefficient fell to -0.03 (p = 0.984), about -0.01 wins per +1 SD

| Variable | Wins per +1 SD (adjusted, with manager points) |
|---|---|
| Manager points | +4.80 |
| Attendance (relative) | +3.50 |
| Average age | +1.97 |
| Payroll (relative) | -0.01 |
| Roster churn | -2.06 |

## Why payroll "disappeared"

The adjustment made payroll a better predictor on its own, yet it vanished in the full model. That looked like "money doesn't matter at all", so I checked why before reporting anything.

- I expected payroll to come back once manager points were out. It didn't: R² 0.332, payroll still not significant (p = 0.714)
- What I found was an overlap: relative payroll and relative attendance have a correlation of 0.755. Big-market, high-revenue teams both spend more and draw bigger crowds, so attendance was absorbing payroll's effect
- Attendance is also partly an outcome of winning, the same problem as manager points, so I decided to drop both

## Final model

I kept three variables. Average age is measured on the Opening Day roster, so it is set before the season starts. Roster churn is counted over the whole season, so losing (summer sell-offs) can push it up too; I kept it and checked it separately.

- Wins on `payroll_rel`, roster churn and average age (n = 720): R² 0.271

| Variable | Coefficient | 95% CI | p-value | Wins per +1 SD |
|---|---|---|---|---|
| Payroll (relative) | 7.21 | 4.81 to 9.62 | < 0.001 | +2.89 |
| Roster churn | -0.50 | -0.62 to -0.38 | < 0.001 | -3.12 |
| Average age | 3.22 | 2.14 to 4.30 | < 0.001 | +2.90 |

- An extra 10% of league-average payroll: +0.72 wins (95% CI 0.48 to 0.96)
- Cost per win at 2024 payroll levels: one full league-average payroll ($153.7M) buys 7.21 wins, so one win ≈ $153.7M ÷ 7.21 ≈ $21.3M, about 14% of the average payroll
- The class model also came out at about $21.3M per win. That is a coincidence: the class number mixed 2000 and 2024 dollars and gave part of payroll's credit to manager votes and attendance
- In real units, one standard deviation is +40% of league-average payroll (about $61M at 2024 levels), +6 players used in a season, or +0.9 years of Opening Day roster age
- Roster churn check: I swapped this season's churn for last season's, which a front office already knows before Opening Day (687 rows; each team's first season has no previous one, and 2021 uses 2019). Payroll came out at +0.65 wins per extra 10% vs. +0.72, so I kept this season's churn

## All models side by side

| Model | n | R² | Payroll p-value | $ per extra win |
|---|---|---|---|---|
| Payroll only, raw dollars | 721 | 0.093 | < 0.001 | $14.0M (mixed years) |
| Class model, 5 variables, raw dollars | 721 | 0.481 | < 0.001 | $21.3M (mixed years) |
| Class model, adjusted | 720 | 0.475 | 0.984 | n/a (not significant) |
| Adjusted, no manager points | 720 | 0.332 | 0.714 | n/a (not significant) |
| Payroll only, adjusted | 720 | 0.150 | < 0.001 | $13.1M (2024 levels) |
| **Final: payroll + roster churn + age** | **720** | **0.271** | **< 0.001** | **$21.3M (2024 levels)** |

R² fell from 0.48 to 0.27. The 0.48 leaned on two variables that partly measure the result, so it was using the answer to predict the answer. The final model explains less, but its payroll number no longer borrows credit from the result.

## Does every dollar buy the same number of wins?

Going in, I expected diminishing returns: the biggest spenders getting less out of each extra dollar. Our class presentation listed it as a possible outcome but never tested it.

- I split the 720 team-seasons into four equal groups by `payroll_rel` and compared average wins (plain averages, nothing else held fixed):

| Payroll tier | Payroll vs. league average | Average wins | Extra wins vs. tier below |
|---|---|---|---|
| Bottom 25% | 0.55 | 75.99 | |
| Lower middle | 0.82 | 78.22 | +2.23 |
| Upper middle | 1.09 | 82.49 | +4.27 |
| Top 25% | 1.54 | 87.18 | +4.68 |

- The top tier still gains 4.68 wins over the tier below it, so the biggest spenders are not hitting a wall
- To test it in the regression, I added a squared payroll term to the final model so the line could bend: +1.58 (p = 0.30). I found no clear sign of diminishing returns in this data

## Who wins more than their payroll predicts?

I wanted to see whether something outside payroll explains winning, so I looked at the gap between each team's actual wins and the wins payroll alone predicts.

- I linked franchises that changed team codes after a move or rename (Montreal to Washington, Florida to Miami, Anaheim to Los Angeles)
- For every team-season, I took the residual from a payroll-only regression (actual wins minus predicted wins), then averaged it for each club
- Beat their payroll the most: Cardinals +7.3, Athletics +6.6, Braves +6.0, Guardians +5.6 wins a season
- Missed it the most: Royals -6.1, Tigers -6.0, Rockies -5.3, Orioles -5.2
- Tampa Bay stood out because the same club shows up on both sides, so I split it at 2008:

| Period | Wins | Payroll vs. league average | Wins beyond payroll | Roster churn | Average age |
|---|---|---|---|---|---|
| 2000–2007 Devil Rays | 64.12 | 0.54 | -11.51 | 47.00 | 27.97 |
| 2008–2024 Rays | 87.88 | 0.57 | +11.94 | 49.44 | 28.56 |

Same budget, similar churn and age, about 24 more wins a season. Whatever changed is not in this data; my guess is scouting, player development and front office decisions.

## Limitations

- Observational data: payroll is not randomly assigned, so this is association, not a causal effect
- Reverse causality also runs through payroll: winning teams earn more revenue and can then spend more. To check it, I held last season's wins fixed. On the 687 rows with a previous season, an extra 10% of payroll is worth 0.74 wins in the final model and 0.29 wins (95% CI 0.05 to 0.53) with last season's wins added. Money still helps, but part of what it "buys" is keeping good teams good, and part may be winning teams having more to spend
- Roster churn partly measures injuries and summer sell-offs, which losing can cause
- One season per row and no team fixed effects, so stable team traits (market size, ownership) are only partly controlled
- The final model explains 27% of the variation in wins; most of what decides a season is not in it
